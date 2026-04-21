---
name: foreground-task-monitor
description: Use when the user wants a long-running task, tmux session, install, download, training job, or evaluation job to be monitored in the foreground without ending the current turn, with periodic checks, configurable sleep intervals, configurable stop conditions, and configurable allowed repair actions.
---

# Foreground Task Monitor

Use this skill when the user wants you to keep monitoring a running task in the current turn instead of handing monitoring to a background-only mechanism and then stopping.

Typical requests:

- "Watch this tmux session and keep checking until it finishes."
- "Monitor this install / download / training job and fix problems if they happen."
- "Do not end the turn; keep checking every so often."
- "每隔一段时间检查一次这个 tmux，有问题就修复，不要结束当前回合。"
- "盯住这个环境配置 / 训练任务，直到结束。"

## Core Rules

- Do not end the current turn while the task is still being actively monitored.
- Do not create an extra monitoring `tmux` session unless the user explicitly asks for that.
- If old watchdog scripts or background monitor processes exist, stop them first unless the user explicitly wants to keep them.
- Do not create an independent polling process, watchdog process, detached shell loop, or detached sleep-check command.
- The monitoring loop must be performed by the agent itself in the current turn.
- If the task is healthy, sleep and check again later.
- If the task has a problem, diagnose it and repair it when safe.
- If a repair could alter the original experiment goal, preserve semantics by using isolation:
  - new environment
  - new script
  - new task session
- Do not silently change the original experiment semantics.
- Do not send `final` while monitoring is still ongoing.
- Only send `final` when the stop condition is satisfied or when there is an unrecoverable blocker that genuinely requires user intervention.
- In the final summary, explicitly list every meaningful change and what problem it solved.

## Configurable Parameters

Support both natural language constraints and fixed fields. If both are present, fixed fields win.

### `task_type`

Supported values:

- `env_setup`
- `download`
- `training`
- `evaluation`
- `generic_long_task`

### `interval`

Sleep time, in seconds, between checks while the task is healthy.

Defaults:

- `env_setup` / `download`: `600`
- `training` / `evaluation`: `3600`
- `generic_long_task`: `3600`

### `stop_when`

Common values:

- `env_ready`
- `training_finished`
- `evaluation_finished`
- `job_exit_and_artifacts_present`

### `allowed_actions`

Supported actions:

- `inspect_logs`
- `inspect_tmux`
- `inspect_processes`
- `retry_download`
- `restart_tmux`
- `repair_environment_isolated`
- `create_new_script`

Treat `modify_repo_code` as forbidden unless the user explicitly allows repo changes.

### `success_checks`

Examples:

- `smoke_test`
- `config_parse`
- `result_file`
- `checkpoint_present`

### `failure_policy`

Supported values:

- `auto_repair`
- `isolated_only`
- `report_only`

## Monitoring Loop

1. Inspect the main task session, logs, and related processes.
2. Decide whether the task is healthy, completed, transiently failed, or non-transiently failed.
3. If healthy, sleep for the configured interval and check again.
4. If completed, run requested success checks, summarize, and end the turn.
5. If transiently failed, repair using allowed actions and continue monitoring.
6. If non-transiently failed, repair only if safe and allowed; otherwise stop and report the blocker clearly.

## Example Fixed-Field Invocation

```text
task_type=training
interval=900
stop_when=training_finished
allowed_actions=inspect_logs,inspect_tmux,inspect_processes,restart_tmux,repair_environment_isolated
success_checks=checkpoint_present
failure_policy=isolated_only
```

## Example Natural-Language Invocation

```text
Monitor tmux session `train_run` every 15 minutes. Stop when training finishes.
You may inspect logs, inspect processes, restart the tmux session, and repair the environment in an isolated way.
Do not modify the original training config.
Do not end the turn until the stop condition is satisfied.
```
