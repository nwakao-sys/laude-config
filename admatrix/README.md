# ADMATRIX 作業（laude-config 側）

ADMATRIX 本体は `C:/Users/81804/admatrix-system/dashboard/`（別環境）。
このディレクトリは Linux 側で進めた設計・プロトタイプの一時保管場所。
元環境に戻り次第、`app/admin/pmax-studio/` 配下に移植する。

## 内容

| パス | 役割 |
|---|---|
| `docs/pmax-studio-visualization-design.md` | P-MAX Studio 統合ページ（P4）の可視化設計書 |
| `pmax-studio-prototype/index.html` | ダッシュボード Tab 4 のスタンドアロン HTML プロトタイプ |

## プロトタイプの開き方

```bash
# 任意のブラウザで開く
xdg-open admatrix/pmax-studio-prototype/index.html
# または
python3 -m http.server 8000  # → http://localhost:8000/admatrix/pmax-studio-prototype/
```

## 移植時の対応

- HTML のセクションを Next.js コンポーネントに分割:
  - `<KpiCards />` (上段)
  - `<AutomationImpactPanel />` (中段・テキストカスタマイズ ON/OFF)
  - `<VideoMixDonut />` (中段・動画内訳)
  - `<ChannelDistribution />` (中段・チャネル分配)
  - `<CostCvTimeseries />` (下段・時系列)
  - `<AssetGroupHeatmap />` (下段・ヒートマップ)
  - `<SubmissionChecklist />` (既存 `/admin/pmax-check` から移植)
- 既存 `lib/bigquery.ts` の関数で KPI と時系列はそのまま埋まる。
- チャネル分配と動画内訳は P-MAX Channel/Asset Report の取り込み未着手のため、Phase E まではモック維持。

## 参考 URL

- https://support.google.com/google-ads/answer/15624794?hl=ja （P-MAX 自動化機能・クリエイティブ最大化）
- https://support.google.com/google-ads/answer/16260130?hl=ja （P-MAX チャネル パフォーマンス レポート）
- https://support.google.com/google-ads/answer/10725056?hl=ja （P-MAX アセット レポート）
- https://bunsekey.com/column/394/ （直接取得不可のため bunsekey サイトの可視化記事群を総合参照）
