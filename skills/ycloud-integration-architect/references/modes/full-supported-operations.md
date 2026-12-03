# Full supported operations mode

Use this mode when the user requests all currently supported Developer Kit
capabilities or the `0.6.0` full supported operations wave.

- Select exactly 95 API operations: 17 first-wave, 50 second-wave, and 28
  third-wave.
- Add `crosscutting:api-authentication` and `crosscutting:webhook-receiver` for
  a total of 97 coverage rows.
- Route every row to its fixed owner from the generated capability summary.
- Require a linked client/service/handler seam and operation-unique behavior
  test for every implemented operation. Cross-domain rows additionally require
  producer and consumer handoff evidence.
- Preserve `full-first-wave` at 19 rows and `full-whatsapp-operations` at 69 rows;
  selecting this mode must not redefine either compatibility contract.
- Do not require or generate a dashboard or test console. The default delivery
  remains server-side project seams plus no-network tests.
- Disclose SMS, Verify, Voice, and Email as 7 operations
  `excluded-by-product-decision`, and Messenger, Meta Business Agent, and CTWA
  conversion events as 26 `future` operations. Do not describe either as
  provider deprecation or claim coverage of all 128 operations.
- Keep secrets and customer data out of generated examples and test fixtures.
  Local coverage tests remain synthetic; separately requested live operations
  follow the shared execution policy and produce distinct live evidence.

Completion requires 97 explicit statuses with no silent omissions. A route
label, sample payload, generated type, shared no-op seam, or repeated assertion
is not operation evidence.
