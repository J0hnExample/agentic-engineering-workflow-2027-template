# Choose a starting prompt

[Deutsch](project-starts.de.md) · [Selection](../README.md)

Use the prompt that matches the first outcome people need. A simulator can have a web interface and a pipeline can ship a dashboard. Pick the acceptance check for each part as the work reaches it. Fill in the bracketed fields before sending the prompt.

## Planning and requirements

> I am starting [project] for [users]. They need to [action] and should observe [result]. Begin with planning. Inspect the repository, available examples and deployment target. For an existing product, try its current entry point and preserve working behavior. Describe the smallest useful end-to-end outcome, its requirements, constraints and open decisions. Mark which assumptions a prototype can test and which decisions belong to me. Sketch the dependent milestones and detail the first ticket. Return the plan for my review before implementing it.

For each requirement, give an observable example. For consequential architecture choices, record the alternatives, rationale and grounds for reconsideration. Link each requirement to the affected interface, ticket and acceptance check. Record agreed decisions and who may change them. Give the first implementer the scope, entry point, dependencies and acceptance owner. Keep implementation, test results and the reviewer's decision distinct.

> Use the agreed requirements in [plan]. Implement only [ticket or agreed sequence]. Record the result at each ticket boundary, with enough detail for a fresh session to repeat it. Hand over at the first open decision assigned to another role.

Use the relevant project prompt below to specify the first ticket.

<a id="cryptography"></a>

## Post-quantum cryptography across projects

During setup, ask which connections carry protected data, who can decrypt stored copies and which signatures a client trusts. Apply this policy to games, simulators, pipelines and apps alike. An offline tool that uses none of these needs no extra service. For an existing project, include deployed clients, older backups and external providers in the inventory.

| Where | What the ticket must demonstrate |
| --- | --- |
| Connections | Protect every network leg carrying sensitive data, including traffic behind the proxy. Use standardized post-quantum key establishment in a maintained implementation of the protocol. For TLS, use TLS 1.3 with a standardized hybrid group such as `X25519MLKEM768`. On each encrypted leg, run a fresh handshake with peer identity verification, record the negotiated group and complete a normal application action. A classical-only peer must fail before application data is exchanged. A TLS-terminating proxy creates two legs to check. |
| Storage and recovery | For sensitive files, databases and backups, use the platform’s maintained encryption. Symmetric encryption still protects the data. Where public keys protect or distribute data keys, require post-quantum protection there too. Restore a disposable backup through the real recovery path and identify retained copies whose keys still depend solely on quantum-vulnerable public-key wrapping, such as RSA. |
| Identities and signatures | Verify how the actual client authenticates peers, releases and updates. Where public-key signatures are required, use a supported standardized post-quantum signature scheme such as ML-DSA. Check the trust chain on the intended client. It must accept the genuine signature and reject an invalid one. If a client can accept a certificate chain or store update solely on a classical signature path, record that gap even when key establishment is hybrid. |

If a required client, protocol or provider cannot meet the policy, keep the affected release criterion open. Record the dependency, its owner and what would allow a retest. Never silently fall back to classical-only protection or design a custom protocol to bridge the gap. For TLS signatures, check both the certificate format and the protocol status of the handshake signature scheme. Recheck when the client, library or provider changes.

[IETF hybrid TLS groups](https://www.rfc-editor.org/rfc/rfc10024.html#section-7.1) · [NIST guidance on key encapsulation](https://csrc.nist.gov/pubs/sp/800/227/final) · [NIST ML-DSA signatures](https://csrc.nist.gov/pubs/fips/204/final) · [IETF status of ML-DSA in TLS](https://datatracker.ietf.org/doc/draft-ietf-tls-mldsa/)

## Web application

> Select the [web or app profile](web-profiles.md) for the agreed deployment. Trace the first user journey from the interface through the application rules to storage. Decide what each layer validates, which failures can reach the user, and how to recover. If the journey calls an API, put the applicable [input and response checks](web-profiles.md#api-checks) into the ticket for that endpoint. Implement the smallest complete journey. Exercise it with representative data at the normal entry point, including one failure. Record the evidence required by the selected profile.

## Game

> Name the core play loop and the decision this playable increment will test. Put incoming features in a backlog. For each proposal, record what it adds to the loop, which controls, levels, save data or performance budgets it affects, and which work it would displace. Decide whether to try, defer or drop it before adding it to the current milestone. Keep experiments small and reversible.

For each gameplay ticket, give the player a build or launch command, input device, repeatable scene and one playtest question. For example, can they land reliably on the same ledge after a jump-height change? Record the collision checks and the player's verdict separately. Revise or accept the ticket on that evidence before starting dependent gameplay changes. Independent technical work with objective checks can proceed in a named batch.

## Simulator

> Start from the question the simulation must answer and the conditions where its answers should be credible. Sketch the conceptual model before scheduling its components. Identify state owners, inputs, outputs, units, coordinate frames, time steps, event order and feedback loops. Record the assumptions at each coupling and who can validate them. Order the work by dependency and uncertainty.

For a tank with a pump, sensor and controller, first establish a mass balance with fixed inflow. Then add the sensor at a known sampling interval. Close the control loop only after the open-loop response is understood. Integrate each increment into the same runnable scenario. If the sensor interval changes, check the controller and resulting trajectory as well as the sensor. An attractive dashboard gives no measure of model accuracy.

| Decision | Evidence before progressing |
| --- | --- |
| Does the implementation solve the specified model? | Compare a component against a known solution; test conservation, bounds and units. Repeat with a smaller time step where numerical error matters. |
| Is the model adequate for the intended use? | Agree a reference observation and tolerance with a domain reviewer. Use independent validation data where available. Record uncertainty, calibration limits and unresolved discrepancies. |
| Can a coupled change enter the baseline? | Record affected upstream and downstream contracts, run the reference scenarios end to end and explain deviations. Version the model, solver, inputs and configuration with the results. |

Plan work around these validated increments. A request to change a physical assumption goes back through model review. A change to a display label can pass an interface check. For a scientific result, add the reproducibility checks from the [research profile](web-profiles.md#research). [Model and simulation credibility guidance](https://standards.nasa.gov/standard/nasa/nasa-std-7009)

## Pipeline

**Builder prompt**

> Develop [pipeline] to turn [input] into [observable result]. Define the handoff contract: versioned inputs, allowed resources and actions, outputs, failure states, resume behavior and the independent acceptance check. Build and verify with disposable fixtures, including one expected failure and a retry. Give the operating agent a separate entry point and runbook tied to the tested revision. Record any live run that still needs authorization.

**Operating agent prompt**

> Operate [tested revision] for [approved inputs and run scope] using [runbook]. Verify the input and configuration, execute the permitted stages, preserve intermediate results and report the run outcome. Follow the documented stop and retry rules. If a defect would require changing the implementation, capture the failing stage, input reference and evidence, and hand it back to the builder. Resume from a documented checkpoint once the repaired revision has been verified for this run.

If the pipeline evaluates another agent, that agent receives its task and allowed tools. Keep the answer key and independent checks with the evaluator. A delivered response, completed process and accepted output answer different questions. Record each as observed.

## Running several implementation tickets

> Work through [named tickets] in dependency order under existing project rules. Plan one acceptance decision for tickets delivering the same feature. Identify the starting revision, entry point, acceptance owner and stop conditions. Record who supplies what to whom for new or changed dependencies and test the parts together.
>
> Record each ticket check. Carry the revision, sources, findings and next action into any follow-up ticket. Continue automatically when the agreed machine check passes. Pause dependent work on failure, a changed interface, a missing prerequisite or a required personal decision. Report the affected ticket and continue independent work within scope. Before acceptance, check the entire journey including additions on the current revision and report outstanding findings.
>
> After integration, compare the integrated revision with the one you tested. Repeat checks only when changes, different prerequisites or new integration risks call the earlier evidence into question. All mandatory project checks still apply.

For example, three backend tickets might add a schema migration, an API read path and a reconnecting client. Check an existing saved record after migration, a valid and missing record through the API, and a disconnected/retried request through the client. After all three, reopen the application and read the same record. Choose defenses from the actual failure modes of that operation: a retried write may need duplicate prevention, a read may need access checks, and a long job may need safe interruption and a bounded retry. Record the observed failure and recovery.
