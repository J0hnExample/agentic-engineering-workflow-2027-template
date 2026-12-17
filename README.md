# Agentic Engineering Workflow 2027 Template

[Deutsch](README.de.md)

You rename a document, close the editor and reopen it. The old title is back. Give that sequence to your coding agent as the acceptance check. Its handoff should say which title appeared in the editor and what still needs a person to try.

Use the same approach for a single fix or a series of tickets. Keep the standing rules in your existing project instructions and put the next check on the board your team already uses. A [standalone ticket](templates/ticket.md) is available if you need one.

## Quick start

Open your project or an empty folder in a coding agent that can read the template and your project files. Send this prompt.

```text
Read https://raw.githubusercontent.com/J0hnExample/agentic-engineering-workflow-2027-template/main/README.md and inspect my project. Follow the links for my project type. Use the existing instructions, board and launch command where available. Ask only about decisions that would change the setup. Show me which files or board entries you propose to change and why. After I confirm, set up those parts. If you copy template material, include the source credit and license notice. Bring in the whole template only if I ask.
```

Working offline? Substitute the path to the downloaded README. To create a new repository with the full set of templates, choose **Use this template** on GitHub.

## Choose a starting point

| Project | First decision or check |
| --- | --- |
| [Game](templates/project-starts.md#game) | Which player action should change? Give the player a repeatable scene to try. |
| [Simulator](templates/project-starts.md#simulator) | Which observation should the model reproduce, and within what tolerance? |
| [Pipeline](templates/project-starts.md#pipeline) | Which input, tested revision and run scope can the operator use? |
| [Web or mobile app](templates/web-profiles.md) | Choose a [local prototype](templates/web-profiles.md#local), [hosted web app](templates/web-profiles.md#hosted) or [store release](templates/web-profiles.md#store). For scientific use, add [research checks](templates/web-profiles.md#research) and, when publishing results or software, [publication checks](templates/web-profiles.md#public-research). |

## Work on a ticket

For a small fix, one example is enough. “Rename Draft to Report. When you reopen the document, its title should be Report.” Try it and record the title you see.

If saving and displaying the title take two tickets, agree to review them together. Once the storage check passes, work on the second ticket can begin if no decision is pending. If the document list now needs the title too, record that storage supplies it to the list. Check both views after restarting.

If the list shows “Report” but the editor shows “Draft”, the original bug is still open. A screenshot taken before the restart cannot demonstrate the outcome. Record the tested revision and give the next step in the ticket, for example “Open Report from the list and compare the two titles.” After the fix, recheck both views before asking for joint acceptance. Follow project rules for integration and publication.

Revisit a workflow rule when the model, tools or project changes. Keep the checks that still demonstrate something people depend on. This template has a specific [post-quantum release policy](templates/project-starts.md#cryptography) for projects that use public-key cryptography.

[Planning and implementation prompts](templates/project-starts.md) · [Release notes](CHANGELOG.md)

## Credit when sharing

When you redistribute this template or a substantial part of it, include the copyright and permission notice from the [MIT license](LICENSE). Please credit the original repository in your README or documentation. You can copy this line:

> Workflow adapted from [Agentic Engineering Workflow 2027 Template](https://github.com/J0hnExample/agentic-engineering-workflow-2027-template) by J0hnExample and contributors.
