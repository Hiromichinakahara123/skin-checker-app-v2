# Skin Checker Ver.2.3 設計・監修資料

## 画面
スマートフォン優先。トップの特徴タグ、肌タイプ別SVGアイコン、ケアテーマ、分類理由、目盛り・点・数値を備えたレーダー、区分とマーカーを備えた分類図。動きを減らす端末設定に対応。

## 科学的方針
現行の水分・油分閾値を保持。機器別妥当性は未検証。弾力・明るさは優劣判定に使用しない。成分説明は一般的な作用・処方・注意事項を提示し、治療効果を断定しない。文献は利用者画面に表示せず、開発監修用に保持する。

## 確認した資料
- Skin 101: Understanding the Fundamentals of Skin Barrier Physiology: https://pmc.ncbi.nlm.nih.gov/articles/PMC11896616/
- The Skin Barrier and Moisturization: https://pubmed.ncbi.nlm.nih.gov/37717558/
- The skin barrier: an extraordinary interface with an exceptional lipid organization: https://pubmed.ncbi.nlm.nih.gov/37666282/
- The role of ceramides in skin barrier function and the importance of their correct formulation for skincare applications: https://pubmed.ncbi.nlm.nih.gov/39113291/
- Moisturizers: https://www.ncbi.nlm.nih.gov/books/NBK545171/
- Revitalizing the skin: Exploring the role of barrier repair moisturizers: https://doi.org/10.1111/jocd.16171

上記は保湿剤の作用、角層脂質、製剤設計の根拠。ナイアシンアミド等の個別記載は追加監修が必要。

## 公開とプライバシー
GitHub Pages main/root。ビルド不要。CSS/JSにバージョン付きURL。外部API・分析タグ・DB・localStorageなし。画像はCanvas内の画素集計のみ。配信アクセスログおよびOS側の写真保存は別途確認。

## 検証
全整数境界、未入力・範囲外、iOS/Android、グラフ配置、画像消去、ネットワーク非送信、大学名称使用許可を確認する。実機・公開反映確認未実施。

## Ver.2.3 一般公開に向けた変更
- 開発者署名 H. Nakahara をフッターに追加（セリフ体・イタリック・曲線の下線）。
- 第一薬科大学は所属として表示し、個人開発・教育啓発目的を明示。
- 医療診断ではない旨と分類閾値の検証状況を明示。
- GitHub Pagesを継続利用し、CSS/JSのキャッシュ識別子を2.3.0へ更新。
- 判定ロジック、成分解説、端末内処理の設計は変更なし。
- 公開反映と実機での最終確認は別途必要。
