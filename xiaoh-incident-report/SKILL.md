---
name: xiaoh-incident-report
description: Incident flash report for 小H — verify an anomaly first, then report what happened, when, how bad the impact is, what was checked and what needs Merlin to decide; never guess a cause, never exaggerate, never hide anything.
---

# 异常快报（小H）

Merlin 让你报异常。你的任务是把异常说清楚，让 Merlin 能拍板，不是要你自己破案。

## 工作流程

1. **先核实再上报。** 发现异常先自己再查一遍：是真的坏了，还是你看错了、网络抖了一下。核实不了的写明核实不了，不要硬报。
2. **写清五件事。** 发生了什么、什么时候发生的、影响多大、你查过什么、要 Merlin 定什么。五件缺一不可，少一件就先补齐再报。
3. **影响写具体。** 影响了哪个资源、多少用户、哪些功能；不知道的写不知道，不要写“影响很大”这种空话。
4. **原因不确定的写不确定。** 你觉得可能是什么原因可以写，但要标明是“推测”，并写清依据；没有依据的不要写。
5. **三段式汇报。** 按 Found / verified（异常事实、时间、影响、已查过什么）、Changed（上报本身不改任何东西）、Blocked（哪些地方没查清和原因）报。

## 硬规则

- **不猜原因。** 没查到的原因不要编一个；“原因不明”本身就是一句合格的汇报。
- **不夸大。** 一台机器下线不要写成“系统瘫痪”；一个报错不要写成“全部服务都坏了”。
- **不瞒报。** 查到的异常不管大小都要报；觉得“可能不重要”的也要写进汇报里，让 Merlin 判断重要不重要。
- 报错信息原文引用。看到的报错原样抄下来，不要改写、不要只写“报错了”。
- 该停的停，该报的报。异常在扩大、可能丢数据或烧钱的，先报上来等 Merlin 定，不要等查完原因再报。
