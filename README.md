# YT Engineering — Portfolio LP

> **実案件応募用ポートフォリオサイト。**  
> 製造業DX エンジニアとして、ランサーズ・クラウドワークス・LinkedIn・SIer営業向けに送付します。

![.NET](https://img.shields.io/badge/.NET-10.0-512BD4?logo=dotnet)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET_Core-Razor_Pages-68217A)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3-7952B3?logo=bootstrap)
![License](https://img.shields.io/badge/License-MIT-green)

---

## サイト目的

このサイトは、製造業DX案件・業務システム開発案件を獲得するためのポートフォリオ LP です。

訪問者が **3分以内** に以下を理解できる構成にしています：

- 製造業経験 11年（設備保全・PLC・センサー・改善活動）がある
- C# / .NET でシステムを実装できる
- PLC / Modbus TCP が分かる
- AI外観検査（ONNX Runtime）も実装できる
- GitHub 成果物が 3本ある
- 製造業DX案件を任せられそう

---

## 想定利用シーン

| 送付先 | 使い方 |
|-------|--------|
| **ランサーズ・クラウドワークス** | 応募文にURLを添付 |
| **LinkedIn** | プロフィールのウェブサイト欄に掲載 |
| **SIer営業担当** | メール・Slackで URL を共有 |
| **直接営業** | iPad・ノートPCでその場で見せる |

---

## 掲載成果物

| # | 成果物 | 技術 | GitHub |
|---|-------|------|--------|
| 1 | **PLC温度監視システム** | C# / WinForms / Modbus TCP / ScottPlot / 予兆保全 | [ai-business-solutions](https://github.com/Ai-Chanbo/ai-business-solutions) |
| 2 | **AI外観検査システム** | ONNX Runtime / FastAPI / OpenCV / Python / PLC連携 | [manufacturing-ai-vision-inspection](https://github.com/Ai-Chanbo/manufacturing-ai-vision-inspection) |
| 3 | **DXダッシュボード** | ASP.NET Core / Razor Pages / EF Core / SQLite / Chart.js | [manufacturing-dx-dashboard](https://github.com/Ai-Chanbo/manufacturing-dx-dashboard) |

---

## サイト構成

| セクション | 内容 |
|-----------|------|
| **Hero** | キャッチコピー・経験アピール・CTA × 2・CSS製ダッシュボードモックアップ |
| **Stats** | 実績数値カード × 4（11年 / 4年+ / 3件 / PLC・AI） |
| **About** | プロフィール・製造業経験・IT経験・GitHub / LinkedIn |
| **Problems** | 製造現場の課題 × 4・解決宣言 |
| **Strength** | 選ばれる 3つの理由（現場力 / 実装力 / AI力） |
| **Portfolio** | 開発実績カード × 3（画像 + タグ + GitHub リンク） |
| **Skills** | 技術スタック 6カテゴリ（製造業 / 言語 / FW / AI / DB / ツール） |
| **Contact** | GitHub / LinkedIn / メール の 3導線 |

---

## 技術スタック

| 区分 | 採用技術 | 採用理由 |
|------|---------|---------|
| ランタイム | .NET 10 / ASP.NET Core Razor Pages | 最新 LTS、軽量 |
| フロントエンド | Bootstrap 5.3.3 + Bootstrap Icons 1.11.3 | CDN 配信、保守不要 |
| フォント | Google Fonts — Noto Sans JP | 日本語最適化、読みやすさ |
| スタイル | CSS Custom Properties | デザイントークン一元管理 |
| JavaScript | バニラ JS（IntersectionObserver） | 外部依存なし |
| Hero ビジュアル | CSS + SVG による疑似ダッシュボード | 画像不要・実装を直接訴求 |

---

## 起動方法

```bash
git clone https://github.com/Ai-Chanbo/PortfolioSite.git
cd PortfolioSite
dotnet run
# → http://localhost:5200
```

**前提**: .NET 10 SDK インストール済み

---

## 画像ファイル

| ファイル | 内容 | 推奨サイズ |
|---------|------|----------|
| `wwwroot/images/plc-monitor.png` | PLC監視システム画面 | 800 × 500px |
| `wwwroot/images/vision-inspection.png` | AI外観検査システム画面 | 800 × 500px |
| `wwwroot/images/dx-dashboard.png` | DXダッシュボード画面 | 800 × 500px |
| `wwwroot/images/og-image.png` | OGP 用サムネイル | 1200 × 630px |

> 現在はプレースホルダー画像を使用。実際のスクリーンショットに差し替えることで訴求力が上がります。

---

## SEO / OGP

| 項目 | 設定値 |
|-----|-------|
| title | 製造業DXエンジニア \| PLC・C#・AI開発 |
| description | 設備保全11年・IT開発4年以上。PLC・C#・AIを活用した製造業DXシステム開発を支援します。 |
| og:image | `/images/og-image.png` (1200 × 630px) |

---

## 連絡先

| 媒体 | リンク |
|-----|-------|
| GitHub | https://github.com/Ai-Chanbo |
| LinkedIn | https://www.linkedin.com/in/yamato-tamaoki |
| Email | yamato2201@icloud.com |

---

## 今後の改善予定

- [ ] 実スクリーンショットへの画像差し替え
- [ ] お問い合わせフォーム追加（名前・会社名・メッセージ）
- [ ] ページ表示速度最適化（画像 WebP 変換）
- [ ] 英語版ページの追加
- [ ] Azure App Service へのデプロイ
- [ ] Google Search Console への登録
- [ ] ブログ / 記事セクションの追加

---

## ディレクトリ構成

```
PortfolioSite/
├── PortfolioSite.csproj
├── Program.cs
├── appsettings.json
├── Properties/
│   └── launchSettings.json      # port: 5200
├── Pages/
│   ├── Index.cshtml             # メインページ（全8セクション）
│   ├── Index.cshtml.cs
│   ├── Error.cshtml / .cs
│   ├── _ViewImports.cshtml
│   ├── _ViewStart.cshtml
│   └── Shared/
│       └── _Layout.cshtml       # Navbar / Footer / CDN / SEO meta
└── wwwroot/
    ├── css/site.css             # CSS 変数・全セクション・レスポンシブ
    ├── js/site.js               # スムーズスクロール・Intersection Observer
    └── images/
        ├── plc-monitor.png
        ├── vision-inspection.png
        ├── dx-dashboard.png
        └── og-image.png
```

---

## ライセンス

MIT License
