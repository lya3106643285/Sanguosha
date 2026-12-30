# 复查第 40 至 50 批　同一事实为什么会得到不同答案

[本轮检查点](README.md) · [前 39 批的流程和机制](coverage.md) · [第 51 至 60 批](returns.md) · [逐项复核](retest.md) · [假设](ledger.md) · [章节入口](../README.md)

本段总共 64 份手工案例，接前 214 份。下文按要验证的问题选取最短路径。标为条件推导的地方，回答的是几种读法在哪里出现可见差异。相应的裁决仍待核实。

## 一　先做一次不需要长局的复查

给定主公吕蒙、忠臣贾诩、反贼何太后、内奸于吉各四张。[六枚指定手牌](../../../cases/0288-qiluan-dealt-prefix.md)就能做出下面的局部输入。其余牌序任意，别人按给定的方式配合。首轮结束，贾诩与于吉各一体力且横置。六张实物铁索都黑，[0287](../../../cases/0287-red-chain-for-weimu.md) 用红牌蛊惑、无人质疑通过贾诩的帷幕。第二轮贾诩发动乱武。

> 现在只允许换一个动作。何太后手里同一张火杀，首个目标选贾诩或于吉。两人都是最近目标。谁会活下来，谁取得分发后牌堆的第十六张？

两人都死。R43-013 保留死亡后的传导，伤害来源仍是何太后。R20-003 先认杀死，再结束当前回合。R20-033、035、037、R10-641 要求等乱武其余响应做完再查这次回合的杀死数。戚乱时原牌堆顶是第十三张，两人死亡的弃牌还不会洗回来。

| 换的那一步 | 先认下的一次杀死 | 回合截止位置 | 戚乱读取与结果 |
| --- | --- | --- | --- |
| 火杀直接对贾诩 | 何太后杀贾诩 | 第一次杀死之后，传导之前 | 只计一人。摸三，原第十六张还在牌堆顶 |
| 火杀直接对于吉 | 何太后杀于吉 | 第二次杀死之后 | 计两人。摸六，何太后拿到了原第十六张 |

复核入口是 [0293](../../../cases/0293-qiluan-second-round.md)。[0281](../../../cases/0281-one-fire-two-orders.md) 给最小的三张牌源。[0289](../../../cases/0289-qiluan-any-shuffle.md) 把后果放大成一边可以继续、另一边平局，不挑洗序。[0291](../../../cases/0291-qiluan-two-discards.md) 进一步使所有游戏牌的位置和两堆次序相同，不能再把差异归咎于死者遗牌的入弃顺序。[0292](../../../cases/0292-qiluan-challenge.md) 若第一轮有人质疑，未必有两人横置。

以下三项彼此独立。两条路都用了同一张牌。两人的死亡都由同一个人造成。只有一条路的两次杀死都发生在贾诩回合内。仅按用牌实例、伤害来源或回合结束后的存活者归类，都不能推出上表。

## 二　换一个条件，再试一次架构

| 架构问题 | 可以先从这里反驳简化 | 最早还没判定的地方 |
| --- | --- | --- |
| 选择与移动 | [0241](../../../cases/0241-book-taken-in-payment.md) 已付的红牌仍按费用处理，想取得的太平要术已被别人拿走。[0242](../../../cases/0242-book-arrives-in-payment.md) 顺序倒过来，起初不在可取区域，付完才出现 | 问道发动时要不要有一个已在指定区域的目标。[0255](../../../cases/0255-advance-gift-for-speed.md) 另问珠联时能否换神速的材料 |
| 时机是否还有机会 | [0275](../../../cases/0275-ghost-without-cards.md) 原来有牌，改判后没牌。[0276](../../../cases/0276-shadow-before-sword.md) 原来无牌，影兵后有牌。[0278](../../../cases/0278-wind-after-prevention.md) 已付过一次防止，即使剑被拆也继续弃第二张 | R55-086 省略的判定结果限 H-75，已付剑效果有 R51-106 明例 |
| 机会属于哪次 | [0245](../../../cases/0245-second-gift-of-peach.md) 曹昂分两次拿闪、桃。若先办完他的两次，王异能自救。[0246](../../../cases/0246-first-gift-of-peach.md) 先来桃时两种排序都可救 | 不同决定者与不同人次怎样交错。[0250](../../../cases/0250-deferred-discard.md) 的后续是否匹配原人次要另判 |
| 已发生点数 | [0261](../../../cases/0261-loss-beyond-zero.md) 失去二，体力值一到零，救后净差零。[0273](../../../cases/0273-substitute-ceiling.md) 上次体力四，现上限三、体力二，实际只回一 | 两点是否各有一份诈降机会。一次扣减与实际回复的读数不靠这一项 |
| 何时算结束 | [0268](../../../cases/0268-last-extra-turn.md) 额外回合有自己的记录。[0272](../../../cases/0272-curse-after-danshou.md) 只需黑咒、红顶即可分清旧胆守有没有经过回合结束时 | [0270](../../../cases/0270-listen-to-the-lion.md) 同一个结束时内窃听使体力由二到三。先读哪一刻与缺边时向前找不找分开 |
| 归还到哪一层 | [0280](../../../cases/0280-dead-luanwu-host.md) 乱武后两张杀都能洗回。[0283](../../../cases/0283-duel-before-qiluan.md) 在决斗用完与最后清牌之间只差一张，[0284](../../../cases/0284-two-cards-before-qiluan.md) 再套借刀 | R20-033 的“该事件”及它的收尾。无需用这些未决次序解释第一表 |
| 决定时知道什么 | [0295](../../../cases/0295-first-scar-can-be-seen.md) 已经看见两创，才可能在需要时回复、其余情形摸牌。[0296](../../../cases/0296-three-cards-two-demands.md) 先查四张会排除合法选择 | 由 R52-028 一枚扩到多枚，另查恰取空与移创次序。[0301](../../../cases/0301-red-scar-and-luoshen.md) 只看下家第一次洛神 |
| 谁终能轮到 | [0262](../../../cases/0262-four-suit-turns.md) 每次博图都走完，原下家仍可一直没开始。[0267](../../../cases/0267-four-suit-frontier.md) 限四枚给出留一手的条件 | 单挑牌表、初始入口和无干预须给定，[0265](../../../cases/0265-counter-the-draw.md) 一枚无懈便足以干预 |

## 三　按批次回查

每批对应的 H 只列主要新增的条件。沿用的假设从题面回查[影响表](ledger.md)。一个 I 可以是文本省略或输入不足。一个 DEC 可以被多批使用。

| 入口和逐批理由 | 问题 | 条件 | 案例 | 取舍 |
| --- | --- | --- | --- | --- |
| [40　问道的费用和效果对象](findings.md#batch-40) | I-75、I-05 | H-68 | [0238](../../../cases/0238-book-to-hand.md) [0239](../../../cases/0239-book-as-payment.md) [0240](../../../cases/0240-book-in-hand.md) [0241](../../../cases/0241-book-taken-in-payment.md) [0242](../../../cases/0242-book-arrives-in-payment.md) | [DEC-0038](../../decisions/0038-effect-object.md) |
| [41　同一张杀的两次指向](findings.md#batch-41) | I-76 | H-69 | [0243](../../../cases/0243-flash-for-silenced-hit.md) [0244](../../../cases/0244-peach-before-payment.md) [0245](../../../cases/0245-second-gift-of-peach.md) [0246](../../../cases/0246-first-gift-of-peach.md) [0247](../../../cases/0247-one-draw-two-gifts.md) | [DEC-0039](../../decisions/0039-count-and-precedence.md) |
| [42　谋溃的两种弃牌](findings.md#batch-42) | I-77 | H-70 | [0248](../../../cases/0248-sword-needs-other-target.md) [0249](../../../cases/0249-twice-one-sword.md) [0250](../../../cases/0250-deferred-discard.md) [0251](../../../cases/0251-earlier-flash.md) [0252](../../../cases/0252-axe-after-moukui.md) | [DEC-0039](../../decisions/0039-count-and-precedence.md) |
| [43　救主与神速](findings.md#batch-43) | I-78 | H-71 | [0253](../../../cases/0253-rescue-in-three.md) [0254](../../../cases/0254-rescue-again-in-three.md) [0255](../../../cases/0255-advance-gift-for-speed.md) [0256](../../../cases/0256-draw-before-speed-discard.md) [0257](../../../cases/0257-lion-and-bond.md) | [DEC-0040](../../decisions/0040-before-first-move.md) |
| [44　点数和体力差](findings.md#batch-44) | I-79 | H-72 | [0258](../../../cases/0258-lion-before-kurou.md) [0259](../../../cases/0259-two-single-losses.md) [0260](../../../cases/0260-drink-and-loss.md) [0261](../../../cases/0261-loss-beyond-zero.md) | [DEC-0035](../../decisions/0035-change-and-guard.md) |
| [45　博图与下一次回合](findings.md#batch-45) | I-80 | H-73 | [0262](../../../cases/0262-four-suit-turns.md) [0263](../../../cases/0263-four-suit-order.md) [0264](../../../cases/0264-four-suit-memory.md) [0265](../../../cases/0265-counter-the-draw.md) [0266](../../../cases/0266-one-swap-too-many.md) [0267](../../../cases/0267-four-suit-frontier.md) | [DEC-0041](../../decisions/0041-waiting-turn.md) |
| [46　回到上回合结束时](findings.md#batch-46) | I-81 | H-74 | [0268](../../../cases/0268-last-extra-turn.md) [0269](../../../cases/0269-last-skipped-turn.md) [0270](../../../cases/0270-listen-to-the-lion.md) [0271](../../../cases/0271-last-aborted-turn.md) [0272](../../../cases/0272-curse-after-danshou.md) [0273](../../../cases/0273-substitute-ceiling.md) | [DEC-0042](../../decisions/0042-last-boundary.md) |
| [47　潜袭与寒冰剑](findings.md#batch-47) | I-82 | H-75 | [0274](../../../cases/0274-qianxi-heart.md) [0275](../../../cases/0275-ghost-without-cards.md) [0276](../../../cases/0276-shadow-before-sword.md) [0277](../../../cases/0277-first-discard-draw.md) [0278](../../../cases/0278-wind-after-prevention.md) [0279](../../../cases/0279-two-ghosts-one-sword.md) | [DEC-0023](../../decisions/0023-rule-scope.md) |
| [48　戚乱的归属和牌源](findings.md#batch-48) | I-83、I-84 | H-76、H-77 | [0280](../../../cases/0280-dead-luanwu-host.md) [0281](../../../cases/0281-one-fire-two-orders.md) [0282](../../../cases/0282-reward-before-chain.md) [0283](../../../cases/0283-duel-before-qiluan.md) [0284](../../../cases/0284-two-cards-before-qiluan.md) [0285](../../../cases/0285-chase-before-qiluan.md) [0286](../../../cases/0286-weeping-before-qiluan.md) | [DEC-0043](../../decisions/0043-turn-after-death.md) |
| [49　给贾诩一条进入路径](findings.md#batch-49) | I-85 | H-78 | [0287](../../../cases/0287-red-chain-for-weimu.md) [0288](../../../cases/0288-qiluan-dealt-prefix.md) [0289](../../../cases/0289-qiluan-any-shuffle.md) [0290](../../../cases/0290-qiluan-two-snatches.md) [0291](../../../cases/0291-qiluan-two-discards.md) [0292](../../../cases/0292-qiluan-challenge.md) [0293](../../../cases/0293-qiluan-second-round.md) | [DEC-0043](../../decisions/0043-turn-after-death.md) |
| [50　珠联选择前后的牌堆顶](findings.md#batch-50) | I-86、I-87 | H-79、H-80 | [0294](../../../cases/0294-first-card-at-reveal.md) [0295](../../../cases/0295-first-scar-can-be-seen.md) [0296](../../../cases/0296-three-cards-two-demands.md) [0297](../../../cases/0297-shuffle-between-demand.md) [0298](../../../cases/0298-how-many-extra-scars.md) [0299](../../../cases/0299-bond-draws-two-peaches.md) [0300](../../../cases/0300-two-seats-two-peaches.md) [0301](../../../cases/0301-red-scar-and-luoshen.md) | [DEC-0044](../../decisions/0044-paid-top-cards.md) |

截至本表，TASK-003 的范围为 CASE-0024–0301，重要取舍 DEC-0004–0044。初稿与历史检验另计。题数、命题数和规则覆盖数不能互换。国战牌堆总量、单挑实体牌表、额外回合的开局条件、部分同窗先后和救援的重问条件仍应按相应案例复核。
