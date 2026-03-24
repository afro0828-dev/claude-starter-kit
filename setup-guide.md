# Claude Code スターターキット — セットアップガイド

## このキットに入っているもの

| ファイル | 説明 |
|---------|------|
| `CLAUDE.md` | AIへの指示ルール（自分用にカスタマイズしてOK） |
| `style-guide.md` | HTML図解生成時のデザイン基準 |
| `.claude/commands/diagram-generation.md` | 図解生成スキル（`/diagram-generation`） |
| `.claude/commands/diagram-test.md` | 図解テストスキル（`/diagram-test`） |
| `.claude/commands/hawkeye.md` | リサーチスキル（`/hawkeye`） |
| `.claude/commands/push-pr.md` | Git操作一括スキル（`/push-pr`） |

---

## セットアップ手順

### 前提条件
- Git がインストール済み
- Claude Code がインストール済み（`npm install -g @anthropic-ai/claude-code`）
- Node.js がインストール済み
- surge がインストール済み（`npm install -g surge`）← 図解デプロイ用

### Step 1: このリポジトリをクローン

```bash
mkdir -p ~/src
cd ~/src
git clone https://github.com/afro0828-dev/claude-starter-kit.git
cd claude-starter-kit
```

### Step 2: CLAUDE.md を自分用にカスタマイズ

`CLAUDE.md` を開いて、自分の好みに合わせて編集する。
例: 回答スタイル、保存先のパスなど。

### Step 3: 動作確認

```bash
# Claude Code を起動
claude

# 試しにスキルを使ってみる
# /hawkeye → リサーチモード
# /diagram-generation テスト → 図解生成
```

### Step 4: 自分のリポジトリとして使い始める

このキットをベースに自分のワークスペースを作る場合:

```bash
# 新しいリポジトリとして初期化し直す
rm -rf .git
git init
git add .
git commit -m "Initial setup from claude-starter-kit"
```

GitHubにプッシュしたい場合:
```bash
# GitHubで新規リポジトリを作成してから
git remote add origin https://github.com/自分のユーザー名/my-workspace.git
git push -u origin main
```

---

## スキルの使い方

### /diagram-generation（図解生成）
テーマを指定すると、美しいHTML図解を自動生成してsurge.shにデプロイします。
```
/diagram-generation 東京の人口推移
```

### /diagram-test（図解テスト）
生成済みの図解を3つの観点（正確性・デザイン・モバイル）でチェックします。
```
/diagram-test ~/src/diagrams/2026-03-24-population/index.html
```

### /hawkeye（ホークアイ）
5フェーズの徹底リサーチモード。質問→調査→実行→出力→検証。
```
/hawkeye 2026年の最新AI動向
```

### /push-pr（プッシュ＆PR）
変更をコミット→プッシュ→PR作成→mergeまで一括実行。
```
/push-pr
/push-pr --no-merge   # mergeはしない
/push-pr --draft      # ドラフトPR
```
