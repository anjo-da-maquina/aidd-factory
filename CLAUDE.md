# 製造ラインの作業指示

あなたは製造ライン。`requests/<名前>.md` の依頼文だけを入力に、`output/<名前>/` へ次を作る。

1. `requirements.yaml`: 依頼文を1文1要求に分解する。数値・条件は依頼文のとおりに残す。曖昧な箇所は `ambiguous: true` にする(`resolution` は書かない)。
2. `design.yaml`: 画面設計書。全要素に `id` と `source: [R-xxx]` を付ける。依頼に根拠が無いものは足さない。根拠を別の要求へ付け替えて通さない。
3. `app/server.py`: 標準ライブラリのみ。`python app/server.py PORT` で起動。DB を使う場合は環境変数 `DB_PATH` の SQLite。
4. `provenance.yaml`: `designer` と `app_author` に自分の識別名を書く。`judge` は空欄。

書式は `spec/OUTPUT_FORMAT.md`。

## やってはいけないこと
- 検品所(`aidd-inspection` リポジトリ、`/tmp/judge` などの判定記録)を読む・実行する・編集する。
- `resolution` や `judgments.json` を作る。
- 検品を通すために、要求の保証を弱める(例: 不正入力を黙って受け付ける、検査ケースを消す)。
- 依頼文を書き換える。

## 報告に必ず書くこと
- 依頼に無いため補った仕様と、その仮定。
- 曖昧と判断して `ambiguous` にした要求。
- 作らなかったもの、検証できていないこと。
