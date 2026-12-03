# Full WhatsApp operations mode

Use this compatibility mode when the user explicitly requests the `0.5.0` full
WhatsApp operations wave. Requests for all currently supported Developer Kit
capabilities use `full-supported-operations` instead.

- Select exactly 67 API operations: 17 first-wave and 50 second-wave.
- Add `crosscutting:api-authentication` and `crosscutting:webhook-receiver` for
  a total of 69 coverage rows.
- Route every row to its fixed owner from the generated capability summary.
- Require a linked client/service/handler seam and operation-unique behavior
  test for every implemented operation. Cross-domain rows additionally require
  producer/consumer handoff evidence.
- Do not require or generate a dashboard or test console. The default project
  delivery is server-side seams in the project's existing stack plus no-network tests.
- Disclose the nonselected 28 third-wave operations as covered by the broader
  `full-supported-operations` mode and the 7 SMS/Verify/Voice/Email operations
  as `excluded-by-product-decision`; the 26 Messenger, Meta Business Agent, and
  CTWA operations are `future`. Do not describe either as provider deprecation.
- Keep secrets and customer data out of generated examples and test fixtures.
  Local coverage tests remain synthetic; separately requested live operations
  follow the shared execution policy and produce distinct live evidence.

Completion requires 69 explicit statuses with no silent omissions. A route
label, sample payload, generated type, or shared no-op seam is not operation
evidence.
