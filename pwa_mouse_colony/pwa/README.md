# マウスコロニー管理アプリ - インストール手順

## 必要なファイル（4つ）
```
index.html   ← アプリ本体
manifest.json
sw.js
icon-192.png
icon-512.png
```

---

## GitHub Pages で公開する手順（無料・推奨）

### 1. GitHubアカウントを作成
https://github.com → 「Sign up」

### 2. 新しいリポジトリを作成
- 「New repository」をクリック
- Repository name: `mouse-colony` （任意）
- Public を選択
- 「Create repository」

### 3. ファイルをアップロード
- 「uploading an existing file」をクリック
- 上記5ファイルをすべてドラッグ＆ドロップ
- 「Commit changes」

### 4. GitHub Pages を有効化
- リポジトリの「Settings」タブ
- 左メニュー「Pages」
- Source: 「Deploy from a branch」
- Branch: 「main」/ 「/ (root)」を選択
- 「Save」

### 5. URLを確認
数分後に以下のURLでアクセス可能になります：
```
https://【あなたのユーザー名】.github.io/mouse-colony/
```

---

## スマホにインストールする方法

### iPhone / iPad（iOS）
1. Safari でアプリのURLを開く
2. 画面下の「共有」ボタン（□↑）をタップ
3. 「ホーム画面に追加」をタップ
4. 名前を確認して「追加」

### Android
1. Chrome でアプリのURLを開く
2. 右上「⋮」メニュー → 「ホーム画面に追加」
3. または、アドレスバー付近に「インストール」バナーが自動表示される

---

## データについて
- データはスマホ本体のブラウザ（localStorage）に保存されます
- 同じ端末・同じブラウザなら次回以降もデータが残ります
- 複数端末で共有したい場合は「Excel出力」でデータをバックアップして共有してください

---

## オフラインでも使える
一度アクセスするとキャッシュされ、インターネットなしでも動作します。
