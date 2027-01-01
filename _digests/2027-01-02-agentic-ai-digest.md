---
title: "This week in agentic AI"
seo_title: "Agentic AI Digest #04 · Jan 2, 2027"
issue: 4
date: 2027-01-02
covers: "Dec 26, 2026–Jan 1, 2027"
description: "Issue #04: a light New Year week about who an agent acted as, what it cost, and how one developer used coding agents to edit video."
tags: [Agentic AI, Coding Agents, Weekly Digest]
intro: "A light, holiday-shaped week with no major launches. The best reading was about accountability: whose identity an agent uses, and where the money goes."

top3:
  - type: Guide
    headline: "WEX runs every agent action under a named person's identity"
    why: "A regulated company shows how a shared MCP gateway can keep actions attributable instead of hiding behind a shared service account."
    anchor: wex-mcp-gateway
  - type: Guide
    headline: "Five questions to put a price on coding agents"
    why: "LangChain's own numbers suggest about half of agent spend never reaches a pull request, so measure cost per task before you cut anything."
    anchor: agent-roi-questions
  - type: Post
    headline: "Simon Willison on using coding agents to edit video"
    why: "A concrete, honest account of agents doing non-code work, including what went wrong and what he would not repeat."
    anchor: willison-video-agents

sections:
  - title: "Releases and innovations"
    items: []

  - title: "Trends"
    items:
      - id: attribution-and-cost
        type: Pattern
        headline: "Attribution is the theme: who acted, and what did it cost?"
        summary: "Two unrelated write-ups this week ask the same thing from different ends. WEX ties each tool call to a named person so an audit can say who did what. LangChain's engineering leader post splits agent spend by work type, team and user. Both need agent activity to carry an identity. Both are company accounts of their own setups, so treat them as design ideas, not proof."
        why: "If your agents share one login, you can neither audit their actions nor explain their bill."
        source: "AWS Machine Learning Blog and LangChain"
        date: 2026-12-29
        url: "https://www.langchain.com/blog/engineering-leaders-roi"
        links:
          - label: "WEX gateway write-up"
            url: "https://aws.amazon.com/blogs/machine-learning/how-wex-built-a-shared-identity-aware-mcp-gateway-for-people-and-agents-with-amazon-bedrock-agentcore/"

  - title: "What practitioners are saying"
    items:
      - id: willison-video-agents
        type: Post
        headline: "Coding agents as video editors"
        summary: "Simon Willison looks back on 25 short videos for his Datasette advent calendar. He used Claude Code and Codex, kept in one long conversation, to cut and fix the videos with ffmpeg. The agents looked at contact sheets of frames and waveform images to understand the footage. After a crash left a black screen recording, Claude found the original files in an app cache and he rebuilt the edit. He says a usable edit took about half an hour for five minutes of content, and that packing ten features into a few weeks was a mistake he won't repeat."
        why: "Shows agents working on a messy, non-code task, with the failure and the fix included."
        source: "Simon Willison, simonwillison.net"
        date: 2026-12-29
        url: "https://simonwillison.net/2026/Dec/29/advent-calendar-retrospective"

  - title: "Coding-agent patterns and best practices"
    items:
      - id: agent-roi-questions
        type: Guide
        headline: "Five questions to ask about coding-agent spend"
        summary: "Alexander Lunev of LangChain suggests measuring cost per completed task, with cost per merged pull request as the nearest proxy. The questions cover where the money went, what a merged PR cost, how much spend produced nothing, whether each task used the right model, and who uses agents efficiently. He says about half of LangChain's own Claude Code spend never lands in a pull request, mostly investigation work, and he treats that as a yellow flag, not a verdict. He cites an Accenture finding that about 90% of tasks did not need a frontier model, which we could not check."
        why: "A simple way to start talking about agent cost without a blunt budget cut."
        source: "Alexander Lunev, LangChain"
        date: 2026-12-29
        url: "https://www.langchain.com/blog/engineering-leaders-roi"

  - title: "Examples to study"
    items:
      - id: wex-mcp-gateway
        type: Guide
        headline: "How WEX built a shared, identity-aware MCP gateway"
        summary: "WEX, a fintech company, built a shared gateway for MCP tool servers on Amazon Bedrock AgentCore, so people and agents reach tools such as GitHub or Splunk through one controlled door. Everyone signs in through Okta, and where an action must be traced to a person, each user approves access once and their own token is used downstream. Policies are checked on every tool call, currently in log-only mode while enforcement is switched on one domain at a time. WEX reports about 6,500 users and over 20 gateways, as of December 1."
        why: "A worked example of per-user identity, separate gateways by domain and a gradual policy rollout."
        source: "Dan DeLauro, Ram Konchada and Sebastian Salomon, AWS Machine Learning Blog"
        date: 2026-12-28
        url: "https://aws.amazon.com/blogs/machine-learning/how-wex-built-a-shared-identity-aware-mcp-gateway-for-people-and-agents-with-amazon-bedrock-agentcore/"

  - title: "Try this weekend"
    items:
      - type: Pattern
        headline: "Find out whose name your agent acts under"
        summary: "List every tool or service your coding agent can reach, such as Git hosting, a database or a ticket system. For each, write down which account or token it uses and whether it is yours or shared. Mark any shared one and note what it would take to give the agent its own narrower credential."
        why: "You learn where an audit trail would go blank."
      - type: Pattern
        headline: "Tag one week of agent work by outcome"
        summary: "For a week, note each agent session as shipped, investigation, or abandoned. At the end, count how many fell in each group, and look at the abandoned ones for a pattern in the prompt or setup."
        why: "You get a rough cost-per-outcome picture without any tooling."

recommends: []
---
