# Ver.0.7 暫定表記と採用済み定義の評価

2026-12-08、管理 #72・対象 #73。基準main 8b38a94。ユーザーの実装指示に基づく表現・整理の採用判断であり、既存の数値・性能は変更しない。

## 判断基準

- **基本**は現行版の採用済み定義であり、永久に変更しないとの主張ではない。閉じたIssueはその版での採否・反映・検証の完了を示す。
- **バランス検証中**は採用して使う数値・設計について実卓等の評価を残す表示。算術やタイミングの整合は資料照合・機械検証・AI境界で確認できるが、楽しさ・人間の所要時間・長期の偏りはそれだけで確定しない。
- **個別合意**は能力原理・対象・地形等に応じGMと設計する手続き。未解決の共通ルールとは区別する。
- A項目は全24件の採用履歴を照合。手順の「暫定補足」を解除して定義へ統合し、数値はP一覧へ部分単位で関連付ける。原文の暫定・要テストと、Qの暫定維持を根拠なく解除しない。

## A01〜A24の項目別判断

採用根拠は各Issueの完了コメント。#57でVer.0.3へ統合したものと、#63でVer.0.5へ採用したものを区別し、#61/#68での更新も参照する。各コメントには反映コミット・検証の参照がある。実卓は全件未実施。

| ID | 判断と本文への反映 | 採用根拠 |
|---|---|---|
| A01 | 基本：シーン・ラウンドの区切り | [#1 完了記録](https://github.com/1010kazu/hxh-trpg-rules/issues/1#issuecomment-7089904617) |
| A02 | 基本：補正の適用と重複 | [#2 完了記録](https://github.com/1010kazu/hxh-trpg-rules/issues/2#issuecomment-7089905419) |
| A03 | 基本：特殊出目の優先 | [#3 完了記録](https://github.com/1010kazu/hxh-trpg-rules/issues/3#issuecomment-7089906150) |
| A04 | 基本：初期取得。技能点はP01、持込装備は卓で合意 | [#4 完了記録](https://github.com/1010kazu/hxh-trpg-rules/issues/4#issuecomment-7089908843) |
| A05 | 基本：資源上限と返還 | [#5 完了記録](https://github.com/1010kazu/hxh-trpg-rules/issues/5#issuecomment-7081836348) |
| A06 | 基本：占有枠と不足時の終了 | [#6 完了記録](https://github.com/1010kazu/hxh-trpg-rules/issues/6#issuecomment-7081837900) |
| A07 | 基本：開始/解除時点。円の距離・情報は個別合意 | [#7 完了記録](https://github.com/1010kazu/hxh-trpg-rules/issues/7#issuecomment-7081839415) |
| A08 | 基本：併用・満了・復帰。技術の数値はP02 | [#8 完了記録](https://github.com/1010kazu/hxh-trpg-rules/issues/8#issuecomment-7081840925) |
| A09 | 基本：観察者別の凝と報告 | [#9 完了記録](https://github.com/1010kazu/hxh-trpg-rules/issues/9#issuecomment-7089906812) |
| A10 | 基本：加算単位。適性の補完値はP03 | [#10 完了記録](https://github.com/1010kazu/hxh-trpg-rules/issues/10#issuecomment-7089910780) |
| A11 | 基本：宣言・支払い・成立・満了。費用係数はP05 | [#11 完了記録](https://github.com/1010kazu/hxh-trpg-rules/issues/11#issuecomment-7081842108) |
| A12 | 基本：距離と区画の区別。地形・対象・範囲は個別合意 | [#12 完了記録](https://github.com/1010kazu/hxh-trpg-rules/issues/12#issuecomment-7089914941) |
| A13 | 基本：実使用効果と支払い。構築係数はP04、費用はP05 | [#13 完了記録](https://github.com/1010kazu/hxh-trpg-rules/issues/13#issuecomment-7081843402) |
| A14 | 基本：合意・重複・突破の手順。標準数値はP04、個別設計も必要 | [#14 完了記録](https://github.com/1010kazu/hxh-trpg-rules/issues/14#issuecomment-7081844618) |
| A15 | 基本：代表/協力と再挑戦 | [#15 完了記録](https://github.com/1010kazu/hxh-trpg-rules/issues/15#issuecomment-7089907559) |
| A16 | 基本：手番・宣言・対応の時点 | [#16 完了記録](https://github.com/1010kazu/hxh-trpg-rules/issues/16#issuecomment-7081847196) |
| A17 | 基本：移動と接敵。地形と難所は場面で合意 | [#17 完了記録](https://github.com/1010kazu/hxh-trpg-rules/issues/17#issuecomment-7081848389) |
| A18 | 基本：到達/成立/脱出。操作の命令と終了は個別合意 | [#18 完了記録](https://github.com/1010kazu/hxh-trpg-rules/issues/18#issuecomment-7081849793) |
| A19 | 基本：累積と判定適用。負傷表・補正はP06 | [#19 完了記録](https://github.com/1010kazu/hxh-trpg-rules/issues/19#issuecomment-7081850949) |
| A20 | 基本：対象単位の試行と休息。量・時間はP08 | [#20 完了記録](https://github.com/1010kazu/hxh-trpg-rules/issues/20#issuecomment-7089918526) |
| A21 | 基本：安定化と回復の区別。強度/回復量はP09、費用はP05 | [#21 完了記録](https://github.com/1010kazu/hxh-trpg-rules/issues/21#issuecomment-7089919252) |
| A22 | 基本：射撃/装填の手順。射程・弾薬数値はP07 | [#22 完了記録](https://github.com/1010kazu/hxh-trpg-rules/issues/22#issuecomment-7089915655) |
| A23 | 基本：割引・消去・購入順。成長速度と費用はP10 | [#23 完了記録](https://github.com/1010kazu/hxh-trpg-rules/issues/23#issuecomment-7089922514) |
| A24 | 基本：必要値を先に用意するNPC作成。動機・退出条件はGMが設定 | [#24 完了記録](https://github.com/1010kazu/hxh-trpg-rules/issues/24#issuecomment-7089910152) |

## 原文の数値・バランス項目の網羅

原文第54節に由来するQ01〜Q29全件を、採用結果と読者向け一覧へ対応付ける。読者向け一覧のP09はQ19/Q24と関連し、別の数値変更提案ではない。

| Q | 対象 | 読者向け一覧 | 採用根拠 |
|---|---|---|---|
| Q01 | 初期技能ポイント25の妥当性を検討する | [P01](../play/provisional-rules.md#p01) | [#25](https://github.com/1010kazu/hxh-trpg-rules/issues/25#issuecomment-7089909506) |
| Q02 | 技能一覧を検討する | [P01](../play/provisional-rules.md#p01) | [#26](https://github.com/1010kazu/hxh-trpg-rules/issues/26#issuecomment-7089908251) |
| Q03 | オーラ配分5段階の最終妥当性を検討する | [P02](../play/provisional-rules.md#p02) | [#27](https://github.com/1010kazu/hxh-trpg-rules/issues/27#issuecomment-7081854501) |
| Q04 | 流の目標値を検討する | [P02](../play/provisional-rules.md#p02) | [#28](https://github.com/1010kazu/hxh-trpg-rules/issues/28#issuecomment-7081855655) |
| Q05 | 練2消費/+2段階を検討する | [P02](../play/provisional-rules.md#p02) | [#29](https://github.com/1010kazu/hxh-trpg-rules/issues/29#issuecomment-7081857033) |
| Q06 | 堅の維持コストを検討する | [P02](../play/provisional-rules.md#p02) | [#30](https://github.com/1010kazu/hxh-trpg-rules/issues/30#issuecomment-7081858441) |
| Q07 | 硬の威力+2を検討する | [P02](../play/provisional-rules.md#p02) | [#31](https://github.com/1010kazu/hxh-trpg-rules/issues/31#issuecomment-7081859548) |
| Q08 | 負傷値表を検討する | [P06](../play/provisional-rules.md#p06) | [#32](https://github.com/1010kazu/hxh-trpg-rules/issues/32#issuecomment-7081852156) |
| Q09 | 負傷ペナルティを検討する | [P06](../play/provisional-rules.md#p06) | [#33](https://github.com/1010kazu/hxh-trpg-rules/issues/33#issuecomment-7081853301) |
| Q10 | 近接武器補正を検討する | [P07](../play/provisional-rules.md#p07) | [#34](https://github.com/1010kazu/hxh-trpg-rules/issues/34#issuecomment-7081862171) |
| Q11 | 防具補正を検討する | [P07](../play/provisional-rules.md#p07) | [#35](https://github.com/1010kazu/hxh-trpg-rules/issues/35#issuecomment-7081863386) |
| Q12 | 周の+1を検討する | [P02](../play/provisional-rules.md#p02) | [#36](https://github.com/1010kazu/hxh-trpg-rules/issues/36#issuecomment-7081860903) |
| Q13 | 銃器威力4～7を検討する | [P07](../play/provisional-rules.md#p07) | [#37](https://github.com/1010kazu/hxh-trpg-rules/issues/37#issuecomment-7089916267) |
| Q14 | 自動射撃ルールを検討する | [P07](../play/provisional-rules.md#p07) | [#38](https://github.com/1010kazu/hxh-trpg-rules/issues/38#issuecomment-7089917126) |
| Q15 | 構築値全体のバランスを検討する | [P04](../play/provisional-rules.md#p04) | [#39](https://github.com/1010kazu/hxh-trpg-rules/issues/39#issuecomment-7089925860) |
| Q16 | 特殊性0～4を検討する | [P04](../play/provisional-rules.md#p04) | [#40](https://github.com/1010kazu/hxh-trpg-rules/issues/40#issuecomment-7089913608) |
| Q17 | 複合発の副効果コストを検討する | [P04](../play/provisional-rules.md#p04) | [#41](https://github.com/1010kazu/hxh-trpg-rules/issues/41#issuecomment-7089912262) |
| Q18 | 系統適性補正を検討する | [P03](../play/provisional-rules.md#p03) | [#42](https://github.com/1010kazu/hxh-trpg-rules/issues/42#issuecomment-7089911580) |
| Q19 | 強度カテゴリ別基準を検討する | [P04](../play/provisional-rules.md#p04) | [#43](https://github.com/1010kazu/hxh-trpg-rules/issues/43#issuecomment-7089912912) |
| Q20 | 強度5～6と制約の釣り合いを検討する | [P04](../play/provisional-rules.md#p04) | [#44](https://github.com/1010kazu/hxh-trpg-rules/issues/44#issuecomment-7089914315) |
| Q21 | オーラ消費を検討する | [P05](../play/provisional-rules.md#p05) | [#45](https://github.com/1010kazu/hxh-trpg-rules/issues/45#issuecomment-7081864702) |
| Q22 | 毎ラウンド効果を発生させる持続発を検討する | [P05](../play/provisional-rules.md#p05) | [#46](https://github.com/1010kazu/hxh-trpg-rules/issues/46#issuecomment-7081845837) |
| Q23 | 小休息回復量を検討する | [P08](../play/provisional-rules.md#p08) | [#47](https://github.com/1010kazu/hxh-trpg-rules/issues/47#issuecomment-7089920545) |
| Q24 | 治療発の消費を検討する | [P05](../play/provisional-rules.md#p05) | [#48](https://github.com/1010kazu/hxh-trpg-rules/issues/48#issuecomment-7089921237) |
| Q25 | 医学による負傷回復を検討する | [P08](../play/provisional-rules.md#p08) | [#49](https://github.com/1010kazu/hxh-trpg-rules/issues/49#issuecomment-7089919960) |
| Q26 | 1シナリオ3～5点の成長速度を検討する | [P10](../play/provisional-rules.md#p10) | [#50](https://github.com/1010kazu/hxh-trpg-rules/issues/50#issuecomment-7089923135) |
| Q27 | 能力値・念技術の高コストを検討する | [P10](../play/provisional-rules.md#p10) | [#51](https://github.com/1010kazu/hxh-trpg-rules/issues/51#issuecomment-7089923765) |
| Q28 | 発容量+1＝5点を検討する | [P10](../play/provisional-rules.md#p10) | [#52](https://github.com/1010kazu/hxh-trpg-rules/issues/52#issuecomment-7089924401) |
| Q29 | 新しい発5～8点を検討する | [P10](../play/provisional-rules.md#p10) | [#53](https://github.com/1010kazu/hxh-trpg-rules/issues/53#issuecomment-7089925097) |

## 再評価と残る検証

図表・計算・参照・手順の漏れは本版で照合する。バランスの残る理由・注意・再確認方法は読者一覧に記載し、構築・生存率・長期成長の検証実績は制作記録へ残す。Ver.0.6の弾薬/救命/成長の比較 #65〜#67 と統合試遊は確認範囲を示す材料であり、全体バランスを実証したものではない。

原文にある技能25・配分5/7・流目標・練費用/出力・堅維持・硬補正・周・武器防具・射撃・負傷/補正・発構築/特殊性/複合/適性・消費/反復・医学/治療/休息・成長費用等は、P01〜P10にまとめて現行値を維持する。制約の評価、治療の重大損傷、生成・操作・移動の詳細をGMと合意する枠も維持。

具体的な新しい問題のない未検証範囲だけを理由に次版Issueを作らない。今回の既存Issueは表記・整理の検討として完了条件を確認し、実卓などで反復する問題が発見されたら発見条件・影響・改善候補を添えて別途検討する。
