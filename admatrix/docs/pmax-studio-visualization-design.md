# P-MAX Studio 可視化設計書

**対象**: ADMATRIX `/admin/pmax-studio`（P4 統合ページ）
**作成日**: 2026-05-03
**根拠**:
- Google 広告サポート `15624794`「P-MAX の自動化機能とクリエイティブを最大限に活用する」
- ブンセキー（bunsekey.com）の Looker Studio / GA4 可視化記事群（配色・伝え方・計算フィールド活用）

---

## 1. 設計思想

### 1.1 Google 公式ガイダンスから引いた設計原則

| 公式指針 | 可視化への落とし込み |
|---|---|
| テキストカスタマイズで AI が見出し／説明文を生成・最適化 | カスタマイズ ON/OFF 別パフォーマンス比較カードを必置 |
| 動画アセット未投入時は自動生成動画が配信される | 「自社アセット動画 vs 自動生成動画」の貢献度内訳を表示 |
| 繁忙期は新アセットグループまたはアセット追加 | 期間ピッカー＋季節指数オーバーレイをチャートに重ねる |
| Google AI が全チャネル横断で予算最適化 | チャネル別配信比率（Search / YouTube / Display / Discover / Gmail / Maps）を Sankey or 横棒で可視化 |

### 1.2 ブンセキー流の伝え方（記事群のテーマから抽出）

- **配色**: 強調 1 色＋ニュートラル数階調。CV 系を 1 色固定、コストを 1 色固定。
- **計算フィールド**: 比率（CTR/CVR/ROAS/CPA）はテーブル表示せずバッジ／カード化。
- **見やすさ**: 1 ビューに 4〜6 KPI に絞る。スクロールで詳細へ。
- **報告フォーマット**: 「数字→変化→原因→打ち手」の順で並べる（カード 4 連）。

---

## 2. ページ構成（4 タブ統合）

```
/admin/pmax-studio
├─ Tab 1: 素材（Assets）        ← /admin/pmax 由来 + 自動生成動画パネル
├─ Tab 2: 広告文（Copy）        ← /admin/ads 由来 + テキストカスタマイズ ON/OFF
├─ Tab 3: オーディエンス        ← /admin/audience 由来
└─ Tab 4: 入稿確認・KPI         ← /admin/pmax-check 由来 + パフォーマンス可視化（NEW）
```

Tab 4 が新規可視化のメインステージ。

---

## 3. Tab 4「入稿確認・KPI」レイアウト

### 3.1 上段: KPI カード 4 枚（左→右）

| カード | 主指標 | 副指標 | 配色 |
|---|---|---|---|
| Cost | 当期 cost | 前期比 % / 予算消化率 | グレー |
| CV | 当期 conversions | 前期比 % / VC-CV 内訳 | 緑 |
| ROAS | 当期 ROAS | 前期比 % / 目標 ROAS 線 | 青 |
| CPA | 当期 CPA | 前期比 % / 目標 CPA 線 | オレンジ（警告色） |

### 3.2 中段: 自動化機能の効果（NEW・公式ガイダンス由来）

3 ブロック横並び:

1. **テキストカスタマイズ ON/OFF 比較**
   - 横棒: ON / OFF それぞれの CTR・CVR・CPA
   - キャプション「ON で CVR +X%、CPA -Y%」

2. **動画アセット内訳**
   - ドーナツ: 自社動画 vs 自動生成動画 の Impression と CV
   - キャプション「自動生成動画の CV 貢献 X 件 / Y%」

3. **チャネル分配（Google AI 配信内訳）**
   - 横棒スタック: Search / YouTube / Display / Discover / Gmail / Maps
   - 切替: cost ベース ↔ CV ベース

### 3.3 下段: 時系列チャート

- 主軸: cost（棒）
- 副軸: CV（折れ線）
- オーバーレイ: 繁忙期マーカー（祝日・セール期間バンド）
- レンジ: 直近 30/60/90 日切替

### 3.4 右サイド: アセットグループ別ヒートマップ

- 行: アセットグループ
- 列: 直近 7 日
- セル色: ROAS（緑↔赤）
- ホバー: cost / CV / impr / CTR

---

## 4. データソース（既存 BQ・Supabase 流用）

| ブロック | データ | クエリ／API |
|---|---|---|
| KPI カード | `p_ads_CampaignBasicStats_5147762198` | `lib/bigquery.ts` 既存関数を集約 |
| カスタマイズ ON/OFF | Google Ads API `customizer_attribute` 連携が必要（P5 で実装） | 暫定: `pmax_assets` の `text_customization_enabled` フラグから推定 |
| 動画内訳 | `p_ads_AssetStats`（要追加）or Asset レポート CSV | Phase 1: ダミーデータでモック |
| チャネル分配 | P-MAX チャネルパフォーマンスレポート（公式: answer/16260130） | Phase 1: ダミー or 手動 CSV |
| 時系列 | 既存 KPI BQ 集計 | 既存流用 |
| ヒートマップ | アセットグループ × 日 | `p_ads_AdGroupStats_5147762198` |

---

## 5. 実装フェーズ

| Phase | 内容 | 期間 |
|---|---|---|
| Phase A | Tab 4 シェル + KPI カード（既存 BQ クエリのみで動かす） | 2 日 |
| Phase B | 時系列チャート + ヒートマップ | 2 日 |
| Phase C | 自動化機能ブロック（モックデータ） | 1 日 |
| Phase D | Tabs 1〜3 を `/admin/pmax-studio` 内に統合（既存ページから移植） | 2 日 |
| Phase E | チャネル分配・動画内訳の実データ化（P-MAX Channel/Asset Report 連携） | P5 と並走 |

合計: A〜D で約 1 週間。E は Google Ads API 整備と並走。

---

## 6. 凍結中の YouTube 拡張との関係

- 自動生成動画の表示パネル（3.2-2）は YouTube 拡張とは別領域（既存 P-MAX 内で完結）。凍結対象外。
- ただし `youtube_ads_creatives` 由来の視聴維持カーブを将来差し込めるよう、コンポーネント `<VideoPerformancePanel />` の props 設計だけ伸び代を確保しておく。

---

## 7. 参考

- [P-MAX の自動化機能とクリエイティブを最大限に活用する](https://support.google.com/google-ads/answer/15624794?hl=ja)
- [P-MAX のチャネル パフォーマンス レポートについて](https://support.google.com/google-ads/answer/16260130?hl=ja)
- [P-MAX のアセット レポートについて](https://support.google.com/google-ads/answer/10725056?hl=ja)
- ブンセキー（bunsekey.com）GA4 / Looker Studio 可視化記事群
