# V0.4 的哪些说法要改，哪些经得住反例

[回到本轮](README.md) · [初稿十二项取舍](../changes.md) · [按问题查依据](findings.md) · [条件和撤回范围](ledger.md) · [设计总纲](../../三国杀规则引擎-V0.4-事件语义与完整推演.md)

**结论。** 保留“一切皆事件”。递归展开、一次推进一处、时机在边上、不可改写旧事实和局部插入、跳转，在已检验的范围内仍能使用。真正要动的是这些约定里**读哪一次、从谁取证、何时交还、能断言多强**。没有一题需要把武将姓名写进通用推进步骤。这里比较的是初稿与修订稿，不能从有限案例断定它们已能给全部规则唯一裁决。

## 1　先看四个会给错答案的地方

| 先照原句或最直接的解释走 | 第一处走错 | 修订后用什么再试 |
| --- | --- | --- |
| “届时没有此来源就不再触发” | 糜夫人移除后已经没有原技能，按原句不问闺秀②。R12-480、R33-009 正是在移除后才给机会。这一条原有的全称断言被推翻 | 读取移除事件保存的前一刻来源与本次离开，决定仍在离开后。若先被断肠去技则没有该依据。穿心、存嗣两条路及反例见 [0048](../../../cases/0048-outgoing.md)、[0169](../../../cases/0169-empty-armor.md)、[DEC-0010](../../decisions/0010-presence-and-source.md) |
| 按死亡后状态“消失”，在死者本人技能资格检查前一并清空 | 一点体力步练师被武魂直接杀死，若先抹去缠怨，会多一次追忆。R40-080 明禁。错在消失的执行时点 | 先据该时刻的体力与限制处理死者本人的资格。改成两点、普通扣至零，结果又不同。不把外部所有修正一并延长。[0116](../../../cases/0116-curse-at-death.md)、[0117](../../../cases/0117-curse-return.md)、[DEC-0021](../../decisions/0021-death-eligibility.md) |
| 把扣减流程中的插入当作濒死唯一入口，或把恢复外层理解成重新激活外层人 | 前者使左慈换掉旧不屈时没有濒死，R10-230 明说体力未变仍进入。后者让内层已死的角色重复求救 | 按具体事件建立进入依据。返回只找原等待位置，再查已经获救、仍在等救、死亡或根已停。[0058](../../../cases/0058-no-deduction.md)、[0100](../../../cases/0100-paused-recovery.md)、[0101](../../../cases/0101-paused-death.md)、[DEC-0011](../../decisions/0011-rescue-basis.md)、[DEC-0018](../../decisions/0018-return-from-rescue.md) |
| 只按当前询问是否用过技能检查濒死限制 | 银月枪让另一人濒死。原来的醇醪已在使用后受限，原濒死还在等。若只查新人的次数就会让本应死亡的主公获救 | 把无效的对象记在那一项技能上，截止条件指向建立它的濒死。若先退出再发连环，即使还在同一张杀中也已可用。[0149](../../../cases/0149-wine-suspended.md)、[0150](../../../cases/0150-wine-next.md)、[DEC-0025](../../decisions/0025-disabled-until.md) |

第一行直接反驳旧句。其余各行排除对旧表或简写的具体解释。初稿中关于保留既有事实、按事件读值的原则本来就容许更精细的答案。下列各项同样区分补充条件与实际推翻。

## 2　十二项取舍逐项复核

| 项目 | 本轮留下的定义 | 改动的理由、反向检验及余项 |
| --- | --- | --- |
| A01 值与身份 | **保留并加明细。** 一枚牌、一次入区、一次使用、一次取得、一份效果分别可追。身份交换即使类别没变也有真实动作 | [0180](../../../cases/0180-judgement-return.md) 同一枚杀两度成为同次判定的牌，纳蛮依据变，改判次数没重开。[0192](../../../cases/0192-identical-rebels.md) 两反互换仍耗限定技。若简化后分不出这两处就撤销简化 |
| A02 原子边界 | **保留至多一次共同发布。** 联合选定、开始、一同可见、每项做完分别求证。同次决定可收多人的私有输入 | [0027](../../../cases/0027-fae.md) 先后改变能否补堆，[0028](../../../cases/0028-cost-death.md) 排除已被取走还再次支付。[0210](../../../cases/0210-later-loss-first.md) 否决“扣牌到亮牌不能插入”。H-07、H-10 仍为各题限定。[DEC-0005](../../decisions/0005-return-conditions.md)、[DEC-0034](../../decisions/0034-joint-choice.md) |
| A03 条件和属性 | **收紧当前问题。** 发动可行、决定目标、支付、效果能否做完、执行时复核分别提问。声明才能明置时须真走到该事件 | [0041](../../../cases/0041-huanshi.md) 不能提前筛掉后来打不出的牌，[0042](../../../cases/0042-aocai.md) 不能借菜单获知堆顶，[0167](../../../cases/0167-summon-view.md) 阵法试算只改自身明置结果，[0168](../../../cases/0168-summon-blocked.md) 仍受祸水限制。[0145](../../../cases/0145-false-skill-cycle.md) 伪帝无需自指。[DEC-0008](../../decisions/0008-choice-and-observation.md)、[DEC-0028](../../decisions/0028-reveal-moments.md) |
| A04 展开 | **保留按需展开，删除任何有限牌数会封顶的预期。** 位置只展开当前一层，等待可以继续增长 | [0154](../../../cases/0154-duel-two-cards.md) 同一张决斗单目标可打出任意多次，[0158](../../../cases/0158-retaliation-depth.md) 则令未交还伤害任意多。两者都能主动停。[DEC-0026](../../decisions/0026-finite-use.md)、[DEC-0027](../../decisions/0027-pending-depth.md)。未要求实际存储必须等量增长 |
| A05 时机 | **保留边及进度，补足单位。** 同一边有多少次进入、每次进入有多少机会、多个证据给几次机会均单独检查 | [0184](../../../cases/0184-two-rides.md) 两铁骑与一次激昂，[0186](../../../cases/0186-two-kills.md) 两杀死与一次连破，[0032](../../../cases/0032-two-yanyu.md) 两份燕语。[0197](../../../cases/0197-two-skips.md)、[0199](../../../cases/0199-delayed-skips.md) 验证连续阶段的间隔。合计的适用范围见 [0185](../../../cases/0185-pooled-allowance.md)、[DEC-0029](../../decisions/0029-counting-evidence.md) |
| A06 插入与改图 | **补足交接。** 位置可保留、失效、新建。已确定的名单不按后来距离重选。共同摸牌以前只交还修正段，后续仍有来处 | [0033](../../../cases/0033-roster.md) 解烦与慷忾反向，[0034](../../../cases/0034-draw.md) 好施、英姿只合成一次实际摸。[0052](../../../cases/0052-returning-player.md) 换角不自动转交，[0053](../../../cases/0053-successor.md) 藏机有明确交接。H-05 暂未遇到必须合并两项在等的独立权利的明例。[DEC-0004](../../decisions/0004-dependent-positions.md)、[DEC-0006](../../decisions/0006-questions-at-boundaries.md) |
| A07 推进和退出 | **补双向核对。** 从退出者向下查保留，从尚未结束者往回查原返回处。没有落点就停在该项 | [0045](../../../cases/0045-spear.md)、[0046](../../../cases/0046-last-wine.md) 指出旧胆守列明的范围并不逐一覆盖中间打出、用牌前段和等酒。[0047](../../../cases/0047-turnless.md) 无当前回合时不会结束下一回合。普通结束后的排序争议另见 [0065](../../../cases/0065-harvest-order.md)、[0095](../../../cases/0095-fire-rescue.md)。[DEC-0009](../../decisions/0009-interrupted-work.md) |
| A08 读值 | **细化被比较的集合与观察时间。** 同一假设视图也要说明是否包含候选自身。完整事实、决定者已看到的经过及实际可操作范围分开 | [0024](../../../cases/0024-projection.md) 判重不能自挡，也不能全读真实区。[0085](../../../cases/0085-bow.md) 付弓后反能杀近人。[0193](../../../cases/0193-blind-identity.md) 两种隐藏输入各有成功路，无共同办法。[0195](../../../cases/0195-known-then-hidden.md)、[0196](../../../cases/0196-known-not-selectable.md) 见过和有权指定的差别。[DEC-0016](../../decisions/0016-target-domain.md)、[DEC-0031](../../decisions/0031-decision-history.md)、[DEC-0032](../../decisions/0032-entry-evidence.md) |
| A09 结果关系 | **增加取得的具体依据。** 一张牌曾经造成伤害、对当前目标直接造成、仍可取得原牌是三个命题 | [0089](../../../cases/0089-returned-fire.md) 绕回同一人仍非本次直接造成，[0094](../../../cases/0094-duel-actor.md) 决斗使用者受伤仍可直接造成。[0104](../../../cases/0104-dragon-judgment.md)、[0105](../../../cases/0105-dragon-bid.md)、[0106](../../../cases/0106-dragon-exchange.md) 同一枚飞龙的实处与用途反复变化。[DEC-0007](../../decisions/0007-card-history.md)、[DEC-0013](../../decisions/0013-selection-and-delivery.md)、[DEC-0017](../../decisions/0017-damage-origin.md)、[DEC-0019](../../decisions/0019-redirect-and-repeat.md) |
| A10 顺序 | **限制每次定序的范围。** 各自确定起点、方向、参与人、截止与是否已过。响应看哪次请求，合法的唯一选择仍留下决定 | [0114](../../../cases/0114-burn-history.md) 上一个作出选择者后来可死亡。[0135](../../../cases/0135-late-retrial.md) 已过座是否回访仍有 H-41。[0140](../../../cases/0140-failed-proxy.md) 内层失败对外部的影响仍有 H-44。[0205](../../../cases/0205-arrows-direction.md)、[0206](../../../cases/0206-judgement-direction.md) 成立的顺序在嵌套里相反。[DEC-0020](../../decisions/0020-choice-result.md)、[DEC-0024](../../decisions/0024-response-return.md)、[DEC-0033](../../decisions/0033-local-direction.md) |
| A11 持续与失效 | **修正来源绝对条件。** 具备能力、已触发、离开后才获得的一次资格、正在持续的限制和进入实际截止时机分开 | [0048](../../../cases/0048-outgoing.md)、[0049](../../../cases/0049-array.md) 给出两种相反来源要求。[0082](../../../cases/0082-lion-before-effect.md)、[0083](../../../cases/0083-mount-placement.md) 的装备起点仍依 H-22。[0125](../../../cases/0125-double-turnover.md)、[0126](../../../cases/0126-wind-before-turn.md) 表明名额经过未必到回合开始。[0149](../../../cases/0149-wine-suspended.md)、[0150](../../../cases/0150-wine-next.md) 则直接作用到另一人的生死。[DEC-0010](../../decisions/0010-presence-and-source.md)、[DEC-0015](../../decisions/0015-equipment-lifetime.md)、[DEC-0022](../../decisions/0022-turn-boundaries.md)、[DEC-0025](../../decisions/0025-disabled-until.md) |
| A12 解释边界 | **增加命题的适用范围。** 区分没给信息、条件分支、可重复、没有有限出口、策略是否能兑现。引用名单不能代替授权 | [0127](../../../cases/0127-discard-to-supply.md)、[0132](../../../cases/0132-soldier-use.md)，一张名单多给，另一张漏给。R20-007 的排他限制仍有效。[0187](../../../cases/0187-closed-judgement.md) 与 [0190](../../../cases/0190-one-card-break.md) 仅换一枚，同一阶段的全称结论翻转。[DEC-0023](../../decisions/0023-rule-scope.md)、[DEC-0030](../../decisions/0030-no-finite-exit.md)、[DEC-0031](../../decisions/0031-decision-history.md) |

## 3　把修订带回初稿的十三题

这里做的是**沿指定依赖重查**。下表列出保留的事实、需要另加的条件和重开的第一处，不把每一个既有分支都算成本轮新试题。

| 最初的题 | 重查什么 | 保留与限制 |
| --- | --- | --- |
| [0011](../../../cases/0011-targets.md) 流离与求援 | [0184](../../../cases/0184-two-rides.md)、[0182](../../../cases/0182-twice-given.md) 比同人两次和同次多证据 | H-05 下未换项保留原进度，转入的人次不倒走。不能因同一人得同盾就合并两次慷忾 |
| [0012](../../../cases/0012-windows.md) 同窗、响应 | [0137](../../../cases/0137-nested-defense.md)、[0139](../../../cases/0139-second-lord.md)、[0175](../../../cases/0175-two-dodges.md)、[0151](../../../cases/0151-second-gift.md) | 不可回到本次已过的技能层。新的请求另有机会。旧仁心第二次是否被禁仍为 I-13 |
| [0013](../../../cases/0013-moves.md) 同时操作 | [0027](../../../cases/0027-fae.md)、[0040](../../../cases/0040-guzheng.md)、[0077](../../../cases/0077-empty-slot.md)、[0121](../../../cases/0121-farewell-suits.md) | 燕语只取实际余牌，入己槽失手不等于失去拥有。法恩抢在何时见到哪张牌不升为通则 |
| [0014](../../../cases/0014-exits.md) 跨层完毕 | [0045](../../../cases/0045-spear.md)、[0046](../../../cases/0046-last-wine.md)、[0047](../../../cases/0047-turnless.md) | 原例列明的酒诗、巨象及不再传导仍保留。换成未点名的打出、求救时不能从原例机械推广 |
| [0015](../../../cases/0015-composition.md) 改图后截断 | [0029](../../../cases/0029-reset.md)、[0091](../../../cases/0091-blade-and-capture.md)、[0103](../../../cases/0103-return-to-origin.md) | 原三支没有新增的等待用酒和濒死时读横置，保留原 H-05、H-06 限定。传导与原伤害的来源关系分别问 |
| [0016](../../../cases/0016-reads.md) 情境读数 | [0024](../../../cases/0024-projection.md)、[0075](../../../cases/0075-chase-window.md)、[0085](../../../cases/0085-bow.md) | 视图和同一张闪的多次移动成立。假设读数不能漏算派生距离，外层禁止追杀不能自动给内层 |
| [0017](../../../cases/0017-future.md) 未来与循环 | [0025](../../../cases/0025-return.md)、[0107](../../../cases/0107-recast-cycle.md)、[0187](../../../cases/0187-closed-judgement.md)、[0190](../../../cases/0190-one-card-break.md) | 特殊放回仍需 H-09。另有合法传回的无出口局面，撤 H-09 不再能消去所有重复证据 |
| [0018](../../../cases/0018-game.md) 两回合 | [0188](../../../cases/0188-lightning-prefix.md)、[0201](../../../cases/0201-predeal.md)、[0202](../../../cases/0202-initial-gain.md) | H-08 从分发后起算。补入发放前牌序不改变已给定的 162 枚去向。主公死亡仍立即停，未推出胜者 |
| [0019](../../../cases/0019-reveal.md) 国战声明 | [0036](../../../cases/0036-cost-role.md)、[0167](../../../cases/0167-summon-view.md)、[0171](../../../cases/0171-deduction-eligibility.md)、[0172](../../../cases/0172-pearl-scars.md) | 明置和声明有真实作用。神智的弃牌集合、召唤的试算和不屈的前值各有独立条件 |
| [0020](../../../cases/0020-nested.md) 嵌套死亡 | [0097](../../../cases/0097-suspended-hit.md)、[0100](../../../cases/0100-paused-recovery.md)、[0101](../../../cases/0101-paused-death.md) | 交还原等待位置，保留插入造成的死亡和已救结果。相同回合与相同濒死不能混为一谈 |
| [0021](../../../cases/0021-cost.md) 业炎 | [0028](../../../cases/0028-cost-death.md)、[0096](../../../cases/0096-dying-chain.md)、[0105](../../../cases/0105-dragon-bid.md) | 能在救援时读取横置，能在拼点同亮前丢失已选牌。两者都不足以排定业炎两种费用的全部边 |
| [0022](../../../cases/0022-movement.md) 移动与寄存 | [0079](../../../cases/0079-cargo.md)、[0080](../../../cases/0080-cargo-payment.md)、[0081](../../../cases/0081-cart-returns.md)、[0109](../../../cases/0109-gift-cycle.md) | 目的地改写不抹去动作。粮与木牛可分别被问，同一装备回到同一人后的限次范围仍依 H-21 |
| [0023](../../../cases/0023-delayed.md) 延时牌 | [0024](../../../cases/0024-projection.md)、[0026](../../../cases/0026-stranded.md)、[0134](../../../cases/0134-which-luxun.md)、[0191](../../../cases/0191-lightning-challenge.md) | 同一实体的新置入不能沿用原后段。若抵消后仍在区而原后段已完，缺的是合法清理或新授权，不能凭身份生成新流程 |

## 4　用第 36 至 50 批再试一次

以下用另一批局面复查初稿。第 36 至 39 批见[前表](coverage.md)，第 40 至 50 批见[续表](traces.md)。

| 初稿的取舍 | 复查后增加的要求 | 不能据此断言的事 |
| --- | --- | --- |
| A01、A09 | [0236](../../../cases/0236-identical-peaches.md) 两枚同面桃只能拿原来那一枚作依据。[0281](../../../cases/0281-one-fire-two-orders.md) 同一次火杀的两次杀死各查自己的期间，[0291](../../../cases/0291-qiluan-two-discards.md) 连各区游戏牌的排列也相同 | 不能按整张牌搬运它下面的全部事实，也不要求每一处都复制全部历史 |
| A02、A03 | [0219](../../../cases/0219-declared-suit.md)–[0223](../../../cases/0223-same-transfer-cause.md) 一次“并”可能仍有能做的部分。[0255](../../../cases/0255-advance-gift-for-speed.md)、[0296](../../../cases/0296-three-cards-two-demands.md) 所问的是哪批材料已经要用。[0225](../../../cases/0225-watch-and-name.md) 的观察可先给同一决定使用 | 不主张所有联合费用能分开支付，也不把珠联将来可能摸的张数加入现在的足额门槛 |
| A04、A06 | [0262](../../../cases/0262-four-suit-turns.md) 一项已经插到前面且能正常做完，它结束时又有新项出现。[0265](../../../cases/0265-counter-the-draw.md) 对手可改变下一项 | 不能从待行项有穷推出每个人终会轮到，亦未证明单挑起手可达 |
| A05、A10 | [0245](../../../cases/0245-second-gift-of-peach.md)、[0250](../../../cases/0250-deferred-discard.md) 分开比较按人和按人次，[0275](../../../cases/0275-ghost-without-cards.md)–[0276](../../../cases/0276-shadow-before-sword.md) 说明机会到达前资格可以双向变化 | R55-090 没给跨所有技能、角色、反复人次的总次序 |
| A07、A11 | [0215](../../../cases/0215-increase-before-healing.md) 威重可在回复前触发根停。[0272](../../../cases/0272-curse-after-danshou.md) 检验经过哪个结束时。[0280](../../../cases/0280-dead-luanwu-host.md) 杀死已经停止记入回合，晚到的牌仍能在该回合结束后被洗走 | [0283](../../../cases/0283-duel-before-qiluan.md) 的最外牌清理先后、[0286](../../../cases/0286-weeping-before-qiluan.md) 的燕语延续没有由乱武决定 |
| A08 | [0218](../../../cases/0218-different-derived-change.md) 变化可能不改变计算结果，[0261](../../../cases/0261-loss-beyond-zero.md) 实际失去二不等于眼前体力差，[0270](../../../cases/0270-listen-to-the-lion.md) 在同一具名时机还能看到两个值 | 不能给所有变化规定一律只读入口或一律读末值 |
| A12 | [0293](../../../cases/0293-qiluan-second-round.md) 不靠洗牌，[0289](../../../cases/0289-qiluan-any-shuffle.md) 不挑洗序，[0291](../../../cases/0291-qiluan-two-discards.md) 对末次摸二有要求。[0292](../../../cases/0292-qiluan-challenge.md) 允许一次质疑就能阻断。[0295](../../../cases/0295-first-scar-can-be-seen.md) 给出观测到怎样的信息才足以决定 | 局部推理、给定分发后可达、玩家可以保证和所有合法后继都给同一结果，分别需要证据 |

## 第 51 至 60 批的复查　同一个结果会不会掩盖中途分歧

[六十六题的手工入口](returns.md)。以下问题各自只撤掉一项信息。

| 试着省去 | 先在哪一处看见错误 | 撤掉假设后还剩什么 |
| --- | --- | --- |
| 只记录这张牌能否使用 | [0302](../../../cases/0302-duel-from-cargo.md) 粮和手牌均可打出，是否失去拥有的牌不同。[0306](../../../cases/0306-recast-from-cargo.md) 重铸请求本身就需另找依据 | [0307](../../../cases/0307-empty-hand-with-dodge.md) 有合法响应不改变空城的目标资格 |
| 同一时刻的一批变动只有一种事由 | [0308](../../../cases/0308-cart-before-field.md) 丢木牛与粮随行不是同一操作。[0314](../../../cases/0314-gift-inside-whirlwind.md) 刚得到的闪又可被旋风弃掉 | 能否留到旋风后再决定，仍要查 H-84。不能由见过这枚牌推出旧权利仍在 |
| 一枚实体只属于一次尚未完结的使用 | [0322](../../../cases/0322-answer-own-material.md) 曹操拿回原牌对尚未生效的南蛮使用无懈。禁止重用会漏一次合法响应 | [0326](../../../cases/0326-two-kings-opening.md) 从四人第一轮也可进入。普通交还时不用先裁定 H-88 |
| 只清理曾经使用过、眼下还在处理的牌 | [0329](../../../cases/0329-three-ends-one-card.md) 同一枚会同时归南蛮和丈八杀，巨象所得随之而变 | [0330](../../../cases/0330-leave-the-invasion.md) 不取原南蛮的支路，及 [0331](../../../cases/0331-three-distinguishable-cleanups.md) 的顺序试验不需 H-88 |
| 发动中止技立即消灭等待 | [0335](../../../cases/0335-peach-before-the-limit.md) 摸一是否先平取决于先前是否完成救援。[0339](../../../cases/0339-answers-after-the-flash.md) 不摸牌也未触发自动平局 | 最内无懈若尚在使用牌时，中止的出口依然是 I-27 |
| 相同名称必有相同支付说明 | [0340](../../../cases/0340-separate-assaults.md) 两版强袭有不同的操作。[0345](../../../cases/0345-assault-with-last-life.md) 即使都平也可能差一笔已发生的伤害 | 原有明示消耗的业炎仍能逐项检查。反馈的试解不能当作 I-05 的已证反例 |
| 由最外层事件囊括所有牌和角色 | [0348](../../../cases/0348-dying-owner-or-zone.md) 肃资的“其”、[0351](../../../cases/0351-new-opponent.md) 逆乱的“你”、[0352](../../../cases/0352-marriage-outside-the-turn.md) 姻礼的“回合内”各查不同关系 | 真正的后继者、何时发牌和能否连续行动仍须分别给定，见 [0357](../../../cases/0357-waiting-after-arrival.md) |
| 两次相同动作可以只看合数 | [0365](../../../cases/0365-two-counters-for-draw.md) 两张无懈不改原牌生效，却给枭姬备齐摸二。[0366](../../../cases/0366-first-recovery-last-draw.md) 两次摸二可能中间换选或只在后一次才平 | 只取消对姻礼的 H-99，不影响上面两题 |


## 5　怎样再次推翻这版

最值得找的是**前缀一切可读事实相同，下一步依法必须不同**的两局。先尝试去掉一条关系。去掉失牌前后顺序，[0210](../../../cases/0210-later-loss-first.md) 最终田数仍对，但谁的失去导致哪张入田已错。去掉当前询问者的过往观察，[0195](../../../cases/0195-known-then-hidden.md) 无法说明何以能选对人。去掉一份历史限定，[0040](../../../cases/0040-guzheng.md) 又会把两局的可交还牌列成相同。

反过来，若两份记录在给定范围内总可重建完全相同的选择、读值、因果与后续，就应缩减额外要求。[0185](../../../cases/0185-pooled-allowance.md) 仅证明一个受限场景的余量可以合计。它既不授予合并任意等待者的权利，也不要求每种规则都为同类次数另设处理方式。

## 第 61 至 70 批的复查　同样的先后与相反的下一步

[七十五题的手工入口](progress.md)。不预设保存整份历史才可求解。下表每行给一种可以实际检验的信息删减。

| 若只留 | 已经分不出的两路 | 哪个更弱的观察仍然相同 |
| --- | --- | --- |
| 甲弃乙每一枚牌的先后及归属 | [0375](../../../cases/0375-strike-or-sword.md) 由哪次要求完成第一项。[0378](../../../cases/0378-a-turn-one-death.md) 用吕布核对 | [0381](../../../cases/0381-when-two-dodges-stop-mattering.md) 让普通杀来，两路都能活过第一张 |
| 用牌总数、最后用完的牌 | [0382](../../../cases/0382-counter-before-benevolence.md) 对谁用过，[0390](../../../cases/0390-two-matching-chains.md) 先声明后来才用完 | [0394](../../../cases/0394-played-after-duel.md) 中只查最后用完恰好也能过 |
| 弃堆印面和先后 | [0400](../../../cases/0400-exchange-the-two-dodges.md) 两张方块 2 闪各自怎么离开，随后能否为桃发动渐营 | [0402](../../../cases/0402-the-patient-and-the-payment.md) 两路本人都能回复到二，刘禅却只有一路受伤 |
| 材料数量、颜色和全体点数和 | [0407](../../../cases/0407-pairing-from-the-deal.md) 哪两张先当杀，第二次谁先摸闪 | [0404](../../../cases/0404-four-hearts-six-orders.md) 六种都是红色的普通杀。[0408](../../../cases/0408-borrow-one-real-king.md) 让一边有确定花色 |
| 直接目标集合、当前使用者 | [0415](../../../cases/0415-two-live-orders.md) 事先为每一项选了谁，[0416](../../../cases/0416-two-ways-of-giving.md) 原因决定谁用过 | 同样交出丈八、丙对乙用杀，所有牌位和体力都能相同 |
| 最终一点伤害及当前体力 | [0422](../../../cases/0422-five-does-not-mean-wounded.md) 是古锭刀加还是酒改基数，当前是否还有伤 | [0423](../../../cases/0423-reach-five-in-two-ways.md) 连每一张游戏牌位置、先后都能相同，仍有上限与已用酒的差异 |
| 到此为止一共取过几张 | [0431](../../../cases/0431-the-fourth-card-or-the-bounty.md) 谁取得第四枚闪。再以 [0438](../../../cases/0438-the-song-opening.md) 撤去 H-106，问判定有没有拿走唯一闪 | [0432](../../../cases/0432-shift-the-dodge-one-place.md) 交换一对牌使四种计算都活。[0440](../../../cases/0440-which-diamond-is-hidden.md) 每种牌序都有杀死丙的选择，却无保证 |

[0442](../../../cases/0442-one-more-song-for-a-survivor.md) 同一杀、同一承受者仍有三次受到伤害后。与 [0424](../../../cases/0424-a-red-witness.md) 一次伤害、两项理由只触发一次合查，才能检出按牌去重和按理由重复两种错误。

## 第 71 至 80 批的复查　两次到达同一张牌的入弃之后

[八十三题的入口](choices.md)。每一行只改一种推断方法，分别记录先错在哪里。不能因为最后一个问号未定，连之前的证据也一起撤掉。

| 试着删掉什么 | 第一次可能给错的答案 | 保留什么 |
| --- | --- | --- |
| 没有受益者的发动经历 | [0447](../../../cases/0447-does-a-limited-skill-remain.md) 解烦能否再发动，I-03 仍分支 | 有没有合格对象和实际用过几次分开。[0456](../../../cases/0456-two-gifts-swap-the-choice.md) 两项交付后的选项按交付后重开 |
| 拼点的清理与后续层次 | [0462](../../../cases/0462-the-bid-returns-before-the-slash.md)、[0468](../../../cases/0468-before-the-bids-leave.md) 把密诏的杀提前或把烈刃取得推迟 | 用 R31-013、015 与各自的后句找落点 |
| 此次燕语已经给了几张 | [0472](../../../cases/0472-put-the-dodge-back.md) 同一区域分布却在 [0473](../../../cases/0473-same-duel-opposite-harms.md) 只有一局能取 u | 给牌的成立事实。[0495](../../../cases/0495-which-opportunity-was-declined.md) 另问每次放弃能否跨份合并，限 H-111 |
| 别人看得见的行动次序 | [0487](../../../cases/0487-read-the-horses.md) 不能按马的先后作选择。反过来保留只有内部才看得见的编号，又让 [0493](../../../cases/0493-two-eights-on-the-record.md) 多出办法 | [DEC-0056](../../decisions/0056-observations-across-histories.md) 逐人保留当时能区分哪些候选，同看见不推出已经约好 |
| 哪个窗口还在 | [0503](../../../cases/0503-three-ends-of-the-same-phase.md) 让甲多受鸩毒或错失暴凌 | [DEC-0057](../../decisions/0057-end-the-action-phase.md) 分开查同一时机的后来者、清牌与阶段末。H-112 各项可独立反驳 |
| 副位有物与真将仍在的区别 | [0515](../../../cases/0515-no-skill-still-a-general.md) 错拒穿心，[0517](../../../cases/0517-a-soldier-in-the-other-seat.md) 错把主位移除当成副位移除 | [DEC-0058](../../decisions/0058-general-and-replacement.md) 真牌和替位物分别记。[0512](../../../cases/0512-peach-only-for-damage.md) 同一零血，伤害与失去体力对随势不同 |
| 持有、能触发、终于触发的份数 | [0521](../../../cases/0521-checking-the-minimum-again.md) 五份都扣，或 [0523](../../../cases/0523-all-the-other-answers.md) 只许选三份 | [DEC-0059](../../decisions/0059-values-on-repeat.md) 逐次查条件。[0522](../../../cases/0522-more-maximum-each-turn.md) 是条件性的数值界问题，不能充作无条件的国战结论 |

## 第 81 至 90 批的复查　先前已经到过一

[八十题的入口](rescue.md)。这次有一项先认可、后被下一批反例推翻的默认处理。保留两次判断及各自证据。

| 省去的区别 | 首个可见差别 | 改动和撤回边界 |
|---|---|---|
| 费用牌刚离手与真正入弃 | [0528](../../../cases/0528-first-move-or-second.md) 星彩能摸和燕语能给不在同一刻 | [DEC-0060](../../decisions/0060-two-cost-observers.md) 分边查观察者。[0534](../../../cases/0534-one-peach-four-uses.md) 撤业炎保留桃的清理与给回 |
| 已经问过谁和谁现在持桃 | [0536](../../../cases/0536-which-seat-can-still-help.md) 给早了问不到，[0544](../../../cases/0544-seat-after-dead-healer.md) 死掉的起点还会改变剩余段 | [0548](../../../cases/0548-a-new-end-passed-start.md) 起点存活时不重排。H-116 只试起点也死的情形 |
| 第一次已获救与原酒未返回 | [0550](../../../cases/0550-alive-before-wine.md) 主公已回正再到零必须再问 | [DEC-0061](../../decisions/0061-rescued-and-hit-again.md) 先前没人留在中间求救。[0575](../../../cases/0575-old-wine-different-drinker.md) 旧禁用是否到期另查 H-117 |
| 还夹着哪一个求救者 | [0561](../../../cases/0561-a-zero-with-a-witness.md) 先照丁整段不再入，酒后来恰好救回 | [0567](../../../cases/0567-second-hit-before-one-wine.md) 天香多扣一点，旧酒不够。[DEC-0062](../../decisions/0062-which-rescue-still-answers.md) 撤回默认。[0570](../../../cases/0570-how-late-is-too-late.md) 分开三种补法 |
| 能作决定的人及已经作的决定 | [0583](../../../cases/0583-one-stock-in-both-worlds.md) 丁不能保证双活留醇，[0584](../../../cases/0584-choose-not-to-shoot.md) 乙配合则可以 | [0589](../../../cases/0589-two-colors-three-controllers.md) 给出六种权限组合。[0586](../../../cases/0586-a-peach-for-the-next-patient.md) 取到桃以后已经不能选择保留原红判 |
| 两次都受疠火影响的具体原因 | [0591](../../../cases/0591-first-turn-same-three-hits.md) 三次受伤完全相同，只有一路主死 | [DEC-0063](../../decisions/0063-conversion-and-target-count.md) 本次用什么变火和能加几人分开。[0598](../../../cases/0598-same-fire-without-a-card.md) 无材料，[0601](../../../cases/0601-death-of-the-questioner.md) 甚至发令人先死 |
| 额定人、排他限制和实际行动序 | [0600](../../../cases/0600-the-extra-target-comes-first.md) 多选的甲先受伤。[0605](../../../cases/0605-only-the-dragon-forbids-it.md) 明禁第二人但不禁后来流离 | [0603](../../../cases/0603-two-distance-clauses.md) 只把额外人越距的部分留给 H-120，距离内各题保留 |
