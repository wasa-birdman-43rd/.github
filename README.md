# 電装班の資料案内を更新するには

Organizationのトップに表示する案内は [profile/README.md](profile/README.md) で編集します。資料の置き場所や代が変わったら、案内にある代名とリンクを見直し、更新後に [Organizationのトップ](https://github.com/wasa-birdman-43rd) から目的の資料を開けるか確認してください。

設計値や試験結果は [Docs](https://github.com/wasa-birdman-43rd/Docs)、基板の設計データは [Hard](https://github.com/wasa-birdman-43rd/Hard) に残します。設計を変更したら、Docsの `specifications/` に現在の仕様を、`decisions/` に変更理由を記録します。確認した回路図のコミットと設計資料との差は、Docsの [回路図照合](https://github.com/wasa-birdman-43rd/Docs/blob/main/specifications/schematic_review.md) に記録します。

案内を変えたら、同じPull Requestで [リリースノート](CHANGELOG.md) に、その日付の節を作って変更点を書きます。

## 引き継ぎメモの記入例

以下は架空の例です。担当する基板の試験記録や引き継ぎIssueにコピーし、角括弧を実際の版・条件・リンクに置き換えてください。

| 項目 | 記入例 |
| --- | --- |
| 対象と版 | Tail基板［基板に印刷したRev］、回路図［コミットへのリンク］、試験コード［コミットへのリンク］ |
| 確認できた範囲 | ［試験日］に［電源・配線・接続した機器］の条件で［観測した結果］を確認。生ログは［リンク］。 |
| 未確認・既知の不具合 | ［未試験の条件］は未確認。［症状］は［再現する条件］で発生。原因は調査中。 |
| 次に行う作業 | ［試験計画の項目］を［条件］で実施し、［判定基準］と比較する。 |
