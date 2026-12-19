# Agentic Engineering Workflow 2027 Template

[Deutsch](README.de.md)

Use this template to agree with your coding agent on what to build and how you will check the result. A [ticket](templates/ticket.md) records one request and the next step.

**This workflow applies only to the repository where you set it up.** It leaves your global `AGENTS.md` unchanged.

This workflow is designed primarily for **ChatGPT and Codex** with **GPT-6.3 Astra** and **all GPT-6.2 variants**.

The working rules are available in [English](AGENTS.md) and [German](AGENTS.de.md). If you use another agent, ask it to check which rules it can adopt directly and which need adapting before setup.

Your existing project rules take precedence over the [ticket rules](AGENTS.md#ticket-rules) in this template.

For Codex, we recommend keeping only general working preferences and system-specific instructions in `~/.codex/AGENTS.md`. Put project-specific rules, including this workflow, in `AGENTS.md` at the repository root.

## Quick start

Open your project or an empty folder in your coding agent. In a chat without write access, you’ll get the agreed text to paste into your project.

Replace the first paragraph of this prompt with your idea, who it is for and an example of the result you expect. For an existing project, just describe the first change you want.

```text
I want a browser-based recipe calculator for my kitchen.
If 2 servings need 200 g, the calculator should show 300 g for 3 servings.

If I haven’t chosen a language for the workflow yet, ask me
“Should I set up the workflow in English or German?” and wait for my answer.

Read https://raw.githubusercontent.com/J0hnExample/agentic-engineering-workflow-2027-template/main/README.md
and switch to the linked German edition if needed. Read the working rules
and guidance for my project type in the chosen language.

This workflow is designed primarily for ChatGPT and Codex with GPT-6.3 Astra
and all GPT-6.2 variants. Check the project or the information I provide to
identify which rules apply and which take precedence. For Codex, use AGENTS.md.
If you’re another agent, check where you load project instructions from
and which format you support. Propose how to adopt the rules and explain
any necessary changes or limitations.

Keep all required workflow rules in the project. Leave global files
unchanged. Keep existing project rules and propose only what’s missing.
Use any existing ticket templates, board and launch command.
If the project has no ticket format, suggest saving the linked ticket
template in the project and linking to it from the project instructions.

Propose the first ticket. Show me which files or board entries you would
change or create and why. Ask only about decisions that would change the setup.
Wait for my confirmation. Then set up only the agreed rules, project
profiles and tickets in the chosen language. Do not copy a second language
version. If you lack write access, give me the approved text to paste.
Show me the next step. Hold off on implementation.
Include the source credit and license notice with any template text you copy.
```

**Working offline or using a specific version?** Extract the full archive outside the target project. Replace the URL in the prompt with the path to `README.md` in the extracted folder. Keep the other files there so the agent can follow the links. You can also copy the [ticket template](templates/ticket.md) on its own.

**New repository** — Start with the prompt in an empty repository. GitHub’s **Use this template** copies both languages.

## From an empty folder to your first review

In this example, you use Codex and agree to put the rules in `AGENTS.md` and the first ticket in `servings.md`. Here is what the ticket might look like.

```text
# Adjust a quantity for a different number of servings

I want to convert a quantity in grams without storing recipes.
I should be able to open index.html locally in my browser.
I will check both cases myself.

- [ ] Scale 200 g from 2 servings to 3. Expect 300 g.
- [ ] Enter 0 for the original number of servings. Expect a warning.
      Change it back to 2. Expect 300 g again.

Only setup is approved. The page does not exist yet.
Next, propose a plan for the page and wait for my decision.
```

**In a new chat**, use this prompt to continue. If you use a board, replace the filename with your ticket ID.

```text
Read the project rules and servings.md. Briefly summarize the current state
and open issues. Take the next authorized step. If you need a decision from me
to proceed, ask first. Update the ticket.
```

The agent proposes three fields for grams, original servings and desired servings. You reply, “Implement the plan and check both cases.” In this example the agent adds the following to the ticket.

> **First revision tested** — The page shows 300 g, warns on 0 and shows 300 g again after the correction. Your review is still pending.

Open `index.html` yourself and try both cases. If they work, you can say “I tried both cases and accept this revision.” The agent records your decision separately from the test results. Integration and publication are separate decisions.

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
