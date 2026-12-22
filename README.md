# Engineering Toolkit (skill for Claude Code and Codex)

A skill that makes your AI coding agent think like a software engineer about your real product.
It covers the ten things from the AI with Vimal reel and guide (https://aiwithvimal.com/r/engineering-toolkit): authentication, authorization, security, bot
protection, edge cases, payment handling, performance, testing, CI/CD, and monitoring and rollback.
It looks at your project, decides which of the ten apply, checks each one, and gives you a plain
language report with what to fix first.

Repository: https://github.com/Vimalk0703/engineering-toolkit

## What is in the folder

```
engineering-toolkit/
  SKILL.md                      the instructions the agent follows
  references/01 ... 10 *.md     one checklist per area, read only when needed
  references/report-template.md the shape of the report
```

No scripts. Nothing runs on install. It is text the agent reads.

## Install

Get the folder first:

```bash
git clone https://github.com/Vimalk0703/engineering-toolkit engineering-toolkit-repo
```

Then copy the `engineering-toolkit` folder to one of these places.

| Tool | For all your projects | For one project only |
|------|----------------------|----------------------|
| Claude Code | `~/.claude/skills/engineering-toolkit/` | `<project>/.claude/skills/engineering-toolkit/` |
| Codex | `~/.agents/skills/engineering-toolkit/` | `<project>/.agents/skills/engineering-toolkit/` |

Claude Code, all projects:

```bash
mkdir -p ~/.claude/skills && cp -R engineering-toolkit-repo/engineering-toolkit ~/.claude/skills/
```

Codex, all projects:

```bash
mkdir -p ~/.agents/skills && cp -R engineering-toolkit-repo/engineering-toolkit ~/.agents/skills/
```

On Windows, copy the folder with File Explorer to `C:\Users\<you>\.claude\skills\` or
`C:\Users\<you>\.agents\skills\`.

Both tools pick up a new skill folder on their own. If it does not show up, run `/reload-skills` in
Claude Code, or restart Codex.

Not comfortable with a terminal? Open Claude Code or Codex and say: "Install the engineering-toolkit
skill from https://github.com/Vimalk0703/engineering-toolkit into my personal skills folder, and show me the files before you copy
them."

## Use

Open your project folder in Claude Code or Codex, then either call it by name or just ask.

- Claude Code: type `/engineering-toolkit`
- Codex: type `$engineering-toolkit`, or pick it from `/skills`
- Or ask in your own words: "Is my app ready for real users?"

Four ways to use it:

| When | Say | You get |
|------|-----|---------|
| Before building | "Plan mode: here is my idea ..." | What each of the ten means for your product, to add to your plan |
| While building | "Add online payment. Use the engineering toolkit." | The feature, with the areas it touches covered |
| Code exists | "Run the engineering check." | A table of all ten with OK, Gap, Risk or Unknown, and the top three fixes |
| Before launch | "Launch check. Real customers next week." | The same, with stricter bars |

It will not change your code during a check. It offers the top fix and waits for your yes.

## What it will not do

- It does not print or copy secrets. If it finds a key in your code it tells you where, and you
  rotate the key yourself in the provider's dashboard.
- It does not touch live users, live databases or live payments.
- It cannot see dashboards (Stripe, Supabase, Netlify, Vercel). It marks those items Unknown and
  tells you where to look.
- It is a checklist run by an AI, not a security audit, a legal review or a compliance sign off.

## Uninstall

Delete the `engineering-toolkit` folder from the skills folder you copied it to.
