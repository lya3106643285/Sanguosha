# 从规则入口、机制或问题编号查反例

[本轮入口](README.md) · [逐项复核](retest.md) · [撤回影响](ledger.md) · [修订原记录](findings.md) · [第 40 至 50 批](traces.md) · [全部案例](../../../cases/README.md)

这里固定一个便于复核的范围，取**前 39 批 CASE-0024–0237**。共 214 份手工推演，一份可以有若干分支，也可同时涉及多个机制。I-17 至 I-74 是 58 个需要辨别的问题。I 号不统计缺陷数，DEC 号不统计底本改动。H 号包括入口假设、相斥读法与已撤回的解释。

- 从规则条目进入，读第一表。每行选一个必须向外说明的结果和一个更换条件的反例。
- 从已经登记的机制进入，读第二表。M 号沿用[第一轮](../../validation/round-01/README.md)的分类。
- 从讨论中的编号进入，读第三表。每一批都能跳到处置理由。初稿 I-01–16 的当前判断先看[撤回表](ledger.md)。

## 一　沿 R25 的十七个入口核对彼此交接

流程名称与顺序见[原文](../../../source/original_rules/md/flow/index.md)，定义见[流程章](../flows.md)。使用条件和虚拟牌为两个专题。

| 入口 | 要交付什么 | 用什么来反查 |
| --- | --- | --- |
| 1 游戏 | [0235](../../../cases/0235-peach-prefix.md) 每次取牌、手限、阶段与下一人 | [0201](../../../cases/0201-predeal.md) 七星在发放前需要读尚未建立的牌堆 |
| 2 使用 | [0231](../../../cases/0231-peach-before-show.md) 桃完成回复，稍后才清理材料 | [0045](../../../cases/0045-spear.md) 使用时的插入未必已落入“使用结算中” |
| 3 打出 | [0176](../../../cases/0176-one-slash-twice.md) 同枚可以先后响应两次 | [0177](../../../cases/0177-handoff-to-use.md) 外层若为使用，材料清理者不同 |
| 4 拼点 | [0209](../../../cases/0209-sealed-bids.md) 双方分别决定，全都没赢也有读者 | [0210](../../../cases/0210-later-loss-first.md) 扣置之后、同亮以前还可有两次判定 |
| 5 移动 | [0223](../../../cases/0223-same-transfer-cause.md) 同一手牌转移可有不同的失去原因 | [0104](../../../cases/0104-dragon-judgment.md) 材料又回到处理区，来历已不同 |
| 6 状态改变 | [0048](../../../cases/0048-outgoing.md) 移去的将牌能提供刚离开这一事实 | [0050](../../../cases/0050-hidden-loss.md) 先失去技能时资格不同 |
| 7 判定 | [0180](../../../cases/0180-judgement-return.md) 哪一次替换使实体当前成为判定牌 | [0206](../../../cases/0206-judgement-direction.md) 外层方向不自动传给内层 |
| 8 伤害 | [0089](../../../cases/0089-returned-fire.md) 同一受伤者仍区分直接与转移 | [0158](../../../cases/0158-retaliation-depth.md) 已到受伤后，还可能有任意层新伤害 |
| 9 失去体力 | [0232](../../../cases/0232-scar-before-peach.md) 失去一点作费用，后来获救不撤销 | [0217](../../../cases/0217-adjust-or-lose.md) 改为减上限，发生的事件不同 |
| 10 扣减体力 | [0102](../../../cases/0102-late-chain.md) 扣前的横置与后续查询要分开 | [0058](../../../cases/0058-no-deduction.md) 体力未变也能由特文要求新濒死 |
| 11 回复 | [0100](../../../cases/0100-paused-recovery.md) 另一处已回复会改变外层后继 | [0218](../../../cases/0218-different-derived-change.md) 已损失值变化才是部分询问的依据 |
| 12 减上限 | [0214](../../../cases/0214-game-and-live-counts.md) 体力超过新上限时按规则调整 | [0217](../../../cases/0217-adjust-or-lose.md) 到零要查死亡，不能补出全部后窗 |
| 13 加上限 | [0215](../../../cases/0215-increase-before-healing.md) 改上限与回复间有威重 | [0216](../../../cases/0216-rescue-during-increase.md) 两堆空可令后面的回复不发生 |
| 14 濒死 | [0148](../../../cases/0148-cancel-first-peach.md) 被取消后还有再问的入口 | [0149](../../../cases/0149-wine-suspended.md) 仍在等待的另一层可能使技能无效 |
| 15 死亡 | [0051](../../../cases/0051-identity.md) 谁杀了谁，交换身份后怎样奖惩 | [0237](../../../cases/0237-three-ends.md) 主公死亡直接终止，不补清理 |
| 16 使用条件 | [0085](../../../cases/0085-bow.md) 材料变化可以解开目标禁令 | [0230](../../../cases/0230-zone-without-property.md) 有合法目标时效果也可能全无可执行项 |
| 17 虚拟牌与实体牌 | [0080](../../../cases/0080-cargo-payment.md) 两张组成一张杀，材料范围另核 | [0236](../../../cases/0236-identical-peaches.md) 同面实体在历史和后继中不可互换 |

## 二　沿 M01–55 复查

每行的例子都在题首标明对应机制。它只代表一个能观察出差别的位置。不能由此推断该族所有技能、印次、模式或组合均已检验。

| 机制 | 代表题 | 第一次需要辨别什么 |
| --- | --- | --- |
| M01 牌面与身份 | [0236](../../../cases/0236-identical-peaches.md) | 两枚桃同面，反间的旧指向仍能区分 |
| M02 区域及所有权 | [0230](../../../cases/0230-zone-without-property.md) | 只有判定区有牌时过河与顺手 |
| M03 数值与极值 | [0218](../../../cases/0218-different-derived-change.md) | 补牌目标未变，已损失值仍变化 |
| M04 有向距离 | [0085](../../../cases/0085-bow.md) | 失去武器范围反而能杀近人 |
| M05 技能来源与得失 | [0048](../../../cases/0048-outgoing.md) | 移去将牌后才轮到那张牌的技能 |
| M06 持续与失效 | [0049](../../../cases/0049-array.md) | 阵法不再有效和先前附加的应答条件 |
| M07 明暗与珠联 | [0168](../../../cases/0168-summon-blocked.md) | 明置许可与借用阵法的时点 |
| M08 阵法与替位 | [0170](../../../cases/0170-cover-after-death.md) | 一人离场改变下一个人的阵法资格 |
| M09 指令和选择 | [0222](../../../cases/0222-choose-after-gift.md) | 两个操作各自有材料才知道怎样选择 |
| M10 触发和代价 | [0027](../../../cases/0027-fae.md) | 同启的费用在何时被法恩读到 |
| M11 冲突优先 | [0228](../../../cases/0228-view-and-filter.md) | 弃对方手牌的随机规则与技能的颜色条件 |
| M12 插入与同窗 | [0210](../../../cases/0210-later-loss-first.md) | 先失手，后失甲，判定按哪一次先开始 |
| M13 移动与重定向 | [0104](../../../cases/0104-dragon-judgment.md) | 同一武器改到底再成为判定牌 |
| M14 同批和交换 | [0106](../../../cases/0106-dragon-exchange.md) | 交换的两次实移之间有牌改向 |
| M15 获得交给弃置 | [0223](../../../cases/0223-same-transfer-cause.md) | 获得操作与交给产生的获得结果 |
| M16 牌堆和摸牌 | [0235](../../../cases/0235-peach-prefix.md) | 单次不足先补和恰好取空后补 |
| M17 可见与证明 | [0225](../../../cases/0225-watch-and-name.md) | 缓释只给谁观看，谁可打出 |
| M18 标记与寄存 | [0232](../../../cases/0232-scar-before-peach.md) | 不屈用第一张创改变剩余可摸数 |
| M19 牌状态 | [0125](../../../cases/0125-double-turnover.md) | 两次翻面与下一次实际回合 |
| M20 合法性视图 | [0024](../../../cases/0024-projection.md) | 为同名检测排除本次拟入项目 |
| M21 限额与履历 | [0074](../../../cases/0074-chase-history.md) | 使用事实和占用的次数各归哪一栏 |
| M22 转化与虚拟 | [0080](../../../cases/0080-cargo-payment.md) | 龙魂取值和丈八固定两枚的区别 |
| M23 使用与清理 | [0231](../../../cases/0231-peach-before-show.md) | 完毕后剩余材料与外层需求的先后 |
| M24 打出与响应 | [0139](../../../cases/0139-second-lord.md) | 内外两次征询不能共用一次拒绝 |
| M25 人次增删 | [0182](../../../cases/0182-twice-given.md) | 同一个对象出现几次，各自从哪一边参加 |
| M26 抵消与无效 | [0026](../../../cases/0026-stranded.md) | 被抵消的延时牌仍在区中 |
| M27 拼点 | [0209](../../../cases/0209-sealed-bids.md) | 各选一张，彼此不能先知 |
| M28 判定与改判 | [0180](../../../cases/0180-judgement-return.md) | 同一枚在一次判定中多次到达 |
| M29 伤害与防止 | [0089](../../../cases/0089-returned-fire.md) | 转移后的新伤害与原伤害关系 |
| M30 扣血与失去 | [0217](../../../cases/0217-adjust-or-lose.md) | 扣一点与减上限同步调整 |
| M31 回复和上限 | [0216](../../../cases/0216-rescue-during-increase.md) | 加上限后插入威重，能否走到回复 |
| M32 濒死再入 | [0149](../../../cases/0149-wine-suspended.md) | 救援暂挂期间的再一次求救 |
| M33 死亡与奖惩 | [0051](../../../cases/0051-identity.md) | 杀死事实与身份变动先后 |
| M34 转移与连环 | [0158](../../../cases/0158-retaliation-depth.md) | 转回来源后，外层仍有工作要等 |
| M35 回合和阶段 | [0197](../../../cases/0197-two-skips.md) | 一次跳两段与分两次跳过的区别 |
| M36 跳过和未来 | [0204](../../../cases/0204-first-of-successor.md) | 后来的第一个判定阶段按谁计 |
| M37 延时锦囊 | [0187](../../../cases/0187-closed-judgement.md) | 再次放回和仍在原区的区别 |
| M38 装备依赖 | [0082](../../../cases/0082-lion-before-effect.md) | 置入、启用和再次离开可能分离 |
| M39 重铸 | [0107](../../../cases/0107-recast-cycle.md) | 重铸后能洗回哪一枚 |
| M40 代理响应 | [0176](../../../cases/0176-one-slash-twice.md) | 一枚杀沿两次请求往返 |
| M41 质疑与真伪 | [0044](../../../cases/0044-doubt.md) | 真牌被质疑的后果何时作用于主公 |
| M42 动态技能集 | [0213](../../../cases/0213-second-zongshi.md) | 两处技能来源能否同时取得 |
| M43 计次与复数响应 | [0185](../../../cases/0185-pooled-allowance.md) | 两份独立燕语的次数和本次放弃 |
| M44 使用者与来源 | [0177](../../../cases/0177-handoff-to-use.md) | 打出者与使用者，再查操作者 |
| M45 登场与再入 | [0203](../../../cases/0203-arrival-sword.md) | 原角色交出的装备与下一次登场 |
| M46 跨层终止 | [0045](../../../cases/0045-spear.md) | 使用牌时尚未进入使用结算 |
| M47 递归与重复 | [0187](../../../cases/0187-closed-judgement.md) | 有后继和有有限出口的差别 |
| M48 排列与筛选 | [0226](../../../cases/0226-four-to-two.md) | 取走其中二张与余牌的排底权 |
| M49 初始化与终局 | [0201](../../../cases/0201-predeal.md) | 七星碰到尚未定义的牌堆 |
| M50 特殊寄存随行 | [0079](../../../cases/0079-cargo.md) | 随木牛交换的粮何时能用 |
| M51 代价与效果改写 | [0199](../../../cases/0199-delayed-skips.md) | 被其他效果跳过后还能否支付与获益 |
| M52 身份交换 | [0193](../../../cases/0193-blind-identity.md) | 身份不可见时谁能保证两次奖励 |
| M53 限次觉醒 | [0214](../../../cases/0214-game-and-live-counts.md) | 两次觉醒比较的两种人数 |
| M54 前序选择的影响 | [0040](../../../cases/0040-guzheng.md) | 历史中的弃置原因能否从终局重建 |
| M55 效果继续 | [0233](../../../cases/0233-peach-returns-twice.md) | 同一枚重新获得后的继续条件 |

## 三　从编号回到处置与案例

“相关决定”指该批主要采用或复用的一项设计提议。没有单独新提议的批次仍有调整依据。每行的首列都指向本批原记录。

| 批次与理由 | 主要问题及回查 | 手工推演 | 相关决定 |
| --- | --- | --- | --- |
| [01　判定区](findings.md#batch-01) | I-17、I-07、I-18 | [0024](../../../cases/0024-projection.md) [0025](../../../cases/0025-return.md) [0026](../../../cases/0026-stranded.md) | [DEC-0004](../../decisions/0004-dependent-positions.md) |
| [02　支付、救援与留存效果](findings.md#batch-02) | I-05、I-16、I-19、I-20 | [0027](../../../cases/0027-fae.md) [0028](../../../cases/0028-cost-death.md) [0029](../../../cases/0029-reset.md) [0030](../../../cases/0030-rescue-tail.md) [0031](../../../cases/0031-recovery.md) [0032](../../../cases/0032-two-yanyu.md) | [DEC-0005](../../decisions/0005-return-conditions.md) |
| [03　名单、阶段与启动条件](findings.md#batch-03) | I-21、I-03、I-22 | [0033](../../../cases/0033-roster.md) [0034](../../../cases/0034-draw.md) [0035](../../../cases/0035-jieming.md) [0036](../../../cases/0036-cost-role.md) | [DEC-0006](../../decisions/0006-questions-at-boundaries.md) |
| [04　处理区、暂留和历史](findings.md#batch-04) | I-23、I-24 | [0037](../../../cases/0037-luoshen.md) [0038](../../../cases/0038-naman.md) [0039](../../../cases/0039-compare.md) [0040](../../../cases/0040-guzheng.md) | [DEC-0007](../../decisions/0007-card-history.md) |
| [05　谁能选、谁能看、谁能做](findings.md#batch-05) | I-25、I-26、I-08 | [0041](../../../cases/0041-huanshi.md) [0042](../../../cases/0042-aocai.md) [0043](../../../cases/0043-weimu.md) [0044](../../../cases/0044-doubt.md) | [DEC-0008](../../decisions/0008-choice-and-observation.md) |
| [06　终止处的空缺](findings.md#batch-06) | I-27、I-14 | [0045](../../../cases/0045-spear.md) [0046](../../../cases/0046-last-wine.md) [0047](../../../cases/0047-turnless.md) | [DEC-0009](../../decisions/0009-interrupted-work.md) |
| [07　谁还在，谁有资格](findings.md#batch-07) | I-28、I-02 | [0048](../../../cases/0048-outgoing.md) [0049](../../../cases/0049-array.md) [0050](../../../cases/0050-hidden-loss.md) [0051](../../../cases/0051-identity.md) [0052](../../../cases/0052-returning-player.md) [0053](../../../cases/0053-successor.md) | [DEC-0010](../../decisions/0010-presence-and-source.md) |
| [08　从同名资格到零体力存活](findings.md#batch-08) | I-29、I-30、I-09 | [0054](../../../cases/0054-borrowed.md) [0055](../../../cases/0055-declared-target.md) [0056](../../../cases/0056-two-lords.md) [0057](../../../cases/0057-reactivate.md) [0058](../../../cases/0058-no-deduction.md) [0059](../../../cases/0059-scar-count.md) [0060](../../../cases/0060-scar-rescue.md) | [DEC-0011](../../decisions/0011-rescue-basis.md) |
| [09　不同层的对象与余项](findings.md#batch-09) | I-31、I-32 | [0061](../../../cases/0061-counter-target.md) [0062](../../../cases/0062-counter-scope.md) [0063](../../../cases/0063-deferred-discard.md) [0064](../../../cases/0064-harvest.md) [0065](../../../cases/0065-harvest-order.md) | [DEC-0012](../../decisions/0012-card-scope.md) |
| [10　原来是哪张、现在有权做什么](findings.md#batch-10) | I-33、I-34 | [0066](../../../cases/0066-watched-pair.md) [0067](../../../cases/0067-two-stores.md) [0068](../../../cases/0068-next-draw.md) [0069](../../../cases/0069-face-and-access.md) [0070](../../../cases/0070-leftover.md) | [DEC-0013](../../decisions/0013-selection-and-delivery.md) |
| [11　计次、资格和禁令](findings.md#batch-11) | I-35 | [0071](../../../cases/0071-zero-base.md) [0072](../../../cases/0072-crossbow.md) [0073](../../../cases/0073-rankless.md) [0074](../../../cases/0074-chase-history.md) [0075](../../../cases/0075-chase-window.md) [0076](../../../cases/0076-two-cancellations.md) | [DEC-0014](../../decisions/0014-use-accounting.md) |
| [12　装入、使用、失去并不重合](findings.md#batch-12) | I-04、I-36、I-37 | [0077](../../../cases/0077-empty-slot.md) [0078](../../../cases/0078-armor-release.md) [0079](../../../cases/0079-cargo.md) [0080](../../../cases/0080-cargo-payment.md) [0081](../../../cases/0081-cart-returns.md) [0082](../../../cases/0082-lion-before-effect.md) [0083](../../../cases/0083-mount-placement.md) | [DEC-0015](../../decisions/0015-equipment-lifetime.md) |
| [13　目标与材料](findings.md#batch-13) | I-38、I-34 | [0084](../../../cases/0084-reach.md) [0085](../../../cases/0085-bow.md) [0086](../../../cases/0086-borrow-check.md) [0087](../../../cases/0087-self-range.md) [0088](../../../cases/0088-this-method.md) | [DEC-0016](../../decisions/0016-target-domain.md) |
| [14　原因、渠道与防具](findings.md#batch-14) | I-39、I-40 | [0089](../../../cases/0089-returned-fire.md) [0090](../../../cases/0090-after-fire.md) [0091](../../../cases/0091-blade-and-capture.md) [0092](../../../cases/0092-two-sword-effects.md) [0093](../../../cases/0093-absent-source.md) [0094](../../../cases/0094-duel-actor.md) [0095](../../../cases/0095-fire-rescue.md) | [DEC-0017](../../decisions/0017-damage-origin.md) |
| [15　挂起的救援及连环中的新横置](findings.md#batch-15) | I-16、I-06、I-41 | [0096](../../../cases/0096-dying-chain.md) [0097](../../../cases/0097-suspended-hit.md) [0098](../../../cases/0098-wansha.md) [0099](../../../cases/0099-same-dying.md) [0100](../../../cases/0100-paused-recovery.md) [0101](../../../cases/0101-paused-death.md) [0102](../../../cases/0102-late-chain.md) [0103](../../../cases/0103-return-to-origin.md) | [DEC-0018](../../decisions/0018-return-from-rescue.md) |
| [16　改向、交换和重复](findings.md#batch-16) | I-42、I-43 | [0104](../../../cases/0104-dragon-judgment.md) [0105](../../../cases/0105-dragon-bid.md) [0106](../../../cases/0106-dragon-exchange.md) [0107](../../../cases/0107-recast-cycle.md) [0108](../../../cases/0108-recast-reachability.md) [0109](../../../cases/0109-gift-cycle.md) | [DEC-0019](../../decisions/0019-redirect-and-repeat.md) |
| [17　带后句的选择和数量](findings.md#batch-17) | I-44、I-45 | [0110](../../../cases/0110-four-kings.md) [0111](../../../cases/0111-five-or-three.md) [0112](../../../cases/0112-awakening-exit.md) [0113](../../../cases/0113-seven-stars.md) [0114](../../../cases/0114-burn-history.md) [0115](../../../cases/0115-forced-discard.md) | [DEC-0020](../../decisions/0020-choice-result.md) |
| [18　谁的什么技能还能起作用](findings.md#batch-18) | I-46、I-47 | [0116](../../../cases/0116-curse-at-death.md) [0117](../../../cases/0117-curse-return.md) [0118](../../../cases/0118-borrowed-armor.md) [0119](../../../cases/0119-forced-not-locked.md) [0120](../../../cases/0120-savage-source.md) | [DEC-0021](../../decisions/0021-death-eligibility.md) |
| [19　开始前能改变什么，结束后能读什么](findings.md#batch-19) | I-48 | [0121](../../../cases/0121-farewell-suits.md) [0122](../../../cases/0122-offered-twice.md) [0123](../../../cases/0123-wine-limit.md) [0124](../../../cases/0124-borrowed-kill.md) [0125](../../../cases/0125-double-turnover.md) [0126](../../../cases/0126-wind-before-turn.md) | [DEC-0022](../../decisions/0022-turn-boundaries.md) |
| [20　名单、版本和实际目标](findings.md#batch-20) | I-49、I-50 | [0127](../../../cases/0127-discard-to-supply.md) [0128](../../../cases/0128-raid-and-range.md) [0129](../../../cases/0129-extra-snatch.md) [0130](../../../cases/0130-chosen-zero.md) [0131](../../../cases/0131-intimidation-target.md) [0132](../../../cases/0132-soldier-use.md) [0133](../../../cases/0133-soldier-count.md) [0134](../../../cases/0134-which-luxun.md) | [DEC-0023](../../decisions/0023-rule-scope.md) |
| [21　请求相同不等于还是同一次](findings.md#batch-21) | I-51、I-52 | [0135](../../../cases/0135-late-retrial.md) [0136](../../../cases/0136-release-after-pass.md) [0137](../../../cases/0137-nested-defense.md) [0138](../../../cases/0138-new-conversion.md) [0139](../../../cases/0139-second-lord.md) [0140](../../../cases/0140-failed-proxy.md) [0141](../../../cases/0141-defense-inside-defense.md) | [DEC-0024](../../decisions/0024-response-return.md) |
| [22　什么可以重算](findings.md#batch-22) | I-53 | [0142](../../../cases/0142-raid-lost-mount.md) [0143](../../../cases/0143-raid-seat-shortens.md) [0144](../../../cases/0144-raid-two-turns.md) [0145](../../../cases/0145-false-skill-cycle.md) [0146](../../../cases/0146-lord-duel-right.md) [0147](../../../cases/0147-one-horsemanship.md) | 见本批 |
| [23　另一人现在也要救](findings.md#batch-23) | I-54、I-13 | [0148](../../../cases/0148-cancel-first-peach.md) [0149](../../../cases/0149-wine-suspended.md) [0150](../../../cases/0150-wine-next.md) [0151](../../../cases/0151-second-gift.md) [0152](../../../cases/0152-self-gift.md) [0153](../../../cases/0153-scar-two-peaches.md) | [DEC-0025](../../decisions/0025-disabled-until.md) |
| [24　同一次使用内部的循环](findings.md#batch-24) | I-55、I-13 | [0154](../../../cases/0154-duel-two-cards.md) [0155](../../../cases/0155-duel-boundary.md) [0156](../../../cases/0156-duel-reachability.md) [0157](../../../cases/0157-duel-any-shuffle.md) | [DEC-0026](../../decisions/0026-finite-use.md) |
| [25　同一伤害不能去重，等待也没有牌数上界](findings.md#batch-25) | I-56 | [0158](../../../cases/0158-retaliation-depth.md) [0159](../../../cases/0159-retaliation-release.md) [0160](../../../cases/0160-retaliation-reach.md) [0161](../../../cases/0161-retaliation-death.md) | [DEC-0027](../../decisions/0027-pending-depth.md) |
| [26　同一枚牌、同一来源、另一次取得](findings.md#batch-26) | I-57、I-58 | [0162](../../../cases/0162-separate-drawn-card.md) [0163](../../../cases/0163-edict-gift.md) [0164](../../../cases/0164-copy-after-death.md) [0165](../../../cases/0165-gift-descent.md) [0166](../../../cases/0166-gift-same-owner.md) | 见本批 |
| [27　明置前后的三种读数](findings.md#batch-27) | I-59、I-15、I-01 | [0167](../../../cases/0167-summon-view.md) [0168](../../../cases/0168-summon-blocked.md) [0169](../../../cases/0169-empty-armor.md) [0170](../../../cases/0170-cover-after-death.md) [0171](../../../cases/0171-deduction-eligibility.md) [0172](../../../cases/0172-pearl-scars.md) [0173](../../../cases/0173-deck-boundary.md) | [DEC-0028](../../decisions/0028-reveal-moments.md) |
| [28　激将与同一枚杀的往返](findings.md#batch-28) | I-08、I-60 | [0174](../../../cases/0174-two-requests.md) [0175](../../../cases/0175-two-dodges.md) [0176](../../../cases/0176-one-slash-twice.md) [0177](../../../cases/0177-handoff-to-use.md) [0178](../../../cases/0178-one-card-duel.md) [0179](../../../cases/0179-one-card-exit.md) | [DEC-0024](../../decisions/0024-response-return.md) |
| [29　归组和交接的边界](findings.md#batch-29) | I-61、I-06 | [0180](../../../cases/0180-judgement-return.md) [0181](../../../cases/0181-judgement-predecessor.md) [0182](../../../cases/0182-twice-given.md) [0183](../../../cases/0183-horse-in-hand.md) [0184](../../../cases/0184-two-rides.md) [0185](../../../cases/0185-pooled-allowance.md) [0186](../../../cases/0186-two-kills.md) | [DEC-0029](../../decisions/0029-counting-evidence.md) |
| [30　无需玩家反复选择的持续判定](findings.md#batch-30) | I-62 | [0187](../../../cases/0187-closed-judgement.md) [0188](../../../cases/0188-lightning-prefix.md) [0189](../../../cases/0189-spend-counters.md) [0190](../../../cases/0190-one-card-break.md) [0191](../../../cases/0191-lightning-challenge.md) | [DEC-0030](../../decisions/0030-no-finite-exit.md) |
| [31　有一条路，还是本人能够保证](findings.md#batch-31) | I-63 | [0192](../../../cases/0192-identical-rebels.md) [0193](../../../cases/0193-blind-identity.md) [0194](../../../cases/0194-identity-draw-limit.md) [0195](../../../cases/0195-known-then-hidden.md) [0196](../../../cases/0196-known-not-selectable.md) | [DEC-0031](../../decisions/0031-decision-history.md) |
| [32　跳过事实的来源和范围](findings.md#batch-32) | I-64 | [0197](../../../cases/0197-two-skips.md) [0198](../../../cases/0198-same-gap.md) [0199](../../../cases/0199-delayed-skips.md) [0200](../../../cases/0200-fan-as-payment.md) | 见本批 |
| [33　开局牌序和登场交接](findings.md#batch-33) | I-65 | [0201](../../../cases/0201-predeal.md) [0202](../../../cases/0202-initial-gain.md) [0203](../../../cases/0203-arrival-sword.md) [0204](../../../cases/0204-first-of-successor.md) | [DEC-0032](../../decisions/0032-entry-evidence.md) |
| [34　改变顺序的权限有多远](findings.md#batch-34) | I-66 | [0205](../../../cases/0205-arrows-direction.md) [0206](../../../cases/0206-judgement-direction.md) [0207](../../../cases/0207-harvest-choice.md) [0208](../../../cases/0208-team-reference.md) | [DEC-0033](../../decisions/0033-local-direction.md) |
| [35　同一选择事件收到两份输入](findings.md#batch-35) | I-67、I-68 | [0209](../../../cases/0209-sealed-bids.md) [0210](../../../cases/0210-later-loss-first.md) [0211](../../../cases/0211-reveal-during-bid.md) [0212](../../../cases/0212-contested-bid.md) [0213](../../../cases/0213-second-zongshi.md) | [DEC-0034](../../decisions/0034-joint-choice.md) |
| [36　数值是谁的、在哪一刻变了](findings.md#batch-36) | I-69 | [0214](../../../cases/0214-game-and-live-counts.md) [0215](../../../cases/0215-increase-before-healing.md) [0216](../../../cases/0216-rescue-during-increase.md) [0217](../../../cases/0217-adjust-or-lose.md) [0218](../../../cases/0218-different-derived-change.md) | [DEC-0035](../../decisions/0035-change-and-guard.md) |
| [37　同时办理是否一项都不能少](findings.md#batch-37) | I-70 | [0219](../../../cases/0219-declared-suit.md) [0220](../../../cases/0220-reveal-without-discard.md) [0221](../../../cases/0221-discard-suit-scope.md) [0222](../../../cases/0222-choose-after-gift.md) [0223](../../../cases/0223-same-transfer-cause.md) | 见本批 |
| [38　“并”内的见闻和行动](findings.md#batch-38) | I-71、I-72 | [0224](../../../cases/0224-watch-and-show.md) [0225](../../../cases/0225-watch-and-name.md) [0226](../../../cases/0226-four-to-two.md) [0227](../../../cases/0227-top-or-bottom.md) [0228](../../../cases/0228-view-and-filter.md) [0229](../../../cases/0229-visible-discard.md) [0230](../../../cases/0230-zone-without-property.md) | [DEC-0036](../../decisions/0036-observation-and-choice.md) |
| [39　上一件事的证明能否交给下一件事](findings.md#batch-39) | I-73、I-74 | [0231](../../../cases/0231-peach-before-show.md) [0232](../../../cases/0232-scar-before-peach.md) [0233](../../../cases/0233-peach-returns-twice.md) [0234](../../../cases/0234-unshown-suit.md) [0235](../../../cases/0235-peach-prefix.md) [0236](../../../cases/0236-identical-peaches.md) [0237](../../../cases/0237-three-ends.md) | [DEC-0037](../../decisions/0037-proof-of-action.md) |

## 四　分母和保留意见

- 本表的 17 个入口和 55 个机制沿用[初稿审计](../audit.md)的归类。它们之间有交集。规则流程的标题数、案例文件数和成功结论数不能相加。
- [0154](../../../cases/0154-duel-two-cards.md) 和 [0158](../../../cases/0158-retaliation-depth.md) 给出任意长度的构造，[0187](../../../cases/0187-closed-judgement.md) 还检查所有下一步。对多数其他题，只核给定的有限分支。前几题的强度不能推广到整张表。
- [0173](../../../cases/0173-deck-boundary.md) 的国战牌数、[0201](../../../cases/0201-predeal.md) 的七星、[0203](../../../cases/0203-arrival-sword.md) 的继任和 [0208](../../../cases/0208-team-reference.md) 的阵营参照都保留证据差额。跨题带入的前提要回查 H 号。没有把加入假设后可继续的路径统计为原文明示。
- 这轮没有逐个重演全部技能位置，没有取得新的规则版本或平台行为，也没有运行程序。
