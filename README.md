# Pi setup

A setup prompt for the [Pi coding agent](https://pi.dev). You hand `GUIDE.md` to a coding agent, and it interviews you, inspects your machine, and installs only what you approve. It works on a personal or a work machine.

## Quick start

1. Clone this repository.
2. If Pi is not installed yet, install it (see "Installing Pi" in `GUIDE.md`) or use another coding agent for the first run.
3. Start your agent in this folder and say:

   ```text
   Follow GUIDE.md to set up Pi for me. Interview me first, run the three review
   passes, and change nothing until I approve the plan.
   ```

## What the agent does

1. **Detects** your OS, shell, Node manager, network settings, and any existing Pi install. Read-only.
2. **Learns your tooling.** With your permission it scans for the tools you use (names and versions only, never secrets), or you can just tell it. It also asks about your team's systems: code host, tracker, chat, CI, observability, and so on.
3. **Interviews** you about models, preferences, extensions, packages, and integrations, using what it learned.
4. **Runs three review passes** and asks you about each finding: anything that belongs to someone else, anything that conflicts with what you already have, and anything brand new.
5. **Shows one plan** and waits for your approval.
6. **Installs** only what the plan lists, then walks through a checklist with you.
7. **Keeps it lean.** It measures what the setup adds to every request, keeps your instructions file short, and switches off what you will not use.
8. **Shows you how to grow it.** Pi is meant to be shaped by use, so the agent ends by showing you how to have Pi build what you find missing.

## What is in here

| File | Purpose |
| --- | --- |
| `GUIDE.md` | The prompt and its reference material |
| `setup-answers.example.md` | Template for saved answers |
| `.gitignore` | Keeps your answers and any credentials out of Git |
| `bundle/` (optional) | Ready-made extension source, skills, or templates, if you add them |

## Privacy

Nothing in this repository names a person or a company, and the guide tells the agent to keep it that way. Your answers are saved to `setup-answers.local.md`, which Git ignores. Your instructions file lives in your Pi profile, not here. Before you push, run `git status` and check that nothing personal is staged.
