# 前台任务监控提示词模板

```text
请不要结束当前回合。你需要以前台长驻方式监控一个正在运行的任务，直到满足终止条件才输出最终总结并结束会话。

监控对象：
- 主任务会话：<填入 tmux 会话名、命令或主任务标识>
- 相关日志：<填入日志路径，若有>

默认规则：
- 不要启动额外的监控 tmux
- 如果已经存在后台 watchdog、后台监控脚本或旧监控进程，先停掉它们
- 只保留主任务会话，并持续监控它
- 不要把监控交给后台后立刻结束当前回合
- 不要创建任何独立的轮询进程、watchdog 进程、独立的 sleep-check 循环，来代替你自己监控
- 监控循环必须由 agent 本体在当前回合里亲自执行；你可以在两次检查之间 sleep，但不能把循环交给另一个进程
- 不要启动任何持续运行的 shell 循环，例如 `while true; do ... sleep ...; done`
- 如果任务正常运行，就 sleep 一段时间后再次检查
- 如果发现问题，先诊断，再在安全时修复
- 如果修复可能偏离原实验目标，必须使用隔离方式修复，例如新环境、新脚本、新会话
- 在满足终止条件之前，不要输出 final

可配置参数：
- task_type=<env_setup|download|training|evaluation|generic_long_task>
- interval=<秒数>
- stop_when=<终止条件>
- allowed_actions=<逗号分隔动作列表>
- success_checks=<逗号分隔检查项>
- failure_policy=<auto_repair|isolated_only|report_only>

如果同时给出自然语言约束和固定字段，以固定字段为准。
```
