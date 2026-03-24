---
description: 本件に関連する変更をコミット→プッシュ→PR作成→mainへmerge。タスクスコープで安全に。
argument-hint: "[--no-merge|--draft|--wip] [PRタイトル補足]"
---

# /push-pr - タスクスコープのGit操作一括実行

## 目的

本件（現在のタスク/機能）に関連する変更を安全に切り出し、コミット→プッシュ→PR作成→mergeまでを1コマンドで実行する。
混在するワークツリーでも「今回の作業分だけ」を確実に扱う。

## 前提

- **タスクスコープ厳守**: `git add .` / `git add -A` は禁止。対象ファイルを個別指定
- **mainへの直接プッシュは禁止**: 必ずPRを経由する
- **意味のある単位でコミット**: 複数の変更は論理グループに分割
- **破壊的操作は行わない**: `--force` / `--hard` は禁止
- **既存のPRがある場合**: 新規PR作成ではなく、既存PRへのプッシュ

---

## 実行フロー（7ステップ）

### STEP 1: 対象変更の特定

**会話コンテキストから本件に関連する変更ファイルを特定する。**

```bash
git status
git diff --stat
git diff HEAD
```

**AIが行うこと:**
1. 会話コンテキストから本件に関連するファイルリストを特定
2. 本件と無関係な変更は対象外とする
3. ユーザーに対象/対象外を報告し確認

**チェック項目:**
- 機密ファイル（.env, credentials.json など）が含まれていないか
- 100ファイル以上の変更がある場合は警告

### STEP 2: 論理グループ分け

セッション変更を意味のある単位（機能/レイヤー）でグループ分けする。

### STEP 3: ビルドチェック

package.json が存在するプロジェクトで変更がある場合、ビルドを実行する。

### STEP 4: ブランチ作成 & コミット

```bash
git fetch origin
git checkout main
git pull origin main
git checkout -b {branch-name}

git add {ファイル1} {ファイル2}
git commit -m "feat: 変更内容の要約

Co-Authored-By: Claude <noreply@anthropic.com>"
```

**コミットメッセージ規則:**

| 種類 | 使用場面 |
|------|---------|
| feat | 新機能 |
| fix | バグ修正 |
| docs | ドキュメントのみ |
| refactor | リファクタリング |
| chore | ビルド、補助ツールの変更 |

### STEP 5: プッシュ

```bash
git push -u origin HEAD
```

### STEP 6: PR作成

```bash
gh pr create --title "{PRタイトル}" --body "## Summary
- {変更の要約}

## Test plan
- [ ] {テスト項目}"
```

### STEP 7: mainへmerge

```bash
gh pr merge --squash --delete-branch
git checkout main
git pull origin main
```

**オプション:**
- `--no-merge` → mergeスキップ
- `--draft` → ドラフトPR作成 + mergeスキップ
- `--wip` → WIP付与 + mergeスキップ

## ガードレール

| 禁止操作 | 理由 |
|----------|------|
| `git add .` / `git add -A` | タスクスコープ外の変更を含む可能性 |
| `git push --force` | 履歴が消える |
| `git reset --hard` | 変更が消える |
| mainへの直接プッシュ | 必ずPR経由でmerge |
