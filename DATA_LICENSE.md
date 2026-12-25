# データのライセンスと出典

このリポジトリの `data/` にあるデータは、次の公開データを加工して作成したものです。加工したデータは、[クリエイティブ・コモンズ 表示 4.0 国際（CC BY 4.0）](https://creativecommons.org/licenses/by/4.0/deed.ja)で公開します。ただし、もとのデータに別の条件があるものは、その条件に従います（下の表の「利用条件」）。

データを使うときは、下の「もとのデータ」の出典と、このリポジトリ（『AIで動かすPython ― 社会経済問題の分析』サポートページ、https://github.com/rekishi-data/ai-python-social-economy）を書いてください。加工したデータの内容について、もとのデータの提供元は責任を負いません。

## もとのデータ

| もとのデータ | 提供元 | 利用条件 | 使ったファイル |
|---|---|---|---|
| 県民経済計算（社会・人口統計体系） | 内閣府、総務省統計局（e-Stat） | e-Stat 利用規約（政府標準利用規約 第2.0版、CC BY 4.0 互換） | economy/income_per_capita_2021 |
| 令和2年国勢調査（完全失業率、産業3部門別就業者、人口増減率、人口、就業者） | 総務省統計局（e-Stat） | 同上 | economy/unemployment_2020、economy/industry_2020、economy/pop_change_2015_2020、economy/foreign_guests_2025（人口）、economy/foreign_workers_2025（就業者）、diet/shugiin_2024_2026_by_pref（人口集中地区人口比率） |
| 令和5年住宅・土地統計調査 | 総務省統計局（e-Stat） | 同上 | economy/vacancy_2023 |
| 高齢社会白書（令和6年版） | 内閣府 | 内閣府ウェブサイト利用規約（公共データ利用規約 第1.0版） | economy/aging_2023_2050 |
| 外国人雇用状況（2025年10月末） | 厚生労働省 | 厚生労働省ホームページの利用規約（公共データ利用規約 第1.0版） | economy/foreign_workers_2025 |
| 宿泊旅行統計調査 | 観光庁 | 観光庁サイトポリシー（公共データ利用規約 第1.0版） | economy/china_guests_2019_2025、economy/foreign_guests_2025 |
| World Development Indicators ほか | 世界銀行 | CC BY 4.0 | gender/wb_gender_long、gender/gender_5_indicators |
| OECD Data Explorer（Gender Wage Gap など）、国連 SDG 指標 5.5.2 | OECD、国際連合 | OECD の利用条件（出典を書けば、複製・加工・配布ができる）。第三者のデータは、その条件に従う | gender/oecd_gender_long、gender/gender_5_indicators |
| 在留外国人統計、報道発表資料 | 出入国在留管理庁 | 出入国在留管理庁ウェブサイトの利用規約（公共データ利用規約 第1.0版） | japan_china/zairyu_china_2012_2026 |
| 緊急発進実施状況について | 防衛省 統合幕僚監部 | 公共データ利用規約 第1.0版 | japan_china/scramble_1958_2025 |
| 中国海警局に所属する船舶等による尖閣諸島接近状況 | 海上保安庁 | 政府標準利用規約 第2.0版 | japan_china/senkaku_monthly_2012_2026 |
| 貿易統計（概況品別国別表など） | 財務省（e-Stat） | e-Stat 利用規約（政府標準利用規約 第2.0版） | japan_china/trade_china_items_2016_2026、japan_china/trade_china_jan_oct_2016_2026、japan_china/trade_china_yen_usd_jan_oct_2016_2026、japan_china/scallop_exports_2006_2026 |
| ユーロの参照レート（Frankfurter で取得） | 欧州中央銀行（ECB） | ECB の統計の利用条件（出典 "Source: ECB statistics" を書く）。月平均と円ドルレートは著者の計算 | japan_china/usdjpy_monthly_2015_2026、japan_china/trade_china_yen_usd_jan_oct_2016_2026 |
| 外交部発言人例行記者会の記録 | 中華人民共和国外交部 | 著者がことばの回数を数えた表（会見の本文は置いていない） | japan_china/mfa_press_terms_monthly |
| GDELT 2.0 | The GDELT Project（https://www.gdeltproject.org/） | 出典と GDELT のサイトへのリンクを書けば、制限なく使える | japan_china/gdelt_japan_china_daily |
| 国会会議録検索システム | 国立国会図書館 | 著者が集計した表 | diet/counts_by_year、diet/women_question_share_by_year、diet/member_year_activity、diet/member_topic_shares、diet/kw_money_by_session |
| 国会会議録検索システム（発言の本文） | 国立国会図書館 | 発言の著作権は発言者にある。公開の場での政治上の演説・陳述として、著作権法第40条1項にもとづいて置く（下の注） | diet/budget2025_speeches |
| 衆議院議員総選挙・最高裁判所裁判官国民審査結果、参議院議員通常選挙結果、国政選挙の年代別投票率の推移について | 総務省 | 総務省ウェブサイトの利用規約（政府標準利用規約） | diet/shugiin_2024_2026_by_pref、diet/turnout_by_pref、diet/effective_number_of_parties、diet/gallagher_index_shugiin、diet/voter_age_composition_shugiin |
| 国土数値情報（行政区域データ）N03 2026年版 | 国土交通省 | CC BY 4.0 | map/prefectures_2026.geojson |
| Natural Earth（Admin 0 – Countries、1:10m） | Natural Earth | パブリックドメイン | map/world_countries.gpkg |

gender/oecd_countries は、OECD 加盟38か国の国コードと名前を著者がまとめた表です。

## 発言の本文について

diet/budget2025_speeches.csv は、2025年2〜3月の衆議院と参議院の予算委員会と本会議での発言のうち、「修正」を含む73件の本文です。国会会議録検索システムの「利用条件・免責事項」は、発言の著作権は発言者にあり、ただし著作権法の権利制限規定（第40条「政治上の演説等の利用」など）にあたる場合は許諾なしで使えるとしています。この表は、公開の場で行われた政治上の陳述であり、同じ1人の発言だけを集めたものではありません。

## 置いていないデータ

外交部の会見の本文と、国会の発言の本文（上の73件をのぞく）は置いていません。数えた結果の表だけを置いています。

## 出典の書き方の例

> 出典：財務省「貿易統計」（e-Stat）をもとに、『AIで動かすPython ― 社会経済問題の分析』サポートページ（https://github.com/rekishi-data/ai-python-social-economy）が加工して作成

## 利用条件の確認日

2026年12月16日。利用条件は変わることがあります。使う前に、提供元のページで最新の条件を確かめてください。

- e-Stat 利用規約：https://www.e-stat.go.jp/terms-of-use
- 国土数値情報 利用規約：https://nlftp.mlit.go.jp/ksj/other/agreement.html
- 国会会議録検索システム 利用条件：https://kokkai.ndl.go.jp/
- GDELT Project：https://www.gdeltproject.org/about.html
