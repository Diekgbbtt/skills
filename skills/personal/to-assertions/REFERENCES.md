# Worked Catalogues and the Tests They Yield

Two examples of `/to-assertions` output, each a small catalogue followed by a representative subset of the tests it mechanises.
The attribute schema is in [template.md](template.md).
Contract predicates land in the integration tier, walkthroughs in the e2e tier, and neither runs in the `tdd` red/green unit loop.

Note the deliberate contrast between the two tiers in what follows.
An integration test isolates one seam and may drive the far side with a double.
A walkthrough runs **live** - the deployed stack, real datastores, quantities read back by a named query - and substitutes nothing inside its declared **live edge**.

Both examples are illustrative: the quantities are concrete on purpose (that is the point of a predicate) but invented for the sample.

---

## Example A - a B2C web ecommerce application

**Imagined architecture.**
A storefront BFF over four services with their own Postgres schemas, all REST: a Catalog service (products keyed by SKU, with an on-hand inventory count), a Cart service, an Order service that owns an order state machine (`PENDING -> CONFIRMED -> FULFILLED`), and a Payment service fronting an external gateway that honours an idempotency key.
The feature under assertion: a customer places an order and is charged once.

### Catalogue

```
# Assertions - system "Guest and member checkout"

Source: docs specs / issue #142
Seams under assertion: the storefront BFF HTTP surface (e2e), and the Order service public API (integration)

## Contract predicates (integration)

- C1  Cart <-> Catalog, malformed input: adding a SKU absent from the catalog
      yields 404 and leaves the cart with 0 line items (no partial add).
- C2  Order <-> Payment, duplicate-idempotent: submitting the same checkout
      twice (same idempotency key = cart id) authorises exactly one charge -
      the gateway is called once, one Payment row exists, amount == cart total.
- C3  Order <-> Inventory, outlier oversell: an ordered quantity greater than
      on-hand yields 409, leaves the order in PENDING, and decrements inventory
      by 0.
- C4  Order <-> Payment, degradation: a gateway timeout leaves the order in
      PENDING (never CONFIRMED), decrements inventory by 0, and is retryable -
      the request degrades, it does not 500.

## Walkthrough predicates (end-to-end)

- E1  grounds "As a member I place an order and receive a confirmation":
    Input: customer C{id: "c_88", email: "ada@acme.test"}; cart CART{id: "k_5",
      lines: [{sku: "SKU-A", qty: 2, unit: 12.50}, {sku: "SKU-B", qty: 1,
      unit: 40.00}]}; payment PM{token: "tok_visa", idempotency_key: "k_5"}.
    Live edge: the external payment gateway, in its own sandbox mode - real
      HTTPS, real idempotency-key handling, test card tok_visa. Everything
      inside it (BFF, Cart, Catalog, Order, Payment, all four Postgres
      schemas) is the deployed service running for real.
    Path:
      BFF POST /checkout
        -> Order.create: state PENDING, total computed = 65.00
        -> Payment.authorize(key="k_5"): gateway branch APPROVED (not declined)
           -> auth_id "au_1", amount 65.00
        -> Order.confirm: state machine takes PENDING -> CONFIRMED (only after
           auth success)
        -> Inventory.decrement: stock branch SUFFICIENT (not oversell) ->
           SKU-A on_hand -2, SKU-B on_hand -1
        -> Notification.enqueue(confirmation for c_88)
    Terminal:
      1 Order row {id, state: "CONFIRMED", total: 65.00};
      1 Payment row {state: "AUTHORIZED", amount: 65.00, auth_id: "au_1"};
      Catalog on_hand: SKU-A 5 -> 3, SKU-B 3 -> 2;
      1 confirmation notification queued;
      re-POST /checkout with idempotency_key "k_5" -> still 1 Order, 1 Payment.
    Observed:
      HTTP POST https://storefront.test/checkout -> 201 body;
      SELECT state, total FROM orders.orders WHERE cart_id='k_5';
      SELECT count(*), state, amount FROM payments.payments WHERE
        idempotency_key='k_5';
      HTTP GET /catalog/skus/SKU-A -> on_hand;
      the gateway sandbox's own transaction list for key k_5 -> exactly 1.
```

### Yielded tests

C2 mechanised (integration tier - one seam in isolation, so the far side may be a double):

```python
# tests/integration/test_order_payment_contract.py
def test_duplicate_checkout_authorises_one_charge(order_api, fake_gateway):
    cart = seed_cart(lines=[("SKU-A", 2, 12.50), ("SKU-B", 1, 40.00)])  # total 65.00

    first = order_api.checkout(cart_id=cart.id, idempotency_key=cart.id)
    second = order_api.checkout(cart_id=cart.id, idempotency_key=cart.id)

    assert first.status_code == 201 and second.status_code == 200  # replay, not a new resource
    assert fake_gateway.authorize_call_count == 1                  # exactly one charge
    payments = order_api.payments_for(cart.id)
    assert len(payments) == 1
    assert payments[0].amount == 65.00
```

E1 mechanised (e2e tier - live edge at the gateway sandbox, nothing inside it substituted):

```python
# tests/e2e/test_member_checkout_walkthrough.py
#
# `stack` brings the five services and their four Postgres schemas up and waits
# for /health on each. `http` is a plain HTTP client against the deployed BFF -
# no service is imported into the test process. `db` opens a read-only psql
# connection per schema. `gateway_sandbox` is the third party's own sandbox
# account, queried over its public API - the declared live edge.

def test_member_places_order_and_is_charged_once(stack, http, db, gateway_sandbox):
    # seed through the real admin surface, not by writing to the table
    http.put("/admin/catalog/skus/SKU-A", json={"price": 12.50, "on_hand": 5})
    http.put("/admin/catalog/skus/SKU-B", json={"price": 40.00, "on_hand": 3})
    http.post("/carts", json={"id": "k_5", "customer": "c_88", "email": "ada@acme.test"})
    http.post("/carts/k_5/lines", json={"sku": "SKU-A", "qty": 2})
    http.post("/carts/k_5/lines", json={"sku": "SKU-B", "qty": 1})

    resp = http.post("/checkout", json={"cart_id": "k_5", "payment_token": "tok_visa",
                                        "idempotency_key": "k_5"})
    assert resp.status_code == 201

    # terminal quantities read back out of the live stores, not off the response
    order = db.orders.one("SELECT state, total FROM orders WHERE cart_id='k_5'")
    assert order.state == "CONFIRMED" and order.total == Decimal("65.00")

    payments = db.payments.all("SELECT state, amount FROM payments "
                               "WHERE idempotency_key='k_5'")
    assert len(payments) == 1
    assert payments[0].state == "AUTHORIZED" and payments[0].amount == Decimal("65.00")

    assert http.get("/catalog/skus/SKU-A").json()["on_hand"] == 3   # 5 - 2
    assert http.get("/catalog/skus/SKU-B").json()["on_hand"] == 2   # 3 - 1
    assert db.notifications.count(
        "SELECT count(*) FROM outbox WHERE customer_id='c_88' AND kind='confirmation'") == 1

    # the charge is real: the gateway's own ledger is the witness
    assert len(gateway_sandbox.transactions(idempotency_key="k_5")) == 1

    again = http.post("/checkout", json={"cart_id": "k_5", "payment_token": "tok_visa",
                                         "idempotency_key": "k_5"})
    assert again.json()["order_id"] == resp.json()["order_id"]      # idempotent: same order
    assert db.payments.count("SELECT count(*) FROM payments "
                             "WHERE idempotency_key='k_5'") == 1    # still one charge
    assert len(gateway_sandbox.transactions(idempotency_key="k_5")) == 1
```

C1, C3, and C4 follow the same integration shape - drive the seam with the named outlier, assert the exact status and the zero-effect count.

---

## Example B - this autonomous penetration-testing system (recon pipeline)

**Grounded architecture.**
The `project_management` API (`POST /projects`, `PUT /projects/{id}/settings`, `POST /projects/{id}/recon`, `GET .../recon/{run_id}`) launches `pipeline.run_pipeline`, a phase-DAG driver that fans out one `run_job` per job per phase behind a phase barrier.
Each job runs a pod (configurator -> execute -> gate -> parser -> triager -> curator); `curator.curate` is the sole writer of the Layer-0 Neo4j store.
The three tools under assertion: `httpx` (phase 3, produces `BaseURL`), `katana` (phase 4, consumes `BaseURL`, produces `Endpoint`), and `httpx_reprofile` (phase 4, re-probes each `BaseURL`, same parser as `httpx`).

### Catalogue

```
# Assertions - system "Recon run produces a profiled endpoint surface"

Source: docs/design/recon-pipeline-design.md / issue #61
Seams under assertion: the project_management REST surface (e2e), curator.curate
  and the pipeline<->job boundary (integration)

## Contract predicates (integration)

- C1  request_recon <-> run persistence, success: POST /projects/{id}/recon
      creates the recon_runs row synchronously before scheduling the background
      task, so an immediate GET .../recon/{run_id} returns the run (never a
      race-404). Outliers: unknown project_id -> 404; a jobs subset breaking a
      consumes dependency -> 400 (validate_job_subset).
- C2  pipeline <-> job, degradation (fail-open): a run_job that raises degrades
      that one job to status="degraded" and the phase continues; the run still
      reaches set_run_status(complete). One raising job leaves its siblings'
      exports untouched.
- C3  parser -> curator.curate, duplicate-idempotent + guarded: curate MERGEs
      each AssetDelta on its identity, so running the same pod twice yields the
      same node count; an AssetDelta whose type is not in ALLOWED_LABELS raises
      ValueError, is caught, that one delta is skipped, and the rest of the
      batch is still written.
- C4  gate, empty-but-valid: a tool exiting returncode 0 with empty stdout
      routes to the parser and yields PodExport(verdict="success",
      assets_merged=0) - a zero-finding run, not a failure.

## Walkthrough predicates (end-to-end)

- E1  grounds "operator runs recon with httpx + katana + httpx_reprofile over a
      domain and gets a profiled endpoint surface":
    Input:
      POST /projects {name: "acme"} -> project_id P;
      PUT /projects/P/settings {recon: {target_domain: "acme.example"}};
      POST /projects/P/recon {} (the default DAG; the asserted slice is the
        httpx -> katana -> httpx_reprofile chain in phases 3-4).
    Live edge: the recon target - a sandbox web app brought up in-network as
      acme.example, serving a fixed surface (2 vhosts www + api, 31 and 16
      crawlable endpoints). The expected counts come from that fixture, not
      from a stub of our own components. Everything inside the edge runs for
      real: the FastAPI app, the pipeline driver and its phase barrier, the
      Kali container executing the actual httpx and katana binaries, and the
      Neo4j and Postgres instances.
    Path (project_id P threaded throughout):
      request_recon: persist recon_runs row (status "in_progress"), schedule task
        -> pipeline: build phase plan from JOBS/PHASES
        -> phase barrier gathers each phase before the next resolves input_assets
        -> httpx pod (phase 3): configurator fills the template with each
           discovered Subdomain; execute; gate returncode==0 -> parse ->
           AssetDelta[BaseURL]; curator MERGE -> 2 BaseURL nodes
           (https://www.acme.example, https://api.acme.example)
        -> katana (phase 4): one Send per BaseURL (fan-out); each pod crawls its
           BaseURL; parser -> AssetDelta[Endpoint] x N; curator MERGE ->
           47 Endpoint nodes (www 31, api 16)
        -> httpx_reprofile (phase 4): re-probes each BaseURL; parser same as
           httpx; curator MERGE MATCHes the existing BaseURL identity (no
           duplicate) and refreshes its status/tech props + last_seen
        -> set_run_status(complete) as the last statement
    Terminal:
      L0 graph for project P: 2 BaseURL nodes, 47 Endpoint nodes, every node
        carrying project_id P and provenance (source_job, source_tool);
      GET /projects/P/recon/{run_id} -> {status: "complete", per_job includes
        httpx success/2 assets, katana success/47 assets, httpx_reprofile
        success};
      re-run over P -> still 2 BaseURL, 47 Endpoint (MERGE converges, 0
        duplicates), last_seen refreshed.
    Observed:
      HTTP POST/PUT/GET against the deployed project_management surface;
      cypher MATCH (n:BaseURL {project_id:$P}) RETURN count(n) -> 2;
      cypher MATCH (n:Endpoint {project_id:$P}) RETURN count(n) -> 47;
      cypher MATCH (n:Endpoint {project_id:$P}) WHERE n.source_job IS NULL
        RETURN count(n) -> 0;
      the raw tool output persisted for the katana job, confirming the
        endpoints were crawled off the target rather than synthesised.
```

### Yielded tests

C3 mechanised (integration tier, live Neo4j):

```python
# tests/integration/test_curator_contract.py
from src.polymerhus.recon.domain.curator import curate
from src.polymerhus.recon.domain.types import AssetDelta

def test_curate_is_idempotent_and_skips_unknown_labels(neo4j_target):
    good = AssetDelta(type="BaseURL", identity={"url": "https://www.acme.example"})
    bad = AssetDelta(type="NotALabel", identity={"url": "x"})   # not in ALLOWED_LABELS

    merged1, _ = curate([good, bad], [], project_id="p_test")
    merged2, _ = curate([good, bad], [], project_id="p_test")   # replay

    assert merged1 == 1 and merged2 == 1          # bad delta skipped, good delta written
    assert count_nodes("BaseURL", project_id="p_test") == 1   # idempotent MERGE, no duplicate
```

E1 mechanised (e2e tier - live edge at the sandbox target, nothing inside it substituted):

```python
# tests/e2e/test_recon_profiled_surface_walkthrough.py
#
# `stack` composes up the app, Kali, Neo4j and Postgres and waits for health.
# `target` is the sandbox web app on the compose network, serving the fixed
# surface the expected counts are taken from - the declared live edge.
# `http` speaks HTTP to the deployed API; `cypher` runs read queries against
# the same Neo4j the curator wrote to. Neither the pipeline nor any pod is
# imported into the test process, and no tool is stubbed: the Kali container
# runs the real httpx and katana binaries against `target`.

def test_recon_yields_profiled_endpoint_surface(stack, target, http, cypher):
    project_id = http.post("/projects", json={"name": "acme"}).json()["project_id"]
    http.put(f"/projects/{project_id}/settings",
             json={"recon": {"target_domain": target.domain}})   # acme.example
    run_id = http.post(f"/projects/{project_id}/recon", json={}).json()["run_id"]

    # C1: the run row exists before the background task is scheduled
    assert http.get(f"/projects/{project_id}/recon/{run_id}").status_code == 200

    status = poll_until_complete(http, project_id, run_id)
    assert status["status"] == "complete"

    # terminal quantities read back out of the live graph
    assert cypher.scalar("MATCH (n:BaseURL {project_id:$p}) RETURN count(n)",
                         p=project_id) == 2
    assert cypher.scalar("MATCH (n:Endpoint {project_id:$p}) RETURN count(n)",
                         p=project_id) == target.endpoint_count      # 47 = 31 + 16
    assert cypher.scalar("MATCH (n:Endpoint {project_id:$p}) "
                         "WHERE n.source_job IS NULL OR n.source_tool IS NULL "
                         "RETURN count(n)", p=project_id) == 0

    per_job = {j["job"]: j for j in status["per_job"]}
    assert per_job["httpx"]["status"] == "success"
    assert per_job["katana"]["assets"] == target.endpoint_count
    assert per_job["httpx_reprofile"]["status"] == "success"

    # the endpoints came off the target, not out of the pipeline's imagination
    assert target.access_log.request_count(tool_ua="katana") >= target.endpoint_count

    # MERGE converges: a second real run over the same project adds nothing
    rerun = http.post(f"/projects/{project_id}/recon", json={}).json()["run_id"]
    poll_until_complete(http, project_id, rerun)
    assert cypher.scalar("MATCH (n:BaseURL {project_id:$p}) RETURN count(n)",
                         p=project_id) == 2
    assert cypher.scalar("MATCH (n:Endpoint {project_id:$p}) RETURN count(n)",
                         p=project_id) == target.endpoint_count
```

C1, C2, and C4 follow the same integration shape - drive the named seam with the semantic under test and assert the exact terminal state or status.
