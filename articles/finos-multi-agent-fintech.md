---
title: "個人1名+AIエージェント2種で金融グレードシステムを全自動運用している話"
emoji: "🤖"
type: "tech"
topics: ["cloudflare", "githubcopilot", "ai", "typescript"]
published: true
---

## はじめに

「AIがコードを書く」という話はよく聞くようになった。でも「AIエージェントが実際に金融グレードのシステムのPRを起票して、人間がレビューしてマージする」という体制で本番運用している、というケースはまだ少ないと思う。

この記事では、自分が実際に構築・運用しているシステム(fin-os-prod)のアーキテクチャと、GitHub Copilot coding agent + Claude coding agent の2種のAIエージェントを使ったマルチエージェント開発体制の実態を紹介する。

**ポイント:**
- Cloudflare Workers + D1 (SQLite) による金融グレード基盤
- 個人1名 + AIエージェント2種で157件のPRを処理(2026年8月時点)
- 人間の役割はレビュー・マージ判断・方針決定に絞る

---

## システムの全体像

### アーキテクチャ概要

```
[Cloudflare Workers] ── 88以上のWorker
    │
    ├── fin-os-gateway (本番ゲートウェイ)
    ├── apps/api (Hono + TypeScript、API rewrite)
    ├── apps/web (Next.js 14、Cloudflare Pages)
    ├── workers/bank-clearing-core (決済・清算)
    ├── workers/fin-os-mcp (MCP サーバー、73ツール)
    ├── workers/fin-os-registry-gateway (制裁リストスクリーニング)
    └── ... (他80+)

[Cloudflare D1 (SQLite)]
    ├── tcb_ledger_main (主要台帳・監査ハッシュチェーン)
    └── tcb_ledger (状態マシンDB)

[Cloudflare KV]
    └── セッション・Kill Switch・レート制限キャッシュ
```

### 技術スタック

| レイヤー | 技術 |
|---------|------|
| ランタイム | Cloudflare Workers (エッジコンピューティング) |
| DB | Cloudflare D1 (SQLite over HTTP) |
| KV | Cloudflare KV |
| Durable Objects | 監査ハッシュチェーン単一ライター |
| API フレームワーク | Hono v4 + TypeScript |
| フロントエンド | Next.js 14/16 + React 19 |
| バリデーション | Zod |
| テスト | Vitest (apps/api: 43テストファイル、テスト総数推定300超) |
| CI/CD | GitHub Actions (20本超のワークフロー) |
| IaC | Wrangler (wrangler.toml 管理) |

---

## 金融グレードに必要な実装

「金融グレード」と呼べる条件を自分なりに整理すると、以下の4点だと考えている。

### 1. 改ざん検知付き監査ログ

```typescript
// SHA-256 チェーンによる監査ハッシュ
const chain_hash = SHA-256(
  (previous_hash || "GENESIS") + payload_hash + audit_id + action + now()
)
```

Durable Object (AuditChainWriter) を単一ライターとして使い、並行リクエストがチェーンを分岐させることを防いでいる。監査ログはfail-closed設計 — `AUDIT_CHAIN_WRITER`バインディングがない、またはDOが非2xxを返した場合はハンドラー自体がエラーを返す。

### 2. 冪等な送金処理

全てのマネームービングPOSTルートに `X-Idempotency-Key` を必須化。リプレイリクエストはキャッシュ済みのレスポンスをそのまま返す。PR #130ではこの冪等性強化と kill-switch のハードニングを同時に実施した。

### 3. Kill Switch

```typescript
async function isSystemKill(env): Promise<boolean> {
  if (env.SYSTEM_KILL === "true") return true;
  try {
    return await env.KV.get("SYSTEM_KILL") === "true";
  } catch {
    return env.SYSTEM_KILL === "true"; // KV障害時はenvにフォールバック
  }
}
```

env + KV の二重チェックにより、デプロイなしにシステム全体を緊急停止できる。

### 4. Fail-closed設計の徹底

「設定が不完全なら動かない」を原則とする。例えば制裁リストスクリーニング:

```typescript
// REGISTRY_GATEWAY バインディングがなければ即エラー
if (!env.REGISTRY_GATEWAY) {
  return { error: "REGISTRY_GATEWAY_NOT_CONFIGURED" };
}
```

PR #127 ではLive-Goゲーティング(本番稼働移行フロー)をfail-closed単一エンジンに統一した。

---

## マルチエージェント運用の実際

### PR統計(GitHub APIより確認、2026年8月時点)

| 指標 | 数値 |
|------|------|
| 総PR数 | **157件** |
| GitHub Copilot coding agent 起票 | **15件** |
| Claude coding agent 起票 | **1件** |
| 人間(オーナー)起票 | **139件** |
| Pages bot (自動) | 2件 |

AIエージェントが全体の約10〜13%のPRを自律起票している。残りの約87%は人間起票だが、その多くもAIとの対話を経て実装されたものだ。

### 代表的なAIエージェント起票PR

#### PR #145: ガーナGHS複式簿記台帳 + DPC/AMLROコンプライアンスゲート

```
feat(ghana): GHS double-entry ledger + DPC/AMLRO compliance gates (Act 843 / Act ...)
by: GitHub Copilot coding agent
```

ガーナの二重仕訳台帳とコンプライアンスゲート(反マネーロンダリング法準拠)をAIが実装。人間の作業はレビューとマージのみ。

#### PR #130: 冪等性・kill-switch強化

```
fix: harden money-moving routes — dispatch idempotency replay/conflict + swift/a...
by: GitHub Copilot coding agent
```

送金系ルート全体の冪等性リプレイ・競合処理とSWIFT監査の強化をAIが実施。

#### PR #127: fail-closed Live-Goゲーティング

```
Unify Live-Go gating into a single guarded engine with fail-closed production mode
by: GitHub Copilot coding agent
```

本番稼働移行フローのfail-closed化。物理キー認証との統合もAIが設計・実装。

### 人間の役割

AIに任せている作業:
- コード実装(新機能・バグ修正)
- テスト作成
- ドキュメント整備
- PR起票・変更差分の記述

人間が担っている作業:
- **レビュー・マージ判断**(セキュリティ観点、設計方針の確認)
- **方針決定**(何を作るか、何を優先するか)
- **シークレット管理**(wrangler secret put は人間のみ)
- **本番デプロイの最終承認**
- **規制対応の判断**(KYB/AML/スクリーニング閾値等)

---

## 運用上の学び

### 1. AIエージェントには「文脈」を渡すことが重要

CLAUDE.md / AGENTS.md に以下を明文化した:
- デプロイターゲット(どのwrangler.tomlが本番か)
- バインディングの対応(どのD1が正典か)
- Fail-closed設計の原則
- 監査ログのfail-closed契約

これがないと、AIは「動きそうなコード」を書くが「正しいコード」を書かない。

### 2. Fail-closedを徹底すると、AIが書いたコードも安全になる

「設定が不完全なら動かない」という原則をコードベースに染み込ませると、AIが新機能を追加するときも自然とfail-closed実装になる。ガードレールをコードに埋め込む発想が重要。

### 3. 小さなPRを高速に回す

AIエージェントは大きなタスクより、スコープを絞った小さなタスクの方が精度が高い。「1PR = 1機能 or 1バグ修正」を徹底することで、レビューコストも下がる。

### 4. 監査ログは「証拠」として設計する

監査ハッシュチェーン(SHA-256 linked chain)は最初から「後で証明できること」を意識して設計した。Durable Objectによる単一ライター設計は、並行書き込みによるチェーン分岐を防ぐために必須だった。

---

## 再現するためのポイント

### 最小構成で始める

```bash
# Cloudflare Workers + D1 の最小スタート
npm create cloudflare@latest my-fintech-api
cd my-fintech-api
wrangler d1 create my-ledger
```

### 監査ログから作る

機能より先に監査ログを作る。後から付け足すと必ずfail-openになる穴が生まれる。

### AIエージェントへの指示文を磨く

`CLAUDE.md` や `AGENTS.md` はプロダクトの「憲法」だ。デプロイターゲット、バインディング名、fail-closed原則を明文化しておくと、AIエージェントが正しい実装を選ぶ確率が上がる。

### シークレットは絶対にwrangler.tomlに書かない

```bash
# シークレットは必ずCLIで
wrangler secret put API_AUTH_TOKEN
```

`wrangler.toml` の `[vars]` はpublicとして扱う。

---

## まとめ

- Cloudflare Workers + D1 は金融グレードのシステムを作るのに十分な基盤
- 個人1名 + AIエージェント2種でも、157件のPRを処理できる(2026年8月時点)
- AIエージェントには「文脈」と「ガードレール」を与えることが重要
- Fail-closed設計をコードに埋め込めば、AIが書いたコードも安全になる

この体制の「導入支援」や「Cloudflare Workers / D1 を使ったフィンテック基盤の設計・構築」について相談がある方は、tcb.group.888@gmail.com までどうぞ。

---

*記事中の数値(PR数・テスト数等)は執筆時点(2026年8月)のGitHubリポジトリの実測値です。*
