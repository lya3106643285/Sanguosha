# TASK-001 第一轮语义构建与架构验证

2026-12-12 · 方案 B 五批复核完成 · [任务书](../../../task/01-第一轮语义构建与架构验证.md) · [最终审计](reports/audit.md) · [修订建议](reports/revisions.md)

**最新检查点**　完成 P8。给定输入下可以推出普通响应、历史及假设视图、伤害转移和连环等局部轨迹。两处 S3 分别涉及改图后的返回位置与跨层终止时的清理。普通开局发牌、完整胜负和特殊模式衔接存在资料缺口。未改冻结设计，未引入其他底本。

## 从问题进入证据

- 看结论与限制，先读[机制分级](coverage/evidence.md)、[假设及撤销范围](assumptions/README.md)和[问题与最小反例](issues/README.md)。
- 按原文检索，查[55 页清单](inventory/README.md)、[武将](inventory/heroes.md)、[技能](inventory/skills.md)、[游戏牌](inventory/cards.md)、[实体牌](inventory/pieces.md)，再按 R 或 S 进入[逐条证据](coverage/clauses.md)或[技能主要机制](coverage/skills.md)。
- 按架构检索，查[冻结能力](baseline/README.md) → [反查](coverage/reverse.md) → [机制和依赖](coverage/README.md)。[流程点名](coverage/windows.md)只供查找。
- 重演时先取[预期与固定输入](derivations/expectations.md)，再读[模型](model/README.md)、[案例目录](../../../cases/README.md)、[通则补测](derivations/supplement.md)和[技能分支](derivations/branches.md)。例如 R15-150 → S15-144 → M25 → CASE-0004 → I-06/H-02。

## 批次检查点

批次|完成内容|阻塞、回查和续点
---|---|---
[一](reports/01.md) P0–1|冻结差异、原行去向、双向索引|国战明细 110 与标称 109，I-01
[二](reports/02.md) P2–3|角色、区域、假设读、合法性、费用、移动|I-03/04/05，H-01
[三](reports/03.md) P4–5|流程目录和三组对局输入|G0 缺发牌，G″ 仅 H-03 可达主死亡，未裁赢家
[四](reports/04.md) P6–7|62 牌文、435 技能代入、组合删减与修正|I-06–12，H-02/04，普通杀闪回归见 0003 末
[五](reports/05.md) P8|逐项对账、反查假设、综合审计|175 个同文技能未单推，低等级与未检分支见分项表

## 续作

当前没有已启动的后续批次。优先讨论 I-06 与 I-11 的最小约定。撤销假设时按影响表重跑相应局部输入，旧证据与修正并存。只有获得新的授权才修改冻结架构、换用或补充底本、扩展研究或进入实现。
