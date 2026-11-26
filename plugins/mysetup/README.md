# MySetup

[mysetup.ai](https://mysetup.ai) keeps your agent skills the same everywhere you work, and is a community for sharing how people work with AI. This plugin connects your agent to it: your skills come with you, and your setup page stays current.

## Install

In Claude Code, run:

```
/plugin marketplace add mysetupai/mysetup-skills
/plugin install mysetup@mysetup-skills
```

The first time a skill uses the mysetup.ai connection, your agent opens a sign-in page in your browser. You choose what the agent may do there.

## Included skills

- update-my-setup: notices a lasting change to how you work with AI, offers once to note it, and saves a private draft for you to review.
- compare-setup: reads someone else's public setup and says what is different and worth trying.

## The connection

The plugin connects to `https://mysetup.ai/mcp`.

- **Your skills.** In agents that support Skills over MCP, the connection serves the skills in your MySetup library and in the groups you follow, with nothing installed on that machine. They stay private to your account unless you share them.
- **Your setup.** A setup is your public page about the agents, models, skills and connections you rely on. Five tools find public setups, read a setup, save a private draft, preview a draft, and publish or withdraw.

Saving never publishes. Your agent saves a private draft and gives you a review link. Your page changes only after you have seen that exact version and said yes.

## Scope

This plugin contains two skills and one remote connection. It has no hooks, no background processes and runs no commands on your computer. What your agent writes into a draft is stored on mysetup.ai under your account. See the [privacy notice](https://mysetup.ai/privacy).

Help: https://mysetup.ai/support

Source: https://github.com/mysetupai/mysetup-skills
