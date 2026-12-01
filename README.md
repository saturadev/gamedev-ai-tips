# gamedev-ai-tips

A skill for Claude Code and other agents that read `SKILL.md`: twelve working rules for making games with AI coding
agents, in Unity or any other engine. The agent follows them itself and corrects your requests when they break one:
ask it for code comments, a time estimate or how hard something is, or name a fix before anyone knows the cause, and it
shows a better version before it starts.

1. Start from the problem, not the frame
2. No code comments
3. Deep research for every complex feature
4. No decisions before research
5. Rough first, then better
6. Several variants, you pick
7. No time estimates
8. Every task gets its own approach
9. When corrections pile up, restart
10. Polish at the limit
11. Find anomalies with code, not by reading
12. No difficulty words

## Three more tips for you

These are about how you work, so they are not in the skill.

**Every word in a prompt matters.** How you write the prompt changes the result a lot. Give the problem, the symptom,
an ask to find out why, and a quality bar. Don't hand the agent a ready-made solution.

```
players say the character sometimes falls through the floor after a jump. find out why and make it f**king great
```

**Turn on code mode.** In Claude Code, use code mode and MCP servers with an exec mode. The agent then batches its
actions into one script instead of one tool call per action: six actions in one request instead of six.

**Keep auto-compact on.** In Claude Code, open `/config` and check that Auto-compact is on. When the context fills
up, the session summarizes itself and keeps going instead of stopping in the middle of a long task.

## Install

Tell your coding agent:

```
Install the skill from https://github.com/saturadev/gamedev-ai-tips
```

For the agent: copy the `gamedev-ai-tips/` folder into the skills folder (Claude Code: `~/.claude/skills/` for all
projects, or `.claude/skills/` in one project). It then loads on its own, or with `/gamedev-ai-tips`.

## License

MIT
