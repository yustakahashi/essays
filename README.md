# 硝子の朝 - エッセイサイト

静かで美しいエッセイサイトのテンプレートです。

---

## 🚀 15分セットアップ手順

### Step 1: GitHubアカウント作成（3分）

1. https://github.com にアクセス
2. 「Sign up」をクリック
3. メールアドレス、パスワード、ユーザー名を入力
4. メール認証を完了

### Step 2: リポジトリ作成 & ファイルアップロード（5分）

1. GitHub にログイン
2. 右上の「+」→「New repository」をクリック
3. Repository name に `essays`（好きな名前でOK）と入力
4. 「Public」を選択
5. 「Create repository」をクリック
6. 「uploading an existing file」をクリック
7. このフォルダ内の全ファイルをドラッグ＆ドロップ
8. 「Commit changes」をクリック

### Step 3: GitHub Pages を有効化（2分）

1. リポジトリページで「Settings」タブをクリック
2. 左サイドバーの「Pages」をクリック
3. 「Branch」で「main」を選択
4. 「Save」をクリック
5. 数分待つと URL が表示される → 完成！

---

## ✍️ 新しいエッセイの追加方法

### 毎日の流れ（5分）

1. **egword / お好きなエディタでエッセイを書く**

2. **essays/_template.html をコピーして新しいファイルを作る**
   - 例: `essays/new-morning.html`

3. **テンプレート内の以下を書き換える**
   - `【タイトル】` → エッセイのタイトル
   - `2024.00.00` → 日付
   - 本文部分にエッセイを貼り付け（段落ごとに `<p>〜</p>` で囲む）

4. **index.html の一覧にリンクを追加**
   ```html
   <li class="essay-item">
       <p class="essay-date">2024.12.15</p>
       <h2 class="essay-title"><a href="essays/new-morning.html">新しい朝</a></h2>
       <p class="essay-excerpt">
           冒頭の1〜2文をここに...
       </p>
   </li>
   ```

5. **GitHubにアップロード**
   - リポジトリページで「Add file」→「Upload files」
   - 変更したファイルをドラッグ＆ドロップ
   - 「Commit changes」

---

## 📁 ファイル構成

```
essay-site/
├── index.html          ← トップページ（エッセイ一覧）
├── about.html          ← 著者紹介ページ
├── essays/
│   ├── _template.html  ← 新規エッセイ用テンプレート
│   └── winter-window.html ← サンプルエッセイ
└── README.md           ← この説明書
```

---

## 🎨 カスタマイズ

### サイト名を変える
`index.html` の `<h1 class="site-title">硝子の朝</h1>` を変更

### 色を変える
各HTMLファイルの `:root` 内の色コードを変更
- `--accent: #7d8471;` ← アクセントカラー（現在は灰緑）
- `--bg-primary: #faf9f7;` ← 背景色

---

## 💡 ヒント

- エッセイは短くても大丈夫。3段落でも立派なエッセイです
- 毎日書かなくても、週1でも月1でも
- まずは続けることを優先

---

楽しい執筆ライフを！
