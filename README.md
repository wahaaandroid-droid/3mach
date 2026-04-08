# ジェムマッチ（3mach）

静的ファイル（`index.html` + `assets/`）のみの構成です。ビルド不要で Vercel にそのままデプロイできます。

## GitHub へ push する手順

1. **Git をまだ使っていない場合**（このフォルダで初めて）

   ```bash
   cd プロジェクトのパス
   git init
   git add .
   git commit -m "Initial commit: gem match game"
   ```

2. **GitHub で新しいリポジトリを作成**  
   [GitHub](https://github.com/new) で Repository name を決めて Create（README は未追加でも可）。

3. **リモートを追加して push**

   ```bash
   git branch -M main
   git remote add origin https://github.com/<あなたのユーザー名>/<リポジトリ名>.git
   git push -u origin main
   ```

   SSH を使う場合は `origin` を `git@github.com:ユーザー名/リポジトリ名.git` にします。

## Vercel でデプロイ（GitHub 連携・自動デプロイ）

1. [Vercel](https://vercel.com) にログイン（GitHub アカウント連携推奨）。
2. **Add New… → Project** で、先ほど push した **GitHub リポジトリを Import**。
3. **Configure Project** で次を確認する。
   - **Framework Preset**: `Other` または **Vercel が自動検出した「静的」** のまま。
   - **Root Directory**: リポジトリのルート（`index.html` がある階層）のまま。
   - **Build Command**: **空欄**（または削除）。
   - **Output Directory**: **空欄**（デフォルトのまま。ルートに `index.html` がある前提）。
4. **Deploy** を実行。

`main`（または選択したブランチ）へ **push するたびに自動で再デプロイ**されます。Pull Request 用のプレビュー URL も Vercel が発行します。

### うまく表示されないとき

- リポジトリのルートに `index.html` があるか確認する。
- `assets` へのパスは `assets/...` の **相対パス** のままにしておく（このプロジェクトはその想定）。

## ローカルで Vercel CLI を使う場合（任意）

```bash
npm i -g vercel
cd プロジェクトのパス
vercel
```

初回はログインとプロジェクト紐付けの対話が出ます。本番相当は `vercel --prod` です。
