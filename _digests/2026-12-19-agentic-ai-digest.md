---
title: "This week in agentic AI"
seo_title: "Agentic AI Digest #02 · Dec 19, 2026"
issue: 2
date: 2026-12-19
covers: "Dec 12–18, 2026"
description: "Issue #02: agent setup moves from prompts to enforced rules, long-running goals arrive in everyday coding CLIs, and faster code means review and verification become the bottleneck."
tags: [Agentic AI, Coding Agents, Weekly Digest]

top3:
  - type: Guide
    headline: "Claude Code best practices shift from prompting to setup"
    why: "Anthropic's new playbook says hard rules belong in deny rules, hooks and CI checks, and long sessions belong in a sandbox or the cloud."
    anchor: rethinking-best-practices
  - type: Release
    headline: "Codex CLI adds /goal and a persistent mode"
    why: "A coding agent can now be told to keep working until a stated outcome is met, which makes the written goal the main thing you control."
    anchor: codex-goal-persistent
  - type: Pattern
    headline: "More agent-written code means verification is the bottleneck"
    why: "Several sources this week point to review, tests and rollout as the place where teams now win or lose."
    anchor: verification-bottleneck

sections:
  - title: "Releases and innovations"
    items:
      - id: codex-goal-persistent
        type: Release
        headline: "Codex CLI 0.178 adds /goal and a persistent mode"
        summary: "Running `/goal` and then describing a task turns on a persistent mode, so Codex keeps going across turns instead of stopping after one. `/persistent` toggles the mode, and you can press Tab to steer a turn while it runs. The same release makes GPT-6.3 Astra the default model for eligible accounts and adds spending warnings at 70% and 85% of a monthly limit."
        why: "Longer unattended runs make a clear goal and a spend limit more important."
        source: "OpenAI (Codex release notes)"
        date: 2026-12-15
        url: "https://github.com/openai/codex/releases/tag/rust-v0.178.0"
      - type: Release
        headline: "Copilot cloud sessions get a terminal, file browser and private ports"
        summary: "GitHub made four additions to Copilot agent sessions in cloud sandboxes generally available: a file browser, a terminal, port forwarding to a private URL that only you can open, and a Tailscale connection to your own network. Port forwarding is rolling out in phases through December."
        why: "You can check what an agent built by running it, without pulling the branch to your own machine."
        source: "GitHub Changelog"
        date: 2026-12-15
        url: "https://blog.github.com/changelog/2026-12-15-new-ways-to-build-and-test-with-copilot-in-the-cloud/"
      - type: Release
        headline: "Copilot's Agent Merge now fixes review comments and security alerts"
        summary: "Agent Merge could already repair failed workflow runs and merge conflicts. It can now also act on reviews from Copilot or people and on code scanning alerts. Repository admins can switch it on for every eligible pull request, and organisation owners can set one policy across many repositories."
        why: "Routine fix-ups after review can run on their own, so human attention goes to design questions."
        source: "GitHub Changelog"
        date: 2026-12-15
        url: "https://blog.github.com/changelog/2026-12-15-agent-merge-in-the-cloud-adds-review-fixes-and-easier-rollout-at-scale/"
      - type: Release
        headline: "Perplexity for Engineering: swap models mid-task, run agents on any machine"
        summary: "Perplexity launched a coding agent that lets you change models between messages and pair one model that writes with another that reviews. Tasks can run on a laptop, a remote server or in the cloud, and long jobs continue after you close the laptop. Perplexity reports a score of 60.2 on the Artificial Analysis Coding Agent Index with that writer and reviewer pairing, a result it measured itself."
        why: "Model choice per step, and where the work runs, are becoming settings rather than product limits."
        source: "Perplexity"
        date: 2026-12-17
        url: "https://www.perplexity.ai/hub/blog/introducing-perplexity-for-engineering"
        links:
          - label: "The New Stack's coverage, with cost caveats"
            url: "https://thenewstack.io/perplexity-engineering-coding-agent/"
      - type: Release
        headline: "Anthropic, Arm and HHMI Janelia widen the Model Hardware Standard"
        summary: "The Model Hardware Standard is a research-preview specification that lets agents operate physical devices through one interface, with safety limits set per device. It now covers fleets of devices and low-power chips, and AWS is adding support to its open-source Strands Agents toolkit. The three partners are preparing to release it as open source."
        why: "It is an early look at how agents may be given controlled access to real equipment."
        source: "Anthropic"
        date: 2026-12-16
        url: "https://www.anthropic.com/news/model-hardware-standard-arm"
    briefs:
      - text: "**Gemini agent** arrived in the Gemini app as an Agent tab that browses, sends briefings and asks for one-tap approval before sending messages or paying. It is free, starting in Australia, Canada, South Korea and the US."
        date: 2026-12-14
        url: "https://9to5google.com/2026/12/14/gemini-app-agent/"
      - text: "**Claude Code 2.1.349** raised the default limit of concurrent subagents from 20 to 64 (32 on machines with 4 GB of memory or less)."
        date: 2026-12-16
        url: "https://code.claude.com/docs/en/changelog"
      - text: "**Claude Code 2.1.353** made skills delivered by MCP servers generally available."
        date: 2026-12-18
        url: "https://code.claude.com/docs/en/changelog"
      - text: "**Claude Code 2.1.352** added deny and ask rules that match a single parameter of an MCP tool, and `/code-review --stack`."
        date: 2026-12-17
        url: "https://code.claude.com/docs/en/changelog"

  - title: "Trends"
    items:
      - id: verification-bottleneck
        type: Pattern
        headline: "More agent-written code means verification is the bottleneck"
        summary: "Writing code is getting cheaper, so the limit moves to checking it. This week's Agent Merge release automates review fixes, Anthropic's playbook routes review by risk and gates every pull request with CI, and a sponsored New Stack essay argues that incidents can rise even when each change fails less often. That essay's numbers come from other reports and its headline estimate is the author's own arithmetic, so read it as an argument, not a measurement."
        why: "Plan for review capacity, test environments and rollback before you add more agents."
        source: "The New Stack (sponsored by Signadot)"
        date: 2026-12-15
        url: "https://thenewstack.io/agentic-development-incident-math/"
        links:
          - label: "Rethinking Claude Code best practices"
            url: "https://claude.dev/blog/rethinking-claude-code-best-practices/"
      - type: Pattern
        headline: "Agents get their own place to work"
        summary: "Copilot sessions now come with a terminal and private ports, Perplexity's agent can run on any connected machine, and Codex adds goals that persist across turns. In each case the agent has a durable workspace and a defined task, rather than a chat window."
        why: "The useful question moves from \"what can I ask it?\" to \"where does it run and what limits apply?\""
        source: "GitHub, OpenAI and Perplexity"
        date: 2026-12-15
        url: "https://blog.github.com/changelog/2026-12-15-new-ways-to-build-and-test-with-copilot-in-the-cloud/"

  - title: "What practitioners are saying"
    items:
      - type: Guide
        headline: "Six teams on how to evaluate a new model"
        summary: "Anthropic gathered lessons from teams including Rogo, Optiver, Deloitte, Box and Factory. They build evals from real work with domain experts, retest every effort setting when a model changes, score cost and consistency as well as pass or fail, and retire tasks that every model now passes. Optiver reports that a newer model at medium effort matched its predecessor at extra-high effort."
        why: "A model upgrade is also a chance to lower effort settings and cost, but only if you have your own eval."
        source: "Anthropic, with customer teams"
        date: 2026-12-17
        url: "https://claude.com/resources/articles/how-teams-evaluate-new-models"
      - type: Post
        headline: "Addy Osmani on running agents in old codebases"
        summary: "Osmani argues that much of what keeps a legacy system working is not in the code, so agents can pass tests and still get the design wrong. He suggests marking areas as safe, test-first or human-only, writing down only what the code cannot say, and moving repeated review comments into lint rules and hooks. He also advises fanning out to many agents last."
        why: "It pairs with this week's verification theme: make the hidden constraints visible before you scale up."
        source: "Addy Osmani"
        date: 2026-09-14
        worth_revisiting: true
        url: "https://addyosmani.com/blog/brownfield-agentic-engineering/"

  - title: "Coding-agent patterns and best practices"
    items:
      - id: rethinking-best-practices
        type: Guide
        headline: "Rethinking Claude Code best practices"
        summary: "Lydia Hallie's playbook says to trim instruction files to what Claude cannot see in the code, and to move anything that must never break into a deny rule, hook or CI check. It recommends tuning auto mode, sandboxing local commands, running long sessions in the cloud, and writing acceptance tests first. A Stop hook sends Claude back to work until the checks pass, and review effort follows risk: none for small changes, one person for ordinary ones, two for the riskiest."
        why: "A single checklist for moving safety out of prose and into things the agent cannot skip."
        source: "Lydia Hallie, Anthropic (claude.dev)"
        date: 2026-12-16
        url: "https://claude.dev/blog/rethinking-claude-code-best-practices/"
      - type: Guide
        headline: "Write a goal as a completion contract"
        summary: "OpenAI's Codex cookbook describes a goal as a contract with a measurable outcome, a way to verify it, limits on files and tools, and a stop condition for when the agent is blocked. It says completion should be decided by tests, logs or outputs, and that simple one-off tasks should stay as plain prompts."
        why: "Codex's new persistent mode is only as good as the goal you give it."
        source: "OpenAI Cookbook"
        date: 2026-05-09
        worth_revisiting: true
        url: "https://developers.openai.com/cookbook/examples/codex/using_goals_in_codex"
      - type: Guide
        headline: "Sort artifacts into short-lived and lasting"
        summary: "Kevin Martin describes how the Claude Code team treats generated artifacts. One-off ones, such as a timeline for testing a hypothesis, are thrown away after use. Lasting ones, such as a team tracker or a live KPI dashboard, need an owner and a refresh routine, using connectors and scheduled tasks."
        why: "Deciding the lifespan up front stops a disposable page turning into an unowned dependency."
        source: "Kevin Martin, Anthropic"
        date: 2026-12-16
        url: "https://claude.com/resources/articles/how-the-claude-code-team-uses-artifacts"

  - title: "Examples to study"
    items:
      - type: Guide
        headline: "A starter plan for an AI-native software lifecycle"
        summary: "Anthropic's guide lists six prerequisites, such as weekly real use of the tool, limited agent reach and a named owner. Then three steps: agree one speed metric and one quality metric, find the stage with the longest wait, and fix it with one team. It suggests running a new agent in shadow mode first and comparing against a baseline after 30 days."
        why: "A concrete way to start a team rollout with measurements instead of enthusiasm."
        source: "Louis Claxton, Reshmi Krishna and Bernard Park, Anthropic"
        date: 2026-12-17
        url: "https://claude.com/resources/articles/the-path-to-an-ai-native-sdlc-where-and-how-to-start"
      - type: Tool
        headline: "Claude Code's new /eval-builder (beta)"
        summary: "Version 2.1.347 added a beta `/eval-builder` command alongside a check that refuses to delete your home folder. The changelog gives only a one-line description, so treat it as something to try rather than a documented workflow."
        why: "Building an eval from your own tasks is the habit the model-evaluation guide above recommends."
        source: "Claude Code changelog"
        date: 2026-12-14
        url: "https://code.claude.com/docs/en/changelog"

  - title: "Try this weekend"
    items:
      - type: Pattern
        headline: "Write one Codex goal as a contract and compare it with a plain prompt"
        summary: "Choose a task with a number you can measure, such as a test suite that must pass or a latency target. Write the goal with the outcome, how to verify it, allowed files and a blocked stop condition. Run it once as a goal and once as a normal prompt, then compare turns, cost and whether the result really met the target."
        why: "You learn how much a precise goal changes a long run."
      - type: Pattern
        headline: "Turn three instruction-file rules into enforcement"
        summary: "Pick three rules from your agent instructions that must never be broken, such as no force pushes, never read `.env`, tests must pass. Replace each with a deny rule, a hook or a CI check, then try to make the agent break it."
        why: "You see which rules were only suggestions."

recommends: []
---
