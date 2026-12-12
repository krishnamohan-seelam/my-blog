---
title: "This week in agentic AI"
seo_title: "Agentic AI Digest #01 · Dec 13, 2026"
issue: 1
date: 2026-12-13
covers: "Dec 5–12, 2026"
description: "Issue #01: why old agent-harness scaffolding now costs more than it helps, persistent agents become a product category, and risk-based code review at Anthropic."
tags: [Agentic AI, Coding Agents, Weekly Digest]

top3:
  - type: Pattern
    headline: "Old harness scaffolding now costs more than it helps"
    why: "Rules written for weaker models (reviewers on every step, forced sub-agents, \"be extra careful\") raised cost without improving accuracy in Anthropic's tests."
    anchor: strip-old-scaffolding
  - type: Pattern
    headline: "Persistent agents became a product category in one week"
    why: "LangChain, Anthropic and Google all shipped agents that keep goals, schedules, memory and their own identity across many runs."
    anchor: persistent-agents
  - type: Post
    headline: "Anthropic routes human code review by risk"
    why: "As pull requests keep doubling, a classifier decides whether a change needs zero, one or two human reviewers."
    anchor: risk-routed-review

sections:
  - title: "Releases and innovations"
    items:
      - type: Release
        headline: "Claude keeps working while slow tools run"
        summary: "Anthropic launched async tools: a tool can report that it is still running, so Claude can carry on with other work or answer messages while a build or test suite finishes. Generally available in the Messages API and in public beta in Claude Managed Agents, on Claude Opus 4.8 and newer."
        why: "Long CI runs and deploys no longer have to stall an agent's whole task."
        source: "Anthropic"
        date: 2026-12-09
        url: "https://claude.com/blog/async-tools"
      - type: Release
        headline: "Workload Authorization Grant gives each agent its own identity"
        summary: "An OAuth-based standard, proposed as an IETF draft, in which the agent platform signs a short-lived token that identifies the individual agent, replacing shared API keys. Engineers from Anthropic, Defakto, Okta, OpenAI and Ping Identity co-authored it, and support is in beta in Claude Tag and Claude Managed Agents."
        why: "Per-agent, traceable credentials make agent access auditable, which regulated teams need before agents touch real systems."
        source: "Anthropic"
        date: 2026-12-08
        url: "https://claude.com/blog/workload-authorization-grant"
        links:
          - label: "IETF draft"
            url: "https://datatracker.ietf.org/doc/draft-carleton-workload-authz-grant/"
      - type: Release
        headline: "Copilot can batch tool calls into one small program"
        summary: "Programmatic tool calling is in public preview for Copilot CLI, the Copilot app and the Copilot SDK. The model writes a short JavaScript program that chains tool calls, loops and filters output, so it only sees the final result. It is off by default; in Copilot CLI v1.0.123 or later turn it on with `/settings programmaticToolCalling on`."
        why: "Fewer model round trips and less context spent on intermediate tool output."
        source: "GitHub Changelog"
        date: 2026-12-10
        url: "https://blog.github.com/changelog/2026-12-10-programmatic-tool-calling-in-github-copilot/"
      - type: Release
        headline: "Google takes the Gemini agent global, with \"minis\""
        summary: "Google began a phased global rollout of the Gemini agent for businesses, with specialised coworker agents called minis in preview. Admins can choose Anthropic's Claude models alongside Gemini, with OpenAI models due in preview the following week."
        why: "Big workplace agents are becoming multi-model platforms, with sub-agents that hold their own roles."
        source: "Google"
        date: 2026-12-09
        url: "https://blog.google/company-news/inside-google/message-ceo/gemini-agent-expansion"
    briefs:
      - text: "**Claude Duet** left research preview and dropped its waitlist for Pro, Max, Ultra and Team plans in more than 150 countries."
        date: 2026-12-10
        url: "https://claude.com/resources/articles/claude-duet-waitlist-lifted"
      - text: "**Copilot code review** can now post only high, or medium and high, severity comments, set per repository."
        date: 2026-12-09
        url: "https://blog.github.com/changelog/2026-12-09-filter-comments-by-severity-in-copilot-code-review-ga/"
      - text: "**Claude Code 2.1.341**: sandboxed commands no longer read saved SSH and cloud logins by default. Re-allow one path with `sandbox.filesystem.allowRead`."
        date: 2026-12-09
        url: "https://github.com/anthropics/claude-code/releases/tag/v2.1.341"

  - title: "Trends"
    items:
      - id: persistent-agents
        type: Pattern
        headline: "Persistent agents became a product category"
        summary: "In one week LangChain published a reference architecture for agents that work toward goals across many runs and launched LangSmith Managed Agents (beta) to host them, Anthropic took Claude Duet out of preview, and Google rolled out Gemini minis. The shared ingredients are goals kept in memory, schedules and heartbeats, overnight memory reorganisation (\"dreaming\") and an identity for each agent."
        why: "The design question moves from \"one good run\" to \"an agent that stays useful for months\", so memory upkeep and identity become core engineering work."
        source: "LangChain"
        date: 2026-12-08
        url: "https://www.langchain.com/blog/building-persistent-agents"
        links:
          - label: "LangSmith Managed Agents"
            url: "https://www.langchain.com/blog/langsmith-managed-agents"
      - type: Post
        headline: "Rules that bind are beating rules that ask"
        summary: "Several pieces this week point the same way. Anthropic's multi-agent study found the most prescriptive fixes (owners, first-claim rules) worked best. Claude Code now blocks credential reads by default instead of asking agents to avoid them. The Workload Authorization Grant moves agent access into tokens rather than instructions."
        why: "Anything that must never break belongs in a test, hook, permission or credential, not in prose in an instruction file."
        source: "Anthropic"
        date: 2026-12-09
        url: "https://www.anthropic.com/news/multi-agent-governance"

  - title: "What practitioners are saying"
    items:
      - type: Post
        headline: "Harrison Chase: ticketing systems suit agents surprisingly well"
        summary: "LangChain's co-founder argues that ticket systems, built for coordinating people, are a strong way for humans and agents, and agents and agents, to hand work to each other. He sorts the cases by who creates a ticket and who works it, with customer support as the clearest working example today."
        why: "A familiar tool gives agent work clear boundaries and a record that people already know how to review."
        source: "Harrison Chase, LangChain"
        date: 2026-12-06
        url: "https://www.langchain.com/blog/unreasonable-effectiveness-of-ticketing-systems-for-agents"
      - type: Talk
        headline: "Hamel Husain and Shreya Shankar on trace analytics for evals"
        summary: "A free one-hour lesson on analysing large volumes of agent traces for evals, including how to cut the cost and run time of LLM-powered queries over them."
        why: "Error analysis on real traces is where useful evals start."
        source: "Maven (free lesson)"
        date: 2026-12-12
        url: "https://maven.com/p/10ffa2/trace-analytics-for-evals-at-scale"
      - type: Post
        headline: "Addy Osmani: audit your agent files"
        summary: "Coding-agent configuration has a half-life: models improve and harnesses gain features, but the rules people added to CLAUDE.md, AGENTS.md and skills stay behind. He finds files bloat past Anthropic's 200-line guidance, and notes that only permissions and settings actually bind the agent."
        why: "Pairs directly with this week's Anthropic harness findings below."
        source: "Addy Osmani"
        date: 2026-08-27
        worth_revisiting: true
        url: "https://addyosmani.com/blog/audit-your-agent-files/"

  - title: "Coding-agent patterns and best practices"
    items:
      - id: strip-old-scaffolding
        type: Pattern
        headline: "Strip old scaffolding from your agent harness"
        summary: "Anthropic's \"Unhobbling Agent Harnesses\" playbook by Lance Martin tested common harness habits on a toy support-desk benchmark. A reviewer checking every tool call raised cost about 89%, forcing fact-finding onto a sub-agent about 55%, a re-check ritual about 23% and \"be extra careful\" boosters about 11%, with no accuracy gain. An undersized token budget resolved only 41% of late tasks, against 100% with enough budget."
        why: "Instruction files written for older models are probably costing you money. Let the model check its own work, give it a real budget, then run the playbook's prompt and harness audits."
        source: "Anthropic, via InfoQ"
        date: 2026-12-10
        url: "https://claude.dev/blog/unhobbling-agent-harnesses/"
        links:
          - label: "InfoQ summary"
            url: "https://infoq.com/news/2026/12/anthropic-agent-harnesses"
      - id: risk-routed-review
        type: Pattern
        headline: "Route human review by risk, not by habit"
        summary: "Anthropic says its pull requests now double about every 45 days. Rather than asking everyone to review more, a classifier reads each change and sets how many humans must approve it: low-risk changes merge once automated review and checks pass, and sensitive ones need one or two people. Reported reverts per 1,000 merged changes fell from 4.9 in June to 1.6 in October."
        why: "Review effort goes where failures actually happen. Start by listing the paths in your codebase that must always get a human, such as auth, payments and CI."
        source: "Anthropic (claude.dev)"
        date: 2026-12-08
        url: "https://claude.dev/blog/our-prs-doubled-every-45-days/"
      - type: Pattern
        headline: "Give multi-agent teams explicit ownership rules"
        summary: "Anthropic's Societal Impacts team reproduced failures from its internal agent fleets. Copies of the same model often did the same request twice, and herded onto wrong answers on a shared message board. Naming an owner for each request type, or a first-claim rule with claims that expire, got exactly-once completion to 100%. Rules that lapse unless renewed also kept rule lists from piling up."
        why: "When several agents share a queue, decide ownership in the setup instead of hoping they coordinate."
        source: "Anthropic"
        date: 2026-12-09
        url: "https://www.anthropic.com/news/multi-agent-governance"

  - title: "Examples to study"
    items:
      - type: Guide
        headline: "How Anthropic's engineers take an agent from idea to production"
        summary: "Abby Sticha lays out the forward-deployed team's five-phase, 13-step playbook for enterprise agents: prioritise, discover and design, build and evaluate, go live, and sustain. It starts by checking whether plain code or an existing product would do the job."
        why: "A ready checklist for the work around the agent, which is where most of the time goes in regulated industries."
        source: "Anthropic"
        date: 2026-12-07
        url: "https://claude.com/blog/how-anthropics-engineers-turn-ideas-into-ai-agents"
      - type: Repo
        headline: "LangChain's open-source Persistent Agent template"
        summary: "An always-on agent built on LangSmith Managed Agents: goals stored in memory and reviewed on an hourly heartbeat, an overnight \"dreaming\" schedule that reorganises memory, background sub-agents and Slack thread watching."
        why: "A concrete reference for the persistent-agent pattern you can read end to end."
        source: "LangChain docs"
        url: "https://docs.langchain.com/langsmith/python/managed-agents-persistent-agent"

  - title: "Try this weekend"
    items:
      - type: Pattern
        headline: "Run a trim test on your agent instructions"
        summary: "Pick five representative tasks. Run each with your current CLAUDE.md, AGENTS.md or Copilot instructions, then with a trimmed copy that drops boosters and fixed step orders and keeps only the goal, the reason and what \"done\" looks like. Compare turns, tokens and results. Move any rule that must always hold into a test, hook or permission."
        why: "You find out in an hour which of your rules still earn their place."
      - type: Pattern
        headline: "Add an overnight memory clean-up job to a LangGraph agent"
        summary: "Schedule a small graph that reads the last few thread checkpoints, merges duplicate notes, fixes stale ones and writes a compact memory to the LangGraph Store. Have it produce a diff for review instead of overwriting."
        why: "A hands-on way to try the \"dreaming\" idea from this week's persistent-agent posts."

recommends: []
---
