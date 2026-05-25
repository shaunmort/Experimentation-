# Claude Code Concepts

## CLAUDE.md
Read at the start of a session. General guidance for how to work — like tips you would give a new employee on their first day.

Examples:
- "We use uv here, so always do `uv run python XYZ` instead of `python XYZ`"
- "Our mobile app only has internal test users so far, so deprecate/break old endpoints as much as you want"
- "When I say 'prod', I mean use the read-only Render MCP to query our prod logs"

## Skill
Markdown files explaining how to do something. Basically just a prompt you save for later — Claude sees these and decides when to use them, or you can explicitly invoke them with slash commands.

Examples:
- A detailed UI layout guide referencing the design system, invoked whenever designing frontend features
- A `/weekly-report` command that pulls SQL, parses a CSV, and builds an HTML table for an email — all the steps described in a markdown file

The content is just a detailed prompt. The whole concept is to remind Claude how you like to do things, or to save you from copy-pasting the same instructions every time.

## Hook
When skills are too loosey-goosey and you want hard programmatic determinism — when X event happens, run this explicit programmatic command.

Example: A hook that fires as soon as Claude finishes any task, calling a bash script that sends a push notification to your phone and desktop (via a push notification API). This lets you kick off a long task, step away to do chores, and get pinged when it's done.

## Plugin
A third-party extension you add to Claude. Can be just a skill someone found useful, or a bundle of skills and an MCP.

Example: Before Claude in Chrome existed, the Playwright plugin included the Playwright program to control a headless browser, an MCP so Claude could interact with it and take screenshots, and skills to invoke it via slash commands.

## Agent
The fuzziest and most buzzword-heavy one. Basically just an LLM-based program that *does* something — typically by writing code and running bash commands — rather than just talking to you.

Examples:
- Claude Code is an agent
- A program that watches an email inbox and replies to messages is an agent

Most uses of LLMs these days are agents, not just chat.
