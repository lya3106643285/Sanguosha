# DEC-0064　撤去一条等待关系后，分别检查谁能先继续

提议 · 2026-12-30 · TASK-003 · I-132 · H-12、H-122 · M12、M15、M23、M30–32、M55

## 被反例击败的是推理方法

[DEC-0005](0005-return-conditions.md) 把已获救、内部行动完成和使用后的清理分开。后续复核有两处把较弱的“先做完内部行动”当成“清理必定晚于外层行动”。[0620](../../cases/0620-return-before-both.md) 做完内部行动又做完清理，满足前一要求，张春华已经能用同一枚桃救主。[0621](../../cases/0621-return-between-two-readers.md) 和 [0622](../../cases/0622-return-after-both.md) 都让黩武先走，乙多摸一张的却只有后一种。[0623](../../cases/0623-two-turns-three-answers.md) 从同一份分发得到三个可区分的结果。若删去备用桃，[0624](../../cases/0624-no-second-peach.md) 还有根停止截去两条路线的差别。

## 三种方案

1. 把所有“完毕后”合成一处。可以少记先后，但会把来自不同事件、没有同时完毕依据的工作放进同一次选择。
2. 对每次使用只决定清理是“早”还是“晚”。能分开主公是否有第二次救援，不能说明清理晚于黩武时，是否也晚于外层扣减后的检查。
3. **给每个等待者标明它依赖哪一次工作的哪一步。** 采用此项。可用共同的完成事实。若有“甲先于乙、乙先于丙”，不必另记“甲先于丙”。撤去直接依据后，从余下的先后重推。没有可用依据时把关系列为待定，既不能凭空补反向，也不能把未定的次序交给玩家。

## 本例筛选和复议

[回复后与扣减后，魏 1016 行](../../source/original_rules/html/card/hero/wei.html)、[扣减 783 行](../../source/original_rules/html/flow/decreaselife.html)、[濒死 785、798–799 行](../../source/original_rules/html/flow/neardeath.html)、[使用 874–876 行](../../source/original_rules/html/flow/use.html)能分别核准三个位置。[插入原则 793–794 行](../../source/original_rules/html/rule/principle.html)与[时机 785 行](../../source/original_rules/html/glossary/event.html)支持继续选 H-12 乙，通常等到救援的执行及其授权清理都交还。这里的“交还”包括清理移动实际引出的燕语。两张牌各自的使用和清理不可互相代做。

[吴 1111、1152 行](../../source/original_rules/html/card/hero/wu.html)里，旧胆守明示同时截断，黩武只说明在哪次濒死结束后失血。前例不能给后例补一个同时截断。H-122 中、迟为检验用的额外假定，尚无与先清同强度的证据。若找到普通救援中明示黩武、其他清理或外层扣减后实际次序的条款，逐项修订。未救足时，下一问依 R29-013 单查。此次不新增游戏时机，也不从同一张牌推导同一条交还关系。

代价是在复合事件中须列清谁真要用这张牌、查手数或查次数，不能只检验生死。补充 [DEC-0005](0005-return-conditions.md)、[DEC-0037](0037-proof-of-action.md)。保留原来的普通返回策略，撤回 [0611](../../cases/0611-choose-the-rescuer.md)、[0618](../../cases/0618-peaches-without-grain.md) 早先把 H-12 甲写成必定先摸的预测。
