# AI開発ポートフォリオ

AIチャット・LLMアプリ開発の受託をPRする、見込み客・発注者向けのポートフォリオサイトです。
ビルド不要の静的サイトで、GitHub Pages にそのままデプロイできます。

## 公開URL

デプロイ後にここへ記載します（例: `https://<ユーザー名>.github.io/ai-portfolio/`）。

## 構成

```
portfolio/
├─ index.html          # トップページ（1ページ完結のLP型）
├─ 404.html            # 404ページ
├─ assets/
│  ├─ styles.css       # スタイル
│  ├─ favicon.svg      # ファビコン
│  └─ og-image.svg     # SNSシェア用OGP画像
├─ images/             # 実績スクリーンショット（現在はダミーSVG）
│  ├─ hero-demo.svg
│  ├─ work-chatbot.svg
│  ├─ work-rag.svg
│  ├─ work-support.svg
│  └─ work-prompt.svg
├─ robots.txt
├─ sitemap.xml
└─ .nojekyll           # GitHub Pages で Jekyll 処理を無効化
```

## セクション

ヒーロー → 提供サービス → 実績 → 選ばれる理由 → 進め方 → 料金 → プロフィール → お客様の声 → FAQ → お問い合わせ

## 実績画像の差し替え方

1. 本番のスクリーンショット（PNG/JPG）を `images/` に置く
2. `index.html` の該当 `<img src="images/...">` をそのファイル名に変更
3. `課題 / やったこと / 使った技術 / 結果` のテキストを実データに更新

## ローカルでの確認

```bash
cd portfolio
python -m http.server 8765
# http://localhost:8765/ を開く
```

## 注意

現在の実績・数値・お客様の声・社名はすべて **ダミー（サンプル）** です。公開前に実データへ差し替えてください。
