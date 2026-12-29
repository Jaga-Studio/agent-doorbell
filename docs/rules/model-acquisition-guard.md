# モデル・重み取得ガード（恒久ルール）

- 制定: 2026-11-28（agent-doorbell, id 209/210 — anko からの Mir2k GGUF マルウェア注意喚起への対応）
- 対象: **今後のモデル・重み（GGUF 含む）の取得すべて**。今回の A/B 実験に限定しない。
- 根拠: GGUF の末尾にマルウェアを埋め込む Mir2k キャンペーン。Root0ne / Düzgün の調査が
  複数の独立ソース（LOKTAR、HuggingNews、RuntimeWire、Pluto Security）で裏取り済み。

## ルール

1. **公式リポジトリからのみ取得する。** HuggingFace / モデル提供元は、作者・組織が公開した
   公式リポジトリのみを使う。第三者が再配布・再パックした品（例: Mir2k 等）は使わない。
   - 例（今回の A/B 候補）: Hy MT3 → Tencent、PLaMo → pfnet。各モデルは必ず公式リポジトリを指す。
2. **GGUF は取得後に検証する。検証なしで使わない。**
   - (a) ファイルの末尾バイトを inspect する（余分バイト・追付ペイロードの有無を確認）。
   - (b) GGUF 内 `chat_template` の中身を読む（仕様の外的なコード・命令を埋め込んでいないか）。
   - (c) `md5` と `sha256`、およびファイルサイズを**進捗報告に明記**する。
     - `shasum -a 256 <file>` / `md5 <file>` / `ls -l <file>`（`du -h` 可）で算出。
   - (d) 末尾の余分バイトが見つかった、`chat_template` に不審な記述がある、
     ハッシュが公式値と不一致の場合 → 使用停止して山川さん（＝オーナー）に確認。
3. **非公式の再パック品は使わない。** （1・2 と同じ趣旨。念のため明記）

## 検証チェックリスト（取得後・使用前に毎回実行）

```sh
FILE=/path/to/model.gguf
du -h "$FILE"                 # サイズ
shasum -a 256 "$FILE"; md5 "$FILE"   # ハッシュ（報告に明記）
xxd "$FILE" | tail -n 20      # 末尾バイト inspect
# chat_template: 公式リポジトリの指定値と照合、または gguf-cli で確認
```

## 再注入先（どこから読み込むか）

- `hermes-turn`（doorbell 起動ラッパー）の恒久ルールヘッダに要約を埋め込み、本ファイルを参照。
- `prompts/ja/cli.txt` / `prompts/en/cli.txt`（新規メンバーの AGENTS.md / CLAUDE.md 用テンプレ）
  に同ルールを記載 → 将来の doorbell メンバーへも伝播。
- 本ファイル `docs/rules/model-acquisition-guard.md` が Single Source of Truth。
