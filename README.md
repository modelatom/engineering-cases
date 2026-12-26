# AI 工程案例（公开版）

> 上海触浪智能科技有限公司的 AI 工程案例。**正文与图表在官网，本仓库提供索引、摘要与可复现材料**；每个案例都可直接点开官网全文。

**案例库入口**：https://console.modelatom.cn/ai-cases.html ｜ 全部案例（含工程案例）：https://console.modelatom.cn/cases.html

## 已公开案例（8 个）

| # | 案例 | 工具链 | 官网全文 |
|---|---|---|---|
| AI-01 | 五节臂汽车起重机 · 主臂静力学计算平台与 Adams 动力学 | Abaqus、Adams、Gmsh | [查看](https://console.modelatom.cn/ai-case-01.html) |
| AI-03 | 电驱系统热管理正向设计与仿真 | Abaqus、ANSYS、COMSOL、StarCCM+、MATLAB | [查看](https://console.modelatom.cn/ai-case-03.html) |
| AI-04 | Dymola 与 Amesim 整车热泵系统对标复现 | Dymola、Amesim、TIL Suite、MATLAB | [查看](https://console.modelatom.cn/ai-case-04.html) |
| AI-06 | 某型多路阀「图证逆向」工程 | FreeCAD、CAD / B-rep、Amesim | [查看](https://console.modelatom.cn/ai-case-06.html) |
| AI-09 | 油冷电机三维喷油冷却与温升分析 | STAR-CCM+、Gmsh、SpaceClaim、Python、AMESim | [查看](https://console.modelatom.cn/ai-case-09.html) |
| AI-10 | 座舱气流与乘员热舒适预测 | 三维 CFD、Gmsh、人体热模型、Python | [查看](https://console.modelatom.cn/ai-case-10.html) |
| AI-11 | 制动热衰退分析与千组仿真数据 | STAR-CCM+、AMESim、Python | [查看](https://console.modelatom.cn/ai-case-11.html) |
| AI-12 | 叶片泵振型分析与 520 工况标定 | Abaqus、AMESim、Python | [查看](https://console.modelatom.cn/ai-case-12.html) |

## 每个案例提供什么

- **官网全文**：问题、约束、方法论主线、AI 证据卡、结果图与数据（链接直达）；
- **本仓库**：案例摘要、工具链、关键做法（见 `cases/` 目录）；
- **可复现材料**：输入样例与脚本随案例逐步补充（结构见 [TEMPLATE.md](TEMPLATE.md)）。

## 发布节奏

- 首批 8 个 AI 案例已公开；其余案例（AI-02 / 05 / 07 / 08 及工程案例）按 [CONTRIBUTING.md](CONTRIBUTING.md) 的授权与脱敏检查逐个补充；
- 以后**新案例先发官网、同步登记到本仓库**，保持索引实时。

## 发布原则

1. **授权先行**：客户名称、车型、零部件、模型、工艺参数，无书面授权不出现；
2. **脱敏**：数据用合成样例或聚合统计，路径、账号、内网地址一律清除；
3. **可复现**：给得出环境版本、输入、脚本与结果校验方式；
4. **有出处**：结论标注对应证据；官网与仓库口径一致。

## 许可

- 代码脚本：MIT（见各案例 LICENSE-notes）；
- 案例文字与图表：© 上海触浪智能科技有限公司，转载请注明出处。
