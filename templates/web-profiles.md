<a id="choose-a-web-application-profile"></a>

# Application profiles for local software, web apps, research and app stores

[Deutsch](web-profiles.de.md) · [Project entry](../README.md)

Choose by who will use the software at the end of this phase, where it runs, and what depends on its output. Record that choice and the first check in the ticket. For a research app distributed through a store, combine the research and store checks. Sensitive data can require access limits, deletion rules and protected backups even on a single machine.

For a form or API, use the [input, response and secret-handling checks](#api-checks). For encrypted connections, stored data or signatures, follow the [cryptography guidance](project-starts.md#cryptography).

<a id="local"></a>

## Personal local prototype

**Plan** one useful action for one person on one device. If the interface needs a server, bind it to loopback by default. Keep the screen, application rules and storage distinguishable in code. They can share one process.

**Check** the main action and one invalid entry. In a stateless tool, correct the input and repeat the calculation. If the app stores data, also reopen a saved value and simulate a failed write on a disposable copy. The user should see what failed and recover the last saved value. When a second person or a network client needs access, revisit the trust boundary.

<a id="hosted"></a>

## Hosted web application

**Plan** who will operate the shared service and how people will reach it on an internal network or the internet. For a team calendar, decide who can see or change each appointment. Trace the first ticket from the browser through the API to storage. Agree with the operator how to detect outages and recover saved data. Where relevant, select requirements from a named [OWASP ASVS version](https://asvs.owasp.org/).

**Check** an everyday task in staging. Change an appointment with a test account and reopen it after reloading. For a private appointment, verify that a second account can neither read nor change it. Restore a backup if users depend on those records.

<a id="research"></a>

## Local scientific application

**Plan** the analysis around the research question and an expected result that a domain reviewer can defend. Record input provenance and permitted uses, units, method, parameters, software revision and environment. Agree on a tolerance where the result depends on numerical precision. Identify people affected by collection, analysis or publication and document any review the institution requires. [GI ethical guidelines, research and responsibility](https://gi.de/ueber-uns/organisation/unsere-ethischen-leitlinien)

**Check** one small reference dataset from import through export in a clean environment. Compare the output with an independently established result. Record the difference, uncertainty and range over which the method has been validated. Use these records to reproduce a result after the software changes. GI and de-RSE offer guidance tailored to intended use and maturity. [GI/de-RSE research software guideline, §§ 3.2–3.4](https://dl.gi.de/handle/20.500.12116/48540) · [DFG research software principles](https://www.dfg.de/de/grundlagen-themen/digitale-themen/forschungssoftware/prinzipien)

<a id="public-research"></a>

## Publishing scientific software or results

**Plan** a citable revision with a license, publishable examples and reproduction instructions in addition to the [research checks](#research). Clarify data rights. If the application runs as a service, also use the [hosted web application checks](#hosted).

**Check** that you can reproduce the example using only the proposed release files and instructions. For a job service, also record in the ticket how it handles invalid input and a retry after interruption.

<a id="store"></a>

## Maintained app distributed through a store

**Plan** for signing, versioning, data migration, dependency updates and support ownership from the first release. Inventory permissions, data flows and third-party SDK behavior. Before submission, check the current store rules for the product, audience, track and developer account. Google Play is one example. For that store, match the privacy policy and Data safety declaration to the distributed build. Closed, open and production tracks generally require the declaration even if the app collects no user data. An exclusively internal test track is exempt from that form. [Play Data safety](https://support.google.com/googleplay/android-developer/answer/10787469?hl=en) · [Account-specific testing requirements](https://support.google.com/googleplay/android-developer/answer/14151465?hl=en)

**Check** the signed release on a supported device, with a clean install. For an update, install over the previous version with representative saved data and verify the migration. Assign release approval and incident response. For a faulty update, rehearse halting further distribution and delivering a corrected higher-version build to affected devices. [Android signing](https://developer.android.com/studio/publish/app-signing) · [Android versioning](https://developer.android.com/studio/publish/versioning) · [Play staged updates](https://support.google.com/googleplay/android-developer/answer/6346149?hl=en)

<a id="api-checks"></a>

## What may enter the API and what may leave it?

Define the contract for one action, such as renaming a saved report. Specify which fields the caller may send and which fields that caller may receive. Apply the following checks to the parts the project uses.

| Boundary | Acceptance check |
| --- | --- |
| Form and API | Define allowed fields, types, lengths, ranges and choices. Apply these rules in the form for immediate feedback and independently on the server before a query or state change. Reject unknown writable fields. If the route and body both identify the report, reject a mismatch and verify that both original titles remain. [Input validation](https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html) |
| Database and display | Bind values as parameters in database queries. Map a user-selected sort key to a fixed set of columns. Render free text using the escaping appropriate to its output context. A permitted title such as *Today's results* should save and reopen exactly as typed. [SQL injection prevention](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html) · [Output encoding](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html) |
| Session and permission | For an owner-only change, try the owner, a signed-in second account and a signed-out client. Only the first write succeeds. Read back the record after each denial. For credentialed cross-origin requests, allow only the frontend origins that need access. Every protected operation checks its own authorization. [Authorization](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) |
| Response body and headers | Serialize only fields the caller may see. Keep passwords, password hashes, service credentials, stack traces, database errors, internal hostnames, paths and version banners out of public responses, including proxy-generated error pages and headers. An opaque support reference can link an error to restricted diagnostics. [REST security](https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html) · [HTTP problem details](https://www.rfc-editor.org/rfc/rfc9457.html#section-5) |

**HTTP contract.** In the example below, malformed syntax yields `400`, a well-formed request with an invalid field value yields `422` with a field hint, and a duplicate title yields `409`. For an existing API, follow its agreed contract. For a protected resource, missing or invalid credentials yield `401` with an applicable `WWW-Authenticate` challenge. An authenticated caller without permission normally receives `403`. To conceal a resource's existence, give the same public `404` response for missing and inaccessible objects. Use `Cache-Control: no-store` on sensitive denials, including both cases of a concealed lookup. A successful rename can return `204` with no body. For an unexpected application failure, return a generic `500` response. [HTTP semantics](https://www.rfc-editor.org/rfc/rfc9110.html#section-15) · [HTTP caching](https://www.rfc-editor.org/rfc/rfc9111.html#section-5.2.2.5)

**Ticket example · Rename a report.** Use two disposable reports in a folder where titles must be unique.

1. Enter an overlong title in the form. Check that the hint at the title field omits the submitted value and that submitting sends no request.
2. Send the same title directly to the real API as the report owner. Assert `422` and a field error for `title` that omits the submitted value. If your API specifies `400` for this case, assert that exact code. A check for any `4xx` would also pass on an expired login. Read the report back and verify its original title. [RestMatcher response assertions](https://gitlab.bht-berlin.de/nodepackages/restmatcher/-/blob/main/README.md)
3. In the form, enter the other report’s title. It passes the local checks. In this example the API returns `409` for the duplicate. Check that the form displays the server’s feedback at the title field and keeps the edit open. Enter a free title, wait for the API to confirm the write, then reopen the report and verify that it shows the new title. A mocked response can exercise the form in isolation. Use the running API for this ticket’s acceptance.

If the service has a public reverse proxy, repeat the denial through its staging equivalent and exercise a proxy-generated error there. Inspect the received status, headers and body. Record redacted results in the ticket.

**Account responses.** If the application manages accounts, create a test account and update it through the API. Check the fields in each returned JSON object against the approved response schema, including nested objects. Password and hash fields such as `password` and `passwordHash` must be absent. A field set to `null` or a masking string still fails. For a `204` response, check the empty body. If the API also serves an account view, check its fields on an authorized read. Use a disposable password and check that its value is absent from error messages and application or proxy logs.

**Login.** Compare an unknown account and a wrong password with synthetic credentials. Both should produce the same public status and message, comparable headers and processing time. Avoid a fast exit for an unknown account. [Authentication](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html#authentication-and-error-messages)

**Login throttling.** For hosted services, limit repeated failed attempts on the server, for example with increasing delays. In staging, verify that the limit takes effect and the account owner can sign in again after the delay. Keep a secure account recovery path available. [OWASP on login throttling](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html#login-throttling)

**Session cookies and CSRF.** Check the session cookie actually issued for `Secure`, `HttpOnly` and an explicit `SameSite` value suited to the login flow. Use `Strict` or `Lax` where the flow permits. For cookie-based authentication, also verify CSRF protection on state changes. If the framework uses CSRF tokens, it must reject changes without a valid token. Verify that the saved value remains unchanged and that a normal update succeeds. [Session management](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html#samesite-attribute) · [CSRF prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)

**Secrets through their lifecycle.** Supply service credentials at runtime from a protected source, restrict access to the component that needs them and assign rotation and revocation. Keep real secrets out of Git and distributed files. When a signing key is missing, verify that protected operations remain unavailable. Use a synthetic secret marker in a disposable build. Check client bundles, success and error responses, application and proxy logs, chat and ticket output for the marker. For this ticket, the event, outcome and support reference are sufficient for routine error logs. If the application verifies passwords, store salted hashes from a dedicated password-hashing function. [Secrets management](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html) · [Password storage](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)

## Design, implementation and release checks

For a hosted service or store product, agree at planning time what evidence will let each change progress. Keep the results on the relevant ticket. For a small prototype, run the checks that apply to its first useful operation.

| When | Evidence to carry forward |
| --- | --- |
| Requirements and design | Map data and trust boundaries, user roles, retention, expected failures and recovery objectives. Link a requirement to its acceptance example. Separate presentation, application rules, persistence and external adapters enough to test the boundaries. |
| Implementation | Validate at the receiving boundary. For writes, test an invalid request and the behavior after an interruption or retry. Give external calls a timeout. Test access denial where roles exist. Keep data and secrets out of diagnostics. |
| Integration | Build one versioned artifact. Run the normal journey against the real storage interface in a test environment, including an upgrade of existing data. Stop promotion if the integrity or readiness check fails. For a service, exercise dependency loss and recovery in staging. |
| Delivery and maintenance | Promote the tested artifact after the designated review. Check release permissions, locked dependencies and absence of development endpoints in the delivered build. Keep the previous compatible version or a tested forward repair, a maintainer and a date or trigger for reviewing updates. |

## Before publication – privacy and release contents

Inspect the exact candidate files, archives, fixtures, documentation and Git objects that will be shared. Check author and committer fields, messages, file history and tags for personal details as well as credentials. A neutral latest commit can still publish earlier commits. Record the revision reviewed and obtain the designated release decision. Keep private assessment material outside the public deliverable.
