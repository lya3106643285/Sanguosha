# 规则交互案例

本目录用于检验术语和规则表示是否能解释具体结算。[第一轮验证](../docs/validation/round-01/README.md)按子命题分级，底本内推演不代表官方裁定。

## 第一轮案例

- [CASE-0001　同一实体的五种读取与持续效果](0001-state.md)
- [CASE-0002　同批失去、选择与可见性](0002-actions.md)
- [CASE-0003　声明、材料、响应与恢复](0003-use.md)
- [CASE-0004　流离的双人次与慷忾的资格复查](0004-targets.md)
- [CASE-0005　从伤害到濒死、传导及死亡](0005-life.md)
- [CASE-0006　回合骨架、未来顺序和终局断点](0006-turn.md)
- [CASE-0007　特殊控制与最小反例](0007-composition.md)
- [CASE-0008　基本、普通及延时锦囊逐版代入](0008-cards.md)
- [CASE-0009　装备和特殊牌逐项代入](0009-equipment.md)
- [CASE-0010　武将技能逐版局部测试](0010-skills.md)

## TASK-002　V0.4 架构推演

按问题选读。每题均为手工推演。原文与项目推论的区别、假设和未决分支见[本轮证据与问题](../docs/architecture/questions.md)。

| 案例 | 要检查的差异 |
| --- | --- |
| [CASE-0011　四个目标到六个人次](0011-targets.md) | 新人次先被询问，后结算。两版求援的输入不同 |
| [CASE-0012　恢复、重开和上层限制](0012-windows.md) | 何时重问，何时仍然禁用。旧仁心有两读 |
| [CASE-0013　同批移牌和两种消耗](0013-moves.md) | 甘露、旋风、枭姬、燕语，翻面与交给 |
| [CASE-0014　终止后还发生什么](0014-exits.md) | 乱武中止、酒诗、巨象、主公死亡 |
| [CASE-0015　流离、传导与胆守](0015-composition.md) | 改图后在三处选择，核对剩余目标与横置 |
| [CASE-0016　反制、合法性与转手的闪](0016-reads.md) | 双无懈、忠勇、章武、火攻和暗手随机 |
| [CASE-0017　未来回合和重复判定](0017-future.md) | 跳过、荐言、洛神与闪电的有条件循环 |
| [CASE-0018　从给定开局到终局](0018-game.md) | 两回合，两种出口，核对 162 枚实处 |
| [CASE-0019　国战明置后先算珠联](0019-reveal.md) | 已成立的条件和待求效果参数分别读哪一版 |
| [CASE-0020　死亡中的第二次插入](0020-nested.md) | 武魂中止发奖、随势引出另一人的濒死 |
| [CASE-0021　用作业炎费用的桃](0021-cost.md) | 异质费用的次序会不会改变自救，重置在何时 |
| [CASE-0022　两张方块五和一张粮](0022-movement.md) | 弃置、改向和随行在同一次支付里如何组合 |
| [CASE-0023　同一张牌回到同一人](0023-delayed.md) | 延时锦囊离开再使用时，旧位置如何失效，判定次序如何改变 |

## TASK-003　反例检验与修订

[初始预期](../docs/architecture/review/expectations.md) · [修订与影响](../docs/architecture/review/findings.md) · [验证进度](../docs/architecture/review/README.md)

| 案例 | 检验的边界 |
| --- | --- |
| [CASE-0024　第一张延时牌](0024-projection.md) | 假设移入与同名判重能否共存 |
| [CASE-0025　合法传回的闪电](0025-return.md) | 不借全不合法特例，也能重复取牌 |
| [CASE-0026　乐被无懈之后](0026-stranded.md) | 一次使用已结束，判定区为什么仍有牌 |
| [CASE-0027　仁心、法恩与空牌堆](0027-fae.md) | 弃置的哪一步能与翻面对齐 |
| [CASE-0028　业炎支付中的行殇](0028-cost-death.md) | 死亡清理和同一次发动的材料归属 |
| [CASE-0029　涅槃、旧胆守和重置](0029-reset.md) | 已提前重置与本应在结束时重置 |
| [CASE-0030　伏枥救援未完](0030-rescue-tail.md) | 翻面后才摸到的桃能否救主公 |
| [CASE-0031　一张桃救两人](0031-recovery.md) | 回复后、使用完毕、入弃与外层交还 |
| [CASE-0032　两次燕语和同一枚黑杀](0032-two-yanyu.md) | 相同来源留下的额度怎样合计 |
| [CASE-0033　解烦和慷忾](0033-roster.md) | 名册、逐次资格和现有的可弃武器 |
| [CASE-0034　好施先行，英姿随后](0034-draw.md) | 两个修正、一次摸牌、接续时的目标 |
| [CASE-0035　全场手牌已足的节命](0035-jieming.md) | 无可执行效果的三种判断和明置差异 |
| [CASE-0036　神智、涅槃与三次跳过](0036-cost-role.md) | 区分费用、效果和以此法成立的后继 |
| [CASE-0037　国战洛神、天妒和鬼才](0037-luoshen.md) | 多次判定后谁能取得处理区里的牌 |
| [CASE-0038　从鬼才到纳蛮](0038-naman.md) | 打出的牌在处理区接作判定牌 |
| [CASE-0039　鹰扬和天义](0039-compare.md) | 同亮后、比较前的点数上下界 |
| [CASE-0040　琴音、落英与固政](0040-guzheng.md) | 同样的梅花酒再次入弃，能否还给神周瑜 |
| [CASE-0041　马岱选中潜袭所禁的红牌](0041-huanshi.md) | 选牌者、执行者和必须向谁展示 |
| [CASE-0042　傲才先看还是先找杀](0042-aocai.md) | 牌堆信息和短缺时的判定边界 |
| [CASE-0043　帷幕、蛊惑与真铁索](0043-weimu.md) | 授予缠怨后再检有效目标 |
| [CASE-0044　祝融质疑真杀](0044-doubt.md) | 打出支的文字差异能否引起终局 |
| [CASE-0045　同一把银月枪，用和打](0045-spear.md) | 终止命中哪个流程段，纳蛮还能否取得 |
| [CASE-0046　主公自救的黑酒](0046-last-wine.md) | 跨两层伤害后，谁接续未完成的救援 |
| [CASE-0047　无当前回合的旧胆守](0047-turnless.md) | 不延后终止到下一人，不撤销连破 |
| [CASE-0048　糜夫人被移除后的闺秀](0048-outgoing.md) | 用自己的移除后窗反驳来源必须仍有效 |
| [CASE-0049　四人时指定，三人时响应](0049-array.md) | 鸟翔已有两闪要求，鹤翼实时改变距离 |
| [CASE-0050　断肠指定暗将](0050-hidden-loss.md) | 回合开始与准备开始并非同一步 |
| [CASE-0051　先焚心，再挥泪](0051-identity.md) | 杀死、身份、清空和奖励的次序 |
| [CASE-0052　飞龙夺凤和第二个人次](0052-returning-player.md) | 重入初态与旧目标交接的两个缺口 |
| [CASE-0053　藏机、翩仪和挫锐](0053-successor.md) | 下一名角色、登场时机和旧装备 |
| [CASE-0054　两次若愚](0054-borrowed.md) | 取得、视为拥有与可用 |
| [CASE-0055　最后一手杀](0055-declared-target.md) | 激将和陷嗣的复检边界 |
| [CASE-0056　两份颂威](0056-two-lords.md) | 由谁决定、两次摸一与末张牌 |
| [CASE-0057　化身连破](0057-reactivate.md) | 获得或恢复与额外回合 |
| [CASE-0058　未扣体力的濒死](0058-no-deduction.md) | 左慈换急救与遗留创 |
| [CASE-0059　首批创数](0059-scar-count.md) | 旧风具体操作与守恒条件 |
| [CASE-0060　零体力轮尽](0060-scar-rescue.md) | 旧风发动与否改变救援 |
| [CASE-0061　三层无懈](0061-counter-target.md) | 目标是角色还是锦囊 |
| [CASE-0062　卧龙和奸雄](0062-counter-scope.md) | 晚明置、先取实体与第二次使用 |
| [CASE-0063　以逸待劳](0063-deferred-discard.md) | 延后弃置与平局 |
| [CASE-0064　五谷与伤逝](0064-harvest.md) | 供选牌、材料和牌荒 |
| [CASE-0065　燕语最后一次](0065-harvest-order.md) | 两类结束后入弃的先后缺口 |
| [CASE-0066　被摸走的第二张](0066-watched-pair.md) | 遗计的观看不预占，交牌间插伤逝 |
| [CASE-0067　两次放计](0067-two-stores.md) | 分次取回与伤逝 |
| [CASE-0068　下个摸牌阶段](0068-next-draw.md) | 兵粮、突袭和死亡 |
| [CASE-0069　檄、星和计](0069-face-and-access.md) | 朝向与可见性 |
| [CASE-0070　上回合的节](0070-leftover.md) | 错过结束时和全取 |
| [CASE-0071　额定为零](0071-zero-base.md) | 司敌、天义、连弩和龙吟 |
| [CASE-0072　武圣用弩](0072-crossbow.md) | 已用过与仍依赖装备 |
| [CASE-0073　枪舞的边界](0073-rankless.md) | 小、等、大和无点数 |
| [CASE-0074　首杀与追杀](0074-chase-history.md) | 郭淮精策和龙吟 |
| [CASE-0075　两次忠勇](0075-chase-window.md) | 追杀嵌套与局部禁令 |
| [CASE-0076　两次虎啸](0076-two-cancellations.md) | 同张杀的独立抵消 |
| [CASE-0077　虞翻直言与空槽](0077-empty-slot.md) | 屯田能否发动 |
| [CASE-0078　张角两次改判](0078-armor-release.md) | 何时能打自己的八卦 |
| [CASE-0079　木牛交换途中](0079-cargo.md) | 粮仍在却不能提前打出 |
| [CASE-0080　三张方块](0080-cargo-payment.md) | 操作木牛与动用粮 |
| [CASE-0081　木牛再次装备](0081-cart-returns.md) | 同阶段是否重获次数 |
| [CASE-0082　未生效的狮子](0082-lion-before-effect.md) | 死谏引出屯田、鬼道离槽 |
| [CASE-0083　护援放马](0083-mount-placement.md) | 直接置入的能力起点 |
| [CASE-0084　天义与弓骑](0084-reach.md) | 免距离后同疾另算 |
| [CASE-0085　麒麟弓当杀](0085-bow.md) | 少了武器反而能选近人 |
| [CASE-0086　借刀的材料](0086-borrow-check.md) | 何时能把关羽的弓当杀考虑 |
| [CASE-0087　空范围](0087-self-range.md) | 驱虎明例与袁术自己出杀 |
| [CASE-0088　仁德按次按期](0088-this-method.md) | 以此法、阶段累计和同窗兑现 |
| [CASE-0089　绕回小乔](0089-returned-fire.md) | 烈刃和悲歌对同一伤害的不同判定 |
| [CASE-0090　疠火与转移](0090-after-fire.md) | 奸雄得牌、天香摸牌和疠火失体力 |
| [CASE-0091　古锭刀与奸雄](0091-blade-and-capture.md) | 拿走实体会改变末次的加伤 |
| [CASE-0092　重复指定和青釭](0092-two-sword-effects.md) | 无视的适用范围与各自的终点 |
| [CASE-0093　无来源与藤甲](0093-absent-source.md) | 失去剑、使用者死亡、无来源的三层判断 |
| [CASE-0094　反向决斗](0094-duel-actor.md) | 借刀利驭令两种裸衣的期间同时有效 |
| [CASE-0095　救命的红杀](0095-fire-rescue.md) | 余牌与疠火谁先会改变主公存亡 |
| [CASE-0096　酒中解围](0096-dying-chain.md) | 在濒死里用铁索读取横置 |
| [CASE-0097　两次银月枪](0097-suspended-hit.md) | 挂起的于吉体力又减一 |
| [CASE-0098　完杀与两次求救](0098-wansha.md) | 风于吉在内层能否声明桃 |
| [CASE-0099　同一人再次被扣](0099-same-dying.md) | 酒、雷击和一桃决定主公能否获救 |
| [CASE-0100　追忆救外层](0100-paused-recovery.md) | 酒生效前被其他事件先救回 |
| [CASE-0101　武魂杀外层](0101-paused-death.md) | 外层不再求桃，杀死归因另查 |
| [CASE-0102　后来的横置者](0102-late-chain.md) | 放逐解围影响何时检测连环 |
| [CASE-0103　火伤传回发起人](0103-return-to-origin.md) | 同一席位是否已被传导遍历越过 |
| [CASE-0104　飞龙改作判定牌](0104-dragon-judgment.md) | 丈八材料回到处理区时的不同用途 |
| [CASE-0105　飞龙与烈刃](0105-dragon-bid.md) | 同亮前，拼点材料已被屯田 |
| [CASE-0106　飞龙与缔盟](0106-dragon-exchange.md) | 按座次会进田或回到自己手里 |
| [CASE-0107　一张铁索重铸](0107-recast-cycle.md) | 可自愿重复，提前连营反而平局 |
| [CASE-0108　标吕蒙留牌](0108-recast-reachability.md) | 从给定分发后到第 73 次摸牌 |
| [CASE-0109　重复交飞龙](0109-gift-cycle.md) | 原物回手与阶段履历累加并存 |
| [CASE-0110　四张 K 的称象](0110-four-kings.md) | 亮出后没有非空解仍有后句 |
| [CASE-0111　遗志与三人观星](0111-five-or-three.md) | 主将自有技能和副将授予读不同数 |
| [CASE-0112　志继未必取得观星](0112-awakening-exit.md) | 平局、直接死、同窗取得 |
| [CASE-0113　最后一颗星](0113-seven-stars.md) | 替换和交星改变补堆 |
| [CASE-0114　焚城上一人](0114-burn-history.md) | 唯一选项、改顶和死亡 |
| [CASE-0115　灭计与鸡肋](0115-forced-discard.md) | 无项后的弃所有和证明 |
| [CASE-0116　缠怨与死亡时资格](0116-curse-at-death.md) | 武魂与扣到零的反向对照 |
| [CASE-0117　两次不屈](0117-curse-return.md) | 三张创仍可能只留一张手牌 |
| [CASE-0118　同样是八卦阵](0118-borrowed-armor.md) | 缠怨、八阵、青釭与实装 |
| [CASE-0119　铁骑与暗箭](0119-forced-not-locked.md) | 必发不等于有锁定技标签 |
| [CASE-0120　南蛮的三种来源状态](0120-savage-source.md) | 断肠、反馈、藤甲和奸雄 |
| [CASE-0121　挥泪后黑桃二与三](0121-farewell-suits.md) | 按印面先缩小燕语次数上界 |
| [CASE-0122　两次献图](0122-offered-twice.md) | 阶段结束时与回合结束后 |
| [CASE-0123　鸩毒跨两个阶段](0123-wine-limit.md) | 酒的回合额度和技能准入 |
| [CASE-0124　死亡后借连破](0124-borrowed-kill.md) | 击杀所属和持有效期 |
| [CASE-0125　翻面后再翻面](0125-double-turnover.md) | 额外、额定两个位置三次翻面 |
| [CASE-0126　跳过与狂风](0126-wind-before-turn.md) | 真正开始前火攻多一点 |
| [CASE-0127　慎断的梅花杀](0127-discard-to-supply.md) | 使用、弃置、落英先后和转化 |
| [CASE-0128　勇略的范围](0128-raid-and-range.md) | 先看技能条件再看杀的目标 |
| [CASE-0129　巧说与顺手](0129-extra-snatch.md) | 额定和额外需各自合法 |
| [CASE-0130　巧说少选至零](0130-chosen-zero.md) | 实际空选和后来归零 |
| [CASE-0131　惴恐与离间](0131-intimidation-target.md) | 技能选人、他人使用和无懈选牌 |
| [CASE-0132　天兵当杀](0132-soldier-use.md) | 有材料的使用与打出名单漏项 |
| [CASE-0133　兵符的两个 X](0133-soldier-count.md) | 弘法和悟心的读数范围 |
| [CASE-0134　三版陆逊](0134-which-luxun.md) | 巧变移乐的三个不同去向 |
| [CASE-0135　过座后才有红桃](0135-late-retrial.md) | 改判响应是否回访 |
| [CASE-0136　无完杀后续问](0136-release-after-pass.md) | 原回合人死亡与续段末席 |
| [CASE-0137　八卦内的护驾](0137-nested-defense.md) | 新打出和原使用两次需求 |
| [CASE-0138　判定中才取得倾国](0138-new-conversion.md) | 关闭的武将层和后面的转化 |
| [CASE-0139　伪帝护驾嵌套](0139-second-lord.md) | 同一张闪两次打出一次使用 |
| [CASE-0140　内层护驾无人应](0140-failed-proxy.md) | 外层征询是否恢复 |
| [CASE-0141　银月枪再问曹操](0141-defense-inside-defense.md) | 两个请求和两张交接中的闪 |
| [CASE-0142　反馈夺马](0142-raid-lost-mount.md) | 已选人次与仁王盾分别看时间 |
| [CASE-0143　南蛮中的奔袭](0143-raid-seat-shortens.md) | 退座和内层无懈均可改变藤甲 |
| [CASE-0144　两回合的乐](0144-raid-two-turns.md) | 追问奔袭减距的期间 |
| [CASE-0145　伪帝问自己](0145-false-skill-cycle.md) | 来源和可用混合造成假环 |
| [CASE-0146　两份制霸](0146-lord-duel-right.md) | 复制技能不复制觉醒 |
| [CASE-0147　一份马术](0147-one-horsemanship.md) | 八人去一人，基础距离不变 |
| [CASE-0148　千幻取消桃](0148-cancel-first-peach.md) | 未回过血的重新询问 |
| [CASE-0149　内层主公危急](0149-wine-suspended.md) | 仍须服从外层未到期的醇醪限制 |
| [CASE-0150　传导至主公](0150-wine-next.md) | 同一张火杀下已能再用 |
| [CASE-0151　法恩再付旧仁心](0151-second-gift.md) | 去掉法正后的同页冲突检验 |
| [CASE-0152　给自己手牌](0152-self-gift.md) | 交付对象与实际消耗 |
| [CASE-0153　三创，两桃](0153-scar-two-peaches.md) | 轮末一人和分给两人 |
| [CASE-0154　决斗不出场](0154-duel-two-cards.md) | 涯角与纳蛮用两枚杀轮流打出 |
| [CASE-0155　决斗回边的条件](0155-duel-boundary.md) | 少一张牌、少一个技能或停止 |
| [CASE-0156　马良使用决斗](0156-duel-reachability.md) | 286 次摸牌阶段与一次排序 |
| [CASE-0157　貂蝉离间](0157-duel-any-shuffle.md) | 290 次摸牌阶段，无须指定洗牌次序 |
| [CASE-0158　天香转回与自伤](0158-retaliation-depth.md) | 三桃使未交还的伤害任意深 |
| [CASE-0159　停下才会发现少牌](0159-retaliation-release.md) | 两桃可续刚烈，天香摸三才判平 |
| [CASE-0160　三桃从哪来](0160-retaliation-reach.md) | 两次自疗与借刀，任意先前洗牌 |
| [CASE-0161　第三次停在哪里](0161-retaliation-death.md) | 主公未救和救回后停止反击 |
| [CASE-0162　直言与清俭](0162-separate-drawn-card.md) | 可辨认与能否追索分开 |
| [CASE-0163　密诏先交后还](0163-edict-gift.md) | 全还与还一的拼点资格 |
| [CASE-0164　孝德与新生](0164-copy-after-death.md) | 死亡将牌池的先决问题 |
| [CASE-0165　一枚 K 的往返](0165-gift-descent.md) | 条件式双清俭与未完交付 |
| [CASE-0166　一份清俭](0166-gift-same-owner.md) | 恩怨使清俭重入，下一次只得一 |
| [CASE-0167　阵法召唤的资格](0167-summon-view.md) | 未确定势力与假设明置 |
| [CASE-0168　祸水禁止明置](0168-summon-blocked.md) | 假设也不能提前泄露暗将 |
| [CASE-0169　锋矢与穿心](0169-empty-armor.md) | 唯一防具先弃会发生两次回复 |
| [CASE-0170　天覆的队列](0170-cover-after-death.md) | 死亡使相邻成立，也可能令阵法无效 |
| [CASE-0171　二体力苦肉](0171-deduction-eligibility.md) | 国标不屈的资格与扣减时点 |
| [CASE-0172　同点创与珠联](0172-pearl-scars.md) | 支付两创和查重之间能移走一张 |
| [CASE-0173　国战总牌数](0173-deck-boundary.md) | 哪次请求会因一张之差判平 |
| [CASE-0174　激将的四段文字](0174-two-requests.md) | 使用与打出分别核对蜀、魏 |
| [CASE-0175　第一闪无效后再护驾](0175-two-dodges.md) | 已拒绝的是哪一次询问 |
| [CASE-0176　无双决斗只供一枚杀](0176-one-slash-twice.md) | 纳蛮取回同一实体再供 |
| [CASE-0177　供杀让主公使用](0177-handoff-to-use.md) | 换供牌人复核 H-14 |
| [CASE-0178　首个出牌阶段即可循环](0178-one-card-duel.md) | 一杀两方轮用，无需牌堆恰空，依赖 H-55 |
| [CASE-0179　伪帝的禁止指向谁](0179-one-card-exit.md) | 应答决斗与响应别人的激将 |
| [CASE-0180　同一枚判定牌回来](0180-judgement-return.md) | 结果仍黑，纳蛮的触发有别 |
| [CASE-0181　换改判顺位](0181-judgement-predecessor.md) | 已决定与无材料过位 |
| [CASE-0182　慷忾两次给同一张盾](0182-twice-given.md) | 清俭交还后第二份何时生效 |
| [CASE-0183　曹昂收到原坐骑](0183-horse-in-hand.md) | 回手仍不减距 |
| [CASE-0184　两次铁骑一次激昂](0184-two-rides.md) | 翻转牌序，首次受伤的手牌不同 |
| [CASE-0185　燕语次数是否可合算](0185-pooled-allowance.md) | 限定观察下的双向检验 |
| [CASE-0186　两次借刀杀反贼](0186-two-kills.md) | 两次奖惩与一次连破 |
| [CASE-0187　十四枚判定材料全部不中](0187-closed-judgement.md) | 无可选打断，任何洗序都离不开判定阶段 |
| [CASE-0188　四人发牌后的前缀](0188-lightning-prefix.md) | 首轮两人退场，151 次摸牌阶段后取尽 |
| [CASE-0189　七张锦囊配七张无懈](0189-spend-counters.md) | 克己跳弃后进入强制重复 |
| [CASE-0190　第十四次以前必命中](0190-one-card-break.md) | 仅换一张同名过河，另验手中留无懈与空堆 |
| [CASE-0191　七种退出尝试](0191-lightning-challenge.md) | 核对自传合法性、清理顺序与平局条件 |
| [CASE-0192　两反交换](0192-identical-rebels.md) | 限定技消耗与身份字面是否改变分开 |
| [CASE-0193　两局各有解](0193-blind-identity.md) | 焚心前本人不能保证两局都摸六 |
| [CASE-0194　第二次奖励缺一张](0194-identity-draw-limit.md) | 判平时南蛮还在处理区 |
| [CASE-0195　火攻后扣回手里的牌](0195-known-then-hidden.md) | 可以凭已知历史选择顺手目标 |
| [CASE-0196　见过不代表能拿](0196-known-not-selectable.md) | 选人、选区和随机获取的时点不同 |
| [CASE-0197　一笔或两笔跳过](0197-two-skips.md) | 判与摸之间有没有另一问。检验 0036 |
| [CASE-0198　巧变和神速同一时机](0198-same-gap.md) | 一把弩的归属与能否再弃装备 |
| [CASE-0199　先后两个坏判定](0199-delayed-skips.md) | 两段尚未来到就都被跳过，仍可在中间弃牌 |
| [CASE-0200　拿羽扇付神速](0200-fan-as-payment.md) | 先定目标不保留改火能力 |
| [CASE-0201　起手四张也定不出顶十一](0201-predeal.md) | 七星何时取牌，余堆相同，红桃 3 归属相反 |
| [CASE-0202　起手与清俭](0202-initial-gain.md) | 三次获得只有一次可以送牌 |
| [CASE-0203　继任首杀与藏机](0203-arrival-sword.md) | 同一玩家不直接决定继任者有无两项排序权 |
| [CASE-0204　第一次判定](0204-first-of-successor.md) | 挫锐针对这次入场后的第一次机会 |
| [CASE-0205　逆向救人](0205-arrows-direction.md) | 顺时针万箭，中途仍逆时针求桃 |
| [CASE-0206　逆向改判](0206-judgement-direction.md) | 夏侯惇刚烈所选对手和判定者分开 |
| [CASE-0207　先定方向再亮牌](0207-harvest-choice.md) | 六张临界，集智后平局，不能趁机改方向 |
| [CASE-0208　哪边是己方](0208-team-reference.md) | 无中给对手，两队数差一，可能平局 |
| [CASE-0209　能否保证两人都没赢](0209-sealed-bids.md) | 四格对照，天义禁杀和纵适拿回自己那一枚 |
| [CASE-0210　先失手，后失八卦](0210-later-loss-first.md) | 后一次屯田先完成，两次判定均在同亮前 |
| [CASE-0211　章武展示能否改变选择](0211-reveal-during-bid.md) | 失去前发生展示，另查双方选牌的承诺位置 |
| [CASE-0212　两人争一枚低点闪](0212-contested-bid.md) | 双方纵适都指原牌，先后决定是否抵消密诏的杀 |
| [CASE-0213　第二份纵适从哪里来](0213-second-zongshi.md) | H-52 换简雍，单份纵适另验 |
| [CASE-0214　七人局只剩五人](0214-game-and-live-counts.md) | 勤学读开局，举义读现存 |
| [CASE-0215　加上限后还没回复](0215-increase-before-healing.md) | 威重请求一张，死者有无手牌改变平局 |
| [CASE-0216　功獒与自救酒](0216-rescue-during-increase.md) | 外层求救未完，先增加上限再查是否回复 |
| [CASE-0217　崩坏同到一点](0217-adjust-or-lose.md) | 减上限后的威重、直接死亡与失去体力 |
| [CASE-0218　补至二未变](0218-different-derived-change.md) | 变化的依据与补牌数量不同 |
| [CASE-0219　两版反间](0219-declared-suit.md) | 确认时的黑桃和接手后的红桃 |
| [CASE-0220　只展示](0220-reveal-without-discard.md) | 小乔有手牌却无同花色可弃 |
| [CASE-0221　青釭剑也要弃](0221-discard-suit-scope.md) | 操作范围与失去前的有效面 |
| [CASE-0222　清俭后的选项](0222-choose-after-gift.md) | 只余匹配装备仍有一项可做 |
| [CASE-0223　反间中的奋激](0223-same-transfer-cause.md) | 同一换手，能否在展示前平局 |
| [CASE-0224　攻心](0224-watch-and-show.md) | 观看供本次展示选择 |
| [CASE-0225　缓释能否保住出牌](0225-watch-and-name.md) | 知情选择与打得出来 |
| [CASE-0226　恂恂看四取二](0226-four-to-two.md) | 余牌顺序由重铸读出 |
| [CASE-0227　观星零留顶](0227-top-or-bottom.md) | 同一区域重排与洗牌 |
| [CASE-0228　尚义遇红颜](0228-view-and-filter.md) | 有效牌面与定向弃牌 |
| [CASE-0229　1V1 过河](0229-visible-discard.md) | 看完手牌是否仍随机 |
| [CASE-0230　只有判定区有牌](0230-zone-without-property.md) | 过河可集智，顺手无目标 |
| [CASE-0231　反间的桃先救人](0231-peach-before-show.md) | 奋激摸回原桃，恢复到哪里 |
| [CASE-0232　首创与平局](0232-scar-before-peach.md) | 换响应人顺序或拒救 |
| [CASE-0233　燕语送回原桃](0233-peach-returns-twice.md) | 同一枚与另一次获得 |
| [CASE-0234　无法展示还比吗](0234-unshown-suit.md) | 清俭给小乔的三个预测 |
| [CASE-0235　反间前的 290 次摸牌](0235-peach-prefix.md) | 四人从分发后进入一张余牌 |
| [CASE-0236　两枚红桃 6 桃](0236-identical-peaches.md) | 同牌面和手数，下一步指向不同 |
| [CASE-0237　周泰活下来的三条路](0237-three-ends.md) | 停止依据和不依赖部分 |
| [CASE-0238　问道取回自装](0238-book-to-hand.md) | 手里多了装备，离槽仍有后继 |
| [CASE-0239　要术支付问道](0239-book-as-payment.md) | 摸二时费用还在处理区 |
| [CASE-0240　弃手里的要术再拿回](0240-book-in-hand.md) | 是否需预先指定取得对象 |
| [CASE-0241　天妒先拿要术](0241-book-taken-in-payment.md) | 取得对象在支付中消失 |
| [CASE-0242　死谏给出要术](0242-book-arrives-in-payment.md) | 支付时才进入相应区域 |
| [CASE-0243　无效却能收闪](0243-flash-for-silenced-hit.md) | 贞烈后还要走曹昂的机会 |
| [CASE-0244　桃在求救前还是后](0244-peach-before-payment.md) | 两人换座，一人死亡或得救 |
| [CASE-0245　第二次慷忾的桃](0245-second-gift-of-peach.md) | 王一与曹二谁先，决定生死 |
| [CASE-0246　把桃放在第一张](0246-first-gift-of-peach.md) | 同样存活，第一次求救的观察不同 |
| [CASE-0247　孙策到底摸哪一张](0247-one-draw-two-gifts.md) | 整牌一次与逐人次两次交错 |
| [CASE-0248　双股剑要靠另一人供牌](0248-sword-needs-other-target.md) | 先两次谋溃的动作依据 |
| [CASE-0249　太史慈对貂蝉用两次剑](0249-twice-one-sword.md) | 第一次只有一闪，第二次只剩一个选项 |
| [CASE-0250　第一次谋溃，第二次抵消](0250-deferred-discard.md) | 一份后段是否认另一个人次 |
| [CASE-0251　第二次谋溃，第一次抵消](0251-earlier-flash.md) | 后一次指定已完成，后一次结算尚早 |
| [CASE-0252　用谋溃先弃贯石斧](0252-axe-after-moukui.md) | 分清安排顺序的技能与执行弃牌的人 |
| [CASE-0253　救主的同一笔支付](0253-rescue-in-three.md) | 3V3 限定局面先后无法从后态区分 |
| [CASE-0254　桃前桃后的救主](0254-rescue-again-in-three.md) | 体力和牌均够，仍查是否用过 |
| [CASE-0255　珠联摸到斧能否换掉原费用](0255-advance-gift-for-speed.md) | 弃青釭还是弃斧影响藤甲 |
| [CASE-0256　珠联摸二与费用入弃](0256-draw-before-speed-discard.md) | 牌堆只剩一张时能否补到两张 |
| [CASE-0257　狮子和珠联都想回复](0257-lion-and-bond.md) | 最后一点由谁回，影响是否再摸二 |
| [CASE-0258　苦肉先弃狮再摸回](0258-lion-before-kurou.md) | 一血主公同牌换区后死亡 |
| [CASE-0259　借刀后再苦肉](0259-two-single-losses.md) | 外因与主动各失去一，红黑杀的附益不同 |
| [CASE-0260　酒杀改失去二](0260-drink-and-loss.md) | 五牌区分摸两组三和整取六 |
| [CASE-0261　一到负一再救回一](0261-loss-beyond-zero.md) | 扣减、可见数值下降和净变化各异 |
| [CASE-0262　回合全结束，对手仍在等](0262-four-suit-turns.md) | 单挑四枚异花色牌，任意洗序的条件循环 |
| [CASE-0263　两次换装才能开无中](0263-four-suit-order.md) | 四次使用的两条顺序和局部下界 |
| [CASE-0264　同牌位同次数，只差用过的花色](0264-four-suit-memory.md) | 选同一把武器，只一边能博图 |
| [CASE-0265　对手只多一张无懈](0265-counter-the-draw.md) | 能干预与愿意放弃的差别 |
| [CASE-0266　多装一次仍能博图](0266-one-swap-too-many.md) | 下回合从两张全取变三取二 |
| [CASE-0267　开回合要留几手](0267-four-suit-frontier.md) | 四枚限定域内一直保证博图的充要条件 |
| [CASE-0268　放权的额外回合改变替身读数](0268-last-extra-turn.md) | 上一回合不按额定轮次找 |
| [CASE-0269　给背面张飞的额外回合](0269-last-skipped-turn.md) | 跳过记录与曾发生的结束时分别查 |
| [CASE-0270　窃听使回合结束时有两个体力值](0270-listen-to-the-lion.md) | 刚到时与返回时相差一张牌 |
| [CASE-0271　旧胆守之后的上回合](0271-last-aborted-turn.md) | 已开始却未必经过指定时机 |
| [CASE-0272　旧胆守后八卦阵判的是哪张](0272-curse-after-danshou.md) | 用咒缚独立检查结束时有没有发生 |
| [CASE-0273　当时四点，现在上限只有三](0273-substitute-ceiling.md) | 按回复实数摸，过去事实照旧 |
| [CASE-0274　潜袭判两种红牌，只有一种关掉寒冰剑](0274-qianxi-heart.md) | 庞统的回复与直接死亡交叉核对 |
| [CASE-0275　司马懿打出最后一手替判](0275-ghost-without-cards.md) | 轮到寒冰剑时已经无牌 |
| [CASE-0276　张宝原本无牌，咒生效前摸二](0276-shadow-before-sword.md) | 多出来的一次防止机会 |
| [CASE-0277　先弃狮子，枭姬能洗哪张](0277-first-discard-draw.md) | 已经防止与能到伤害结束时分开 |
| [CASE-0278　第一次旋风拿掉寒冰剑后](0278-wind-after-prevention.md) | 再弃一件又来一次旋风 |
| [CASE-0279　两次改判都做完，谁手里还剩一张](0279-two-ghosts-one-sword.md) | 鬼才与鬼道对同一判定的不同后果 |
| [CASE-0280　乱武开头就死，戚乱能摸到谁的杀](0280-dead-luanwu-host.md) | 余下两人都出完杀才够三张 |
| [CASE-0281　同一张火杀杀死同两人，戚乱摸三还是摸六](0281-one-fire-two-orders.md) | 只改首目标，谁死在本回合就不同 |
| [CASE-0282　先杀反贼还是先传导](0282-reward-before-chain.md) | 按击杀发奖与按回合取史可分别失败 |
| [CASE-0283　决斗在戚乱前入弃吗](0283-duel-before-qiluan.md) | 打出已归，使用还有最后一个时机 |
| [CASE-0284　借刀让何太后杀自己，哪一张先算可洗](0284-two-cards-before-qiluan.md) | 两层结算的三种牌数 |
| [CASE-0285　青龙追杀时死去，原来的闪去了哪里](0285-chase-before-qiluan.md) | 三张足够，手里有没有借刀仍能区别 |
| [CASE-0286　挥泪的剑能否救回戚乱](0286-weeping-before-qiluan.md) | 残段燕语与外牌清理两项独立检验 |
| [CASE-0287　贾诩如何合法横置](0287-red-chain-for-weimu.md) | 六张实物铁索都不行，红牌蛊惑有条件通过 |
| [CASE-0288　四人各四张起手牌，怎样把两人横置并压到一体力](0288-qiluan-dealt-prefix.md) | 只指定六枚起手，首轮后不挑牌序 |
| [CASE-0289　不指定洗序，第几轮能分开摸三和摸六](0289-qiluan-any-shuffle.md) | 第七十五轮两人四张遗牌，清火杀后五张 |
| [CASE-0290　两张顺手牵羊让第七十六轮仍能摸牌](0290-qiluan-two-snatches.md) | 洗回两张，戚乱前一共只剩三张 |
| [CASE-0291　精确进入只有两张牌的乱武](0291-qiluan-two-discards.md) | 以两次拆桥把兵和乐送入下一次摸二 |
| [CASE-0292　若有人质疑第一轮那张铁索](0292-qiluan-challenge.md) | 可走到不等于何太后能保证 |
| [CASE-0293　不等第七十五轮，第二轮直接发动](0293-qiluan-second-round.md) | 同一副牌顶，乙能否再取得后三枚 |
| [CASE-0294　周泰与卧龙都明置，谁会先拿顶牌](0294-first-card-at-reveal.md) | 置创是消耗，八阵的判定还没开始 |
| [CASE-0295　看见两个点数再选珠联](0295-first-scar-can-be-seen.md) | 同四枚牌，盲选不能同时做到两项目标 |
| [CASE-0296　两边都平局，哪一张先拿走仍有差别](0296-three-cards-two-demands.md) | 两次要求两张不能一起检查四张 |
| [CASE-0297　一堆两张一堆两张，拿完第一批时发生什么](0297-shuffle-between-demand.md) | 创和手牌两次取尽，各有独立的洗入与可见性 |
| [CASE-0298　有三张创，移哪一张能免濒死](0298-how-many-extra-scars.md) | 重复总数与重复点数种类分开 |
| [CASE-0299　刚摸进的两桃，第一张移创后还轮得到本人吗](0299-bond-draws-two-peaches.md) | 国战不屈的实际回复与继续响应各有依据 |
| [CASE-0300　把第二枚桃交给尚未问过的下一位](0300-two-seats-two-peaches.md) | 取掉重复与回到一是两道不同门槛 |
| [CASE-0301　刚移走的红创，能赶上下家第一次洛神吗](0301-red-scar-and-luoshen.md) | 同一移动与明置各有后续，牌顶颜色可辨 |
| [CASE-0302　同一枚杀从手里或木牛下打出，邓艾都能屯田吗](0302-duel-from-cargo.md) | 马良拿回杀反打，先到平局的只有手牌分支 |
| [CASE-0303　同是回合外打出红杀，明哲与涯角分开问](0303-red-or-in-hand.md) | 角色、颜色、原区、打出时机各自给出依据 |
| [CASE-0304　最后一张手牌配一粮，能多选两人还是能绕开鸡肋](0304-halberd-and-cargo.md) | 材料清空手牌不等于使用手牌 |
| [CASE-0305　两枚黑粮当杀，谁移走哪几张](0305-two-supplies.md) | 受领两枚实体不补造两次打出或失牌 |
| [CASE-0306　粮是铁索，能不能像手牌一样重铸](0306-recast-from-cargo.md) | 直接使用、转化、重铸分别核准 |
| [CASE-0307　空城手里没有牌，仍能躲过万箭](0307-empty-hand-with-dodge.md) | 有响应选择不改杀与决斗的合法目标 |
| [CASE-0308　过河拆桥拆木牛，屯田能不能刚好用掉这枚粮](0308-cart-before-field.md) | 首移、随动与第二次清理的三种可辨预测 |
| [CASE-0309　四枚起手条件怎样让两堆刚好在拆木牛前用完](0309-last-draw-before-cart.md) | 第 289 次正常摸二后，夏侯氏交费用，曹植拿走 |
| [CASE-0310　同是黑桃三，拆和拿让下家差一张](0310-same-suit-another-draw.md) | 本次屯田一样成功，下次摸二才分开 |
| [CASE-0311　一枚粮因两件事入弃，燕语能有两次决定吗](0311-one-card-two-discards.md) | 新入弃、旧时机与当前仍在弃堆分开检验 |
| [CASE-0312　择一枚粮，能不能让屯田必判红桃](0312-two-supplies-one-field.md) | 取走其中一枚可以消去洗序的不确定性 |
| [CASE-0313　把屯田换成枭姬，只拿走一枚就不够](0313-two-supplies-two-draws.md) | 同一次离开宝物栏，先取一和先摸二的差别 |
| [CASE-0314　判定牌是闪，立刻交给邓艾为何还挡不住杀](0314-gift-inside-whirlwind.md) | 旋风第二次操作读取第一次期间新收到的牌 |
| [CASE-0315　只剩一次燕语，什么时候交闪决定它能否留下](0315-last-gift-window.md) | 把多一次拒绝后的询问变成能否留住一张牌 |
| [CASE-0316　两张原牌时，凌统能不能确保邓艾没有闪](0316-whirlwind-sword.md) | 保留一件武器，消去初始只有一牌的条件 |
| [CASE-0317　五人从起手走到只余一次燕语](0317-whirlwind-dealt-prefix.md) | 两次用同一枚桃，指定动作不需要有利洗序 |
| [CASE-0318　只换一次给闪的时机，何时摸得到反贼奖](0318-whirlwind-reward.md) | 同四枚入弃牌与一枚尚在处理的杀 |
| [CASE-0319　允许再给一次，哪一次入弃可以把闪交回来](0319-a-second-allowance.md) | 仅保留一张闪区分不了花掉几次机会 |
| [CASE-0320　三枚梅花七都当南蛮，祝融能拿到几种](0320-three-club-sevens.md) | 虚拟牌信息相同，巨象还要回查原材料 |
| [CASE-0321　两张南蛮合成一张南蛮，奸雄与巨象各拿几枚](0321-two-invasions-as-one.md) | 整体操作与技能额外要求分开 |
| [CASE-0322　一枚无懈能否抵消以它为材料的南蛮](0322-answer-own-material.md) | 两次使用同时在场，只有一次当前在处理区 |
| [CASE-0323　同一枚无懈抵消第二人与第三人的南蛮](0323-answer-again.md) | 两次响应各自清理，原使用没有第三次入弃 |
| [CASE-0324　南蛮还在结算，一枚杀已经由两个人分别打出](0324-one-slash-in-three-roles.md) | 天香前移奸雄，纳蛮接力打出，三次声明只用一枚 |
| [CASE-0325　把曹操移到小乔之前，拿到的杀还能反打自己吗](0325-same-invasion-reversed.md) | 先拿牌与先失去本次响应机会不能互换 |
| [CASE-0326　起手两张黑桃 K，第一轮就能看出区别](0326-two-kings-opening.md) | 同一局给于吉选择，无懈能救第三人，真南蛮不能 |
| [CASE-0327　南蛮作为遗牌离开，作为丈八的材料回来](0327-the-invasion-returns.md) | 同一枚牌有两份未完使用和两次进入处理区 |
| [CASE-0328　一路正常交还，祝融和孝德奸雄各能拿什么](0328-normal-spear-return.md) | 在杀的受到后先取或不取，原南蛮均不重收 |
| [CASE-0329　南蛮、借刀、丈八杀一起完毕，南蛮该由谁清](0329-three-ends-one-card.md) | 真正命中三层，分开剩余材料与清理先后 |
| [CASE-0330　把第二张黑桃 K 交给朱然，谁拿真南蛮](0330-leave-the-invasion.md) | 杀的牌面不变，巨象实际得牌不同 |
| [CASE-0331　三项结束后的顺序能否真的看出来](0331-three-distinguishable-cleanups.md) | 两次燕语给不同的人，六种顺序六份结果 |
| [CASE-0332　八人第一轮，不求特定摸牌顺序即能同时停三层](0332-first-turn-three-ends.md) | 从九个起手位置到同一实体的两次进入 |
| [CASE-0333　丈八换为银月枪，少了哪一项有据的出口](0333-before-use-again.md) | 同牌回到处理区，使用前段仍不能按使用完毕清掉 |
| [CASE-0334　三个存活者，两枚牌，三次没有交还的使用](0334-three-players-three-uses.md) | 同一枚黑桃 K 形成南蛮和无懈，另一无懈还在使用牌时 |
| [CASE-0335　多一点体力，为什么反而摸不到牌](0335-peach-before-the-limit.md) | 主公先死、发动时平局和摸桃后中止是三条路径 |
| [CASE-0336　同一张救命桃是朱然摸走，还是荀攸摸走](0336-who-gets-the-rescue.md) | 造成后先选，放弃才到受到后，智愚还能改变原南蛮的响应 |
| [CASE-0337　第二轮的一张杀，决定第七十五轮有没有桃可摸](0337-second-turn-target.md) | 九枚指定起手，前 297 次正常摸二不挑洗序 |
| [CASE-0338　少囤一轮，能否再说体力多一就平局](0338-zero-before-spear.md) | 同一策略提前一轮，分开库存阈值和洗牌时刻 |
| [CASE-0339　不发动两个摸牌技，两枚无懈哪一枚先到弃堆](0339-answers-after-the-flash.md) | 三层照常交还，空堆不会自动宣判平局 |
| [CASE-0340　典韦能否一边弃青釭一边靠它够到对面](0340-separate-assaults.md) | 两个版本里“并”连接的操作不同 |
| [CASE-0341　反馈想拿走强袭选定的那把剑](0341-sword-before-loss.md) | 先定位第一次失去，没有证成能抢未付费用 |
| [CASE-0342　拿不到剑，刚烈就能判到它吗](0342-sword-before-judgment.md) | 用一张和零张区分已失去与已可判 |
| [CASE-0343　郭嘉只想看两张，哪一张是第二张](0343-sword-for-the-view.md) | 先补底再看，两次单独操作会给出假前缀 |
| [CASE-0344　姻礼把对手刚弃的武器收走，强袭还成立吗](0344-sword-as-gift.md) | 费用完成以本次移动为据，效果仍可执行 |
| [CASE-0345　最后一点体力换一次强袭，牛金先摸还是先受伤](0345-assault-with-last-life.md) | 同一平局也有不同伤害履历，递补时刻另给 |
| [CASE-0346　黄月英把剑留给下一人，牛金能摸出第三张吗](0346-legacy-or-third-draw.md) | 移出和入弃相差一枚，造成死亡的杀还不能补数 |
| [CASE-0347　何进弃夏侯渊的连弩，夏侯渊随后能拿回它吗](0347-which-death-discard.md) | 执行者、原属和系统清区各选出不同集合 |
| [CASE-0348　何进只有一张手牌，肃资为什么可能取两张](0348-dying-owner-or-zone.md) | 延祸看拥有，系统看区域，判定区的乐单独试 |
| [CASE-0349　肃资拿得最多，反而用无中生有判平](0349-loot-and-draw.md) | 一次死亡所涉四枚牌，下一次摸二重新验数 |
| [CASE-0350　都能摸两张，先发继任手牌却不可能摸回杀](0350-before-the-final-slash.md) | 杀清理前后移空原牌堆，改变可洗的组合 |
| [CASE-0351　同一枚杀对前后两人各用一次，韩遂能否逆乱](0351-new-opponent.md) | 同一玩家继任，使用记录按角色分开 |
| [CASE-0352　孙尚香在对手回合打赢决斗，能收对手遗下的剑吗](0352-marriage-outside-the-turn.md) | 追溯原属不延长回合，分清姻礼和燕语 |
| [CASE-0353　夏侯渊用神速杀死黄月英，能取哪把武器](0353-legacy-under-slay.md) | 排除另一份弃置和没有实体的杀，复核肃资范围 |
| [CASE-0354　最后一次换武器和杀人的先后，只差一枚吗](0354-last-swap-first.md) | 同一局两种先后，出牌花色与待洗牌数一起改变 |
| [CASE-0355　貂蝉登场结束吕蒙回合，接着是谁的摸牌阶段](0355-end-turn-with-suits.md) | 翻一张行动顺序表还不够，先查博图再查余量 |
| [CASE-0356　杀换一种花色，平局从貂蝉的摸牌阶段移到吕蒙](0356-one-card-after-arrival.md) | 只改变使用史，不改变余量或登场顺序 |
| [CASE-0357　貂蝉已登场，何时能一直等不到自己的第一个回合](0357-waiting-after-arrival.md) | 一次有利分发后反复不挑洗序，分开两种保证 |
| [CASE-0358　先发后清，吕蒙能否连续第二次博图](0358-receipt-before-cleanup.md) | 手里的杀和连弩同花色，四枚最多三花 |
| [CASE-0359　吕蒙留六张闲牌和七张，哪一次才看出差别](0359-the-cost-of-extra-cards.md) | 慎拒只在真实弃牌阶段读取，超限会改下一轮余量 |
| [CASE-0360　貂蝉同在击杀后登场，也可能没有回合可结束](0360-no-turn-to-end.md) | 本人回合内决斗失败，继任不得跳过对手将来回合 |
| [CASE-0361　关羽登场，对方没有装备能选全弃吗](0361-flood-empty-slot.md) | 检查水淹的选择、视为使用和空操作 |
| [CASE-0362　孙尚香一次失去两件，第一次回满后还有什么可选](0362-two-chances-one-release.md) | 两件都未入弃，已有两份枭姬 |
| [CASE-0363　同样失去剑和盾，第二次枭姬能不能摸回剑](0363-sword-before-shield.md) | 寒冰依次，水淹同时，余量一张足以分辨 |
| [CASE-0364　第一件失去后改选摸牌，关羽还能保证弃到盾吗](0364-second-cut-new-choice.md) | 摸来两手改变第二次选择，但未必改变谁有权选 |
| [CASE-0365　水淹生效，孙尚香又摸回刚才两张无懈](0365-two-counters-for-draw.md) | 两张无懈先入弃，摸回时已过生效前 |
| [CASE-0366　两次枭姬合成摸四，漏掉了哪一次选择](0366-first-recovery-last-draw.md) | 第二次可以改选回复，平局前也可能已看过两张 |
| [CASE-0367　关羽改用一件红装备当杀，姻礼认得吗](0367-red-equipment-after-slash.md) | 失去的装备与使用结束的杀分属不同判断 |
| [CASE-0368　张角用手中装备改八卦，孙尚香能否姻礼](0368-equipment-becomes-judgment.md) | 打出转作判定不重复失去，原判牌由张角取得 |
| [CASE-0369　姻礼先拿走黑装备，为什么枭姬反而先平](0369-take-or-draw-after-judgment.md) | 只余一张，先拿与先洗改变下一次请求 |
| [CASE-0370　手里都有刚才两张，寒冰剑还要不要再弃](0370-two-ways-to-have-two.md) | 同一手数和牌面，第二次弃置已经做过或仍欠一次 |
| [CASE-0371　鬼才和鬼道都改黑，谁让枭姬刚好够摸](0371-replace-and-substitute.md) | 代替与替换对原判定牌有不同的指令 |
| [CASE-0372　拿寒冰剑自己去改判，还能靠它防伤吗](0372-spend-the-ice-sword.md) | 判定阶段能失去的装备与随后可以发动的装备不同 |
| [CASE-0373　判黑后手里的闪还在，判红却不用它](0373-consume-an-answer.md) | 改判两路都能抵消杀，实物闪只有一路入弃 |
| [CASE-0374　不靠改判，两次弃置也能在相同牌位上分出先后](0374-same-table-different-step.md) | 换下旧武器产生一次姻礼，两个返回点相差一份责任 |
| [CASE-0375　伏完弃桃再弃弩，究竟还欠孙尚香几次弃牌](0375-strike-or-sword.md) | 同一次杀，移区的动作与次序都一样，父事件不同 |
| [CASE-0376　四人第一轮，只定五枚起手就有同样的返回点](0376-opening-five-positions.md) | 不指定牌顶，不要求随机弃中哪张 |
| [CASE-0377　方块二闪一对，吕布如何读出此前的差别](0377-two-identical-dodges.md) | 同一张杀被防止，下一张杀却分出主公死亡和存活 |
| [CASE-0378　第一轮约定，弃对方哪张都不改变两路生死](0378-a-turn-one-death.md) | 手牌分发、四个牌堆位置与无救援限制分开 |
| [CASE-0379　排除救援后，随机弃哪一闪都一样](0379-remove-the-choice-to-save.md) | 检查救援、距离、额定次数和洗牌是否偷带前提 |
| [CASE-0380　伏完如果想拆弩又留不超过一手，哪条路能保证](0380-one-dodge-four-answers.md) | 同一副暗牌，先有的闪和后来摸到的闪分开 |
| [CASE-0381　下一把杀换成普通要求，桌面分歧还有意义吗](0381-when-two-dodges-stop-mattering.md) | 最终同样活着，抵消后手里仍差一张 |
| [CASE-0382　两张同样被抵消的无中，下一张决斗都是第二张吗](0382-counter-before-benevolence.md) | 只改前一张的目标，牌位与所有使用的牌名相同 |
| [CASE-0383　陆逊最后一手是决斗，刘备还能弃哪张](0383-hand-between-use-and-aim.md) | 连营先给出可弃牌，仁望又引出一次连营 |
| [CASE-0384　两人手牌最终相同，谁受到决斗的一点却相反](0384-same-card-different-harm.md) | 同一张杀因弃置或打出离开，第二次连营取同一手 |
| [CASE-0385　各一点体力的刘备和陆逊，先判谁死](0385-damage-or-no-return.md) | 已经发生的两次摸牌不能代替追查哪一次失手 |
| [CASE-0386　无懈抵消刘备的无懈，算对刘备使用了吗](0386-not-an-attack-on-the-user.md) | 牌目标与使用者不同，不能跨一层补人 |
| [CASE-0387　先杀再决斗，仁望合计还是分别计次](0387-mix-attacks-and-tricks.md) | 改变第一张牌的类别，仍可保留决斗前两人手牌 |
| [CASE-0388　第三张还算仁望吗，前面没有牌可弃怎么办](0388-x-is-an-index.md) | 使用次序、机会是否存在和实际发动数分离 |
| [CASE-0389　沮授先过河后无懈，最后用完的是哪张](0389-nested-last-use.md) | 声明和完毕相反，还没完的过河已经算使用过 |
| [CASE-0390　两张铁索各自与上一张的候选完全同花同点](0390-two-matching-chains.md) | 同为黑色，不依赖只同花色或只同点数 |
| [CASE-0391　同一副分发，只换用哪枚无懈，铁索还能摸一吗](0391-choose-which-nullification.md) | 一轮中两层无懈，无需另换牌堆 |
| [CASE-0392　这次渐营恰好供上享乐要弃的一张基本牌](0392-supply-the-basic.md) | 只同花色，能付和愿意付各有作用 |
| [CASE-0393　没摸到基本牌与本来有一手闪](0393-real-hand-not-ready.md) | 给相同的摸一机会，两次反查按钮和失血 |
| [CASE-0394　决斗中打出过杀，下一张仍找决斗吗](0394-played-after-duel.md) | 点数花色同时相同，最近一次打出不插队 |
| [CASE-0395　都声明了铁索，重铸和使用能留下一样的上一张吗](0395-exchange-or-use.md) | 上一次经过处理区的实体可能是另一次操作 |
| [CASE-0396　用过没有花色的闪，还能取借刀给铁索配对吗](0396-the-absent-suit.md) | 拿到对手交的武器与视为使用闪的两种历史 |
| [CASE-0397　判定牌和下一张顺手同花同点，八卦能借用这个印面吗](0397-red-does-not-belong-to-dodge.md) | 成功判红只证明可以视为闪，真闪另计 |
| [CASE-0398　无双的两次八卦都判红，两次缺值能否算相同](0398-when-neither-has-a-suit.md) | 能找出两张牌，与能在两张上找出同一值分开 |
| [CASE-0399　第一张闪对杀无效，第二张真闪仍能从它摸一](0399-the-first-ineffective-dodge.md) | 两张方块 2 实有同花同点，对照两次虚闪 |
| [CASE-0400　一次真闪一次八卦，调换先后能改变下一张桃吗](0400-exchange-the-two-dodges.md) | 同样的两枚方块 2 闪离场，最后一张用过的牌面不同 |
| [CASE-0401　四人第一轮让两枚同面闪分别作判定和手牌](0401-two-dodges-from-the-deal.md) | 完全相同的起手和牌堆，改第一次如何响应 |
| [CASE-0402　桃都能救回一点，只有一路能再付享乐](0402-the-patient-and-the-payment.md) | 同样判红和真闪抵消后，是否能令第三人受到伤害 |
| [CASE-0403　只让两次视为使用相邻，两张都没有花色的争议会伤到谁](0403-twice-without-a-face.md) | 复用开局但去掉真闪，给待核两读不同可见后果 |
| [CASE-0404　把四枚红桃的桃变成两张杀，有几种点数次序](0404-four-hearts-six-orders.md) | 列完六种配法。颜色、花色、点数与实际材料数分开 |
| [CASE-0405　四张桃已经全拿去用杀，哪一支还能付享乐](0405-spend-four-peaches.md) | 关平让第一次不计次数，仍给第二次渐营作上一张 |
| [CASE-0406　两人都因第二张杀摸一，谁先摸能否交给牌表顺序决定](0406-draw-first-and-pay.md) | 合格项相同，若倒序则两个摸牌者的所得互换 |
| [CASE-0407　同一份四人开局，给四枚桃配对就能决定第二次伤害吗](0407-pairing-from-the-deal.md) | 同色同名材料、第一张同为 K，给出牌堆五枚与两条守恒式 |
| [CASE-0408　以一枚印着 K 的杀排除两边同时缺花色](0408-borrow-one-real-king.md) | 同一次点数上限，用单实体与两枚实体作双向校正 |
| [CASE-0409　不红的杀会被仁王盾挡住吗](0409-three-colors-two-questions.md) | 龙吟看红，仁王盾看黑，混色一项都没有 |
| [CASE-0410　如果第一张杀没得到龙吟，第二次还能补办吗](0410-not-reserved-for-its-author.md) | 先判空闲可用，再谈同窗的触发。遗漏第一项不能靠第二项补救 |
| [CASE-0411　准备让丙杀乙，乙已经是借刀的目标了吗](0411-intended-is-not-a-target.md) | 先对丙用借刀，再令乙决定是否成为持刀人 |
| [CASE-0412　诸葛亮交出最后一手，空城挡杀后谁拿弩](0412-the-new-user-takes-the-weapon.md) | 两人都使用过，只有接手的人收武器，入手又开城 |
| [CASE-0413　把交出的手牌换成装备，谮毁还成立吗](0413-hand-over-the-spear.md) | 成为使用者不再需要本人能被借刀选择 |
| [CASE-0414　后加入的持刀人先出杀，原来那把弩该交谁](0414-new-target-acts-first.md) | 乙加入时保留另一份约定，先响应后空城 |
| [CASE-0415　只换座序，同样两对持刀人变成两次伤害](0415-two-live-orders.md) | 丙抢在空城以前可以出杀，反查目标的人次编号 |
| [CASE-0416　同样是乙交丈八给甲，哪一次仍由甲使用借刀](0416-two-ways-of-giving.md) | 手牌武器和体力全同，沿途使用履历分成两种 |
| [CASE-0417　第一轮从五件武器走到相互指定的两份借刀要求](0417-the-crossed-loans.md) | 给一份分发和三种接续，复核武器实际去了谁手里 |
| [CASE-0418　弩刚到诸葛亮手里，下一次查空城时能不能决斗](0418-return-the-weapon-after-the-test.md) | 同一名诸葛亮在同一张借刀里两次改换可选性 |
| [CASE-0419　黄月英接手决斗，能为它补一次集智吗](0419-cannot-replay-the-window.md) | 借来的使用记录不重开早已过去的使用牌时 |
| [CASE-0420　同一张杀，孙鲁班没无双，接手的吕布有](0420-inherit-the-later-window.md) | 接下来的指定目标后仍要按新的使用者检查 |
| [CASE-0421　同样黑杀两点，酒和古锭刀能否互代](0421-two-points-different-costs.md) | 同次伤害的数值与基数被谁改过，华雄会追问 |
| [CASE-0422　白银狮子都压成一点，体力五的华雄能否吃桃](0422-five-does-not-mean-wounded.md) | 数值相同而受伤条件相反，另去掉换使用者 |
| [CASE-0423　同一份分发，第一轮只换酒给谁，五点体力有何不同](0423-reach-five-in-two-ways.md) | 甲先定酒，乙指定后用无双，丙最后问恃勇 |
| [CASE-0424　红杀再带酒，华雄会不会被扣两次上限](0424-a-red-witness.md) | 同一张牌两个理由只触发一次，完全防止则都没有 |
| [CASE-0425　甲把酒给乙，再让乙自己声明出杀，读哪一句](0425-drink-for-someone-else.md) | 拿走谮毁，隔离酒的效果句和说明句中的指代 |
| [CASE-0426　乙是酒的目标，但到谮毁才接手甲的杀](0426-wine-and-a-late-claim.md) | 先确认喝酒的条件，再查下一次杀要在何时认领 |
| [CASE-0427　古锭刀不能再加，恃勇是否还看得见杀](0427-new-harm-old-channel.md) | 转移后谁是直接结算目标，与造成伤害的是哪张牌分开 |
| [CASE-0428　小乔两次天香，一张雷杀在华雄身上留下几次伤](0428-one-thunder-two-gifts.md) | 按原例改造两名横置者，分开连环标识与目标人次 |
| [CASE-0429　两次各扣二，天香合计可能摸三、四、五或六](0429-four-draw-counts.md) | 分开每次是否因恃勇减上限，反推先前的裁定 |
| [CASE-0430　还轮不到华雄用闪时，谁决定他能不能摸到第四张](0430-why-the-fourth-dodge.md) | 同一张杀的第二个目标仍可响应，天香给牌决定能否有闪 |
| [CASE-0431　牌堆第四张闪，是华雄保命用还是主公杀反的奖](0431-the-fourth-card-or-the-bounty.md) | 给四人第一轮的完整分发条件，排除外救 |
| [CASE-0432　只把闪前移一位，恃勇与上限争议还看得见吗](0432-shift-the-dodge-one-place.md) | 生死重新相同不代表前面的差别消失 |
| [CASE-0433　换白银狮子，两次天香都不用摸，酒还在传导伤害上吗](0433-two-zero-payments.md) | 先按白银把两点改一，再以实扣传导 |
| [CASE-0434　撤酒留红杀，分开渠道和酒究竟修正谁的争议](0434-the-red-control.md) | 只问同一枚红色杀经转移和传导还能否触发恃勇 |
| [CASE-0435　换标华雄和山蔡文姬，能否删去恃勇的解释再检验](0435-song-without-valor.md) | 原文明确天香转伤可悲歌，取使用渠道和实际伤害两项 |
| [CASE-0436　同一次方块悲歌，先唱还是后唱会吞掉哪张牌](0436-two-diamond-judgments.md) | 两次各扣二，悲歌摸二，天香摸二再四，两路摸牌总数相同 |
| [CASE-0437　十二手、两点体力、同一牌顶，能否挡住同一张杀](0437-twelve-cards-or-one-dodge.md) | 在对丙直接生效前只数手数，漏掉唯一一枚闪的去向 |
| [CASE-0438　同一份分发，蔡文姬只改哪一次唱，反贼生死反转](0438-the-song-opening.md) | 九张顶牌的分配、弃堆、击杀奖逐项核对 |
| [CASE-0439　为防漏判，悲歌完全不唱和两次都唱也要核](0439-two-timings-four-options.md) | 第二次判定处会因前一次选择改变，不能先标好固定答案 |
| [CASE-0440　两个未知方块对换，有没有保证使华雄阵亡的办法](0440-which-diamond-is-hidden.md) | 逐个牌序都有办法，第一次决定时却没有共同合法策略 |
| [CASE-0441　只把会用来判定的闪换成红桃闪，吞掉它还会死吗](0441-why-a-heart-is-different.md) | 判定先回复，天香少摸一张，直接伤害后多留一点 |
| [CASE-0442　同一张杀对同一人，第三次悲歌还能不能唱](0442-one-more-song-for-a-survivor.md) | 前三次都存活才可问，每次实际伤害有独立机会 |
| [CASE-0443　四匹加一坐骑能让全场没有人够到别人吗](0443-empty-range-witness.md) | 列出有向距离，分开数值为一和范围内有几人 |
| [CASE-0444　驱虎赢后没有人可打，为什么仍能拼点](0444-quhu-without-someone-to-hit.md) | 用原例检验自身是否能补足空范围，没赢支另算 |
| [CASE-0445　我能打到谁与谁能打到我，去掉一匹马就不同](0445-who-reaches-the-recipient.md) | 同一角色攻击范围内无人，解烦仍有两人会答 |
| [CASE-0446　解烦能选择一人，却没有一个人需要选择一项](0446-empty-responder-list.md) | 全空、只有别处能做、所选恰可做三种输入 |
| [CASE-0447　空问以后发动弓骑，能不能再解烦](0447-does-a-limited-skill-remain.md) | 没有手牌变化也可能实际用掉一次限定技 |
| [CASE-0448　四人第一轮四匹马，只换韩当先不先装备](0448-four-horses-from-deal.md) | 相同分发给两次合法性争议和一次共同的后续询问 |
| [CASE-0449　各取一个没有人响应的目标，哪次可以用完限定技](0449-empty-or-not-one-horse.md) | 用两份可以逐项观察的询问区分全局、所选、只看合法目标 |
| [CASE-0450　一人只剩一个合法选项，和根本没人选能一样吗](0450-zero-with-someone.md) | 撤一匹马并指定唯一武器，比较无人、强制、可任选 |
| [CASE-0451　能发出指令，就算这项有一件事可做吗](0451-an-order-alone.md) | 用全满琴音排除一条普遍捷径，分清选项与发动 |
| [CASE-0452　把剑交给谁，谁的攻击范围会变大](0452-transfer-is-not-equip.md) | 剑进手，满血与空范围相交，交牌能够完成 |
| [CASE-0453　有一个人要选却无项可选，和没有人要选一样吗](0453-who-is-wounded-who-is-in-range.md) | 固定一个接手者，在零、一、二项间逐格对照 |
| [CASE-0454　原来能回复，交出白银狮子后能不能再选回复](0454-the-lion-removes-the-only-option.md) | 移动内部的必发回复早于选择，付款无法撤销 |
| [CASE-0455　交出坐骑，自己成了唯一能挨打的人](0455-the-horse-adds-the-only-option.md) | 交出前没人可伤，付款后距离改变而新增资格 |
| [CASE-0456　白银狮子和绝影一起交，唯一可选项对调](0456-two-gifts-swap-the-choice.md) | 先回复再受伤，借狂骨核对来源和取距时点 |
| [CASE-0457　第一轮不多出一张牌，只改蔡夫人先装备几件](0457-a-first-round-transfer.md) | 由同一分发出三个局面，用接下来的桃选谁区分 |
| [CASE-0458　空槽和把自己的装备交给自己，能不能消耗限定技](0458-what-cannot-be-given.md) | 对照遗计、明策和零张交付，不照搬甘露 |
| [CASE-0459　同一把剑，同一个接手者，换成明策能摸牌吗](0459-someone-else-has-to-answer.md) | 交付后无目标的明文出口只归相应技能 |
| [CASE-0460　交牌时范围里只有空城，等明策问完已经能出杀](0460-a-target-after-the-gift.md) | 清俭先把火杀交给空手诸葛亮，后续视为使用的是普通杀 |
| [CASE-0461　清俭交来的火杀能参与密诏，却又让这张杀用不出去](0461-bid-to-close-the-gate.md) | 同一张既打开拼点资格，也在扣牌时恢复空城 |
| [CASE-0462　燕语令诸葛亮拿回刚拼出的牌，空城能挡密诏吗](0462-the-bid-returns-before-the-slash.md) | 清牌后的移动插入和拼点后句先后会改变一点体力 |
| [CASE-0463　空手、有牌、空手、有牌，哪一步决定选人](0463-one-card-four-times.md) | 以四个可分辨输入排除提前选人、过早用杀与沿用旧答 |
| [CASE-0464　第一轮把同一枚红桃七交出去两次，再从弃堆拿回](0464-same-bids-same-first-round.md) | 明策和密诏从相同分发走到相同中段，密诏两路单改燕语 |
| [CASE-0465　拿回的若是一张闪，最终满血能说明没用杀吗](0465-give-back-a-dodge.md) | 改一枚材料后能合法用杀也能出闪，随后空城不追溯 |
| [CASE-0466　没有赢家和赢家不能用杀，哪个还需要看空城](0466-tied-or-turned.md) | 乙换拼点牌，改成平点或让空手的诸葛亮赢 |
| [CASE-0467　藤甲拦住的杀和空城拦住的杀，差在哪一步](0467-a-shield-without-a-target.md) | 从同一套装备区分攻击范围、选择目标、实际使用和无效 |
| [CASE-0468　烈刃也等拼点牌回手才拿吗](0468-before-the-bids-leave.md) | 用明确在赢后执行的技能检验不能把后句一律推到弃牌以后 |
| [CASE-0469　手数、牌位和体力相同，决斗第一张杀入弃时谁能接住](0469-one-more-return.md) | 从同一局部切面分开燕语已取两张和三张的两条路 |
| [CASE-0470　四人分发后各六张，木牛藏下一张决斗](0470-store-one-duel.md) | 摆出第一轮所有牌及以后两摸一判，主公到一 |
| [CASE-0471　先把挡过杀的闪和杀都给夏侯氏，燕语还剩几次](0471-dodge-then-slash.md) | 只发动一份，先分清内外两张的入弃原因 |
| [CASE-0472　同一张闪入弃一次或两次，整理后两路手牌完全相同](0472-put-the-dodge-back.md) | 密诏能否使用杀改变燕语余次，逐枚核对一百六十二张 |
| [CASE-0473　同样的一血主公使用同一张决斗，谁先失去体力](0473-same-duel-opposite-harms.md) | 两路只换一次燕语，决斗的伤害方向倒转，一路主公死亡 |
| [CASE-0474　主公、夏侯氏、界夏侯惇各自能保证什么](0474-who-can-keep-the-lord-alive.md) | 选定决斗后的响应和要不要冒险是不同的保证 |
| [CASE-0475　木牛从没装粮，能否保留同样的反例](0475-no-stash-just-return.md) | 改由清俭分交决斗和闪，查清依赖是否真的需要 |
| [CASE-0476　若强行在拼点赢后立刻用杀，哪一层先变](0476-an-earlier-door.md) | 分别撤清牌先后、第三次机会、共同分发与特定第二动作 |
| [CASE-0477　剩最后一次燕语，抢先拿闪还是等前面的杀](0477-two-possible-supplies.md) | 只换一张暗粮，其他人的后续决定相同，给出可区分的问题 |
| [CASE-0478　万箭齐发，看到是什么才想拿闪来得及吗](0478-the-arrows-come-first.md) | 列全闪的去向，逐人检查是否出现第二张能取的闪 |
| [CASE-0479　南蛮入侵，前面打出的一张杀能不能接给最后一人](0479-borrow-the-first-answer.md) | 先打出的牌清完才轮后座，取闪会用掉机会 |
| [CASE-0480　四人第二轮，两副牌只对调木牛里的锦囊与牌堆底](0480-where-did-the-cart-go.md) | 列二十六张实物与行动，把同一提问做成两份不可区分的输入 |
| [CASE-0481　每副牌都能保命，丁能不能凭自己所知选对](0481-one-question-no-common-answer.md) | 列出同一观察下全部可行的第一次决定，比较两个输入的交集 |
| [CASE-0482　先看过粮，送回去以后还能作决定吗](0482-the-cart-returned.md) | 调换两张起手，木牛真到过丁处，再恢复每张牌的区域 |
| [CASE-0483　已经看过不等于现在还能看，也不等于有人肯出杀](0483-knowledge-without-control.md) | 分开持有、观察历史和他人的选择范围 |
| [CASE-0484　把问题提前到上一张杀刚入弃时，能否不看粮也活](0484-save-the-earlier-slash.md) | 早一步先给自己杀再取闪，不必猜群体锦囊 |
| [CASE-0485　多余一次燕语，能不能等完整张牌结束再取](0485-one-more-use-is-not-one-more-target.md) | 同一枚闪的原机会不能延后，多一次只允许等下一次入弃 |
| [CASE-0486　两匹马先后使用，能否只保留各自最终在哪个槽](0486-order-of-two-horses.md) | 对当前两问可交换，换成后续决定依据就不同 |
| [CASE-0487　甲丁各自只凭本人能看到的事，能不能让丁活下来](0487-read-the-horses.md) | 公开先后确能影响共同办法，但没有替丁看粮 |
| [CASE-0488　两匹马是甲自由选的，丁能从先后断定是哪种粮吗](0488-a-free-choice-is-not-a-promise.md) | 同一可见顺序容许两种暗粮，没有约定不作保证 |
| [CASE-0489　甲的木牛给乙看过，丁没看过，乙拼哪张有关系吗](0489-who-has-seen-the-supply.md) | 同样能赢的两张铁索，分别改变有无观察依据 |
| [CASE-0490　同名同色同点，两枚铁索让丁知道的内容相同吗](0490-black-queen-or-black-queen.md) | 确见花色与只给点数两组比较，排除额外旁路 |
| [CASE-0491　扣牌时尚未亮出，拼点清牌时才要决定拿不拿](0491-late-delivery-of-the-answer.md) | 收齐输入的次序不提供第三种公开行动 |
| [CASE-0492　知道的人、行动的人、能看见行动的人不一定相同](0492-whose-information-counts.md) | 用同一组后续比较四种条件，区分存在、保证和取得权限 |
| [CASE-0493　两张黑桃八都能赢，推演里的编号能不能替丁分辨](0493-two-eights-on-the-record.md) | 改为两枚题内不可区分的普通杀，同时入弃还多一个可取对象 |
| [CASE-0494　两份燕语、两张同入弃的牌，究竟有几次可供选择](0494-two-takes-four-questions.md) | 把已用余额和一份对于某枚的未答机会分开 |
| [CASE-0495　余额同为零和一，能不能再取桃却不同](0495-which-opportunity-was-declined.md) | 只改先前对桃放弃哪份，给杀的贡献者保持不变 |
| [CASE-0496　贯石斧迫使一血张飞再受伤，哪一路能用桃](0496-the-axe-lands.md) | 同一局部状态只差还有谁能取回桃，先给再救 |
| [CASE-0497　从第一轮当先开始，怎样把两份燕语分别用到只剩一次](0497-first-phase-two-credits.md) | 一枚杀两次使用，另一枚杀在决斗中由两人先后打出 |
| [CASE-0498　同一次弃置两张牌，让第一份交杀再让第二份交桃](0498-both-payments-are-basic.md) | 给出四人第一轮完整输入以及首个依赖可分放弃的时点 |
| [CASE-0499　如果每张只能决定一次，原作者合计六次会怎样](0499-one-decision-per-card.md) | 三种问法的第一处差别和不受影响的结果 |
| [CASE-0500　在同批开始以前和全部交还以后，哪部分可以放心合计](0500-project-at-the-edge.md) | 分别构造两个方向，明确有限等价与反例并存的位置 |
| [CASE-0501　这次已经不要桃，剩下的一次在下一枚牌上还能用吗](0501-the-next-opportunity.md) | 不用等下一回合，同一张杀的后续仍给独立的入弃 |
| [CASE-0502　甲乙同在出牌阶段开始时](0502-two-at-the-start.md) | 平点之后分开查拼点和阶段 |
| [CASE-0503　三种结束法](0503-three-ends-of-the-same-phase.md) | 四血、弃三或死亡的首处分歧 |
| [CASE-0504　拼赢反而死](0504-win-and-die.md) | 同一手牌只换甲拼哪一张 |
| [CASE-0505　先有杀再有酒](0505-win-in-good-health.md) | 两杀各自查时机和次数 |
| [CASE-0506　没有进入的阶段](0506-skip-versus-end.md) | 跳过、主动收手与没赢分列 |
| [CASE-0507　保证不赢需要知道什么](0507-a-choice-at-low-rank.md) | 固定拼点目标，区分所有可见选择与暗点数 |
| [CASE-0508　两张牌何时离开处理区](0508-when-to-sweep-the-duel.md) | 下游读不到先后不等于先后已定 |
| [CASE-0509　孙策把二降到一](0509-eagle-picks-the-lower-rank.md) | 亮出后的改点能把甲送进鸩毒 |
| [CASE-0510　两次决斗都想穿心](0510-two-duels-in-a-row.md) | 先分开移除与失去装备 |
| [CASE-0511　士兵还能算副将吗](0511-one-deputy-three-answers.md) | 第二次穿心的三个首断点 |
| [CASE-0512　受伤反能拿到桃](0512-peach-only-for-damage.md) | 同一个零血引来两种濒死 |
| [CASE-0513　换掉谁就救不回](0513-the-wrong-bystander.md) | 完杀堵救和随势不摸不同 |
| [CASE-0514　穿心两项都做不了](0514-no-armor-no-hero.md) | 只在仍算副将却不能再移除时留下空选 |
| [CASE-0515　无技能的真副将](0515-no-skill-still-a-general.md) | 断肠后的糜夫人不能等同于士兵 |
| [CASE-0516　第二次暴凌](0516-end-with-a-soldier.md) | 先问有无再看然后与若如此做 |
| [CASE-0517　士兵在主位](0517-a-soldier-in-the-other-seat.md) | 同一角色另一张真牌仍可移除 |
| [CASE-0518　一张闪替代双方摸牌](0518-one-dodge-two-draws.md) | 两人各自放弃摸牌的可重复入口 |
| [CASE-0519　四血对四血](0519-a-cycle-after-removal.md) | 只一次暴凌也能逐轮原样往返 |
| [CASE-0520　再得崩坏怎么算](0520-two-powers-of-the-same-name.md) | 两个来源同名与同一来源再授予 |
| [CASE-0521　第五次只须失去三点](0521-checking-the-minimum-again.md) | 逐份重检并列最小 |
| [CASE-0522　手牌反复归位，上限不归位](0522-more-maximum-each-turn.md) | 保留有副将且后句执行才能归纳 |
| [CASE-0523　把失去一点全改成减上限](0523-all-the-other-answers.md) | 同为七血时能连续选几次 |
| [CASE-0524　第十四次不够摆](0524-life-cards-are-representation.md) | 数量和表示约定各自能说明什么 |
| [CASE-0525　首次放弃横征或突袭](0525-a-choice-to-break-the-loop.md) | 可持续不保证必须继续 |
| [CASE-0526　四张费用牌，两个不同的后窗](0526-two-edges-of-one-cost.md) | 先锁定弃置的必要先后和两个读者 |
| [CASE-0527　第二轮备好两枚桃](0527-a-four-suit-deal.md) | 四人分发到四色费用与一次燕语 |
| [CASE-0528　一个扣减，四处不同的求桃入口](0528-first-move-or-second.md) | 按费用牌和顶桃位置分支 |
| [CASE-0529　只把业炎的桃给回去](0529-only-the-red-six.md) | 三处死亡与一条救回后续 |
| [CASE-0530　让摸来的那枚桃救两次](0530-same-peach-two-points.md) | 试验下一次求桃是否等清牌 |
| [CASE-0531　把第二次救命机会给回主公](0531-too-late-for-the-first-seat.md) | 手握桃也可能轮不到本人 |
| [CASE-0532　只把起点改成三血](0532-before-damage-not-before-loss.md) | 一桃能救仍查得到接合差别 |
| [CASE-0533　该请裁定者观察哪一步](0533-life-or-discard-witness.md) | 同终局不等于同一处接合 |
| [CASE-0534　一枚桃能救足四点吗](0534-one-peach-four-uses.md) | 把四次用牌和三次给牌分开 |
| [CASE-0535　首轮两张火杀](0535-a-first-round-fire.md) | 从四人分发到主公一血、许褚的酒先入弃 |
| [CASE-0536　给谁才有下一次](0536-which-seat-can-still-help.md) | 新窗口的起点不会绕一圈 |
| [CASE-0537　真正会问到的六十一条末路](0537-counting-real-rescue-choices.md) | 给定先清牌，二十条救活，四十一条没救够 |
| [CASE-0538　同一人已过才归还](0538-late-cleanup-count.md) | 三种交还时点分别留下二十、一、零条 |
| [CASE-0539　再加古锭的一点](0539-one-too-many-hits.md) | 没有第四次燕语就少一点 |
| [CASE-0540　先把进攻用的酒还给受伤者](0540-give-back-the-wine.md) | 同一枚酒先增强杀再保命 |
| [CASE-0541　把同一张酒给另外三个人](0541-the-wine-has-an-owner.md) | 给牌、让古锭失效与自己能喝分别查 |
| [CASE-0542　四点回复由谁保证](0542-who-can-guarantee-four.md) | 只须两人还是三人配合 |
| [CASE-0543　桃未生效，救人的于吉先死](0543-shooter-dies-before-peach.md) | 银月枪的闪引来雷击，内层结清才回到桃 |
| [CASE-0544　杀反摸桃的人站在哪边](0544-seat-after-dead-healer.md) | 交换于吉与张角，只有一侧还没轮过 |
| [CASE-0545　首轮两次决斗都故意输](0545-two-swapped-rescuers.md) | 给两次换座共用的分发和顶牌 |
| [CASE-0546　只去掉攻击前的酒](0546-enough-before-reasking.md) | 桃一张就够时，两种座次都用不到死者起点 |
| [CASE-0547　原末席被枪打死，给桃者还活着](0547-shooter-kills-last-seat.md) | 同一人先用黑牌再用奖来的真桃 |
| [CASE-0548　途中失去末席不能把旧前座留到最后](0548-a-new-end-passed-start.md) | 没有死起点也能反查重复问人 |
| [CASE-0549　只把雷击判红](0549-another-judgement-color.md) | 没有奖桃，活着的于吉也不能重用蛊惑 |
| [CASE-0550　酒还悬着，主公先活又死](0550-alive-before-wine.md) | 追忆先回一，死亡者的雷伤随后传回 |
| [CASE-0551　上一轮已过的人又能给桃](0551-new-dying-old-response.md) | 拿掉跳过甲的理由，前后两个濒死不能共用进度 |
| [CASE-0552　追忆摸到的三张里只换一张](0552-a-peach-among-three.md) | 新求救用真桃，原酒不能提前领用 |
| [CASE-0553　首轮一个选择让追忆和传导碰头](0553-first-turn-before-the-wine.md) | 共用四人分发，铁索只选一人或两人 |
| [CASE-0554　第二次到零还会不会翻创](0554-failed-scar-before-the-wine.md) | 第一次失败的不屈何时恢复会改变主公生死 |
| [CASE-0555　首轮连续三次轮到同一个周泰](0555-first-turn-second-scar.md) | 先成功留创，再撞点用酒，最后等上次失效到期 |
| [CASE-0556　只把末枚改成再撞点](0556-two-matching-scars.md) | 同样死也要比较翻创、入弃和堆顶 |
| [CASE-0557　有桃时要不要先翻第二张创](0557-scar-or-peach-first.md) | 同样活也要查用掉的是哪一枚 |
| [CASE-0558　让同一张创在一个完全结束的濒死后再问](0558-scar-after-a-full-return.md) | 新回合并非不屈恢复的条件 |
| [CASE-0559　传导发生时还有一人正在求救](0559-one-more-dying-between.md) | 步练师的濒死已完，吕蒙的濒死仍在 |
| [CASE-0560　四人首轮同一把枪连问两人](0560-two-guns-four-seats.md) | 两次银月枪夹着黑手牌当桃 |
| [CASE-0561　立即再问、稍后再问还是不重问](0561-a-zero-with-a-witness.md) | 先看打闪和桃的去向，再看酒与生死 |
| [CASE-0562　用一枚真桃给三种读法作标记](0562-whose-peach-during-the-relay.md) | 问到谁时吕蒙已经回正，能区分两种再问 |
| [CASE-0563　先不发动追忆](0563-no-recovery-before-the-relay.md) | 未先获救时原文直接禁止在中层另起 |
| [CASE-0564　第一枪直接问张角](0564-let-the-first-gun-ask.md) | 没有中间人的求救，限制随之撤掉 |
| [CASE-0565　没有补命的原酒可等](0565-without-an-outer-peach.md) | 去掉黑酒的代价是第二次枪缺少合法入口 |
| [CASE-0566　旁观者第一次被传到零](0566-outside-the-other-rescue.md) | 同在丁的濒死里扣，只有原本挂起者受限制 |
| [CASE-0567　原来的一张酒不够了](0567-second-hit-before-one-wine.md) | 只加小乔的一次天香，把首选推到没有后继的零 |
| [CASE-0568　五人首轮两张铁索](0568-two-chains-in-five-seats.md) | 五人主公多一血，另补一次普通杀 |
| [CASE-0569　两枚桃放在追忆还是天香](0569-peaches-before-and-after.md) | 同样给两张，立即问未必拿得到后一张 |
| [CASE-0570　四种真桃安排怎样区分三种问法](0570-how-late-is-too-late.md) | 同一规则读法下先比用牌时刻再比生死 |
| [CASE-0571　只留天香第四张桃](0571-wine-after-a-spent-rescue.md) | 旧酒不足以后再问需要另一条规则依据 |
| [CASE-0572　天香不发动](0572-one-redirection-less.md) | 保留五人和实际发牌，拿掉第二次扣减 |
| [CASE-0573　先问小乔，再轮到旧目标](0573-transfer-first-scan-later.md) | 传导目标不能在开始时一次冻结 |
| [CASE-0574　不许重开旧问次，也不许静默放行](0574-when-does-the-old-period-end.md) | 撤回一个默认，查三份求救的闭合条件 |
| [CASE-0575　先救旁人，再救自己](0575-old-wine-different-drinker.md) | 第二次求救换人，仍要查旧技能何时恢复 |
| [CASE-0576　两枚醇都在首轮存好](0576-brewing-before-the-first-relay.md) | 先核程普弃牌时的手牌上限再置醇 |
| [CASE-0577　追忆放弃就能排除一次解禁](0577-one-farewell-too-few.md) | 先前的人没回正，第二枚醇救不了当前主公 |
| [CASE-0578　追忆改救程普本人](0578-save-the-brewer-instead.md) | 既免第二次求救，又让黑酒赶得及 |
| [CASE-0579　只把追忆第三张换成桃](0579-peach-before-thunder.md) | 技能到期改变费用，主公在两路都能获救 |
| [CASE-0580　初次用桃保留两枚醇](0580-let-someone-else-save-first.md) | 旧问次尚未交还，未用过的技能照常可用 |
| [CASE-0581　用真酒和虚拟酒的先后](0581-whose-actual-wine.md) | 同样先回一点，枪已经插在不同的位置 |
| [CASE-0582　判红就少了那一点追忆](0582-red-with-one-wine-left.md) | 过位的程普手里还有两醇也来不及 |
| [CASE-0583　两种判色都能留一醇，程普却不能保证](0583-one-stock-in-both-worlds.md) | 给定发枪和雷击，区分两条好路与同一选择 |
| [CASE-0584　最省事的共同办法是不开枪](0584-choose-not-to-shoot.md) | 恢复乙的决定后同一办法可以两边通行 |
| [CASE-0585　射程相同的两件武器改变了保证](0585-change-the-weapon-after-the-choice.md) | 丈八能改判，贯石斧不能 |
| [CASE-0586　把判定桃留给下一位伤者](0586-a-peach-for-the-next-patient.md) | 救下步练师反而让程普没法自救 |
| [CASE-0587　若先不交醇，原判桃能否救三人](0587-reprice-the-first-wine.md) | 酒回零时要看谁已经失去问次 |
| [CASE-0588　追忆改给主公，判定桃能省下](0588-one-more-observer-of-the-peach.md) | 同为三人存活，要看桃、醇与实际体力 |
| [CASE-0589　谁能保证同活留一醇](0589-two-colors-three-controllers.md) | 区分承诺、知道结果和实际控制 |
| [CASE-0590　同一张黑桃七，两种变火的办法](0590-one-slash-two-converters.md) | 都借疠火多选一人，却只有一路要付一点体力 |
| [CASE-0591　第一轮三次决斗和一次双目标火杀](0591-first-turn-same-three-hits.md) | 同一副起手，三次伤害、全副牌位置和血量相同 |
| [CASE-0592　一次实伤和三次实伤](0592-lost-only-once.md) | 一张牌造成过伤害只需查有无，不按点或人重复失去 |
| [CASE-0593　原本就是火杀](0593-already-fire.md) | 疠火的第二项没有自动用上第一项 |
| [CASE-0594　两枚闪，或只有第二人没挡](0594-no-actual-damage-either-way.md) | 逐目标失败不等于整张杀从未造成伤害 |
| [CASE-0595　先杀蔡文姬，后面那人还挨不挨](0595-lose-the-ability-after-choosing.md) | 失去多选能力不撤已选者，已发动的后句另算 |
| [CASE-0596　撤去奸雄的取牌，红杀又可能救人](0596-when-the-discard-matters.md) | 区分 I-40 的清理顺序与疠火来源 |
| [CASE-0597　保留什么才能在同一局面选对下一步](0597-a-fan-is-not-a-label.md) | 黑杀、扇、疠火和火杀各自能证明多少 |
| [CASE-0598　明策交的是杀，打出去的却不是那枚](0598-same-fire-without-a-card.md) | 没有对应实体仍有两条变火途径 |
| [CASE-0599　第一次出牌就备好扇，轮到陈宫发令](0599-a-first-round-command.md) | 从开局到命令的两种火杀 |
| [CASE-0600　陈宫命程普杀曹操，自己先挨了一刀](0600-the-extra-target-comes-first.md) | 额定目标和按回合排在第一位的人不同 |
| [CASE-0601　发令者先死，剩下的杀仍须处理](0601-death-of-the-questioner.md) | 失去回合与失去已决定的人次分开 |
| [CASE-0602　两枚逆也不是火杀的材料](0602-two-counters-zero-material.md) | 陷嗣②改火，余牌为空仍要算次数和后句 |
| [CASE-0603　明策和陷嗣的距离写在不同地方](0603-two-distance-clauses.md) | 后者限使用，前者额外人次越界另查 |
| [CASE-0604　额定目标不合法，不能只留下额外目标](0604-no-substitute-for-the-required-target.md) | 原先能加一人不提供替代名额 |
| [CASE-0605　青龙追杀才有禁止另选的明句](0605-only-the-dragon-forbids-it.md) | 额外目标上限一仍可能只能选一个 |
| [CASE-0606　两匹马只洗两张，周瑜一定能装上一匹](0606-two-horses-one-draw.md) | 三个人各摸两张，确定顶牌保留和木牛寄粮 |
| [CASE-0607　第 288 次摸二，后续每次洗序任取](0607-peaches-round-seventy-two.md) | 保留最初三处牌序，逐轮证明两马入口 |
| [CASE-0608　只定十张起手，同面桃仍可遇上奋激](0608-opening-hands-only.md) | 两决斗加一杀，只用看得见的牌决定怎样取舍 |
| [CASE-0609　两匹马中一匹改在顶，结论还成立吗](0609-horse-in-wrong-pile.md) | 一顶两弃相同总账的分歧，给出缺牌反例 |
| [CASE-0610　周泰自己留一匹，张飞只须弃一匹](0610-share-the-horses.md) | 分清保证到手、事后选择和谁知道哪一枚 |
| [CASE-0611　周瑜之后先问吕蒙，是否还轮到张飞](0611-choose-the-rescuer.md) | 从新前缀重算用桃与先取创，分离到达和选择 |
| [CASE-0612　三次决斗，恢复周瑜后紧接张飞](0612-three-duels-ten-cards.md) | 三次决斗首轮后体力一、手牌二，次轮再弃至一 |
| [CASE-0613　五张里先取两张，马是否还在](0613-five-left-two-taken.md) | 复算第 292 次到底是三顶两弃还是一顶四弃 |
| [CASE-0614　同面桃可以先问张飞](0614-no-earlier-rescuer.md) | 只指定十枚分发，周瑜放弃时直接轮到张飞 |
| [CASE-0615　从三件不同槽的装备中取二](0615-three-slots-for-two-cards.md) | 不存粮，周瑜自己没有能先救的桃 |
| [CASE-0616　把木牛换成另一匹加一坐骑](0616-one-saddle-too-many.md) | 四种洗法中只坏一条，保留具体的首次断点 |
| [CASE-0617　五张总数和两枚手牌都不变](0617-five-shared-cards.md) | 同一对刚弃的牌，三顶与一顶改变保证 |
| [CASE-0618　第二百九十五次摸牌后的求救](0618-peaches-without-grain.md) | 从给定分发结果到共同问桃，对照张飞三种回答 |
| [CASE-0619　三次都回到一血，桃何时能再用](0619-three-readers-one-peach.md) | 把救援的末次入弃、黩武和扣减后分开检验 |
| [CASE-0620　桃先交给张春华，主公用掉的是哪枚](0620-return-before-both.md) | 第二次实际用同一枚桃，再到扣减后 |
| [CASE-0621　没赶上救主，仍赶得上伤逝](0621-return-between-two-readers.md) | 先做黩武，清理在原扣减后以前才交还 |
| [CASE-0622　迟到一次和迟到两次，差一张杀](0622-return-after-both.md) | 让外层先读，伤逝的决定不能在获得后倒填 |
| [CASE-0623　第二轮开头让三种顺序共用一份输入](0623-two-turns-three-answers.md) | 四人起手至第 5 次摸二，逐枚对账 |
| [CASE-0624　去掉第二枚桃，谁死时还没清牌](0624-no-second-peach.md) | 根停止阻止事后补给，合并后两支但不能倒推 |
| [CASE-0625　先等救援内部做完能推出什么](0625-old-answer-not-opposite.md) | 检验三个时机与未足重问分别需要的先后依据 |
| [CASE-0626　曹冲已出过一张桃，第二次从哪一步问](0626-ask-the-boy-again.md) | 起点已定与武将技能已经过是两回事 |
| [CASE-0627　旧仁心交两张，原桃改作费用](0627-give-two-before-the-card.md) | 同一枚桃一次使用，一次交给，恩怨先令来源摸一 |
| [CASE-0628　先放弃仁心才还桃，能否重选](0628-between-two-answers.md) | 插在武将技能和用牌之间，同人同牌也换答案 |
| [CASE-0629　已经过位才取得桃，主公还能活吗](0629-passed-without-an-answer.md) | 持牌者在后并不补回先前的救援机会 |
| [CASE-0630　第一轮就让法正需要两次救援](0630-first-fire-for-fazheng.md) | 第一轮四人两次南蛮，曹冲剩一杀一桃，法正欠二 |
| [CASE-0631　不问两手，曹冲永远愿发动仁心](0631-always-give-the-last-card.md) | 只迟给一张，少掉恩怨摸牌仍然救活 |
| [CASE-0632　什么时候仅看用桃次数无法定位](0632-an-arrival-that-cannot-be-seen.md) | 换一个当事人的决定，比较能区分和不能区分的解释 |
| [CASE-0633　只读恩怨在何时生效就能排除一个版本](0633-which-fazheng.md) | 先获得再摸一再回复不能套旧法正，也不能调曹冲印次 |
| [CASE-0634　第二轮闪电，把旧仁心原例放回四人开局](0634-deal-for-the-original-lightning.md) | 判定前起手与牌序，单列 H-11 |
| [CASE-0635　恩怨摸到杀，第二次仁心决定主公生死](0635-the-last-ordinary-card.md) | 同次濒死第三问，分别按名单和例句 |
| [CASE-0636　不用闪电，第一轮古锭火杀缺三点](0636-five-point-fire-no-trick.md) | 木牛一粮无手，去掉 H-11 进入同种争议 |
| [CASE-0637　木牛里一张杀改在手中](0637-one-kill-back-in-hand.md) | 藤甲仍加伤，古锭不再加，恰好避开旧仁心冲突 |
| [CASE-0638　只换恩怨摸到的牌，两种读法都能救主](0638-draw-a-peach-not-a-slash.md) | 可共同使用桃，资格差异仍影响下次回合 |
| [CASE-0639　保住主公和保住曹冲的下一回合](0639-one-policy-two-questions.md) | 同一决定办法能做到哪一步，两种模型的保证 |
| [CASE-0640　撤去一段证据时还能保住哪条结论](0640-when-a-source-can-be-withdrawn.md) | 分开版本、实际前缀、共同答案和未决裁定 |

## 案例选择

优先选择初始状态可完整描述、涉及少量规则、具有明确来源定位的场景。第一批覆盖“受到伤害”与“失去体力”的区别、事件触发窗口、效果替换及优先级。具体范围、输入和未决问题见各案例。

每个案例采用 `CASE-0001` 一类稳定 ID，文件名使用 `0001-short-title.md`。变体需说明与原案例不同的状态或操作。

## 记录模板

```markdown
# CASE-编号：案例名称

- 状态：草拟／资料待核实／待验证／验证通过／存在冲突／无法判定
- 适用规则版本、平台、模式及限制：
- 来源 ID、页面／章节／条款定位：
- 涉及概念或规则 ID：

## 问题

本案例试图区分哪些解释，或验证哪条规则？

## 初始状态

角色与座次、当前回合及阶段、体力、手牌与区域、技能版本、标记及其他相关状态。
未知条件明确列出，不默认为无关。

## 操作序列

按发生顺序列出操作、选择、目标、代价和已知触发条件。

## 原始依据

给出可复核定位；必要短摘录与项目解释分别记录。

## 预期结果及其身份

区分来源明确给出的结论、项目假设和仍待判定的结果。
没有充分依据时写“待核实”，并保留不同解释。

## 推演过程

逐步列出状态变化、事件窗口、适用规则、引用依据和分支条件。

## 验证结果

实际观察或人工／程序复核过程、与预期的差异、复核人和日期。
平台实际行为只作为该平台与版本的证据，不直接外推。

## 失败分类与开放问题

区分资料不足、规则歧义或冲突、模型表达不足、实现错误。
记录需要补充的证据及下一步。
```

只有来源、适用范围、初始状态和推导步骤均可审查，且差异已经说明时，才能标记“验证通过”。无法判定同样是有效研究结果，但须明确原因。来源登记见 [source/index.md](../source/index.md)，术语见 [docs/glossary.md](../docs/glossary.md)。
