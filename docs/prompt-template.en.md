# Foreground Task Monitor Prompt Template

```text
Do not end the current turn. You must monitor a running task in the foreground and only send the final response after the stop condition is satisfied.

Target:
- Main task session: <tmux session name, command, or other primary task identifier>
- Related logs: <log paths, if any>

Default rules:
- Do not create an extra monitoring tmux session
- If there are existing background watchdogs or old monitoring processes, stop them first
- Keep only the main task session and monitor it directly
- Do not hand off monitoring to a background-only mechanism and then stop the turn
- Do not create any independent polling loop, watchdog process, or detached sleep-check command to replace your own monitoring responsibility
- The monitoring loop must be executed by the agent itself in the current turn. Sleeping between checks is allowed; delegating the loop to another process is not
- Do not start any long-running shell loop such as `while true; do ... sleep ...; done`
- If the task is healthy, sleep for a while and then check again
- If there is a problem, diagnose it and repair it when safe
- If a repair could change the original experiment goal, preserve semantics by using isolation, such as a new environment, new script, or new session
- Do not send a final response before the stop condition is satisfied

Configurable parameters:
- task_type=<env_setup|download|training|evaluation|generic_long_task>
- interval=<seconds>
- stop_when=<stop condition>
- allowed_actions=<comma-separated actions>
- success_checks=<comma-separated checks>
- failure_policy=<auto_repair|isolated_only|report_only>

If both fixed fields and natural-language constraints are present, fixed fields take priority.
```
