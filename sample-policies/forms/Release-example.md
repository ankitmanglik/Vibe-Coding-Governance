# A signed review that still said “Hold”

A worked example for the [blank release record](Release-record.md). The project, people, dates, results and evidence references below are invented. This is the summary that goes with the detailed [reviewer’s checks](../../procedures/PRO-02-pre-launch-security-check.md).

## First decision, 12 May

| Item | Entry |
|---|---|
| Project | Orchard Room bookings, version 2.1. Jo is the builder. |
| Tier | Tier 3. Version 2.0 collected names. Version 2.1 adds deposits. |
| Test conditions | A separate practice service, invented bookings, test payments and captured mail. Evidence P1. |
| Completed | The reviewer checked the applicable items, including prices, payment confirmations, duplicate notices, cancellations and refunds. Passing results are in P2. Exclusions and reasons are in P3. There are no subscriptions or AI features. |
| Technical review | Mina, technical reviewer, signed 12 May. **Hold.** Recovery and alert checks are still open. |
| Engineering decision | No approval. Keep version 2.0 running with deposits off. |

## Three open items

| Check | Who will act | Check again on | What Mina verified on 13 May |
|---|---|---|---|
| Restore records and uploads | Jo | 13 May | In a protected copy, the latest expected booking B17 was present. Its restored receipt opened. Evidence R1. |
| Return to 2.0 | Ravi | 13 May | The previous version worked with the settings. All bookings were accounted for. The test deposit was recorded once and required no second payment. Evidence R2. |
| Send a test alert | Jo | 13 May | Ravi, on duty, received it at 10.15. Evidence R3. |

## Second decision, 13 May

| Item | Entry |
|---|---|
| Version | Still 2.1. Only the missing evidence has changed. |
| Live settings | Ravi, authorised engineering owner, checked the intended destinations and the version before admitting customers. Confirmation L1 contains no keys or customer details. |
| Technical review | Mina checked the evidence and confirmed all applicable items passed. Signed 13 May for 2.1. |
| Engineering decision | Ravi checked the recovery results and the delivered alert, approved 2.1 and directed the release on 13 May. |
| Follow-up | Jo will arrange the next restore check by 13 August and project review by 13 November, sooner if the project changes. |

The first signature is still there. It tells you why nobody took a deposit on the twelfth.

For a first launch, record the [rehearsal without the app](../../guides/first-launch.md) in place of the return to 2.0.
