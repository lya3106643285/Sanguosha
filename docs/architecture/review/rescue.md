# 第 81 至 90 批　一次获救以后，为什么还不能放心

[任务检查点](README.md) · [第 71 至 80 批](choices.md) · [调整理由](findings.md) · [假设影响](ledger.md) · [规则流程](../flows.md)

## 一　从一张黑桃七看最短的分歧

给主公程普一把朱雀羽扇、三张决斗、一张铁索和黑桃 7 普通杀。乙标曹操替他接三次决斗，程普都不再打杀，自己只余一血。铁索横置曹操和丙标张飞。最后那张普通杀有两种转成火杀的办法。请分别追到丙第二次受伤以后。[0591](../../../cases/0591-first-turn-same-three-hits.md) 是四人分发、摸牌与全部牌位。

| 查看什么 | 疠火①转火 | 羽扇①转火 |
|---|---|---|
| 为什么能打两人 | 疠火② | 疠火② |
| 乙受一点后 | 奸雄取走黑桃 7 | 相同 |
| 传导及后一个人次 | 丙先被传导一点，再直接受一点 | 相同 |
| 余牌 | 甲空手、乙两手、丙丁各四，堆 144、槽一、弃七 | 每枚位置相同 |
| 接下来是否还会失去一点体力 | 会。全桌无救，主公死亡 | 不会。主公仍一血 |

即使知道“此杀受疠火影响”也无法区分两列。[DEC-0063](../../decisions/0063-conversion-and-target-count.md) 让改变使用牌面和增加目标的两项依据各自可查。[0595](../../../cases/0595-lose-the-ability-after-choosing.md) 先失去技能也补不回这个差别。[0598](../../../cases/0598-same-fire-without-a-card.md) 再把黑桃 7 改成陈宫送来的杀，这次造成伤害的虚拟火杀没有实体，手里的黑桃 7 从未用掉。同样能出现这两列。

## 二　一条反例怎样逼着我们再改一次

### 先做不依赖争议解释的一局

[0553](../../../cases/0553-first-turn-before-the-wine.md) 第一轮，主公张飞一血、银月枪、黑酒。普通杀扣到零。他自救使用黑酒，枪问张角。张角打闪，雷击横置的步练师。她死时追忆张飞，给三杀并回复一点。选择铁索时有没有把张飞也横置，决定了他能否等到手里的酒。

1. 只横置步练师。主公已被追忆救到一，原酒照自己的使用继续，是否再到二按 H-27。
2. 同时横置主公。步练师的濒死已结束，她受的雷伤才传给主公。一血又扣到零。新一次求救无人可救，主死。普通杀、酒、闪都来不及清。[0550](../../../cases/0550-alive-before-wine.md) 的结论不依赖原酒还能不能多回一点。

这里最早的区别在于**主公先前已到过一**。旧的酒还在，新一份濒死要从当前回合者重新问。[0551](../../../cases/0551-new-dying-old-response.md) 让已经放弃一次的人在新次拿桃救主，能分清应当重用哪一段。[DEC-0061](../../decisions/0061-rescued-and-hit-again.md) 把首次达到的事实和仍待交还的响应分开。

### 增加一层，让先前的解释遇上限制

把主公换风于吉。[0560](../../../cases/0560-two-guns-four-seats.md) 原酒先用枪问吕蒙，吕蒙没打闪到零。于吉再蛊惑黑杀为桃，第二枪才问张角。步练师死后，吕蒙**还在等那张桃**。R40-061 的“在另一人的濒死内再扣”仍可能适用。乙已经被追忆救到一，会不会退出这个限制，底本没有直接举例。

按这个限制贯穿吕蒙整次求救试算，结果很自然。主公从一扣到零，当时不重新求桃。先把桃给吕蒙，等酒回来，主公也回一。若只试到这里，会误以为不需要再给这次扣减交代后续。

### 多加一名小乔就不够了

[0568](../../../cases/0568-two-chains-in-five-seats.md) 改五人，按 R45-013 给主公多一点上限，并在行动里补上一刀。步练师的雷伤先传主公，再传小乔，小乔把自己的一点转移给主公。主公早已重置，不妨碍被选作天香的受益人。现在他实际负一，体力值零，若能走到天香会摸四张。旧酒回来才到零。原先那次求救已首次获救，**还有哪一次在处理第二次落到零以后的事**？

[DEC-0062](../../decisions/0062-which-rescue-still-answers.md) 撤回“整段压住、退出后也不用补判”作为默认。下面的补法是待判的规则解释。把真桃放到天香将摸到的牌里，只改一张就能逐个区别。完整取牌位置见 [0570](../../../cases/0570-how-late-is-too-late.md)。

| 追忆没有桃，天香预定有几张 | 首次回正即解除限制，再扣立刻问 | 吕蒙获救后、旧酒前补问 | 原酒交还以后另开新问 |
|---|---|---|---|
| 一张 | 主死，尚未到小乔 | 主死，一张只回到零 | 主活，用掉一张 |
| 两张 | 主死，仍没到小乔 | 主活，用掉两张 | 主活，留一张 |

[原文 R40-061](../../../source/original_rules/md/glossary/flow.md) 没有写两种补问从哪里产生。前一列则要说明为什么吕蒙还没获救时，先回正过的主公就能不再受限制。不能让参与者在牌桌上自己挑一列。[0573](../../../cases/0573-transfer-first-scan-later.md) 反换小乔的位置可再消掉一次扣减。

## 三　其他可单独检验的结果

- [0537](../../../cases/0537-counting-real-rescue-choices.md) 在 H-12 乙下，只变夏侯氏在每次入弃后的给牌，实际六十一条终路中二十条能让同一枚桃救足四点。并非等可能。[0540](../../../cases/0540-give-back-the-wine.md) 把古锭刀和进攻者喝过的酒放进来。
- [0545](../../../cases/0545-two-swapped-rescuers.md) 在谁都没死时订好的末席，恰好可能在他使用的桃生效前死去。[0548](../../../cases/0548-a-new-end-passed-start.md) 则只失去原末席，响应者本人活，已经过位的人即使追忆摸到桃也不能绕回。
- [0575](../../../cases/0575-old-wine-different-drinker.md) 第二次受伤的人换成程普本人，旧次醇醪何时解除无效仍重要。[0586](../../../cases/0586-a-peach-for-the-next-patient.md) 已经用鬼道取得判定桃，先救步练师则主公死，把桃留给主公则活。这个对照避开 H-117。
- [0600](../../../cases/0600-the-extra-target-comes-first.md) 陈宫点名要杀曹操，程普却可把陈宫本人加作额外目标。额定选谁和谁先结算是两套判断。[0605](../../../cases/0605-only-the-dragon-forbids-it.md) 青龙的明令禁止另选不能移给所有技能。

## 四　十批原题

| 批次与理由 | 问题 | 主要条件 | 原题 | 相关决定 |
|---|---|---|---|---|
| [81　业炎的两名读者](findings.md#batch-81) | I-120、I-05 | H-10、H-12、H-115 | [0526](../../../cases/0526-two-edges-of-one-cost.md) [0527](../../../cases/0527-a-four-suit-deal.md) [0528](../../../cases/0528-first-move-or-second.md) [0529](../../../cases/0529-only-the-red-six.md) [0530](../../../cases/0530-same-peach-two-points.md) [0531](../../../cases/0531-too-late-for-the-first-seat.md) [0532](../../../cases/0532-before-damage-not-before-loss.md) [0533](../../../cases/0533-life-or-discard-witness.md) | [DEC-0060](../../decisions/0060-two-cost-observers.md) |
| [82　一枚桃的四次使用](findings.md#batch-82) | I-121 | H-12 乙，撤 H-115 | [0534](../../../cases/0534-one-peach-four-uses.md) [0535](../../../cases/0535-a-first-round-fire.md) [0536](../../../cases/0536-which-seat-can-still-help.md) [0537](../../../cases/0537-counting-real-rescue-choices.md) [0538](../../../cases/0538-late-cleanup-count.md) [0539](../../../cases/0539-one-too-many-hits.md) [0540](../../../cases/0540-give-back-the-wine.md) [0541](../../../cases/0541-the-wine-has-an-owner.md) [0542](../../../cases/0542-who-can-guarantee-four.md) | [DEC-0005](../../decisions/0005-return-conditions.md) |
| [83　给桃的人先死](findings.md#batch-83) | I-122 | H-116 | [0543](../../../cases/0543-shooter-dies-before-peach.md) [0544](../../../cases/0544-seat-after-dead-healer.md) [0545](../../../cases/0545-two-swapped-rescuers.md) [0546](../../../cases/0546-enough-before-reasking.md) [0547](../../../cases/0547-shooter-kills-last-seat.md) [0548](../../../cases/0548-a-new-end-passed-start.md) [0549](../../../cases/0549-another-judgement-color.md) | [DEC-0018](../../decisions/0018-return-from-rescue.md) |
| [84　获救后再入](findings.md#batch-84) | I-123 | H-117 | [0550](../../../cases/0550-alive-before-wine.md) [0551](../../../cases/0551-new-dying-old-response.md) [0552](../../../cases/0552-a-peach-among-three.md) [0553](../../../cases/0553-first-turn-before-the-wine.md) [0554](../../../cases/0554-failed-scar-before-the-wine.md) [0555](../../../cases/0555-first-turn-second-scar.md) [0556](../../../cases/0556-two-matching-scars.md) [0557](../../../cases/0557-scar-or-peach-first.md) [0558](../../../cases/0558-scar-after-a-full-return.md) | [DEC-0061](../../decisions/0061-rescued-and-hit-again.md) |
| [85　两次银月枪](findings.md#batch-85) | I-124 | H-118 | [0559](../../../cases/0559-one-more-dying-between.md) [0560](../../../cases/0560-two-guns-four-seats.md) [0561](../../../cases/0561-a-zero-with-a-witness.md) [0562](../../../cases/0562-whose-peach-during-the-relay.md) [0563](../../../cases/0563-no-recovery-before-the-relay.md) [0564](../../../cases/0564-let-the-first-gun-ask.md) [0565](../../../cases/0565-without-an-outer-peach.md) [0566](../../../cases/0566-outside-the-other-rescue.md) | [DEC-0061](../../decisions/0061-rescued-and-hit-again.md) |
| [86　旧酒也不够了](findings.md#batch-86) | I-125 | H-118、H-119 | [0567](../../../cases/0567-second-hit-before-one-wine.md) [0568](../../../cases/0568-two-chains-in-five-seats.md) [0569](../../../cases/0569-peaches-before-and-after.md) [0570](../../../cases/0570-how-late-is-too-late.md) [0571](../../../cases/0571-wine-after-a-spent-rescue.md) [0572](../../../cases/0572-one-redirection-less.md) [0573](../../../cases/0573-transfer-first-scan-later.md) [0574](../../../cases/0574-when-does-the-old-period-end.md) | [DEC-0062](../../decisions/0062-which-rescue-still-answers.md) |
| [87　程普先救谁](findings.md#batch-87) | I-126 | H-117 | [0575](../../../cases/0575-old-wine-different-drinker.md) [0576](../../../cases/0576-brewing-before-the-first-relay.md) [0577](../../../cases/0577-one-farewell-too-few.md) [0578](../../../cases/0578-save-the-brewer-instead.md) [0579](../../../cases/0579-peach-before-thunder.md) [0580](../../../cases/0580-let-someone-else-save-first.md) [0581](../../../cases/0581-whose-actual-wine.md) | [DEC-0061](../../decisions/0061-rescued-and-hit-again.md) |
| [88　改判获得的桃](findings.md#batch-88) | I-127 | 可避 H-117 | [0582](../../../cases/0582-red-with-one-wine-left.md) [0583](../../../cases/0583-one-stock-in-both-worlds.md) [0584](../../../cases/0584-choose-not-to-shoot.md) [0585](../../../cases/0585-change-the-weapon-after-the-choice.md) [0586](../../../cases/0586-a-peach-for-the-next-patient.md) [0587](../../../cases/0587-reprice-the-first-wine.md) [0588](../../../cases/0588-one-more-observer-of-the-peach.md) [0589](../../../cases/0589-two-colors-three-controllers.md) | [DEC-0056](../../decisions/0056-observations-across-histories.md) |
| [89　黑桃七变火](findings.md#batch-89) | I-128 | 可避 I-40 | [0590](../../../cases/0590-one-slash-two-converters.md) [0591](../../../cases/0591-first-turn-same-three-hits.md) [0592](../../../cases/0592-lost-only-once.md) [0593](../../../cases/0593-already-fire.md) [0594](../../../cases/0594-no-actual-damage-either-way.md) [0595](../../../cases/0595-lose-the-ability-after-choosing.md) [0596](../../../cases/0596-when-the-discard-matters.md) [0597](../../../cases/0597-a-fan-is-not-a-label.md) | [DEC-0063](../../decisions/0063-conversion-and-target-count.md) |
| [90　指定额定人以后](findings.md#batch-90) | I-129 | H-120 | [0598](../../../cases/0598-same-fire-without-a-card.md) [0599](../../../cases/0599-a-first-round-command.md) [0600](../../../cases/0600-the-extra-target-comes-first.md) [0601](../../../cases/0601-death-of-the-questioner.md) [0602](../../../cases/0602-two-counters-zero-material.md) [0603](../../../cases/0603-two-distance-clauses.md) [0604](../../../cases/0604-no-substitute-for-the-required-target.md) [0605](../../../cases/0605-only-the-dragon-forbids-it.md) | [DEC-0063](../../decisions/0063-conversion-and-target-count.md) |
