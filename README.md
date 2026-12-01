# Custom-Tests

Custom tests for [CIPP](https://cipp.app), written and maintained by Complea.

Each file in `CustomTests/` is one test, exported as JSON. A custom test is a small read-only PowerShell script that CIPP runs against the data it has already cached for a tenant, and reports as Passed, Failed, Info or Investigate.

## Tests

| Test | What it checks | Needs |
| --- | --- | --- |
| [Cross-tenant Free-Busy and MailTips still use EWS](CustomTests/Cross-tenant_Free-Busy_and_MailTips_still_use_EWS.json) | Finds enabled Exchange organization relationships that share Free/Busy or MailTips with another organization. These stop working when Exchange Web Services is retired (final shutdown April 1, 2027) unless they are moved to a Microsoft 365 cross-tenant access policy. | A CIPP version that includes [CyberDrain/CIPP#1487](https://github.com/CyberDrain/CIPP/pull/1487). Without it every tenant passes. |

## Using a test

1. In CIPP, add this repository as a community repository. It is private, so CIPP's GitHub integration needs access to it.
2. Go to **Tools > Custom Tests** and select **Import from GitHub**.
3. Find the test, preview it and select **Import**.
4. Open the imported test, run it against one tenant to check the output, then enable it.

A test only sees cached data. If a tenant's cache has not been collected for the data the test reads, the test gets nothing back and will usually pass. Run a cache sync first.

## Adding a test

1. Build and try the test in CIPP under **Tools > Custom Tests**. The rules a script must follow are in the [CIPP documentation](https://docs.cipp.app/user-documentation/tools/custom-tests/add).
2. Save it as one JSON file in `CustomTests/`, named after the test with underscores for spaces. Use the same fields as the existing files.
3. Add a row to the table above, including anything the test depends on.
