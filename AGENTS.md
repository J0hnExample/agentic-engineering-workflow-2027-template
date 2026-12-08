# Working in this repository

[Deutsche Übersetzung](AGENTS.de.md)

Read the project README, any instructions for the affected area, and the active ticket if one exists. Inspect the working tree and follow the entry point someone actually uses. Preserve existing data and other people's edits.

Reassess a workflow rule when the model, tools or project changes. Check the installed version or current primary documentation when a decision depends on a capability that may have changed. If a check fails, test the assumption behind it and try an authorized alternative that still demonstrates the required outcome. Carry on with independent work. Ask for a decision when the remaining choice changes scope, risk or acceptance.

This template sets the following release policy. When a project uses public-key cryptography, require standardized post-quantum protection for key establishment and signatures. Verify the negotiated protection and trust chain with the intended clients. An unsupported client or provider leaves the affected release criterion open. Put the applicable checks directly in the project's ticket so they travel with the work.

## Carry a request through to a result

- Identify what someone should be able to do or observe when the change works. For a small request, implement it and check that outcome directly.
- Split larger work into independently checkable steps. Refine the next step when its prerequisites are known. Record decisions that affect later steps in the project's existing ticket or issue.
- Make reversible choices within scope. When a decision belongs to the user, explain what depends on it and continue any independent work.
- Where the project calls for several contributors, give each a bounded task, relevant files, dependencies, and an acceptance check. Isolate concurrent edits and verify the combined result after integration.

## Verify and hand off

Use the normal entry point and representative data. For an interface change, try the affected action at its intended size. Add a focused regression test when existing tests would miss the failure. Use disposable data for operations that change saved state.

Report what you tried and what you observed. If a test fails, a device is unavailable, or a substitute check covers only part of the behavior, identify exactly which result remains open. Record user acceptance when the user has actually tried the relevant behavior.

For unfinished work, leave the next action and enough context to run it in a fresh session. Follow the project's rules for commits, pushes, and release approval. Review the staged diff and file list before sharing. Keep personal identifiers, local paths, credentials, and raw user files out of shared changes.
