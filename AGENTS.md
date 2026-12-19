# Working in this repository

[Deutsche Übersetzung](AGENTS.de.md)

Read the project README, any instructions for the affected area, and the active ticket if one exists. Inspect the working tree and follow the entry point someone actually uses. Preserve existing data and other people's edits.

Reassess a workflow rule when the model, tools or project changes. Check the installed version or current primary documentation when a decision depends on a capability that may have changed. If a check fails, test the assumption behind it and try an authorized alternative that still demonstrates the required outcome. Carry on with independent work. Ask for a decision when the remaining choice changes scope, risk or acceptance.

This template sets the following release policy. When a project uses public-key cryptography, require standardized post-quantum protection for key establishment and signatures. Verify the negotiated protection and trust chain with the intended clients. An unsupported client or provider leaves the affected release criterion open. Put the applicable checks directly in the project's ticket so they travel with the work.

## Ticket rules

- Plan first and record the request in the ticket. Existing project rules and templates take precedence. Preserve the format and flag conflicts. For a small fix, one example can cover the goal, scope, prerequisites and observable outcome.
- Read the entire ticket, including comments and updates. Check the preceding ticket’s header. If the order is unclear, check the headers of the last three tickets with substantive changes.
- Only authorized updates change the request. Record their source and scope. Keep every requirement unless explicitly replaced. Apply exceptions only to the stated case.
- For new or changed dependencies, record who provides what to whom. Verify the parts together in the affected workflow before marking the work technically complete. Separate follow-up work.
- Before acceptance, match each criterion, including updates, to the tested revision, method, result and evidence. Recheck affected evidence after changes. Before pausing or finishing, record the current state, sources, open findings and next action in the ticket and any follow-up so a fresh session can continue without chat history.
- When the audience, risk or distribution channel changes, assess which personal, experimental, research and production requirements apply together. Explain recommendations and consequences. Record decisions and deferrals. Change strategy only on request.
- Keep one branch per feature across tickets and sessions until joint acceptance. Inspect existing branches and working copies. Add worktrees in the project folder only for parallel work. Review the need for them at the end. Move or delete them only with permission.
- Track the feature, branch, tested revision and prerequisites, integration target, acceptance process and last confirmed backup separately. Test on the working branch where possible. After technical verification, continue with the next authorized ticket if all prerequisites and required decisions are in place.
- Regularly commit your verified changes and push to the feature branch when authorized. Check the destination, outgoing commits and automation first, then verify the remote revision. Omit tags. If consequences are unclear, save locally and report the gap.
- Default to personal acceptance of the whole feature. Technical acceptance alone requires prior agreement. Keep the full approval process for shared components, domain logic, dependencies and data structures.
- Before recommending or performing a merge, check updates, actual prerequisites and approval. Resolve conflicts before the affected decision. After acceptance, integrate the verified revision into `main` with a merge commit, without squashing or fast-forwarding. Adopting a prototype requires an explicit decision. Version approval, release, tagging, test distribution, publication and deployment each require a separate request.

## Project work

- Limit changes to the agreed goal. Avoid unrequested refactoring, speculative abstractions and extra features.
- Split larger work into independently checkable steps. Refine the next step when its prerequisites are known. Record decisions that affect later steps in the project's existing ticket or issue.
- Make reversible choices within scope. When a decision belongs to the user, explain what depends on it and continue any independent work.
- Where the project calls for several contributors, give each a bounded task, relevant files, dependencies, and an acceptance check. Isolate concurrent edits and verify the combined result after integration.

## Verify and hand off

Choose the smallest check that reliably demonstrates the agreed requirements. One result can cover several criteria. Do not set blanket coverage targets or write tests for hypothetical future needs. Account for concrete risks and mandatory project requirements.

Use the normal entry point and representative data. For an interface change, try the affected action at its intended size. Add a focused regression test when existing tests would miss the failure. Use disposable data for operations that change saved state.

Before acceptance, check the entire request including additions against the revision under review. Report observations, unresolved defects and gaps in coverage. Repeat affected checks if earlier evidence no longer represents that revision. Record personal acceptance only after the reviewer tries the result and explicitly accepts it. Track technical verification, personal acceptance, integration and publication separately.

Follow the project's rules for commits, pushes, and release approval. Review the staged diff and file list before sharing. Keep personal identifiers, local paths, credentials, and raw user files out of shared changes.
