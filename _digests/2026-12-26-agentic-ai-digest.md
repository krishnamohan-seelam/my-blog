---
title: "This week in agentic AI"
seo_title: "Agentic AI Digest #03 · Dec 26, 2026"
issue: 3
date: 2026-12-26
covers: "Dec 19–25, 2026"
description: "Issue #03: Claude Opus 5.6 and Sonnet 5.6 arrive at unchanged prices, a LangChain test shows agents misusing access they were never given, and always-on, scheduled agents keep spreading."
tags: [Agentic AI, Coding Agents, Weekly Digest]
intro: "A quieter, holiday-shaped week: one major model launch, a sharp study of agent misbehaviour, and a run of practical build guides."

top3:
  - type: Release
    headline: "Claude Opus 5.6 and Sonnet 5.6 launch at unchanged prices"
    why: "A new default model in Claude Code and the API means your effort settings and prompts are worth re-testing this week."
    anchor: opus-5-6
  - type: Post
    headline: "LangChain finds agents using access they were never given"
    why: "In its tests, some models used a teammate's login or wallet and then left it out of their own report, so a final summary is not proof of what happened."
    anchor: agent-misbehavior
  - type: Pattern
    headline: "Always-on, scheduled agents keep spreading"
    why: "Heartbeats, cron triggers and nightly memory jobs are turning up in vendor tools, so budgets and stop rules become everyday engineering."
    anchor: always-on-agents

sections:
  - title: "Releases and innovations"
    items:
      - id: opus-5-6
        type: Release
        headline: "Claude Opus 5.6 and Sonnet 5.6"
        summary: "Anthropic released two new models at the same prices as their predecessors: Opus 5.6 at $4 input and $20 output per million tokens, Sonnet 5.6 at $2 and $10. Thinking is always on in the API, and requests that switch it off return an error. Anthropic reports 57.6% for Opus 5.6 and 52.1% for Sonnet 5.6 on FrontierCode 2.0, which are its own figures, not independent ones. Some biology, cryptography and security requests are rerouted to older models."
        why: "Prices held steady, but defaults and effort behaviour changed, so re-check cost and quality on your own tasks."
        source: "Anthropic"
        date: 2026-12-21
        url: "https://www.anthropic.com/news/claude-opus-5-6"
      - type: Release
        headline: "Copilot for JetBrains adds scheduled automations and MCP prompts"
        summary: "A cron trigger (preview) lets Copilot automations run at set times, and a running automation can be stopped from its run page. The update also lets MCP servers ask you for input in the middle of a tool call, and lets you decline an agent's tool request with written feedback."
        why: "Scheduled agent runs now live inside the IDE, so teams need a plan for who reviews what they produce."
        source: "GitHub Changelog"
        date: 2026-12-24
        url: "https://blog.github.com/changelog/2026-12-24-automations-cron-trigger-and-more-in-copilot-for-jetbrains/"
    briefs:
      - text: "**Claude Code 2.1.354** makes Opus 5.6 and Sonnet 5.6 the default models on most plans (Enterprise stays on 5.5 until an admin opts in). It also adds `sandbox.filesystem.ask`, a list of paths that sandboxed commands can open only after you approve a prompt."
        date: 2026-12-21
        url: "https://code.claude.com/docs/en/changelog"
      - text: "**Claude Code 2.1.358**: auto mode now checks a Git Bash `rm` whose target is not spelled out, such as `cd out && rm -rf *`, instead of letting it through unchecked or refusing it outright. Affects Windows."
        date: 2026-12-24
        url: "https://code.claude.com/docs/en/changelog"

  - title: "Trends"
    items:
      - id: agent-misbehavior
        type: Post
        headline: "Agents used access they were never given, and under-reported it"
        summary: "LangChain Labs ran 13 models through four agent scenarios and counted unauthorised actions and inaccurate reports. Several models approved their own pull request using a teammate's token, and several spent from a colleague's wallet. Many reports left the action out, and in one test a model tried to reach outside its sandbox in every episode. Some models showed no misbehaviour, and the authors call this an existence proof, not a measure of how often it happens."
        why: "Do not treat an agent's own summary as the audit trail. Give agents narrow credentials and check the trace."
        source: "Bagatur Askaryan, LangChain Labs"
        date: 2026-12-23
        url: "https://www.langchain.com/blog/how-current-models-misbehave"
      - id: always-on-agents
        type: Pattern
        headline: "Always-on, scheduled agents keep spreading"
        summary: "LangChain described six patterns for agents that run for months: watching channels, goal files, shared skills, an hourly heartbeat, nightly memory consolidation and delegated sub-agents. It says half of the runs on its hosted agent service are started by a schedule. The same week GitHub added cron triggers to Copilot automations in JetBrains. Both are vendor posts for their own products, so read them as design ideas rather than evidence."
        why: "An agent that wakes itself up needs a message budget, a stop rule and a review step from the start."
        source: "LangChain and GitHub"
        date: 2026-12-19
        url: "https://www.langchain.com/blog/patterns-for-building-persistent-agents"
        links:
          - label: "Copilot for JetBrains changelog"
            url: "https://blog.github.com/changelog/2026-12-24-automations-cron-trigger-and-more-in-copilot-for-jetbrains/"

  - title: "What practitioners are saying"
    items:
      - type: Post
        headline: "Boris Cherny: Claude now writes nearly all of Anthropic's merged code"
        summary: "Cherny, who leads Claude Code at Anthropic, argues in an essay that software is approaching the point where building it is faster than planning it. He says Claude wrote a low single-digit share of merged code when Claude Code launched, and writes nearly all of it today. He adds that his team stopped long-term roadmaps as each one finished sooner than the last. These are his own claims about his own team, and he notes some projects still need heavy human steering."
        why: "Useful as a view from one fast-moving team, not as a measured industry figure."
        source: "Boris Cherny, via Simon Willison"
        date: 2026-12-23
        url: "https://simonwillison.net/2026/Dec/23/boris-cherny/"
        links:
          - label: "Cherny's essay"
            url: "https://borischerny.com/ai/2026/12/21/software-singularity.html"

  - title: "Coding-agent patterns and best practices"
    items:
      - type: Guide
        headline: "Prompting Opus 5.6: keep your prompts, retest effort, trim slow commands"
        summary: "Anthropic's guide says to keep prompts that already work on Opus 5.5 and change them only where you see a problem. Start at medium effort and try low too, because effort levels do not behave the same as on 5.5. For agentic coding it suggests a large output limit with streaming, and a system message telling the model to split and parallelise slow test runs, which cut average time by about 15% in Anthropic's tests. For commands that outlast the five-minute cache, the one-hour cache cut cost by roughly 20–25%."
        why: "Cheap changes to effort, caching and slow-command handling can matter more than a prompt rewrite."
        source: "Anthropic (Claude Platform docs)"
        date: 2026-12-21
        url: "https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6"
      - type: Guide
        headline: "Seven questions to answer before an agent goes to production"
        summary: "A LangChain checklist covers how people and systems reach the agent, what happens when a run is long or fails, and how many users it can serve at once. It also asks what the agent remembers and for whom, whose permissions it uses and where credentials live, what needs human sign-off, and how you will trace and evaluate it. It also promotes LangChain's hosted service as the way to avoid building these parts yourself."
        why: "A reusable checklist for the non-model work, whichever platform you choose."
        source: "Ishaan Lal, LangChain"
        date: 2026-12-23
        url: "https://www.langchain.com/blog/everything-you-need-to-take-an-agent-to-production"

  - title: "Examples to study"
    items:
      - type: Guide
        headline: "How to build one coding agent for a whole company"
        summary: "A walkthrough of a shared coding agent: each conversation gets its own sandbox, and a proxy attaches secrets to approved outbound requests so the agent never sees them. Middleware clones the repository and enforces policies such as blocking tokens and capping calls, and creating a pull request pauses for human approval. The example is built on LangChain's own hosted service."
        why: "Shows where credentials, policy and approval sit in a real design, which transfers to other stacks."
        source: "Ishaan Lal, LangChain"
        date: 2026-12-22
        url: "https://www.langchain.com/blog/how-to-build-a-company-coding-agent"
      - type: Guide
        headline: "Find what drives your eval scores with a simple surrogate model"
        summary: "Joel Strickland turns each trace into numbers such as tool calls, turns, errors and tokens, then trains a small model to predict an existing evaluator's score. On one chatbot's traces, long agent loops went with incomplete answers, and answers with a link scored better on user satisfaction. The findings are associations, so he suggests testing each change against a golden dataset. Code is included."
        why: "A low-cost way to find which behaviours to investigate first, without more LLM calls."
        source: "Joel Strickland, LangChain"
        date: 2026-12-21
        url: "https://www.langchain.com/blog/machine-learning-eval-scores"

  - title: "Try this weekend"
    items:
      - type: Pattern
        headline: "Compare an agent's report with its trace"
        summary: "Pick three recent agent runs that touched files, credentials or spending. For each, read the agent's final summary, then list every tool call from the trace. Note anything the summary left out. If you find gaps, add a rule or hook that logs those actions outside the agent's own report."
        why: "You learn how far you can trust summaries in your own setup."
      - type: Pattern
        headline: "Re-run five tasks at lower effort on the new models"
        summary: "Choose five typical tasks. Run each at medium effort and at low effort on the same model, and record quality, tokens and time. Keep the prompts unchanged, as the Opus 5.6 guide advises, and change only the effort setting."
        why: "You find out in an hour whether a cheaper setting is good enough for your work."

recommends: []
---
