# claude-skill-tool-generator

ビフォー/アフターのファイルペアから、LLMを一切使わないスタンドアロンの変換スクリプトを自動生成する Claude Code スキルです。

## インストール

### 方法A: プロジェクトに追加

```bash
cp -r tool-generator/ .claude/skills/tool-generator/
```

### 方法B: 個人スキルとして追加（全プロジェクトで使用可能）

```bash
cp -r tool-generator/ ~/.claude/skills/tool-generator/
```

## 使い方

1. before/after のファイルペアをディレクトリに配置

```
pairs/
├── 01_before.csv
├── 01_after.py
├── 02_before.csv
└── 02_after.py
```

2. Claude Code で実行

```
このディレクトリのペアから変換ツールを生成してください
```

3. 生成物（LLM不要で単体動作）

```
output/
├── transform.py        # 変換スクリプト本体
├── transform_test.py   # 回帰テスト
└── README.md           # ルール説明
```

## 特徴

- 生成されたツールはLLM不使用（実行コストゼロ・結果が決定的）
- あらゆるファイル形式に対応（.js, .py, .csv, .json, .xlsx, .ts 等）
- before/after の拡張子が異なるケースも対応（.csv → .py, .json → .ts 等）
- ユーザーヒントによるルール導出の補助
- 不明なルールはユーザーに質問
- 同じ箇所が3回修正しても直らない場合は一時停止（無限ループ防止）
- コード出力時は構文エラーチェックも実施

## ライセンス

MIT
