# Foreground Task Monitor

[中文 README](./README.md)

Reusable prompt templates and a Codex skill for monitoring long-running tasks in the foreground, without ending the current turn before a stop condition is met.

## Repository Layout

- `skill/SKILL.md`: Codex skill definition
- `docs/prompt-template.en.md`: English prompt template
- `docs/prompt-template.zh-CN.md`: Chinese prompt template
- `examples/`: ready-to-copy examples

## Quick Start

1. Copy the content from `skill/SKILL.md` into your Codex skills directory if you want to install it as a local skill.
2. Copy one of the prompt templates from `docs/`.
3. Fill in the task session, logs, stop condition, and allowed actions.
4. Send the prompt to the agent and keep the current turn open until the stop condition is satisfied.

Minimal example:

```text
Monitor tmux session `train_run` every 15 minutes. Stop when training finishes.
You may inspect logs, inspect processes, restart tmux, and repair the environment in an isolated way.
Do not modify the original training config.
Do not end the turn until the stop condition is satisfied.
```

## Install As A Local Skill

```bash
mkdir -p ~/.codex/skills/foreground-task-monitor
cp skill/SKILL.md ~/.codex/skills/foreground-task-monitor/SKILL.md
```

## Usage Notes

- This workflow forbids delegating monitoring to a detached watchdog or polling loop.
- Sleeping between checks is allowed; offloading the loop to another process is not.
- If a repair might change experiment semantics, use an isolated environment, script, or session.
- The final summary should list all meaningful repairs and what each one fixed.

## When To Use

Use this workflow when you want the agent to:

- keep the current turn open
- actively monitor a long-running task
- periodically inspect logs, tmux, or processes
- repair safe failures without changing experiment semantics

Typical targets:

- environment setup
- downloads
- training runs
- evaluation runs
- long inference jobs

## How To Use

1. Install or copy `skill/SKILL.md` into your Codex skills directory.
2. Start the long-running task normally, preferably inside a named `tmux` session.
3. Copy a prompt from `docs/prompt-template.en.md` or `examples/`.
4. Fill in the session name, log paths, stop condition, and allowed actions.
5. Send the prompt to the agent.

## Recommended Prompt Style

Prefer specifying:

- the exact tmux session name
- one or more log paths
- a clear stop condition
- what repairs are allowed
- whether repo code changes are forbidden

## Safety Model

- Foreground monitoring means the agent itself owns the loop.
- Sleeping between checks is allowed.
- Detached monitoring loops are not allowed.
- If a repair could affect semantics, isolate it.

## Advanced Example

```text
Monitor tmux session `eval_run` every 10 minutes. Stop when evaluation finishes and the result file exists.
You may inspect logs, inspect tmux, inspect processes, and restart the tmux session if it crashes.
If environment repair is needed, do it in an isolated environment only.
Do not modify repo code.
```
