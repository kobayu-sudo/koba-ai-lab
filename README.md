# コバ｜お仕事依頼サイト

AIで毎月あたらしい事業を立ち上げ、収益化を続ける起業家「コバ」のお仕事依頼／実績紹介LP（静的サイト・単一ページ）。

## 構成

```
お仕事依頼サイト/
├── index.html        サイト本体（CSS・SVGイラスト内蔵）
├── images/           Web最適化済みのキャラ画像 + OGPカバー
│   ├── 01_doya.png 〜 15_bow.png   コバのキャラ画像
│   └── og-cover.png                SNSシェア用カバー（1200×630）
├── .nojekyll         GitHub PagesでJekyll処理を無効化
└── README.md         このファイル
```

- 外部依存ゼロ（CDN・外部画像なし）。`index.html` と `images/` をセットで置けば動く。
- 連絡先は `siromiya102@gmail.com`（mailtoリンク）。

## ローカルで確認

`index.html` をブラウザで開くだけ。

## GitHub Pages で公開する手順

1. GitHub で新しいリポジトリを作成（例: `koba-portfolio`）。Public。
2. このフォルダで以下を実行（`<URL>` は作成したリポジトリのHTTPS URL）:
   ```bash
   git remote add origin <URL>
   git push -u origin main
   ```
3. リポジトリの **Settings → Pages** を開く。
4. **Build and deployment → Source** を `Deploy from a branch` にする。
5. **Branch** を `main` / `/ (root)` に設定して **Save**。
6. 数十秒〜数分で `https://<ユーザー名>.github.io/<リポジトリ名>/` に公開される。

## 公開後にやるとよい調整

- `index.html` の `<meta property="og:url">` と OGP画像URLを、確定した公開URLの**絶対URL**に差し替える（SNSシェアのカード表示が安定する）。
- 実績の数値を入れる場合は、Founder確認済みの実数のみ追記する。

## 画像の差し替え

`images/` 内の同名ファイルを置き換えるだけ。元データは `../Assets/character/` にある原寸PNG。
