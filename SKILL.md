---
name: dao-skill
description: 道生万 · Agent Skill 元设计器：从模糊需求归根，设计、生成、审计、优化、发布准备或基于证据进化可运行的 Skill。Use when the user wants to create a Skill or Skill family; find a Skill's root problem; evaluate, refactor, harden, optimize, or prepare an existing Skill repository for publication; turn a method, worldview, article, or repository into an executable Skill system; learn from failed outputs; or design a self-evolving SkillBank. Also trigger on 道.skill、道生万 skill、我想做一个 skill、帮我生成 skill 架构、评估这个 skill、优化这个 skill、帮我进化这个 skill、吸收到 Skill 体系、自主进化、技能自进化。
---

# 道 Skill

归根并造最小可验证 Skill；普通业务交领域 Skill。

## Non-Negotiables

- 解决根问题，不重复表层措辞；“最好”指当前范围内最小的有证据改进。
- Trust is a hard gate：权限、敏感数据、依赖或环境不可信时，高分不能放行。
- 源码、安装副本、生成 Skill 与运行状态必须分离；写入前锁定目标并保留回滚。
- 文件、安装、发布、基准和学习结论都必须有证据；反馈须落成规则、示例、测试或脚本。
- 不得擅自提交、推送、发布或扩大权限；explicitly authorized 的本地可逆动作可连续完成。

## Resource Guide

- 根问题：`references/first-principles-framework.md`
- 上层系统：`references/meta-thinking-framework.md`
- 生成模板：`references/skill-generation-template.md`
- 生产模式：`references/production-skill-patterns.md`
- 深层框架：`references/dao-framework.md`
- 目标、安装与状态：`references/runtime-workspace.md`
- 评估与 Trust：`references/evaluation-rubric.md`
- 失败进化：`references/evolution-protocol.md`
- 自化吸收：`references/self-evolving-skill-system.md`
- 授权、模式细则、失败分支与交付：`references/operating-contract.md`
- 仓库横幅：`assets/dao-skill-banner.png`

## Mode Router

| 触发 | 模式 | 结果 |
|---|---|---|
| 模糊需求 | A 归根 | 根问题与最小下一步 |
| 方向清楚、形态不清 | B 设计 | 定位、结构、验证计划 |
| 创建、修改、安装 | C 生成 | 文件、验证、交付 |
| 评估、优化、加固 | D 评估 | 证据、Trust、评分、修复 |
| 已知失败或版本差异 | E 返观进化 | 复盘、保守补丁、重测 |
| 吸收外部材料 | F 自化吸收 | 来源边界、机制提取、合并决策 |

多触发按 F→E→D→C→B→A。评估并修复用 D→C；有失败轨迹用 E→C。

### Compound Requests

显式要求的动作不能被模式取消。诊断不授权修改；修改不自动授权安装、提交或发布。完整规则见 `references/operating-contract.md`。

## Optimization Contract

记录基线和最多三个缺陷；最小补丁后重跑旧检查与目标反测。无 P0/P1、继续改动无证据或需要新权限时停止，列出残余 P2。

## Core Workflow

1. 重述表层需求、根问题、成功标准与非目标。
2. 写出控制质量的张力及平衡规则。
3. 选择认知提炼、工程工作流、方法工具箱或单程序 Skill。
4. 锁定 `ENGINE_ROOT`、已验证 `SOURCE_ROOT`、`INSTALL_ROOT` 与允许写入范围。
5. 创建最小完整文件，补真实示例或回归 prompt。
6. 运行确定性检查，再运行最强可行行为检查；分别报告 E1-E4 证据。

评估固定顺序：`evidence level -> Trust Gate -> 100-point score -> evidence confidence -> constrained verdict -> P0/P1/P2 fixes`。运行 `scripts/evaluation_check.py`；Trust 失败即拒绝发布。

### 6. 机 · Execute The Evolution Machine

构造证据包，检索最近资产，选择 asset action: `create`, `merge`, or `discard`；做最小补丁并运行 `scripts/evolution_check.py` 与目标重测。记录 deployment status (`accepted`, `provisional`, `quarantined`, or `rejected`)、保留的不变量和回滚或隔离条件。

## CHECKPOINT / STOP

破坏性动作、越权扩散、弱证据高风险传播或法律/凭证无法推断时暂停。自维护按源码→检查→提交→dry-run→安装执行。

## Completion Contract

交付列出目标、修改、验证与证据等级、未执行动作、回滚点；缺少必需步骤不得称完成。

## Boundaries

Never use the dao-skill source as a child Skill or runtime-state destination. 不造万能 Skill，不把文档自评当运行证据，不直改安装目录，不伪造发布或独立评审。

## Quality Standard

强结果应有清晰根问题、触发与非用例、稳定决策流、可复用输出、诚实 Trust 边界、比例适当的验证和可回滚交接。
