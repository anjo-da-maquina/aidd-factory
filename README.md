# aidd-factory(製造ライン)

人間の依頼文から、**要求の分解 → 設計書 → 動くシステム**を作る AI の仕組み。作ったものは検品所(`anjo-da-maquina/aidd-inspection`)が検品し、検品対象として `anjo-da-maquina/aidd-targets` に置かれる。

```
人間の依頼 → [製造ライン(このリポジトリ)] → requirements.yaml / design.yaml / app/
                                              ↓
                          検品所(aidd-inspection): 設計審査 → 実機検品 → 合否
```

## 第三者性のための決まり
- 製造ラインは**検品所と別のセッション**で動かす。検品所のコード・判定・過去の検品結果を読まない(合格するように作る行為を防ぐため)。
- 製造ラインは**判定をしない**。`judgments.json` は作らず、`provenance.yaml` の `judge` は空欄のままにする。
- 曖昧な依頼は `ambiguous: true` にする。`resolution`(解釈の確定)は人間だけが書く。
- 検品所の指摘を受けて直すときは、**要求を弱めて検品を通す**変更をしない。直せないことは正直に報告する。

## 構成
- `CLAUDE.md`: 製造ラインのセッションが従う指示。
- `spec/OUTPUT_FORMAT.md`: 成果物の書式(検品所と共通の契約)。
- `requests/`: 人間の依頼文(1ファイル1依頼)。
- `output/<名前>/`: 成果物の出力先。できたら `aidd-targets/samples/<名前>/` に移して検品する。

## 使い方
1. `requests/<名前>.md` に依頼文を置く。
2. 別セッションで、このリポジトリを開き、`CLAUDE.md` に従って `output/<名前>/` に成果物を作らせる。
3. 成果物を `aidd-targets` に移し、検品所(`aidd-inspection`)の `gate1`(設計審査)・`gate2`(実機検品)を回す。
