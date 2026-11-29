# WASA 43代 鳥人間電装班

鳥人間の機体に搭載する操舵・計測系の設計資料とハードウェアを管理しています。初めて参加する人は、まず [設計資料の目次](https://github.com/wasa-birdman-43rd/Docs#readme) を開いてください。

## 目的別の資料案内

| 知りたいこと | 開く場所 |
| --- | --- |
| 操縦入力をどこで読み取り、どの基板が舵を動かすか | [Cockpit基板の仕様](https://github.com/wasa-birdman-43rd/Docs/blob/main/specifications/cockpit_control_board_spec.md) ／ [Tail基板の仕様](https://github.com/wasa-birdman-43rd/Docs/blob/main/specifications/tail_control_board_spec.md) |
| CockpitとTailがCANで何をやり取りするか | [操舵CANの共通仕様と決定状態](https://github.com/wasa-birdman-43rd/Docs/blob/main/specifications/steering_can_interface.md) |
| その構成を選んだ理由や、比較した案を知りたい | [電装の設計判断ログ](https://github.com/wasa-birdman-43rd/Docs/blob/main/decisions/electrical_design_decisions.md) |
| 試作基板の設計データを探したい | [Hard](https://github.com/wasa-birdman-43rd/Hard) |
| 機能確認用の試作（BBM）の配線と試験項目を確認したい | [操舵BBM試験計画](https://github.com/wasa-birdman-43rd/Docs/blob/main/tests/steering_bbm_test_plan.md) |
| 前の代の機体を調べたい | [42代電装班の引き継ぎ資料](https://rsk1910.github.io/denso_42handover/) |

## 次の担当者へ

作業を引き継ぐときは、対象の基板に書かれた版番号を確かめ、その版の設計データ・仕様・試験結果を照合してください。試験計画に項目があっても、実機で確認できた範囲は試験記録で判断します。

作業を渡す側は、[引き継ぎメモの記入例](https://github.com/wasa-birdman-43rd/.github#引き継ぎメモの記入例) を使うと、後任が同じ条件から再開できます。
