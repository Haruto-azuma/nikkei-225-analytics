# 日経225 マーケットアナリティクス

日経平均構成225銘柄の5年分データ（2021/01〜2026/02）を使った総合分析ダッシュボード。

## 搭載分析

| # | タブ | 内容 |
|---|------|------|
| 1 | ディスパージョン | 日経平均 vs 均等加重指数、セクター別累積リターン |
| 2 | 構成比重バイアス | 上位10銘柄 vs 残り215銘柄、ダイバージェンスシグナル |
| 3 | ボラティリティ | HV(21d/63d)推移、セクター別Zスコア |
| 4 | PER分析 | セクター別PER分布、個別銘柄一覧 |
| 5 | 季節性 | 月別/曜日別リターン、セクター×月ヒートマップ |
| 6 | 相関分析 | 32セクター間相関行列 |
| 7 | 集中リスク | HHI指数、構成比重集中度 |
| 8 | 決算サプライズ | 翌日リターン分布、セクター別反応、極端反応TOP20 |

## セットアップ

```bash
# 1. リポジトリをクローン
git clone https://github.com/<YOUR_USERNAME>/nikkei-225-analytics.git
cd nikkei-225-analytics

# 2. 依存パッケージをインストール
npm install

# 3. 開発サーバーを起動（ブラウザが自動で開きます）
npm run dev
```

http://localhost:3000 でダッシュボードが表示されます。

## 本番ビルド

```bash
npm run build    # dist/ にビルド出力
npm run preview  # ビルド結果をプレビュー
```

## 技術スタック

- **Vite** — ビルドツール
- **React 18** — UI
- **Recharts** — チャート描画
- **分析データ** — Python(NumPy)で事前計算済み、JSに埋込

## GitHub Pagesにデプロイする場合

```bash
npm run build
# dist/ フォルダの中身をgh-pagesブランチにプッシュ
```

または`vite.config.js`に`base`を追加：

```js
export default defineConfig({
  base: '/nikkei-225-analytics/',
  // ...
})
```
