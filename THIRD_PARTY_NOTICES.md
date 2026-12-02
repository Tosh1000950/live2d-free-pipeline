# Third-Party Notices（先行技術の帰属とライセンス注意）

本プロジェクトが利用・参考にする先行技術の一覧。各技術の著作権表示とライセンス全文は、各出典リポジトリ内の LICENSE ファイルが正本であり、本ファイルはその所在と要点の案内である。本プロジェクトのリポジトリには、原則として各技術のコードを含めない（含める場合は当該ライセンスの条件に従い、著作権表示とライセンス全文を同梱する）。

## 1. See-through
- 出典：https://github.com/shitagaki-lab/see-through
- コード：Apache-2.0
- 重み：https://huggingface.co/layerdifforg/seethroughv0.0.2_layerdiff3d ― Open RAIL++-M 系（Animagine XL 4.0／SDXL の CreativeML Open RAIL++-M と LayerDiffuse の Open RAIL-M を継承）。商用利用は可だが、利用制限条項（第5項・Attachment A の禁止用途）が全利用に適用される。
- 役割：レイヤー分離＋隠れ部分補完（工程 d の中核）

## 2. psd2live
- 出典：https://github.com/tsunehimatoi/psd2live
- アプリ／エンジン：GPL-3.0。中立IR・評価器・書き出し基盤・Rustランタイム：MIT。
- ⚠️ GPL-3.0 のコードを本プロジェクトに組み込んだ場合、その部分（場合により全体）に GPL が及ぶ。原則として外部ツールとして利用し、コードは取り込まない。出力されたモデル自体に GPL は及ばないという整理（出典 README のモジュール表に基づく）。

## 3. Catchlight
- 出典：https://github.com/hyperlogue/catchlight
- ソフトウェア：Apache-2.0／MIT デュアル。リポジトリ内の .clm モデルと画像素材：CC0-1.0。
- 注意：閉じ目・口形の自動描画は既定で OpenAI の有料画像 API を使う設計（`--gpt`）。本プロジェクトではこの工程をローカル生成＋自動選択で置き換え、Catchlight 自体はリグ／再生として利用する。

## 4. image-to-live2d
- 出典：https://github.com/lvhaojie456/image-to-live2d
- MIT。ただし `integrations/psd2live/ProceduralMotion.kt` は GPL-3.0 の派生物として GPL-3.0 のみで配布されている。当該ファイルを流用する場合は GPL に従う。

## 5. Inochi Creator / Inochi2D
- 出典：https://github.com/Inochi2D/inochi-creator
- BSD-2-Clause。Inochi2D は生成されたモデルにライセンスを主張しない旨がドキュメントに記載されている。

## 6. BEN3（採用候補・未導入）
- 本家：https://github.com/PramaLLC/BEN3 ／ 重み：https://huggingface.co/PramaLLC/BEN3
- ComfyUI ノード版：https://github.com/yebisu0529-ship-it/ComfyUI-BEN3 ／ 重み：https://huggingface.co/StudioYebisu-ship-it/BEN3-safetensors-ComfyUI
- コードは MIT だが、重みには DINOv3 由来パラメータが含まれ **DINOv3 License も適用** される（再配布時の条文添付、軍事・輸出管理用途の禁止等）。再配布や商用組み込みの前に DINOv3 License 全文を確認すること。
- 本家 BEN3 の公開版は Generator のみの Open Model で、商用版の融合ネットワーク MHFNet は非公開。この非公開部分を再現・代替したとは主張しない。

## 7. ローカル生成モデル（表情パーツ生成の候補）
- Animagine XL 4.0／Illustrious XL：CreativeML Open RAIL++-M 系。商用可、利用制限条項あり。
- NoobAI XL（Fair AI Public License、非商用寄り）と Anima（非商用ベースライセンス）は、商用用途では使用しない。

## 8. 商標・商用公開について
- 「Live2D」「Cubism」は株式会社Live2Dの商標／製品名である。本プロジェクトは同社と無関係であり、名称は形式の説明のためにのみ用いる。
- `.moc3` 形式のモデルを商用公開する場合は、株式会社Live2Dのライセンス条件（Live2D Proprietary Software の利用条件等）が別途適用される。公開前に必ず公式条件を確認する。

## 9. PachiPakuGen
- 出典：https://github.com/kazuya-bros/PachiPakuGen
- MIT License。
- 役割・転用設計：表情素材7枚セット（eyes-closed／mouth-closed／mouth-a・i・u・e・o）を立ち絵とまとめて See-through へ渡す構成、See-through を検証済みコミットで固定して自動セットアップする方式、「抽出ガチャ」（Seed を変えた分解結果から選ぶ best-of-N の先行例）、RIFE による中間フレーム補間。

## 10. PNGAL
- 出典：https://github.com/1mm-module/PNGAL
- PNGAL 本体は Apache License 2.0（著作権表示は同リポジトリの NOTICE を参照）。同梱ワークフロー・第三者ライブラリ・使用者が配置するモデルにはそれぞれのライセンスが適用される。
- 役割・転用設計：マスク指定（目・口）による顔差分生成（Qwen系モデル、ComfyUI経由）、生成した差分を一覧で確認して選ぶ候補選択UI、端点名規約（eye_open／eye_close／mouth_open／mouth_close）。

## 記録の更新ルール
- 新しい先行技術を採用したら、採用前に本ファイルへ出典・ライセンス・役割を追記する。
- 取得した一次ソースのコミットハッシュは開発記録（SOURCES_MANIFEST.md）に保持し、どの版を参考にしたかを追跡可能にする。
- ライセンスが確認できない技術は、確認が取れるまで「候補」として扱い、成果物に組み込まない。
