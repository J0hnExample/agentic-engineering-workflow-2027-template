# Working in this repository

[Deutsche Übersetzung](AGENTS.de.md)

Read the project README, any instructions for the affected area, and the active ticket if one exists. Inspect the working tree and follow the entry point someone actually uses. Preserve existing data and other people's edits.

Reassess a workflow rule when the model, tools or project changes. Check the installed version or current primary documentation when a decision depends on a capability that may have changed. If a check fails, test the assumption behind it and try an authorized alternative that still demonstrates the required outcome. Carry on with independent work. Ask for a decision when the remaining choice changes scope, risk or acceptance.

This template sets the following release policy. When a project uses public-key cryptography, require standardized post-quantum protection for key establishment and signatures. Verify the negotiated protection and trust chain with the intended clients. An unsupported client or provider leaves the affected release criterion open. Put the applicable checks directly in the project's ticket so they travel with the work.

## Carry a request through to a result

- Existing project rules take precedence. Before starting, record the goal, scope, prerequisites and observable outcome in the ticket. For a small fix, one example can cover all four.
- When a dependency appears or changes, record who provides what to whom. Verify the parts together in the affected workflow before marking the work technically complete.
- Add new requests to the original scope. Retire a requirement only when explicitly replaced.
- By default, group tickets that deliver one feature for a single acceptance decision. After each successful technical check, continue with the next authorized ticket if its prerequisites are met and no required decision is pending.
- Split larger work into independently checkable steps. Refine the next step when its prerequisites are known. Record decisions that affect later steps in the project's existing ticket or issue.
- Make reversible choices within scope. When a decision belongs to the user, explain what depends on it and continue any independent work.
- Where the project calls for several contributors, give each a bounded task, relevant files, dependencies, and an acceptance check. Isolate concurrent edits and verify the combined result after integration.

## Verify and hand off

Use the normal entry point and representative data. For an interface change, try the affected action at its intended size. Add a focused regression test when existing tests would miss the failure. Use disposable data for operations that change saved state.

Before acceptance, check the entire request including additions against the revision under review. Report observations, unresolved defects and gaps in coverage. Repeat affected checks if earlier evidence no longer represents that revision. Record personal acceptance only after the reviewer tries the result and explicitly accepts it. Track technical verification, personal acceptance, integration and publication separately.

Keep the current state, sources, open issues and next action in the ticket and any follow-up ticket so a fresh session can continue without chat history. Follow the project's rules for commits, pushes, and release approval. Review the staged diff and file list before sharing. Keep personal identifiers, local paths, credentials, and raw user files out of shared changes.
