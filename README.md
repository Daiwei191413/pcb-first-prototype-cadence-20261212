# Cadence电路设计一条龙工作流 Skill

2026-12-12 升级版。覆盖电路方案、OrCAD Capture 原理图、Allegro 封装与 PCB 布局布线，以及 Gerber、NC 钻孔核验和嘉立创打样准备。

- [Skill 入口](pcb-first-prototype/SKILL.md)
- [下载完整 ZIP](pcb-first-prototype_Cadence_2026-12-12.zip)

## 本版升级

- 收录近期的原理图保存重开检查、关键回路预布局试走、布线收尾和双面装配图模板。
- 增加 [Allegro 约束回读](pcb-first-prototype/references/layout-optimization.md#布线约束与实际生效值) 与 [关键网络取证记录](pcb-first-prototype/assets/design-review.md#关键网络与回路记录)，用于核对网络在目标层实际生效的规则和布线后的回流证据。

使用时解压整个 pcb-first-prototype 目录，放到支持本地 Skills 的工具所用目录下，调用 $pcb-first-prototype。Cadence 原生操作依赖本机相应软件和许可。项目证据与固定库的本机引用按用户环境核对，封装交接按需配合已安装的 pcb-footprint-handoff。
