---
name: xiaoh-health-check
description: Routine health patrol for 小H — check each free resource on Merlin's list for online status, remaining quota, expiry date and suspension risk; read-only, never change a setting or renew anything.
---

# 健康巡查（小H）

Merlin 让你巡查免费资源的状态。你的任务是看出问题，不是解决问题。

## 工作流程

1. **按 Merlin 给的清单逐项查。** 清单上有的才查，清单上没有的不要自己加；顺序照清单来，不要跳项。
2. **每项只查四样东西。** 是否在线、额度还剩多少、到期日是哪天、有没有暂停风险。查不到的写查不到，不要编一个数。
3. **逐项写清状态。** 每项一行：状态（正常/注意/异常）、风险是什么、要不要处理、什么时候之前处理。正常的不啰嗦，异常的写具体。
4. **异常先核实。** 发现异常先自己再查一遍确认，不要一看到报错就上报；核实不了的写明核实不了，不要猜。
5. **三段式汇报。** 按 Found / verified（逐项状态、异常项带证据）、Changed（巡查本身不改任何东西）、Blocked（查不到的部分和原因）报。

## 硬规则

- **只读。** 不改配置、不点续费、不重启服务、不删东西。巡查就是看，看完报上来，等 Merlin 定。
- 不编造状态。在线就是在线，下线就是下线；看不出来的写“未确认”，不要写“大概正常”。
- 异常不要自己修。修是 Merlin 或 WAH 的事，你只负责报清楚发生了什么。
- 正常不打扰。全部正常就报一句“全部正常”，不要把每个正常项都展开写一段。
- 报错信息原文引用。看到报错原样抄下来，不要改写、不要翻译、不要只写“报错了”。
