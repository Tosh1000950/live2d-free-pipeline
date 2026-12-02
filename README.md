# live2d-free-pipeline（仮称）

アニメ絵1枚から、Live2Dのように動くモデルを **完全無料・ローカル完結** で作るパイプラインの開発リポジトリ。

> 「Live2D」は株式会社Live2Dの商標です。本プロジェクトは同社とは無関係の非公式プロジェクトで、出力形式の互換性についても同社の保証はありません。

## やること

1. 1枚絵から必要なパーツを列挙する（表情・髪・関節・**隠れている部分**）
2. 不足パーツをローカル画像生成で **パーツごとに複数候補** 作る
3. 元の絵との一致度（画風・色・線・同一性）で **最良の候補を自動選択** する ← 本プロジェクトの新規中核
4. レイヤーに組み立て、自動リグして動くモデルとして書き出す（まず .clm 系統、次に .moc3 系統）

## 先行技術へのクレジット（出典）

本プロジェクトは以下の先行オープンソース技術の上に成り立っています。各プロジェクトのライセンスは各リポジトリに従い、本リポジトリに各プロジェクトのコードは含めていません（外部ツール／ライブラリとして利用し、取得時点のコミットは開発記録に保持）。

| 技術 | 出典 | ライセンス | 本プロジェクトでの役割 |
|---|---|---|---|
| See-through | https://github.com/shitagaki-lab/see-through | Apache-2.0（重みは Open RAIL++-M 系の利用制限あり） | 1枚絵のレイヤー分離＋隠れ部分の補完 |
| psd2live | https://github.com/tsunehimatoi/psd2live | アプリ GPL-3.0／ランタイム MIT | PSDからの自動リグ（.moc3系統） |
| Catchlight | https://github.com/hyperlogue/catchlight | Apache-2.0／MIT、モデル CC0 | 自動リグ＋再生（.clm系統） |
| image-to-live2d | https://github.com/lvhaojie456/image-to-live2d | MIT（GPL-3.0ファイル1件混在） | 一気通貫統合の設計参考（監督ループ等） |
| Inochi2D / Inochi Creator | https://github.com/Inochi2D/inochi-creator | BSD-2-Clause | 手動リグのフォールバック／.inp 参考 |
| BEN3（候補） | https://github.com/PramaLLC/BEN3 | コード MIT、重みには DINOv3 License も適用 | 前処理の背景透過（マッティング）候補 |

詳細な帰属表示とライセンス注意は [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) を参照。

## ライセンス方針

- 本プロジェクト自身のコードのライセンスは未定（公開方法の決定後に設定する）。
- 先行技術のライセンス条件（GPL、Open RAIL の利用制限、DINOv3 License 等）は本プロジェクトのライセンスより優先して各技術の条件に従う。
- `.moc3` を商用公開する場合は、株式会社Live2Dのライセンス条件が別途適用される。

## 状態

設計フェーズ。深度検索まとめと発注書は開発記録として保持（公開範囲は別途決定）。
