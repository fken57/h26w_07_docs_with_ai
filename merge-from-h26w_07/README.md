# merge-from-h26w_07

実リポジトリ（traP-jp/h26w_07）の `docs/` にだけあった文書。正本の各文書に合成したら、このフォルダは消す。

| ファイル | 内容 | 注意 |
|---|---|---|
| [team-development-supplement.md](team-development-supplement.md) | チーム開発の決定事項を、実リポジトリの構成に合わせて具体化したもの（リポジトリの事実、DOTween、asmdef の参照表、Action Map、DI の登録メソッド、画面の比率と Canvas） | asmdef の参照表（5.7）は、実リポジトリの `Tools/check_asmdef.py` が同じ表で検査している。表を変えるときはスクリプトも変える |
| [contracts.md](contracts.md) | 継ぎ目（Contracts）の草案（12/10） | 入力（3.1）と設定（2.4）は D02 の承認より前の形で、`HasKnob`・`Knob`・`HeatInputMethod` が残っている。D02 の承認内容（アーキテクチャ設計書 2.0 の 6・7章）を正とする |

文中のリンクとファイル名は、実リポジトリの名前のまま（`architecture.md` はアーキテクチャ設計書 2.0、`spec.md` は仕様書、`team-development.md` はチーム開発の決定事項）。
