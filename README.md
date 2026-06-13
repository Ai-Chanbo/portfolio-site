# YT Engineering — Portfolio Site

> フリーランス案件獲得のためのポートフォリオ LP。  
> 製造業 DX エンジニアとしての実績と強みを訴求します。

![.NET](https://img.shields.io/badge/.NET-10.0-512BD4?logo=dotnet)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET_Core-Razor_Pages-68217A)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3-7952B3?logo=bootstrap)

---

## 目的

製造業の経営者・工場長・DX推進担当者・SIer営業に対し、  
**「現場を知っていて、システムもAIも実装できるエンジニア」** と伝えることを目的とします。

---

## デザイン方針

| 項目 | 採用 | 不採用 |
|------|------|--------|
| ベースカラー | 白 (#ffffff) | 黒背景 |
| アクセント | 青系 (#1a56db) | ネオン・サイバー風 |
| フォント | Noto Sans JP | 装飾フォント |
| アニメーション | 控えめ (fadeIn/translateY) | 派手なパーティクル |
| スタイル | SaaS企業風・Microsoft風 | ハッカー風 |

---

## サイト構成

| セクション | 内容 |
|-----------|------|
| **Hero** | キャッチコピー・経験アピール・CTA2つ・CSS製ダッシュボードモックアップ |
| **Stats** | 実績数値 4カード（11年・4年+・3件・PLC/AI） |
| **About** | プロフィール・製造業経験・IT経験・GitHub/LinkedInリンク |
| **Problems** | 製造現場の課題4種・解決宣言 |
| **Strength** | 選ばれる3つの理由（現場力・実装力・AI力） |
| **Portfolio** | 開発実績3件カード（PLC監視・AI検査・DXダッシュボード） |
| **Skills** | 技術スタック6カテゴリ（製造業・言語・FW・AI・DB・ツール） |
| **Contact** | お問い合わせ導線（GitHub・LinkedIn・メール） |

---

## 技術スタック

| 区分 | 採用技術 |
|------|---------|
| ランタイム | .NET 10 / ASP.NET Core Razor Pages |
| フロントエンド | Bootstrap 5.3.3 + Bootstrap Icons 1.11.3 |
| フォント | Google Fonts — Noto Sans JP |
| スタイル | CSS Custom Properties + レスポンシブ設計 |
| JavaScript | バニラJS（IntersectionObserver / スムーズスクロール） |
| CDN | Bootstrap / Bootstrap Icons / Noto Sans JP（外部依存なし） |

---

## 起動方法

**前提**: .NET 10 SDK インストール済み

```bash
git clone https://github.com/yamato2201/PortfolioSite.git
cd PortfolioSite
dotnet run
# → http://localhost:5200
```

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
│   ├── Error.cshtml
│   ├── Error.cshtml.cs
│   ├── _ViewImports.cshtml
│   ├── _ViewStart.cshtml
│   └── Shared/
│       └── _Layout.cshtml       # Navbar / Footer / CDNリンク
└── wwwroot/
    ├── css/
    │   └── site.css             # CSS変数・全セクション・レスポンシブ
    ├── js/
    │   └── site.js              # スムーズスクロール・IntersectionObserver
    └── images/
        ├── portfolio-plc.png        # プレースホルダー（差し替え推奨）
        ├── portfolio-ai.png
        └── portfolio-dashboard.png
```

---

## 画像の差し替え

`wwwroot/images/` 内の PNG は自動生成したプレースホルダーです。  
実際のスクリーンショットに差し替えることで、より訴求力が上がります。

| ファイル | 推奨内容 |
|---------|---------|
| `portfolio-plc.png` | PlcMonitorApp の動作画面 (800×500px 推奨) |
| `portfolio-ai.png` | vision-inspection-system の検査結果画面 |
| `portfolio-dashboard.png` | ManufacturingDxDashboard のダッシュボード画面 |

---

## 関連リポジトリ

| リポジトリ | 概要 |
|-----------|------|
| [PlcMonitorApp](https://github.com/yamato2201/PlcMonitorApp) | WinForms PLC監視（Modbus TCP・予兆保全） |
| [vision-inspection-system](https://github.com/yamato2201/vision-inspection-system) | AI外観検査（ONNX・FastAPI） |
| [ManufacturingDxDashboard](https://github.com/yamato2201/ManufacturingDxDashboard) | Webダッシュボード（Razor Pages・Chart.js） |

---

## ライセンス

MIT License
