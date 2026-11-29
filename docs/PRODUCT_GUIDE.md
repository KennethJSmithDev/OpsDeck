# OpsDeck Product Guide

This guide describes the product workflow and the qualified v1.0.0 capabilities, followed by security and known boundaries. The current source includes v1.1.0 Guided Contextual Learning; see [Product Status](PRODUCT_STATUS.md) for its qualification and distribution status.

## Why OpsDeck

Traditional admin interfaces often show state and leave the operator to infer what a change will do, whether it actually happened, and what evidence remains afterward.

OpsDeck makes that sequence explicit:

```text
OBSERVE
   ↓
OPERATION REHEARSAL
   ↓
IMPACT FORECAST
   ↓
PLAN REVIEW
   ↓
CONFIRM
   ↓
EXECUTE
   ↓
AUTHORITATIVE READ-BACK
   ↓
VERIFIED RECEIPT
   ↓
SESSION LEDGER
```

The same semantics survive from desktop down to a 320-pixel mobile viewport. IRIS remains authoritative; OpsDeck does not invent a second source of truth.

## 90-second evaluator path

No IRIS instance or credentials are required for the public demo.

1. Open the **[Live Safe Demo](https://kennethjsmithdev.github.io/OpsDeck/)** and switch **Learning ON**.
2. Open **Applications**, select a web application, then try field **Help** and **Walk through this workspace**.
3. Review a read-only rehearsal and forecast to see why preparing an action is not executing it.
4. Switch **Demo Access** personas to see why visible objects do not automatically grant authority.
5. Open **Evidence** to distinguish scoped read-back from an executed, verified operation.
6. Turn Learning OFF for the compact operator view; try **FX Studio** or resize to mobile width.

The demo uses deterministic sanitized sample data and says so explicitly. It never substitutes sample records for a failed live IRIS read.

For the complete review path, see the **[Evaluator Guide](EVALUATOR_GUIDE.md)**.

## What ships in 1.0

### Operations and evidence

- Live IRIS identity, application, access, security, task, system, log, package, and evidence projections where admitted.
- **Operation Rehearsal** builds the canonical plan without dispatch.
- **Impact Forecast** projects target, pre-state, expected transition, authority, risk, reversibility, and likely service/user effect.
- **Plan Review** preserves the exact state being confirmed.
- **Observe Only** is enforced at the execution boundary, not merely by hiding buttons.
- **Verified Receipt** requires authoritative read-back at qualified mutation boundaries.
- **Session Ledger** projects current-session observations, plans, confirmations, receipts, findings, and refusals without creating a second history system.

### SysAdmin reach

The source-generated inventory currently records:

| Measure | Qualified count |
|---|---:|
| Declared SysAdmin operations | 276 |
| Exposed operations | **117** |
| Runtime-observed | **56** |
| Reproduced | **37** |
| Independently verified | **34** |
| Mutation-shaped contracts | 161 |
| Exposed mutation endpoints | **7** |
| Qualified mutation workflows | **12** |

Counts use **HTTP method + canonical SysAdmin v2 path** as the operation unit. A declared API contract does not become runtime proof merely because it exists in the OpenAPI document.

See **[Capability Inventory](CAPABILITY_INVENTORY.md)** for the generated accounting and qualification boundaries.

### Investigation and automation

- Native **Embedded Python** performs bounded fixed-log concept normalization.
- Native **IRIS Vector Search** provides source-linked semantic navigation over product-owned derived records.
- The generic SysAdmin explorer derives long-tail request structure from the official API specification while routing admitted mutations through the canonical planner/executor.
- Workflows compose existing OpsDeck operations rather than arbitrary code.
- Entity relationships remain tied to admitted Evidence.
- Candidate intelligence remains untrusted until the server reconstructs intent against authoritative state and normal policy/authority checks.

### Adaptive UX

- Responsive semantic projection from desktop to one-thumb mobile operation.
- Command palette on desktop and thumb-accessible command surface on mobile.
- JSON/CSV export from already-admitted state.
- Multi-target identity and comparison semantics without pretending separate observations are one global truth.
- **FX Studio** separates base mode, material, effect intensity, and motion so customization remains modular while semantic status meanings stay invariant.

## Compact by architecture

The qualified 1.0 runtime manifest is **610,382 bytes across 25 assets**.

OpsDeck reached that size after expanding from 113 to 117 exposed operations and from 6 to 12 qualified mutation workflows. A later representation pass reduced the runtime below its pre-expansion size without removing those capabilities.

The point is not code golf. Shared semantic contracts carry planning, authority, evidence, targeting, and presentation so features do not each need their own copy of the same machinery.

Fun fact: the source logo is roughly **3.48× larger than the runtime manifest**. The logo is staying. 🙂

## Evidence semantics

OpsDeck deliberately keeps these states distinct:

- **VERIFIED** — independent evidence agrees with the displayed state.
- **EMPTY** — the authoritative provider returned a valid empty collection.
- **UNAVAILABLE** — the source could not provide a usable result.
- **DENIED** — the current identity lacks authority.
- **FAILED** — the provider reported failure.
- **UNVERIFIED** — the required qualification boundary has not been crossed.

Absence is not failure, and failure is not absence.

## Security and authority

- Credentials are never committed to the repository.
- Native browser credentials remain in tab memory and are cleared by Sign out.
- Secret-bearing fields are not intentionally projected into generic views.
- Provider routes are explicit and bounded.
- Exact confirmation is bound to the reviewed plan.
- Observe Only blocks dispatch in the executor.
- Intelligence does not acquire authority merely by proposing an operation.
- Public IRIS management ports should not be exposed to untrusted networks.

See **[Security Policy](../SECURITY.md)**.

## Known boundaries

OpsDeck 1.0 does **not** claim universal support merely because the official API declares an operation.

Known release boundaries include:

- Task Description mutation returned HTTP 500 on the qualification target and remains excluded from dispatch admission and capability counts.
- The message-rotation probe returned a failed provider state; successful rotated-log retrieval is not admitted.
- Vector similarity is bounded concept navigation, not incident proof or a neural embedding claim.
- Vector concurrency and scale remain unqualified.
- External model inference is not required for core operation and remains outside the qualified 1.0 release claim.
- Qualification is scoped to the recorded IRIS 2026.2 disposable Docker target, identities, fixtures, and authority boundaries.
- Public-registry 1.0.0 installation remains unclaimed until independently observed.

## Development reference path

The Node reference path uses built-in modules and remains useful for provider development and tests:

```powershell
npm test
npm start
```

Open `http://127.0.0.1:4173`. This reference path is separate from native IRIS installation. See [Native Installation](NATIVE_INSTALL.md).
