# Custom-Tests

Custom tests for [CIPP](https://cipp.app), maintained by Complea. Each file in `CustomTests/` is one test, exported as JSON. See the [CIPP custom tests documentation](https://docs.cipp.app/user-documentation/tools/custom-tests) for how they work.

## Tests

| Test | What it checks | Needs |
| --- | --- | --- |
| [Cross-tenant Free-Busy and MailTips still use EWS](CustomTests/Cross-tenant_Free-Busy_and_MailTips_still_use_EWS.json) | Enabled Exchange organization relationships that share Free/Busy or MailTips. They stop working when Exchange Web Services is retired (April 1, 2027) unless moved to a cross-tenant access policy. | [CyberDrain/CIPP#1487](https://github.com/CyberDrain/CIPP/pull/1487). Without it every tenant passes. |

## Using a test

1. Add this repository as a community repository in CIPP.
2. Go to **Tools > Custom Tests** and select **Import from GitHub**.
3. Import the test, run it against one tenant, then enable it.

Tests only read cached data, so run a cache sync first.

## Adding a test

Save it as one JSON file in `CustomTests/`, named after the test with underscores for spaces, and add a row to the table above.
