# 第 71 至 80 批　把闪还给诸葛亮，为什么刘协会死

[任务检查点](README.md) · [第 61 至 70 批](progress.md) · [调整理由](findings.md) · [假设影响](ledger.md) · [怎样判定两段历史可以合并](../contract.md)

## 一　同一张闪，两次回到弃牌堆

甲主刘协只剩一点体力，手中没牌，木牛下还有一张方块 A 决斗。乙反界夏侯惇有一杀一铁索，丙忠标诸葛亮没有手牌，丁内夏侯氏握两张锦囊、一杀一闪。四个人仍在甲的第二个出牌阶段。甲已经用过一张杀，正准备对乙用决斗。

**给定甲真的用，乙真的打出杀，丁愿意给甲能给的牌，甲能打就打。** 一局甲活下来，乙受伤。另一局甲死亡，整局停止。两局此刻的 162 张牌却能逐枚在同一区域，牌堆顺序也相同。差别发生在甲用决斗以前。

### 从同一份起手走到分岔

1. [0470](../../../cases/0470-store-one-duel.md) 给出每人的四手与后续牌序。第一轮甲存决斗，丁酒杀使甲到一。丙连续换武器后空手。到甲第二轮，甲手有普通杀 k、方块 7 闪 d、两匹马。
2. [0471](../../../cases/0471-dodge-then-slash.md) 出牌阶段开始，丁弃一张基本牌发动燕语。按 [R12-644](../../../source/original_rules/md/card/hero/shu.md) 这一回合至多执行三次给牌。甲上两匹马，用 k，乙用红桃 2 闪 r。r 和 k 相继入弃，丁先后取给自己。现在丁只剩一次。
3. [0472](../../../cases/0472-put-the-dodge-back.md) 甲发动密诏，把唯一手牌 d 交乙。乙发动清俭把 d 给丙，丙终于有手牌可以拼点。乙用梅花 K 无懈，丙用 d。乙赢。R31-015 拼点牌入弃，先处理这里的燕语，再接 [R10-591](../../../source/original_rules/md/card/hero/neutral.md) 的“然后”。丁在 d 第一次入弃时有个决定。

| 读数 | 丁放弃取 d | 丁把 d 给回丙 |
|---|---|---|
| 密诏后句真正要用杀时 | 丙没有手牌，空城不接杀 | 丙有 d，是合法目标 |
| 丙怎样应对 | 没问闪 | 使用 d 抵消，d 又入弃 |
| 甲重新能行动时 | 丙三血空手，d 在弃堆 | 丙三血空手，d 在弃堆 |
| 丁还能给几次 | 一 | 零 |

两局都是牌堆 136、弃堆 14、手 6、装备 5、粮 1。每个区域里的实体相同。没有要求弃堆内部顺序相同，也没有声称两次使用、公开见闻与履历相同。

### 下一次用到那一次余额

[0473](../../../cases/0473-same-duel-opposite-harms.md) 乙在决斗里先打黑桃 7 杀 u。R30-013–019 先打出，完毕后才入弃。**就在 u 入弃以后**，第一局丁能把它给甲，第二局丁没有这个决定。第一局甲打回同一个 u，乙只余铁索，受一点。第二局甲空手，无杀，自己受一点，无人能救。此时根停止，不能把尚在处理的决斗补送弃堆。

[0474](../../../cases/0474-who-can-keep-the-lord-alive.md) 复查了乙不打杀和受伤后发动刚烈。给定黑色顶牌，余一次时甲与丁合作足以保住甲。不能要求丁合作时甲自己做不到这份保证。若甲尚未选择用决斗，他可以收手。[0475](../../../cases/0475-no-stash-just-return.md) 让决斗从清俭回到甲手中，也能走出同一处分歧，但多用一次同时分交的解释。

## 二　究竟要保留哪一个差别

| 要问的事 | 可删去的误导 | 要保留的证据 |
|---|---|---|
| 韩当是否还有解烦 | 这次没摸牌就一定没发动 | [0447](../../../cases/0447-does-a-limited-skill-remain.md)、[0448](../../../cases/0448-four-horses-from-deal.md) 选定的人、谁在范围内、此次发动是否成立。I-03 仍有分歧 |
| 献州交出装备后谁能受伤 | 交牌前曾有的合法选项 | [0456](../../../cases/0456-two-gifts-swap-the-choice.md) 失马、狮子回复分别改了哪项，随后一张桃能给谁 |
| 丁是否能选对自救的牌 | 每局总有答案就能保证 | [0481](../../../cases/0481-one-question-no-common-answer.md)、[0482](../../../cases/0482-the-cart-returned.md) 本人有没有看过粮。[0487](../../../cases/0487-read-the-horses.md)、[0490](../../../cases/0490-black-queen-or-black-queen.md) 别人的行动在此刻能不能被看见并被共同约定利用。[0493](../../../cases/0493-two-eights-on-the-record.md) 不借内部编号 |
| 两次燕语可否只记总余额 | 每次剩余恰好相同 | [0495](../../../cases/0495-which-opportunity-was-declined.md) 若许可逐张逐份放弃，还要知道谁对哪一枚答过。[0500](../../../cases/0500-project-at-the-edge.md) 指出只看整批结束结果时能合并的范围 |

## 三　把同一套检查带回国战

- [0502](../../../cases/0502-two-at-the-start.md)、[0504](../../../cases/0504-win-and-die.md)、[0509](../../../cases/0509-eagle-picks-the-lower-rank.md)。甲一血董卓、纪灵，何太后在后位愿鸩毒。甲拼赢先杀别人，随后死于鸩毒。若没赢，依 H-112 封住同窗、仍到阶段末，甲暴凌回复到四。孙策把自己的二降至一点也能让甲拼赢。先问同窗和阶段末各还在不在。
- [0511](../../../cases/0511-one-deputy-three-answers.md)、[0512](../../../cases/0512-peach-only-for-damage.md)。张任两次决斗。第一次穿心，乙移除真副将。第二次若已无副将，则受伤，田丰随势摸到顶桃救乙。若士兵算副将却移不动，只能弃弩失去体力，田丰不摸，乙死。若再移也合法，又能不扣体力。原文缺士兵的再次资格，三条分开记。
- [0519](../../../cases/0519-a-cycle-after-removal.md)、[0522](../../../cases/0522-more-maximum-each-turn.md)。董卓和张辽每轮只交换一张闪。H-113 甲说下四血对四血可以一直重复。若每次仍执行暴凌后句，牌位重复而上限可一直增加。[0523](../../../cases/0523-all-the-other-answers.md) 可用每轮改选减上限查出本轮有几份选择。[0524](../../../cases/0524-life-cards-are-representation.md) 所算的实物表示不足不能替代规则裁定。

## 四　十批原题

本表覆盖 0443–0525 共 83 题。H 栏只标主要条件。证据依正文与 [R 编号索引](../../validation/round-01/inventory/README.md) 回查。

| 批次与理由 | 问题 | 主要条件 | 原题 | 相关决定 |
| --- | --- | --- | --- | --- |
| [71　空名单和限定技](findings.md#batch-71) | I-110、I-03 | H-23、H-107 | [0443](../../../cases/0443-empty-range-witness.md) [0444](../../../cases/0444-quhu-without-someone-to-hit.md) [0445](../../../cases/0445-who-reaches-the-recipient.md) [0446](../../../cases/0446-empty-responder-list.md) [0447](../../../cases/0447-does-a-limited-skill-remain.md) [0448](../../../cases/0448-four-horses-from-deal.md) [0449](../../../cases/0449-empty-or-not-one-horse.md) [0450](../../../cases/0450-zero-with-someone.md) | [DEC-0055](../../decisions/0055-empty-choices.md) |
| [72　交两件再选](findings.md#batch-72) | I-111 | H-108 | [0451](../../../cases/0451-an-order-alone.md) [0452](../../../cases/0452-transfer-is-not-equip.md) [0453](../../../cases/0453-who-is-wounded-who-is-in-range.md) [0454](../../../cases/0454-the-lion-removes-the-only-option.md) [0455](../../../cases/0455-the-horse-adds-the-only-option.md) [0456](../../../cases/0456-two-gifts-swap-the-choice.md) [0457](../../../cases/0457-a-first-round-transfer.md) [0458](../../../cases/0458-what-cannot-be-given.md) [0459](../../../cases/0459-someone-else-has-to-answer.md) | [DEC-0055](../../decisions/0055-empty-choices.md) |
| [73　拼点后能否用杀](findings.md#batch-73) | I-112 | 未借 H-61 | [0460](../../../cases/0460-a-target-after-the-gift.md) [0461](../../../cases/0461-bid-to-close-the-gate.md) [0462](../../../cases/0462-the-bid-returns-before-the-slash.md) [0463](../../../cases/0463-one-card-four-times.md) [0464](../../../cases/0464-same-bids-same-first-round.md) [0465](../../../cases/0465-give-back-a-dodge.md) [0466](../../../cases/0466-tied-or-turned.md) [0467](../../../cases/0467-a-shield-without-a-target.md) [0468](../../../cases/0468-before-the-bids-leave.md) | [DEC-0006](../../decisions/0006-questions-at-boundaries.md) |
| [74　只剩一次燕语](findings.md#batch-74) | I-113 | 单张交给 | [0469](../../../cases/0469-one-more-return.md) [0470](../../../cases/0470-store-one-duel.md) [0471](../../../cases/0471-dodge-then-slash.md) [0472](../../../cases/0472-put-the-dodge-back.md) [0473](../../../cases/0473-same-duel-opposite-harms.md) [0474](../../../cases/0474-who-can-keep-the-lord-alive.md) [0475](../../../cases/0475-no-stash-just-return.md) [0476](../../../cases/0476-an-earlier-door.md) | [DEC-0029](../../decisions/0029-counting-evidence.md) |
| [75　谁看过木牛下的粮](findings.md#batch-75) | I-114 | H-109 | [0477](../../../cases/0477-two-possible-supplies.md) [0478](../../../cases/0478-the-arrows-come-first.md) [0479](../../../cases/0479-borrow-the-first-answer.md) [0480](../../../cases/0480-where-did-the-cart-go.md) [0481](../../../cases/0481-one-question-no-common-answer.md) [0482](../../../cases/0482-the-cart-returned.md) [0483](../../../cases/0483-knowledge-without-control.md) [0484](../../../cases/0484-save-the-earlier-slash.md) [0485](../../../cases/0485-one-more-use-is-not-one-more-target.md) | [DEC-0031](../../decisions/0031-decision-history.md) |
| [76　哪些差别能合并](findings.md#batch-76) | I-115 | H-110 | [0486](../../../cases/0486-order-of-two-horses.md) [0487](../../../cases/0487-read-the-horses.md) [0488](../../../cases/0488-a-free-choice-is-not-a-promise.md) [0489](../../../cases/0489-who-has-seen-the-supply.md) [0490](../../../cases/0490-black-queen-or-black-queen.md) [0491](../../../cases/0491-late-delivery-of-the-answer.md) [0492](../../../cases/0492-whose-information-counts.md) [0493](../../../cases/0493-two-eights-on-the-record.md) | [DEC-0056](../../decisions/0056-observations-across-histories.md) |
| [77　同一份对同一枚](findings.md#batch-77) | I-116 | H-56、H-111 | [0494](../../../cases/0494-two-takes-four-questions.md) [0495](../../../cases/0495-which-opportunity-was-declined.md) [0496](../../../cases/0496-the-axe-lands.md) [0497](../../../cases/0497-first-phase-two-credits.md) [0498](../../../cases/0498-both-payments-are-basic.md) [0499](../../../cases/0499-one-decision-per-card.md) [0500](../../../cases/0500-project-at-the-edge.md) [0501](../../../cases/0501-the-next-opportunity.md) | [DEC-0029](../../decisions/0029-counting-evidence.md) |
| [78　没赢，何时结束阶段](findings.md#batch-78) | I-117 | H-112 | [0502](../../../cases/0502-two-at-the-start.md) [0503](../../../cases/0503-three-ends-of-the-same-phase.md) [0504](../../../cases/0504-win-and-die.md) [0505](../../../cases/0505-win-in-good-health.md) [0506](../../../cases/0506-skip-versus-end.md) [0507](../../../cases/0507-a-choice-at-low-rank.md) [0508](../../../cases/0508-when-to-sweep-the-duel.md) [0509](../../../cases/0509-eagle-picks-the-lower-rank.md) | [DEC-0057](../../decisions/0057-end-the-action-phase.md) |
| [79　副将位置上的士兵](findings.md#batch-79) | I-118 | H-113 | [0510](../../../cases/0510-two-duels-in-a-row.md) [0511](../../../cases/0511-one-deputy-three-answers.md) [0512](../../../cases/0512-peach-only-for-damage.md) [0513](../../../cases/0513-the-wrong-bystander.md) [0514](../../../cases/0514-no-armor-no-hero.md) [0515](../../../cases/0515-no-skill-still-a-general.md) [0516](../../../cases/0516-end-with-a-soldier.md) [0517](../../../cases/0517-a-soldier-in-the-other-seat.md) | [DEC-0058](../../decisions/0058-general-and-replacement.md) |
| [80　上限、份数与回合数](findings.md#batch-80) | I-119 | H-113、H-114 | [0518](../../../cases/0518-one-dodge-two-draws.md) [0519](../../../cases/0519-a-cycle-after-removal.md) [0520](../../../cases/0520-two-powers-of-the-same-name.md) [0521](../../../cases/0521-checking-the-minimum-again.md) [0522](../../../cases/0522-more-maximum-each-turn.md) [0523](../../../cases/0523-all-the-other-answers.md) [0524](../../../cases/0524-life-cards-are-representation.md) [0525](../../../cases/0525-a-choice-to-break-the-loop.md) | [DEC-0059](../../decisions/0059-values-on-repeat.md) |
