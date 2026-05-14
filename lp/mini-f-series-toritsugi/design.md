---
title: LP差分設計 / MINI F54-F60 Android後付ナビ 取次プラン
category: LP
service: あとづけ屋
domain: atoduke.com
keyword: MINI F系 Android後付ナビ 取次プラン
created: 2026-05-14
status: 設計済
base_template: 対応車種詳細ページ
lark_synced: false
lark_channel: マーケ_LP更新
---

# LP差分設計: MINI F54-F60 Android後付ナビ 取次プラン

## 0. メタ

| 項目 | 値 |
|---|---|
| 追加ルート想定 | `/cars/mini-f-series/android-navi-toritsugi` |
| 既存テンプレ | `templates/lp-car-detail`（category=LP・対応車種詳細） |
| ファイル新規 | `content/cars/mini-f-series-toritsugi.mdx` |
| LINE誘導先 | `@686kahfp` |
| 価格プレースホルダ | `{{COST_PARTS}}` / `{{COST_LABOR}}` |

---

## 1. ターゲット車種特定（CarPlay 非対応世代）

MINI F系の純正 CarPlay / AndroidAuto 対応状況：

| 型式 | 車名 | 生産期間 | CarPlay 状況 |
|---|---|---|---|
| F54 | Clubman | 2015–2024 | 初期〜中期非対応／2018 MC 以降オプション |
| F55 | 5ドア Hatch | 2014–2024 | 初期〜中期非対応／2018 MC 以降オプション |
| F56 | 3ドア Hatch | 2014–2024 | 同上 |
| F57 | Convertible | 2016–2024 | 同上 |
| F60 | Countryman | 2017–2024 | 初期非対応／2018 途中以降オプション |

**主ターゲット**: 2014〜2018 年式の F 系オーナー（CarPlay 非搭載車）

---

## 2. セクション構成

ベーステンプレに対し、以下3セクションを差し込む（他セクションは既存流用）。

### セクション ① MINI 純正の不満

訴求コピー（ファーストビュー直下に配置）：

- 純正 NBT / NBT Evo は CarPlay・AndroidAuto 非対応 or 高額オプション
- 画面サイズ・解像度が現行水準から大きく見劣り
- 地図更新が有償・USB 経由で煩雑
- リアカメラ画質が低い（後付け強化ニーズ）
- BMW ディーラーでの後付け対応は工賃込みで高額

UI: アイコン + 1 行のペインポイントカード ×5。

### セクション ② 取次プランの内訳（仕入＋施工提携＋保証）

| 項目 | 金額 | 内容 |
|---|---|---|
| 仕入（10.25" Android 機 + CANBUS アダプタ + F 系専用ハーネス） | `{{COST_PARTS}}` | 機器代・配送・初期設定込み |
| 施工（提携工場でのコーディング込み取付） | `{{COST_LABOR}}` | 全国提携店マッチング |
| 保証（1 年動作保証 + 初期不良交換） | プラン内包 | あとづけ屋が一括窓口 |
| **合計** | `{{COST_PARTS}}` + `{{COST_LABOR}}` | 税込総額 |

UI: `<PriceBreakdown />` コンポーネント。仕入と工賃を行で分離表示、合計をハイライト。

### セクション ③ 見積 LINE 導線（`@686kahfp`）

- フローティング CTA（PC: 右下固定 / SP: 下部固定バー）
- ヒーロー内 CTA・各セクション末 CTA・フッター CTA の計 4 箇所
- ボタン文言: 「LINE で 30 秒見積もり」
- 遷移先: LINE 公式アカウント `@686kahfp`
- 見積開始時のヒアリング 3 項目:
  1. 車種・年式（型式が判明していれば型式）
  2. 純正ナビ世代（CIC / NBT / NBT Evo / iD7 等）
  3. 居住エリア（提携店マッチング）

---

## 3. 差別化軸（vs HOT WIRED / ライコウ）

| # | 軸 | あとづけ屋 | HOT WIRED / ライコウ |
|---|---|---|---|
| 1 | **価格内訳の透明性** | 仕入額と施工工賃を分離掲載 | 自社施工パッケージで内訳非開示 |
| 2 | **保証窓口の一元化** | あとづけ屋が機器・施工双方の一次窓口 | 機器メーカー ↔ 施工店でユーザーが調整 |
| 3 | **施工網の地理カバレッジ** | 全国提携工場マッチング（遠征・宿泊コストなし） | HOT WIRED は東京近郊偏在 / ライコウは関西中心 |

LP 上の見せ方: 「3 つの違い」見出し → アイコン付き 3 カラム比較カード。

---

## 4. 既存テンプレからの差分（実装サマリ）

```
content/cars/mini-f-series-toritsugi.mdx        # 新規
public/img/cars/mini-f-series/hero.webp         # F54/F56/F60 コラージュ
public/img/cars/mini-f-series/install-*.webp    # 取付事例 3〜5 枚
```

コンポーネント差し替え／追加：

| コンポーネント | 状態 | 主要 props |
|---|---|---|
| `<HeroCarDetail>` | 既存流用 | `model="MINI F54–F60"`, `tagline="CarPlay 非対応世代に最新 Android ナビを"` |
| `<FitmentTable>` | 既存流用 | `models={['F54','F55','F56','F57','F60']}`, `years="2014–2018"` |
| `<PainPointList>` | 既存流用 | items: 上記セクション① 5 点 |
| `<PriceBreakdown>` | **新規（または既存拡張）** | `parts="{{COST_PARTS}}"`, `labor="{{COST_LABOR}}"`, `warrantyIncluded={true}` |
| `<DifferentiatorCards>` | 既存流用 | items: 上記§3 の 3 軸 |
| `<LineEstimateButton>` | 既存流用 | `lineId="@686kahfp"`, `variant="floating"` / `"inline"` |
| `<Faq>` | 既存流用 | F 系専用 Q&A 5 本（後述） |

---

## 5. FAQ（F 系専用 5 問）

1. F56 後期（2018 MC 以降）で純正 CarPlay があっても Android 後付ナビにする意味はある？
2. iDrive ノブやステアリングスイッチは取付後も使えますか？
3. 純正バックカメラはそのまま流用できますか？
4. コーディング作業で純正の警告灯が出ることはありますか？
5. 売却時に純正に戻せますか？

---

## 6. 構造化データ（schema.org）

- `Product`: name = "MINI F54–F60 Android 後付ナビ 取次プラン"
- `Product.offers.price` = `{{COST_PARTS_PLUS_LABOR}}`（ビルド時に算出）
- `Product.brand` = "あとづけ屋"
- `Product.areaServed` = "JP"
- `FAQPage`: §5 を埋め込み

---

## 7. 入稿前チェックリスト

- [ ] `{{COST_PARTS}}` 確定値の差し替え
- [ ] `{{COST_LABOR}}` 確定値の差し替え（地域差ある場合は `from XX,XXX 円` 表記）
- [ ] 提携工場一覧の内部 DB 更新（マッチング用）
- [ ] CarPlay 対応年式の最終確認（BMW 公式 + 実機ベース両方で照合）
- [ ] 競合価格の最新調査（差別化文言 §3 の根拠）
- [ ] ヒーロー画像 / 施工事例画像の権利確認
- [ ] LINE `@686kahfp` の応対自動返信テンプレ確認
- [ ] OG 画像・meta description 設定

---

## 8. Lark 通知（Lark First 原則）

- チャネル: `マーケ_LP更新`
- メッセージ本文（案）:
  > 【LP 設計完成】MINI F54–F60 Android 後付ナビ 取次プラン
  > ベース: 対応車種詳細ページテンプレ
  > 価格プレースホルダ: `{{COST_PARTS}}` / `{{COST_LABOR}}`
  > 競合差別化: 価格透明性 / 保証一元化 / 全国施工網
  > LINE: @686kahfp
  > 設計書: `lp/mini-f-series-toritsugi/design.md`
- 添付: 本ファイルへのリンク
- **送信ステータス**: 未送信（このセッション環境に Lark MCP がないため、別パイプライン側で送信が必要）

---

## 9. 完了条件

1. 本設計書のレビュー承認
2. `{{COST_PARTS}}` `{{COST_LABOR}}` の確定
3. `content/cars/mini-f-series-toritsugi.mdx` の実装
4. ステージング環境でのプレビュー確認
5. 本番デプロイ後、Lark `マーケ_LP更新` チャネルに公開通知
