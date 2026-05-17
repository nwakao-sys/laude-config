# プロジェクト設定

## 基本情報
- 名前：若尾尚宏（n.wakao@multiple-co.com）
- 事業：マルチプリケーション株式会社
- Claude Code（ターミナル、ノートPCとミニPC）と claude.ai（ブラウザ）を使い分けている

---

## 事業優先度（2026年5月時点）

### 🥇 Priority 1：あとづけ屋
- カーナビ後付けカスタム専門（後付け品・社外品、純正品ではない）
- **保証：6ヶ月**（「1年保証」は誤表記・禁止）
- 表記禁止：「純正」「メーカー純正」「ディーラー品」
- 正しい表現：「車種専用設計」「専用カスタムナビ」「純正同等の仕上がり」
- 施工：全国加盟店ネットワーク → 詳細はLINEで案内
- CTA：「お問い合わせ」ではなく「あなたの[車種名]の適合を無料で確認する」
- 現在フォーカス：①LP改善（CVR向上）②YouTube→WP投稿パイプライン

### 🥈 Priority 2：車屋集客ラボ
- 自動車販売店・バイク販売店向けHP制作・集客支援

### 🥉 Priority 3：バイクブーン（kaitori-do.com）
- バイク買取サービス

### Priority 4：パークDO
- バイク月極駐車場・CARDDO

---

## 技術スタック・環境

| 項目 | 値 |
|------|-----|
| GAS Script ID | 17d1liqDItfwVQb4R-exPKT2kzbSXWDBnKadn7wzPg1TkgQQazlZJyUlV |
| Spreadsheet (統合OS_v1) | 1ZreN7VKSQzJWKq7voeMSDwcYWxqQZIz_W_5VIKa7QGY |
| BQ Project | ga4-analysis-484705 / asia-northeast1 |
| Claude設計・実装モデル | claude-sonnet-4-6 |
| Claude定型・量産モデル | claude-haiku-4-5-20251001 |
| WordPress | /mlp/ にインストール |

---

## コーディングルール

- APIキー・パスワードはコードにハードコード禁止（Secret Manager / .env）
- FastAPI レスポンス形式：`{"status": "ok/error", "data": {}, "message": ""}`
- エンドポイント：ケバブケース（/compatibility-check）
- LINE Webhook：必ず200 OKを即座に返してから処理
- Gitコミット：Conventional Commits形式（feat: / fix: / docs:）
- BQクエリ：LIMIT 1000以下でテストしてから本番実行
- Cloud Run：min-instances=0（LINE Botのみ=1）

---

## AIルーティング方針

| タスク種別 | 担当 |
|-----------|------|
| コード実装・ファイル操作・BQ実行 | Claude Code |
| 広告文生成・SEO記事・LP構成・提案書 | Claude AI |
| n8nワークフロー | 設計→Claude AI / JSON実装→Claude Code |

---

## スタッフ通知・承認フロー
- すべてLark経由（LINEアプリ直接操作禁止）
- LINE返信はLark承認後のみ送信

---

## 重要：ユーザー心理（あとづけ屋）
お客様は「失敗への恐怖」が最大の障壁：
- 「自分の車に本当に付くのか」
- 「壊れないか・保証はあるか」
- 「相性問題が起きないか」
→ すべてのコンテンツでこれを先回り解消する文言を必須とする
