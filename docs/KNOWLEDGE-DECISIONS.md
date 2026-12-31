# KNOWLEDGE-DECISIONS.md

## このドキュメントについて

リポジトリ/ツール/パターンの投入判断ログ。L3投入・L2c投入・保留・見送りの全判断を記録する。

再評価時は必ずこのログを参照し、重複判断を避ける。新規評価時は末尾に追記。

### 判断カテゴリ（DATA-SCHEMA.md準拠）

| カテゴリ | 意味 |
|---|---|
| L3投入 | 実装ナレッジとして蓄積（LightRAG本体へupload_document済み） |
| L2c投入 | 候補パターンとして蓄積（LightRAG本体へupload_document済み） |
| L2c候補 | DECISIONSに記録のみ、LightRAG本体未投入（要投入） |
| 保留 | 領域は合うが時期尚早 |
| 見送り | 現在のビジネス領域から外れる |

### 再検討条件の書き方

- ❌ 漠然（「案件時」「実装時」）
- ✅ 具体ビジネスイベント（「OpenClaw本格化時」「電子署名案件受注時」）

---

## 判断ログ

### 2026-04-17

#### openclaude
- **判断**: L3投入
- **出典URL**: https://github.com/Gitlawb/openclaude
- **理由**: マルチプロバイダーCoding Agent CLI、21k stars、Yusukeさんのn8n自動化・エージェント開発・LLMコスト最適化ニーズに直撃。Agent Routing / Tool-loop+MCP / OpenAI互換抽象化の3パターンが学べる。
- **注意事項**: Claude Code派生・商標グレー、v0.2.x系で若いためAPI安定性低い可能性あり
- **ファイル名**: openclaude-l3_lightrag.txt
- **再検討条件**: —
- **関連L2c候補**: Agent Routing / Tool-loop+MCP / OpenAI互換API抽象化

#### rtk
- **判断**: L3投入 + L2c候補（本体未投入）
- **出典URL**: https://github.com/rtk-ai/rtk
- **理由**: LLMトークン削減プロキシ、OpenClaw公式プラグインあり、Yusukeさん事業に直結
- **ファイル名**: rtk-l3_lightrag.txt
- **再検討条件**: 自環境にrtkを導入・動作確認後、L2c→L2昇格
- **昇格トリガー**: 自環境rtk導入完了時

#### Documenso
- **判断**: 見送り
- **出典URL**: https://github.com/documenso/documenso
- **理由**: 電子署名OSS（12.6k stars、高品質）だが、ドメインが狭く現在の主軸（n8n/エージェント/OpenClaw）と距離がある。tRPC+Prisma+ReactRouter構成は参考になるが、同目的ならcreate-t3-app等のほうが汎用性高い
- **再検討条件**: 電子署名機能を含む顧客案件を受注したとき

#### MiniCode
- **判断**: 保留
- **出典URL**: https://github.com/LiuMengxuan04/MiniCode
- **理由**: Coding Agent学習用。openclaudeと機能が重複するため、openclaudeを優先
- **再検討条件**: 自前Coding Agentを実装する段階に進んだとき（openclaudeで物足りなさを感じた時点）

#### video-use
- **判断**: L2c候補（本体未投入）
- **出典URL**: https://github.com/browser-use/video-use
- **理由**: browser-use公式、68 stars開発初期。設計パターン「Text-first + On-demand visuals」に価値あり（大きなメディアをLLMに扱わせる設計）。browser-use L2投入済みのため類似パターンとして記録
- **抽出候補パターン名**: Text-first + On-demand visuals パターン
- **再検討条件**: 動画編集自動化案件受注時、または自プロジェクトで大規模データ（動画・長文・巨大DOM）をLLMに扱わせる設計を実装するとき

#### JeecgBoot
- **判断**: 見送り
- **出典URL**: https://github.com/jeecgboot/JeecgBoot
- **理由**: 45.4k stars巨大Java/SpringBoot低代码プラットフォーム。Yusukeさんの技術スタック（TypeScript/Python中心）と言語が合わず、ドメインも企業向け低代码と距離がある
- **再検討条件**: Javaエンタープライズ案件を受注したとき、または業界別Skill戦略の検討に着手したとき

#### Agent Lightning
- **判断**: 保留
- **出典URL**: https://github.com/microsoft/agent-lightning
- **理由**: Microsoft公式、14.1k stars、任意エージェントのRL/APO訓練フレームワーク。現フェーズは「まだ作る段階」で訓練・最適化は次段階
- **再検討条件**: OpenClaw運用開始時、またはエージェント訓練フェーズに着手するとき

---

## 統計

- L3投入: 3件（openclaude, rtk, mcp2cli）
- L2c投入: 6件（5パターン本体投入済 + schema-driven-lazy-cli）
- 保留: 3件（MiniCode, Agent Lightning, smolvm）
- 見送り: 2件（Documenso, JeecgBoot）

**合計**: 9件の評価実績

---

## 次のアクション

1. rtk・video-useのL2c本体投入（LightRAGへupload_document）
2. 未確認のURL（rtk, MiniCode, JeecgBoot, Agent Lightning）を次セッションで補完
3. 新規リソース評価時は本ドキュメント末尾に追記

---

### 2026-04-18

#### L2c本体投入: 5パターン一括

**投入ファイル**:
- agent-routing-l2c_lightrag.txt
- tool-loop-mcp-l2c_lightrag.txt
- openai-compat-abstraction-l2c_lightrag.txt
- text-first-on-demand-visuals-l2c_lightrag.txt
- llm-token-reduction-proxy-l2c_lightrag.txt

**判断**: L2c投入（DATA-SCHEMA.md v2ルール下で初のL2c本体投入）

**経緯**:
- 2026-04-17時点ではKNOWLEDGE-INDEX.mdの「L2抽出候補」セクションにのみ記載されていた
- 2026-04-18のDATA-SCHEMA.md v2でL2cレイヤーが正式化され、LightRAG本体への投入が可能に
- 各パターンはopenclaude/video-use/browser-use/rtkのL3読解ベース

**昇格条件**（個別）:
- Agent Routing: Yusukeさんがn8n案件またはOpenClawで実装しコスト削減効果測定完了時
- Tool-loop+MCP: 自前Coding Agent実装時、またはOpenClawでMCP化した取引操作を1週間安定運用時
- OpenAI互換抽象化: 実案件で2プロバイダー以上の切替を実装し同じアプリが両方で動作確認時
- Text-first+On-demand visuals: 動画編集/Webスクレイピング/PDF処理のいずれかで素朴実装比70%以上のトークン削減を測定時
- LLMトークン削減プロキシ: rtkをClaude Code/OpenClaw環境に1週間以上運用してトークン削減率を実測時

**rtk URL判明**: https://github.com/rtk-ai/rtk（DECISIONS.md上の2026-04-17 rtkエントリのURL補完）

---

### 2026-04-18（追加評価）

#### mcp2cli
- **判断**: L3投入
- **出典URL**: https://github.com/knowsuchagency/mcp2cli
- **理由**: MCPサーバー/OpenAPIを実行時にCLIに変換、コード生成なし。LightRAG MCP（https://mcp.7272yusuke.cloud/mcp）をClaude Codeからbash経由で呼べる最短経路。トークン削減96-99%実測値あり（入力側スキーマ注入の削減）。n8n案件・Yusukeさん事業に直撃。
- **ファイル名**: mcp2cli-l3_lightrag.txt
- **注意事項**: 4 stars、30 commits、開発初期。API破壊的変更リスクあり。評価フェーズから始めて本番依存は避ける
- **再検討条件**: —
- **関連L2c**: schema-driven-lazy-cli-l2c（同時投入）

#### Schema-driven Lazy CLI パターン（L2c）
- **判断**: L2c投入
- **出典**: mcp2cli（L3投入）, CLIHub（Kagan Yilmaz記事）, Anthropic Tool Search
- **理由**: mcp2cliから抽出した「入力側（スキーマ）トークン削減」パターン。rtkの「出力側削減」と対をなす。複数実装（mcp2cli/CLIHub/Anthropic Tool Search）が存在する成熟概念のため、パターン単独の価値も高い
- **ファイル名**: schema-driven-lazy-cli-l2c_lightrag.txt
- **抽出候補パターン名**: Schema-driven CLI + Lazy Tool Discovery
- **再検討条件（昇格条件）**: Yusukeさんが自環境でmcp2cliを導入しLightRAG MCPをClaude Codeから1週間以上運用、もしくはn8n案件で顧客OpenAPIに対してmcp2cli相当を導入しトークン削減率を実測

#### smolvm
- **判断**: 保留
- **出典URL**: https://github.com/smol-machines/smolvm
- **理由**: microVMをローカル実行する軽量ツール（<250msブート、libkrun+Hypervisor.framework/KVM）。領域は将来合う（Coding Agent安全実行、OpenClaw本番運用）が、現フェーズ（Claude Code導入初期・n8n→アプリ開発アップセル検討中）では早すぎる。HostingerのVPSで/dev/kvmが使えるかも未確認。22 stars、Alpha段階（v0.1.7）で破壊的変更リスク大
- **再検討条件**: OpenClaw本番運用着手時、または顧客向けCoding Agentサービス提供を開始するとき（セキュリティ層強化が必要になる段階）


---

### 2026-04-18（L1 v3再設計）

L1 v3ルール導入（DATA-SCHEMA.md）に伴い、プロジェクト固有情報をLightRAGから除外。汎用化可能なパターンはL2cへ昇格させた上で、元L1を削除。

#### L2c昇格 3パターン

##### TrinityCouncil 3エージェント議論型合意形成 パターン
- 判断: L2c投入
- ファイル名: trinity-council-deliberation-l2c_lightrag.txt
- 抽出元: neo-openclaw-project-l1（削除）
- 理由: Bull/Bear/Sage 3エージェントの対立構造による合意形成は、既存 multi-agent-design-patterns-l2（Supervisor型中心）とは独立した汎用パターン。トレーディング以外にも投資判断、コンテンツ戦略、プロダクトレビューに転用可能
- 再検討条件（昇格条件）: OpenClaw本番運用開始時に paper-trading 1週間以上で効果測定、または顧客案件で戦略判断支援ツールに組み込み実測

##### n8n Cron駆動 自己改善ワークフローエージェント パターン
- 判断: L2c投入
- ファイル名: n8n-self-improving-workflow-agent-l2c_lightrag.txt
- 抽出元: sns-autopilot-project-l1（削除）
- 理由: Workflow Evolver Agent構想は、顧客向けn8n案件のアップセル材料として差別化要素あり。納品後も自動改善されるn8nワークフローは既存 n8n-workflow-design-patterns-l2 の上位レイヤー
- 再検討条件（昇格条件）: Yusukeさんの顧客案件でEvaluator Agent相当を導入し1ヶ月以上運用、またはSNS Autopilot復活時にWorkflow Evolverを本番実装

##### CLAUDE.md駆動のコンテンツ自動生成 パターン
- 判断: L2c投入
- ファイル名: claude-md-driven-content-generation-l2c_lightrag.txt
- 抽出元: git-art-workflow-l1 + github-actions-article-patterns-l1（両方削除、統合）
- 理由: Markdownだけで指示するコンテンツパイプラインは、note記事以外にも顧客ドキュメント自動化・社内Wiki自動更新に転用可能。「顧客自身が改修できる自動化」として差別化
- 再検討条件（昇格条件）: Yusukeさんがgit-art相当をセットアップし1ヶ月以上運用、または顧客案件でドキュメント自動生成を導入

#### L1削除 10件

L1 v3ルール適用により、プロジェクト固有情報・低優先プロジェクト・重複ドキュメントを削除。削除前にpg_dump取得（pg_backup_20260418_1226.sql）。psql経由で計6テーブル・計531レコードを削除。

| 削除ファイル | 削除理由 |
|---|---|
| neo-openclaw-project-l1 | プロジェクト固有、TrinityCoundilをL2c抽出済み |
| openclaw-project-l1 | 削除時点で既に不在（過去の重複残骸） |
| jizokuka-ai-project-l1 | 既存 n8n-to-webapp-migration-pattern-l2 でカバー済み |
| sns-autopilot-project-l1 | プロジェクト固有、Workflow EvolverをL2c抽出済み |
| secretary-agent-platform-l1 | 既存L2群（durable-execution-hitl / multi-tenant-saas / ai-document-generation）でカバー済み |
| note-claudecode-monetization-pipeline-l1 | note.com低優先、プロジェクト固有 |
| kiyobin-persona-l1 | ペルソナ情報はClaude.aiプロジェクト側で管理 |
| note-autopost-requirements-l1 | note.com低優先、重複の疑い |
| masterclass-curriculum-l1 | note記事戦略用、低優先 |
| git-art-workflow-l1 | CLAUDE.md駆動コンテンツ生成をL2c抽出済み |
| github-actions-article-patterns-l1 | 同上、L2c統合先 |

注記: 当初19件想定で計画したが、実在確認により10件のみ削除実行。残り9件は既に不在（entity残骸のみLightRAG側に残存、検索実害はないため別タスクで整理予定）。

#### L1リネーム 3件（L1-Infra / L1-Ops化）

DATA-SCHEMA.md v3のサブタイプ規約に沿ってfile_pathをUPDATE（計227レコード）。ドキュメント本体・ベクトル・エンティティは保持したまま、file_pathカラムのみ変更。

| 旧ファイル名 | 新ファイル名 | サブタイプ |
|---|---|---|
| dev-environment-workflow-v2-l1 | dev-environment-workflow-v2-l1-infra | L1-Infra |
| lightrag-infra-ops-log-l1 | lightrag-infra-ops-l1-ops | L1-Ops |
| lightrag-knowledge-ops-l1 | lightrag-knowledge-ops-l1-ops | L1-Ops |


---

## 2026-04-19 — Phase 3（無サフィックス・重複ナレッジの再投入・削除）

### 背景・目的
用途①（設計書出力）②（開発支援）③（情報発信）の精度評価で、以下の問題が判明した:
- 「crewai」検索でcrewai本体がヒットせず、crawl4aiが誤優先される
- skill-creator が 3ファイル重複
- 旧形式（サフィックスなし）ナレッジ群がエンティティ汚染（Tokyo / Gmail / Slack等の周辺語が混入）
- エンティティ純度の低下が検索精度を下げていた

### 真因（エンティティ構造調査で判明）
- `lightrag_full_entities` は 1ドキュメント1レコード、`entity_names` は JSONB 配列
- 旧形式ナレッジ（Repomix等で丸ごと投入したもの）は、サンプルコード内の周辺語までエンティティ化されていた
- L3テンプレートに沿って再投入すると、**固有名詞に絞られたエンティティ**が生成され、検索精度が上がる

### 実施サマリ
- 削除: 39件
- 再投入（L3品質）: 13件
- 純減: **26件**（149→123）
- vdb_entities: ~6000→5200（ノイズ除去約800件）

### Phase 1a: 確実な重複24件削除
skill系の旧版・v2版 × 18件、プロジェクト進捗系 × 2件、旧孤児系 × 4件。

| 削除ファイル | 削除理由 |
|---|---|
| skill-skill-creator_lightrag.txt | skill-creator-l3の旧版 |
| skill-skill-creator-v2_lightrag.txt | 同上 |
| skill-docx_lightrag.txt / skill-docx-v2_lightrag.txt | skill-docx-l3の旧版 |
| skill-file-reading_lightrag.txt / -v2 | skill-file-reading-l3の旧版 |
| skill-frontend-design_lightrag.txt / -v2 | skill-frontend-design-l3の旧版 |
| skill-pdf_lightrag.txt / -v2 | skill-pdf-l3の旧版 |
| skill-pdf-reading_lightrag.txt / -v2 | skill-pdf-reading-l3の旧版 |
| skill-pptx_lightrag.txt / -v2 | skill-pptx-l3の旧版 |
| skill-product-self-knowledge_lightrag.txt / -v2 | skill-product-self-knowledge-l3の旧版 |
| skill-xlsx_lightrag.txt / -v2 | skill-xlsx-l3の旧版 |
| graphify_lightrag.txt | graphify-l3の旧版 |
| playwright-cli_lightrag.txt | playwright-cli-l3の旧版 |
| secretary-agent-p1-progress.txt | プロジェクト進捗、Claude.ai側で管理 |
| secretary-agent-p1-spec.txt | プロジェクト仕様、Claude.ai側で管理 |
| test-upload.txt | テストファイル |
| openclaw_lightrag.txt | openclaw-project-l1の旧版残骸 |

### crewai単独再投入（検証）
| 処理 | ファイル |
|---|---|
| 削除 | crewai_lightrag.txt（103エンティティ、うち汚染多数） |
| 再投入 | crewai-l3_lightrag.txt（L3テンプレート準拠） |

検証結果: 「crewai エージェント オーケストレーション」検索で筆頭ヒット。用途①で設計書素材として使える品質に。

### バッチ1: マルチエージェント3件（削除→再投入）
| 旧 | 新 | 備考 |
|---|---|---|
| langgraph_lightrag.txt | langgraph-l3_lightrag.txt | StateGraph/Checkpointer/HITL詳細化 |
| mastra_lightrag.txt | mastra-l3_lightrag.txt | v1.0リリース情報、Apache 2.0、22k+ Stars反映 |
| n8n_lightrag.txt | n8n-l3_lightrag.txt | 70+AIノード、LangChain統合、500+統合詳細化 |

検証結果: n8n筆頭、LangGraph/CrewAI/Mastraが関連検索で揃う（設計判断時の比較候補が揃う）。

### バッチ2: Web/スクレイピング/SDK 4件削除→3件再投入
| 旧 | 処理 | 判断理由 |
|---|---|---|
| firecrawl_lightrag.txt | → firecrawl-l3_lightrag.txt | 110k+ Stars、MCP Server・Claude Codeプラグイン反映 |
| browser-use_lightrag.txt | → browser-use-l3_lightrag.txt | 28.8k+ Stars、10+LLMプロバイダー対応 |
| ffmpeg_lightrag.txt | → ffmpeg-l3_lightrag.txt | Remotion/ComfyUI連携、n8n統合パターン詳細化 |
| llmfit_lightrag.txt | **削除のみ** | 用途不明、検索ヒットなし、事業との関連度低 |

### バッチ3: 最終7件削除→6件再投入
| 旧 | 処理 | 判断理由 |
|---|---|---|
| anthropic-cookbook_lightrag.txt | → anthropic-cookbook-l3_lightrag.txt | Claude API公式レシピ、最重要参照ナレッジ |
| ccxt_lightrag.txt | → ccxt-l3_lightrag.txt | OpenClaw取引エージェントの基盤 |
| freqtrade_lightrag.txt | → freqtrade-l3_lightrag.txt | OpenClaw比較対象、バックテストエンジン |
| n8n-as-code_lightrag.txt | → n8n-as-code-l3_lightrag.txt | GitOps統合、OpenClaw連携明示 |
| supabase_lightrag.txt | → supabase-l3_lightrag.txt | マルチテナントSaaS・pgvector基盤 |
| vercel_lightrag.txt | → vercel-l3_lightrag.txt | Vercel AI SDK（TypeScript抽象化） |
| nemo-agent-toolkit_lightrag.txt | **削除のみ** | NVIDIA GPU前提、現スタック未適合、既存CrewAI/LangGraph/Mastraで代替可 |

### 方法論：安全な削除手順
1. バックアップ取得（pg_dump → `/docker/lightrag/backups/pre-cleanup-*.sql`）
2. 削除対象IDを psql で確認
3. `BEGIN; ... ROLLBACK;` でドライラン実行、件数確認
4. ROLLBACK を COMMIT に置換して本番実行
5. ベースラインエンティティ件数で影響範囲を測定（LangChain/Python/TypeScript/OpenAI/Claude）
6. 再投入後は `status = processed` を確認

### 影響範囲の測定結果（共有エンティティの保護）
削除前後で主要エンティティ件数に有意な減少なし:
- LangChain: 4 → 4（維持）
- TypeScript: 8 → 8（維持）
- OpenAI: 25 → 24（-1、軽微）
- Python: 23 → 22（-1、軽微）
- Claude: 94 → 92（-2、軽微）

→ `file_path LIKE '%xxx_lightrag.txt%'` パターンは実害なし。

### 検証結果（用途①②③への適合性）
| 検証クエリ | 結果 |
|---|---|
| 「crewai エージェント オーケストレーション」 | crewai-l3筆頭、設計書素材OK |
| 「マルチエージェント取引判断」 | TrinityCouncil + LangGraph + openclaude揃う |
| 「仮想通貨 取引 バックテスト 戦略」 | CCXT + Freqtrade + TrinityCouncil揃う（OpenClaw開発即可能） |
| 「next.js supabase saas マルチテナント」 | Supabase筆頭 + Next.js + RAG設計 + マルチテナント設計パターン揃う |
| 「anthropic cookbook claude api パターン」 | 公式パターン + Yusuke事業との接続リレーション抽出 |

### 学び・運用ルール追加
1. **エンティティ純度がRAG検索精度を決める**。サンプルコード丸投げは避け、L3テンプレートで整理投入する
2. **短い固有名詞（4-8文字）での検索は埋め込みベクトルの限界**に当たる（crewai vs crawl4aiの文字列類似問題）。**文脈語を加えた複合クエリが実用上必要**
3. **用途別クエリ戦略**: 用途③（情報発信）では「題材検索」と「発信型検索」を2段階に分けるべき（次タスクでスキル化予定）

### 残タスク（Phase 3後）
1. [ ] 検索モード使い分け指針の明文化（Step 3、本ファイル/DATA-SCHEMA.mdに追記）
2. [ ] 2段階クエリ戦略のスキル化（Step 4、article-architect 類似の発信用スキル設計）
3. [ ] 残ファイル名不整合の点検（_lightrag.txt と -l3_lightrag.txt の混在が解消されたか）
4. [ ] KNOWLEDGE-INDEX.md の詳細一覧を再棚卸し（v3 Phase 3 後反映）

---

# 2026-05-01 セッション: 整理・棚卸し

## 1. 新規L3投入: Trellis (mindfold-ai)
- **カテゴリ**: L3投入
- **リポジトリ**: https://github.com/mindfold-ai/Trellis
- **ファイル**: trellis-mindfold-l3_lightrag.txt
- **判断理由**: マルチプラットフォーム（14ツール: Claude Code/Cursor/OpenCode/Codex/Gemini CLI/GitHub Copilot/Windsurf 等）AIコーディングフレームワーク。spec/tasks/workspaceの3層で規約・タスク・ジャーナルを管理。superpowers/gsd/agent-teams/gstack等の既存ナレッジと領域は重なるが、「ツール横断統合」という独自軸はカバーされていなかった。スター6.2k、AGPL-3.0、現役更新中（v0.4.0が最新）。
- **L2昇格条件**: 
  - 実プロジェクト導入で効果検証
  - n8nコンサルクライアントへの提案実績
  - multi-tool-skills-sharing-l2cとの統合体系化

## 2. 新規L3投入: VoxCPM (OpenBMB)
- **カテゴリ**: L3投入
- **リポジトリ**: https://github.com/OpenBMB/VoxCPM
- **ファイル**: voxcpm-openbmb-l3_lightrag.txt
- **判断理由**: 30言語対応・48kHz・Apache-2.0商用OKのTokenizer-Free TTSモデル。Voice Design（記述だけで声を作る）/ Controllable Cloning / Ultimate Cloning の3モード対応。既存ナレッジ（pipecat/livekit-agents/ffmpeg/yt-pipeline/note-claudecode-monetization-pipeline）との連携シナリオが豊富。OpenClawの音声化、note.com→YouTube自動化、n8nコンサル提案材料として高い価値。スター13.5k、ModelBest/THUHCSI開発、MiniCPM-4ベース。
- **L2昇格条件**:
  - 実パイプライン組込（note→音声→YouTube）
  - VoicePOC実装成立
  - n8n商用提案成約
  - LoRA企業ブランドボイス構築の体系化

## 3. 見送り: docker-android (budtmo)
- **カテゴリ**: 見送り
- **リポジトリ**: https://github.com/budtmo/docker-android
- **判断理由**: noVNC対応Androidエミュレータ in Docker。Yusukeのn8n/エージェント主軸の事業領域とモバイルアプリテストの直接的接点が薄い。Hostinger VPSのKVM対応も不明。具体的な案件発生時に再評価でナレッジ膨張を防ぐ。スター14.3k、Ubuntu OS必須・KVM仮想化必須。
- **再評価条件**:
  - クライアントからモバイルアプリのE2Eテスト/CI環境構築の相談が来た場合
  - Yusuke自身がモバイルアプリ開発に着手した場合

## 4. クリーンアップ: doc_fullゴースト21件削除
- **カテゴリ**: クリーンアップ実施
- **背景**: 2026-04-19 Phase 3 cleanup 後、doc_full(178) vs doc_status(157)で21件の乖離が残存。検索ノイズ源として認識されつつ次セッション送りになっていた積み残しタスク。
- **削除対象（21件のゴーストドキュメント）**:
  - 過去削除済みリポジトリ系（11件）: OpenSpace, ComfyUI-to-Python-Extension, comfyui-api-wrapper, comfy_api_simplified, n8n-mcp, ruflo, claude-peers-mcp, CLI-Anything, servers, autoresearch, notebooklm-py(古い版)
  - L1削除残存系（10件）: git-art, note.com自動投稿, note.com Claude Code記事収益化, きよびん, OpenClaw, Masterclass, GitHub Actions記事生成, 開発環境ワークフロー, career-ops, notebooklm-py(旧版)
- **削除内訳**:
  - lightrag_vdb_chunks_nomic_embed_text_768d: 71件
  - lightrag_doc_chunks: 71件
  - lightrag_doc_full: 21件
- **手順**: pg_dump → ドライラン(BEGIN+ROLLBACK)で件数確認 → 本番実行(BEGIN+COMMIT) → 整合性確認(doc_full=doc_status=157)
- **バックアップ**: /docker/lightrag/backups/pre-reinventory-20260501-011545.sql (251MB)
- **検索精度への期待効果**: ゴーストチャンクが検索ヒットしなくなり、無効リンクのノイズが除去される
- **積み残し**: entity_chunks/relation_chunks のゴーストID配列要素クリーンアップは未実施（LightRAG公式手順の調査が必要なため、別セッションで実施）

## 5. 整理セッションでの発見
- 実際のナレッジ数 = **157件**（メモリ記録/INDEX.md記録の104〜123件から大幅増加）
- L3が48→103件に倍増、L2cが9→19件に倍増
- INDEX.md / RESUME.md / GSD-PLAN.md の3ファイルが**全て古い**状態だったため、これを機に同期更新する

---

## 2026-06-01: Qdrant — L3投入

- **対象:** qdrant/qdrant（https://github.com/qdrant/qdrant、Apache-2.0、31.4k★、v1.18.0）
- **判断:** L3投入（qdrant-l3_lightrag.txt、2451 bytes）
- **種別:** vector-database / vector-search-engine
- **重複チェック:** Qdrant専用エントリなし・競合（Weaviate/Milvus/Chroma）も未投入。本文言及7件（crewai/flowise/mastra/n8n/openllmetry/rowboat/lightrag-framework）はいずれも「対応ベクトルストアの一つ」としての列挙でQdrant主題ではない → 機能的重複なしと判定。
- **投入根拠:** ベクトルDBという技術カテゴリが独立エントリとして存在しなかった。Rust製・高性能・Apache-2.0でL3「部品在庫」定義に合致。加えて公式Agent Skills（qdrant/skills）が量子化/シャーディング/テナント分離/ハイブリッド検索の設計判断をスキル化しており、オリジナルSKILL開発の参考事例としても価値。
- **現時点の位置付け:** LightRAG置き換え対象ではない。検索品質課題はアプリ層（後段キャップ・グラフエッジ）が主因（2026-06-01検証）で、ベクトルエンジン性能の問題ではないため。将来の部品在庫として記録。
- **再検討条件:**
  1. ベクトル検索がLightRAG+pgvectorで性能/スケール頭打ちになった時（数千→数万規模、レイテンシ悪化）
  2. 商品化のマルチテナント設計（Unkey+Supabase RLS）着手時 → 公式Agent Skillsの tenant isolation/sharding 設計を参照
  3. 自前検索にハイブリッド検索の融合戦略（RRF/DBSF）を取り込む検討時 → relationships 5→15 の発展形

---

## 2026-06-01: Qdrant — L3投入

- **対象:** qdrant/qdrant（https://github.com/qdrant/qdrant、Apache-2.0、31.4k★、v1.18.0）
- **判断:** L3投入（qdrant-l3_lightrag.txt、2451 bytes）
- **種別:** vector-database / vector-search-engine
- **重複チェック:** Qdrant専用エントリなし・競合（Weaviate/Milvus/Chroma）も未投入。本文言及7件（crewai/flowise/mastra/n8n/openllmetry/rowboat/lightrag-framework）はいずれも「対応ベクトルストアの一つ」としての列挙でQdrant主題ではない → 機能的重複なしと判定。
- **投入根拠:** ベクトルDBという技術カテゴリが独立エントリとして存在しなかった。Rust製・高性能・Apache-2.0でL3「部品在庫」定義に合致。加えて公式Agent Skills（qdrant/skills）が量子化/シャーディング/テナント分離/ハイブリッド検索の設計判断をスキル化しており、オリジナルSKILL開発の参考事例としても価値。
- **現時点の位置付け:** LightRAG置き換え対象ではない。検索品質課題はアプリ層（後段キャップ・グラフエッジ）が主因（2026-06-01検証）で、ベクトルエンジン性能の問題ではないため。将来の部品在庫として記録。
- **再検討条件:**
  1. ベクトル検索がLightRAG+pgvectorで性能/スケール頭打ちになった時（数千→数万規模、レイテンシ悪化）
  2. 商品化のマルチテナント設計（Unkey+Supabase RLS）着手時 → 公式Agent Skillsの tenant isolation/sharding 設計を参照
  3. 自前検索にハイブリッド検索の融合戦略（RRF/DBSF）を取り込む検討時 → relationships 5→15 の発展形

---

## 2026-06-01: CodeGraph — L3投入（graphify と別エントリ）

- **対象:** colbymchenry/codegraph（https://github.com/colbymchenry/codegraph、MIT、552★、npm @colbymchenry/codegraph）
- **判断:** L3投入（codegraph-l3_lightrag.txt、3200 bytes）
- **種別:** tool / code-intelligence（Claude Code向け事前インデックス型コードナレッジグラフ）
- **重複チェック:** CodeGraph専用エントリなし。同テーマ既存3件: graphify-l3（最近接）/ graphify-mcp2cli-token-reduction-l2c / microsoft-graphrag-l3。
- **判定:** graphify とは「同テーマだが実装スコープが明確に異なる」→ 別エントリ投入 + cross-reference 付与（ルール準拠）。
  - 違い: graphify=Python/PyPI/networkx+Leiden/CLI、CodeGraph=TypeScript/npm/SQLite-FTS5/MCPサーバー統合/impact analysis/19言語/実測92%削減。
- **投入根拠:** Yusukeのフェーズ（Claude Code導入初期、VPS/SSH開発検討中）に直接効く部品。npm/MCP統合でClaude Code環境に組み込みやすい。設計思想（事前グラフ化→走査せず参照）が2026-06-01の relationships 5→15 と同型。
- **再検討条件:**
  1. VPS上でClaude Code本格運用開始時 → 探索トークン削減策として導入検討
  2. 顧客案件で大規模コードベース解析/リファクタリング支援時 → impact analysis が事前リスク評価に有効
  3. 議題2（L2充実）着手時 → graphify+CodeGraph の共通パターンを「事前グラフ化トークン削減」L2c候補として切り出し検討
- **将来検討候補メモ:** 「事前グラフ化によるエージェント探索コスト削減」L2c候補（2実装から帰納、議題2着手時）。

---

## 2026-06-01: AirLLM — 見送り

- **対象:** lyogavin/airllm（https://github.com/lyogavin/airllm、Apache-2.0、18.1k★）
- **判断:** 見送り（投入しない）
- **正体:** GPUのVRAM不足を補う推論技術。モデルをレイヤー単位に分割しディスク保存→推論時に1レイヤーずつGPUにロードして70Bを4GB GPUで動かす。本来GPU(CUDA)前提。
- **見送り理由:**
  1. 環境不一致: Yusuke環境はHostinger KVM2（2vCPU/8GB RAM、GPUなし）。AirLLMが解決する問題（VRAM不足）がGPUなし環境には存在しない。CPUでは構造上むしろ激遅（レイヤーのディスクI/Oが律速）で実用にならない。
  2. 事業接続なし: n8n自動化・エージェント開発の現方針と接続する再検討条件が立てにくい。現状はOpenRouter経由のクラウドClaudeが最適。
  3. 商品化方針（既存ナレッジ磨き込み優先・新規収集最小化）に逆行。
- **再検討条件:** GPU搭載環境を本格的に持つ計画が具体化した時のみ再評価。
- **学習上の代替メモ:** CPUローカルLLMの検証/学習が目的なら、AirLLMではなく llama.cpp + GGUF量子化モデル、または既存Ollamaへの小型モデル追加（ollama pull llama3.2:3b 等）が適切。これらは「CPUローカルLLM運用」テーマとしてL3評価の余地あり（プライバシー重視顧客向け提案材料になりうる）。

---

## 2026-06-01: goose — L3投入

- **対象:** aaif-goose/goose（https://github.com/aaif-goose/goose、Apache-2.0、45.2k★、v1.34.0、旧block/goose→Linux Foundation AAIF移管）
- **判断:** L3投入（goose-l3_lightrag.txt、2688 bytes）
- **種別:** agent / framework（汎用AIエージェント、デスクトップ+CLI+API、Rust製）
- **重複チェック:** goose専用エントリなし。同カテゴリ（エージェントCLI/フレームワーク）に letta-code/claude-agent-sdk/opencode-anomalyco/everything-claude-code/anthropic-claude-code 等があるが全て別実装 → 「テーマ重複だが実装スコープが異なる」→ 別エントリ+cross-reference（CodeGraphと同じ扱い）。
- **投入根拠:** Yusukeの3関心に同時に刺さる稀なリポジトリ。(1)OpenRouter/Ollama公式対応で現環境(KVM2)に乗るClaude Code代替候補、(2)evals/open-model-gym + goose-self-test.yaml がエージェント評価の実装事例＝評価プラットフォーム企画の参考、(3)recipe + Custom Distros がスキル/MCP提供プラットフォームの先行事例。45.2k★・財団管理で信頼性十分。
- **再検討条件:**
  1. VPSでClaude Code以外のエージェント選択肢を本格評価する時 → 比較候補として検証
  2. スキル/MCP提供プラットフォーム企画を具体設計する時 → recipe共有・Custom Distros を競合/先行事例として分析
  3. エージェント評価軸（客観スコア）を設計する時 → open-model-gym / self-test の評価方式を参照
  4. 顧客にブランド付きエージェント配布を提案する時 → Custom Distributions が直接の実装手段
- **関連:** NVIDIA発「評価サービス」想像（2026-06-01ブレスト）、評価軸を差別化に使う企画レンズと地続き。

---

## 2026-06-06 リポジトリ評価バッチ（6件）

### L3投入（5件）

- **ecc-l3** (affaan-m/ECC) — クロスハーネス型エージェント性能最適化システム。63 agents/249 skills/instinct学習/AgentShield。【投入根拠】skills/MCP提供プラットフォーム構想の「客観評価スコア付与」差別化角度の最重要先行事例（AgentShieldのA-F評価・CIゲート、Goose open-model-gymと並ぶ評価系参照）。continuous-learning-v2のinstinct学習はL2/L0抽出に波及。【注記】README上のStar数主張（182K/205k）は誇張の可能性、機能事実ベースで扱う。【再評価トリガー】skills/MCP評価系設計に着手する時。
- **quant-mind-l3** (LLMQuant/quant-mind) — 定量金融向けナレッジ抽出・検索フレームワーク（NeurIPS 2025採択）。arXiv→構造化KB→RAG/DeepResearch/Data MCPの2段階疎結合アーキ。【投入根拠】自社LightRAG「外部脳」パイプラインと構造酷似。EDINET DB（日本株財務）との組み合わせで日本市場向け定量金融ナレッジ抽出の独自展開余地。【再評価トリガー】定量金融/日本株向けナレッジMCP設計着手時。
- **vimax-l3** (HKUDS/ViMax) — マルチエージェント動画生成（Director/Screenwriter/Producer/Generator統合）。OpenRouter/MiniMax対応、RAGベース長尺脚本、生成→並列→VLM検証→ベスト選択。【投入根拠】OpenRouter標準構成で自社環境親和性高。asset-sheet-extractor/property-completion-prompt-builderとのL2組み合わせ余地。【再評価トリガー】動画/素材生成パイプライン企画着手時。
- **viga-l3** (Fugtemypt123/VIGA) — Vision-as-Inverse-Graphicsエージェント（arXiv:2601.11109）。analysis-by-synthesis、Generator/Verifier自己反省ループ、finetuning不要。【投入根拠】「生成→検証→修正」自己反省ループ原理（ECC verification-loop/ViMaxと共通）、進化するコンテキストメモリ（L0-006具体例）の学習価値。【注記】GPU必須でKVM2実行不可、設計思想参照用L3。【再評価トリガー】自己反省/検証ループ系L2抽出時、GPU環境確保時。
- **odysseus-l3** (pewdiepie-archdaemon/odysseus) — セルフホスト型AIワークスペース。opencodeベース、FastAPI+ChromaDB memory、Cookbook(llmfit)、DeepResearch、AIトリアージEmail。【投入根拠】opencode系フルスタック実装＋self-hosted運用設計＋VRAM-awareモデル選定の参照。n8n→エージェント駆動オフィス自動化アップセルのUX参照。【注記】ローカルモデルサーブはGPU前提でKVM2では限定的（API接続前提なら可）。【再評価トリガー】self-hostedエージェントワークスペース実装着手時。

### 見送り（1件）

- **PDFCraftTool/pdfcraft** — ブラウザ完結型PDFツールキット（90+ツール、WASM、Next.js15、AGPL-3.0）。【見送り理由】完成度は高いがブラウザ完結のエンドユーザー向けツールで、エージェント開発・組み合わせ思考への波及が薄い。「WASMクライアントサイドPDF処理」の実装パターン1点のみ価値があるが、L3全体投入の優先度は低い。【再評価トリガー】クライアントサイドPDF処理を要する具体案件が発生した場合。


---

## 2026-06-06 リポジトリ評価バッチ2（統合記録）

### L3投入（7件）

- **syncthing-l3** (syncthing/syncthing) — P2P継続ファイル同期（Go、MPL-2.0）。self-hosted同期基盤。ローカルPC⇔VPSのObsidian Vaultミラー（Receive Only+Staggered Versioning）。【注記】同期≠バックアップ（削除伝播）、世代復元はrestic/borg併用、クラウドはrclone。
- **understand-anything-l3** (Lum1104/Understand-Anything) — コード/wiki→インタラクティブナレッジグラフ化の学習特化Claude Codeプラグイン（TS、MIT、14.7k star）。LightRAGのUX/可視化面を補完。graphify/codegraph/microsoft-graphragと差別化（学習・オンボーディング特化）cross-ref済み。
- **listmonk-l3** (knadh/listmonk) — self-hostedニュースレター/メール管理（Go、AGPL-3.0、21.3k star）。n8n連携・transactional email基盤。【注記】AGPL、顧客提供時はライセンス検討。
- **postiz-l3** (gitroomhq/postiz-app) — self-hosted agentic SNS投稿スケジューリング（NextJS/NestJS、28+チャンネル）。n8n公式custom node、postiz-agentでClaude/OpenClaw連携。listmonkと対の配信基盤。【注記】ライセンス要確認。
- **ppt-master-l3** (hugohe3/ppt-master) — 文書→編集可能PPTX生成スキルパック（Python、MIT、2.1k star）。SVG→PPTX、7ロール設計（Strategist=L0-002具体例）、CRAP自動適用。skill-pptx等と差別化cross-ref済み。
- **composio-l3** (ComposioHQ/composio) — エージェントツール統合基盤（1000+ toolkits、MIT、28.6k star）。Rube(MCP)はskills/MCP事業の比較対象。全エージェントFW対応。【注記】コア機能はホステッドバックエンド依存、完全self-hostではない。
- **mattpocock-skills-l3** (mattpocock/skills) — 実エンジニア向け日常運用スキル集（MIT、117k star）。grilling(=L0-002実装)/CONTEXT.md(L1運用)/caveman(コスト最適化)。software fundamentals裏付けの設計哲学。skill-creator等と差別化cross-ref済み。

### L2c投入（1件）

- **domain-skillpack-productized-service-l2c** — ドメイン特化スキルパックのproductized service化パターン。一次事例zubair-trabzada/ai-recruiter-claude＋11業種横展開。「業務分解×評価スコア×PDF成果物×段階価格×横展開」5要素。status:unverified。技術ではなく事業設計の参照。【昇格条件】1業種で実装・成果物化、またはn8nアップセルで1件設計。

### 見送り（4件）

- **anus-dev/ANUS** — Grok製ターミナルAIエージェント（6.4k star）。成熟度低（commit 15）、既存CLIエージェントL3群と重複、L3支配悪化。参考: AI-First Contribution ProtocolはL0-009対極事例。
- **cporter202/API-mega-list** — APIディレクトリ（awesome-list、ライセンス不明）。グラフ構造化不適、Apifyアフィリエイト性格、鮮度命で静的投入陳腐化。
- **codecrafters-io/build-your-own-x** — 技術自作チュートリアルリンク集（CC0、497k star）。awesome-list型で学習リソース、事業ドメイン外、web検索代替可。
- **zubair-trabzada/ai-recruiter-claude（リポ単体L3）** — 成熟度低・既存skillパターン重複で技術L3価値弱。価値はビジネス設計のため上記L2cパターンとして抽出。

### 調査のみ（投入なし）

- **エージェント×企業プロフィール・マッチングエンジン** — ピンポイントの成熟OSSは稀少（商用SaaS支配）。候補: b2pair / b2b-sdr-agent-template(5軸スコアリング) / openfang(ICP探索) / recsys-agent(LangGraph)。EDINET DB（日本上場約3,800社プロフィール保有）×エージェントで自作が現実解。L2c企画候補として保留。


---

## 2026-06-06 L2c企画投入（combination-architect、3件）

> 本日のL3投入から組み合わせた企画。いずれもstatus:unverified（未実装）。

- **self-hosted-multichannel-distribution-l2c** — 自社ホスト型マルチチャネル配信基盤（listmonk+Postiz+n8n）。メール＋SNSをn8nでオーケストレーションし外部SaaS（Mailchimp+Buffer）を自社VPSで代替。n8nアップセルの配信代行商材。【昇格条件】自社VPSにデプロイしn8nで生成→両チャネル配信→イベント回収を1本動作、または顧客案件1件。【注記】listmonk(AGPL)/Postiz(要確認)のライセンスを商品化前に解消必須。
- **company-profile-matching-engine-l2c** — 企業プロフィール・マッチングエンジン（EDINET DB×エージェント）。日本上場約3,800社プロフィールをembedding化＋LLM再ランク＋5軸スコアリング。成熟OSS稀少な領域をEDINET DB（独自データ資産）で自作・差別化。【昇格条件】EDINET DBプロフィールをembedding化し類似企業マッチング＋理由生成を1クエリ動作、またはマッチングPDFレポート1件。【参考OSS未投入】b2b-sdr-agent-template/openfang/recsys-agent。
- **document-to-sns-image-pipeline-l2c** — 文書→SNS画像→配信パイプライン（ppt-master+asset-sheet-extractor+Postiz）。文書1本からデザイン済みSNS画像を生成し28媒体配信。note発信のSNS展開・顧客コンテンツマーケ自動化。【昇格条件】文書からppt-masterでSNS画像生成しPostizで1媒体配信、またはnote記事1本でパイプライン通し。


---

## 2026-06-13: paperclip-l3 — L3投入

- **対象:** https://github.com/paperclipai/paperclip
- **判断:** L3投入(paperclip-l3)
- **根拠:** エージェント組織管理の制御プレーン(67.4k★、MIT、TS)。フレームワーク層(CrewAI/openswarm等)と異なるオーケストレーション層で既存ナレッジと差別化明確。OpenClawをファーストクラス統合対象とし、承認ゲート+予算ハードストップ+heartbeat委譲はL0-009/L0-002/L0-005の実装例。エージェント開発アップセル最終段の運用基盤商材候補
- **注記:** record_decision初回実行(C-2試運転)。Hermes連携論点はpaperclip-l3本文に記載済み
- **関連:** agentic-os-design-pattern-l2c / openswarm-vrsen-l3 / rowboat-l3 / goose-l3 / durable-execution-hitl-approval-l2 / L0-009 / L0-002
- **再検討条件:**
  1. OpenClawプロジェクトで複数エージェント運用を開始する時
  2. エージェント開発アップセルで運用基盤の商材設計に着手する時
  3. Hermes Agent等の常駐型エージェントとの連携検証時(スケジューラ一元化・責任境界の設計が前提)

---

## 2026-06-13: hermes-agent-l3 — L3投入

- **対象:** https://github.com/NousResearch/hermes-agent
- **判断:** L3投入(hermes-agent-l3)
- **根拠:** Nous Researchの常駐型自己改善エージェント(v0.14.0、MIT)。OpenClaw直接競合かつ公式移行パス(hermes claw migrate)を持ち、OpenClawプロジェクトの技術選定判断材料として参照価値が高い。トランスポート抽象化(ProviderTransport ABC)・マルチプラットフォームゲートウェイ・永続キュレーション型メモリ・スキル自動生成/自己改善ループはL3「作り方を知る」の典型。agentskills.io標準互換はスキル/MCPプラットフォーム事業の標準動向把握に直結。重複チェック(naive 2クエリ)済み: 単独エントリなし、paperclip-l3内の言及はcross-refとして処理。
- **注記:** 姉妹リポジトリ hermes-agent-self-evolution(DSPy+GEPA、ICLR 2026 Oral)は次の評価候補キューに積む(Yusuke委任によるアシスタント判断、今回未投入)。本件はrecord_decision新フロー(C-2)のコネクタ再接続後初の通し検証を兼ねる。
- **関連:** paperclip-l3(多層委譲構成でHermes言及、cross-ref)、skill-design-patterns-l2、agentic-os-design-pattern-l2c、open-interpreter-l3
- **再検討条件:**
  1. OpenClawからの移行を実際に検討するプロジェクトが発生した時(hermes claw migrateの実地検証)
  2. skill-verifier/客観スコアリング構想の実装に着手し自己改善ループの先行事例調査が必要になった時(self-evolution別件評価とセット)
  3. クライアント案件でメッセージング統合常駐エージェントの構築依頼が来た時

---

## 2026-06-14: ai-sales-team-claude — 保留

- **対象:** https://github.com/zubair-trabzada/ai-sales-team-claude
- **判断:** 保留(ai-sales-team-claude)
- **根拠:** 業種特化型Claude Codeスキルパック（営業支援）。orchestrator SKILL + 13サブスキル + 5並列subagent + Pythonスクリプト + テンプレート + 加重合成スコア(0-100) + client-ready PDF + ワンコマンド配布という共通アーキテクチャを持つ。BANT+MEDDICの定量スコアリングとクロススキル連携（prospect→outreach/prep/proposalのデータ受け渡し）が明文化されており、4件中で最も成熟（717★/256fork）。Yusukeのアップセルモデル（n8n→Claude Code→アプリ→エージェント）のClaude Code層の商品テンプレートに直結するため、汎用部品在庫としてのL3即投入ではなく、実案件で営業支援パックを組む際に self検証を経てL3/L2c化する想定で保留。
- **注記:** 作者zubair-trabzada(AI Workshop)。スキルパック4件は同一アーキテクチャ。スコアリング方法論・クロススキル連携図はREADMEに明示。LLM分析のみで外部API非依存。
- **関連:** ai-marketing-claude（同一作者・同系統で保留）, dataforseo-claude/ai-legal-claude（同系統で見送り）, wshobson-agents-l3, claude-agent-sdk-python-l3
- **再検討条件:**
  1. 営業支援系の実案件（リード獲得・商談支援の自動化）を受注し、Claude Codeスキルパックとして構築する時
  2. combination-architectで「業種特化×並列subagent×PDF納品」の縦型商品を企画する時
  3. 4件共通の構成パターンをL2c「業種特化Claude Codeスキルパック構成パターン」として抽出する判断をする時

---

## 2026-06-14: ai-marketing-claude — 保留

- **対象:** https://github.com/zubair-trabzada/ai-marketing-claude
- **判断:** 保留(ai-marketing-claude)
- **根拠:** 業種特化型Claude Codeスキルパック（マーケティング支援）。ai-sales-teamと同一アーキテクチャ（orchestrator + 14サブスキル + 5並列subagent + Pythonスクリプト + テンプレート + 加重合成スコア + PDF納品 + ワンコマンド配布）。Webサイト・LP・コピー・広告領域を扱い、YusukeのWebサイト/Webアプリ開発領域と重なる。スコアリング方法論が6次元加重で明文化されている点が設計リファレンスとして価値が高い。汎用部品在庫としてのL3即投入ではなく、実案件でマーケ支援パックを組む際にself検証を経てL3/L2c化する想定で保留。
- **注記:** 作者zubair-trabzada(AI Workshop)。6次元加重スコア（Content25/Conversion20/SEO20/Competitive15/Brand10/Growth10）が表で明文化。email系列・提案書・コンテンツカレンダー等のテンプレート資産が厚い。LLM分析のみで外部API非依存。697★/286fork。
- **関連:** ai-sales-team-claude（同一作者・同系統で保留）, dataforseo-claude/ai-legal-claude（同系統で見送り）, postiz-l3, wshobson-agents-l3
- **再検討条件:**
  1. マーケティング/LP/コンテンツ支援系の実案件をClaude Codeスキルパックとして構築する時
  2. combination-architectで「Webサイト監査×並列subagent×PDF納品」の縦型商品を企画する時
  3. 4件共通の構成パターンをL2c「業種特化Claude Codeスキルパック構成パターン」として抽出する判断をする時

---

## 2026-06-14: dataforseo-claude — 見送り

- **対象:** https://github.com/zubair-trabzada/dataforseo-claude
- **判断:** 見送り(dataforseo-claude)
- **根拠:** 業種特化型Claude Codeスキルパック（SEO監査）。アーキテクチャは同系統だが、唯一外部有料API（DataForSEO）依存で、APIキー・課金が前提。手本としての参照価値（外部有料APIをスキルに統合し、LLM分析でなくreal dataを返すパターンの実例）は認めるが、汎用部品在庫としてのL3には不適。Star少・スポンサー連携色が強く、実案件で組む蓋然性も保留2件より低い。商品設計の対比素材（API依存型 vs LLM分析型）として外部参照に留め、現時点では投入しない。
- **注記:** 作者zubair-trabzada(AI Workshop)。DataForSEOとのスポンサー連携で構築。13スキル+5subagent。他3件と異なり外部有料API（DataForSEO、従量課金 ~$0.10-0.30/audit）に依存する「real data型」。2★/0fork、6 commitsと新しくコミュニティ実績は薄い。
- **関連:** ai-sales-team-claude/ai-marketing-claude（同一作者・同系統で保留）, ai-legal-claude（同系統で見送り）
- **再検討条件:**
  1. SEO/検索順位データを扱う実案件で、外部SEO APIをClaude Codeスキルに統合する必要が生じた時
  2. 「外部有料APIをスキルパックに統合する」パターンをL2c化する判断をする時
  3. DataForSEO以外も含めたSEO API統合の比較検討が実案件で必要になった時

---

## 2026-06-14: ai-legal-claude — 見送り

- **対象:** https://github.com/zubair-trabzada/ai-legal-claude
- **判断:** 見送り(ai-legal-claude)
- **根拠:** 業種特化型Claude Codeスキルパック（法務支援）。アーキテクチャは同系統だが、契約レビュー・法的判断の体裁を持つ出力は日本の弁護士法・士業規制（非弁行為）と直接抵触しうる領域で、そのまま商品化しにくい。ディスクレーマ設計・リスク領域での出力の作り方の素材としては参照価値があるが、汎用部品在庫としてのL3には不適。規制論点を含むため、商品設計の参照素材（リスク領域での出力設計事例）として外部参照に留め、現時点では投入しない。
- **注記:** 作者zubair-trabzada(AI Workshop)。契約レビュー/リスク分析/NDA生成/コンプラ監査。13スキル+5subagent+加重Contract Safety Score。READMEに「法的助言ではない」ディスクレーマ明記。5★/4fork、2 commits、claudeがcontributor。
- **関連:** ai-sales-team-claude/ai-marketing-claude（同一作者・同系統で保留）, dataforseo-claude（同系統で見送り）
- **再検討条件:**
  1. 法務/契約関連の実案件で、規制を踏まえた出力設計（ディスクレーマ・免責・士業連携）を検討する必要が生じた時
  2. 日本の非弁規制を踏まえたうえで契約レビュー補助ツールの商品化可否を本格検討する時
  3. リスク領域（法務・医療・金融助言等）での出力設計パターンをL0/L2c化する判断をする時

---

## 2026-06-15: agno — L3投入

- **対象:** https://github.com/agno-agi/agno
- **判断:** L3投入(agno)
- **根拠:** エージェントプラットフォームの構築・運用・管理を行うPython SDK。単体のエージェント構築フレームワークではなく、プロダクション運用基盤（control plane）を含む点が独自。任意フレームワークで構築→tracing/scheduling/RBAC付きサービス化→単一control planeで管理という3軸構造。既存のエージェント在庫と直接の重複ポジションがなく、「プロダクション運用層を持つPython製エージェントSDK」という空きを埋める。アップセルモデル最終段（エージェント開発）の自前プラットフォーム基盤候補であり、かつL0-PRODUCT-CONSTRAINTS.mdの複数制約の参照実装になる: JWTベースRBAC/マルチテナント分離→憲章Article6、Human approvalループ→L0-002/L0-009、Observability/監査ログ→L0-010、Context Providers(MCP対応)→LightRAG MCPのcontext source組み込み。参照価値が突出して高く、安定性も十分なためL3投入。
- **注記:** file_name: agno-l3_lightrag.txt（3079 bytes, upload成功・background処理中）。Apache-2.0、Python 99.7%、40.4k★/5.4k fork、5642 commits、192 releases（最新v2.6.9）。重複チェック: naive 2クエリ実施、Agno自体の既存なし（類似はCrewAI/Agent Zero/OpenSwarm/Vercel AI SDK/Paperclip等だがポジション重複なし）。
- **関連:** crewai-l3, agent-zero-l3, openswarm-vrsen-l3, vercel-ai-sdk-l3, paperclip-l3, claude-agent-sdk-python-l3, agentic-os-design-pattern-l2c
- **再検討条件:**
  1. エージェント開発の実案件で自前運用プラットフォーム基盤を選定する時（Agnoを第一候補として技術検証）
  2. Human approval/RBAC/監査ログの実装をL0-002/L0-009/L0-010の実装リファレンスとして参照する時
  3. LightRAG MCPをエージェントのcontext sourceとして組み込む構成を設計する時
  4. メジャーバージョン更新で破壊的変更や機能追加があった時（最終確認日2026-06-16の鮮度更新）

---

## 2026-06-15: SurfSense — L3投入

- **対象:** https://github.com/MODSetter/SurfSense
- **判断:** L3投入(SurfSense)
- **根拠:** チーム向けOSS NotebookLM代替（データ無制限・self-host・プライバシー重視）。27+コネクタ、100+LLM/6000+embedding（vLLM/Ollama対応）、Hybrid Search（セマンティック+全文+階層インデックス+RRF）、LangChain Deep Agentsベースのagentic構成、引用付きレポート多形式出力、スケジュール/イベントトリガー自動化+コネクタwrite-back、RBAC付きリアルタイム協働を一体化。Yusukeが自作中のLightRAGナレッジ管理と同ドメインの「完成した実装リファレンス」であり、方向性は異なる（汎用NotebookLM代替 vs 開発ナレッジ外部脳+MCP）ため置換対象ではなく設計参照元として価値が高い。具体的参照点: Hybrid Search→LightRAG検索最適化の比較対象、コネクタ+write-back+自動化→アップセル「アプリ層」完成形の手本、RBAC+マルチテナント→L0-PRODUCT-CONSTRAINTS Article6参照実装、Deliverable Studio→ナレッジ成果物生成の商品機能手本。既存在庫に同種なし・コアドメイン直撃のためL3投入。ただしv0.0.26・本番未対応のため注意タグ付き（設計参照に留め本番採用は時期尚早）。
- **注記:** file_name: surfsense-l3_lightrag.txt（3375 bytes, upload成功・background処理中）。Apache-2.0、Python66.7%/TS30.5%、14.4k★/1.4k fork、6232 commits。★v0.0.26でREADME自身が「プロダクション未対応」明記＝注意タグ付きで投入。重複チェック: naive 2クエリ実施、SurfSense自体の既存なし（RAG在庫lightrag/rag-patterns等はあるが統合NotebookLM代替アプリは未在庫）。
- **関連:** lightrag-framework-l3, rag-application-design-patterns-l2, rag-pipeline-patterns-l2, rag-retrieval-quality-l2c, agno-l3, supabase-l3, langgraph-l3, deeptutor-l3
- **再検討条件:**
  1. LightRAGの検索品質改善（L2比率・検索精度）でHybrid Search/階層インデックス/RRFの実装を参照する時
  2. アップセル「アプリ層」でコネクタ統合・成果物生成・自動化を持つナレッジアプリを設計する時
  3. SurfSenseが安定版（1.0系）に到達し本番採用可否を再検討する時（現v0.0.26・本番未対応）
  4. LangChain Deep Agentsの実運用パターンを参照する時
  5. 最終確認日2026-06-16から時間が経ち高速開発で構成が変わった可能性がある時（鮮度更新）

---

## 2026-06-15: Novu — L3投入

- **対象:** https://github.com/novuhq/novu
- **判断:** L3投入(Novu)
- **根拠:** オープンソースの通知インフラ。In-App/Inbox・Email・SMS・Push・Chatのマルチチャネル配信を単一APIに統合し、埋め込み可能な<Inbox/>コンポーネント、Notification Workflow Engine、Digest Engine、ノーコードメールエディタ、購読者設定コンポーネントを提供。Email19/SMS37/Push8/Chat12プロバイダ対応。既存在庫に通知インフラ層がなく（Resendはメール単体でNovuに内包される関係）、アップセル「アプリ層/Webアプリ開発」で通知機能を一括搭載する標準部品として参照価値が高い。認証=Clerk、メール=Resendと並ぶ「通知=Novu」の位置。埋め込みInboxでSaaS型アプリに即通知センターを付与でき案件工数を削減、n8n/Inngestと組み合わせてイベント駆動マルチチャネル配信が組める、エージェント成果物のラストワンマイル配信部品にもなる。39k★・MIT(コア)・成熟度十分のためL3投入。ただしOpen Coreのライセンス境界（EE範囲の商用利用）の注意タグ付き。
- **注記:** file_name: novu-l3_lightrag.txt（2503 bytes, upload成功・background処理中）。TypeScript97%、39k★/4.3k fork、21852 commits、117 releases。★Open Core（コアMIT / enterprise・ee配下はEEライセンス）＝ライセンス境界の注意タグ付き。重複チェック: naive 2クエリ実施、Novu自体の既存なし（通知系在庫はResend単体/Inngestのみ、マルチチャネル通知インフラは未在庫。ResendはNovuのEmailプロバイダの1つに内包される関係）。
- **関連:** resend-react-email-l3, inngest-l3, nextjs-l3, shadcn-ui-l3, supabase-l3, agno-l3, surfsense-l3
- **再検討条件:**
  1. Webアプリ/SaaS案件で通知センター・マルチチャネル通知を実装する時（Novuを標準部品として第一候補に）
  2. n8n/Inngestのイベント駆動と通知配信を連携させる構成を設計する時
  3. エージェント成果物をユーザーへ通知配信するラストワンマイルを設計する時
  4. self-hostで商用利用する際にMIT範囲/EE範囲のライセンス境界を確認する必要が生じた時
  5. 最終確認日2026-06-16から時間が経ちプロバイダ・SDK対応（Vue/Angular/RN等）が変わった時（鮮度更新）

---

## 2026-06-15: jellyfin — 見送り

- **対象:** https://github.com/jellyfin/jellyfin
- **判断:** 見送り(jellyfin)
- **根拠:** フリーソフトウェアのメディアサーバー（Plex/Emby代替、Emby 3.5.2を.NETへ移植）。映画・音楽・写真を専用サーバーから各デバイスへ配信する。極めて成熟・大規模なOSSだが、Yusukeの開発領域（Website/Webアプリ/AIエージェント/n8nワークフロー）およびLightRAGの「ナレッジ活用エージェント」構想のいずれにも該当しないドメイン外。スタックもC#/.NET中心でYusukeのPython/TypeScript中心スタックと外れる。トランスコード観点は既存のffmpeg-l3でカバー済みで補完性もない。ナレッジ投入境界v3（汎用スキル・パターンのみ／気になる技術スタックの部品在庫）に照らし、L3投入はL3純度（Yusukeスタックの部品在庫という性質）を薄めるため非推奨。ドメイン外・スタック外として見送り記録。
- **注記:** C# 99.6%、GPL-2.0、51.8k★/4.8k fork、28933 commits、105 releases（最新v10.11.9 / 2026-05）。.NET 10 SDK + ffmpeg前提。重複チェック: naive 2クエリ実施、Jellyfin自体の既存なし。トランスコード観点は既存のffmpeg-l3でカバー済み。
- **関連:** ffmpeg-l3, docmost-l3, cal-diy-l3, odysseus-l3
- **再検討条件:**
  1. 自宅またはVPSでメディアサーバー（動画・音楽配信）をself-host運用する個人案件・実需が具体化した時
  2. C#/.NETスタックの大規模プラグインアーキテクチャを設計参照したい具体ニーズが出た時
  3. メディアストリーミング/配信領域がYusukeの開発領域・商品ドメインに加わった時

---

## 2026-06-15: ponytail — L3投入

- **対象:** https://github.com/DietrichGebert/ponytail
- **判断:** L3投入(ponytail)
- **根拠:** AIコーディングエージェントの過剰実装を抑制するルールセット＋スキルパック（最良のコードは書かなかったコード）。怠惰の梯子（YAGNI→標準ライブラリ→ネイティブ機能→既存依存→1行→最小実装）でコード生成前に最初に成り立つ段で止める。「怠惰だが手抜きではない」（trust境界バリデーション/データ損失対応/セキュリティ/アクセシビリティは削らない）、取った近道はponytail:コメントで明示。13エージェント対応（Claude Code/Codex/Copilot/pi/OpenCode/Gemini/Antigravityのプラグイン型 + Cursor/Windsurf/Cline/Aider/Kiroのルールファイル型）。既存在庫に過剰実装抑制・YAGNI強制のスキルパックがなく重複なし。Yusukeのコア活動（SKILL開発/skill-verifier/combination-architect）とL0原理に直結: promptfoo定量ベンチはskill-verifier構想の先行事例（hermes-agentと同枠）、怠惰の梯子はL0-008完成度の段階や判断構造化の設計信念のスキル実装例、縦型スキルパックに過剰実装抑制の制御層を噛ませる手本、13エージェント移植の実装リファレンス。MIT・13.6k★でL3投入。ただしベンチ数値は自己申告のため注意タグ付き。
- **注記:** file_name: ponytail-l3_lightrag.txt（3108 bytes, upload成功・background処理中）。MIT、JS91%/Python8%、13.6k★/553 fork、62 commits、8 releases（最新v4.6.0 / 2026-06-15）。★ベンチ数値80-94%減等は作者自己申告（median of 10 runs、promptfoo再現手順は公開）＝注意タグ付き。重複チェック: naive 2クエリ実施、ponytail/caveman自体の既存なし。READMEが比較対象に挙げるJuliusBrussee/cavemanは同系統で別途評価キュー追加。
- **関連:** skill-design-patterns-l2, multi-tool-skills-sharing-l2c, codex-plugin-cc-l3, awesome-agent-skills-l3, hermes-agent-l3, openspec-spec-driven-dev-l3
- **再検討条件:**
  1. skill-verifierの客観スコアリング設計でpromptfooベンチ手法を参照する時
  2. オリジナルSKILL開発で過剰実装抑制・YAGNI強制の制御を組み込む時
  3. combination-architectで縦型スキルパックに「過剰実装抑制層」を設計する時
  4. マルチエージェント移植（プラグイン型/ルールファイル型2系統）の実装を参照する時
  5. ベンチマーク数値の第三者検証や自前再現を行う必要が生じた時（現状は作者自己申告）
  6. 比較対象cavemanの評価結果が出てponytailとの優劣・使い分けを整理する時

---

## 2026-06-15: caveman — L3投入

- **対象:** https://github.com/JuliusBrussee/caveman
- **判断:** L3投入(caveman)
- **根拠:** AIエージェント出力をトークン圧縮するClaude Code等30+対応スキル/プラグイン（原始人話法で出力トークン約65%削減・技術的正確性は保持）。ponytailと同じ「トークン削減」だが作用点が補完的: ponytailは書くコード量を減らす（YAGNI）、cavemanは話す出力トークンを減らす（電文体）。併用可能で削減レイヤーが異なる。特にYusuke文脈との接続が強い: (1)caveman-shrink（MCPミドルウェア）はLightRAG MCPに直接適用可能で、現在のブランチfeature/compression-middlewareの領域に直結する参照実装、(2)caveman-compressはRESUME.md/プロジェクトファイル圧縮に転用可能、(3)既存llm-token-reduction-proxy系パターンの実装リファレンス、(4)実APIトークン計測＋誠実な比較対象（"Answer concisely."と比較）＋再現スクリプト公開でskill-verifier構想の先行事例。69.4k★・MITでL3投入。出力トークンのみ削減（thinking不変）・電文体は顧客納品向けでない点を注意タグで明記。
- **注記:** file_name: caveman-l3_lightrag.txt（3564 bytes, upload成功・background処理中）。MIT、JS63%/Python28%、69.4k★/3.9k fork、185 commits、14 releases（最新v1.8.2 / 2026-05-12）。ponytail評価時のnaive 2クエリでcaveman自体の既存なし確認済み。ponytailと同時期に評価キュー追加→L3投入。エコシステム他4ツール（caveman-code/cavemem/cavekit/cavegemma）は別途評価候補。
- **関連:** ponytail-l3, llm-token-reduction-proxy-l2c, codex-plugin-cc-l3, multi-tool-skills-sharing-l2c, awesome-agent-skills-l3, hermes-agent-l3
- **再検討条件:**
  1. LightRAG MCPのトークンコスト削減でcaveman-shrink（MCP記述圧縮ミドルウェア）の適用を検討する時
  2. ブランチfeature/compression-middlewareの実装でMCP圧縮の参照実装が必要な時
  3. RESUME.md/KNOWLEDGE-INDEX等のメモリ・ドキュメント圧縮でcaveman-compress手法を参照する時
  4. skill-verifierの客観スコアリング設計で実APIトークン計測ベンチ手法を参照する時
  5. エコシステム他ツール（caveman-code/cavemem/cavekit/cavegemma）の評価可否を判断する時
  6. ponytailとの併用パターンをL2c化する判断をする時

---

## 2026-06-15: Claude for Small Business — L3投入

- **対象:** https://claude.com/plugins/small-business
- **判断:** L3投入(Claude for Small Business)
- **根拠:** Anthropic公式の小規模事業者向けプラグイン（Claude Cowork）。新プランではなくPro/Max/Team契約にトグル追加するスキル+コネクタの束。15ワークフロー+15スキル（/plan-payroll, /close-month, /run-campaign, /monday-brief等、下に cash-flow forecasting/invoice chasing/contract review/margin analysis等が自動発動）。コネクタはQuickBooks/PayPal/HubSpot推奨+Canva/DocuSign/Gmail/Outlook/Slack/Stripe/Square、未接続時はgraceful degradation。money/customerに触れる操作は人間承認。Yusukeのアップセルモデル「アプリ層商品」のAnthropic公式による基準点（リファレンス実装かつ競合）。「職種特化スキルパック+コネクタ+自然言語ルーター+人間承認」構造は構想中の縦型商品そのもので差別化検討材料。前回zubator系（sales/marketing/legal）保留・見送り判断の裏付け（公式が同領域カバー）。人間承認設計はL0-002/L0-009の商用実装例、graceful degradationは堅牢な商品設計の手本、常駐自動化が別レイヤー必要な点はn8n資産の差別化余地。公式・基準点としての参照価値が高くL3投入。
- **注記:** file_name: claude-for-small-business-l3_lightrag.txt（3507 bytes, upload成功・background処理中）。Anthropic公式（Anthropic Verified）、2026-05-13発表。Claude Coworkプラグイン（marketplace: anthropics/knowledge-work-plugins）。GitHubリポジトリではなく公式プロダクトのため出典は公式ページ（claude.com/plugins/small-business, anthropic.com/news, claude.com/solutions/small-business）。web_search+公式ページweb_fetchで一次確認。重複チェック: naive 2クエリ実施、自体の既存なし。
- **関連:** anthropic-claude-code-l3, skill-product-self-knowledge-l3, awesome-agent-skills-l3, multi-tool-skills-sharing-l2c, domain-skillpack-productized-service-l2c, ai-sales-team-claude, ai-marketing-claude
- **再検討条件:**
  1. アップセル「アプリ層」で職種/業種特化スキルパック商品を企画する時（公式構造を基準点に差別化を設計）
  2. 人間承認フロー（money/customer操作）の商用実装をL0-002/L0-009の参照として設計する時
  3. 日本市場・特定業種向けにClaude for Small Business相当を組む際の差別化（n8n常駐自動化との組み合わせ等）を検討する時
  4. 公式プラグインのスキル/コマンド構成・コネクタ・料金が更新された時（最終確認日2026-06-16の鮮度更新）
  5. 日本での提供状況・日本語対応・対応会計ソフトを確認する必要が生じた時

---

## 2026-06-15: AstrBot — L3投入

- **対象:** https://github.com/AstrBotDevs/AstrBot
- **判断:** L3投入(AstrBot)
- **根拠:** IMプラットフォーム統合型のオールインワン・エージェントチャットボット基盤（"openclaw alternative"公称）。QQ/WeChat/Feishu/DingTalk/Telegram/Slack/Discord/LINE等多数のIMに対応、マルチLLM（Anthropic含む）、MCP/Skills/ナレッジベース/ペルソナ/自動コンテキスト圧縮、Agent Sandbox（隔離実行）、1000+プラグインのマーケットプレイス、豊富なデプロイ手段。既存在庫にIM常駐型エージェント基盤がなく独自ポジション。Yusuke文脈との接続が複数: (1)OpenClaw代替公称でopenclawのIMフロントエンド比較対象、(2)LINE対応が日本の小規模事業者向けアップセルの差別化手段（米国SaaS中心のClaude for Small Businessに対する日本市場の具体策）、(3)Agent Sandboxはminiclaw-sandbox-pattern-l2cの実装事例、(4)1000+プラグイン+マーケットプレイスはスキルパック配布モデルの手本、(5)MCP対応でLightRAG MCPをIMボットに組み込み可能。33.7k★・221リリースで成熟しL3投入。ただしAGPL-3.0+EULAのライセンス影響は商品化時に要精査の注意タグ付き。
- **注記:** file_name: astrbot-l3_lightrag.txt（2899 bytes, upload成功・background処理中）。Python70%/Vue24%、33.7k★/2.3k fork、4753 commits、221 releases（最新v4.25.2 / 2026-05-30）、319 contributors。★AGPL-3.0 + EULA.md＝ライセンス注意タグ必須。重複チェック: naive 2クエリ実施、AstrBot自体の既存なし（IM常駐エージェント基盤は未在庫）。
- **関連:** agent-zero-l3, livekit-agents-l3, flowise-l3, miniclaw-sandbox-pattern-l2c, multi-tool-skills-sharing-l2c, claude-for-small-business-l3, caveman-l3
- **再検討条件:**
  1. 日本の小規模事業者向けにLINE常駐AIボット/カスタマーサービスを構築する案件が出た時（AstrBotを第一候補に）
  2. openclawのIMフロントエンド層を設計・比較する時
  3. AGPL-3.0+EULAのライセンス影響を商用・受託組み込みの観点で精査する必要が生じた時
  4. LightRAG MCPをIMボットのツールとして組み込む構成を設計する時
  5. スキルパック商品の配布モデル（マーケットプレイス型）をcombination-architectで検討する時
  6. Agent Sandboxの実装をminiclaw-sandbox-pattern-l2cの参照事例として見る時

---

## 2026-06-15: Hoppscotch — L3投入

- **対象:** https://github.com/hoppscotch/hoppscotch
- **判断:** L3投入(Hoppscotch)
- **根拠:** オープンソースのAPI開発エコシステム（Postman/Insomnia代替）。Web/Desktop/CLI、オフライン/オンプレ/クラウド対応。REST/WebSocket/SSE/Socket.IO/MQTT/GraphQL、OAuth2.0/OIDC/PKCE認証、Pre/Post-Requestスクリプト（JS）、コレクション/環境、チーム/RBAC、CLI（CI連携）、self-host。Yusukeの開発領域「Webアプリ（認証/DB/API）」の標準的な開発・テストツールで、商品の手本ではなく開発を支える実務ツールの部品在庫。LightRAG MCP（port9622）やn8n webhookのエンドポイント動作確認、Hostinger VPSへのself-host、Post-Request TestsでのAPI監視/E2E転用、CLIでn8n/GitHub Actions連携、OAuth/OIDC認証フロー検証（Clerk/Supabase開発のデバッグ）に有用。既存在庫にAPI開発クライアントがなくYusukeスタックの部品在庫として妥当、79.4k★・MIT・成熟のためL3投入。
- **注記:** file_name: hoppscotch-l3_lightrag.txt（2640 bytes, upload成功・background処理中）。TypeScript68%/Vue23%/Rust4%、MIT、79.4k★/5.9k fork、6134 commits、104 releases（最新2026.5.0 / 2026-05-28）。一部SSO等はEnterprise edition feature。重複チェック: naive 2クエリ実施、Hoppscotch自体の既存なし（API開発クライアント未在庫）。
- **関連:** composio-l3, mcp-servers-l3, supabase-l3, nextjs-l3, inspect-ai-l3
- **再検討条件:**
  1. Webアプリ/API開発案件でAPIクライアント・テスト環境が必要な時（Hoppscotchを標準ツールに）
  2. LightRAG MCP/n8n webhookのエンドポイントを叩いて動作確認する時
  3. Hostinger VPSにself-hostのAPI開発環境を構築する時
  4. CLI連携でn8n/GitHub ActionsからAPIテストを自動化する時
  5. OAuth2.0/OIDC/PKCEの認証フローを検証する時（認証付きWebアプリのデバッグ）
  6. チーム機能のフル活用・商用self-hostでEnterprise edition featureの機能境界を確認する時

---

## 2026-06-15: 過剰実装抑制パイプライン (over-engineering-guard-pipeline) — L2c投入

- **対象:** https://github.com/DietrichGebert/ponytail
- **判断:** L2c投入(過剰実装抑制パイプライン (over-engineering-guard-pipeline))
- **根拠:** ponytail（L3）を実装ガードレールとして組み込んだ過剰実装抑制パイプライン（L2c候補パターン、status:unverified）。Yusukeの構想「設計時にナレッジ参照して過剰設計を防ぐ」のうち、ponytail単体で確実に届く範囲＝実装フェーズの過剰実装抑制に絞った最小構成版。3ゲート構造: ゲート1=ponytail full常駐でYAGNI梯子による最小実装、ゲート2=/ponytail-review・/ponytail-auditでdiff監査・削除リスト適用、ゲート3=/ponytail-debtでponytail:近道の負債台帳化。pattern/combinationとして成立（context/persona/research非該当）。重複チェック: naive 2クエリで同趣旨の既存L2/L2cなし確認（過剰実装抑制の在庫はponytail-l3のみ、パイプライン化は新規）。検証状態はdesigned（未実装）のためL2c。設計フェーズの過剰設計抑制（knowledge-navigator/GSD/OpenSpecを前段に置く構成）は射程外として「将来拡張」に明記し、別L2c切り出し候補とした。
- **関連:** ponytail-l3, skill-design-patterns-l2, caveman-l3, gsd-spec-driven-l3, openspec-spec-driven-dev-l3
- **再検討条件:**
  1. 実案件でAIエージェントにコードを書かせ、このパイプラインを通した時（ponytail導入前後のコード量・不要実装の減少、/ponytail-reviewの指摘妥当性、/ponytail-debt台帳の有効性を確認しverified:selfならL2昇格）
  2. 設計ゲート（knowledge-navigator/GSD/OpenSpecを前段に置く拡張）を実装して有効性を確認する時（別L2c「最小設計パイプライン」として切り出し判断）
  3. ponytailのコマンド・モード構成が更新されパイプライン手順の見直しが必要な時
  4. caveman（出力圧縮）との併用パターンを設計する時

---

## 2026-06-17: qmd (Query Markup Documents) — L3投入

- **対象:** https://github.com/tobi/qmd
- **判断:** L3投入(qmd (Query Markup Documents))
- **根拠:** 完全ローカルで動くCLIハイブリッド検索エンジン。BM25全文+ベクトル意味検索+LLMリランクをnode-llama-cpp+GGUFでローカル実行。3モード(search/vsearch/query)、クエリ拡張(fine-tuned 1.7B、元クエリ×2重み)、RRF融合(k=60)+トップランクボーナス+位置考慮ブレンド(rank1-3=75%retrieval/rank11+=60%reranker)、スマートチャンキング(markdown境界スコアリング)、context機能、MCPサーバー(stdio+HTTP transport)、SDK利用可。Yusukeの既存タスク「LightRAG検索品質改善」に最も直接効く実装リファレンス: (1)位置考慮ブレンド/RRF重み付け/トップランクボーナスはrag-retrieval-quality-l2c・rag-pipeline-patterns-l2の具体実装例で検索キャップ調整とは別軸のretrieval品質改善ヒント、(2)Qwen3-Embedding-0.6B推奨のCJK知見は日本語ナレッジ検索の埋め込みモデル選定に直接適用可能、(3)スマートチャンキングは*_lightrag.txtのチャンク設計参考、(4)ローカルGGUF完結はOpenRouter依存(コスト・キーローテーション宿題)削減の参考、(5)context機能はKNOWLEDGE-INDEX手動エリア設計に通じる。16.5k★・MIT・Shopify CEO作で信頼性高くL3投入。LightRAGの代替ではなく検索手法の参照元（グラフ構造は持たない点を注意明記）。
- **注記:** file_name: qmd-l3_lightrag.txt（4184 bytes, upload成功・background処理中）。作者tobi=Tobias Lütke（Shopify CEO）。MIT、TypeScript81%/Python17%、16.5k★/991 fork、364 commits、9 releases（最新v2.0.1 / 2026-03-11）。重複チェック: naive 2クエリ実施、qmd自体の既存なし。ハイブリッド検索手法はrag-retrieval-quality-l2c/rag-pipeline-patterns-l2と重なる領域で具体実装例として補完関係。
- **関連:** rag-retrieval-quality-l2c, rag-pipeline-patterns-l2, lightrag-framework-l3, rag-anything-l3, microsoft-graphrag-l3, qdrant-l3, surfsense-l3, caveman-l3
- **再検討条件:**
  1. LightRAGの検索品質改善（retrieval精度・L2比率とは別軸）で位置考慮ブレンド/RRF重み付け/トップランクボーナスの融合戦略を参照する時
  2. 日本語ナレッジ検索の埋め込みモデル選定（Qwen3-Embedding等への切替）を検討する時
  3. *_lightrag.txt投入ドキュメントのチャンク設計を見直す時（スマートチャンキング参考）
  4. OpenRouter依存を減らしリランク/埋め込み/クエリ拡張をローカルGGUF化する構成を検討する時
  5. KNOWLEDGE-INDEX手動エリアやcontext付与の設計をする時（qmd context機能の発想）
  6. qmdをVPSに実際に立ててLightRAGと検索品質を比較検証する時（リソース要件確認のうえ）

---

## 2026-06-19: Chroma — L3投入

- **対象:** https://github.com/chroma-core/chroma
- **判断:** L3投入(Chroma)
- **根拠:** AI向けオープンソース検索/データインフラ（ベクトルDB）。コアがRust移行済みで高速。最大の特徴はAPIのミニマルさ（実質4関数: create_collection/add/query/get）で、in-memory試作→永続化→client-serverを同一APIで地続きに移行できプロトタイピングが極めて簡単。メタデータ/全文フィルタ、Chroma Cloud（サーバーレスのベクトル/ハイブリッド/全文検索）、多言語クライアント、LangChain/LlamaIndexのデフォルト統合先。既存Qdrantとは用途が異なる軽量・プロトタイプ枠として差別化（Qdrant=高性能本番志向・詳細制御 / Chroma=開発者体験・学習コスト最小）。LightRAG本体はpgvector運用のためChromaが本番に入る余地は小さいが、アップセル「アプリ層」でのRAG試作・単発PoCを最速で立てる用途、ベクトルストア選定比較（Chroma/Qdrant/pgvector）の在庫として価値がある。28k★・Apache-2.0・デファクトの一つでL3投入。注: LightRAG検索品質改善にはqmd（融合手法・CJK・リランク）の方が直接効き、Chromaはストア選択肢であって検索手法の改善ソースではない点を明記。
- **注記:** file_name: chroma-l3_lightrag.txt（2528 bytes, upload成功・background処理中）。Apache-2.0、Rust68%/Python16%/TS7%/Go5%、28k★/2.3k fork、4378 commits、137 releases（最新1.5.9 / 2026-05-05）。重複チェック: naive 2クエリ実施、Chroma自体の既存なし。ベクトルストアはQdrant在庫済みだが用途が異なる（Qdrant=本番志向 / Chroma=軽量プロトタイプ枠）ため重複ではなく差別化して投入。
- **関連:** qdrant-l3, lightrag-framework-l3, supabase-l3, rag-pipeline-patterns-l2, rag-retrieval-quality-l2c, qmd-l3, rag-anything-l3
- **再検討条件:**
  1. 別案件・PoCで軽量にRAG/ベクトル検索を最速で試作する時（Chromaを4関数で即起動、本番化時にQdrant/pgvectorへ移行）
  2. ベクトルストアの選定比較（Chroma=試作 / Qdrant=本番 / pgvector=既存スタック統合）が必要な時
  3. アップセル「アプリ層」でRAG機能のプロトタイプを作る時
  4. Chroma CloudのマネージドサーバーレスRAGを検討する時
  5. APIや永続化フォーマットがメジャー更新された時（鮮度更新）

---

## 2026-06-21: PocketBase — L3投入

- **対象:** https://github.com/pocketbase/pocketbase
- **判断:** L3投入(PocketBase)
- **根拠:** Goで書かれた1ファイルのオープンソース・リアルタイムバックエンド。組み込みSQLite+リアルタイム購読、ファイル/ユーザー管理、管理ダッシュボードUI、REST的APIを単一実行ファイルに含む。プリビルド実行ファイルで即起動、またはGoライブラリとして業務ロジックを組み込み単一バイナリ化（JS VMプラグインでJS拡張も可）。既存Supabaseとは差別化される軽量BaaS枠（Supabase=PostgreSQL+pgvectorの本格基盤・RAG統合可 / PocketBase=SQLite組み込みの超軽量単一ファイル・小規模/PoC/エッジ向き）。Chroma↔Qdrantと同じ本格vs軽量の対構造。アップセル「アプリ層」で小さな顧客向けアプリを最速で1ファイル配布する用途、BaaS選定比較の在庫として価値あり。58.3k★・MIT・成熟でL3投入。ただし(1)v1.0前で後方互換非保証の注意タグ、(2)事務・経理・顧客統合の二層記憶テーマではベクトル検索の都合でSupabaseが主役でありPocketBaseはSQLiteゆえRAG統合が弱く主役にならない点を明記し棲み分け。
- **注記:** file_name: pocketbase-l3_lightrag.txt（2738 bytes, upload成功・background処理中）。Go69%/JS24%、58.3k★/3.4k fork、2317 commits、263 releases（最新v0.38.1 / 2026-05-15）。★v1.0.0前で完全な後方互換保証なし＝注意タグ必須。重複チェック: naive 2クエリ実施、PocketBase自体の既存なし（BaaSはSupabase在庫済みで対比対象）。
- **関連:** supabase-l3, drizzle-l3, better-auth-l3, reflex-l3, qdrant-l3, chroma-l3, twenty-crm-l3
- **再検討条件:**
  1. 小規模アプリ/PoCのバックエンドを単一ファイルで最速に立てたい時・エッジ/低リソース環境に置きたい時（PocketBaseを選択肢に）
  2. BaaS選定比較（PocketBase=超軽量 / Supabase=本格pgvector）が必要な時
  3. v1.0.0に到達し後方互換が安定した時（本番採用可否の再評価）
  4. アップセル「アプリ層」で軽量な顧客向けアプリを1ファイル配布する構成を設計する時
  5. （注: 事務・経理・顧客統合の二層記憶＝構造化+意味検索の用途はSupabase+pgvector/LightRAGが主役。PocketBaseはこの用途では選ばない）

---

## 2026-06-21: last30days-skill — L3投入

- **対象:** https://github.com/mvanhorn/last30days-skill
- **判断:** L3投入(last30days-skill)
- **根拠:** 直近30日のソーシャル世論を13プラットフォーム（Reddit/X/YouTube/TikTok/Instagram/HN/Polymarket/GitHub/Threads/Pinterest/Bluesky/Perplexity/Web）横断で並列検索しエンゲージメント重み付けで合成するAgent Skill。51以上のAgent Skillsホストに対応（Claude Code/Codex/Cursor/Copilot/Gemini CLI/Windsurf/Cline/Continue/Roo/Aider-Desk/OpenCode/goose等）。v3でpre-researchブレイン（"OpenClaw"→@steipete・r/openclaw等を事前resolve）、Best Takes（ユーモア判定第二judge）、cross-source cluster merging、single-pass比較、auto-discovered competitor、GitHub person-mode、ELI5モード、shareable HTML brief、trend monitoring（--store+watchlist+briefings）を備える成熟ツール。Yusuke文脈との接続が極めて強い: (1)アップセル「アプリ層」の受託メニュー（商談前/評判監視）に直接納品できる、(2)米国SaaS中心のClaude for Small Businessに対し日本顧客にも刺さるソーシャル横断リサーチ商品として差別化可能、(3)保留中ai-sales-team-claudeとの組み合わせで商談前リサーチ→Hermes要点抽出→Supabase記録のパイプライン、(4)--store+watchlist.pyはn8nスケジュールトリガーから回す常駐自動化素材、(5)1012テスト・実エンゲージメント計測でskill-verifier構想の先行事例（hermes-agent/ponytail/cavemanと同枠）、(6)51ホスト対応はmulti-tool-skills-sharing-l2cの上位事例（ponytail13ホスト超え）、(7)HTML brief出力はSurfSense Deliverable Studioと同方向。41.5k★・MIT・成熟でL3投入。外部API/トークン多数必要・日本語ソース限定の注意タグ付き。
- **注記:** file_name: last30days-skill-l3_lightrag.txt（4929 bytes, upload成功・background処理中）。MIT、Python98%、41.5k★/3.4k fork、623 commits、14 releases（最新v3.3.0 / 2026-05-17）、1012テスト。GitHub Trending #1取得実績。重複チェック: naive 2クエリ実施、last30days自体の既存なし。在庫deep-research-l3とソーシャル横断リサーチで部分重複あるが「直近30日特化・エンゲージメントスコアリング・13ソース・51ホスト対応・Polymarket等独自源」で明確に差別化、補完関係として投入。
- **関連:** deep-research-l3, hermes-agent-l3, ponytail-l3, caveman-l3, multi-tool-skills-sharing-l2c, claude-for-small-business-l3, ai-sales-team-claude, n8n-l3, surfsense-l3, awesome-agent-skills-l3
- **再検討条件:**
  1. アップセル「アプリ層」で商談前リサーチ/評判監視を顧客に納品する商品を設計する時（last30daysを基準点に）
  2. 保留中のai-sales-team-claudeとの組み合わせ（商談前→Hermes→Supabase）のパイプラインを実装する時
  3. n8nスケジュールトリガー+last30days watchlistで顧客向け常駐リサーチ自動化を組む時
  4. skill-verifierの客観スコアリング設計で1012テスト・エンゲージメント計測手法を参照する時
  5. HTML brief出力の成果物形式をSurfSense Deliverable Studio等と比較する時
  6. 日本向け受託でソーシャル横断リサーチを商品化する時の鍵管理・課金モデル設計時（外部API多数の運用論点）
  7. 日本語ソース対応（2ch/5ch/Yahoo知恵袋等）が拡張される時（最終確認日2026-06-16の鮮度更新）
  8. ponytail/caveman/hermes-agentとの「客観スコアリング先行事例」L2c化を検討する時

---

## 2026-06-29: GraphAnything — 保留

- **対象:** https://github.com/InternScience/GraphAnything
- **判断:** 保留(GraphAnything)
- **根拠:** 何でもナレッジグラフ化するツール（10 schema presets / 8 extractors / 9 render formats / 17 MCP tools / 19 CLI sub-commands / federation / provenance / 増分更新）。設計はLightRAG/GraphRAGの弱点（暗黙スキーマ・provenance弱い・federation不可・外部出力なし）に正面から答える。Yusukeの「GraphRAGの課題を解決する可能性」「Notion×Supabase×LightRAGアーキテクチャの前処理候補」という観点で補完価値あり。ただし(1)Star 15/1 commit/リリースなしで信頼性未確立・README機能と実装の乖離可能性、(2)LightRAGをすでに事業基盤として運用中で出来たてOSSを焦って併用する根拠が薄い、(3)単独で見るより相方（HelixDB等のgraph-vector DB）とのセットで評価すべき。HelixDB（github.com/HelixDB/helix-db、Rust製OLTP graph-vector DB、YC出身、2026-04 GA、約4k★、AGPL）が「GraphAnything=抽出/HelixDB=実行エンジン」という綺麗な補完を構成しうるが、HelixDB自体もクレジット都合で投入保留中。よってGraphAnythingも保留として記録し、HelixDB投入時に併せて再評価する。
- **注記:** 作者: InternScience。MIT、Python 100%、Star 15・Fork 1・1 commit・リリースなし（極めて新興・未検証）。中国語READMEあり。重複チェック: naive 2クエリ実施、自体の既存なし。在庫の関連グラフ系: Microsoft GraphRAG / RAG-Anything / LightRAG / graphify / Understand-Anything / CodeGraph。コード専用4件と文書グラフ系2件で、GraphAnythingは文書グラフ系の独自ポジション。
- **関連:** microsoft-graphrag-l3, rag-anything-l3, lightrag-framework-l3, graphify-l3, understand-anything-l3, codegraph-l3, claude-obsidian-l3
- **再検討条件:**
  1. HelixDB投入時に「GraphAnything=抽出 + HelixDB=実行エンジン」の補完構成を実装検証する時（最有力の再評価タイミング）
  2. GraphAnything側でcommitが増え本番運用事例が出てきた時（半年程度後の再評価）
  3. 契約書/OpenAPI/DBスキーマなど構造が明確な文書を、明示スキーマでグラフ化する必要が実案件で出た時
  4. Notion×Supabase×LightRAGアーキテクチャで議事録/契約のprovenance（evidence_span）が経理監査の観点で必要になった時
  5. 複数顧客のグラフを後でfederationしたい受託モデルに進展した時
  6. Neo4j連携・Obsidian Canvas出力が顧客成果物として求められる時

---

<!-- 以下、mainブランチから救出した記録(2026-07-07マージ時) -->

- **出典URL**: https://github.com/rtk-ai/rtk
- **出典URL**: https://github.com/LiuMengxuan04/MiniCode
- **出典URL**: https://github.com/jeecgboot/JeecgBoot
- **出典URL**: https://github.com/microsoft/agent-lightning

---

## 2026-05-22 評価分

### dzlau/stripe-supabase-saas-template = 保留

- リポジトリ: https://github.com/dzlau/stripe-supabase-saas-template
- 評価日: 2026-05-22
- 判定: 保留(L2c/L3いずれにも未投入)

#### 保留理由
1. 課金SaaSは別プロジェクトとして起動予定(Vercel + Supabase + Stripe、VPS不要)
2. 現時点で本実装に着手していないため、ナレッジ化が早すぎる
3. テンプレート全体ではなく、本実装で実際に採用したパターンだけをL2c/L3化する方が品質が上がる

#### 再評価条件
- 課金SaaS本実装着手後にL2c/L3再評価
- 採用しなかった場合は見送りに変更

### refactoringhq/tolaria = 見送り

- リポジトリ: https://github.com/refactoringhq/tolaria
- 評価日: 2026-05-22
- 判定: 見送り

#### 見送り理由
1. Mac専用(macOSプラットフォーム依存)で運用環境と不一致
2. スター数3、フォーク少、1人開発で永続性に疑義
3. 既存ナレッジ(汎用リファクタリング系)で代替可能
4. 学べる独自パターンが少ない

#### 再評価条件
- macOSベースの開発環境に移行した場合
- 同等の機能を持つクロスプラットフォームOSSが見つからない場合のみ

### Obsidian = 投入推奨(条件付き)

- 参照: Obsidianアプリ全般、関連OSSエコシステム
- 評価日: 2026-05-22
- 判定: 投入推奨(実使用1-2週間後にL3投入)

#### 投入根拠
1. Yusukeの開発スタイル(マークダウン中心)と整合性が高い
2. ナレッジ管理・ノートテイキングのデファクト
3. AIエージェント(rowboat等)とのObsidian互換vault連携が成立する
4. SKILL/プラグインのエコシステムが豊富

#### 投入条件
- Yusuke自身が1-2週間Obsidianを実使用し、運用イメージが固まってから
- 投入時は使用実感に基づくL3記述(教科書的でなく実用本位)

### kestra-l3 = L3投入済み

- リポジトリ: https://github.com/kestra-io/kestra
- 投入ファイル: kestra-l3_lightrag.txt
- 評価日: 2026-05-22
- 判定: L3投入済み

#### 投入根拠
1. n8nの主要競合(イベント駆動ワークフロー、YAML定義)
2. Yusukeのn8n事業の競合分析用部品在庫として有用
3. エンタープライズ志向の機能差分を把握

#### 再評価条件
- 顧客がKestra採用を検討した場合に詳細精査
- n8n vs Kestra比較資料が必要になった場合

### polar-l3 = L3投入済み

- リポジトリ: https://github.com/polarsource/polar
- 投入ファイル: polar-l3_lightrag.txt
- 評価日: 2026-05-22
- 判定: L3投入済み

#### 投入根拠
1. Merchant of Record型決済プラットフォーム(Stripe代替候補)
2. 海外売上における税務処理を肩代わりするモデル
3. 課金SaaSプロジェクトでの将来的選択肢

#### 再評価条件
- 海外売上の現実化(税務負担が問題化する段階)で乗換検討
- 国内売上のみの段階ではStripeを継続採用

---

## 2026-05-25 評価分

### rowboatlabs/rowboat = L3投入済み

- リポジトリ: https://github.com/rowboatlabs/rowboat
- 公式: https://www.rowboatlabs.com/
- スター数: 9.3k、フォーク: 792、コミット: 1,380
- ライセンス: Apache-2.0
- 投入ファイル: rowboat-l3_lightrag.txt (3424 bytes)
- 評価日: 2026-05-25
- 投入方法: Claude.aiから LightRAG MCP upload_document 経由
- 判定: L3投入済み

#### 投入根拠
1. 戦略の中核と直結: 「ナレッジ活用エージェント構築」というLightRAG運用の根本動機の参考実装
2. Obsidian導入計画との接続: Obsidian互換のMarkdown vaultを採用、Obsidian L3予定との横断知識
3. LightRAGとの対比知識: retrieval cold start vs persistent memory の設計思想対比
4. MCP対応: ナレッジMCPサービス構想の競合・参照例
5. OSS品質: 9.3k stars、YC出身、Apache-2.0、活発開発

#### 再評価条件
- Obsidian L3投入時(隣接知識として連携検討)
- AIエージェント設計時(persistent memory パターンの参照)

### krusemediallc/arcads-claude-code = 見送り

- リポジトリ: https://github.com/krusemediallc/arcads-claude-code
- スター数: 563、フォーク: 153
- 内容: Arcads.ai(商用AI動画広告サービス)のClaude Code用スキルパック
- 評価日: 2026-05-25
- 判定: 見送り

#### 見送り理由
1. Arcads.ai(有料商用サービス)依存で汎用性なし
2. Yusukeの開発領域(Website/Webapp/AIエージェント/n8n)と無関係
3. note.com発信活動は低優先のため広告クリエイティブ領域は射程外
4. 学べるパターン(MASTER_CONTEXT、スキルパック構造)は既存ナレッジで充足

#### 再評価条件
- Yusukeが広告クリエイティブ事業に参入する場合
- 顧客がArcads採用検討した場合

---

## 2026-05-28 評価分

### zubair-trabzada/geo-seo-claude = L3投入済み

- リポジトリ: https://github.com/zubair-trabzada/geo-seo-claude
- スター数: 7.6k、フォーク: 1.2k
- ライセンス: MIT
- 投入ファイル: geo-seo-claude-l3_lightrag.txt (3699 bytes)
- 評価日: 2026-05-28
- 投入方法: Claude.aiから LightRAG MCP upload_document 経由
- 判定: L3投入済み

#### 投入根拠
1. GEO(Generative Engine Optimization)の完結パイプライン: 13サブスキル+5並列エージェントで /geo audit 一発で監査→0-100スコア→クライアント納品PDFまで自動化
2. Webサイト/LP制作サービスへの上乗せ価値: 既存制作に「GEO監査・最適化」を付加可能
3. アップセル階段の新商材候補: n8n→Claude Code→アプリ→エージェントの間に「GEO監査サービス」を挟める。海外では月$2K〜12Kのエージェンシー価格帯
4. マルチエージェント+SKILLオーケストレーション設計の生きた教材

#### 既存ナレッジとの関係(明記)
- skill-ai-seo-l3(coreyhaines31/marketingskills、AEO/GEO/LLMO単一スキル) = コンテンツ最適化の考え方
- 本エントリ(geo-seo-claude) = 監査・納品パイプラインの実装
- skill-page-cro-l3(CRO) = 補完関係
- 3者でスコープが異なるため別エントリで併存

#### 再評価条件
- 顧客向けGEO監査サービスを商材化する段階で、本スキルをベースにL2パターン(分散分析→統合オーケストレーション)を抽出するか判断

### tinyhumansai/openhuman = L3投入済み

- リポジトリ: https://github.com/tinyhumansai/openhuman
- スター数: 28.2k、フォーク: 2.6k
- ライセンス: GPL-3.0(商用利用時は要注意。組み込みではなく設計参照用途を推奨)
- ステータス: Early Beta(v0.54.0、2026-05-19リリース)
- 投入ファイル: openhuman-l3_lightrag.txt (4331 bytes)
- 評価日: 2026-05-28
- 投入方法: Claude.aiから LightRAG MCP upload_document 経由
- 判定: L3投入済み

#### 投入根拠
1. Phase 1A compression middleware開発の直接参照素材: 内蔵TokenJuiceの圧縮設計(HTML→MD、URL短縮、dedup、サマリー化、grapheme-by-grapheme保持)が現行のscripts/middleware/compression.pyの次セッション以降の拡張方針として参照価値高い。「コスト・レイテンシ最大80%削減」主張あり
2. LightRAGナレッジ管理の比較研究: Memory Tree(≤3kトークンチャンク+スコアリング+階層サマリー+SQLite+Obsidian.md出力)はLightRAGの3層構造(L0/L1/L2/L3)と異なるアプローチ。同テーマ多重投入の整理やKNOWLEDGE-INDEX再設計の参照素材
3. エージェント市場の競合分析素材: 比較表(Claude Cowork/OpenClaw/Hermes Agent/OpenHuman)はアップセル階段の提案書作成時に流用可能
4. マネージド/ローカル併用モデル: ナレッジ商品化(LightRAGをマネージド化する場合)のアーキ参照

#### 注意点
- GPL-3.0: 商用利用時にコピーレフトの制約。自社プロダクトには設計を学んで自分で書く形を推奨
- Early Beta: 本番依存は時期尚早
- マネージド前提機能の残存: 完全オンプレ運用は現状不可

#### 再評価条件
- Phase 1A compression middleware Session 4以降の実装着手時にTokenJuice実装詳細を深掘り
- ナレッジMCPサービス商品化時にMemory Tree設計を比較研究素材として参照

---

## 2026-07-09: understand-anything-l3（既存エントリ更新） — 保留

- **対象:** https://github.com/Egonex-AI/Understand-Anything
- **判断:** 保留(understand-anything-l3（既存エントリ更新）)
- **根拠:** org移管（Lum1104→Egonex-AI）とv2.5→v2.7.3の大幅差分（/understand-knowledge、/understand-domain、diff影響分析、--language ja、17プラットフォーム対応、72.1k★）により既存L3エントリの全面更新を決定。更新版ドキュメント作成済みだが、MCP overwrite実装が旧doc削除でHTTP 404となり投入未完。あわせてoverwrite実装がDELETE APIに依存していることが判明（運用ルール「削除はpsql直接操作のみ」に抵触する実装）。
- **注記:** 更新版ドラフト全文は2026-07-09のClaude.aiセッション内に保存済み（過去チャット検索「Understand-Anything Egonex 更新」で取得可能）。旧エントリは無傷、重複未発生（総数221維持）を確認済み。
- **再検討条件:**
  1. 次回VPSターミナルセッション時: pg_dumpバックアップ→psqlで旧understand-anything doc削除→Claude.aiから新版をupload_documentで再投入
  2. 同セッションでmcp_remote.pyのoverwrite実装修正（DELETE API依存の解消）とrescan_documentsツール追加を検討

---

## 2026-07-10: mcp-agent-lastmile-l3 — L3投入

- **対象:** https://github.com/lastmile-ai/mcp-agent
- **判断:** L3投入(mcp-agent-lastmile-l3)
- **根拠:** Anthropic公式Building Effective Agentsの全パターン（Router/Orchestrator/Evaluator-Optimizer/Swarm等）をMCPネイティブ・コンポーザブルに実装した8.3k★フレームワーク。Agent-as-MCP-server（server-of-servers）がナレッジMCPサービスの商品進化経路（検索→エージェント提供）に直結。Temporal耐久実行とhuman-in-the-loop承認ゲートを標準装備。在庫のLangGraph（graph-first）と対極のcode-first思想で補完関係、MCP前提設計は在庫初。
- **注記:** 直前セッションで議論した「状態駆動スキル・ファシリテーター」構想（gstack発）の実装土台候補。Router/Intent Classifier=遷移判断、human-inputシグナル=承認ゲートに対応。ファシリテーター層をL2c化する際の使用ナレッジ筆頭。
- **再検討条件:**
  1. ナレッジMCPサービスのエージェント層実装に着手した時（server-of-servers構成の検証）
  2. 状態駆動スキル・ファシリテーターのL2c化・実装検証に着手した時
  3. Temporal Cloudの費用対効果検討が必要になった時（KVM2同居は非推奨のため）

---

## 2026-07-10: os-taxonomy (Marble Skill Taxonomy) — 見送り

- **対象:** https://github.com/withmarbleapp/os-taxonomy
- **判断:** 見送り(os-taxonomy (Marble Skill Taxonomy))
- **根拠:** 初等教育カリキュラムの構造化データセット（1,590 micro-topics / 3,221前提エッジDAG / ODbL+CC BY-SA）。教育ドメインは事業領域外でデータ自体の利用価値なし。ただし設計知見が高価値: ①ドメインをmicro-topic分解し hard/soft強度+理由付き前提エッジで結線するスキーマ（ナレッジ商品の体系化テンプレート）②assessmentPrompt（各トピックに習得確認の自然言語プロンプト付与、習熟度測定に転用可）③ODbLの「派生DB公開義務/成果物は自由」二層ライセンス（自社ナレッジDB商品のライセンス設計参照、HelixDB AGPL論点の隣）。
- **注記:** 本評価から派生アイデアあり: 「単一入口でスキルの組み合わせを解決するMCP」（エージェントが1ツールを呼ぶと、スキルナレッジ＋組み合わせグラフから適切なスキル構成を返す）。os-taxonomyのスキーマ（前提エッジ+エビデンス）はこのスキルグラフのデータ設計図として転用可能。関連在庫: mcp2cli / Composio / Agentic OS / mcp-agent / Smithery。
- **再検討条件:**
  1. AIエージェント開発ナレッジ（約120件）の顧客向け体系化・前提グラフ化に着手した時（スキーマ参照として）
  2. スキルリゾルバMCP（単一入口スキル組み合わせ解決）の設計に着手した時（スキルグラフのデータ設計図として）

---

## 2026-07-10: openmanus-foundationagents-l3 — L3投入

- **対象:** https://github.com/FoundationAgents/OpenManus
- **判断:** L3投入(openmanus-foundationagents-l3)
- **根拠:** MetaGPTチーム製の汎用オープンエージェント（56.4k★/MIT）。評価の決め手は4つのエントリポイント分離設計、特にrun_mcp_server.py=エージェント自体をMCPサーバー化する実装（単一入口executor型の実物）とplanning flow（意図→計画→逐次実行のプラン生成構造）。mcp-agent（SDK/部品）との役割分担が明確で補完関係。a2aプロトコル実装とOpenManus-RL（RLチューニング路線）も将来参照価値あり。
- **注記:** Skill Resolver MCP構想（単一入口スキル組み合わせ解決）のexecutor型参照実装として評価・投入。自分用v0はresolver型（ホスト実行）で構築し、商品版でrun_mcp_server.pyパターンを参照する二段構え。VPS常駐は非推奨（依存が太くKVM2に重い）、読解対象としての投入。
- **再検討条件:**
  1. Skill Resolver MCPの商品版（executor型）設計に着手した時（run_mcp_server.py読解）
  2. マルチエージェント商品でa2aプロトコル対応が必要になった時
  3. skill-verifier発展としてRLベースのエージェント改善を検討する時（OpenManus-RL）

---

## 2026-07-13: meetily-l3 — L3投入

- **対象:** https://github.com/Zackriya-Solutions/meetily
- **判断:** L3投入(meetily-l3)
- **根拠:** 完全ローカルAI議事録アシスタント(Tauri/Rust、Whisper.cpp + Parakeet、Ollama要約、MIT、★23.8k、v0.4.0)。顧客案件アーキテクチャ(Supabase + LightRAG + n8n + Hermes)における「会議音声 → 構造化議事録」の入力コネクタとして即戦力。LLMプロバイダ差し替え設計(Ollama/Claude/Groq/OpenRouter/OpenAI互換)が既存のOpenRouter運用と直結。プライバシー訴求(議事録がクラウドに出ない)が日本企業向け営業材料として直接使える。Community(MIT無償)/PRO/Enterpriseの3層商用モデルは、ナレッジMCPサービスの価格・機能分割の実例参照としても価値あり。制約: Tauriデスクトップアプリのため顧客側マシン前提、KVM2への常駐は非現実的。話者分離はPRO側機能でCommunity版に無い。
- **関連:** ffmpeg-l3 / pocketbase-l3(顧客軸の二層記憶設計) / hermes-agent-l3 / Screenpipe(未投入・要調査)
- **再検討条件:**
  1. 顧客案件で「会議議事録の自動化」が要件として上がった時点でCommunity版のPoCを実施
  2. 話者分離(誰が発言したか)が要件になった時点でPRO契約 or pyannote等の別解を評価
  3. Screenpipe(音声・画面キャプチャの借用元)を独立して評価する必要が出た時点
  4. Linux/VPS側で動く議事録パイプラインが必要になった時点(meetilyはデスクトップ前提のため別解が必要)

---

## 2026-07-13: claude-real-video — 保留

- **対象:** https://github.com/HUANGCHIHHUNGLeo/claude-real-video
- **判断:** 保留(claude-real-video)
- **根拠:** 動画をLLMに「見せる」ためのローカルCLI(Python、MIT)。固定間隔サンプリングではなくシーン変化検出 + 密度フロア + スライディングウィンドウ重複排除でフレームを選別し、Whisper文字起こしとMANIFEST.txtを添えて出力する。設計思想(知覚ハッシュではなく実ピクセル差分を使う理由、A-B-Aカットの再送防止、--reportによるkeep/drop判定の可視化)には参照価値がある。ただし成熟度が極めて低く(★14、6 commits、fork 0、単独開発者)、実体はffmpeg + yt-dlp + Whisperの薄いラッパー。ffmpeg-l3が既に在庫にあり、部品としての追加価値が限定的。VPS常駐サービスではなくCLIツールであり、現時点の顧客案件・LightRAG開発のいずれとも直接接続しない。既存ナレッジの磨き込み優先方針に照らし、今回は投入せず記録のみとする。
- **注記:** 中核となる設計思想: (1)フレーム選択はシーン変化検出 + 密度フロア(最低N秒に1枚)の併用。固定間隔は静的スクリーンキャストを過剰サンプリングし、高速カットを取りこぼす。(2)重複排除は知覚ハッシュではなく縮小RGBの実ピクセル差分。ハッシュはフラットカラーや等輝度の色変化で失明する。(3)直前フレームだけでなく直近N枚の保持フレームとの比較(スライディングウィンドウ)により、A-B-Aカットで既出ショットを再送しない。(4)字幕(.srt/.vtt/埋め込みトラック)が既にあればWhisperを回さない。この4点は、動画をLLM入力に落とす際の一般原則として再利用可能。
- **関連:** ffmpeg-l3 / vimax-l3 / remotion-l3 / text-first-on-demand-visuals-l2c
- **再検討条件:**
  1. 顧客案件でマルチモーダル入力(動画マニュアル、会議録画、店舗内装動画等)をLLMに食わせる要件が発生した時点
  2. 「マルチモーダル入力のコンテキスト削減パターン」をL2cとして書き起こす判断をした時点(ffmpeg + フレーム選択思想 + Whisperの組み合わせ)
  3. リポジトリのスター数・コミット数が伸び、実運用に耐える成熟度に達した時点
  4. Gemini等のネイティブ動画入力のコスト・精度が問題になり、前処理でのフレーム削減が必要になった時点

---

## 2026-07-13: opencut-l3 — L3投入

- **対象:** https://github.com/OpenCut-app/OpenCut
- **判断:** L3投入(opencut-l3)
- **根拠:** CapCutのOSS代替動画エディタ(MIT、★50.2k、fork 5.4k、1565 commits、v0.3.0)。動画編集機能そのものより、アーキテクチャ参照価値で投入する。(1)TypeScript → Rust/WASM のビジネスロジック移行が「進行中」の状態で観察できる希少な教材、(2)apps/desktop に GPUI(Zedエディタのフレームワーク)を採用しており、Electron / Tauri / GPUI の選定判断材料になる(meetily-l3 の Tauri と対比可能)、(3)Bun + Turborepo + Biome の新世代モノレポを★50k規模の本番で採用している実例、(4)WGSL/WebGPU によるブラウザGPU合成の実装参照、(5)docker compose up -d でセルフホスト完結、(6)OSS運営設計として Focus areas / Avoid for now を README に明示する運用が、自身のOSS公開時の参考になる。
- **注記:** 在庫の主眼は「動画編集ツール」ではなく「アーキテクチャ参照実装」。特に(1)rust/ に GPUコンポジタ・エフェクト・マスク・WASMバインディングを置き、apps/web(Next.js)と apps/desktop(GPUI)の両方に供給する単一コア多面展開、(2)bun link によるローカルWASMパッケージ差し替え手順、(3)README で Focus areas / Avoid for now を明示するコントリビュート誘導設計 の3点。顧客案件(n8n / LightRAG / 顧客DB統合)とは直接接続しない。KVM2ではGPUコンポジタが本体のため本番ホスティング非現実的。プレビューパネルとエクスポートはリファクタ中(新バイナリレンダリング方式へ移行中)のため、当該領域のコード参照は近い将来変わる前提で読むこと。
- **関連:** remotion-l3(コードで動画生成、用途が異なる) / ffmpeg-l3(下層) / meetily-l3(Tauri vs GPUI のフレームワーク対比) / claude-real-video(保留、動画→LLM入力)
- **再検討条件:**
  1. Rust/WASM をフロントエンドに組み込む案件・自作ツールが発生した時点で rust/wasm の構成と bun link 手順を実装参照する
  2. デスクトップアプリのフレームワーク選定(Electron / Tauri / GPUI)が必要になった時点で apps/desktop を評価する
  3. 顧客に「セルフホスト動画編集環境」を提供する要件が出た時点で、GPU付きホスティングのコストを含めて評価する
  4. スポンサーの fal.ai 連携によるAI動画編集機能が実装された時点で、AI機能部分を再評価する
  5. 自身のOSS公開時に、コントリビュート誘導設計(Focus / Avoid の明示)を参照する

---

## 2026-07-13: intent-driven-skill-resolution-l2c — L2c投入

- **対象:** https://github.com/affaan-m/ECC
- **判断:** L2c投入(intent-driven-skill-resolution-l2c)
- **根拠:** ECC v2.0.0(affaan-m/ECC、MIT)から抽出した「意図駆動スキル解決 + 段階的インストール」のパターン。設計中の Skill Resolver MCP(resolve_skills / install_skill / backfill_skills)に対する直接的な先行事例であり、比較対象として最も価値が高い。特に(1)`npx ecc consult "<intent>"` が resolve_skills とほぼ同一UXでありながら「候補 + profile + 導入コマンド」をセットで返す点、(2)install-plan / install-apply の2相分離により dry-run / preview が成立する点(現行の install_skill 設計には無い)、(3)SQLite install-state による状態記録が「安全なアンインストール」の前提条件になっている点(backfill_skills 設計時に逆操作の可能性を最初から入れるべき)、(4)profile / module / capability の3層スコープが registry の status 1軸より豊かである点、の4つが設計に直接効く。上位原理は L0-007(Progressive Disclosure)であり、本パターンはそれをインストール層まで拡張したものとして位置づけられる。
- **注記:** status:unverified(OSS読解ベース、自環境での実装検証は未実施)。パターン構成4段: 段1=意図から候補を解決する単一エントリ(npx ecc consult "<intent>" → 候補 + profile + 導入コマンドをセットで返す。カタログ全体を利用者に見せない)。段2=profile / module / capability の3層スコープ(既定は最小、ランタイム介入するフックはオプトイン、--with/--without の両方向)。段3=install-plan.js(計画) → install-apply.js(適用)の2相分離 + SQLite install-state記録(これがあるから doctor / repair / uninstall --dry-run が成立する。状態記録なしのインストーラは原理的に安全に消せない)。段4=導入経路の単一化(「Do not stack install methods」+ クリーンアップ順序の規定)。併走: MCP既定コネクタを6→1に削減した2026-06監査、MCP<10 / tools<80 の運用上限。Skill Resolver MCP設計への最大の含意は「解決とインストールの間に dry-run / preview の相を挟めるか」が安全性の分かれ目になる点。
- **関連:** ecc-l3(本体、v2.0.0への更新は保留中) / instinct-based-continuous-learning-l2c(同じECC由来) / awesome-agent-skills-l3(スキルカタログの類例) / L0-007 Progressive Disclosure(上位原理)
- **再検討条件:**
  1. Skill Resolver MCP に「解決 → preview → 適用」の2相分離を実装し動作確認した時点でL2昇格を判定する
  2. install-state 相当の状態記録を実装し、逆操作(uninstall / rollback)の成立を確認した時点でL2昇格を判定する
  3. ECC の `npx ecc consult` 内部実装(埋め込み検索 / キーワードマッチ / LLM呼び出しのいずれか)を確認できた時点で、resolve_skills の実装方式選定に反映する
  4. 自環境のMCP数・ツール数がコンテキストを圧迫している兆候が出た時点で、ECC同様のコネクタ監査(既定6→1削減)を実施する

---

## 2026-07-15: crewai-skills — 保留

- **対象:** https://github.com/crewAIInc/skills
- **判断:** 保留(crewai-skills)
- **根拠:** 3つの理由で今回は投入せず記録のみとする。(1)CrewAIが現在のスタック(n8n / LightRAG中心)の主軸ではなく、CrewAI採用案件が無い限り中身(CrewAI固有のRole-Goal-Backstory、Flow設計等)の直接的な参照価値が低い。(2)スキル集/スキルマーケットプレイスのパターンは既に在庫5件(mattpocock-skills / daymade-skills / awesome-agent-skills / obsidian-skills / skill-creator)でカバー済みで観点が飽和気味。「公式ベンダー配布」という差分だけでは新規投入の必要性が弱い。(3)成熟度が低い(★29、fork 9、12 commits、リリースなし)。既存ナレッジの磨き込み優先方針に照らし、パターンの存在のみ記録してCrewAI採用時に再訪する。
- **注記:** CrewAI公式(crewAIInc org)が配布するAgent Skills形式のスキル集。中身は3スキルのみ: getting-started(抽象度選択 LLM.call/Agent.kickoff/Crew.kickoff/Flow、CLIスキャフォールド、YAML設定)、design-agent(Role-Goal-Backstory、LLM選択、ツール割当、max_iter/max_rpm等チューニング、memory/knowledge sources、guardrails)、design-task(タスク記述、context依存、構造化出力 output_pydantic/output_json/output_file、human-in-the-loop、async)。各スキルは SKILL.md + references/(tools catalog、MCP servers、structured output patterns)の構造。配布はClaude Codeプラグイン(/plugin marketplace add crewAIInc/skills → /plugin install crewai-skills@crewai-plugins)、.claude-plugin/marketplace.json 駆動。MIT。パターンとして新しいのは「フレームワーク公式ベンダーがAgent Skills形式でベストプラクティスを配布する」点。SKILL.md + references/ の分離構造は、Skill Resolver MCP設計時に公式配布スキルの実例として1つ参照する価値はある。
- **関連:** mattpocock-skills-l3 / daymade-skills-l3 / awesome-agent-skills-l3 / obsidian-skills-l3 / skill-creator-l3 / intent-driven-skill-resolution-l2c(Skill Resolver設計文脈)
- **再検討条件:**
  1. CrewAI を採用する案件・自作エージェントが発生した時点で、3スキルの内容(抽象度選択・エージェント設計・タスク設計)をL3投入対象として再評価する
  2. Skill Resolver MCP の設計で「公式ベンダーが配布するSKILL.md + references/ 構造」の実例を1つ手元に置く必要が出た時点
  3. CrewAI公式がスキル数を増やし、フレームワーク公式スキル集として在庫価値のある規模に育った時点
  4. 「フレームワーク公式がAgent Skillsを配布する」動きが他ベンダー(LangChain等)にも広がり、パターンとして独立したL2c化の価値が出た時点

---

## 2026-07-16: claude-code-templates-l3 — L3投入

- **対象:** https://github.com/davila7/claude-code-templates
- **判断:** L3投入(claude-code-templates-l3)
- **根拠:** ★28.2k/fork 2.9k/1264 commits/v1.28.3 と成熟・活発。既存のスキル集在庫(mattpocock-skills/daymade-skills/awesome-agent-skills/obsidian-skills/skill-creator)と観点が重ならない差分が3つ明確(合成インストール/運用監視レイヤー/アグリゲーター構造)。特にSkill Resolver MCP設計にとって、ECC(intent-driven-skill-resolution-l2c、意図駆動)に次ぐ第2の先行事例となり、「意図駆動 vs カタログ明示選択」「単一 vs 合成インストール」の設計判断を対比で明確化できる。加えて --chats --tunnel の Cloudflare Tunnel モバイル監視が既存インフラ(Named Tunnel + mobile運用)と接続し、外部OSSアグリゲーションのライセンス継承モデルがナレッジMCP商品化時の参考になる。単なるスキル集ではないため、在庫飽和の懸念(crewai-skills保留の理由)には該当しない。
- **注記:** aitmpl.com。Claude Codeの6コンポーネント種別(Agents/Commands/MCPs/Settings/Hooks/Skills)を単一CLIで合成インストールできるカタログ + 運用監視ツール群 + 外部OSSアグリゲーター。中核3点: (1)合成インストール(npx claude-code-templates@latest --agent X --command Y --mcp Z --yes で多種を一括投入)。ECCの意図駆動(npx ecc consult)とは対極の「カタログ明示選択 + 合成」UX。(2)運用監視レイヤー(--analytics リアルタイムセッション監視、--chats --tunnel で Cloudflare Tunnel経由モバイル遠隔監視、--health-check、--plugins)。これは他スキル集在庫に無い観点で、既存の Named Tunnel + mobile運用と発想が一致。(3)アグリゲーター構造(anthropics/skills、obra/superpowers、wshobson/agents、K-Dense scientific-skills 等をライセンス継承 + アトリビューション付きで束ねる。外部OSS商品化時のライセンスモデル参照)。Python主体 + cli-rust/ 併設 + Vercel/Neon/Cloudflare Workers。制約: Claude Code専用(クロスハーネスではない)、カタログが大きいが意図駆動の絞り込みは薄く選択問題自体は未解決、束ねた外部OSSの品質はまちまち。
- **関連:** intent-driven-skill-resolution-l2c(意図駆動 vs 明示選択の対比) / everything-claude-code-l3 / ecc-l3(doctor/consultとの対比) / mattpocock-skills-l3 / daymade-skills-l3 / awesome-agent-skills-l3(束ねられる側) / smithery-smithery-ai-l3(MCPカタログ類例) / crewai-skills(保留)
- **再検討条件:**
  1. Skill Resolver MCP の install_skill を設計する時点で、--agent X --command Y --mcp Z の合成インストール実装(cli-tool/)を参照する
  2. Claude Code セッションのモバイル遠隔監視を自環境に導入する時点で --chats --tunnel の実装を参照する
  3. ナレッジMCPで外部OSSを束ねて商品化する判断をした時点で、本リポジトリのアトリビューション/ライセンス継承実装を参照する
  4. Skills種別(Plugin Skills Support、v1.28.3)が成熟した時点で Skills配布部分を再評価する
  5. cli-rust/ が主軸化した時点で、Python→Rust移行事例として再確認する

---

## 2026-07-16: claude-mem-l3 — L3投入

- **対象:** https://github.com/thedotmack/claude-mem
- **判断:** L3投入(claude-mem-l3)
- **根拠:** LightRAGプロジェクトの中核テーマ(エージェント永続メモリ/3層記憶/Progressive Disclosure/トークン効率検索)と今回の一連で最も強く重なる参照実装。★86.9k/fork 7.5k/2136 commits/296リリース/Apache-2.0と巨大・超活発・組み込みやすいライセンス。特に3層検索ワークフロー(search→timeline→get_observations)がLightRAG /query/data と Skill Resolver の index先行設計の外部実装リファレンスになり、L0-007の実装例として直接効く。Hermes/OpenClawに明示対応し日本語モード内蔵で、自環境の主要プロジェクトと直接接続する。Chroma+SQLite FTS5ハイブリッドがLightRAGのpgvector+グラフに対する別アプローチの比較対象になる。CMEMトークンの存在は技術本体と切り離して中立記録し、投入判断には影響させない。
- **注記:** セッション横断の永続メモリ圧縮システム。ツール使用をライフサイクルフックで捕捉→AI要約→SQLite+Chromaに格納→次セッションで関連文脈注入。最重要の再利用ポイントは3層検索ワークフロー(MCP 4ツール): search(index約50-100tok/結果、ID付き、type/date/projectフィルタ)→timeline(前後の時系列文脈)→get_observations(フィルタ済みIDのみ詳細約500-1000tok/結果、バッチ)。「index先行→詳細オンデマンド」で約10xトークン節約。これは自環境のLightRAG /query/data(生データ返却→Claude側合成)とSkill Resolverのindex先行設計と同型で、L0-007 Progressive Disclosureの実装リファレンスとして最良。他の対応: SQLite+observations/summaries=L0-006 3層メモリの外部実装、Chroma+SQLite FTS5ハイブリッド=LightRAG pgvector+グラフの別アプローチ比較対象、<private>タグで機密除外=顧客情報境界ルールと同発想、5ライフサイクルフック自動捕捉=loop-architectの題材。Hermes/OpenClaw明示対応、日本語モードcode--ja内蔵。構成: Claude Agent SDK+TypeScript、Bunランタイム、Workerサービス(HTTP API+Webビューア)、uv。v3→v5アーキテクチャ進化がドキュメント化。ragtime/ディレクトリ(RAG別モジュール、要精査)。【重要な注意】READMEにCMEM暗号トークン記載(第三者発行・作者公認のコミュニティトークン、Official BASE CA: 0x76b1967...)。技術本体(Apache-2.0)とは別レイヤーだが、商用文脈で顧客紹介時はノイズ/懸念材料として認識すること。KVM2常駐コストは要実測(既にLightRAG+PG+Ollama+MCP常駐中)。npm -g は SDKのみで機能しない罠あり。v13系で296リリース、仕様変更頻繁の可能性。
- **関連:** L0-006 3層メモリアーキテクチャ / L0-007 Progressive Disclosure / intent-driven-skill-resolution-l2c(index先行で同型) / hermes-agent-l3 / everything-claude-code-l3 / ecc-l3 / rowboat-l3 / claude-code-templates-l3 / LightRAG本体(pgvector+グラフ、ハイブリッド検索比較対象)
- **再検討条件:**
  1. Skill Resolver MCP / LightRAG検索の「index先行→詳細オンデマンド」を実装・改良する時点で3層検索ワークフロー(search/timeline/get_observations)の実装を参照する
  2. Hermes に永続メモリを持たせる要件が出た時点でHermes対応部分を評価する
  3. OpenClaw に永続メモリを組み込む判断をした時点で openclaw.sh インストーラと openclaw/ を精査する
  4. LightRAG(pgvector+グラフ)の代替・補完として Chroma+SQLite FTS5 ハイブリッドを検討する時点で search-architecture を比較する
  5. ragtime/ モジュールの精査が必要になった時点
  6. メモリシステムのアーキテクチャ設計判断が必要になった時点で v3→v5 の architecture-evolution を教材として読む
  7. claude-mem を実際に自環境へ導入検討する時点で、KVM2の追加常駐コスト(Worker+Chroma+uv)を実測する

---

## 2026-07-16: stop-slop-l3 — L3投入

- **対象:** https://github.com/hardikpandya/stop-slop
- **判断:** L3投入(stop-slop-l3)
- **根拠:** ★13.9k/fork 981とスキル文書として高認知。実用と教材の両面で価値あり。(1)note.com収益化パイプラインの記事生成の最終工程にAI臭除去の推敲を挟むと品質が上がり、既存 sns-writing-rules-l3(書き方ルール)と補完関係(あちらは「どう書くか」、こちらは「AI臭をどう抜くか」)。(2)SKILL.md + references/ + 採点ルーブリックの構成がProgressive Disclosure(L0-007)準拠の純テキストスキル設計テンプレートとして参照でき、skill-creatorでスキルを作る際の構造見本になる。(3)5次元採点ルーブリックは言語非依存の文章品質自己評価フレームワークとして単独でも有用。日本語適用の限界(phrases.mdは英語前提)は明示済みで、日本語AI臭スキルを自作する際の下敷きにもなる。純テキストで軽量、在庫コストが低い。
- **注記:** 散文からAI臭(AI tells)を除去するスキル。コード無しの純テキストスキル(SKILL.md + references/phrases.md + structures.md + examples.md)。検出対象: 禁止フレーズ(喉払い開始・強調松葉杖・ビジネスジャーゴン・全副詞・曖昧断定・メタコメンタリー、※英語前提)、構造的クリシェ(二項対比・否定的列挙・劇的断片化・修辞的お膳立て・偽りの主体性・遠くの語り手・受動態、※言語をまたぎやすい)、文レベルルール(Wh-文頭禁止・em dash禁止・スタッカート断片化禁止・安易な極端禁止・能動態必須)。採点ルーブリック5次元各1-10(Directness/Rhythm/Trust/Authenticity/Density)、35/50未満で改稿。この採点軸は言語非依存で流用可能。価値2軸: (1)コンテンツ=文章生成の最終工程(推敲)に挟むAI臭除去ルール、(2)スキル構造=SKILL.md + references/ オンデマンド読込 + 採点ルーブリックの型がProgressive Disclosure準拠の純テキストスキル設計テンプレート。【重要注意】phrases.mdは英語のAI臭であり日本語出力にそのまま効かない(日本語版の作成が必要)。structures.mdと採点軸は日本語適用可。「AI検出回避」に転用されうるが顧客提供時は品質向上ツールとして位置づけ検出回避目的の訴求はしない。em dash禁止等一部は作者の文体的好み。
- **関連:** sns-writing-rules-l3(補完・書き方ルール側) / L0-007 Progressive Disclosure / skill-design-patterns-l2 / skill-creator(プロジェクトスキル) / ai-document-generation-pipeline-l2(組み込み先) / skill-verifier(採点による品質検証)
- **再検討条件:**
  1. note.com収益化パイプラインに推敲工程を追加する時点で、phrases.mdの日本語版を作成しつつ本スキルを組み込む
  2. 顧客向け文書生成の品質を上げる要件が出た時点で、structures.mdと採点ルーブリックを日本語文書に適用検証する
  3. skill-creatorで新規スキルを作る際に、純テキストスキル + references/ の構造テンプレートとして参照する
  4. 日本語のAI臭パターンを体系化する独自スキルを作る判断をした時点で、本スキルを下敷きにする

---

## 2026-07-18: wardrobe-tandpfun-l3 — L3投入

- **対象:** https://github.com/tandpfun/wardrobe
- **判断:** L3投入(wardrobe-tandpfun-l3)
- **根拠:** 規模は極小(★5)だが、既存プロジェクトスキル asset-sheet-extractor(素材シート→個別PNG切り出し・透過)および property-completion-prompt-builder(スケルトン物件→内装完成イメージ)と同系譜の「AIによる画像素材の抽出→整備→適用」パイプラインであり、在庫として位置づける価値がある。特に4点: (1)検出(Responses API)と生成(Images API)でモデルを使い分ける構成、(2)参照画像を固定して生成物の一貫性を保つ手法(model-reference.png)がproperty-completion-prompt-builderの強化に直接転用可能、(3)Web UI + エージェントスキルの二重提供という配布構造と README の "For agents" セクションが、自作ツール配布時の型として参照できる、(4)同梱スキルが生成→レビュー→保存のmaker/checker分離ループを内蔵しておりloop-architectの設計思想と一致。EC商品画像の整備(検出→カットアウト→モデル着用)は顧客案件で発生しうる要件であり、その実装参照として在庫化する。
- **注記:** 服の写真から衣類を検出→商品カットアウト生成→モデル着用画像生成→ローカル管理するアプリ。パイプライン4段: (1)衣類検出=OpenAI Responses API(gpt-5.4-mini)、(2)カットアウト抽出=OpenAI Images API(gpt-image-2)で背景除去済み商品画像、(3)モデル着用画像生成=gpt-image-2 + data/model-reference.png(本人参照写真で人物を固定)、(4)ローカル保存=data/library.json + data/imported/。検出と生成でモデルを使い分ける設計、参照画像固定で生成物の一貫性を保つ手法が要点。配布構造が最大の参照ポイント: Web UI(Vite、localhost:5173、ドラッグ&ドロップ/編集/レビュー/再生成/承認)と Codexスキル(.agents/skills/ に import-clothes と generate-outfits の2本)の二重提供。両スキルとも生成物を自分でレビュー/検証してから保存するループを内蔵しており、maker/checker分離の発想が入っている(loop-architectと一致)。READMEに "For agents" セクションがあり、AIエージェントがこのリポジトリをユーザー向けにセットアップする場合の分岐手順(Codex経路 / Web UI経路)が明記されている。設定は環境変数でビジョンモデル・画像モデルを差し替え可能。【制約】★5/fork 0/9 commits/リリースなし/単独ホビープロジェクトで成熟度は最低レベル。ドメイン(ファッション)は顧客案件と直結せず、価値はパイプライン設計と配布構造の側。OpenAI API完全依存でローカルモデル差し替え経路なし。モデル着用生成は本人の顔写真を扱うため顧客提供時は肖像・個人情報の論点。スキルはCodex向け(.agents/skills/)でClaude Codeの.claude/skills/とはパスが異なる。汎用部品として抽出できるコードは薄く、参照するのは設計と手順。
- **関連:** asset-sheet-extractor(プロジェクトスキル、素材シート→個別PNG) / property-completion-prompt-builder(プロジェクトスキル、参照画像固定の同型手法) / loop-architect(プロジェクトスキル、maker/checker分離) / ffmpeg-l3 / claude-code-templates-l3(スキル配布構造の類例) / intent-driven-skill-resolution-l2c
- **再検討条件:**
  1. EC商品画像の整備(検出→カットアウト→モデル着用)が顧客要件として出た時点で段1-3のパイプラインを実装参照する
  2. asset-sheet-extractor を実写真入力に拡張する判断をした時点で、カットアウト生成とレビュー工程を参照する
  3. property-completion-prompt-builder で参照画像固定(model-reference相当)の手法を強化する時点
  4. 自作ツールを「Web UI + エージェントスキル」の二重構成で配布する判断をした時点で、README の "For agents" セクションと .agents/skills/ 構成を参照する
  5. gpt-image-2 の商品カットアウト品質・コストを実測する必要が出た時点
  6. 本リポジトリが成熟(スター/コミット増加)し実運用に耐える水準になった時点

---

## 2026-07-19: council-of-high-intelligence-l3 — L3投入

- **対象:** https://github.com/0xNyk/council-of-high-intelligence
- **判断:** L3投入(council-of-high-intelligence-l3)
- **根拠:** ★978/fork 103/v1.1.0。自環境のL0討議フォーマットB(SKILL側 + RAG側 + Yusuke の3者構造)の直接的な先行事例であり、それを18人・3ラウンド・強制反対機構つきで体系化したもの。特に流用価値が高いのは集団思考防止の強制機構(dissent quota / novelty gate / 70%閾値での強制steelman / anti-recursion)で、「早すぎる合意は失敗」を機構として実装した具体例は他に少ない。Problem Restate Gate は「正しい問いに立っているか」を検証する工程としてL0-002/L0-010と同じ層の示唆を持つ。Polarity Pairs は L0-004「複数案提示と比較思考」(Phase 2候補)の実装例であり「単一案押し付けは判断機会を奪う」という設計信念を構造化している。--dry-route / --dry-run が Skill Resolver の dry-run 設計と同型。20ドメイン×トライアドのマッピング表は「問題領域→必要な視点の組み合わせ」の設計資産として単独で有用。combination-architect の複数案+トレードオフ可視化の強化にも直結する。
- **注記:** 18のAIペルソナが対極ペアを組んで多ラウンド討議し、集団思考を機構で防ぐスキル(/council)。中核設計5点: (1)Polarity Pairs=メンバーを意図的な反対勢力として配置(Socrates破壊 vs Feynman再構築、Torvalds今出荷 vs Musashi完璧な瞬間を待つ、Taleb隠れたテール vs Karpathy滑らかなスケーリング曲線 等13ペア)。多様性を祈らず構造で強制する。(2)Problem Restate Gate=分析前に全員が問いを言い直し代替フレーミングを提示。「3人が異なる形で言い直したなら質問自体が問題だった」。正しい答えの前に正しい問いに立っているかを検証するゲート。(3)集団思考防止の強制機構=dissent quota(反対意見の割当)、novelty gate(既出主張を弾く)、agreement check(70%超が早期同意したら2名に強制steelman)、anti-recursion、counterfactual pass、2/3多数決+ドメイン専門家重み付け。「早すぎる合意は失敗」を機構化。(4)評決がUnresolved QuestionsとRecommended Next Stepsから始まる出力設計。全評決にFollow-Upセクションで結果追跡。(5)マルチプロバイダ自動ルーティング=Claude/OpenAI(codex)/Gemini/Ollama/NVIDIA NIMを自動検出、Polarity Pairsは別プロバイダに分散(ハード制約)、失敗時Claudeへフォールバック。同一モデルにペルソナを演じさせるのは「衣装替え」に過ぎないという思想。--dry-route でルーティング表のプレビューのみ実行(Skill Resolverのdry-run設計と同型)。3モード(Full 7ステップ/Quick 2ラウンド/Duo 2名弁証法)、20ドメイン×トライアドのマッピング表、3プロファイル(classic 18名/exploration-orthogonal 12名/execution-lean 5名)。install.sh に --dry-run あり。【制約】Shell 100%/30 commitsで実装は薄く、価値の大半はプロンプト設計と討議プロトコル。18名フルモードはトークンコスト大。歴史上の実在人物ペルソナはキャラクター性に寄るリスクと実在人物への架空発言帰属の問題があり、自作時は役割名(前提破壊役/第一原理役)への抽象化が安全。ライセンス表記がCC0とMITで混在しており商用利用前に要確認。マルチプロバイダを活かすには複数CLI(codex/gemini/ollama)が必要。討議構造は「間違った合意」を防ぐが「正しい答え」は保証しない。
- **関連:** L0討議フォーマットB(3者構造の体系化版) / L0-002 判断委譲の構造化 / L0-010 合意の有効性判定 / L0-004 複数案提示と比較思考(Phase 2候補) / combination-architect / loop-architect(maker-checker分離・停止条件) / skill-verifier(採点検証) / agency-agents-msitarzewski-l3 / tradingagents-tauric-research-l3 / intent-driven-skill-resolution-l2c(dry-runパターン)
- **再検討条件:**
  1. L0討議フォーマットBを改訂・拡張する時点で、Enforcement機構(dissent quota / novelty gate / 70%閾値での強制steelman)を導入検討する
  2. combination-architect に「複数案のトレードオフ可視化」を強化する時点で、Duo/Triadモードの構造を参照する
  3. 非エンジニア顧客向けの意思決定支援機能を商品化する時点で、Problem Restate Gate と「未解決の問いを先頭に置く評決」を参照する
  4. Skill Resolver の dry-run 設計時に --dry-route の出力形式を参照する
  5. 自作の討議スキルを作る判断をした時点で、実在人物ペルソナを役割名に抽象化した版を設計する
  6. マルチプロバイダ構成(Claude + Ollama + OpenRouter)でエージェントを分散実行する要件が出た時点
  7. 商用利用を検討する時点でライセンス表記(CC0 vs MIT)を確認する

---

## 2026-07-19: waggle-l3 — L3投入

- **対象:** https://github.com/modiqo/waggle
- **判断:** L3投入(waggle-l3)
- **根拠:** 自環境の中核テーマ「index先行→詳細オンデマンド」を、記憶層(claude-mem)や検索層(LightRAG /query/data)ではなく「エージェント間ハンドオフ層」に適用した実装であり、同じ思想が別レイヤーでどう具体化されるかを見られる点で在庫価値が高い。特に4点が直接効く: (1)「参照層はハーネスの外に座らねばならない」という論証がSkill Resolver MCPのハーネス非依存設計の判断材料になる、(2)supersede/revoke+系譜による訂正伝播がL0-010(合意の有効性判定)の実装版として参照できる、(3)消費契約--require+coverageによる「読了の証明」がskill-verifier/loop-architectの発想の拡張として新しい、(4)「全ツール応答がnextステップを運ぶ/規約ファイルの指示は腐る」が自作MCPの設計にそのまま流用できる。加えて設計規律が異常に厚く(Sans-I/O、リプレイ等価性のCI検証、単一カタログの4射影+driftテスト、差分オラクルによる実インフラ検証)、Rustでの堅牢なMCPサーバー設計の教材として質が高い。Cloudflare Workers+Durable Object per tenantは既存のCloudflare Named Tunnel運用と地続きで、マルチテナント分離の実装参照にもなる。MCP1行設定+SQLite+単一バイナリで試用コストが低い。
- **注記:** エージェント間ハンドオフを「コンテキスト貼り付け」から「約30バイトのトークン参照」に置き換えるMCPネイティブな参照層。Rust 75.9%、SQLite(~/.waggle/waggle.db)、Cloudflare Workers edge、MIT OR Apache-2.0。問題設定: マルチエージェントはチャットの約15倍のトークンを消費し、その overhead はベンダー自身が「エージェント間のコンテキスト複製とハンドオフのための要約」に帰しており、マルチエージェント失敗の約37%がこの継ぎ目に起因する。競合は他プロトコルではなく生のパス(/tmp/analysis.md)であり、パスに欠けるのは帰属・適応・ライフサイクル・テレメトリ・到達性の5つ。ベンチでは生パス+ls/grep/open/pdftotext が90%、waggleが96%で、READMEは「ローカル・短時間・監査不要ならパスを使え、waggleはオーバーヘッド」と明示。核心メカニズム: トークンは移動しアーティファクトは自動展開されず、resolve/read/search がバイト予算下で射影・スライスのみ返す(自環境のclaude-mem 3層検索・LightRAG /query/data・Skill Resolver index先行と完全に同型)。帰属マニフェスト(Ed25519署名、チャネル、親からの系譜ツリー、消費者別variants)、封印された決定論的マッチャー、ペイロードフリーな追記専用ログ。mint時コンテンツアドレス・スナップショットで不変化し supersede/revoke で全保持者に訂正が伝播(L0-010合意の有効性判定の実装版)。消費契約 --require symbol:X + coverage で「読んだことを証明」(skill-verifier/loop-architectの検証発想を参照層に持ち込んだもの)。tree-sitterによるmint時シンボル抽出(Rust/Python/TS/JS/Go)、配信パスでパーサは走らない。「参照層はいかなる単一ハーネスの外側に座らねばならない、ハンドオフは分散システムの問題であり一つのベンダーのハーネスロジック内で解くのは解けない唯一の場所で解こうとすること」という論証はSkill Resolverのハーネス非依存設計判断に直接効く。「全ツール応答が最大3つの実行可能なnextステップを運ぶ、mapが現在地を状態からライブ計算、規約ファイルの指示は腐るがエンベロープは腐らない」は自作MCPに流用可能。設計規律: Sans-I/O core(ドメインcrateに時計/エントロピー/ストレージなし、同コードがネイティブとWorkers wasmで動く)、イベントソース+リプレイ等価性のCIプロパティ、MCPツール/CLI/map/COMMANDS.mdが1表の4射影でdrift時ビルド失敗、差分オラクルで実Cloudflare上のedgeをSQLiteとバイト同一に検証。実測: cache-hit resolve 39ns、永続追記39µs、100万イベントfunnel 334µs、edge resolve p50 1.2ms。tmuxスイッチボード(waggle-tmux)でハーネス切替UI。【制約】v0.5.3/185commitsと若く仕様が動く可能性。マルチエージェント運用が実在しないと純粋なオーバーヘッド。Rust製追加常駐デーモンでKVM2の追加コストは要実測(SQLite+単一バイナリで軽量ではある)。edge運用にCloudflareアカウントとwrangler必要。15倍/37%の主張はベンダー資料由来で自環境未検証。
- **関連:** claude-mem-l3(3層検索、同型の思想を記憶層に適用) / L0-010 合意の有効性判定(supersede-revokeが実装版) / L0-007 Progressive Disclosure / intent-driven-skill-resolution-l2c / claude-code-templates-l3 / ecc-l3(クロスハーネス設計) / loop-architect / skill-verifier / LightRAG /query/data(自環境の同型実装)
- **再検討条件:**
  1. Skill Resolver MCP をハーネス非依存に設計するか判断する時点で「参照層はハーネスの外に」の論証を参照する
  2. 自作MCPのツール応答設計を行う時点で「全応答がnextステップを運ぶ/mapで現在地を答える」パターンを参照する
  3. L0-010(合意の有効性判定)を実装レベルに落とす時点で supersede/revoke+系譜ツリーの実装を参照する
  4. マルチエージェント/サブエージェント運用を実際に回し始めた時点で、ハンドオフのトークンコストを実測しwaggle導入を評価する
  5. 顧客向けマルチテナント分離を実装する時点で Durable Object per tenant + capability-URL + Ed25519 の構成を参照する
  6. Rustで堅牢なMCPサーバーを書く判断をした時点で Sans-I/O core と単一オペレーションカタログの設計を教材として読む
  7. v1.0に到達した時点で仕様の安定性を再評価する

---

## 2026-07-19: scrapling-l3 — L3投入

- **対象:** https://github.com/D4Vinci/Scrapling
- **判断:** L3投入(scrapling-l3)
- **根拠:** ★69.1k/1516 commits/48リリース/テストカバレッジ92%と極めて成熟・活発で実運用に耐える。顧客案件への接続度が高く、n8n による情報収集自動化(競合価格監視・求人情報収集・業界ニュース収集)の収集エンジンとして即戦力になる(Dockerイメージ提供済みでVPS配置が現実的、n8nのHTTP Requestノードから利用可能)。特に適応型要素追跡はサイト改修のたびにセレクタが壊れるという保守コストに直接効き、継続課金型の運用サービスと相性が良い。MCPサーバー内蔵の「抽出してからAIに渡す」設計は claude-mem / waggle / LightRAG /query/data と同じ index先行パターンのスクレイピング版であり、今セッションで揃いつつある同型事例の一つとして位置づけられる。Development Mode(レスポンスキャッシュ再生)は対象サーバーに負荷をかけずにparseロジックを反復できるため顧客案件での配慮として重要。scrapling extract get <url> content.md によるMarkdown化は、LightRAGへの外部ドキュメント取り込み前処理として現在の web_fetch 工程の代替・補完にもなる。日本語READMEあり。
- **注記:** 適応型Webスクレイピングフレームワーク(Python 99.9%、BSD-3-Clause、★69.1k/fork 6.8k/1516commits/v0.4.10/48リリース/テストカバレッジ92%/PyRight+MyPy全型ヒント)。中核6機能: (1)適応型要素追跡=auto_save=True で保存し後日 adaptive=True で類似性アルゴリズムにより構造変化後も要素を再配置。スクレイパ保守の最大コスト(サイト改修によるセレクタ破壊)に直接効く。AutoScraper比5.2倍高速。(2)anti-bot回避4系統=Fetcher(TLSフィンガープリント/ヘッダ偽装、HTTP/3)、AsyncFetcher、StealthyFetcher(Cloudflare Turnstile/Interstitial自動突破)、DynamicFetcher(Playwright Chromium/Chrome)。ProxyRotator、広告ブロック(約3500ドメイン)、DNS-over-HTTPSによるDNSリーク防止。(3)Spiders=Scrapy風API、並行クロール、チェックポイントによるPause&Resume(Ctrl+Cで停止、同じcrawldirで再開)、Streaming Mode、Multi-Session(1spider内でHTTPとステルスブラウザをセッションIDでルーティング)、Blocked Request Detection、robots_txt_obey、Development Mode(初回レスポンスをディスクキャッシュし再生。対象サーバーを叩かずparseロジックを反復開発できる)、JSON/JSONLエクスポート。(4)MCPサーバー内蔵(scrapling[ai])=Scraplingで対象コンテンツを先に抽出してからAIに渡しトークン使用を最小化。claude-mem/waggle/LightRAG /query/data と同じindex先行パターンのスクレイピング版。(5)agent-skill/ディレクトリ同梱(Claude Skill + OpenClaw Skillバッジ)。(6)CLI/IPythonシェル(scrapling shell、curl→Scrapling変換)、scrapling extract get <url> content.md で出力拡張子により .txt=テキスト / .md=Markdown / .html=HTML を切替。性能: 5000ネスト要素のテキスト抽出でBS4+Lxml比約784倍、Parsel/Scrapyとほぼ同等の2.02ms。Dockerイメージ提供(pyd4vinci/scrapling、全ブラウザ同梱、リリース毎自動ビルド)。日本語READMEあり。【重要な制約】READMEが免責を明記(教育・研究目的、データスクレイピング/プライバシー法の遵守、利用規約とrobots.txtの尊重)。anti-bot回避は諸刃で、Cloudflare Turnstile突破は技術的に可能でも対象サイト規約に反する場合がある。顧客提供時は「公開データの取得」「規約が許す範囲」に限定する運用ルールの明文化が必要。スポンサーがプロキシ業者中心。ブラウザ依存が重くKVM2でStealthyFetcher/DynamicFetcherを常用するとメモリ・CPU負荷が高いためHTTPのみのFetcherで足りるケースの見極めが必要。素のpip installはパーサーのみでfetchers/spidersはModuleNotFoundErrorになる罠あり(extras + scrapling install 必須)。Python 3.10+。
- **関連:** claude-mem-l3 / waggle-l3 / LightRAG /query/data(index先行パターンの同型事例) / n8n関連ナレッジ(収集エンジンの接続先) / crewai-skills(保留、公式Agent Skill配布の潮流) / gstack-garrytan-l3(anti-bot stealthブラウザの言及) / ffmpeg-l3
- **再検討条件:**
  1. 顧客案件で情報収集自動化(価格監視・求人収集・ニュース収集等)の要件が出た時点で n8n + Scrapling(Docker)の構成を設計する
  2. 既存スクレイパがサイト改修で壊れる問題が発生した時点で適応型セレクタ(auto_save/adaptive)への移行を評価する
  3. LightRAGへの外部ドキュメント取り込みを自動化する時点で scrapling extract によるMarkdown化を web_fetch の代替として評価する
  4. Claude Code から直接スクレイピングする要件が出た時点で scrapling[ai] のMCPサーバーを導入評価する
  5. KVM2上でブラウザ系Fetcherを常用する判断をする時点でメモリ・CPU負荷を実測する
  6. 顧客にスクレイピングを提供する契約を結ぶ時点で、利用規約・robots.txt・個人情報保護の観点から運用ルールを明文化する

---

## 2026-07-23: astrbot-l3-update-v4.25.2 — 保留

- **対象:** https://github.com/AstrBotDevs/AstrBot
- **判断:** 保留(astrbot-l3-update-v4.25.2)
- **根拠:** AstrBot は既にL3投入済みだが、既存エントリの内容が v4.25.2 時点の現況を反映していない可能性が高い。特に Yusuke案件との接続で新しく効くのは2点: (1) LINE公式サポートにより、日本の中小企業向けn8n案件で「LINEから社内ナレッジに問い合わせる」構成が現実的になり、Hermes の代替・補完候補として位置づけが変わる。(2) Agent Sandbox(コード実行の隔離、セッション単位リソース再利用)が、既存在庫 MiniClaw の4層防御パターンと対比できる具体例として加わる。加えて openspec/ + AGENTS.md の採用は、在庫の OpenSpec の実適用例として参照価値がある。ただし DELETE API 禁止(全消しバグ)かつ psql直接操作が現環境で実行できないため、既存レコードの削除→再投入ができない。重複投入は運用ルール違反になるため、更新待ちキューとして差分を記録するに留める。ECC v2.0.0更新と同じ扱いで、psql操作が可能になった時点で一括処理する。
- **注記:** 既存L3エントリ「AstrBot — IMプラットフォーム統合型オールインワン・エージェントチャットボット基盤」の更新待ち差分を記録する。現況(2026-07-13時点): ★33.7k / fork 2.3k / 4,753 commits / v4.25.2(2026-05-30) / 221リリース / contributors 319 / Python 70.4% + Vue 23.9%。ライセンスは AGPL-3.0(商用提供時に要注意、EULA.md も同梱)。

【既存エントリ作成時になかった可能性のある主な差分】
(1) Agent Sandbox — コード実行・shell呼び出しの隔離実行と、セッション単位のリソース再利用。docs.astrbot.app/use/astrbot-agent-sandbox.html に専用ドキュメント。既存在庫 MiniClaw(サンドボックスAIエージェントランタイムの4層防御パターン)と直接対比できる。
(2) Auto Context Compression — 文脈の自動圧縮が公式機能として明記。claude-mem のセッション圧縮と同系統。
(3) LINE 公式サポート — Official maintainer 扱い。日本の中小企業向け案件で「LINEから社内ナレッジに問い合わせる」構成が組める。Hermes の代替・補完候補。
(4) uv による1コマンド導入 — `uv tool install astrbot --python 3.12` → `astrbot init` → `astrbot run`。Python 3.12+必須。ただし uv 経由デプロイは WebUI からのアップグレード非対応(コマンドラインで `uv tool upgrade` が必要)。
(5) openspec/ ディレクトリ + AGENTS.md をリポジトリに同梱 — スペック駆動開発とエージェント前提の開発体制を採用。在庫の OpenSpec(スペック駆動開発フレームワーク)の実適用例として参照できる。
(6) k8s/ ディレクトリ — Kubernetesデプロイ対応。
(7) 1000+ コミュニティプラグインのワンクリック導入(マーケットプレイス、api.soulter.top でプラグイン数を動的表示)。
(8) LLMOpsプラットフォーム連携 — Dify / Alibaba Cloud Bailian / Coze と統合可能。
(9) Web ChatUI(agent sandbox + web search 内蔵)、WebUI、i18n対応。
(10) 対応IMプラットフォームの拡大 — QQ / OneBot v11 / Telegram / Wecom / WeChat公式アカウント / Feishu / DingTalk / Slack / Discord / LINE / Satori / KOOK / Misskey / Mattermost が Official、WhatsApp は Coming Soon。Matrix / Rocket.Chat / VoceChat はコミュニティ製アダプタ。
(11) STT/TTS の選択肢が豊富 — Whisper / SenseVoice / Xiaomi MiMo Omni、TTS は OpenAI / Gemini / GPT-Sovits / FishAudio / Edge / Azure / Minimax / Volcano Engine 等。VoxCPM(在庫)との比較対象。
(12) 多様なデプロイ経路 — Docker / RainYun / デスクトップアプリ(AstrBot-desktop) / Launcher / Replit / AUR / BT-Panel / 1Panel / CasaOS。
(13) 日本語README あり(README_ja.md)。

【更新できない理由】DELETE APIが使用できず(全消しバグのため禁止)、psql直接操作による既存レコード削除も現在の環境では実行できないため、既存エントリの内容更新が不可能。ECC v2.0.0更新と同じ制約。psql操作が可能になった時点で、ECC更新と合わせて処理する。
- **関連:** astrbot-l3(既存エントリ、更新対象) / ecc-l3(同じくpsql制約で更新保留中) / miniclaw(サンドボックス4層防御パターン、Agent Sandboxの対比対象) / hermes-agent-l3(LINE経路の代替・補完候補) / openspec-l3(openspec/採用の実例) / claude-mem-l3(Auto Context Compressionの同系統) / voxcpm-l3(TTS比較対象) / n8n関連ナレッジ
- **再検討条件:**
  1. psql直接操作が実行可能な環境になった時点で、ECC v2.0.0更新と合わせて既存 astrbot-l3 レコードを削除→v4.25.2内容で再投入する
  2. 日本の中小企業向け案件で「LINEから社内ナレッジに問い合わせる」要件が出た時点で、AstrBot(LINE公式対応)を Hermes の代替・補完として評価する
  3. エージェントのコード実行を隔離する要件が出た時点で、AstrBot Agent Sandbox と MiniClaw の4層防御パターンを比較する
  4. OpenSpec(スペック駆動開発)の実適用例が必要になった時点で、AstrBot の openspec/ ディレクトリ構成を参照する
  5. 商用サービスに組み込む判断をする時点で AGPL-3.0 の影響を精査する(ソース開示義務、EULA.md の内容確認)
  6. 自環境の TTS 選定時に AstrBot がサポートする TTS 群と VoxCPM を比較する

---

## 2026-07-24: claude-video-l3 — L3投入

- **対象:** https://github.com/bradautomates/claude-video
- **判断:** L3投入(claude-video-l3)
- **根拠:** 動画→LLM入力のトークン効率設計として、実測値つきで最も完成度が高い実装。特に3点が自環境に効く: (1)フレーム重複排除の実装が具体的で移植可能(16×16グレースケールの平均絶対差分、「最後に保持したフレーム」との比較によるスローフェード捕捉、予算キャップをdedupの後に適用する順序)。これは先に保留にしたclaude-real-videoの中核思想の上位互換にあたる。(2)--timestampsによる「文字起こしを先に読んで狙った瞬間だけフレーム取得」がindex先行パターンそのものであり、claude-mem/waggle/Scrapling/LightRAG /query/dataに続く5つ目の同型事例として動画入力層を埋める。(3)マルチサーフェス配布(3マニフェスト併存、SKILL.mdの相対解決による自己完結、タグpushでの.skill自動ビルドCI、サブ100msのプリフライト)がSkill Resolver/自作スキル配布の実装参照になる。加えて、YouTubeチャンネル→構造化MD→エージェント学習素材パイプラインの「抽出エンジン」として、watch-video-skillと組み合わせて使う下層部品として必要。★9k/fork 963でテスト・CI・CHANGELOGが整備されており、11 commitsという数字の割に成熟度は高い。
- **注記:** 動画をClaudeに「見せる」抽出エンジン(/watch)。MIT、★9k/fork 963/11 commits/v0.2.0。Python 94.9%。中核4点: (1)トークン予算を設計の中心に置く=動画長別フレーム予算(≤30秒→約30枚 / 1-3分→約60枚 / >10分→100枚キャップ+"sparse scan"警告)、画像トークンは(width×height)/750で512px幅の720pフレームが512×288の約197トークン/枚、--start/--endの焦点モードでは秒あたり予算が密になり最大2fps。長尺では文字起こしの方がコスト大の場合あり(49分で約26.6kテキストトークン)。(2)フレーム重複排除=1回のffmpeg呼び出しで16×16グレースケール化→以降は純標準ライブラリPython、「最後に保持したフレーム」との平均絶対差分(0-255スケール)が閾値2.0以下なら破棄、予算キャップはdedupの後に適用。直前ではなく最後に保持したフレームと比較することでスローフェードを捕捉。閾値は意図的に低く構造ではなく絶対輝度を測るため1行のコード差分やターミナルの1行スクロールは生き残る。出力に「14候補から6枚選択、8枚が近重複として破棄」と報告。(3)detail 4モードの実測値(49分08秒/1280×720/英語自動字幕): transcript=0フレーム約4.5秒ダウンロードなし、efficient=キーフレーム50枚約0.5秒約9.8kトークン、balanced=シーン変化100枚約20.9秒約19.7kトークン、token-burner=シーン変化116枚無制限約21.0秒約22.8kトークン。サンプリング規則は全モード共通で全候補検出後に均等サンプリング(最初と最後は常に保持)するため最後のフレームが必ず末尾に着地する。efficientは速度階層でシーンモードの約40倍速く、低モーション映像ではbalancedより多くフレームを返すこともある。(4)マルチサーフェス配布=Claude Codeプラグイン/npx skills add(50+ホスト)/claude.aiの.skillバンドル/手動symlink。.claude-plugin + .codex-plugin + .agents/plugins の3マニフェスト併存、SKILL.mdが自身のスクリプトを相対解決するためどのホストでも同じに動く、タグpushで.skillを自動ビルドするCI、プリフライト(setup.py --checkが初回のみ依存解決しmacOSはbrew自動実行、以降サブ100ms)。文字起こしは字幕優先→フォールバックでGroq whisper-large-v3(推奨)/OpenAI whisper-1。--timestampsで文字起こしを先に読んでから狙った瞬間だけフレーム取得できる(index先行そのもの)。【制約】成果物はチャット応答で永続ファイルを残さないため、学習素材用途には出力層を別途被せる必要がある(watch-video-skillが該当)。長尺はキャップモードで約10分超からカバレッジが薄まる。Whisperフォールバックには外部APIキーが必要。claude.ai利用時はCapabilitiesの「コード実行とファイル作成」を先に有効化する必要がある。
- **関連:** watch-video-skill-l3(本スキルのラッパー、出力層) / video-to-knowledge-pipeline-l2c(両者を組み合わせたパターン) / claude-real-video(保留、上位互換にあたる) / claude-mem-l3 / waggle-l3 / scrapling-l3 / LightRAG /query/data(index先行の同型事例) / L0-007 Progressive Disclosure / ffmpeg-l3 / meetily-l3 / claude-code-templates-l3(スキル配布の類例)
- **再検討条件:**
  1. YouTubeチャンネル→構造化MDのパイプラインを構築する時点で、本スキルを抽出エンジンとしてwatch-video-skillと組み合わせる
  2. 自作の動画処理パイプラインでフレーム選択・重複排除を実装する時点で、dedupの4ステップ(16×16グレースケール/最後に保持したフレームとの比較/閾値2.0/キャップは後適用)を移植する
  3. 自作スキルをマルチサーフェス配布する判断をした時点で、3マニフェスト併存構成とbuild-skill.sh/release.ymlを参照する
  4. 顧客案件で動画マニュアル・会議録画・不具合の画面録画をLLMに食わせる要件が出た時点
  5. 画像トークンのコスト試算が必要になった時点で(width×height)/750と49分動画の実測表を参照する
  6. Groq whisper-large-v3のコスト・精度を評価する必要が出た時点
  7. ネイティブ動画入力が安価になり前処理が不要になった時点で、本エンジンの必要性を再評価する

---

## 2026-07-24: watch-video-skill-l3 — L3投入

- **対象:** https://github.com/Newuxtreme/watch-video-skill
- **判断:** L3投入(watch-video-skill-l3)
- **根拠:** 計画中の「YouTubeチャンネル→エージェント学習用MDファイル出力パイプライン」において、出力層として必須の役割を担う。下層の抽出エンジン(claude-video)はチャット応答で終わるため成果物が残らないが、学習用途で決定的なのは「成果物が残るか」である。本スキルが書き出す構造化MDは、後で読み返せる/他ノートからリンクできる/別エージェントに食わせられる/既存のupload_document投入経路にそのまま流せる、という4点で資産になる。出力の5点構造(一行要約/TL;DR/タイムスタンプ付きタイムライン/キー引用/ビジュアルノート)はそのまま知識単位として機能し、特にビジュアルノートはテキスト字幕だけでは失われる画面情報を保存する。動画長に応じたサンプリング指示(短=全フレーム/中=5秒/長=10秒)がコンテキストウィンドウへの力任せな詰め込みを防ぎ、ノート書き出し時のtempフォルダ自動消去がバッチ処理・無人運用を前提とした設計になっている。manifest.jsonが中間フォーマットとして後段の変換に使える。★1という数字で判断すべきエントリではなく、評価軸はパイプライン適合性である。作者自身が下層との役割分担を明記しており、組み合わせ前提の設計であることが明確。
- **注記:** 動画を構造化Markdownノートに変換するClaudeスキル。MIT、★1/fork 0/7 commits/リリースなし、Python 100%。構成はSKILL.md + scripts/extract_video.py。Claude Code / Claude Desktop / Claude Agent SDK 対応。【重要】bradautomates/claude-video のラッパーであり、作者自身が「ラッパーなしの純粋なBradパイプラインが欲しければ bradautomates/claude-video を入れるべき、あれは優秀」と明記している。両者は競合ではなく役割分担(Brad版=抽出エンジン / 本スキル=出力層)。核心的な差分は出力形態: Brad版はチャットで答えて終わりセッションと共に消えるが、本スキルは実体のあるMarkdownファイルを書き出す。出力MDの5点構造=一行要約 / TL;DR / タイムスタンプ付きタイムライン / キー引用 / ビジュアルノート。特にビジュアルノートは字幕だけでは失われる画面情報(コード・UI・図表)を保存する。処理は4段: 文字起こし取得(YouTube字幕優先→ローカルWhisperフォールバック)→ffmpegで設定可能間隔のフレーム抽出→各フレームをその時刻に話されている文と整列→Claudeがフレーム+文字起こしを読みMDノート書き出し。動画長に応じたフレームサンプリング指示(短い=全フレーム / 中程度=5秒ごと / 長い=10秒ごと)により、Claudeが全フレームをコンテキストウィンドウに力任せに詰め込むことを防ぐ。ノートファイル書き出し時にtempフォルダを自動消去するため、バッチで繰り返し回しても中間生成物が溜まらない。CLI単独利用も可能で python scripts/extract_video.py "<url-or-path>" --output-dir ./out --interval 1.0、フラグは --interval N / --whisper-model tiny|base|small|medium|large / --no-whisper。manifest.json(フレームパス+タイムスタンプ+整列済み文字起こしセグメント)を出力し、これがパイプラインの中間フォーマットとして使える。作者が挙げる用途4つ: オンボーディング、チュートリアル学習、show-don't-tellによるコンテンツ生成、編集スタイルのクローン(Remotion/Hyperframesと組み合わせてClaude Codeから動画編集)。【制約】★1/7 commits/単独作者で成熟度指標は最低レベルだが、本エントリの評価軸は人気度ではなくパイプライン適合性である。ラッパーゆえ下層(Brad版)の進化に追随できないリスクがあり、Brad版がv0.2.0でdetailモードとdedupを導入した一方で本スキルは--intervalの固定間隔サンプリングが基本。将来的にはBrad版の出力に自前のMD書き出しを被せる自作構成の方が保守しやすい可能性がある。Windows+Python 3.12/3.13でpipがyt-dlp/whisperのインストールに失敗する既知問題(Python 3.9を入れてpy -3.9 -m pip install --user yt-dlpで回避)。yt-dlpがYouTube Shorts/年齢制限で失敗することがありandroidプレイヤークライアントへフォールバックするがメンバー限定・地域制限は失敗しうる。ローカルWhisper使用時はKVM2でのバッチ処理が現実的でない可能性が高く字幕優先経路の確保が必要。
- **関連:** claude-video-l3(下層の抽出エンジン、本スキルはそのラッパー) / video-to-knowledge-pipeline-l2c(両者を組み合わせたパターン) / meetily-l3(音声→構造化議事録、本スキルの動画版という対の関係) / claude-real-video(保留) / remotion-l3(編集スタイルのクローン用途) / stop-slop-l3(生成MDの推敲工程) / ffmpeg-l3 / L0-007 Progressive Disclosure
- **再検討条件:**
  1. YouTubeチャンネル→構造化MDのパイプラインを実装する時点で、Brad版と組み合わせた構成を設計・検証する(検証後 video-to-knowledge-pipeline-l2c のL2昇格判定を行う)
  2. 出力MDをupload_documentでLightRAGへ自動投入する経路を組む時点で、MD構造とL3テンプレートの対応を設計する
  3. Brad版が進化してラッパーが追随できなくなった時点で、Brad版の出力に自前のMD書き出しを被せる自作構成への移行を検討する
  4. 動画編集スタイルのクローン(用途4)を試す時点でremotion-l3と組み合わせる
  5. バッチ処理でチャンネル全体を回す時点で、KVM2上のWhisper負荷を実測し字幕優先経路を確保する
  6. 生成されたMDノートの品質向上が必要になった時点でstop-slop-l3を後段の推敲工程として接続する

---

## 2026-07-24: video-to-knowledge-pipeline-l2c — L2c投入

- **対象:** https://github.com/bradautomates/claude-video + https://github.com/Newuxtreme/watch-video-skill
- **判断:** L2c投入(video-to-knowledge-pipeline-l2c)
- **根拠:** 計画中の「YouTubeチャンネル→エージェント学習用MDファイル出力パイプライン」を、2つのL3(claude-video / watch-video-skill)の組み合わせとして構造化したパターン。単独のL3では捉えられない設計判断—特に「抽出エンジンと出力層を別部品として分離する」という中核判断—を独立したパターンとして記録する必要がある。この分離は、エンジン側が速く進化し出力構造が安定しているという性質の違いに基づいており、将来ネイティブ動画入力が安価になった際にエンジンだけを置換できるという可搬性を生む。加えて本パターンは、自環境で既に4つ揃っているindex先行パターン(LightRAG /query/data=検索層、claude-mem=記憶層、waggle=ハンドオフ層、Scrapling=収集層)の5つ目として動画入力層を埋めるものであり、L0-007 Progressive Disclosureが複数レイヤーを貫いていることの追加証拠になる。パイプライン未構築のためstatus:unverifiedのL2cとして投入し、実装・実測後にL2昇格を判定する。
- **注記:** status:unverified(OSS読解+設計構想ベース、自環境でのパイプライン構築・実測は未実施)。解決する3つの問題: (1)成果物が残らない(動画を見せて質問する形式は答えがセッションと共に消え、次回また処理し直す)、(2)コンテキスト破裂(30分動画を1fpsで取れば1800枚、512px幅で約35万トークン)、(3)重複フレームへの課金(90秒間1枚のスライドから十数枚のほぼ同一画像)。パターン構成4段: 段1=抽出エンジン(字幕最優先で字幕付きURLなら動画本体をダウンロードせず文字起こしのみ取得、Whisperは字幕が本当に無い場合のフォールバックに限定、動画長別フレーム予算、時刻指定時は焦点モードへ切替、画像トークンは(width×height)/750で見積もり、解像度を上げるのは画面上のテキストを読ませる必要がある時だけ、長尺では文字起こしの方がコスト大の場合があるためフレームだけ見て最適化しない)。段2=フレーム重複排除(16×16グレースケール化して標準ライブラリのみで比較、平均絶対差分が閾値以下なら破棄、比較対象は直前ではなく「最後に保持したフレーム」にしてスローフェードを捕捉、予算キャップはdedupの後に適用、閾値は意図的に低く絶対輝度を測ることで1行のコード差分やターミナルの1行スクロールを生き残らせる、何枚畳み込まれたかを出力に含めて挙動を観測可能にする)。段3=出力層(構造化MDとして永続化。5点構造=一行要約/TL;DR/タイムスタンプ付きタイムライン/キー引用/ビジュアルノート。ビジュアルノートは字幕だけでは失われる画面情報を保存。加えて書き出し後にtempフォルダ・抽出フレーム・音声クリップを自動消去。バッチ前提なら掃除を設計に含めないとディスクが埋まる)。段4=投入層(ナレッジベース/他ノートからのリンク/別エージェントの学習素材。中間フォーマットとしてmanifestを持たせると後段で別形式に変換できる)。中核設計判断=エンジンと出力層の分離: エンジンは「コストと忠実度のトレードオフ」を最適化し進化が速い、出力層は「後工程での再利用性」を最適化し出力構造は安定している。分離することでエンジンが進化しても出力構造は変わらず、出力形式の変更時にエンジンを触らずに済み、将来ネイティブ動画入力が安価になったらエンジンだけ置換して出力層を残せる。分離しない場合の失敗は「動画を見て答える」ツールをそのまま学習素材生成に使い資産が蓄積しないこと。参照実装はbradautomates/claude-video(抽出エンジン、★9k)+ Newuxtreme/watch-video-skill(出力層、★1)だが、★の数で判断してはならず評価軸はパイプライン適合性である。ラッパー構成には追随リスクがあり、将来はエンジンの出力に自前MD書き出しを被せる自作構成の方が保守しやすい可能性がある。上位原理はL0-007 Progressive Disclosureで、本パターンは「必要な分だけ渡す」を動画入力層に適用したもの。特に強力な運用は「先に文字起こし(テキスト、安い)を読ませ、発表者が『ここを見てください』と言っている箇所を特定してからその時刻だけフレームを取る」というindex先行の適用。
- **関連:** claude-video-l3(抽出エンジンの参照実装) / watch-video-skill-l3(出力層の参照実装) / meetily-l3(音声→構造化議事録、本パターンの音声版という対の関係) / claude-mem-l3 / waggle-l3 / scrapling-l3 / LightRAG /query/data(index先行の同型事例) / L0-007 Progressive Disclosure(上位原理) / stop-slop-l3(生成MDの推敲工程) / claude-real-video(保留) / ffmpeg-l3 / remotion-l3
- **再検討条件:**
  1. YouTubeチャンネル(または複数動画)に対してパイプラインを実際に構築し構造化MDを生成した時点でL2昇格を判定する
  2. 生成MDをupload_documentでナレッジベースに投入し検索で引けることを確認した時点
  3. トークンコストと所要時間を実測した時点(素朴な全フレーム投入との比較があるとなお良い)
  4. 段2(dedup)と段3(構造化出力)が実際に効いていることを削減率などの数値で確認した時点
  5. 出力MDの5点構造とL3テンプレートの対応を設計する時点(そのまま投入できるか変換が必要かの判断)
  6. KVM2でチャンネル全体をバッチ処理した際の所要時間・ディスク・CPU負荷を実測する時点
  7. ラッパー構成から自作構成への移行を判断する時点
  8. 重複判定の閾値が日本語スライドや低コントラスト映像で妥当か検証する時点
  9. 投入粒度(動画1本=1エントリか、チャプター単位で分割するか)を決定する時点

---

## 2026-07-24: mcpsnoop-l3 — L3投入

- **対象:** https://github.com/kerlenton/mcpsnoop
- **判断:** L3投入(mcpsnoop-l3)
- **根拠:** 自環境で繰り返し発生してきた「MCPが実際に何を返しているか見えない」問題に直接効く。具体的にはlist_knowledgeの表示バグ(MCP表示上はタグが空に見えるが実際はcontent内に存在し、現状は毎回 SELECT content FROM lightrag_doc_full でpsql直接確認する運用)と、do_searchのdownstream cap誤診(「10件制限」だと誤診していたが真因はentities/relationships/chunks=5/5/3の内部キャップだった)の両方が、実トラフィックの不可視性に起因している。mcpsnoopを挟めばレスポンスJSONを直接見て、タグがサーバー側の生成で失われているのかクライアント側の表示で失われているのかを切り分けられ、psqlでの間接確認を実観測に置き換えられる。加えてstreamable-HTTPのリバースプロキシモードがLightRAG MCP(port 9622)にそのまま適用でき、Replay機能が自作Skill Resolver MCPの反復開発ループを短縮する。ツールレベルのresult.isErrorまで捕捉するためJSON-RPCレベルでは成功に見える失敗を見逃さない。ECCが行った既定MCPコネクタ6→1削減のような監査を、推測ではなく実測で行える点も実益。単一バイナリ・ランタイム依存なしで顧客環境への持ち込みも容易。★6と極めて小規模だが、評価軸は人気度ではなく自環境の既知問題への適合性である。
- **注記:** MCP版Wireshark。AIクライアントとMCPサーバーの間に透過プロキシとして座り、実際にやり取りされる全JSON-RPCフレームをターミナルUIでライブ表示する。Go 99.3%、MIT、★6/fork 0/15 commits/v0.1.1。問題設定: 公式MCP Inspectorはそれ自身が別クライアントとして接続するため、実クライアント(Claude Desktop/Cursor/Claude Code)とサーバー間のトラフィックを見ない。実クライアントが呼ばなかった呼び出しや予期しない引数での呼び出しを見せられず、ツールが黙って呼ばれない・capabilityが噛み合わない・呼び出しがハングする時に/tmpのログをtailして推測する羽目になる。mcpsnoopは実データ経路に座るためサーバーの実装言語を問わず実トラフィックを覗ける。機能: ライブJSON-RPCストリーム(リクエスト/レスポンス/通知/stderr色分け、遅い呼び出しにフラグ、JSON-RPCエラーだけでなくツールレベルのresult.isErrorも捕捉)、Replay(捕捉したツール呼び出しを新鮮で隔離されたサーバーコピーに再実行)、Capability inspector(ハンドシェイクの合意内容確認)、Frame inspector(整形JSON+フレーム内検索)、ハング検出(進行中リクエストをPENDING+ライブタイマー表示)、フィルタクエリ(tool:/method:/id:/kind:/dir:/status:をAND結合、例 tool:search status:slow、dir:s2c kind:req でサーバー起点リクエスト)。アーキテクチャは1バイナリ2役割で、mcpsnoop -- <server> が透過shim(バイトをそのまま転送しつつ各フレームのコピーを送る)、引数なしのmcpsnoopがhub兼TUI。よく知られたソケットとディスク上ログでペアリングするため起動順序不問、UIがディスクから過去セッションをバックフィルする。streamable-HTTPは mcpsnoop http --target http://localhost:3000/mcp --listen :7000 のリバースプロキシモードで対応(自環境のLightRAG MCP port 9622 stateless HTTPにそのまま適用可能)。mcpsnoop demo で設定なしの試用可能。【制約】pre-1.0でSemVerに従うが0.xの間はマイナーリリースでユーザー向け挙動が変わりうるとREADMEが明記。ラップしたサーバーコマンドを実行するため信頼するサーバーのみラップし信頼できないものはコンテナで動かすこと。Homebrew coreには未収載(notability bar未達)でtap経由では brew trust が必要になることがある。デバッグ時のみ挟む使い方が基本で常時プロキシを噛ませる設計ではない。作者1名でメンテナンス継続性は未知数。
- **関連:** LightRAG MCP(自環境、デバッグ対象そのもの) / intent-driven-skill-resolution-l2c(Skill Resolver開発時に効く) / ecc-l3(MCPコネクタ6→1削減監査を実測できる) / claude-code-templates-l3(--analyticsによるセッション監視、観測レイヤーの類例) / waggle-l3(どのサブエージェントが実際に読んだかのテレメトリ、同じ問題意識) / smithery-smithery-ai-l3
- **再検討条件:**
  1. list_knowledge の表示バグを本格的に切り分ける時点で、mcpsnoop を挟んで実際のレスポンスJSONを確認する
  2. Skill Resolver MCP の開発に着手する時点で、Replay と Capability inspector を開発ループに組み込む
  3. 自環境のMCPコネクタ棚卸し(ECC同様の6→1削減監査)を行う時点で、実際に呼ばれているツールを実測する
  4. 顧客環境でMCPのトラブルシュートが必要になった時点(単一バイナリで持ち込みが容易)
  5. MCPサーバーがハングする・黙って呼ばれない問題が発生した時点(PENDING表示とハング検出)
  6. v1.0 に到達した時点で挙動の安定性を再評価する
  7. LightRAG MCP に新しいツールを追加する時点で、実クライアントがどう呼ぶかを観測する

---

## 2026-07-24: opencodex — 保留

- **対象:** https://github.com/lidge-jun/opencodex
- **判断:** 保留(opencodex)
- **根拠:** 完成度は高い(214 commits、v2.0.0、40+プロバイダ、5アダプタ、OAuth、GUI、3OS対応のサービス化、多言語README)が、現時点で自環境との接続点が薄いため保留とする。理由3点: (1)本ツールはCodexを使う前提であり、主軸はClaude Code + Claude.aiで、Codexは在庫の他リポジトリ(ECC、council-of-high-intelligence、claude-video等)でクロスハーネス対応として言及される程度にとどまる。(2)複数プロバイダを使い分けるという目的は、既存のOpenRouter運用で既に達成できている。本ツールを入れても解決する問題が現状存在しない。(3)接続点が「将来Codexを主要ハーネスとして使うなら」という条件付きであり、その予定が現時点でない。設計面で参照価値があるのは ocx stop の "Clean exit, zero residue"(プロキシ停止+サービス停止+Codex設定の原状復帰、残骸ゼロ)だが、この安全設計パターンは既に ECC の install-state による逆操作、claude-code-templates の --dry-run、council の --dry-route として在庫に複数存在しており、それだけで新規投入する理由としては弱い。既存ナレッジの磨き込み優先方針に照らし、パターンの存在のみ記録してCodex採用時に再訪する。
- **注記:** OpenAI Codex に任意のLLMを使わせるユニバーサル・プロバイダプロキシ。TypeScript 91%、MIT、★20/fork 3/214 commits/v2.0.0(2026-06-20)/11リリース。Bun 1.1+ 必須。Codex の Responses API を各プロバイダのプロトコルに翻訳するローカルプロキシで、ストリーミング・ツール呼び出し・推論トークン・画像が双方向で動作する。5つのプロトコルアダプタ(anthropic Messages / google Gemini / azure-openai / openai-responses パススルー / openai-chat=全OpenAI互換Chat Completions)で40+プロバイダをカバー。Anthropic・xAI・Kimi はOAuthログイン対応でトークン自動更新。モデルルーティングは provider/model 構文(codex -m "anthropic/claude-opus-4-8")、prefix省略時はデフォルトプロバイダまたはモデル名パターンで自動マッチ(claude-* → Anthropic)。Codex CLI/TUI/App/SDK に自動注入され、ルーティング済みモデルがCodexのモデルピッカーにネイティブ同様に表示される。subagentピッカーに最大5モデルをフィーチャー可能(複雑なタスクは推論モデル、高速タスクは安価なモデルへ委譲)。非OpenAIモデルにも gpt-5.4-mini サイドカー経由でWeb検索と画像理解を付与できる。Webダッシュボード(ocx gui、localhost:10100)でプロバイダ・OAuth状態・モデル選択・ライブリクエストログを表示。launchd/systemd/Task Scheduler でバックグラウンドサービス化。設計面で注目すべきは ocx stop の "Clean exit, zero residue" — プロキシ停止・バックグラウンドサービス停止・Codex設定の原状復帰を一括で行い、素の codex が以前と全く同じに動く。設定ファイルの残骸も孤児プロセスも残さない。これは今セッションで観察した dry-run / uninstall 系の安全設計(ECC の install-state による逆操作、claude-code-templates の --dry-run、council の --dry-route)と同系の思想。README は英語/韓国語/簡体中国語の3言語。
- **関連:** ecc-l3(クロスハーネス、install-stateによる逆操作) / claude-code-templates-l3(--dry-run) / council-of-high-intelligence-l3(マルチプロバイダ自動ルーティング、--dry-route) / claude-video-l3(マルチサーフェス配布) / OpenRouter運用(自環境、同目的の既存手段)
- **再検討条件:**
  1. Codex を主要ハーネスとして採用する判断をした時点で、プロバイダプロキシとしてL3投入を再評価する
  2. 顧客案件で「Codexに自社契約のLLM(Anthropic/Gemini/ローカルOllama)を使わせたい」という要件が出た時点
  3. OpenRouter運用の限界(プロバイダ固有機能が使えない、OAuth認証を使いたい等)に突き当たった時点で、5アダプタ方式との比較を行う
  4. 自作ツールに「クリーンなアンインストール・原状復帰」を実装する時点で、ocx stop の zero residue 設計を参照する
  5. ローカルLLM(Ollama/vLLM/LM Studio)をコーディングエージェントから使う構成を組む時点で、openai-chat アダプタの設定例を参照する
  6. サブエージェントへのモデル振り分け(複雑なタスクは推論モデル、高速タスクは安価なモデル)を設計する時点で、subagentピッカーの実装を参照する

---

## 2026-07-25: moshi-kyutai — 保留

- **対象:** https://github.com/kyutai-labs/moshi
- **判断:** 保留(moshi-kyutai)
- **根拠:** 技術的には極めて質が高いが、4つの理由で現時点では投入せず記録のみとする。(1)自環境で動かせない。PyTorch版は量子化未対応でGPU 24GB必須とREADMEが明記しており、KVM2(2vCPU/8GB/GPU無し)では議論の余地なく不可。MLX版はMac上で動くが顧客提供の形にならない。(2)音声領域は既存在庫でカバー済み。特に livekit-agents-l3(リアルタイム音声AIエージェント、WebRTC + 電話統合、Apache 2.0)が実用面での第一候補であり、STT→LLM→TTSを外部APIで組み立てる方式のため自前GPUを必要としない。Moshiはend-to-endのspeech-to-speech基盤モデルで層が異なるが、顧客案件で音声対話要件が出た場合の現実的な選択肢はLiveKit側になる。他に meetily-l3(ローカル議事録)、vapi-hermes-mcp-report.md も在庫にある。(3)リリースが2024年9月(rustymimi-0.2.2)で止まっており、731コミットに対してリリースタグは2つのみ。README自身がKyutaiのTTS/STT実用系として delayed-streams-modeling リポジトリを案内しており、Moshi本体は論文成果としての位置づけに移っていると読める。(4)日本語対応の記載がなく、日本企業向け案件への適合が不明。ただしMimi単体の設計思想(音声を12.5Hzトークンに落とし、テキストトークンの3-4Hzに近づけることで自己回帰ステップを削減する)は、今セッションで追跡してきたトークン予算・index先行のテーマと発想が通じるため、その観点での参照価値は記録しておく。
- **注記:** Kyutai Labs の speech-text 基盤モデル + full-duplex 音声対話フレームワーク。★10.2k / fork 952 / 731 commits。コードは MIT(Python) / Apache-2.0(Rust)、重みは CC-BY 4.0。論文 arXiv:2410.00037。

【アーキテクチャ】2つの音声ストリーム(Moshi自身の発話とユーザーの発話)を同時にモデル化する full-duplex 設計。加えて自分の発話に対応するテキストトークン(inner monologue)を予測することで生成品質を大きく向上させている。小さな Depth Transformer が同一タイムステップ内のコードブック間依存を、7Bパラメータの Temporal Transformer が時間方向の依存をモデル化する。理論レイテンシ160ms(Mimiのフレームサイズ80ms + 音響遅延80ms)、L4 GPU での実用レイテンシは約200ms。

【Mimi(音声コーデック)】24kHz音声を12.5Hz表現・1.1kbps帯域に、完全ストリーミング(レイテンシ80ms = フレームサイズ)で落とす。非ストリーミングの SpeechTokenizer(50Hz, 4kbps)や SemantiCodec(50Hz, 1.3kbps)を上回る。SoundStream / EnCodec の系譜にエンコーダ・デコーダ両方へ Transformer を追加し、ストライドを調整して 12.5Hz を実現。**テキストトークンの平均フレームレート(約3-4Hz)に近づけることで Moshi の自己回帰ステップ数を削減する**という設計思想が中核。SpeechTokenizer 同様に蒸留損失で第1コードブックを WavLM の自己教師表現に一致させ、意味情報と音響情報を単一モデルで扱う。EBEN 同様に敵対的損失のみ(+特徴マッチング)で学習し、低ビットレートながら主観品質を大きく改善。`rustymimi` として Python バインディングあり。

【3実装】PyTorch(研究・実験用、moshi/)、MLX(iPhone/Mac のオンデバイス推論、moshi_mlx/)、Rust(本番用、rust/。Mimi の Rust 実装を含む)。Web UI クライアントは client/。ファインチューンは kyutai-labs/moshi-finetune。

【モデル】Moshiko(男性合成音声)、Moshika(女性合成音声)、Mimi。PyTorch(bf16/int8)、MLX(int4/int8/bf16)、Rust-Candle(int8/bf16)で配布。

【同一コードベースで動く関連モデル】Hibiki(同時音声翻訳、kyutai-labs/hibiki)、Kyutai TTS/STT(kyutai-labs/delayed-streams-modeling)。READMEが後継として明示的に案内している。
- **関連:** livekit-agents-l3(音声エージェントの実用第一候補、STT→LLM→TTS組み立て型) / meetily-l3(ローカル議事録、Whisper系) / vapi-hermes-mcp-report.md(音声AI + Hermes) / kyutai-labs/delayed-streams-modeling(後継のTTS/STT、未評価) / kyutai-labs/hibiki(同時音声翻訳、未評価) / kyutai-labs/moshi-finetune(ファインチューン、未評価)
- **再検討条件:**
  1. Kyutai の後継リポジトリ delayed-streams-modeling(TTS/STT)を評価する時点で、本記録を前提知識として参照する。実用性はこちらの方が高い可能性がある
  2. 顧客案件でリアルタイム音声対話の要件が出た時点で、まず livekit-agents-l3 を第一候補として評価し、end-to-endモデルが必要な場合にのみMoshiを再検討する
  3. GPU付きホスティング(24GB以上)を確保する判断をした時点で、Rust実装(rust/、本番用)のセルフホストを評価する
  4. 音声をトークン化してLLMに食わせる要件が出た時点で、Mimi(rustymimi、Python バインディング)を音声表現の圧縮手段として単独評価する
  5. 同時音声翻訳の要件が出た時点で kyutai-labs/hibiki を評価する
  6. Moshiが日本語対応した、または日本語版が公開された時点
  7. Mac上でのローカル音声対話デモが営業材料として必要になった時点でMLX版(int4量子化)を評価する

---

## 2026-07-25: i-have-adhd-l3 — L3投入

- **対象:** https://github.com/ayghri/i-have-adhd
- **判断:** L3投入(i-have-adhd-l3)
- **根拠:** ★7.3k/fork 308と出力スタイル制御スキルの代表例だが、投入理由は内容(10ルール)ではなく作り方にある。最大の価値は evals/ + tests/ + CI という構成で、出力スタイルという主観的なものを機械的に検証する外部実装として、プロジェクトスキル skill-verifier の設計参照に直接効く。既存の stop-slop-l3 が採点ルーブリック(5次元、35/50未満で改稿)を持つものの手動運用であるのに対し、本エントリはCIまで自動化しており、両者を並べると「採点基準の設計」と「その自動化」の2段が見える。加えて5マニフェストの多サーフェス配布(Claude Code/Codex/Cursor/Gemini/汎用)は、これまで収集した配布構造(claude-video-l3の3マニフェスト、claude-code-templates-l3)の系列で最も広い実例であり、touch ~/.claude/.i-have-adhd-always によるファイル有無での状態表現、フォーク時の名前空間衝突とその回避手順も実務的な参照になる。10ルール自体も、非エンジニア顧客向けエージェントの出力設計指針(特にルール1・2・3・9・10)として流用でき、ナレッジMCP商品の応答設計に接続する。stop-slop-l3とは対象が異なり(散文 vs エージェント応答、英語前提 vs 構造ルール中心で言語をまたぐ)補完関係にあるため、在庫の重複にはならない。
- **注記:** コーディングエージェントが答えを埋もれさせるのを止める出力スタイル制御スキル。MIT、★7.3k/fork 308/84 commits/リリースなし。Python 95.7%だがスキル本体はSKILL.mdで、Pythonはevals/tests/hooks/scriptsが占める。出典は『The Adult ADHD Tool Kit』(Ramsay/Rostain)を緩やかに下敷きにし、人間の1日の整理法ではなくLLMの応答のあり方として翻案したもの。診断不要とREADMEが明記しており医療的文脈のものではない。

【10ルール】(1)次に取る行動から始める (2)複数手順には番号を振る (3)1つの具体的な次の一歩で終える (4)脱線を抑制 (5)毎ターン現在の状態を再掲 (6)時間見積もりは具体的に(「少し」ではなく分単位) (7)成果を可視化 (8)エラーは淡々と (9)リストは5項目まで (10)前置きなし・要約なし・締めの挨拶なし。Before/After対比の要点は「情報量は変わらず順序と密度だけが変わる」こと。

【参照価値1: evals + tests + CI】出力スタイルという主観的なものに対し evals/ tests/ .github/workflows/ を持ち、機械的に検証している。Python 95.7%という言語構成は評価・テスト基盤が中心を占めることを意味し、84コミットの大半はここに費やされていると読める。stop-slop-l3も採点ルーブリック(5次元、35/50未満で改稿)を持つがCIでは回していない。本エントリはそこまで踏み込んでおり、skill-verifier(テストケース実行→スコアリング→改善→再評価)の設計参照として直接効く。

【参照価値2: 5マニフェストの多サーフェス配布】.claude-plugin/ + plugin.json(Claude Code)、.codex-plugin/(Codex、暗黙発動もあり)、.cursor/skills/(Cursor)、gemini-extension.json + GEMINI.md(Gemini)、.agents/plugins/(汎用)。claude-video-l3の3マニフェストより広い。ローカルcloneは不要でClaude Codeがリポジトリを取得し更新も維持する。常時適用は touch ~/.claude/.i-have-adhd-always で、設定ファイルを持たずファイルの有無だけで状態を表す軽量設計。

【参照価値3: フォーク時の名前空間衝突】READMEがフォークして自分用に書き換える手順を明示し、「フォークと上流が同名を共有するため先に上流を外す必要がある」という衝突を手順として記載している(uninstall → marketplace remove → 自分のフォークをadd → install)。スキル配布の実務的な落とし穴の実例。

【制約】内容そのもの(10ルール)に目新しさはなく「結論を先に」「番号を振る」「前置きを省く」は文書作法として既知。価値はevals付きで配布されているという作り方の側にある。リリースなし(タグなし)で追跡しづらい。自環境には既に「説明よりコマンドを優先して出す」作業ルールがあり二重管理になる可能性がある。ルール5(毎ターン状態を再掲)とルール10(要約なし)は緊張関係にあり、実運用での両立方法はSKILL.md本文の確認が必要。ルール9(リスト5項目まで)は網羅性が必要な場面(技術評価、選択肢提示)と衝突する。SKILL.md本文とevalsの中身は未読で実装詳細は要確認。
- **関連:** stop-slop-l3(散文のAI臭除去、補完関係) / skill-verifier(プロジェクトスキル、evals-tests-CIの設計参照先) / skill-design-patterns-l2 / skill-optimization-methods-l3 / claude-video-l3(3マニフェスト配布、本エントリは5で上位) / claude-code-templates-l3 / intent-driven-skill-resolution-l2c / L0-007 Progressive Disclosure(ルール9が認知負荷の観点で接続)
- **再検討条件:**
  1. skill-verifier を改良する時点で evals/ と tests/ の構成・CIワークフローを実際に読んで設計参照する(本エントリで最も価値が高い行動)
  2. 自作スキルを多サーフェス配布する判断をした時点で、5マニフェスト構成と INSTALL.md を参照する
  3. 顧客向けエージェントの応答設計を行う時点で、10ルールを設計指針として流用する
  4. 自環境の作業ルール(「説明よりコマンドを優先して出す」)を見直す時点で、10ルールとの重複・補完を整理する
  5. SKILL.md本文を読む必要が出た時点で、ルール5(状態再掲)とルール10(要約なし)の両立方法を確認する
  6. スキルのフォーク運用を始める時点で、名前空間衝突の回避手順を参照する
  7. note.com等の文章生成でstop-slopと併用する判断をした時点で、両者の適用範囲を切り分ける

---

## 2026-07-26: three-role-agent-development-loop-l2c — L2c投入

- **対象:** N/A(リポジトリ由来ではない。loop-architectスキル + L0原理群からの設計抽出)
- **判断:** L2c投入(three-role-agent-development-loop-l2c)
- **根拠:** 「エージェントAで設計、Bでコーディング、戻ってきたコードをAが検証して次タスクへ」という開発効率化の構想を、loop-architectスキルの前提原則に照らして検討した結果として抽出したパターン。素朴な2者構成が原理的に壊れる理由(特にR2 fresh context違反により設計誤りが構造的に検出不能になる点)と、その修正としての3者分離は、今後エージェント間ループを組むあらゆる場面で再利用される設計知であり、特定のLoop Spec実装に埋もれさせるべきではない。加えて「検証基盤がない領域で無人ループを回さない」という前提条件は、着手順序を誤ると成果がマイナスになる判断であり、パターンとして明示的に記録する価値が高い。既存のL0原理(L0-009 自律実行の責任境界、L0-002 判断委譲の構造化、L0-008 完成度の段階)を実装レベルの設計判断へ落とす具体例にもなっており、L0とL2の接続点として機能する。今セッションで投入したcouncil-of-high-intelligence(集団思考を機構で防ぐ)、waggle(ハンドオフ継ぎ目の失敗)、i-have-adhd(evals+CIによる主観的品質の機械検証)、mcpsnoop(トラフィック観測という外部証拠)とも接続する。実装・実測が未実施のためstatus:unverifiedのL2cとして投入し、実際に回した時点でL2昇格を判定する。
- **注記:** status:unverified(設計のみ。実装・実測は未実施)。リポジトリ由来ではなく、loop-architectスキルとL0原理群からの設計抽出。

【2者構成の欠陥】「A(設計)→B(実装)→A(検証)」をmaker/checker 6原則(R1-R6)に照らすと、R1は形式的に満たすがR2-R5を破る。最も危険なのはR2(fresh context)違反で、Aは自分の設計に忠実な実装ほど「正しい」と判定するため、設計自体が誤っていた場合に忠実な実装ほど通過してしまい、誤りが検出されないまま次タスクへ積み上がる。学術的根拠はHuang et al. ICLR 2024(LLMは外部信号なしに自己の推論を修正できず、むしろ劣化する)。加えてwaggleが指摘するマルチエージェント失敗のハンドオフ継ぎ目問題があり、2者構成はその継ぎ目に検証を置いていない。

【3者分離】A(設計・委譲・統合、全体文脈あり、書込み権限あり)/ B(実装、当該タスク+制約のみ、成果物のみ書込み)/ C(独立検証、成果物と受入条件のみで設計経緯を見ない、書込み権限なし、外部証拠に接地、Default-FAIL)。Cは合否を出すが何をすべきかは決めず、Aは進行を決めるが合否は出さない。Aを完全に外さない理由は、設計と進行管理が人間の代理として必要で、そこにAを置くことで人間の介入点が1箇所に集約されるため。

【最重要の前提条件】検証基盤がない領域で無人ループを回さない。「無人で回したい × 検証基盤がない」は最も危険な組み合わせで、朝には壊れた成果物が積み上がる。対象領域ごとに外部証拠の有無を確認し、揃っている領域から型を確立してから他領域へ広げる。自環境の場合、n8n領域は validate_workflow / test_workflow / pin data が既にあり心拍(Schedule)も同一基盤で持てるため即座に成立する一方、自作MCP・スキル領域は部品(mcpsnoop / skill-verifier / evals)はあるが未接続、一般アプリケーションコードは基盤整備が先。

【その他の設計要素】停止条件は外部検証可能な形にし予算上限(反復回数/時間/コスト)と無変化サイクル検出を必ず設ける。自律実行の境界はL0-009の3軸AND判定(リスクレベル別が最優先→フェーズ別→影響範囲別)を適用し、取り消しが困難な操作(本番反映・公開・破壊的変更)は自律実行の対象外として人間承認に残す。作業対象は必ず複製上で行い原本に触れない(git worktree / ワークフロー複製)。記憶はコンテキストでなくディスク/DBに置き、構造化stateはData Table、意味記憶はナレッジベースへ割り当てる。kill-switch / steer / 人間レビュー点を定義する。3負債のうち理解負債の対策が最も抜けやすく、「変更差分 + Cの判定理由」のダイジェストを出して読まずに承認させない仕組みが必要。
- **関連:** loop-architect(プロジェクトスキル、本パターンの設計元) / L0-009 自律実行の責任境界 / L0-002 判断委譲の構造化 / L0-008 完成度の段階 / council-of-high-intelligence-l3(集団思考防止の強制機構) / waggle-l3(ハンドオフ継ぎ目の失敗、消費契約+coverage) / skill-verifier(in-sessionループの採点検証) / i-have-adhd-l3(evals+tests+CI) / mcpsnoop-l3(外部証拠としてのトラフィック観測) / miniclaw-sandbox-pattern-l2c(隔離の実装) / n8n-workflow-sync / n8n-workflow-builder(実体化経路)
- **再検討条件:**
  1. 検証基盤が揃った領域(まずn8n)で実際に3者ループを構築して回した時点でL2昇格を判定する
  2. CがNEEDS_WORKを正しく出した事例と、設計誤りを検出できた事例を確認した時点
  3. 予算上限・無変化サイクル検出が実際に発火することを確認した時点
  4. 1サイクルのコストと所要時間を実測し、2者構成および手動作業と比較した時点(3者構成は確実に高コストなため割に合うかの検証が必要)
  5. Cのfresh contextを別プロセス・別モデルで徹底する必要が出た時点(同一セッション内の役割分けでは文脈が漏れる可能性)
  6. Cの判定をPASS/NEEDS_WORKの二値からL0-008に従った段階評価へ変更を検討する時点
  7. 自作MCP・スキル領域へ展開する時点で、mcpsnoop + skill-verifier + evals を外部証拠として接続する設計を行う
  8. 理解負債ダイジェストを人間が実際に読んでいるか(形骸化していないか)を点検する時点

---

## 2026-07-26: pi-agent-harness-l3 — L3投入

- **対象:** https://github.com/earendil-works/pi
- **判断:** L3投入(pi-agent-harness-l3)
- **根拠:** ★77.5k/fork 9.5k/5,109 commits と今回評価した中で最大規模だが、投入理由はエージェント部品としてではなくセキュリティ・運営の参照実装としての価値にある。最大の理由はサプライチェーン強化の実装が具体的でそのまま転用できる点で、min-release-age=2(同日リリースの依存を避ける)、--ignore-scriptsの徹底、依存ライフサイクルスクリプトの明示的許可リスト、リポジトリ外に隔離した環境でのリリーススモークテストは、顧客案件でnpm依存を扱う際および自作MCP・スキルをnpm配布する際の防御策として即座に有用。第二に「パーミッションシステムを内蔵しない」という明示的な設計判断と外部化3パターンが、既存在庫のminiclaw-sandbox-pattern-l2c(4層防御を内蔵)と真逆の判断であり対比材料として価値が高い。特にGondolinパターン(認証はホストに残し実行をマイクロVMへ)は認証情報を隔離環境に持ち込まないという点で他2パターンより洗練されている。第三に★77.5k規模のOSS運営設計(新規コントリビュータのissue/PR自動クローズ、AGENTS.md、外部RFC、SHA256SUMS付き再現可能ビルド)が自作OSS公開時の参照になる。加えてpi-agent-coreがライブラリとして公開されているため、three-role-agent-development-loop-l2cをn8n以外で実体化する際のオーケストレーション基盤候補になる。
- **注記:** エージェントハーネスを4npmパッケージに切り出したツールキット。MIT、★77.5k/fork 9.5k/5,109 commits、TypeScriptモノレポ(Biome + vitest + Bun executable)。badlogicgames(Mario Zechner、libgdx作者)が関与。パッケージ: pi-ai(統一マルチプロバイダLLM API)、pi-agent-core(ツール呼び出しと状態管理を持つエージェントランタイム)、pi-coding-agent(対話型CLI)、pi-tui(差分レンダリングTUI)。別リポジトリ pi-chat でSlack/チャット自動化。自身を "self extensible coding agent" と表現。

【参照価値1: サプライチェーン強化 — 最重要】方針は「npm依存の変更をレビュー済みのコード変更として扱う」。実装: 直接の外部依存は厳密バージョンにピン(内部ワークスペースのみ範囲許容)、.npmrc に save-exact=true と **min-release-age=2**(同日リリースの依存を避ける)、package-lock.json が唯一の真実でpre-commitが誤コミットをブロック(PI_ALLOW_LOCKFILE_CHANGE=1 で明示解除)、npm run check がピン留め・ネイティブTSインポート互換性・生成shrinkwrapを検証、公開CLIに npm-shrinkwrap.json を同梱して推移的依存をピン、リリーススモークテストは npm run release:local でビルド・packし**リポジトリ外に隔離されたnpm/Bunインストールを作ってから**タグを打つ、ローカルリリースインストール/文書化されたnpmインストール/pi update --self は可能な限り --ignore-scripts、CIは npm ci --ignore-scripts でスケジュールワークフローが npm audit --omit=dev と npm audit signatures --omit=dev を実行、**shrinkwrap生成に依存ライフサイクルスクリプトの明示的許可リストがあり新規のものはレビューまでチェックを落とす**。

【参照価値2: パーミッションを内蔵しない設計判断】READMEが「ファイルシステム・プロセス・ネットワーク・認証情報のアクセス制限のための組み込みパーミッションシステムを持たず、既定では起動したユーザーとプロセスの権限で動く」と明示。代わりに外部化3パターンを提示(packages/coding-agent/docs/containerization.md): Gondolin extension(piとプロバイダ認証をホストに残し、組み込みツールと!コマンドをローカルLinuxマイクロVMにルーティング)、Plain Docker(プロセス全体をコンテナに)、OpenShell(ポリシー制御サンドボックス)。miniclaw-sandbox-pattern-l2c(4層防御を内蔵)と真逆の判断で、MiniClawが「安全な既定値」を取るのに対しPiは「明示的な選択」を取る。特にGondolinは認証情報を隔離環境に持ち込まない点で設計として洗練されている。

【参照価値3: 大規模OSS運営】新規コントリビュータのissue/PRを既定で自動クローズし、メンテナが毎日レビューする。opencut-l3の"Focus areas / Avoid for now"明示より過激。AGENTS.mdに人間とエージェント両方向けのプロジェクトルール、RFCを外部サイト(rfc.earendil.com)で運用、リリースにSHA256SUMSでカバーされたバージョン付きソースアーカイブを含め公式標準バイナリと同じビルドスクリプトで再現可能(--offline-model-dataでライブカタログを更新せずスナップショットでビルド、パッケージメンテナ向けに --skip-install --skip-deps)。

【参照価値4: OSSセッションのデータセット公開】badlogic/pi-share-hf でHugging Faceにセッションを公開。「おもちゃのベンチマークではなく実世界のタスク・ツール使用・失敗・修正」という方向性。作者自身も badlogicgames/pi-mono として継続公開。

【制約】部品としては使わない可能性が高い(コーディングエージェントはClaude Code、統一LLM APIはOpenRouter、TUIは不要)。価値は設計・運営・防御の参照に集中する。パーミッションを持たないため使う場合は必ずコンテナ化前提。新規コントリビュータのissue/PRは自動クローズされる。規模が大きく全体を読むのは非現実的で、目的の箇所(.npmrc、package.jsonのcheck、containerization.md)を狙って読むのが妥当。pi-agent-coreでループを組む場合マルチエージェント・オーケストレーションは自分で書くことになりTypeScriptを書く前提のため、現在の対話型開発スタイル(Claude.ai + ウェブターミナル)からは距離がある。
- **関連:** miniclaw-sandbox-pattern-l2c(サンドボックス内蔵、真逆の設計判断として対比) / three-role-agent-development-loop-l2c(pi-agent-coreが実体化候補) / opencut-l3(TSモノレポ Bun+Biome、OSS運営のFocus-Avoid明示) / council-of-high-intelligence-l3(マルチプロバイダ、プロファイルによる規模切替) / ecc-l3 / claude-code-templates-l3(エージェントハーネス・配布の類例) / i-have-adhd-l3(evals+CI、データセットの方向性) / waggle-l3(設計規律の厚さで同系)
- **再検討条件:**
  1. 顧客案件でnpm依存を扱う、または自作MCP・スキルをnpm配布する時点で .npmrc の設定と npm run check の検証項目を実装参照する(本エントリで最も価値が高い行動)
  2. エージェントのサンドボックス化を設計する時点で containerization.md の3パターン(特にGondolin)を miniclaw-sandbox-pattern-l2c と並べて比較する
  3. 自作OSSを公開する判断をした時点で、コントリビュート運営(自動クローズ)・AGENTS.md・SHA256SUMS付き再現可能ビルドを参照する
  4. three-role-agent-development-loop-l2c を n8n以外のランタイムで実体化する判断をした時点で pi-agent-core をオーケストレーション基盤の候補として評価する
  5. evals を設計する時点で「おもちゃのベンチマークではなく実世界の失敗と修正」というデータセットの方向性を参照する
  6. Slack/チャット経由のワークフロー自動化が必要になった時点で earendil-works/pi-chat を評価する
  7. npmサプライチェーン攻撃のインシデントが発生した時点で、本エントリの防御実装を自環境に適用する

---

## 2026-07-27: buzz-block-l3 — L3投入

- **対象:** https://github.com/block/buzz
- **判断:** L3投入(buzz-block-l3)
- **根拠:** マルチエージェント協調における「対等性」を、メッシュ型P2Pの直接通信ではなく共有署名イベントログで実現している点が最大の参照価値。メッシュ型が抱える継ぎ目のN²増加・調停者不在・追跡困難・デッドロックといった問題を構造的に回避しており、P2P連携を検討する際の「正しい形」の参照実装になる。加えて「権限フラグではなくアイデンティティでスコープする」という設計判断は、既存在庫の miniclaw-sandbox-pattern-l2c(サンドボックス内蔵)と pi-agent-harness-l3(内蔵せず外部化)に続く第3の立場であり、エージェントの権限設計を判断する際の対比材料が3つ揃う。hash-chain監査ログと署名イベントは three-role-agent-development-loop-l2c の責任追跡・人間レビュー点の実装参照になり、YAMLワークフローのscheduleトリガーは同ループの心拍を兼ねうるため、心拍・監査・レビュー点を1基盤で満たせる可能性がある。自環境との接続では Hermes の発展形にあたり、「聞かれたら答える」層から「人間とエージェントが同じ部屋にいる」層への拡張として顧客案件に接続しうる。buzz-acp が Claude Code に対応し buzz-cli が JSON in/JSON out でLLMツール呼び出し用に設計されているため、既存ハーネスからの接続経路も用意されている。★11.7k・Block, Inc.製・Apache-2.0で実験リポジトリではない。
- **注記:** Block, Inc.製の「人間とAIエージェントが同じ部屋を共有する」セルフホスト可能ワークスペース。実体はNostrリレーで、メッセージ・リアクション・ワークフローステップ・レビュー承認・gitイベントの全てが1本のログに入る署名済みイベントとして扱われる。Apache-2.0、★11.7k/fork 929/1,848 commits。Rust workspace + Tauri/React デスクトップ。

【最重要の設計判断: 対等性の実装方法】マルチエージェント協調の「対等性」には2流派がある。方式A=メッシュ型P2P(list/send/await/processで直接通信)は、継ぎ目がN²に増える・打ち切る主体がいない・誰が何を決めたか追跡困難・ブロッキング待機でデッドロックしうる・矛盾時の調停者がいない、という問題を抱える。方式B=Buzzの共有署名イベントログは、全員(人間・エージェント・ワークフロー・CI)が1つのリレーに署名イベントを書き購読することで、継ぎ目をNに削減し、hash-chain監査ログ(buzz-audit)で追跡可能にし、非同期pub/subでデッドロックを回避し、単一イベントログを真実の源として矛盾を調停する。

【権限設計の第3の立場】READMEの核心「Agents have their own keys, their own channel memberships, and their own audit trail. Scoped by identity, not by permission flags — the same way you'd scope a teammate.」エージェントに権限フラグを与えるのではなく、人間の同僚と同じく鍵とチャンネル所属で範囲を決める。"Agents are members, not bots." "Agents are part of the room, not haunted cron jobs." これは在庫の miniclaw-sandbox-pattern-l2c(サンドボックス内蔵)、pi-agent-harness-l3(内蔵せず外部化)に続く第3の立場。

【crate構成】コアプロトコル: buzz-core(ゼロI/O型、NIP-01フィルタ、Schnorr検証)/ buzz-relay(Axum WS+REST)。サービス: buzz-db(Postgres)/ buzz-auth(NIP-42/98 Schnorr認証、レート制限)/ buzz-pubsub(Redis、プレゼンス、タイピング)/ buzz-search(Postgres FTS)/ buzz-audit(hash-chainログ)。エージェント面: buzz-cli(agent-first、JSON in/JSON out、LLMツール呼び出し用に設計)/ buzz-acp(Goose/Codex/Claude Code向けACPハーネス、ACP↔MCP)/ buzz-agent/ buzz-dev-mcp(shell+ファイル編集)/ buzz-workflow(YAML自動化)/ buzz-persona(ペルソナパック)。Git: git-sign-nostr / git-credential-nostr / buzz-pair-relay / buzz-pairing-cli。共有: buzz-sdk / buzz-media(Blossom/S3)。

【実装状況】✅動く: リレー・チャンネル・スレッド・DM・キャンバス・メディア・検索・監査ログ、デスクトップアプリ(Tauri+React)、buzz-cli + ACPハーネス、YAMLワークフロー(message/reaction/schedule/webhookトリガー)、Gitイベント(NIP-34)、Gitホスティングバックエンド。🚧配線中: モバイルクライアント(Flutter iOS+Android)、**ワークフロー承認ゲート(基盤はあるが接着剤が乾いていない)**、ハドルのライフサイクルイベント。💭未着手: リレー横断web-of-trust評判、プッシュ通知、カルチャー機能。

【インフラ要件】buzz-relay(Rust/Axum) + Postgres(events + FTS) + Redis(pub/sub) + S3/MinIO(Blossom)。VPS/単一ノードには deploy/compose/ の本番Composeバンドル(docker compose + Postgres + Redis + MinIO + 任意でCaddy/TLS)を使う。ルートのdocker-compose.ymlは日常開発専用。開発にはDocker + Hermit(またはRust 1.88+/Node 24+/pnpm 10+/just)。

【制約】KVM2(2vCPU/8GB/GPU無し)には乗らない。既にLightRAG+PostgreSQL+Ollama+MCP+cloudflaredが常駐しており同居は非現実的で、別サーバーまたは上位プランが前提。Rust workspaceのビルドが重く、ビルドと実行を分離してビルド済みイメージを配置する運用が現実的。ワークフロー承認ゲートが配線中のため人間承認必須の用途では完成待ちか自作が必要。Nostrプロトコル(NIP-01/34/42/98)の学習コスト。README自身が "Not finished" と明記し💭列を前提に計画するなと警告。現行は単一リレー=単一コミュニティ。Windowsではエージェントのシェルツールがbashを要求。
- **関連:** hermes-agent-l3(発展元、「聞かれたら答える」から「同じ部屋にいる」へ) / three-role-agent-development-loop-l2c(監査・人間レビュー点の実装参照) / miniclaw-sandbox-pattern-l2c(権限設計の立場1) / pi-agent-harness-l3(権限設計の立場2) / waggle-l3(ハンドオフ継ぎ目・帰属と系譜。問題意識が同一で解が異なる) / claude-mem-l3(セッション跨ぎの記憶) / council-of-high-intelligence-l3(協調の別形態) / astrbot-l3(エージェントをチャットに置く点で近い) / LightRAG(Postgres FTS+イベントログという検索の別解)
- **再検討条件:**
  1. Hermesに「人間とエージェントが同じ部屋にいる」機能を足す判断をした時点で、Buzzのチャンネル・アイデンティティモデルを参照する
  2. three-role-agent-development-loop-l2c を実体化する際、監査ログと人間承認ゲートの実装を参照する(ただし承認ゲートの完成状況を先に確認)
  3. ワークフロー承認ゲートが🚧から✅に移った時点で、3者ループの承認基盤として再評価する
  4. エージェントの権限設計を行う時点で、miniclaw(内蔵)/pi(外部化)/Buzz(アイデンティティ)の3立場を並べて判断する
  5. 上位スペックのサーバーを確保した時点で deploy/compose/ の本番バンドルによるセルフホストを評価する
  6. 顧客に「チームとエージェントが同居するワークスペース」を提案する要件が出た時点
  7. Nostrプロトコルを採用する判断をした時点で NIP-01/34/42/98 の実装(buzz-core)を参照する
  8. モバイルクライアント(Flutter)が完成した時点で、モバイルからのエージェント操作を再評価する

---

## 2026-07-27: cognee-l3 — L3投入

- **対象:** https://github.com/topoteretes/cognee
- **判断:** L3投入(cognee-l3)
- **根拠:** 自環境のLightRAGと同じ役割を担う、より成熟した代替基盤(★26.6k/8,429 commits/121リリース/Apache-2.0/論文あり)であり、移行を検討する際の第一候補として在庫に持つ必要がある。特に効くのは4点。(1)cognee 1.0でメモリ層全体が単一Postgresで動く(関係=Postgres graph backend、埋め込み=pgvector、セッション=SQL session-cache、メタデータ=同Postgres)ため、KVM2の常駐削減と直結し、検討中のOllama外部API化と合わせると常駐がPostgres 1本に集約できる可能性がある。しかもCIベンチマークではgraph+vector分離構成より約10%高速。(2)Claude Codeプラグインがclaude-mem-l3と同型のフック構成(SessionStart/UserPromptSubmit/PostToolUse/Stop/PreCompact/SessionEnd)を持ち、OpenClawプラグインとMCPサーバーも公式提供されているため、自環境の主要経路すべてに接続点がある。(3)マルチテナント分離(user/tenant isolation、追跡可能性、OTEL、監査特性)が組み込みで、ナレッジMCPサービス憲章Article 6の二層防御に対する別解として商品化フェーズで直接比較すべき対象になる。(4)BEAMベンチマークでSOTA超えという客観指標を持ち、LightRAGにはない判断材料を提供する。加えてimprove操作とセッションメモリという自環境に存在しない機能がある。ただし今すぐの移行は推奨せず、235件の資産・確立した運用ルール・Skill Resolver設計中という状況を踏まえ、移行判断のトリガーと未解決論点6件を明示した上で在庫化する。
- **注記:** 【本エントリの位置づけ】通常の部品在庫ではなく「LightRAG移行を検討する際の第一候補」として投入する。自環境の現行基盤と同じ役割を担う代替基盤であり、評価の性質が他のL3と異なる。

エージェント向けAIメモリ基盤。Apache-2.0、★26.6k/fork 2.5k/8,429 commits/v1.2.2(2026-06-26)/121リリース。Python 85.1%。Python 3.10-3.14。論文 arXiv:2505.24478。日本語含む8言語README。

【API】remember / recall / forget / improve の4操作。remember は永続グラフ格納(add+cognify+improve)とsession_id指定の高速キャッシュの両方に対応。recall は自動ルーティングで最適な検索戦略を選択し、session_id指定でセッションメモリを先に見てグラフへフォールスルーする。CLI(cognee-cli remember/recall/forget、-uiでローカルUI)も同形。自環境のMCP 4ツール(upload_document/search_knowledge/list_knowledge/record_decision)と対応関係を持つが、improve(学習・改善)に相当するものが自環境にはない。

【最重要: Postgres単体で全メモリ層が動く(cognee 1.0)】従来は関係用グラフDB・埋め込み用ベクタDB・セッション用Redis・メタデータ用RDBを個別に配備する必要があったが、cognee 1.0では単一Postgresで完結する。関係=Postgres graph backend、埋め込み=pgvector、セッション=SQL session-cacheバックエンド、メタデータ=同じPostgres。グラフは消えたのではなく同じPostgresベースのメモリ層内に存在するため、検索が類似性と構造の間をサービス境界を跨がずに移動できる。CIベンチマークではPostgres検索がgraph+vector分離構成より約10%高速。pip install "cognee[postgres]" + DB_PROVIDER=postgres / VECTOR_DB_PROVIDER=pgvector / GRAPH_DATABASE_PROVIDER=postgres / CACHE_BACKEND=postgres。必要なら専用バックエンドに差し替え可(Neo4j/Neptune、Redis、LanceDB、コミュニティアダプタでQdrant/ChromaDB/Weaviate/Milvus)。ローカル開発は完全埋め込み(SQLite/LanceDB/Kuzudb)。

【自環境との接続点】(1)Claude Codeプラグイン(claude plugin marketplace add topoteretes/cognee-integrations → cognee-memory@cognee)がclaude-mem-l3とほぼ同型のフック構成: SessionStart(モード選択・アイデンティティ)/UserPromptSubmit(データセットスコープの文脈注入)/PostToolUse(ツールトレース捕捉)/Stop(回答書き込み)/PreCompact(コンテキストリセット跨ぎの保持)/SessionEnd(永続グラフへの最終同期)。ローカルモードはlocalhost:8011にローカルAPIをブートストラップしLLM_API_KEYのみで動く。(2)OpenClawプラグイン @cognee/cognee-openclaw。(3)MCPサーバー内蔵 cognee/cognee-mcp(Docker Hub、main push毎ビルド、SSE/stdio/HTTP)。(4)マルチテナント分離が組み込み: エージェント単位のuser/tenant isolation、追跡可能性、OTELコレクター、監査特性。ナレッジMCPサービス憲章Article 6(Unkey + Supabase RLS二層防御)に対する別解。(5)Rust(cognee-rs)/TypeScript(@cognee/cognee-ts)クライアント。

【ベンチマーク】BEAM(長文脈ベンチ、会話が変化する中で追跡できるかを試す)で、100Kトークン設定 0.79(質問別ルーティングで>0.8、前SOTA 0.735)、10Mトークン 0.67(前SOTA 0.641)、Obsidian/RAGベースライン約0.33。カスタムモデル・専用パイプラインなしの既定設定のみ。LightRAGには持っていない客観指標だが、README自身が「決定的な測定というより方向性のシグナル」と留保。

【デプロイ】Cognee Cloud / Modal(サーバーレス・GPU) / Railway / Fly.io / Render / Daytona。Docker Composeはプロファイル切替(ui=3000, mcp=8001, postgres, neo4j)。

【移行検討時の未解決論点6件】(1)L0-L3のレイヤー構造をCogneeのオントロジー生成でどう表現するか未検証。(2)MCP 4ツールの互換性、特にrecord_decision(KNOWLEDGE-DECISIONS.md追記+git commit/push)は独自実装。(3)235件の移行方法(再投入かPostgres間移送か)。(4)運用ルールの変更(psql直接操作、DELETE API禁止、pg_dumpバックアップがforget操作に置き換わる可能性)。(5)タグ運用(layer:l0 / purpose:both / pattern-classification:pure 等)の保持方法。(6)improve操作の実体と、既存ナレッジへの破壊的変更の有無。

【制約】今すぐ移行すべきではない。235件の資産と確立した運用ルールがあり、Skill Resolver設計中で基盤を動かすタイミングではなく、ECC v2.0.0/AstrBot v4.25.2の更新キューがpsql実行不可で詰まっている。リポジトリにtemp/PR_review_...やworking_dir_error_replicationといった作業ディレクトリが混入しており開発が急速で整理が追いついていない兆候。121リリース/8,429コミットと回転が速く仕様変更頻度が高い可能性。cognee-cli -uiのMCPサーバーはDockerコンテナ内動作のためDocker Desktop/Colima等が必要。Issue 221件/PR 294件と未処理が多い。
- **関連:** LightRAG(自環境の現行基盤、本エントリは移行検討の第一候補) / claude-mem-l3(Claude Codeプラグインのフック構成が同型、両者を比較すべき) / hermes-agent-l3(出力層、Cognee導入時も維持) / helixdb(保留、GraphRAG構造的解決の別候補) / waggle-l3 / buzz-block-l3(監査・帰属の設計、追跡可能性と比較可能) / codegraph-l3 / pocketbase-l3(顧客軸の二層記憶設計) / intent-driven-skill-resolution-l2c(移行時は同時に設計変更が必要)
- **再検討条件:**
  1. LightRAGの運用に限界を感じた時点(psql操作の制約、常駐リソース、検索品質、グラフの表現力)で移行の第一候補として本エントリを起点に評価する
  2. Ollamaを外部API化した後、常駐構成を見直す時点で「Postgres 1本に集約」の実現可能性を検証する
  3. ナレッジMCPサービスの商品化フェーズで、マルチテナント分離(Unkey + Supabase RLS vs Cognee組み込み)を比較する
  4. Claude Codeに永続メモリを入れる判断をした時点で、claude-mem と cognee-memory プラグインを比較する
  5. OpenClawに永続メモリを組み込む時点で @cognee/cognee-openclaw を評価する
  6. 検索品質の客観評価が必要になった時点でBEAMベンチマークの方法論を参照する
  7. 移行を本格検討する時点で、未解決論点6件(L0-L3のオントロジー表現/MCP 4ツールの互換性/235件の移行方法/運用ルールの変更/タグ運用の保持/improve操作の実体)を順に潰す
  8. cognee 1.x が安定しリリース頻度が落ち着いた時点で仕様の安定性を再評価する
  9. ECC/AstrBotの更新キュー(psql実行不可)を解消する時点で、移行と同時に解決できるか検討する

---

## 2026-07-28: orca-l3 — L3投入

- **対象:** https://github.com/stablyai/orca
- **判断:** L3投入(orca-l3)
- **根拠:** three-role-agent-development-loop-l2c(3者分離型エージェント開発ループ)は実行基盤が未定のまま宙に浮いており、検証基盤が揃っているn8n領域以外での実体化経路がなかった。Orcaはその空白を埋める最有力候補であり、ループの5要件(隔離/並走/人間レビュー点/kill-switch・steer/オーケストレーション)がほぼ1対1で対応する。特に並列git worktreeによる隔離と、Annotate AI Diffsによる人間レビュー点は自作すると手間がかかる部分で、最初から揃っている価値が大きい。「1プロンプトを5エージェントに扇形展開して結果を比較し勝者をマージする」構造は、generatorを複数走らせてevaluatorが選ぶ形そのものであり、Bを複数化する運用に直接使える。加えてSSH worktrees + orca serve により、VPS側でエージェントを走らせ手元から操作する経路が用意されており、KVM2の資源制約を回避できる。モバイルコンパニオン(完了通知 + どこからでもフォローアップ)はモバイル中心の作業スタイルに合致する。Pi/Gooseを含む任意のCLIエージェントに対応し既存在庫と接続する点、usage trackingがループの予算制御に接続する点も実益。★16.4k/6,455 commits/MIT/日本語READMEあり。
- **注記:** 並列エージェント艦隊のためのADE(Agent Development Environment)。任意のCLIコーディングエージェントを、それぞれ独立したgit worktreeで並列に走らせ1箇所で追跡する。Stably AI(YC-backed)製、MIT、★16.4k/fork 1.3k/6,455 commits/v1.4.136/806リリース。TypeScript 96.9%、Electron + Vite。デスクトップ(macOS/Windows/Linux)+ モバイルコンパニオン(iOS/Android)。日本語README あり。

【three-role-agent-development-loop-l2c の要件との対応 — 最重要】隔離(作業対象は複製上、原本に触れない)=並列git worktreeが組み込み。複数エージェントの並走=1つのプロンプトを5エージェントに扇形展開し結果を比較して勝者をマージ(generator複数 + evaluator選択の構造そのもの)。人間レビュー点=Annotate AI Diffs(任意のdiff行にコメントを付けてエージェントへ返す、Orcaを離れずレビュー・編集・コミット)。kill-switch/steer=モバイルから監視・操縦、完了通知、どこからでもフォローアップ送信。オーケストレーション=Orca CLI(orca worktree create / snapshot / click / fill でエージェント自身がOrcaを操作できる)。予算・レート管理=Account switcher & usage tracking(Claude/Codexの使用量とレート制限リセット表示、再ログインなしでアカウントをホットスワップ)。

【VPS活用の道】SSH worktrees: リモートの強力なマシンでエージェントを走らせ、手元からファイル編集・git・ターミナルを完全操作。自動再接続とポートフォワーディング込み。加えて orca serve によるヘッドレスLinuxサーバー運用ガイドあり(docs/reference/headless-linux-server.md)。KVM2の資源制約を回避する経路になる。

【その他機能】Design Mode(実Chromiumウィンドウで任意UI要素をクリック→HTML/CSS/切り抜きスクショをプロンプトへ直送)、Terminal splits(Ghostty級WebGLレンダリング、無限分割、再起動を跨ぐスクロールバック)、GitHub & Linearネイティブ(PR/issue/プロジェクトボードをアプリ内閲覧、任意タスクからworktreeを開く)、Drag Files to Agents(VS Codeエディタ全域オートセーブ)、Quick open(worktree/ファイル/エージェント/コマンド/リポジトリ文脈の横断検索)、Computer Use、Rich repo previews、通知と未読状態。

【対応エージェント】ターミナルで動くものは何でも動く。明示: Claude Code / Codex / Grok / Cursor / GitHub Copilot / OpenCode / MiMo Code / Amp / OpenClaude / Antigravity / Pi / oh-my-pi / Hermes Agent / Devin / Goose / Auggie / Autohand Code / Charm(Crush) / Cline / Codebuff / Command Code / Continue / Droid / Kilocode / Kimi / Kiro / Mistral Vibe / Qwen Code / Rovo Dev。在庫の pi-agent-harness-l3(Pi)と buzz-block-l3(Goose)が対応リストに含まれる。

【インストール】brew install --cask stablyai/orca/orca / yay -S stably-orca-bin / 各OSビルド直接取得。モバイルはiOS App Store・TestFlight・Android APK。

【制約】Electronデスクトップアプリであり、日常の開発スタイル(Claude.ai + Hostingerウェブターミナルの対話型)とは前提が異なるため、導入するとワークフロー自体を変えることになる。回転が異常に速く(6,455コミット/806リリース)、READMEが「we ship daily、この機能リストは常に遅れている、changelogが本当の機能リスト」と明言しており仕様が動く前提で使う必要がある。Issues 527/PR 710と未処理が多い。YC-backedのため将来OSS部分が制限される可能性を考慮。テレメトリあり(匿名、opt-out可)。モバイルコンパニオンはデスクトップとのペアリングが前提。**重要: 3者ループのevaluatorを「fresh context / 書込み権限なし」に保つ仕組みはOrca側にはない。worktreeによる隔離は成果物の分離であって文脈の分離ではないため、そこは自分で設計する必要がある。**
- **関連:** three-role-agent-development-loop-l2c(本エントリは実行基盤の最有力候補) / pi-agent-harness-l3(対応エージェント、pi-agent-coreでループを組む場合の実行環境) / buzz-block-l3(Goose対応で接続、ただしBuzzは協調の基層でOrcaは実行環境と層が異なる) / claude-code-templates-l3(--analytics / --chats --tunnel、モバイル監視の類例) / council-of-high-intelligence-l3(協調の別形態) / waggle-l3(ハンドオフ層、補完関係) / loop-architect(プロジェクトスキル) / mcpsnoop-l3(MCP層の観測に対しOrcaはエージェント層)
- **再検討条件:**
  1. three-role-agent-development-loop-l2c を n8n以外の領域で実体化する判断をした時点で、実行基盤の第一候補として評価する(本エントリで最も価値が高い行動)
  2. 並列worktreeで「1プロンプト→複数エージェント→比較」を試す時点で、generator複数化の運用として実測する
  3. KVM2の資源制約でローカル実行が厳しくなった時点で、SSH worktrees + orca serve によるVPS実行を評価する
  4. モバイルからエージェントを監視・操縦する要件が出た時点でコンパニオンアプリを導入する
  5. Website制作(デザイン・LP)でUI調整を反復する時点で Design Mode を評価する
  6. Orca CLI でループをスクリプト化する判断をした時点で worktree create / snapshot の実装を参照する
  7. evaluatorのfresh context分離をOrca上でどう実現するか設計する時点(Orca側に仕組みがないため自作が必要)
  8. v1.x が安定しリリース頻度が落ち着いた時点で仕様の安定性を再評価する
  9. YC-backed企業としてOSSライセンス方針に変更があった時点

---

## 2026-07-30: pixelrag-startrail-l3 — L3投入

- **対象:** https://github.com/StarTrail-org/PixelRAG
- **判断:** L3投入(pixelrag-startrail-l3)
- **根拠:** 文書をパースせずスクリーンショットとしてレンダリングし、VLM(Qwen3-VL-Embedding-2B)で直接埋め込んでFAISS索引化する「ピクセルネイティブ検索」フレームワーク。Apache-2.0。投入価値は4点: (1)図面・複雑表・スキャンPDF等「テキスト抽出で構造が壊れる文書」に対する代替経路として、既存のLightRAG(テキスト+グラフ)を補完する部品になる。(2)MCPサーバもバックエンドも立てずBash経由でrenderを呼びタイル画像を読ませるClaude Codeプラグインの実装例。MCP常駐・認証・トンネル運用コストをゼロにしてエージェントに視覚を与える最小構成の参照。(3)render/embed/index/serveが各段で単体完結する分離設計は、index-first retrievalと同系の設計思想の外部確認事例。(4)LoRAアダプタと学習データ全量をHFで公開しており、埋め込みモデルのドメイン適応の参照実装になる。重複チェック(naive 2クエリ: リポジトリ名 / スクリーンショット・VLM・視覚検索系ドメイン語)で既存エントリなしを確認済み。
- **注記:** 制約: embed/indexは実質GPU必須(device: cuda前提)。Hostinger KVM2(2vCPU/8GB/GPUなし)では索引構築が実行不可のため、自環境で採用可能なのはpixelrag-render単体とClaude Codeプラグインのパターンのみ。serveはCPU可だが事前構築済み索引が前提でWikipedia索引はS3同期のため大容量。trainはルートワークスペースから入れると壊れる(独自のCUDAピン留め環境を持つためtrain/配下から入れる)。成熟度は早期段階(star 28 / fork 0 / リリースなし / コントリビュータ3名)、node_modulesがコミットされており言語構成JSON 93%は実コード量の小ささを意味する。ただし動作するフルパイプライン・HF公開モデル/データセット・828万記事規模のベンチマークという実体があり、コンセプト実装ではないと判断してL3投入。LightRAGの置換ではなくパース不能文書に対する第二経路として位置づける。</notes>
<parameter name="related">layout-preserving-retrieval-hybrid-l2c_lightrag.txt(本L3を経路Bの実装候補とする二経路パターン) / index-first retrieval パターン(段階分離設計の外部確認事例)
- **再検討条件:**
  1. GPU搭載環境(クラウドGPUインスタンス含む)を調達し、レイアウト依存文書の索引構築が実行可能になった時点
  2. 顧客案件で図面・平面図・複雑帳票・スキャンPDFの検索要件が発生し、テキスト抽出型RAGで精度が出ないと判明した時点
  3. 物件マイソク/平面図系の案件で、完成イメージ生成ではなく物件資料の横断検索が要件に入った時点
  4. Claude CodeにMCPを介さず視覚を与える構成を実案件で採用検討する時点
  5. リポジトリが最初のリリースタグを切るか、コントリビュータ・fork数が実質的に増加して破壊的変更リスクが下がった時点
  6. 逆トリガー: 6ヶ月以上コミットが停止し開発放棄と判断できる時点(L3から除去を検討)

---

## 2026-07-30: layout-preserving-retrieval-hybrid-l2c — L2c投入

- **対象:** https://github.com/StarTrail-org/PixelRAG
- **判断:** L2c投入(layout-preserving-retrieval-hybrid-l2c)
- **根拠:** PixelRAG読解から立ち上がった候補パターン。テキスト抽出前提のRAGが構造を失う文書群(図面・平面図・複雑表・スキャンPDF・レイアウト自体が意味を持つ資料)に対し、単一経路への統合ではなく二経路併置で解く構成。経路A=既存LightRAG(テキスト+グラフ+pgvector、無変更)、経路B=レンダリング→タイル化→VLM埋め込み→FAISS。振り分けは投入時に一度確定し、両経路のドキュメントに同一のcustomer ID / document IDを埋めて紐付け、上位の統合クエリ層(既存構成ではHermes相当)でスコアをマージする。中核の設計判断はpgvectorとFAISSを統合しないこと(埋め込み次元・モデル・距離計算が異なるため混ぜると双方の検索品質が劣化する)、および経路Bは追加であって置換ではないこと。既存の「LightRAG全ドキュメントにcustomer IDを埋める」方針の横展開として成立する。</reason>
<parameter name="notes">status:unverified。GPU環境が前提条件のため自環境実証に至っていない。投入前に潰すべき未検証論点5件を本文に明記: (1)テキスト埋め込みのコサイン類似度とVLM埋め込みのFAISS距離のスコア正規化方法、(2)「パースで壊れるか」の自動振り分け判定の精度、(3)両経路への重複投入時の結果重複抑制、(4)GPU調達の損益分岐件数、(5)二経路マージの応答速度がP95要件に収まるか。GPUなしでも進められる段階1-2(レンダリング単体の情報保持性の目視確認 / 振り分け判定ルール策定と対象件数の実数把握)を先に回す設計にしてあり、段階2で「そもそも二経路が必要な規模か」の判断が付く。見送りになる可能性も織り込み済み。L2昇格条件は段階3以降の自環境実証によるverified:self付与、スコア正規化方法の確定、1人運用での保守コスト持続性の実証。
- **関連:** pixelrag-startrail-l3_lightrag.txt(経路Bの実装候補) / index-first retrieval パターン(経路Bも索引で当てて詳細タイルを取る構造を持つ)
- **再検討条件:**
  1. GPU環境を調達し経路Bの小規模索引構築が実行可能になった時点(段階3着手)
  2. 段階1-2(レンダリング単体検証・振り分け判定ルール策定)を実施し、経路Bに回すべき文書件数の実数が判明した時点
  3. 顧客案件でレイアウト依存文書の横断検索が要件化し、テキスト抽出型RAGで精度が出ないと実測で判明した時点
  4. Hermesの統合クエリ層が複数索引のマージに対応する改修を行う時点
  5. 逆トリガー: 段階2の実数把握でレイアウト依存文書が少数と判明し、個別対応で足りると結論した時点(見送りへ変更)

---

## 2026-07-31: open-multi-agent-l3 — L3投入

- **対象:** https://github.com/open-multi-agent/open-multi-agent
- **判断:** L3投入(open-multi-agent-l3)
- **根拠:** TypeScript製の動的タスクDAG型マルチエージェント基盤（MIT、★6.6k、v1.10.0）。既存ナレッジとの噛み合わせが強い3点で投入価値あり。(1) runConsensus の proposer→judge プリミティブが three-role agent development loop L2c の「独立検証役C」の実装参照になり、L2cを未検証→自己検証済みへ進めるための実装基盤候補。(2) planOnly → createPlanArtifact → runFromPlan の計画凍結・再実行機構が、L0-009（自律実行の責任境界）の承認ポイント設計、およびL0-010（合意の有効性判定）軸1（確認軸）の機構的担保の実物モデルになる。(3) shared memory / checkpoint & resume / context management の3サブシステム分離が L0-006（3層メモリアーキテクチャ）の実装例。加えて checkpoint + 予算invariant + observability は loop-architect の Loop Spec 要件（心拍・記憶・停止条件・予算上限）にほぼ1対1対応する。Ollamaによる完全ローカル実行に対応しGPU非搭載VPSでも検証可能。
- **注記:** cronjob github-daily-discovery-yusuke（2026-07-31）経由で発見。web_fetch で実在・ライセンス・機能を直接確認済み。naive mode 重複チェック済み。懸念点として、2026-04-01ローンチで約4ヶ月と若い点、およびStar/Fork比が通常のOSS（10%前後）に対し36%と不自然に高い点をL3本文の「制約・注意点」に明記した。実績評価はエコシステム記載の実利用事例（temodar-agent等）側で行う方針。
- **関連:** three-role-agent-development-loop（L2c）/ L0-006 / L0-009 / L0-010 / loop-architect SKILL / crewai-l3 / openswarm-vrsen-l3 / solace-agent-mesh-l3（アーキテクチャの対極）
- **再検討条件:**
  1. three-role agent development loop L2c の自己検証に着手する時点で、runConsensus を実装基盤として採用するか自前実装するかを比較評価する
  2. cryptopilot または OpenClaw でマルチエージェント構成の実装フェーズに入った時点で、OMAをオーケストレーション層として採用するか判断する
  3. v2.0系のメジャーリリースが出た時点で破壊的変更の影響を再確認する（2026-04ローンチと若く、破壊的変更リスクが高い）
  4. Star/Fork比の異常（★6.6k対fork 2.4k、約36%）について、実利用事例が増えて実績が裏付けられたか半年後に再確認する

---

## 2026-07-31: mcp-devtools-sammcj-l3 — L3投入

- **対象:** https://github.com/sammcj/mcp-devtools
- **判断:** L3投入(mcp-devtools-sammcj-l3)
- **根拠:** Node/Python製の複数MCPサーバーを単一Goバイナリに集約するモジュラーMCPサーバー（Apache-2.0、★148、219リリース）。投入根拠は3点。(1) Hostinger KVM2（2vCPU/8GB、GPU非搭載）上でLightRAG+PostgreSQL+Ollama+MCP+cloudflaredを同居させている現構成に対し、MCPサーバー増設ごとのプロセス積み上がりを1バイナリに畳める点がリソース制約に正面から効く。(2) MCP Proxy ツールにより上流HTTP/SSE MCPサーバー（LightRAG MCP port 9622、n8n、Hermes）を単一入口の背後に集約でき、Skill Resolver MCP構想の実装候補として mcp2cli と並ぶ選択肢になる。(3) セキュリティフレームワーク（prompt injection検知、機密ファイル保護、shell injection検知、監査ログ付きオーバーライド）とOAuth 2.0/2.1リソースサーバーモードが、L0-PRODUCT-CONSTRAINTS 制約3（Unkey+Supabase RLS二層防御）に対するMCPレイヤー側の第三の防御線の実装例になる。副次的に Code Skim（構造のみ返却でトークン削減）が graphify と Repomix の中間粒度を提供し、Agents as Tools（Claude Code/Codex/Gemini CLI）が三役エージェントループの呼び出し経路をMCPに統一できる。
- **注記:** cronjob github-daily-discovery-yusuke（2026-07-31）経由で発見。web_fetch で実在・ライセンス・ツール一覧を直接確認済み。naive mode 重複チェック済みで mcp2cli / mcpsnoop とは役割が異なることを確認。留意点として、作者本人が「自分用に作ったもので商用サポート製品ではない」と明記している個人プロジェクトである点、セキュリティフレームワークがBETA扱いである点、ツールごとの成熟度が🔴〜🟢で混在し API to MCP と Security Override は廃止検討中である点をL3本文に明記した。商用案件の依存先とする場合はフォーク前提。
- **関連:** mcp2cli-l3 / mcpsnoop-l3 / mcp-servers-l3 / smithery-smithery-ai-l3 / schema-driven-lazy-cli（L2c）/ L0-PRODUCT-CONSTRAINTS 制約3 / three-role-agent-development-loop（L2c）
- **再検討条件:**
  1. MCPサーバーを新規に1つ以上追加する必要が生じた時点で、単独サーバー追加ではなくmcp-devtoolsへの集約を採るか判断する
  2. VPSのメモリ逼迫が観測された時点で、MCP層の統合による削減効果を試算する
  3. ナレッジMCPサービスの商品化フェーズで方式C（Unkey APIキースコープ連動）を技術検証する際、本リポジトリのOAuthリソースサーバーモードを下地として参照する
  4. Skill Resolver MCP の実装に着手する時点で、MCP Proxy 方式と mcp2cli 方式を比較評価する
  5. セキュリティフレームワークがBETAを脱した時点で、顧客提供MCPの防御線として採用可否を再評価する

---

## 2026-07-31: solace-agent-mesh-l3 — L3投入

- **対象:** https://github.com/SolaceLabs/solace-agent-mesh
- **判断:** L3投入(solace-agent-mesh-l3)
- **根拠:** 【設計参照専用L3として投入】イベント駆動マルチエージェントフレームワーク（Apache-2.0、★5k、2,257 commits、169リリース、v1.28.3）。Google ADK + Solace AI Connector を統合した「Universal A2A Agent Host」で、A2Aプロトコル経由のピア動的ディスカバリとタスク委譲、Gateways（REST/Web UI/Slack/Teams）によるインターフェース多重化、SAC YAMLによる宣言的エージェント定義を持つ成熟実装。参照価値は、(1) n8nがコネクタ層を担う現構成の「その先」— エージェント同士が疎結合に委譲し合う層 — の完成形として読める点、(2) Gateways抽象がHermesを出力層とする現アーキテクチャに複数入口を生やす構造の参照になる点（Claude Tag接続の設計時）、(3) YAML宣言によるエージェント定義が、非エンジニア顧客に「設定として」エージェントを提示する商品形態の先行例であり L0-002（判断委譲の構造化）の粒度設計に接続する点、(4) evaluation ディレクトリ同梱によりマルチエージェント系OSSの評価基盤の実例が得られ、保留中のRagasベースライン論点（制約1）の参考になる点。
- **注記:** cronjob github-daily-discovery-yusuke（2026-07-31）経由で発見。web_fetch で実在・ライセンス・アーキテクチャを直接確認済み。naive mode 重複チェック済み。【重要】通常のL3（部品在庫）とは区分が異なり「設計参照専用」として投入している。理由はSolace Platform Event Brokerへの中核依存で、2vCPU/8GBのVPSへの追加導入が非現実的なため。L3本文の冒頭に位置づけを明示し、参照対象を4項目（イベント駆動でのタスク委譲設計/artifact共有/A2Aプロトコル実運用形態/ゲートウェイ抽象）に限定した。その他の留意点: Google ADK依存でOpenRouter+Sonnet主力の現構成とモデル層前提が異なる、Teams統合等はEnterprise版機能でOSS版との境界確認が必要、旧バージョンからのアップグレードが公式非サポート。
- **関連:** open-multi-agent-l3（アーキテクチャの対極: イベント駆動疎結合 vs 同一プロセス内動的DAG）/ openswarm-vrsen-l3 / crewai-l3 / hermes-agent-l3 / agent-routing（L2c）/ L0-002 / L0-PRODUCT-CONSTRAINTS 制約1
- **再検討条件:**
  1. 顧客案件が単一n8nワークフローから複数専門エージェントの協調構成へ発展した時点で、SAMの疎結合設計を目標形として参照する
  2. VPSをスケールアップ、または専用のイベントブローカー基盤を別途調達した時点で、設計参照専用から導入候補への区分変更を検討する
  3. Claude Tag（Slackベース）との接続設計に着手する時点で、Gateways抽象を構造参照として読み直す
  4. Ragasベースライン測定（L0-PRODUCT-CONSTRAINTS 制約1）に着手する時点で、evaluation ディレクトリの評価設計を参照する

---

## 2026-07-31: faros-opennswm-lab — 見送り

- **対象:** https://github.com/OpenNSWM-Lab/FAROS
- **判断:** 見送り(faros-opennswm-lab)
- **根拠:** 【見送り】Blueprint駆動のAutoResearchランタイム（idea → experiment → paper → review）。見送り理由は2点。(1) LICENSEファイルが存在せずライセンス未設定のため、そもそも利用不可。(2) README自認で「full DAG scheduling and parallel orchestration」「full experiment execution and evaluation loop」「FAROS frontend console」「DB-backed runtime metadata」が未実装と明記されており、RC（1.1.0-rc1）として中身が伴っていない。commit数6、テスト10 passed のみ。★が短期間で728→2,828に急増している一方コミットが6件という乖離も、実体評価としては減点材料。

ただし1点のみ将来価値がある。Blueprint（ワークフローグラフ・制約・出力契約・検証要件を定義）/ Capability（実行可能な研究ステップ1つを実装）/ Profile（Blueprintを具体的な実行戦略に束縛）/ Provider（LLM・ツール・API・人間レビュー等の実エンジンを供給）という4層分離は、「規約定義者と実行者は別主体であるべき」「データ層と実装層は明確に分離されるべき」という原則の外部実装事例にあたる。これは KNOWLEDGE-DECISIONS.md「将来検討候補メモ」候補1（L0将来候補-A: 責務分離の原理、Responsibility Separation Principle）の裏付け事例として記録する価値がある。特に「LLMは1つのProviderクラスに過ぎない」という設計宣言は、規約層がエンジン層に汚染されない構造を意図的に取った例として参照できる。
- **注記:** cronjob github-daily-discovery-yusuke（2026-07-31）経由で発見。web_fetch で実在確認したところ、リポジトリルートに LICENSE ファイルが存在せず、GitHub側のライセンス表示もなし（README/Activityのみ）。見送り判断のため naive mode 重複チェックは未実施。将来検討候補メモへの追記（L0将来候補-Aの外部裏付け事例として1行）はVPS側 KNOWLEDGE-DECISIONS.md で別途実施が必要。
- **関連:** KNOWLEDGE-DECISIONS.md 将来検討候補メモ 候補1（L0将来候補-A: 責務分離の原理、想定識別子L0-011以降）/ 論点2（コマンド層 = 規約 vs 実行抽象）
- **再検討条件:**
  1. LICENSEファイルが追加され、かつ「Important TODO」記載の実験実行ループとDAGランタイムが実装された時点で、L3投入を再評価する
  2. L0将来候補-A（責務分離の原理）が独立論点として浮上した時点で、本リポジトリの Blueprint/Capability/Profile/Provider 4層分離を外部裏付け事例として参照する
  3. 研究調査・レポート自動生成の顧客案件が発生した時点で、AutoResearchランタイムの構造を再評価する

---

## 2026-08-01: ecc-l3（v2.0.0への更新） — L3投入

- **対象:** https://github.com/affaan-m/ECC
- **判断:** L3投入(ecc-l3（v2.0.0への更新）)
- **根拠:** 【既存エントリの更新】ecc-l3 を v2.0.0-rc.1時点（2026-06-06確認）から v2.0.0安定版（2026-06リリース）の内容へ更新。長らく「psql実行不可」を理由に保留していた更新キューを、lightrag-knowledge-maintenance スキル確立により解消した第1号。反映した差分は9点。(1) control-pane substrate（session adapters + MCP inventory）の追加により、コンポーネント集から制御面を持つ体系へ移行。(2) worktree-lifecycleのサービス化（Longform GuideのParallelizationが運用機構として実体化）。(3) orch-* オーケストレーター族の整理。(4) ecc2 = Rust製control-planeがin-tree alpha（dashboard/start/sessions/status/stop/resume/daemon）。(5) MCP既定コネクタ6→1削減（2026-06監査、chrome-devteoolsのみ、docs/MCP-CONNECTOR-POLICY.md）。(6) ハーネス対応拡張（Kimi/Qwen CLI/Zed/JoyCode・CodeBuddy/Antigravity/Gemini CLI）とECC_AGENT_DATA_HOMEによるハーネス間データ隔離。(7) ECC Hermes operatorの公開（自環境のHermes MCPとは無関係、混線防止の但し書きを本文に明記）。(8) Itô compute CLIブリッジ（ito-compute-cli未公開のため実質利用不可）。(9) Claude Code CLI v2.1.0以降が必須。自環境への含意が最も大きいのは(5)と(6)の2点で、(5)はMCPコネクタ棚卸しの型として直接転用可能、(6)のECC_AGENT_DATA_HOMEはL0-006（3層メモリアーキテクチャ）の具体化事例として読める。
- **注記:** 【更新方式】upload_document の overwrite:True は HTTP 404 で失敗するため、psql直接削除→再投入の2段で実施。pg_dumpバックアップ（backups/pre-ecc-update-20260801.sql、365M）取得後、doc-4cd5d89a3bd42ddee3f667bf61af683d を6テーブル（doc_chunks 3件 / vdb_chunks 3件 / doc_full / doc_status / full_entities / full_relations）からトランザクション内で削除。削除後 inventory.sh で 246/246/246/246 の全数一致を確認し、同名 ecc-l3_lightrag.txt で再投入。【重要な観察】README内でsurface件数が3系統に分裂している（v2.0.0リリースノート=261 skills / Quick Start=67 agents・279 skills・94 shims / v2.0.0-rc.1=66 agents・268 skills・84 shims）。Star数も本文211.9K+に対しページバッジ233kと不一致。初版投入時に付けた「数値主張は鵜呑みにしない」注記の妥当性が裏付けられたため、注記を2項目に拡張して維持した。【記述の分離方針】インストール機構の詳細（install-plan/install-apply 2相分離、SQLite install-state、profile/module/capability 3層スコープ）は intent-driven-skill-resolution-l2c に既に厚く記述済みのため、L3側では要点＋相互参照に留めた。同一内容を2箇所に厚く書くと relationships が重複エッジで太るだけで検索精度が上がらないため。【前提の訂正】当初 KNOWLEDGE-DECISIONS.md の日付見出しで差分を探して空振りしたが、実際は intent-driven-skill-resolution-l2c（2026-07-31投入）の記録内にv2.0.0の内容が詳述されていた。今後の更新時は日付ではなく関連エントリ本文まで含めて検索すること。
- **関連:** intent-driven-skill-resolution-l2c（本リポジトリ由来、インストール機構の詳細記述先）/ instinct-based-continuous-learning-l2c（同じECC由来）/ astrbot-l3（同じくpsql制約で更新保留中、次に処理）/ mcpsnoop-l3（MCPコネクタ監査を実測で行う手段）/ claude-code-templates-l3（カタログ明示選択 vs 意図駆動の対比）/ everything-claude-code-l3 / L0-006 3層メモリアーキテクチャ（ECC_AGENT_DATA_HOMEが具体例）/ L0-007 Progressive Disclosure / lightrag-knowledge-maintenance（本更新で発動した保守スキル）
- **再検討条件:**
  1. ecc2（Rust control-plane）がalphaを脱して一般リリースされた時点で、常駐control-planeの設計をSkill Resolver MCPやLightRAG MCPの常駐化設計の参照として読み直す
  2. 自環境のMCPコネクタ棚卸しに着手する時点で、ECCの6→1削減監査を型として参照しつつ、mcpsnoopによる実測を併用して方針判断ではなく実データで削減する
  3. skills/MCP提供プラットフォームの評価系設計に着手する時点で、AgentShieldのred/blue/auditor構成とA-F評価・exit codeによるCIゲートを再参照する
  4. ito-compute-cliが公開された時点で、GPU調達経路としてItô compute CLIブリッジの実用性を再評価する
  5. ECCがv2.1以降をリリースした時点で、本エントリを同じpsql削除→再投入方式で更新する

---

## 2026-08-01: astrbot-l3（v4.26.7への更新） — L3投入

- **対象:** https://github.com/AstrBotDevs/AstrBot
- **判断:** L3投入(astrbot-l3（v4.26.7への更新）)
- **根拠:** 【既存エントリの更新】astrbot-l3 を v4.25.2時点（2026-06-16確認）から v4.26.7（2026-07-18）へ更新。lightrag-knowledge-maintenance スキル確立により、ECCに続き更新キュー2件目を解消。当初の保留記録は v4.25.2 を目標としていたが、その後リポジトリが v4.26.7 まで進んでおり、記録通りに投入すると即座に2バージョン遅れになるため、最新版で再導出する方針に変更した。最大の変更は v4.26.0 でのバックエンド Quart → FastAPI 移行と複数OpenAPI定義の追加であり、これは機能追加ではなく基盤の入れ替え。本プロダクトの位置づけが「IM常駐ボット基盤」から「OpenAPIを備えたIM統合基盤」へ変わり、n8nから直接叩ける対象になったため、n8nがコネクタ・AstrBotがIM入口という役割分担が現実的になった点が自環境への最大の含意。第二の含意はナレッジベース機能の成熟で、TEI rerankプロバイダ、embedding次元の送信モード設定、KB検索の障害耐性とrerank選択の改善などにより、LightRAG（nomic-embed-text 768dim + pgvector + グラフ）と機能領域が部分的に重なった。ただしAstrBotのKBはIMボットに紐づく利用が前提でグラフ構造やレイヤー設計を持たないため、本文では「代替候補ではなく比較対象」と明示した。第三にセキュリティ強化がv4.26.0に集中しており（パストラバーサル対策、hardlink拒否、サンドボックスのファイル転送とCUAヘルスチェック堅牢化、Future Task所有者検証）、MiniClawの4層防御との対比材料がサンドボックス単体から防御層全体に広がった。加えてMCPクライアントの安定性修正（SSE exit stackリークによるepoll busy-wait、disable時のanyioコンテキスト退出）は、自環境でLightRAG MCPを常駐させている以上、同種問題の参照事例として実用価値がある。運用上の変更点としてPython 3.12以上が必須になり、v4.26.0へ上げる前にv4.25.6を経由する公式推奨がある。
- **注記:** 【保留記録の前提誤りを訂正】2026-07-23の保留記録「astrbot-l3-update-v4.25.2」は、既存エントリが v4.25.2 を反映していない「可能性が高い」という推測で13項目の差分を記録していた。今回DBの既存本文を実際に読んだところ、Star行に「最新 v4.25.2 / 2026-05-30」と明記されており、13項目のうち Agent Sandbox / LINE公式サポート / 自動コンテキスト圧縮 / 1000+プラグイン / LLMOps連携 / デプロイ経路 / STT-TTS / IMプラットフォーム一覧 の8項目は既に本文に含まれていた。実際に欠けていたのは openspec/+AGENTS.md、k8s/、uv導入の詳細、README_ja.md の4項目のみ。【運用への教訓】更新キューを登録する際は、DBの既存本文を確認せずに「反映していない可能性」で差分を記録すると、差分の大半が二重計上される。今後は保留記録の作成時点で psql により既存本文を確認し、実差分のみを記録すること。【更新方式】pg_dumpバックアップ（backups/pre-astrbot-update-20260801.sql）取得後、doc-580b73c2794ed0299edcc38cb205bdd7 を6テーブル（doc_chunks 2件 / vdb_chunks 2件 / doc_full / doc_status / full_entities / full_relations）からトランザクション内で削除。inventory.sh で Total 246 を確認（processed=245 はECC再投入分のグラフ抽出中による一時差、実害なし）。同名 astrbot-l3_lightrag.txt で再投入。【確度の明示】v4.26.0〜v4.26.5 はリリースノート本文を確認済み。v4.26.6 / v4.26.7 はリリース一覧の要約からの取得のため詳細未確認であり、本文にその旨を明記した。
- **関連:** astrbot-l3-update-v4.25.2（2026-07-23の保留記録、本件で解消。ただし差分の前提に誤りあり）/ ecc-l3（同じくpsql制約で保留していた更新、2026-08-01に先行解消）/ miniclaw-sandbox-pattern-l2c（サンドボックス4層防御、Agent Sandbox＋防御層の対比対象）/ hermes-agent-l3（LINE経路の代替・補完候補）/ openspec-l3（openspec/採用の実例）/ claude-mem-l3（自動コンテキスト圧縮の同系統）/ voxcpm-l3（TTS比較対象）/ mcpsnoop-l3（MCPクライアント挙動の実測手段）/ LightRAG本体（KB機能の部分的競合・比較対象）/ n8n関連ナレッジ（OpenAPI経由の連携先）/ lightrag-knowledge-maintenance（本更新で発動した保守スキル）
- **再検討条件:**
  1. 日本の中小企業向け案件で「LINEから社内ナレッジに問い合わせる」要件が出た時点で、AstrBot（LINE公式対応）を Hermes の代替・補完として評価する。その際はFastAPI移行後のOpenAPIをn8nから叩く構成を第一候補とする
  2. 顧客に渡すIMボットにナレッジベースを持たせる要件が出た時点で、LightRAG連携（MCP経由）とAstrBot内蔵KB（TEI rerank）のどちらを採るか比較評価する
  3. エージェントのコード実行を隔離する要件が出た時点で、AstrBot Agent Sandbox＋v4.26系の防御層（hardlink拒否、パストラバーサル対策、CUAヘルスチェック）と MiniClaw の4層防御パターンを比較する
  4. 自環境のLightRAG MCPで接続断・リソースリーク・epoll busy-wait 等の症状が出た時点で、AstrBotのMCPクライアント修正（#8307 / #9132 / #9070）を実装参照する
  5. OpenSpec（スペック駆動開発）の実適用例が必要になった時点で、AstrBot の openspec/ ディレクトリ構成とAGENTS.mdを参照する
  6. 商用サービスに組み込む判断をする時点で AGPL-3.0 の影響を精査する（ソース開示義務、EULA.md の内容確認）
  7. 自環境の TTS 選定時に AstrBot がサポートする TTS 群（ElevenLabs追加済み）と VoxCPM を比較する
  8. v4.27系がリリースされた時点で、本エントリを同じpsql削除→再投入方式で更新する

---

## 2026-08-01: layout-preserving-retrieval-hybrid-l2c v1.1(対象拡張) — L2c投入

- **対象:** https://github.com/StarTrail-org/PixelRAG
- **判断:** L2c投入(layout-preserving-retrieval-hybrid-l2c v1.1(対象拡張))
- **根拠:** v1.0(静的文書のみ)を時間軸メディア(画面録画動画)へ対象拡張。新規L2cを立てず既存エントリの拡張とした理由は、構造が完全に同一(振り分け → 二経路 → 共通キー紐付け → 統合クエリ層)であり、動画は新しいパターンではなく新しい適用対象にすぎないため。新規作成すると同一原理が3エントリに分散し、既にバックログにある同テーマ重複調査を悪化させる。中核命題「テキスト化の過程で失われる情報は、テキスト化せずピクセルのまま索引する」をセクションとして新設し、静的文書と時間軸メディアを一つの原理の下に統合した。動画版の結合キーは timestamp(静的文書版の customer ID / document ID を引き継ぐ)。画面録画が最適適用対象である根拠2点: (1)PixelRAG公開LoRAアダプタ(wiki-screenshot-embedding-lora)はWebページのスクリーンショットで学習されており、チュートリアル・デモ・ウェビナー・会議の画面共有のフレームは分布上ほぼ同一。追加学習なしで実用精度が出る可能性が高い。逆に実写映像は分布外でありベースモデルまたは別バックボーンへの切り替え判断が必要。(2)画面録画は静止時間が長くdedup圧縮率が極端に高いため、GPU損益分岐が静的文書版より大幅に有利。結果として本パターンは静的文書単体より画面録画を含めた方が成立しやすいという逆説的性質を持つ。既存資産との相互補完が成立することも記録: claude-video のフレーム重複排除(16x16グレースケール + 平均絶対差分)がPixelRAG側のフレーム数爆発を抑え、PixelRAGの索引が既存動画パイプラインの「フレームを抽出時に一度見て捨てる」構造(視覚索引が永続化されず後から画面を引けない)を埋める。片方だけでは成立しない組み合わせである点が記録価値の中心。PixelRAGの5パッケージ分離設計により render のみを動画フレーム抽出に置換し embed/index/serve を無変更で再利用できる。
- **注記:** status:unverified 継続。時間軸メディア固有の未検証論点を4件追加(通算10件): (7)dedupは代表フレームのみ残すため各フレームがカバーする時間区間を点ではなく区間で保持しないと文字起こしとの対応がずれ結合キーが機能しない、(8)文字起こしが既に言及している内容を画面も映すケースでの経路間冗長の抑制ルール、(9)視覚検索が正しい瞬間を当てたかの正解データがなくRagas系指標をそのまま適用できない、(10)混在コーパスでの画面録画/実写の自動判別手段。GPU不要の検証段階として段階1v(画面録画1本のdedup圧縮率実測 → GPU損益分岐の分母確定)、段階2v(dedup後フレームをVLMに直接読ませ文字起こしに現れない情報を何件拾えるか計数 → 便益の定量化)、段階2v'(時間区間の持ち方の机上検証)を追加。段階1v-2vは静的文書系の段階1-2より先に着手する価値があると明記(圧縮率が高く損益分岐が有利、便益も件数として数えやすい)。適用しない条件に実写映像主体・静止区間が少ない動画を追加。

【更新手順の記録】upload_document の overwrite:true は HTTP 404(Error deleting old doc)で失敗。ECC L3 v2.0.0 に続き2件目の確認となり、更新経路が構造的に壊れていることが確定した。ただし今回の検証で重要な挙動が判明: overwriteは削除段で失敗した時点で中断し挿入まで到達しないため、重複レコードは生成されない(失敗は安全側)。psql直接操作で置換を実施。手順: pg_dump(369MB) → doc_name で対象特定(doc-b0a2b7e29023531924aabd81ef96d801) → doc_status.chunks_list から派生チャンクID取得 → トランザクション内で doc_full / doc_status / doc_chunks / vdb_chunks を削除、entity_chunks / relation_chunks は行削除ではなく jsonb 配列から該当チャンクIDのみ除去し空配列になった行のみ削除 → 検証SELECT → COMMIT。結果: 影響42エンティティ中31件・52リレーション中51件が当該文書専属で削除、残りは他文書と共有のため保持。full_entities / full_relations / vdb_entity / vdb_relation は他文書共有ノードのため非対象とし、孤立ノードは再投入時の同名マージに委ねた。

【運用上の注意2件】(1)docker ps -qf name=postgres は lightrag-postgres と geo-postgres の2件にマッチしコマンドが壊れる。コンテナ名を直書きすること。(2)docker exec に -it を付けるとHostingerウェブターミナルでpsqlの出力が表示されない。-it を外すこと。

【別途調査事項】lightrag_doc_full が246件に対し把握件数は221件で25件差がある。workspace別・doc_name重複でのカウントが必要。
- **関連:** pixelrag-startrail-l3_lightrag.txt(経路Bの実装候補) / claude-video-l3_lightrag.txt(フレーム重複排除・トークン予算設計) / ffmpeg-l3_lightrag.txt(フレーム抽出・トラック分離) / meetily-l3_lightrag.txt(会議録音の文字起こし、画面共有検索の適用先) / video-to-knowledge-pipeline-l2c_lightrag.txt(動画→構造化MD→投入。本パターンはその下流に視覚索引を追加する関係) / index-first retrieval パターン
- **再検討条件:**
  1. 段階1v(画面録画のdedup圧縮率実測)を実施し、1時間あたりの代表フレーム数が判明した時点
  2. 段階2v(文字起こしに現れない情報の計数)で便益が定量化され、GPU調達の損益分岐が計算可能になった時点
  3. meetily で蓄積した会議録画に対し、画面共有内容の検索要件が実際に発生した時点
  4. 顧客案件で操作説明動画・オンボーディング動画の横断検索が要件化した時点
  5. GPU環境を調達し経路Bの小規模索引構築が実行可能になった時点(段階3着手)
  6. Hermesの統合クエリ層が複数索引のマージに対応する改修を行う時点
  7. 逆トリガー: 段階1v-2vの実測でdedup圧縮率が想定より低い、または文字起こしに現れない情報がほとんど拾えないと判明した時点(動画拡張部分を見送りへ変更しv1.0相当に戻す)

---

## 2026-08-01: first-principles-of-agent-development-l0(遡及記録 + v2.0分割再構成の決定) — 保留

- **対象:** internal:LightRAG KB横断合成(L2/L3群18件、外部リポジトリなし)
- **判断:** 保留(first-principles-of-agent-development-l0(遡及記録 + v2.0分割再構成の決定))
- **根拠:** 【遡及記録】2026-07-09にLightRAG L2/L3群18件からの横断合成(記憶・マルチエージェント・コンテキスト工学・評価/自己改善・過剰設計抑制の5テーマ)で作成・投入されたL0エントリ。投入時にKNOWLEDGE-DECISIONS.mdへの記録・識別子採番・4項目品質基準チェックが実施されておらず、L0運用ルール8.1の外側で投入されていた。2026-08-01の台帳監査(doc_full 247件 vs 台帳222件の差分調査)で発見。

【評価結果】内容はL0適格でありKB内で最もL0らしい文書と判定。「3つの不変制約(コンテキスト有限/出力確率的/複雑さ複利)→7原則→メタ原則(原則と流儀の判別法・収斂進化テスト)」という導出構造はL0定義の理想形に近く、Phase 1の6件より上位の抽象度を持つ。メタ原則はpattern-type:meta-cognitionの定義そのもの。ただし文書としては品質基準違反が3件: (1)抽象度違反(基準6.2)— DSPy/Inspect AI/Langfuse/Letta/Stagehand/wshobson等のフレームワーク名が証拠として全編に織り込まれ、combination-architect/skill-verifier/loop-architect等のYusuke環境固有スキル名も本文に混入。(2)適用範囲の明示欠落(基準6.3)— 適用条件/適用しない条件の両セクションが不在で7原則が万能視されるリスク。(3)ガバナンス違反(運用ルール8.1)— DECISIONS記録なし・識別子未採番。

【階層矛盾の発見】本文書の原則1はProgressive Disclosureを「コンテキスト経済という原則の一実装」と位置づけるが、Phase 1計画のL0-007はPDを独立したL0原理として投入予定。このまま6件を投入するとL0レイヤー内部で「PDは原理」「PDは原理の実装」という矛盾した階層観が併存し、思考の足場を売る層としての商品品質を毀損する。原則3(maker≠checker)とL0将来候補-A(責務分離)、原則6(蒸留)とL0-006(3層メモリ)にも重なりの兆候あり。

【ガバナンス欠陥の発見】L0設計は制約5でVaultからの抽出を基本方針とするが、本文書はKB内部からのボトムアップ合成という設計時未想定の生成経路で生まれた。L1→L2c→L2の昇格ルールは存在するがL2→L0の昇格ゲートが未定義であり、本件はその未定義経路を通った最初の事例。経路自体は本文書の原則6(蒸留・昇格パイプライン)の実演であり健全なため、禁止ではなくゲートの明文化(3つの問い+4項目品質基準+DECISIONS記録を昇格条件とする)で対処する。
- **注記:** 【決定(Yusuke判断 2026-08-01)】削除・降格・現状維持を退け、Phase 1の6件投入と同バッチでのv2.0分割再構成を採用。理由: 6件は相互参照整理を同時実施する計画のため、本文書のv2.0化と相互参照を一度で済ませられる。

【v2.0分割計画】3層に分解する。(1)L0本体に残すもの: 3制約・7原則・メタ原則・アンチパターン。ツール名を除去し、適用条件/適用しない条件を追加、ファイル仕様5.2の構造に整形、識別子を採番。(2)ツール名による証拠群: 「関連レイヤーとの接続」セクションでL3エントリへの参照リンクに降格(証拠は消さず場所を変える)。(3)運用への組み込み(自スキル連携): 環境固有の運用ルールとしてL1へ分離。併せてL0-007との関係を「Progressive Disclosureはコンテキスト経済の名前付き具体原理」として明文接続し階層矛盾を解消する。原則3とL0将来候補-A、原則6とL0-006の重なりも同バッチで整理する。

【残作業】v2.0化まで現行版はL0としてDB内に残置(検索には引き続きヒットする)。L2→L0昇格ゲートの明文化はL0-LAYER-DEFINITION.md v1.2改訂として6件投入時に反映する。
- **関連:** L0-LAYER-DEFINITION.md v1.1 / KNOWLEDGE-DECISIONS-L0-section-draft-v1.3(Phase 1の6件) / completeness-as-spectrum-l0(L0-008ドラフト) / agreement-validity-assessment-l0(L0-010ドラフト) / 合成元18件(multi-agent-design-patterns-l2, superpowers-full-l2, agent-memory-design-principles-l2 ほか)
- **再検討条件:**
  1. SKILL改訂(Step 4)が完了しPhase 1の6件投入バッチに着手する時点(v2.0分割を同バッチで実施)
  2. 6件投入前に本文書のL0-007/L0-006/L0将来候補-Aとの重なり整理が必要になった時点
  3. L0-LAYER-DEFINITION.md v1.2改訂(L2→L0昇格ゲート明文化)に着手する時点
  4. 逆トリガー: Phase 1投入が3ヶ月以上先送りされ、現行版の階層矛盾が顧客クエリで実害を出し始めた場合(v2.0化のみ先行実施に切り替え)

---

## 2026-08-08: openmontage-calesthio-l3 — L3投入

- **対象:** https://github.com/calesthio/OpenMontage
- **判断:** L3投入(openmontage-calesthio-l3)
- **根拠:** AIコーディングアシスタント(Claude Code / Cursor / Codex / Copilot / Windsurf)を動画制作スタジオ化するエージェンティック動画制作システム。12パイプライン・52ツール・400〜500エージェントスキル。ただし本ナレッジの主用途は「動画を作るツール」ではなく、エージェント設計の参照実装(purpose:reference-primary)。投入価値は4点。

(1)コードオーケストレータが存在しない設計: READMEに「There is no code orchestrator. Your AI coding assistant IS the orchestrator.」と明記。Pythonは道具と永続化のみを提供し、創造的判断・オーケストレーション論理・レビュー基準・品質基準は全てYAMLマニフェスト+Markdownスキルという可読な指示ファイルに置かれる。SKILL中心でプロダクション級システムを組んだ場合の現存最大規模の実例であり、SKILL駆動開発を進める自環境にとって直接の参照価値が高い。

(2)3層ナレッジアーキテクチャがLightRAGの層構造と対応: Layer1(tools/+pipeline_defs = 何が存在するか)/ Layer2(skills = どう使うか)/ Layer3(.agents/skills = どう動くか)。各ツールが依存Layer3スキルを宣言する仕組みも既存の相互参照設計と同型。独立した実装者が同型構造に到達した収斂進化の事例であり、層分離が流儀ではなく原則であることの傍証になる(first-principlesのメタ原則の収斂進化テストを満たす)。

(3)品質ゲートと監査証跡が実運用されている: レンダー後にffprobe検証・4箇所フレーム抽出・音声レベル解析・納品約束検証・字幕確認を自動実行し、レビューが落ちたら動画を提示しない(maker≠checkerの実装)。スライドショーリスクを6次元分析で機械判定。プリコンポーズ検証ゲートでGPU時間浪費前に壊れた計画をブロック。7次元スコアリング(タスク適合30%/品質20%/制御15%/信頼性15%/コスト効率10%/レイテンシ5%/継続性5%)でプロバイダを選定し代替案・確信度・理由を判断証跡に記録。予算統制は見積→予約→精算の3段階でobserve/warn/capの3モード、既定$0.50でアクション単位承認・総額$10上限。three-role-agent-development-loop-l2が扱うmaker≠checker・予算上限・検証可能な停止条件の、実運用参照実装として機能する。

(4)承認ゲートのUI実装(Backlot): ストーリーボードが実際の承認ゲートとして機能し、シーン単位コンタクトシート(テイク・プロンプト・単価・品質スコア)でレンダー前に視覚を承認する。チェックポイントライターは承認記録のない「完了」ゲートステージを拒否し、上書きされたチェックポイントもゲート遷移を含めてアーカイブされる。L0-005(段階的合意形成)やL0-009(自律実行の責任境界)が原理として記述する内容のUI実装例。

重複チェック(naive: リポジトリ名)で既存エントリなしを確認済み。動画制作の需要が現時点で発生していないためL2c化は見送り、L3投入のみとした(Yusuke判断 2026-08-08)。
- **注記:** 制約・リスク: (1)AGPL-3.0のため顧客向けSaaSへの組み込みにはHelixDBと同種のライセンス懸念が立つ。参照・自社利用は問題なし。(2)注目度と成熟度の乖離が激しい — star 36.9k / fork 4.4k に対しリリースなし・commit 276・コントリビュータ3名程度。GitHub Trending 1位でバズ先行の可能性を織り込む必要がある。(3)ローカル動画生成(WAN 2.1/Hunyuan/CogVideo/LTX-Video)はGPU必須でHostinger KVM2では実行不可。ただしゼロキー構成(Piper TTS + Archive.org/NASA/Wikimedia + Remotion/HyperFrames + FFmpeg)ならGPUなしで動作する。(4)READMEにスポンサー枠が埋め込まれており、プロバイダ選定の中立性は額面通りに受け取らない。(5)Ollama/LM Studioによるローカルapproach LLM対応は「Coming soon」で未実装。

実コスト実績がREADMEに開示されている点は良質: 70秒歴史エレジー$0.02 / Ghibli風アニメ(FLUX 12枚)$0.15 / 製品広告(OpenAIキーのみ)$0.69 / 60秒Pixar風短編(Kling v3 6クリップ)$1.33。

技術的に最も特徴的なのはドキュメンタリーモンタージュパイプライン: Archive.org・NASA・Wikimedia Commons等からCLIP検索可能なコーパスを構築し実際のモーション映像を取得して編集する。「静止画を数枚アニメ化して動画と称する」手法ではなく、有料動画生成APIなしで実写映像から編集済み動画を作る経路。

全パイプラインが research → proposal → script → scene_plan → assets → edit → compose の同一構造化フローを共有し、各ステージに専用ディレクタースキル(実行方法を教えるMarkdown)が対応する。
- **関連:** ffmpeg-l3_lightrag.txt(ポストプロダクション基盤) / remotion-l3_lightrag.txt(React合成エンジン) / claude-video-l3_lightrag.txt(動画のトークン予算設計) / three-role-agent-development-loop-l2_lightrag.txt(maker≠checker・予算上限・停止条件の設計。本リポジトリはその実運用参照実装) / over-engineering-guard-pipeline-l2c_lightrag.txt(実装ゲートの思想が共通) / first-principles-of-agent-development-l0_lightrag.txt(原則2/3/4/5の実装例、層分離の収斂進化テスト事例)
- **再検討条件:**
  1. note.com記事用の解説動画、または顧客向けサービス説明動画・オンボーディング動画の制作需要が発生した時点(ゼロキー構成での実行検証に着手)
  2. SKILL駆動オーケストレーションの設計を自環境で本格的に組む時点(YAMLマニフェスト+Markdownディレクタースキルの分離構造を参照)
  3. loop-architectのLoop Spec設計を改訂する時点(予算統制の見積→予約→精算3段階、observe/warn/capモード、アクション単位承認閾値を参照)
  4. 承認ゲートのUI設計に着手する時点(Backlotのコンタクトシート方式・チェックポイントライターによる未承認完了の拒否を参照)
  5. first-principles L0のv2.0分割時(原則2/3/4/5の実装例および層分離の収斂進化事例として証拠に組み込む)
  6. 顧客向けSaaSへの組み込みを検討する場合はAGPL-3.0の再評価が必須
  7. 逆トリガー: 6ヶ月以上コミットが停止し開発放棄と判断できる時点、またはstar数に対して実装が伴わないことが判明した時点(L3から除去を検討)

---

## 2026-08-12: shannon-keygraph-l3 — L3投入

- **対象:** https://github.com/KeygraphHQ/shannon
- **判断:** L3投入(shannon-keygraph-l3)
- **根拠:** Claude Agent SDKを実運用規模で動かした数少ない公開実装。セキュリティ診断ツールとしてではなく、長時間自律エージェントの実装リファレンスとしてL3投入。主要参照点は4つ: (1) workspace + gitコミット粒度のチェックポイント/レジューム設計 — L0-006(3層メモリ)の実行時記憶の具体実装、(2) Temporal + 使い捨てDockerワーカー(docker run --rm)+ 呼び出し単位タスクキューによる実行隔離、(3) Phase3(仮説生成)とPhase4(実証)を別エージェントに分離したmaker≠checker構造、"No Exploit, No Report"という検証可能な停止条件、(4) small(Haiku)/medium(Sonnet)/large(Opus)の3ティアモデル割り当てと約$50/回・1〜1.5hという実測コストレンジ。加えてlogin_flowの自然言語ステップ+プレースホルダ置換は非エンジニア向け入力設計の参照、Shannon Proのデータプレーン(顧客インフラ)/コントロールプレーン(ベンダ)分離は企業向けAIサービスの分離設計の参照。重複チェック3ステップ実施済み(naive: リポジトリ名/URL、hybrid: セキュリティ診断・マルチエージェント・Temporal)、既存エントリなし・セキュリティ診断ドメイン自体が未カバーであることを確認。規模はstar 44k/fork 5.1k、v1.4.0(2026-05-28)、TypeScript 92.5%、XBOWベンチマーク96.15%(100/104)。制約として本番実行禁止(破壊的副作用あり)、書面許可必須、ホワイトボックス専用、prompt injection耐性なし、AGPL-3.0(SaaS提供時は改変公開義務)、カバー範囲はAuth/Authz・Injection・XSS・SSRFのみ、WindowsはWSL2のみをナレッジ本体に明記。
- **注記:** purpose:reference-primary。実運用ツールとしてではなく実装リファレンスとしての投入。L2c候補メモをナレッジ本体末尾に記載(チェックポイント/レジューム設計の切り出しは別実装との突合後に判断)。Router Mode(claude-code-router)はsunset予定でLiteLLM等のAnthropic互換プロキシへの移行が必要な点も記載済み。
- **関連:** L0-006(3層メモリアーキテクチャ) / L0-009(自律実行の責任境界) / loop-architect SKILL / openmontage-calesthio-l3 / ecc-l3
- **再検討条件:**
  1. クライアント案件でWebアプリのセキュリティ診断・脆弱性検証が要件として発生した時点(Lite実運用の可否をAGPLとコスト$50/回で再評価)
  2. 自社開発物(OpenClaw等)を外部公開する前段でステージング環境の診断が必要になった時点
  3. 長時間自律エージェントのチェックポイント/レジューム設計をL2cパターン化する際、Shannon以外の実装(Temporal以外のオーケストレータ)を2件目として投入した時点で比較・統合を実施
  4. Shannon Proの提供形態(セルフホストランナー、価格)が公開され、エンタープライズ向け再販/導入支援の商材として検討可能になった時点
  5. Claude Agent SDKのメジャーバージョン更新でShannonのハーネス構造が大きく変わった時点(v2系リリース時)

---

## 2026-08-12: ragflow-infiniflow-l3 — L3投入

- **対象:** https://github.com/infiniflow/ragflow
- **判断:** L3投入(ragflow-infiniflow-l3)
- **根拠:** star 87.3k / fork 10.3k / commit 8,212のApache-2.0 RAGエンジン。単なるRAGライブラリではなくRAG+Agent+管理UI+マルチテナントを統合したプロダクトであり、自己ポジショニングも「context engine」に移行している。二つの参照用途でL3投入。(a) LightRAG運用の弱点に対する設計上の回答: DeepDoc(独自深層文書理解、v0.22以降はMinerU/Doclingをプラガブルに選択可)、テンプレートベース・チャンキング+チャンク分割結果の可視化と人間介入UI、grounded citationsの追跡可視化、orchestrable ingestion pipeline、doc engineのElasticsearch→Infinity差し替え(全文+ベクトルを1エンジンに寄せる方向性でHelixDB検討と同系譜)。特にチャンキングの可視化・介入UIは、LightRAG運用で「チャンクがどう切れたか見えない/後から直せない」というボトルネックへの直接の回答であり、layout-preserving-retrieval-hybrid-l2cのパスA/パスB設計の比較対象になる。(b) ナレッジMCPサービス商品化における業界標準ラインの把握: Confluence/S3/Notion/Google Drive/Discordのデータソース同期、Feishu/Discord/Telegram/Lineのチャットチャネル対応、GPT-5系/Gemini 3 Pro/DeepSeek v4のマルチプロバイダ、MCP+agentic workflow+Memory(2025-12)、マネージドクラウドとセルフホストの併売、Helmチャート+管理コンソール。加えてOpenClaw向け公式Skill配布(2026-03-24)は、RAGエンジン側がエージェントハーネスに対してSkillを出す配布形態の先行例として参照価値がある。
- **注記:** purpose:reference-primary + purpose:competitive-analysis。自社基盤への導入候補ではなく参照・競合分析用途としての投入である旨をナレッジ本体冒頭に明記。リソース要件(4コア/16GB/50GB、ES+MySQL+MinIO+Redisのフルスタック)によりKVM2(2vCPU/8GB)では既存LightRAG/PostgreSQLとの同居が物理的に不可能な点を「導入可否の決定要因」として独立セクション化。LightRAGとの比較表を9観点で収録。L2c候補メモ(チャンキング品質への人間介入ポイントの設計)をナレッジ本体末尾に記載、自社側で介入UIの実装実績がないため候補メモに留める。重複チェック3ステップ実施済み(naive: リポジトリ名/組織名、naive: DeepDoc・チャンキング・Infinity、hybrid: ドキュメント解析・RAGエンジン・引用)、既存エントリなし。RAG基盤系はrag-anything-l3 / pixelrag-startrail-l3 / microsoft-graphrag-l3 が既存だがいずれも別系統。
- **関連:** layout-preserving-retrieval-hybrid-l2c / pixelrag-startrail-l3 / rag-anything-l3 / microsoft-graphrag-l3 / HelixDB(投入保留中) / LightRAG自社基盤
- **再検討条件:**
  1. VPSをRAM16GB以上・4コア以上にスケールアップ、または別ホストを確保した時点(実際にセルフホストして自社LightRAGと比較検証する)
  2. ナレッジMCPサービスの商品仕様策定フェーズに入った時点(データソース同期・チャットチャネル・マルチプロバイダ対応の要否をRAGFlowの機能ラインを基準に判断)
  3. クライアント案件で「非構造化文書(スキャンPDF/Excel/スライド)の解析品質」が要件として発生した時点(DeepDoc/MinerU/Doclingの採用可否を検討)
  4. 自社側でチャンキングの可視化・人間介入UIを実装した時点(L2c「チャンキング品質への人間介入ポイントの設計」の切り出しを実施)
  5. Infinityを単体でL3評価する判断が出た時点(HelixDBと合わせて「全文+ベクトル統合エンジン」の比較を実施)
  6. RAGFlowがv1.0に到達、または破壊的なアーキテクチャ変更が入った時点

---

## 2026-08-12: milvus-l3 — L3投入

- **対象:** https://github.com/milvus-io/milvus
- **判断:** L3投入(milvus-l3)
- **根拠:** star 44.6k / commit 24,780 / releases 164、LF AI & Data Foundation配下(主要コントリビュータZilliz)のApache-2.0ベクトルDB。SIGMOD 2021 / VLDB 2022の論文裏付けを持つベクトルDB領域の事実上のリファレンス実装であり、中立ガバナンスの点で単一ベンダー製品と差がある。三つの参照用途でL3投入。(1)段階的スケールの設計: Milvus Lite(pip installで単一ファイル永続化、SQLite的)→ Standalone(Docker単体)→ Distributed(K8s、compute/storage分離)を同一クライアントAPI(MilvusClient)のまま選べる。RAGFlowが最初から16GB以上を要求するのに対し、クライアント案件でPoCをLiteで始めて要件確定後にStandaloneへ移行する段階導入が設計として成立する数少ない選択肢。(2)全文検索とベクトル検索の統合: BM25をネイティブサポートし、SPLADE / BGE-M3等のlearned sparse embeddingsに対応、denseとsparseを同一コレクションに格納してrerank関数で融合できる。現行のPostgreSQL + pgvector構成で全文検索とベクトル検索が別レイヤー扱いになっている問題への直接の回答であり、HelixDB / Infinityと同じ「1エンジンに寄せる」系譜にありながら成熟度が突出している。(3)商品化設計の参照: マルチテナンシーをdatabase / collection / partition / partition keyの4粒度で分離でき、単一クラスタで数百万テナントを想定。憲章のUnkey + Supabase RLS二層防御と対置してDB側の分離粒度を検討できる。加えてRBAC+TLS+認証必須のセキュリティ、hot/coldストレージ、HNSW/IVF/FLAT/SCANN/DiskANN+量子化+mmapのインデックス選択、ColPaliマルチモーダル検索チュートリアル、Attu/Birdwatcher/Milvus CDC/VTSの運用エコシステムが参照対象。
- **注記:** purpose:reference-primary。ベクトルDB領域のリファレンス実装としての投入。重要な留保点として「Milvusは知識グラフ機能を持たない」ことをナレッジ本体に明記し、LightRAGの単純な置き換え候補ではない旨を比較表とあわせて記述。検討する場合は(a)グラフはLightRAG・ベクトル+全文はMilvusという役割分担、(b)グラフを捨ててハイブリッド検索の質を取る、のいずれかの戦略判断になるため、単独の技術選定として扱わないと明記した。pgvector / HelixDB / Infinity / FAISS / Pinecone との位置関係の比較表も収録。重複チェック3ステップ実施済み(naive: Milvus・ベクトルデータベース、hybrid: ベクトル検索・pgvector・Pinecone・HNSW)、Milvus単体のL3エントリは存在せず。pgvector・FAISSは既存ナレッジ内で言及があるのみ。L2c候補メモ(PoCから本番への段階的スケールを前提としたデータストア選定)を本体末尾に記載、自社での段階移行の実施実績がないため候補止まり。
- **関連:** LightRAG自社基盤 / HelixDB(投入保留中) / ragflow-infiniflow-l3(Infinity) / layout-preserving-retrieval-hybrid-l2c / rag-pipeline-patterns-l2 / agent-memory-design-principles-l2
- **再検討条件:**
  1. クライアント案件でPoC規模のベクトル検索が必要になった時点(Milvus Liteを第一候補として検討、pip installのみで開始できる)
  2. LightRAGの全文検索とベクトル検索の分離がボトルネックとして顕在化した時点(sparse+dense同一コレクション+rerank融合の構成を実測比較)
  3. ナレッジMCPサービスのマルチテナント分離設計を確定する段階に入った時点(4粒度分離とUnkey+Supabase RLSの二層防御を対置して検討)
  4. 知識グラフを中核価値として維持するか、ハイブリッド検索の質を優先するかの戦略判断を行う時点(本エントリの比較表を判断材料とする)
  5. HelixDBのL3投入を実施する時点(graph+vector統合という同方向の候補として比較を実施)
  6. layout-preserving-retrieval-hybrid-l2cのパスB実装に着手する時点(ColPali統合を実装経路として評価)
  7. VPSをスケールアップしMilvus Standaloneの同居が可能になった時点(KVM2 8GBでのメモリ配分実測が前提)

---

## 2026-08-17: book-to-skill-l3 — L3投入

- **対象:** https://github.com/virgiliojr94/book-to-skill
- **判断:** L3投入(book-to-skill-l3)
- **根拠:** star 22.4k / fork 2.4k / commit 146のMITライセンスのAgent Skillコンバータ。技術書PDF・文書フォルダをGitHub Copilot CLI / Amp / Claude Codeで共通利用可能なAgent Skill形式に変換する。三つの参照用途でL3投入。(1)L0-007(Progressive Disclosure)の実装リファレンス: SKILL.md(中核メンタルモデル+章インデックス、~4,000 tokens、常時ロード)と chapters/ch*.md(章ごと1ファイル、~1,000 tokens、オンデマンド)の分離を、トークン予算という定量指標つきで具体化している。章ファイルはスキル予算に計上されない設計。さらに patterns.md(技法・アルゴリズム・設計パターン)と cheatsheet.md(意思決定テーブル)の分離が、本ナレッジベースのL2(組み合わせパターン)とL0(判断原理)の分離と同型であり、レイヤー設計の発想が一致する。「要約ではなく構造」を明示的な設計目標に置いている点も、LightRAG投入時の構造化方針のテンプレートになる。(2)構造化の定量的正当化: 「Discovery Loop Tax(発見ループ税)」という定式化 — PDFを読むエージェントは毎ターン目次を再取得し行き来し全体を再処理するナビゲーションコストを払うが、book-to-skillはその構造化コストを変換時に1回だけ支払う。実書籍での計測でコンテキスト丸ごと投入比24×〜51×のトークン削減。tools/discovery_tax.py で自己計測可能。「なぜ生PDFを渡さず構造化してLightRAGに入れるのか」への定量的回答として流用できる。(3)事業観点: Beyond booksとして社内ドキュメント(ADR/Runbook/オンボーディング)、ブランド・デザインシステム、研究クラスタ、RFC/API仕様/コンプライアンス文書を挙げており、クライアントの既存ドキュメント資産をSKILL化する納品物が構成できる。n8n自動化 → Claude Code導入 のアップセル経路の中間商材として位置付け可能。加えてアーキテクチャ面で「決定論的なPython extractor」と「仕様駆動のLLM generator」を明確に分離している設計、update/fold-inによる増分更新、tools/validate_skill.py --lens claude|copilot|amp によるホスト規約検証(自作SKILL全般に流用可)、GitHub publish(private既定)→ npx skills add の配布経路が参照対象。
- **注記:** purpose:reference-primary + purpose:tooling。既存skill系エントリ8件(skill-creator / skill-optimization-methods / skill-pdf-reading / skill-file-reading / skill-xlsx / skill-pdf / skill-product-self-knowledge / claude-skill-manager-design-patterns-l2c)はいずれも「スキルの作り方・使い方」であり、「既存文書からスキルを自動生成する」ものは未カバーであることを確認して投入。skill-verifierとの関係を明記: validate_skill.py はホスト規約準拠チェック、skill-verifier はスコアリングと自動改善ループで役割が異なり競合しない。生成 → validate(規約) → verify(スコアリング) の直列構成が組める点をナレッジ本体に記載。著作権セクションを独立させ、クライアント案件で使う場合は「顧客が権利を保有する文書のみ」に限定する原則を明記(第三者著作物から生成したスキルは配布不可)。日本語文書での抽出・構造化品質が未検証である点をリスクとして明記。重複チェック3ステップ実施済み(naive: リポジトリ名・書籍スキル変換、hybrid: ドキュメントのナレッジ化・オンデマンド読み込み・トークン削減)、既存エントリなし。L2c候補メモ(文書資産をエージェント可読な構造に変換するメディア横断パターン)をナレッジ本体末尾に記載、自社での実行実績がないため日本語文書での実測後に判断とした。
- **関連:** skill-creator-l3 / skill-optimization-methods-l3 / skill-pdf-reading-l3 / skill-file-reading-l3 / claude-skill-manager-design-patterns-l2c / video-to-knowledge-pipeline-l2c / ragflow-infiniflow-l3 / L0-007(Progressive Disclosure) / skill-verifier(プロジェクトSKILL)
- **再検討条件:**
  1. 日本語技術書または日本語社内文書で実際に変換を実行し、抽出・構造化品質を実測した時点(現在未検証。多言語対応はsponsor資金での改善項目とされている)
  2. クライアントから既存ドキュメント資産(業務マニュアル・社内規程・製品仕様)のAI活用相談を受けた時点(顧客が権利を保有する文書に限定した上で納品物として設計)
  3. 自社の運用ドキュメント(RESUME.md / KNOWLEDGE-INDEX.md / DATA-SCHEMA.md 等 /docker/lightrag/docs/ 配下)をSKILL化する判断をした時点
  4. video-to-knowledge-pipeline-l2c と突き合わせてメディア横断のナレッジ変換パターンをL2c化する際(共通構造として決定論的抽出層/LLM構造化層/オンデマンド分割/増分更新が抽出できる見込み)
  5. skill-verifier との直列構成(生成 → validate_skill.py → skill-verifier)を実際に組んだ時点でL2c化を検討
  6. Agent Skills標準(agentskills/agentskills)に破壊的変更が入った時点、または対応ホストが増減した時点

---

## 2026-08-18: lightpanda-browser-l3 — L3投入

- **対象:** https://github.com/lightpanda-io/browser
- **判断:** L3投入(lightpanda-browser-l3)
- **根拠:** star 33.6k / commit 8,580、Zig 0.15.2で一から書かれたAIエージェント・自動化専用ヘッドレスブラウザ。Chromium/Blink/WebKitを基盤とせず、グラフィックレンダリングエンジンを持たない設計。四つの理由でL3投入。(1)リソース効率が自社VPS制約への直接の回答: AWS m5.large上で実ページ933件の計測で、100ページあたりメモリ123MB(Headless Chromeは2GB、約16分の1)、実行時間5秒(同46秒、約9倍速)。Hostinger KVM2(2vCPU/8GB)で既存LightRAG+PostgreSQLと同居する前提では、Headless Chromeの2GBは現実的でないが123MBなら成立する。営業リスト自動生成パイプラインの設計で最大の技術的不確実性としたVPSメモリ配分問題に対し、JS実行を諦めずに解決する経路を提供する。(2)移行コストが極めて低い: CDPサーバー互換のため lightpanda serve --port 9222 を起動しPuppeteer/PlaywrightのbrowserWSEndpointを差し替えるだけで、スクリプト本体を書き換えずにエンジンだけ交換して効果測定できる。加えて --dump markdown で取得と同時にMarkdown化できLightRAG投入の前処理が1コマンドで完結、--obey-robots でrobots.txt遵守を担保できる(営業リスト案件の法務・倫理面のガードレールとして機能)。(3)Agent mode + PandaScriptのコスト構造: 自然言語でブラウザを操作しセッション出力を素のJavaScript(PandaScript)としてエクスポートでき、lightpanda run で再生する。スクリプトは決定論的でトークン不要のため本番実行時にモデルが不要。browser-use等が毎回LLMを呼ぶのに対し、探索フェーズのみLLMを使い確定手順を焼き付ける設計であり、定期巡回のような反復用途ではコスト構造が根本的に変わる。Anthropic/OpenAI/Gemini/Vertex AI/HuggingFace/Ollama対応。(4)ネイティブMCPのセッション設計: HTTPトランスポート時にMcp-Session-Idヘッダで各接続を独自のブラウジングセッション(独自のページ・Cookie・メモリ)にルーティングし、同一IDを送れば共有、省略すれば分離という形で「分離」と「共有」を同一メカニズムで切り替える。マルチエージェント環境の状態管理パターンとして参照価値がある。session_new/session_list/session_close ツールとDELETE /mcp で明示管理可能。専用Agent Skillが lightpanda-io/agent-skill に存在。
- **注記:** purpose:reference-primary + purpose:candidate-adoption。参照用途に留まらず、進行中の営業リスト自動生成パイプライン(WF-C 定期巡回)の実行エンジン採用候補として位置付けた点が他のL3と異なる。既存のブラウザ自動化系エントリ(playwright-cli-l3 / browser-use-l3 / stagehand-l3 / scrapling-l3 / firecrawl-l3 / crawl4ai-l3)はいずれもブラウザ上のレイヤーまたはマネージドAPIであり、ブラウザエンジンそのものは未カバーであることを確認して投入。他候補6件との位置関係比較表をナレッジ本体に収録。Beta段階でCORS未実装、クラッシュしうるため「本番の基幹処理に単独で据えるのは時期尚早、フォールバック経路(Playwright等)を用意する設計が前提」と明記。AGPL-3.0のSaaS提供時改変公開義務、musl系Linux非対応、テレメトリ既定有効(クライアント環境設置時は無効化検討)もリスクとして記載。重複チェック3ステップ実施済み(naive: Lightpanda・Zig・ヘッドレスブラウザ、hybrid: CDP・Puppeteer・Playwright・メモリ消費)、既存エントリなし。L2c候補メモ(探索フェーズはLLM/本番フェーズは決定論的スクリプトという二段構えのコスト設計)をナレッジ本体末尾に記載。DSPyのコンパイルやPlaywrightのcodegenに同型構造が見られるため、2件目以降との突合時に切り出しを判断する。
- **関連:** playwright-cli-l3 / scrapling-l3 / firecrawl-l3 / crawl4ai-l3 / browser-use-l3 / stagehand-l3 / shannon-keygraph-l3 / 営業リスト自動生成パイプライン(プロジェクト) / L0-009(自律実行の責任境界)
- **再検討条件:**
  1. 営業リスト自動生成パイプラインのPhase 1(VPSメモリ実測)を実施する時点で、Scrapling単体・Lightpanda併用の両構成を実測比較する
  2. 巡回対象にJavaScript実行必須のサイト(SPA・無限スクロール・インスタント検索)が含まれることが判明した時点(Scrapling単体では取得できないため実行エンジンとして評価)
  3. WF-Cの巡回手順が確定し反復実行フェーズに入った時点(Agent mode → PandaScript焼き付けによるLLMコスト削減を検証)
  4. LightpandaがBetaを脱してGAに到達した時点、またはCORS(#2015)が実装された時点(本番基幹処理への採用可否を再評価)
  5. クライアント向けサービスにブラウザ自動化を組み込む判断をする時点(AGPL-3.0の改変公開義務とテレメトリ無効化の要否を法務観点で確認)
  6. Crawl4AIの実行エンジンをLightpandaに差し替える構成を検証する機会が生じた時点
  7. DSPyのコンパイルやPlaywrightのcodegenと突き合わせて「探索LLM/本番決定論」パターンをL2c化する2件目の事例が揃った時点

---

## 2026-08-22: openbot-copilotkit — 見送り

- **対象:** https://github.com/CopilotKit/openbot
- **判断:** 見送り(openbot-copilotkit)
- **根拠:** CopilotKit製のAIコワーカープラットフォーム(MIT、Bun + React + Hono + PostgreSQL/pgvector)。各Botに専用のコンピュータ(独自のChromium・ログイン・ワークスペース)を与え、全アクションを実行前に判定し実行後に記録する設計。エージェントガバナンスの実装として内容は優れているが、以下4点により現時点では見送る。(1)成熟度が不足: commit 15件、star 1.2k、READMEに公式にAlpha表記があり「早期段階でrough edgesとバグを想定せよ」と明記されている。同セッションで投入したShannon(commit 8,580)、Milvus(commit 24,780)、RAGFlow(commit 8,212)と比べて桁が違い、現時点で「参照実装」と位置付けるには実績が足りない。(2)ライセンス依存でセルフホスト完結しない: MITだが、CopilotKit Intelligenceのプロジェクトとライセンストークンが必須で、durable threadsとmemoryが同社マネージドサービスに依存する。COPILOTKIT_LICENSE_TOKEN と INTELLIGENCE_API_KEY がないとAPIサーバーが起動しない。自社基盤の設計思想(1人運用・セルフホスト完結)と整合しない。(3)リソース要件が現行環境と逆行: Bot1体につきコンテナ1つ + Chromium1つを払い出す設計のため、KVM2(2vCPU/8GB)では動作しない。同セッションでLightpandaを低メモリ化の候補として評価した方向と逆行する。(4)前提となるプロトコルが未投入: OpenBotの中核はAG-UI(ag-ui-protocol/ag-ui)への準拠であり、ガバナンスがフレームワークではなくプロトコルに乗る設計。OpenBotを入れるより先にAG-UIプロトコル自体をL3投入する方が、寿命が長く参照価値も高い。順序として先にプロトコル、次に実装例が正しい。
- **注記:** 技術的な内容自体は評価が高いが、成熟度とライセンス依存の観点で現時点の投入を見送る。設計として参照価値が高い箇所は以下のとおりで、再検討時にはこの観点から評価を再開する。(1)ゲートウェイが唯一の経路: ターゲット解決 → ポリシー評価 → 監査行の書き込み → 実行 の順序が強制され、記録が存在しない状態で動く経路が構造的に存在しない。(2)CELポリシーのfail closed設計: tool.name / intent / bot.id / actor.id / page.url / page.host / element.* / key / file.* / mcp.* を検査でき、denyをallowより先に評価、ポリシー欠如は何も許可しない、ルール破損は開放ではなく拒否に倒れる。(3)Take the wheel: ログイン壁や2FAでBotが助けを求め、人間が同一パネルで操作を引き取る。computer.help_requested / computer.control_taken / computer.control_released として記録され、人間が運転中はBotのアクションをキューせず拒否する。(4)シークレットの非記録: 秘密が要求された事実とその長さのみを記録し、内容はトランスクリプトに残さない。(5)AG-UIプロトコル準拠: LangGraph / Mastra / CrewAI / Pydantic AI / Google ADK / 手書きのいずれもBotとして同じ形で到着し、ガバナンスがフレームワークではなくプロトコルに乗る。(6)MCPガバナンス: readと明示的に分類されないツールは全てwrite扱いとする保守的既定。(7)1Botにつき1コンピュータ: supervisorが専用コンテナ・専用/workspaceボリューム・専用ブラウザプロファイルを払い出し、COMPUTER_RUNTIME=runsc でgVisor下実行も可能。computersは127.0.0.1にバインドしコンテナ単位トークンを要求する。これらはL0-009(自律実行の責任境界)の3軸AND判定を製品として具体化したものと読める。
- **関連:** L0-009(自律実行の責任境界) / shannon-keygraph-l3 / lightpanda-browser-l3 / buzz-block-l3(hash-chain監査ログ) / AG-UIプロトコル(未投入・先行投入推奨)
- **再検討条件:**
  1. AG-UIプロトコル(ag-ui-protocol/ag-ui)をL3投入した時点で、その実装例としてOpenBotを再評価する(こちらが先行すべき順序)
  2. OpenBotがAlphaを脱してBeta以降に到達し、commit数・リリース実績が実用水準に達した時点
  3. CopilotKit Intelligence依存が解消され、durable threads/memoryをセルフホストで完結できるようになった時点
  4. クライアント案件でエージェントの監査ログ・ポリシー制御・人間介入(take the wheel)が要件として発生した時点(CELポリシーのfail closed設計と監査必須ゲートウェイを設計参考として再評価)
  5. L0-009(自律実行の責任境界)のPhase 1投入後、原理の実装リファレンスが必要になった時点(3軸AND判定の製品実装例として)
  6. VPSをスケールアップし、Bot単位のコンテナ払い出しが可能なリソースを確保した時点

---

## 2026-08-22: ag-ui-protocol-l3 — L3投入

- **対象:** https://github.com/ag-ui-protocol/ag-ui
- **判断:** L3投入(ag-ui-protocol-l3)
- **根拠:** star 14.7k / commit 2,670 / releases 31(最新2026-07-03)/ used by 101のMITライセンスのオープンプロトコル。エージェントとユーザー向けアプリケーションの接続方法を標準化するイベントベースプロトコルで、約16種の標準イベントタイプの発行と少数の標準入力の受理だけで任意のエージェントを任意のフロントエンドに接続できる。五つの理由でL3投入。(1)ナレッジベースの構造的空白を埋める: READMEがプロトコルスタックの分担を明示している — MCPはエージェントにツールを与え、A2Aはエージェント同士を通信させ、AG-UIはエージェントをユーザー向けアプリに持ち込む。本ナレッジベースはMCPが厚く蓄積される一方、A2Aは他エントリ内の言及に留まり、AG-UIは完全な空白だった。個別のエージェントフレームワーク(部品)は多数投入済みだが、それらを繋ぐプロトコル層が薄いという構造的な偏りへの補完。(2)Claude Agent SDK対応: integrations/claude-agent-sdk に実装があり、Dojoにshared_stateデモがある。Shannonで確認したClaude Agent SDKの実運用と、UI層が標準プロトコルで接続される。(3)MCP Apps対応: 2025-11-21仕様のMCP AppsがGenerative UIとして対応済み。ナレッジMCPサービスをテキスト応答だけでなくUIコンポーネントを返す形に拡張する具体経路であり、L0レイヤーの「思考の足場」を散文ではなくUIとして提示する設計が視野に入る。(4)顧客納品時のフレームワーク非依存性: LangGraph / CrewAI(パートナーシップ)、Microsoft Agent Framework / Google ADK / AWS Strands / Mastra / Pydantic AI / Agno / LlamaIndex / AG2(1st party)、Amazon Bedrock AgentCore(1st party)に対応。顧客が既にどのフレームワークを使っていても同じUI層を載せられ、ベンダーロックインを避けた提案が可能になる。SDKはKotlin/Go/Dart/Java/Rust/Ruby/C++。(5)機能面でhuman-in-the-loopと双方向state同期がプロトコルレベルで標準化されている点が、単なるチャットストリーミング規格との決定的な差。L0-009(自律実行の責任境界)における人間承認地点を、実装ではなくプロトコルの語彙で表現できる。加えてリポジトリに .claude-plugin / .claude / .mcp.json / AGENTS.md / CLAUDE.md / skills/ag-ui-a2ui-integration が整備されておりClaude Codeでの読解・改変が前提になっている点、Dojoが各構成要素を50〜200行の例で示す形式がL0-007(Progressive Disclosure)の実践例になる点も参照価値がある。
- **注記:** purpose:reference-primary。同セッションで見送ったopenbot-copilotkit(Alpha段階、CopilotKit Intelligence依存)の見送り理由4点目「前提となるプロトコルが未投入」への直接の対応。順序としてプロトコルを先に投入し、実装例は後に回すという判断を実行した。ナレッジ本体に「未投入の関連プロトコル(補完候補)」セクションを設け、A2A(Linux Foundation管理、現状は他エントリ内での言及のみで独立L3なし)とMCP Apps(2025-11仕様、Generative UIの中核)を明示的に記録。名称混同への注意も記載: 既存のacp-agent-commerce-protocol-l2c(Virtual Protocolのオンチェーン商取引プロトコル)とAG-UI・A2Aは全く別物であり、略称が紛らわしいため対比を明記した。制約として、CopilotKit主導で中立ガバナンス下にない点(MCPはAnthropic、A2AはLinux Foundation管理との対比)、緩いイベント形式マッチにより実装間の挙動差が出うる点、統合のステータス区分(1st party / パートナーシップ / コミュニティ)でドキュメントとサポートの厚みが大きく異なる点(Claude Agent SDK統合はコミュニティ区分)を記載。重複チェック3ステップ実施済み(naive: AG-UI protocol、naive: A2A protocol Linux Foundation、hybrid: エージェント相互運用)、独立エントリなしを確認。L2c候補メモ(エージェントプロトコルスタックの3層分担)を本体末尾に記載、A2Aの独立エントリがなく3点が揃わないためA2A投入後に判断とした。
- **関連:** openbot-copilotkit(見送り記録) / shannon-keygraph-l3 / openmanus-foundationagents-l3(A2A言及) / acp-agent-commerce-protocol-l2c(名称混同注意) / hermes-agent-l3 / L0-007(Progressive Disclosure) / L0-009(自律実行の責任境界) / A2A(未投入・補完候補) / MCP Apps(未投入・補完候補)
- **再検討条件:**
  1. A2A(Agent2Agent)プロトコルをL3投入した時点で、3プロトコルスタック(MCP/A2A/AG-UI)のL2cパターン化を判断する
  2. MCP Apps(2025-11仕様)を単独評価する時点(ナレッジMCPサービスにUIを持たせる商品設計と直結するため)
  3. ナレッジMCPサービスの商品設計でUI層の要否を検討する段階に入った時点(Generative UIとMCP Apps対応を前提に設計できるか判断)
  4. クライアント案件でエージェントのUI提供が要件として発生した時点(顧客側の既存フレームワークを問わず同じUI層を載せられる利点を活かす)
  5. openbot-copilotkitの再評価時(本エントリの投入により見送り理由4点目の前提条件が解消済み。残る3条件はAlpha脱却・Intelligence依存解消・リソース要件)
  6. AG-UIのガバナンスがCopilotKit単独から中立財団へ移行した時点(MCP・A2Aとの中立性の差が解消される)
  7. Claude Agent SDK統合がコミュニティ区分から1st party区分に格上げされた時点

---

## 2026-08-22: a2a-protocol-l3 — L3投入

- **対象:** https://github.com/a2aproject/A2A
- **判断:** L3投入(a2a-protocol-l3)
- **根拠:** star 25.4k / fork 2.6k / commit 613、Apache-2.0。Googleが2025年4月に発表し同年6月に仕様・SDKごとLinux Foundationへ寄贈、ベンダー中立ガバナンスが確立された。支持組織は150超(AWS、Cisco、Google、IBM、Microsoft、Salesforce、SAP、ServiceNow)で、v1.0(2026)で署名付きAgent Card・マルチテナンシー・バージョンネゴシエーションのエンタープライズ機能が追加された。五つの理由でL3投入。(1)プロトコルスタックの完成: MCP(ツール)/ A2A(エージェント間)/ AG-UI(ユーザー接続)の3層が揃い、ナレッジベースの構造的空白(部品は多数あるがプロトコル層が薄い)が解消される。(2)Preserve Opacity という中核思想: 異なるフレームワーク・企業・サーバー上のエージェントが、内部状態・記憶・ツールを露出せずに協働できる。内部記憶・独自ロジック・ツール実装を共有せずに済むためセキュリティと知的財産保護が両立し、顧客のエージェントと自社のエージェントを接続する際の設計原理として直接使える。(3)Agent Card の設計: MCPのツール定義がツール単位であるのに対しAgent Cardはエージェント単位で能力と接続情報を公開する。v1.0で署名付きとなり真正性検証が可能。(4)商品設計への参照価値: マルチテナンシーとバージョンネゴシエーションがプロトコルレベルで定義されており、ナレッジMCPサービスのテナント分離・バージョン管理設計の比較対象になる。(5)ガバナンス構造の参照: リポジトリに adrs/(Architecture Decision Records)と .gitvote.yml(投票による意思決定)、GOVERNANCE.md / MAINTAINERS.md が整備されており、オープン標準の意思決定プロセスの実例として、ナレッジMCPサービス憲章の運用(冷却期間14日等)を設計する際の比較対象になる。加えて DeepLearning.AI 公式短期コース(Google Cloud + IBM Research提携)が存在し、Google ADK / LangGraph / BeeAI で構築したエージェントのA2A準拠化、逐次型・階層型ワークフローのオーケストレーション、異フレームワーク混在のマルチエージェント構築を扱う。この主題がそのまま顧客案件(顧客側の既存フレームワークを問わず接続する)に対応する。SDKはPython / Go / JavaScript / Java / .NET / Rust の6言語。
- **注記:** purpose:reference-primary。ag-ui-protocol-l3 投入時に「未投入の補完候補」として記録した2件のうちの1件を消化。本エントリにより MCP / A2A / AG-UI の3プロトコルスタックが揃い、L2c「エージェントプロトコルスタックの3層分担」の切り出し条件が整った(次の棚卸しタイミングで実施可能、切り出し軸は各層が何を標準化し何を標準化しないかの境界)。⚠️要対応: 同セッションで投入した ag-ui-protocol-l3 の制約セクションに「MCPはAnthropic、A2AはLinux Foundationが管理する」と記述したが、MCPも現在はLinux Foundationプロジェクトであり誤り。本エントリ内に訂正事項として明記したが、ag-ui-protocol-l3 本体の修正は lightrag-knowledge-maintenance の psql手順で別途実施が必要。訂正により「AG-UIのみが単一ベンダー主導」という対比はむしろ強まるため、結論自体は変わらない。名称混同への注意も再掲: 既存の acp-agent-commerce-protocol-l2c(Virtual Protocol の Agent Commerce Protocol、オンチェーン)、OpenAI の ACP(Agentic Commerce Protocol)、A2A、AG-UI が略称レベルで3重に衝突しているため参照時は出典元の確認が必須。重複チェック3ステップ実施済み(naive: A2A protocol Linux Foundation、naive: AG-UI protocol、hybrid: エージェント相互運用)、独立エントリなし・openmanus-foundationagents-l3 内での言及のみを確認。
- **関連:** ag-ui-protocol-l3(要訂正) / acp-agent-commerce-protocol-l2c(名称混同注意) / openmanus-foundationagents-l3 / hermes-agent-l3 / shannon-keygraph-l3 / L0-009(自律実行の責任境界) / L0-010(合意の有効性判定) / MCP Apps(未投入・次の優先候補)
- **再検討条件:**
  1. 次回のナレッジ棚卸しタイミングでL2c「エージェントプロトコルスタックの3層分担」を切り出す(3プロトコルが揃い条件が整ったため、L2比率改善にも寄与する)
  2. ag-ui-protocol-l3 のMCPガバナンス記述を psql手順で訂正する時点(lightrag-knowledge-maintenance スキル発動)
  3. MCP Apps(modelcontextprotocol/ext-apps、SEP-1865)を投入する時点で、プロトコル層の残り1件を消化する
  4. クライアント案件で複数フレームワークのエージェントを接続する要件が発生した時点(Agent Card + JSON-RPC 2.0 による共通言語化を第一候補として検討)
  5. ナレッジMCPサービスをA2Aサーバーとして公開する構想が出た時点(MCPサーバーとしての提供と並列に、エージェントとしての提供経路を検討)
  6. 認可スキームのAgentCard組み込みがロードマップから実装に移った時点(現在は自前設計が必要な領域)
  7. AP2 / UCP の商取引レイヤーを評価する時点(A2Aが下位層として前提になる)

---

## 2026-08-22: mcp-apps-ext-apps-l3 — L3投入

- **対象:** https://github.com/modelcontextprotocol/ext-apps
- **判断:** L3投入(mcp-apps-ext-apps-l3)
- **根拠:** SEP-1865として策定されたMCPの公式UI拡張(拡張ID: io.modelcontextprotocol/ui)。Finalに到達しMCP 2026-07-28リリース候補に公式拡張として同梱される段階にあり、ホストは Claude / Claude Desktop / VS Code GitHub Copilot / Microsoft 365 Copilot / Goose / Postman / MCPJam / Archestra.AI が対応済み、サーバーは Shopify / Hugging Face / ElevenLabs から登場している。MCP-UI作者陣とOpenAI・Anthropicのメンテナが共同策定し、MCP-UI・OpenAI Apps SDK・各ホスト独自実装が互換性なく解いていた問題を単一のオープン標準に統一した。四つの理由でL3投入。(1)ナレッジMCPサービスのUI化: LightRAG MCPサーバーは現在テキストのみを返すが、ui:// スキームによるUIリソース宣言とツールメタデータ連携により、検索結果の構造化ビュー(レイヤー別・スコア別の可視化)、L0原理の対話的フォーム・意思決定テーブルとしての提示、ナレッジ投入判断(3つの問い・4項目品質基準)のウィザード化が可能になる。ホスト側が既に対応済みのため顧客側の追加実装なしで体験が変わり、テキスト応答に留まる競合との明確な差別化になる。(2)セキュリティモデルが「デフォルトで制限的」: 全Viewがサンドボックスiframeで動作しホストのDOM・Cookie・ストレージへのアクセスがなく、通信はpostMessageのみを経由するため監査可能。サーバーはCSPメタデータで必要なネットワークドメインを宣言しホストがこれを強制、未宣言なら外部接続を一切許可しないためデータ流出を防ぐ。MCPの監査可能性を最も攻撃面の広いUI領域に構造的に担保しており、OpenBotのゲートウェイ設計と突き合わせるとエージェント系ガバナンス設計パターンが見える。(3)Graceful Degradation: ホストが接続時にUI対応状況を告知しサーバーがcapabilityを確認してからUI対応ツールを登録する。非対応ホストではツールが従来どおり動作する(UIが付かないだけ)後方互換設計であり、L0-008(完成度の段階)の実装例として参照できる。(4)Claude Code連携: リポジトリがAgent Skillsを同梱しプラグインとして導入できる(/plugin marketplace add modelcontextprotocol/ext-apps)。SDKは App開発者向け(App クラス)/ React hooks / Host開発者向け(AppBridge)/ サーバー向けヘルパーの4系統。examples/ に map viewer・PDF viewer・system monitor 等の実用デモが揃い basic-host で一括起動できる。
- **注記:** purpose:reference-primary + purpose:candidate-adoption。ag-ui-protocol-l3 および a2a-protocol-l3 で「未投入の補完候補」として記録していた最後の1件を消化。これによりプロトコル層の充足状況は MCP(既存・厚い)/ A2A / AG-UI / MCP Apps の4件が揃い、残る未投入は AP2 / UCP の商取引レイヤーのみとなった(商材の方向が固まってから判断)。参照用途に留まらず採用候補として位置付けた理由は、ナレッジMCPサービスにUIを持たせる経路が提案段階ではなく実装済み標準として存在するため。L0-LAYER-DEFINITION.md 論点D(MCPツール化: explain_design_principle 等)が想定していた方向の具体的実装手段に相当する。同梱Agent Skills(create-mcp-app / migrate-oai-app / add-app-to-server / convert-web-app)のうち add-app-to-server が既存MCPサーバーへのUI追加を支援するため、LightRAG MCPサーバーへの適用時の直接の作業経路になる点を明記。リスクとして、OpenAI Apps SDKとの仕様差が残存(Issue #201)、リポジトリに本格的なホスト実装が含まれない(basic-hostサンプルのみ)、クライアント側SDKの対応が追いついていない実装がある(pydantic-ai は capabilities.extensions 未対応、MCP SDK 1.28.1 は extensions フィールドを持たずFastMCPが model_copy で回避、2026-07時点)ことを記載し、自社実装時はSDKバージョンの対応状況を先に確認するよう明記した。重複チェック3ステップ実施済み、既存エントリなし。L2c候補メモとして「MCPサービスのUI化パターン」を新規に記録、自社での実装実績がないためLightRAG MCPサーバーに実際にUIを載せた時点で切り出しを判断する。
- **関連:** ag-ui-protocol-l3 / a2a-protocol-l3 / openbot-copilotkit(見送り記録) / L0-007(Progressive Disclosure) / L0-008(完成度の段階) / L0-LAYER-DEFINITION.md論点D / L0-PRODUCT-CONSTRAINTS.md制約4 / AP2・UCP(未投入・商取引レイヤー)
- **再検討条件:**
  1. LightRAG MCPサーバーにUIを載せる実装に着手する時点(Agent Skill add-app-to-server を作業経路として使用、事前にMCP SDKバージョンのextensions対応状況を確認)
  2. ナレッジMCPサービスの商品仕様でUI提供の要否を確定する段階(L0原理の提示形態をテキストにするかUIにするかの判断)
  3. L0-PRODUCT-CONSTRAINTS.md 制約4(P95 2秒以内)の検証を行う時点(UIリソースは事前宣言型のため動的生成オーバーヘッドは構造的に小さいが実測が必要)
  4. L0-LAYER-DEFINITION.md 論点D(MCPツール化 explain_design_principle / apply_principle_to_case)の設計判断を行う時点
  5. MCP 2026-07-28リリースが正式版になった時点(リリース候補段階からの変更有無を確認)
  6. OpenAI Apps SDKとの仕様差(Issue #201)が解消された時点
  7. 自社でMCPサービスのUI化を実装した後、L2c「MCPサービスのUI化パターン」として切り出す時点

---

## 2026-08-23: openviking-l3 — L3投入

- **対象:** https://github.com/volcengine/OpenViking
- **判断:** L3投入(openviking-l3)
- **根拠:** star 26.9k / commit 1,753 / releases 59 / v0.4.10(2026-07-16)、Volcengine(ByteDance)製のコンテキストデータベース。VLDB 2026採択論文(VikingMem、arXiv:2605.29640)の裏付けを持つ。四つの理由でL3投入。(1)LightRAGとの直接比較データを持つ唯一のエントリ: READMEにLightRAGを名指しした比較表があり、自社基盤の相対的な立ち位置を数値で把握できる。特に L0-PRODUCT-CONSTRAINTS.md 制約4 が定めるSLA(応答速度P95 2秒以内)に対し、LightRAGの検索遅延9.19秒(5データセット平均)・75秒(HotpotQA)という数値は、商品化フェーズで応答速度が構造的課題になる可能性を示す。自社計測ではないため条件差の考慮は必要だが、直視すべき数値として記録した。(2)自社スタックへの直撃データ: LoCoMoベンチマークで OpenClaw + OpenViking が24.20%→82.08%(精度3.39倍、トークン-91.0%)、Hermes + OpenViking が33.38%→82.86%(精度2.48倍)、Claude Code + OpenViking が57.21%→80.32%(トークン-63.2%、遅延-58.45%)。OpenClaw・Hermes・Claude Codeはいずれも自社で使用中であり、特にClaude Codeのトークン63.2%削減は日常的な開発コストに直接効く。(3)LightRAG運用の弱点への構造的回答: 検索軌跡の完全保存・可視化により「なぜこれがヒットしたか分からない」問題が解消される設計。ディレクトリ再帰検索(意図解析→ベクトルで高スコアディレクトリを特定→ディレクトリ内で二次検索→サブディレクトリへ再帰→集約)は、フラットなチャンク検索と異なり情報が置かれた文脈全体を理解する。(4)設計思想の参照価値: ファイルシステムパラダイム(viking:// 配下に記憶・リソース・スキルを統合、ls/find/grep/treeで決定論的に操作)は「曖昧な意味マッチを追跡可能なファイル操作に変える」発想。ディレクトリごとに .abstract / .overview が入れ子で存在する構造は、L0-007(Progressive Disclosure)の再帰的実装例として book-to-skill(1段階)より進んだ形。セッション終了時の非同期記憶抽出による自己反復は L0-006(3層メモリアーキテクチャ)の実装例。Ollama対応で完全ローカル運用が可能、OpenViking Helper が Claude Code / Codex / Cursor / Trae / OpenCode を検出して plugin・MCP・Hook 統合を設定できる点も実務的。
- **注記:** purpose:reference-primary + purpose:competitive-analysis。⚠️用語衝突対策を最優先で実施: OpenVikingも「L0/L1/L2の3層」を使うが本ナレッジベースのレイヤー定義と全くの別物(OpenViking側は L0=Abstract 1文要約約100トークン / L1=Overview 構造と要点約2kトークン / L2=Details 全文オンデマンド)。ナレッジ本体の冒頭に「読む前に必ず確認」として対比表を配置し、本文中では一貫して OV-L0 / OV-L1 / OV-L2 と表記して自社レイヤーと区別した。acp-agent-commerce-protocol-l2c の名称衝突と異なり、今回は自社の中核概念そのものが衝突するため、検索時の混線リスクが格段に高いと判断した措置。LightRAGとのベンチマーク比較を単純な優劣として記載せず「用途分離の判断材料」として位置付けた点も重要: 5データセット平均ではLightRAGが精度で勝つ(76.00% vs 66.87%)一方、インデックス構築コストは7.2倍・検索遅延は48倍。マルチホップ(HotpotQA)ではOpenViking top-20が逆転(91.00% vs 89.00%)。「LightRAGは重いが賢い、OpenVikingは軽くて速いが平均精度は劣る」という整理をナレッジ本体に明記した。またベンチマークが提供元の自社計測である点、5データセットの選定に偏りがある可能性が未検証である点をリスクとして併記した。重複チェック3ステップ実施済み、既存エントリなし。L2c候補メモ「知識の階層化を人が判断するか自動生成するか」を記録、自社レイヤー設計思想の根幹に関わる論点だがPoC未実施のため保留。
- **関連:** LightRAG自社基盤(直接比較対象) / ragflow-infiniflow-l3 / milvus-l3 / book-to-skill-l3 / hermes-agent-l3 / OpenClaw(自社プロジェクト) / L0-006(3層メモリアーキテクチャ) / L0-007(Progressive Disclosure) / L0-PRODUCT-CONSTRAINTS.md制約4
- **再検討条件:**
  1. VLM推論のリソース要件を実測する時点(GPUなしKVM2でVLMが現実的に動くかが導入可否の最初の関門。ここが通らなければ以降の検討は不要)
  2. Claude Codeのトークン消費が課題として顕在化した時点(-63.2%削減の実測値を自環境で検証)
  3. LightRAGの検索遅延がSLA(P95 2秒以内)の制約として顕在化した時点(用途分離の判断材料として本エントリの比較表を使用)
  4. OpenClawプロジェクトでエージェントメモリの設計に着手する時点(精度3.39倍・トークン91%削減の計測値を前提に検討)
  5. ナレッジMCPサービスの商品設計で「検索の説明可能性」が要件化した時点(検索軌跡の可視化を参照)
  6. LightRAGの検索がブラックボックスであることが運用上の障害になった時点
  7. OpenVikingをPoCで実際に動かした時点(L2c「知識の階層化を人が判断するか自動生成するか」の切り出しを判断)
  8. OpenVikingがv1.0に到達、または第三者による独立ベンチマークが公開された時点(自社計測の妥当性を検証)

---

## 2026-09-07: figranium-l3 — L3投入

- **対象:** https://github.com/figranium/figranium
- **判断:** L3投入(figranium-l3)
- **根拠:** star 524 / fork 21 / watchers 4 / commit 1,001、GPL-3.0。Apify等のSaaSクラウドスクレイパーに対するセルフホスト代替で、React/Vite管制画面 + Express/Playwrightランタイムによりブロックを視覚的に積んでブラウザワークフローを組み即座にAPIエンドポイント化する。規模は小さいが、進行中の営業リスト自動生成パイプラインの要件と適合点が多いため代替アーキテクチャ候補として投入する。適合点は六つ。(1)n8nとActivepiecesを名指しで統合対象にしており、POST /api/tasks/:id/api に variables を渡してn8nのHTTP Requestノードから起動できる。(2)スケジューラ内蔵(ビジュアル設定 + 標準5フィールドcron式、サーバー再起動をまたいで永続、Next Run/Last Runを確認可能)でWF-Cのスケジュール層を代替できる。(3)HTTP/SOCKSプロキシのローテーション(round-robin/random、タスク単位トグル、import/export)が組み込まれており巡回対象増加時のIPブロック対策になる。(4)DB_TYPE=postgres で既存のVPS上PostgreSQL(port 5433)をそのまま流用でき新規DBが不要。(5)/api/executions が全過去実行のステップ・結果JSON・設定状態を保存し、営業リストの取得根拠を後から追跡できる監査証跡になる。(6)ロードマップに Page triggers と Database Tab / Local CRM という要件そのものの項目がある(ただし未実装)。加えて実行カーネル Figranite の作り込みが規模に対して例外的に厚い: ベジェ曲線のカーソル移動・ランダムジッタ・疲労を考慮したタイピングという人間の物理シミュレーション、入れ子 if/else・while・foreach のカスタムjump-map最適化、SSRF保護とプライベートネットワーク保護を組み込んだ保護コンテキスト内実行、browserscan.net のアンチ検知チェックリスト完走。単なる薄いPlaywrightラッパーではない。
- **注記:** purpose:candidate-alternative-architecture。他のL3と異なり参照用途ではなく、進行中の営業リスト自動生成パイプラインの代替アーキテクチャ候補として投入。ナレッジ本体の冒頭に「本エントリの位置付け」ブロックを置き、成熟度を他のL3エントリと同列に扱わないこと(star 524 / watchers 4)を明記した。⚠️最重要リスク: Playwright + stealth Chromium + ヘッドフルVNC構成のため、lightpanda-browser-l3 を評価した理由(Headless Chrome 2GB/100ページがKVM2に載らない)と同じメモリ問題に戻る。営業リストパイプラインのPhase 1メモリ実測に構成C(Figranium)として追加し、A(Scrapling単体)/ B(Scrapling+Lightpanda)と3構成で比較すべきと記載。ロードマップの Page triggers(Webページの変化でタスク自動起動=WF-Cの差分検知そのもの)と Database Tab / Local CRM(抽出データのスプレッドシート的管理=営業リストそのもの)は要件に完全一致するが、いずれも未実装のため採用判断の根拠にしないと明記。Automatic self-healing selectors も未実装で、この機能は scrapling-l3 の Smart Element Tracking が既に提供しているため現時点ではScraplingに分がある。ライセンスはGPL-3.0でAGPLではないため、SaaS/ホスト提供ではcopyleftが発動しない(AGPLのScrapling/Lightpanda/OpenVikingより有利)が、クライアント納品は配布にあたり改変部分のソース提供義務が生じる点を記載。商業的文脈としてFeatured Partner/Integration Partnerがいずれもプロキシベンダー(Swiftproxy / SimplyNode)である点も明記。重複チェック実施済み、既存エントリなし。L2c候補メモ「ブラウザ自動化基盤に何を内蔵させ何を外部に出すか」を記録、実運用実績がないためメモリ実測とPoC後に判断。
- **関連:** 営業リスト自動生成パイプライン(プロジェクト) / scrapling-l3 / lightpanda-browser-l3 / firecrawl-l3 / crawl4ai-l3 / playwright-cli-l3 / shannon-keygraph-l3 / L0-009(自律実行の責任境界)
- **再検討条件:**
  1. 営業リスト自動生成パイプラインのPhase 1メモリ実測を実施する時点(構成A: Scrapling単体 / B: Scrapling+Lightpanda / C: Figranium の3構成で比較。Playwrightベースのメモリ消費がKVM2で許容範囲かが採用可否の唯一の関門)
  2. Figraniumの Page triggers(ページ変化によるタスク自動起動)が実装された時点(WF-Cの差分検知を自前実装せずに済む可能性)
  3. Figraniumの Automatic self-healing selectors が実装された時点(Scraplingとの機能差が解消され選定が変わりうる)
  4. Figraniumの Database Tab / Local CRM が実装された時点(営業リストのデータ管理UIを自前構築せずに済む可能性)
  5. プロキシローテーションが必要な規模(IPブロックの発生)に達した時点(現行設計には該当機能がないため部分採用も検討)
  6. star数・contributor数が増えbus factorが改善した時点(現在 watchers 4 で1人運用の基幹に据えるにはリスクが高い)
  7. クライアント納品でブラウザ自動化基盤が必要になった時点(GPL-3.0の配布時ソース提供義務を法務確認)

---

## 2026-09-07: gridex-l3 — L3投入

- **対象:** https://github.com/gridex/gridex
- **判断:** L3投入(gridex-l3)
- **根拠:** star 1.5k / fork 115 / commit 321、Apache-2.0のAIネイティブDB IDE。PostgreSQL / MySQL / SQLite / Redis / MongoDB / SQL Server / ClickHouse の7ドライバが単一ネイティブバイナリに同居し、macOS(Swift+AppKit)/ Windows(WinUI 3)/ Linux(Qt 6)でElectronを使わず実装されている。三つの理由でL3投入。(1)MCP権限ティアの実装リファレンス(最大の価値): 15ツールを5権限ティア(Schema / Read / Write / DDL / Advanced)に分割し、6つのセキュリティ層で制御する — MCPPermissionEngine(接続ごとに locked/read_only/read_write)、MCPSQLSanitizer(宣言ティアを逸脱するDDL/DMLを拒否)、MCPIdentifierValidator(識別子経由のSQLインジェクション防止)、MCPRowCountEstimator(変更が何行に影響するか事前プレビュー)、MCPRateLimiter(ツールごと・分あたりの呼び出し制限)、MCPApprovalGate(破壊的操作でユーザープロンプト)。全ツール呼び出しがティア・SQL・所要時間・行数・承認状態つきで活動ログに記録され、「昨夜エージェントが何をしたのか」を推測せずに答えられる。MCPToolプロトコルがティアを型レベルで持つ設計は、権限をコードの外に置かない実装として参照価値が高い。(2)L0-009の3軸AND判定が製品として実装されている: 原理として定めたリスクレベル別・フェーズ別・影響範囲別の3軸が、権限ティア・接続モード・行数推定に正確に対応する。見送ったOpenBotと同じ監査必須ゲートウェイ思想だが、Apache-2.0で外部依存なし・commit数が20倍以上と成熟度で上回る。(3)実務ツールとしての候補: SSHトンネル(swift-nio-ssh、password/秘密鍵/パスフレーズ付き鍵)とmTLS(Teleport形式)によりVPS上のPostgreSQL 5433へ安全に接続でき、Windows版も存在する。AIチャットはOllama対応でローカルLLMが使え、プロンプトはプロバイダへ直送されGridexは一切中継しない(APIキーはOSキーチェーン保管、クラウド同期・テレメトリ・プロキシなし)。営業リストパイプラインの leads / lead_changes テーブルをClaude Codeから権限制御付きで操作する経路にもなりうる。TablePlus/Navicat/DataGrip/DBeaverからの接続情報インポートにも対応。
- **注記:** purpose:reference-primary(MCP権限モデル)+ purpose:candidate-adoption(DB操作ツール)。DBクライアント/IDE系は本ナレッジベース初のエントリ。投入価値の中心はDBツールとしてではなくMCP権限ティアと監査ログの実装リファレンスであり、その旨をナレッジ本体冒頭に明記した。L0-009(自律実行の責任境界)との対応表を独立セクションとして収録: 軸1リスクレベル別→権限ティア(Schema/Readは可逆、Write/DDLは不可逆)、軸2フェーズ別→接続ごとのモード設定(locked/read_only/read_write)、軸3影響範囲別→MCPRowCountEstimatorによる変更行数の事前提示、人間承認地点→MCPApprovalGate、事後検証可能性→活動ログ。同セッションで見送った openbot-copilotkit との比較表も収録し、GridexがApache-2.0で外部依存なし・ベンダーロックなし・commit 321(OpenBotは15)である点から、L0-009の実装リファレンスとしてはGridexを優先すべきと明記した。⚠️重要な留保: バージョンが v0.0.11 でありstar 1.5kはTrendshift経由の急上昇によるもので成熟度を示さない、watchers 3、著作権者が単独個人(Thinh Nguyen)でbus factorが極めて低い、本番DBにread_writeモードで接続するのは時期尚早、デスクトップアプリでありVPSに置くサーバー基盤ではない、という5点をリスクとして明記。重複チェック実施済み、既存エントリなし。L2c候補メモ「エージェントにDBを触らせる際の権限階層設計」を記録: Gridex(5ティア+6セキュリティ層+監査ログ)、unkey-unkeyed-l3(APIキースコープ)、openbot-copilotkit(CELポリシー+fail closed)で権限制御の3実装が揃うため、ナレッジMCPサービスの権限モデル確定段階で切り出しを判断する。
- **関連:** L0-009(自律実行の責任境界) / openbot-copilotkit(見送り記録) / unkey-unkeyed-l3 / mcp-apps-ext-apps-l3 / 営業リスト自動生成パイプライン(プロジェクト) / LightRAG自社基盤 / milvus-l3
- **再検討条件:**
  1. ナレッジMCPサービスの権限モデルを確定する段階に入った時点(Gridex 5ティア + Unkey APIキースコープ + OpenBot CELポリシーの3実装を突き合わせてL2c化を判断)
  2. LightRAG MCPサーバーに書き込み系ツールを追加する判断をした時点(read_only/read_write の分離、行数推定、承認ゲート、監査ログの設計を参照)
  3. Gridexが v0.1 以降に到達した時点(v0.0.11 は本番DB接続には早すぎるため、バージョン進行を待って実務採用を再評価)
  4. contributor数が増え単独個人依存が解消された時点(現在 watchers 3、著作権者1名でbus factorが極めて低い)
  5. VPS上のPostgreSQL(5433)へのGUI接続が必要になった時点(SSHトンネル + mTLS 対応、Windows版あり)
  6. 営業リストパイプラインの leads / lead_changes を運用フェーズで扱う段階(Claude Codeから権限制御付きでDB操作する経路として検討)
  7. DDLティア・Advancedティアのツールが実装された時点(現在は将来対応の枠のみ)

---

## 2026-09-17: openseo-l3 — L3投入

- **対象:** https://github.com/every-app/open-seo
- **判断:** L3投入(openseo-l3)
- **根拠:** 顧客提供向けSEO/GEO診断サービスの基盤として投入。KB内の geo-seo-claude・ai-seo はスキル層のみでデータソースを持たず、SEO指標データ層が空白だった。OpenSEOはDataForSEOをバックエンドに、キーワード・順位・被リンク・サイト監査・AI可視性を提供し、MCPサーバーとAgent Skillsを標準搭載（Claude Code/OpenClaw/Hermesから直接呼出可）。MIT、star 19.1k/556 commitsで成熟度も十分。制約としてDataForSEO単一依存、日本語ローカルSEOのカバレッジ未実測、従量課金の予算超過リスク、Cloudflare経路推奨（Docker経路は公式が非推奨寄り）を記載。
- **注記:** purpose:product（顧客提供向け記録）。自社VPS環境での同居可否は評価対象外とする方針をYusukeが明示（2026-09-18）。参考価格帯（外部動画の想定値・米国基準）初期診断$499/月次$199は日本市場向けに再設計前提。
- **関連:** geo-seo-claude-l3, ai-seo, treg-people-data-l3
- **再検討条件:**
  1. 日本語キーワード・日本のSERPで実データ検証を行い、カバレッジが顧客提案水準に達しないと判明した時点
  2. DataForSEOの価格改定または提供終了が発表された時点
  3. GEO診断SaaS案件でOpenSEOを実導入し、運用知見がL2候補として抽出できた時点

---

## 2026-09-17: presenton-l3 — L3投入

- **対象:** https://github.com/presenton/presenton
- **判断:** L3投入(presenton-l3)
- **根拠:** 顧客提供向けの提案書・定型レポート自動生成基盤として投入。Apache 2.0で制限なし、Docker/APIサービスとして常駐でき、n8nのHTTPノードから無人実行できる点が主軸事業（n8n自動化）と直結する。既存PPTXをアップロードしてテンプレート化できるためブランド統一が可能。Ollama/LM Studio対応で資料内容を外部に出せない顧客にも提供可能。既存の ppt-master（対話型SKILL・一点物の高品質資料向け）とは性質が異なり、Presentonは定型の反復生成に強いという棲み分けをエントリ内に明記。
- **注記:** purpose:product。制約として日本語体裁の未検証、テンプレート整備工数、匿名テレメトリの既定有効（顧客納品時は必ず無効化）、画像生成の従量コストを記載。参考価格帯（外部動画の想定値・米国基準）初期$2,500/月額$200。
- **関連:** ppt-master-l3, officecli-l3, ai-document-generation-pipeline-l2
- **再検討条件:**
  1. 日本語スライド（フォント埋め込み・禁則処理・テンプレート体裁）の実測で顧客納品水準に達しないと判明した時点
  2. 実案件でPresentonとppt-masterを併用し、使い分け基準がL2候補として抽出できた時点
  3. Apache 2.0以外へのライセンス変更が発表された時点

---

## 2026-09-17: dify-l3 — L3投入

- **対象:** https://github.com/langgenius/dify
- **判断:** L3投入(dify-l3)
- **根拠:** 企業の社内文書（SOP・ハンドブック・価格表）を取り込んだプライベートチャットボットの顧客納品基盤として投入。既存の Flowise と同カテゴリだが、ライセンス条件が提供形態を分ける決定要因になるため、その判別軸を記録に残すこと自体が投入目的。Difyは Apache 2.0 そのものではなく追加条件付き（Dify Open Source License）で、公式LICENSEは「1テナント=1ワークスペース」と定義しており、1インスタンス上に顧客ごとのワークスペースを作る構成だけでマルチテナント環境に該当し商用ライセンスが必要になる。LOGO改変禁止はフロントエンド（web/ディレクトリ、webイメージ）利用時のみ適用され、API公開モードのみの構成ならホワイトラベル化が可能。この2点をエントリの中核として明記した。
- **注記:** purpose:product。安全な提供形態は「顧客1社につき1インスタンスを顧客環境に分離構築」。SaaS化・ワークスペース分割による複数顧客収容は商用ライセンス必須。意匠特許による保護の記載あり。参考価格帯（外部動画の想定値・米国基準）初期$1,500/月額$250＋Dify Cloud $59/月。
- **関連:** flowise-l3, astrbot-l3, agno-l3, ragas-l3
- **再検討条件:**
  1. Difyのライセンス条件が改定された時点（producerが条件を変更できる旨がLICENSEに明記されているため、メジャーバージョン更新時は必ず再確認）
  2. 顧客案件でDify導入を検討し、マルチテナント構成が必要と判明した時点（business@dify.ai への商用ライセンス問い合わせが前提になる）
  3. Flowise等の代替と実比較を行い、選定基準がL2候補として抽出できた時点

---

## 2026-09-17: openshorts-l3 — L3投入

- **対象:** https://github.com/mutonby/openshorts
- **判断:** L3投入(openshorts-l3)
- **根拠:** ショート動画の運用代行サービス基盤として投入。KBの動画系エントリ（OpenCut=エディタ、OpenMontage=制作オーケストレーション、content-cascade=テキスト転用、Remotion=生成ライブラリ、Postiz=配信）はいずれも役割が異なり、切り抜き〜UGC生成〜多プラットフォーム予約投稿までを1パッケージにしたサービス化前提の構成はKB内に存在しなかった。MIT、Docker Compose一発、Gemini+faster-whisper+YOLOv8/MediaPipeの顔追従リフレーム、fal.ai経由のAI俳優UGC生成（低コスト約$0.65/本）、Upload-Post経由のSNS配信までを内包。棲み分け表をエントリ内に記載。
- **注記:** purpose:product。本家は mutonby/openshorts（328 commits）。Hyperkind/openshorts 等のフォークが多数存在するため参照時は本家を確認すること。重要な制約：生成物とアバターがパブリックS3のSEOギャラリー（/gallery、/video/{id}、JSON-LD付き）に保存される既定動作があるため、顧客案件では必ず無効化またはプライベート化する。他に権利処理（顧客自身が権利を持つ動画に限定）、AI生成である旨の表示要否、GPU前提のサイジング、外部API4系統への依存を記載。参考価格帯（外部動画の想定値・米国基準）月額約$400（月4エピソード）。
- **関連:** opencut-l3, openmontage-l3, postiz-l3, remotion-l3, skill-content-cascade-l3
- **再検討条件:**
  1. 日本語の字幕体裁・ElevenLabs日本語音声・日本語トランスクリプトからのバイラル箇所抽出精度を実測し、顧客納品水準に達しないと判明した時点
  2. 既存のPostiz運用構成と併用する案件が発生し、生成層と配信層の分担方針がL2候補として抽出できた時点
  3. Gemini/fal.ai/ElevenLabs/Upload-Postのいずれかで価格改定または提供終了が発表された時点

---

## 2026-09-17: treg-people-data-l3 — L3投入

- **対象:** https://treg.to
- **判断:** L3投入(treg-people-data-l3)
- **根拠:** 人物・企業データ層はKB259件中に1件も存在しない空白領域だったため投入。treg.toは84プラットフォーム・約2,875エンドポイント（People Data Labs、ContactOut、Crustdata、Lusha、GetLeads.io等）を単一MCPサーバーに束ね、各社の公表レートそのまま（マークアップ$0.000）で前払い残高から従量課金するプロキシ。自社鍵を登録した分は非課金。設計として、ジョブ単位の抽象＋自社鍵優先・最安ルーティング、search（低単価）とreveal（高単価）を分離した二段階探索、live-verified表示と実測成功率の公開が特徴的で、リード発掘パイプライン全般に転用可能な構造を持つ。
- **注記:** purpose:product。オープンソースではなくクローズドな商用SaaS（セルフホスト経路なし、単一事業者依存）。最重要の制約2点：(1) 上流プロバイダがLinkedIn・北米B2B SaaS中心のため日本の中小企業カバレッジが薄いと想定され、日本国内リード発掘の主軸には使えない可能性が高い（日本市場はGoogleマップ起点の方が実効性が高い）。有効なのは越境・外資系SaaS・Shopify利用EC・LinkedIn利用層に限定。(2) 特定電子メール法のオプトイン原則、個人情報保護法の確認記録義務、GDPR/CCPA、各プロバイダの再配布制限。顧客にリードリストそのものを納品する設計はリスクが高く、顧客自身のアカウントで取得させ仕組みの構築・運用を提供する形が安全。
- **関連:** openseo-l3, composio-l3, smithery-l3, openai-compatible-api-abstraction-l2c
- **再検討条件:**
  1. 日本国内の中小企業を対象に実クエリでヒット件数を実測し、カバレッジが顧客提案水準に達するか判明した時点
  2. 顧客にリードリストを納品する形の案件が発生し、個人情報保護法の確認記録義務・各プロバイダの再配布制限について法務確認が必要になった時点
  3. treg.toの価格改定・仕様変更・サービス終了が発表された時点
  4. ジョブ単位ルーティング＋二段階探索の構造をL2c（プロバイダルーティングパターン）として切り出す判断を行う時点

---

## 2026-09-17: multi-provider-data-routing-l2c — L2c投入

- **対象:** https://treg.to
- **判断:** L2c投入(multi-provider-data-routing-l2c)
- **根拠:** treg-people-data-l3 の設計構造から汎用化して抽出した候補パターン。4要素で構成される：(1) エンドポイントではなくジョブ単位の抽象、(2) 自社鍵優先→最安の順でルーティングし応答元を必ず明示、(3) search（低単価・母集団全体）と reveal（高単価・絞り込み後のみ）の二段階分離によるコスト制御、(4) 最終検証日と実測成功率（4xxを除外）による信頼性指標の併記。実装の選択肢として構成A（既製プロキシ利用）/B（n8n自前実装）/C（混成）を提示。単一プロバイダ依存・エンドポイント抽象の判断不能性・探索コストの線形膨張という3問題を解決する。
- **注記:** ファイル名は multi-provider-data-routing-l2c_lightrag.txt。inventory.sh の層分類がファイル名パターンマッチング依存のため、L2c判定が想定どおりに効いているかを次回 inventory.sh 実行時に確認する。既存需要への紐付け：営業リスト自動生成パイプライン設計書（リード収集）を第一の適用先として明記済み。投機的バリデーションではない。
- **関連:** treg-people-data-l3, openseo-l3, openai-compatible-api-abstraction-l2c, n8n-workflow-design-l2
- **再検討条件:**
  1. 実案件で構成A〜Cのいずれかを稼働させ、二段階分離によるコスト削減率が実測できた時点（L2昇格判断）
  2. 自社鍵優先ルーティングが実際に費用低減として機能したことが確認できた時点
  3. プロバイダ間のデータ差異が業務上許容範囲に収まることが確認できた時点
  4. 日本市場のデータで第1段（search）のヒット率が実用水準に達しないと判明した時点（越境・外資系案件限定のパターンとして範囲を狭めて記述し直す）

---

## 2026-09-24: openmontage-calesthio-l3（エントリ更新） — L3投入

- **対象:** https://github.com/calesthio/OpenMontage
- **判断:** L3投入(openmontage-calesthio-l3（エントリ更新）)
- **根拠:** 既存エントリ（2026-08-08）の更新。規模の変化（star 36.9k→56.1k、fork 4.4k→7.0k、commit 276→448、ツール52→100+、スキル400〜500→700+、プロバイダ60+）と、参照動画から制作計画を起こす入口・キャラクターアニメーションパイプライン・新規プロバイダ群（Kling公式/Seedance Ark/Atlas Cloud/Gemini Omni/Grok等）を反映。顧客提供向け記録の方針に合わせ purpose:product を追加し「顧客提供時の位置づけ」セクションを新設：AGPL-3.0の線引き（完成動画の納品・自社内利用はOK、改変版を顧客がネットワーク越しに操作するSaaS化はAGPL第13条のソース開示義務により実質不可）、Backlot承認ゲートを顧客確認プロセスとして転用する型、OpenShortsとの棲み分け表（制作スタジオ型 vs 運用代行型）。既存のエージェント設計参照実装としての本文（maker≠checker、7次元スコアリング、予算統制、承認ゲート強制等）は全て保持。
- **注記:** psql手順で更新：pg_dump（pre-om-os-update-20260924-0921.sql、415MB）→ 6テーブル削除（7/7/2/2/2/2件、カウントと一致）→ upload_document。OpenShortsの誤記修正と同一トランザクションで実施。status:hype-ahead-of-maturity は維持（commit増だがリリースは依然ゼロ）。「Hostinger KVM2では実行不可」は「GPUなし環境では実行不可」に一般化。本作業からVPSコマンド操作はn8n-yusukeのSSHターミナルワークフロー（htnREXF9uUGCsYWV）経由で実施。
- **関連:** openshorts-l3, multi-provider-data-routing-l2c, three-role-agent-development-loop-l2, first-principles-of-agent-development-l0
- **再検討条件:**
  1. 初の正式リリース（タグ付きバージョン）が出た時点（status:hype-ahead-of-maturity の解除判断）
  2. ライセンスがAGPL-3.0から変更された時点
  3. Ollama/LM Studioによるローカル LLM 対応が実装された時点
  4. 顧客向け動画制作案件でOpenMontageとOpenShortsの実比較を行い、使い分け基準がL2候補として抽出できた時点

---

## 2026-09-25: jev-social-l3 — 見送り

- **対象:** https://github.com/socai-io/jev-social
- **判断:** 見送り(jev-social-l3)
- **根拠:** 成熟度不足（star 7 / fork 1 / commit 10 / release なし）。実体はsocaiのデモアプリで、部品在庫としての独立価値が低い。Jev（OpenRouter経由モデル）+ ローカルChrome前提でKVM2同居不可。
- **注記:** Yusuke判断による見送り（2026-09-25）
- **関連:** socai-l3（同日見送り）、L0-009（自律実行の責任境界：型付き操作選択・低確信度不実行・部分結果返却の実装例として参考）
- **再検討条件:**
  1. SNSリサーチ自動化の顧客案件が発生した時
  2. jev-socialがデモを脱し、リリース・継続開発が確認された時

---

## 2026-09-25: socai-l3 — 見送り

- **対象:** https://github.com/socai-io/socai
- **判断:** 見送り(socai-l3)
- **根拠:** 成熟度は一定水準（star 203 / fork 23 / commit 361）だが、動作はmacOS/Windowsのローカル既存Chrome前提でKVM2同居不可（remoteモードはベータ・有料）。LinkedIn/Instagramの自動閲覧は利用規約抵触リスクがあり、中小企業向け提供に組み込みにくい。現時点で自社スタックの需要なし。
- **注記:** Yusuke判断による見送り（2026-09-25）。CLIはClaude Code/Codex向け設計、.claude/skills同梱、読み取り専用設計。
- **関連:** jev-social-l3（同日見送り）
- **再検討条件:**
  1. SNS（Instagram/TikTok/LinkedIn/小紅書）リサーチを含む顧客案件が発生した時
  2. クラウドブラウザ（remoteモード）が正式版になりVPS/n8nから呼べるようになった時
  3. 各プラットフォームの規約上の扱いが明確化した時

---

## 2026-09-29: db-mcp-server-freepeak-l3 — L3投入

- **対象:** https://github.com/FreePeak/db-mcp-server
- **判断:** L3投入(db-mcp-server-freepeak-l3)
- **根拠:** 成熟度十分（star 431 / fork 69 / commit 275 / open issue 4 / MIT / CIあり）。Go単一バイナリでKVM2同居可。read_onlyの3層防御（分類器・DBエンジン・最小権限ユーザー、default deny）、max_rows、列マスキング、JSONL監査ログ、Claude向けunified-tools（約1.5kトークン固定）を備え、中小企業の業務DBをエージェントに安全につなぐ実務部品かつガードレール設計の参照実装として価値が高い。自社PostgreSQL(5433)の読み取り専用点検経路にも転用可能。
- **注記:** Yusuke承認（2026-09-29）。SQL×ベクトル×KG統合における位置付け（保存層統合 vs エージェント層連合の後者のSQL部品）を本文に記載。
- **関連:** Gridex（L3）、L0-009（自律実行の責任境界）、Cognee（L3）、LightRAG（L3）、Supabase（L3）、スキーマ駆動CLI + Lazy Tool Discovery（L2c）、プロバイダルーティング + 二段階探索（L2c）
- **再検討条件:**
  1. 顧客案件で業務DB接続が必要になり実運用する時（L2c化の検討）
  2. ベクトル検索・埋め込み機能が追加された時
  3. API認証やシークレット管理の方式が変わった時

---

## 2026-09-29: chatwoot-l3 — L3投入

- **対象:** https://github.com/chatwoot/chatwoot
- **判断:** L3投入(chatwoot-l3)
- **根拠:** 成熟度十分（star 37.3k / fork 9.1k / 2019年〜 / v4.18.0）。CEはMIT。LINEを含むオムニチャネル受信箱で日本の中小企業向け問い合わせ窓口に直結。AgentBot（pending→open引き継ぎ）でn8n・LightRAG・Claudeを接続できる。KVM2同居は小規模検証のみ可（公式最小4GB RAM／4コア推奨）。
- **注記:** Yusuke承認（2026-09-29）。動画紹介リポ7本の一括評価から。Captainはセルフホストでも有料プラン前提のため、CEではAgentBot＋n8nで AI一次対応を組む構成を本命として記載。
- **関連:** n8n（L3）、LightRAG（L3）、Twenty（L3）、AstrBot（L3）、Durable Execution + HITL承認フロー（L2）、L0-009
- **再検討条件:**
  1. 顧客案件でLINE問い合わせ窓口を実装する時（L2c: AgentBot＋n8n＋LightRAG構成の候補化）
  2. Captain がCommunity Editionに開放された時
  3. LINE公式アカウントのメッセージ課金との関係が判明した時

---

## 2026-09-29: activepieces-l3 — L3投入

- **対象:** https://github.com/activepieces/activepieces
- **判断:** L3投入(activepieces-l3)
- **根拠:** 成熟度十分（star 24.8k / fork 4.3k / YC出身 / 0.92.0）。CEはMITで、n8n（Sustainable Use License）では難しい再販・組み込み案件の代替候補になる。全pieceがそのままMCPツールになる設計で、フロー資産とAIエージェントの道具を一元化できる点が参照価値。PGLite＋インメモリRedisで単体起動でき軽量。
- **注記:** Yusuke承認（2026-09-29）。動画紹介リポ7本の一括評価から。事業の主軸はn8nのまま、比較・代替候補として投入。
- **関連:** n8n（L3）、n8n-as-code（L3）、Composio（L3）、MCP Servers（L3）、Kestra（L3）、L0-009
- **再検討条件:**
  1. 顧客向けに自動化基盤をホスティング・再販する案件が発生した時
  2. n8nのライセンス条件が変わった時

---

## 2026-09-29: hyperframes-heygen-l3 — L3投入

- **対象:** https://github.com/heygen-com/hyperframes
- **判断:** L3投入(hyperframes-heygen-l3)
- **根拠:** HeyGen製・Apache-2.0。2026-03作成で star 54k と急伸、ほぼ毎日リリース。HTMLネイティブで決定論的なMP4レンダリング、21のエージェントスキル（Claude Code対応）付きで、エージェント主導の動画量産パイプラインに直結。既存OpenMontageの本文で言及されていたが単独エントリがなかった。Remotionの対抗候補。
- **注記:** Yusuke承認（2026-09-29）。動画紹介リポ7本の一括評価から。0.x系で毎日リリースのため、パイプライン組み込み時はバージョン固定を本文に明記。
- **関連:** Remotion（L3）、OpenMontage（L3）、FFmpeg（L3）、Postiz（L3）、文書→SNS画像→配信パイプラインパターン（L2）
- **再検討条件:**
  1. v1.0到達または破壊的変更があった時
  2. 動画量産の顧客案件が発生した時（L2c化の検討）

---

## 2026-09-29: formbricks-l3 — 保留

- **対象:** https://github.com/formbricks/formbricks
- **判断:** 保留(formbricks-l3)
- **根拠:** 成熟度は十分（star 13k）でTypeform/Qualtrics代替のアンケート基盤。コアAGPLv3＋EE商用、最小1vCPU/2GBと軽量でn8n連携もあるが、現時点でアンケート需要の具体案件がないため保留。
- **注記:** Yusuke承認（2026-09-29）。動画紹介リポ7本の一括評価から。
- **関連:** n8n（L3）、Chatwoot（L3、CSAT機能と役割が一部重なる）
- **再検討条件:**
  1. 顧客案件で顧客満足度調査・社内アンケートの自前運用が必要になった時

---

## 2026-09-29: documenso-l3 — 保留

- **対象:** https://github.com/documenso/documenso
- **判断:** 保留(documenso-l3)
- **根拠:** 成熟度は十分（star 15.3k、AGPL-3.0）でDocuSign代替の電子署名基盤。日本ではクラウドサイン等が定着しており、中小企業に自前ホスティングの電子署名を提案する場面が限られるため保留。
- **注記:** Yusuke承認（2026-09-29）。動画紹介リポ7本の一括評価から。
- **関連:** n8n（L3）、Twenty（L3）
- **再検討条件:**
  1. 顧客案件で電子契約をワークフローに組み込み、SaaS利用が制約される場合
  2. 自社サービスの利用規約同意・契約締結を自動化する必要が出た時

---

## 2026-09-30: freshness-update-20260930（10件更新） — L3投入

- **対象:** 複数（鮮度監視対応）
- **判断:** L3投入(freshness-update-20260930（10件更新）)
- **根拠:** 鮮度監視（Discord通知）の指摘10件に対応した既存エントリ更新。
[評価に影響] odysseus: MIT→AGPL-3.0、odysseus-dev/odysseusへ移転（ライセンス変更の影響セクション追記）／ openclaude: Twigpine/openclaudeへ移転、LICENSEはAnthropicプロプライエタリ由来のNOTICEで投入時のMIT記載は誤り（業務利用は非推奨と明記）
[制限緩和] deeptutor・open-interpreter: AGPL-3.0→Apache-2.0（open-interpreterはライセンス注意セクション書き換え、openinterpreter/openinterpreterへ改名）／ officecli: MIT→Apache-2.0 ／ arcads-claude-code: 明示なし→MIT
[移転・改名のみ] anthropic-cookbook→anthropics/claude-cookbooks ／ antigravity-awesome-skills→sickn33/agentic-awesome-skills ／ everything-claude-code→affaan-m/ECC ／ mvp-builder→app-builders-club/mvp-builder（star 8→13、元々小規模）
- **注記:** kb-ops delete（expected_counts: doc_status 10 / doc_full 10 / chunks 28 / vdb 28 / entities 10 / relations 10）→ 改訂版を再投入。バックアップ: /docker/lightrag/backups/kbops-delete-20260930-005031.sql（427MB）。改訂前後の本文: /root/kb-update-20260930/orig・new。ファイル名はすべて据え置き。各本文末尾に「更新履歴(鮮度監視対応)」を追記。
- **関連:** anthropic-cookbook-l3, antigravity-awesome-skills-l3, arcads-claude-code-l3, deeptutor-l3, everything-claude-code-l3, mvp-builder-l3, odysseus-l3, officecli-l3, openclaude-l3, open-interpreter-l3
- **再検討条件:**
  1. 鮮度監視で再度ライセンス・移転の指摘が出た時
  2. odysseus・openclaudeを実案件で使う検討をする時（ライセンス再確認必須）

---

## 2026-09-30: cli-anything-web-l3（＋understand-anything-l3・cli-anything-l3更新） — L3投入

- **対象:** https://github.com/ItamarZand88/CLI-Anything-WEB
- **判断:** L3投入(cli-anything-web-l3（＋understand-anything-l3・cli-anything-l3更新）)
- **根拠:** [新規] CLI-Anything-WEB（ItamarZand88、star 230、MIT、個人開発、作者が実験的と明記）: Webアプリの通信を記録してPython CLIを自動生成。HKUDS CLI-Anythingの Web版で、API非提供の業務Webシステムをn8n・エージェントから操作可能にする手段として参照価値が高い。ボット対策回避を含むため規約リスクと保守前提を本文に明記。
[更新] understand-anything-l3: Lum1104→Egonex-AIへ移転（リポジトリID同一を確認）、star 14.7k→84.7k。cli-anything-l3: ライセンスがApache-2.0に一本化（要確認事項を解決）、star 20.5k→51.0k。
- **注記:** Yusuke承認（2026-09-30）。既存2件はkb-ops delete（doc 2 / chunks 9 / vdb 9 / entities 2 / relations 2）→再投入。バックアップ: /docker/lightrag/backups/kbops-delete-20260930-034509.sql。改訂前後: /root/kb-update-20260930b/orig・new。
- **関連:** cli-anything-l3, understand-anything-l3, mcp2cli（L3）, playwright-cli（L3）, n8n（L3）, socai-l3（見送り）, L0-009
- **再検討条件:**
  1. 顧客案件でAPI非提供の業務Webシステム連携が必要になった時（L2c化の検討）
  2. CLI-Anything-WEBの保守が止まった、または大規模化した時

---

## 2026-09-30: public-apis-l3 — L3投入

- **対象:** https://github.com/public-apis/public-apis
- **判断:** L3投入(public-apis-l3)
- **根拠:** star 48.5万 / fork 5.4万 / MIT / 2016年〜継続更新の無料APIカテゴリ別一覧。ソフトウェアではなく探索先ポインタとして、n8nワークフロー・顧客案件で「用途に合うAPIがあるか」を最初に探す入口の価値がある。CLI-Anything-WEBの「公式API優先」判断の最初の一歩に当たる。未処理Issue・PR 1,980件でリンク切れ・有料化が混在し、国内APIはほぼ未掲載のため、採用前確認を必須と明記。
- **注記:** Yusuke承認（2026-09-30）。一覧の中身は取り込まず、構成・絞り込みの読み方（Auth/HTTPS/CORS）・採用前チェックリストのみを記載した軽量エントリ。
- **関連:** n8n（L3）、cli-anything-web-l3、db-mcp-server-freepeak-l3、MCP Servers（L3）、Composio（L3）
- **再検討条件:**
  1. リポジトリがアーカイブ化・更新停止した時
  2. 国内API（業務SaaS・行政）の一覧リポジトリが見つかった時（併記を検討）

---

## 2026-10-02: fast-jev-compaction-l3 — L3投入

- **対象:** https://github.com/tamaratran/fast-jev-compaction
- **判断:** L3投入(fast-jev-compaction-l3)
- **根拠:** star 7,322（2週間）/ MIT。Claude Codeの圧縮を要約から判定（残す・短くする・消す、原文保持、失敗時は標準要約へフォールバック）に置き換える参考実装。ツール採用より設計思想の参照価値が高い。セッション内容が外部API（TypeSafe/Jev）に送信されるため顧客案件では使用不可、作成翌日以降更新なし・Issue 101件で成熟度は低いことを明記。ぶら下がり先: L0-006、agent-memory-design-principles（L2）。
- **注記:** Yusuke承認（2026-10-02）。同時に評価した gridex は gridex-l3（2026-08-22投入）と同一リポジトリで変化なしのため対応不要（説明文上のWindows/Linux対応は次回更新時に確認）。
- **関連:** L0-006、agent-memory-design-principles（L2）、jev-social-l3（見送り）、socai-l3（見送り）、mcp2cli（L3）、graphify-mcp2cli-token-reduction（L2c）、gridex-l3
- **再検討条件:**
  1. 開発が再開・継続した時
  2. Jevをセルフホストできる、または送信内容を制御できるようになった時
  3. Claude Code標準の圧縮方式が変わった時

---

## 2026-10-13: rea-reverse-engineer-anything-l3（＋existing-software-agent-access-l2c） — L3投入

- **対象:** https://github.com/morluto/rea
- **判断:** L3投入(rea-reverse-engineer-anything-l3（＋existing-software-agent-access-l2c）)
- **根拠:** REA: star 1,712 / MIT / commit 827 / 活発（2026-10-03リリース）。ソースのないネイティブ・Web・Electronアプリをエージェントに解析させ、推測と観察を区別した根拠記録を残す設計に参照価値。EULAによるリバースエンジニアリング禁止・コード流用禁止・ローカルPC前提を明記。L2c: 「ソースの有無 × 操作したいか理解したいか」の4象限で4つのL3を使い分ける選択パターン。公式API・DB直結を先に検討する判断フローを含む。
- **注記:** Yusuke承認（2026-10-13）。LightRAG v1.5.7 へのアップデート直後の投入テストを兼ねて実施。同時に「ぶら下がり先」ルールにより L2c を新設（構成L3: cli-anything / cli-anything-web / understand-anything / rea）。
- **関連:** cli-anything-l3, cli-anything-web-l3, understand-anything-l3, public-apis-l3, db-mcp-server-freepeak-l3, openmontage-l3, L0-009
- **再検討条件:**
  1. OpenMontage連携でCLI-Anything系を実装した時（L2c→L2昇格の判断）
  2. REAのWindows対応・モバイル対応が正式化した時

---

## 2026-10-19: kronos-l3 — L3投入

- **対象:** https://github.com/shiyu-coder/Kronos
- **判断:** L3投入(kronos-l3)
- **根拠:** star 40.0k / fork 6.7k、MIT、AAAI 2026採択（arXiv 2508.02739）の金融ローソク足専用の時系列基盤モデル。45取引所・約120億本のOHLCVで事前学習し、専用トークナイザで数値を離散トークン化して自己回帰Transformerで予測する。論文では追加学習なしで価格予測RankICが最良TSFM比+93%、ボラティリティMAEが9%改善。公開モデルはmini 4.1M / small 24.7M / base 102.3Mと小さく、CPU推論の候補になる。公式デモがBTC/USDT予測であり、OpenClaw（仮想通貨の自動売買、TrinityCouncilによる議論型判断）に「定量の分析役」として数値予測を加える部品として直接の参照価値がある。Freqtradeの特徴量・フィルタとしての比較検証、ボラティリティ予測による損切り幅・ポジションサイズ調整にも使える。重複チェック3ステップ実施（list_knowledge全件にKronos/時系列系なし、naive検索でヒットなし、hybrid検索で関連はTradingAgents/QuantMind/Freqtrade/CCXTのみで別系統）。
- **注記:** 制約を本文に明記: 公式が本番の売買システムではないと明言、公開バックテストは手数料・スリッページ・マーケットインパクト未考慮、予測は生シグナルでリスク管理は別途必要、largeは非公開、正式リリースなし・open issue 213、finetuneのコメントは一部AI生成、ハードウェア要件の公式記載なし（要実測）。L2c候補メモ（数値予測×LLM議論）は本文末尾に記載、実績がないため切り出しは保留。本文の関連エントリはファイル名ではなく名前で記載（DATA-SCHEMA.md エンティティ純度ルール4に準拠）。
- **関連:** trinity-council-deliberation-l2c, freqtrade-l3, ccxt-l3, tradingagents-tauric-research-l3, quant-mind-l3, n8n-l3
- **再検討条件:**
  1. OpenClawにKronosの予測を組み込み、Freqtradeで予測あり・なしを比較検証した時点（L2c「数値予測×LLM議論のハイブリッド判断」の切り出しを判断）
  2. KVM2または別ホストでKronos-small/miniの推論速度・メモリを実測した時点（常時稼働の可否を判断）
  3. Kronos-largeが公開された時点、または正式リリース（バージョン付き）が出た時点
  4. 仮想通貨データでの追加学習を実施した時点（finetuneの手順と結果を追記）
  5. クライアント案件で価格・需要などの時系列予測が要件として発生した時点

---

## 2026-10-28: open-notebook-l3 — L3投入

- **対象:** https://github.com/lfnovo/open-notebook
- **判断:** L3投入(open-notebook-l3)
- **根拠:** star 40.6k / fork 4.7k / commit 1,019、MIT、最新v1.15.0（2026-10-04、2026年は23リリース）のセルフホスト型NotebookLM代替。資料取り込み（PDF/動画/音声/Web/Office）、出典付きチャット、全文+ベクトル検索、変換、1〜4話者のポッドキャスト生成、REST API、MCP連携を持ち、約20社のLLMとOllamaを含む埋め込みプロバイダに対応。Docker Compose 2サービス（SurrealDB + アプリ）と軽量。既存のSurfSense（チーム向け・外部連携27種以上・v0.0系で本番未対応）とは「1人用・小規模・軽量・正式リリース多数」で用途が分かれるため独立L3として投入。参照用途は、中小企業向けの「社内資料をGoogleに出さないNotebookLM」の1社1台納品、REST API/MCPによるn8n・Claudeとの連携、AI研修での受講者用リサーチツール、複数話者ポッドキャストによるコンテンツ制作。重複チェック3ステップ実施（list_knowledge全件でnotebook/podcast/surreal該当はnotebooklm-py・yt-pipeline・SurfSenseのみ、naive検索でヒットなし、KNOWLEDGE-DECISIONSでSurfSenseの判断内容を確認し差別化を確認）。
- **注記:** 制約を本文に明記: 複数ユーザー機能なし（利用者ごと・顧客ごとに1台）、初期状態でパスワードなしかつ全ネットワークに公開して起動（納品時はOPEN_NOTEBOOK_PASSWORDかCloudflare Access等のアクセス制限が必須）、必要リソースの公式記載なし、SurrealDBのバックアップ手順を別途決める必要、暗号化キーの保管方法の記載が薄い、Anthropic単独では埋め込みがなく別プロバイダが必要。L2c候補メモ（顧客ごとに1台立てる納品パターン）は本文末尾に記載、実績がないため切り出しは保留。関連エントリは名前で記載。
- **関連:** surfsense-l3, notebooklm-cli-full-l3, deeptutor-l3, skill-yt-pipeline-l3, lightrag-framework-l3, n8n-l3
- **再検討条件:**
  1. 中小企業の顧客から「社内資料を外部に出さずにAIで調べたい」という要望が出た時点（1社1台の導入を具体化）
  2. KVM2または顧客環境で実際に起動し、メモリ・CPUを実測した時点
  3. 複数ユーザー機能が実装された時点（チーム向けでSurfSenseとの比較をやり直す）
  4. AI研修カリキュラムの教材としてリサーチツールを選定する時点
  5. 顧客への導入実績ができた時点（L2c「顧客ごとに1台立てるセルフホスト型AIアプリの納品パターン」の切り出しを判断）

---

## 2026-10-28: anythingmcp-l3 — L3投入

- **対象:** https://github.com/HelpCode-ai/anythingmcp
- **判断:** L3投入(anythingmcp-l3)
- **根拠:** 既存の社内システム（REST/OpenAPI、SOAP/WSDL、GraphQL、PostgreSQL/MySQL/SQL Server/Oracle/MongoDB等、既存MCPサーバー）をノーコードでMCPツールに変換し、Claude/ChatGPT/Copilotから使えるようにするゲートウェイ。AGPL-3.0、ドイツhelpcode.ai製で地元企業で本番利用中と記載。事業の柱「n8n自動化の次に、顧客の社内システムをエージェントに安全に開く」に直接当てはまり、SOAPやOracleなど中小企業に残る古いシステムにも対応する。設計参照として価値が高い要素: ツール単位のreadOnlyHint/destructiveHint注釈、役割ごとのツール絞り込み、SSO（Entra ID/Google/Okta/OIDC）とSCIMによる権限の自動取り消し、全呼び出しの監査ログ、応答整形による機密項目の除去、ログイン情報のAES-256-GCM暗号化。企業向け認証機能がセルフホスト版に含まれる点も納品向き。成熟度は低い（star 225 / watcher 1 / リリース版なし）ため注意つきで投入。重複チェック3ステップ実施（list_knowledge全件にAnythingMCPなし、hybrid検索で関連はdb-mcp-server/Smithery/MCP DevTools等で別系統、MCP系エントリ一覧でdb-mcp-server・Gridex・Composio・mcp2cli・Unkey・Activepiecesとの役割の違いを確認）。
- **注記:** 制約を本文に明記: プロジェクトが小さい（star 225 / watcher 1 / リリース版なし、AI支援開発）、AGPL-3.0（社内でそのまま使うのは可、改造してネットワーク越しに他社提供する場合はソース公開義務、ee/は別ライセンス）、fallbackToRawの初期値が失敗時に元データを返す（納品時はfalseに変更）、ENCRYPTION_KEY紛失でログイン情報は全て入れ直し、配布イメージはamd64のみ、クイックスタートはTLSなし、レート制限なし（前段にUnkey等）、接続カタログの数がページ内で不一致、MCPの通信方式の記載なし。L2c候補メモ（db-mcp-server・Gridex・AnythingMCPの共通5要素）は本文末尾に記載、実績がないため切り出しは保留。関連エントリは名前で記載。
- **関連:** db-mcp-server-freepeak-l3, gridex-l3, composio-l3, mcp2cli-l3, unkey-unkeyed-l3, activepieces-l3, n8n-l3
- **再検討条件:**
  1. 顧客から「社内システム（販売管理・在庫・CRM等）をClaudeから使いたい」という要望が出た時点（AnythingMCPとdb-mcp-server・Composioのどれを使うか判断）
  2. SOAPやOracleなど古いシステムを持つ顧客の案件が発生した時点
  3. AnythingMCPに正式リリース（バージョン付き）が出た時点、またはstar・コントリビュータが大きく増えた時点（成熟度を見直す）
  4. 顧客環境で実際に導入した時点（L2c「既存の社内システムを権限と監査ログつきでエージェントに公開する」パターンの切り出しを判断）
  5. 複数の顧客にマネージドで提供する形を検討する時点（AGPLの義務とee/のライセンスを再確認）

---

## 2026-10-30: harvey-sales-agent-l3 — L3投入

- **対象:** https://github.com/ethanplusai/harvey
- **判断:** L3投入(harvey-sales-agent-l3)
- **根拠:** star 3.2k / fork 637 / commit 376、MITの自律型アウトバウンド営業エージェント。会社探し→調査→営業メール作成→送信→返信対応→商談化を15分ごとの常駐ループで回し、文章生成だけClaude Code/Codex CLI（月額プラン、APIキー不要）を使う。設計参照としての価値が中心: 次の行動をAIではなく固定の優先順位で決める決定論的スケジューラ、クォータ監視と自動減速、承認待ちの列・送信前の機械的チェック・緊急停止・受信者の時間帯での送信制御、営業ノウハウを編集可能なMarkdownスキルに分離する構成、29の購買シグナルのカタログ。loop-architectの心拍・停止条件・予算上限と同型で、既存の営業リスト自動生成パイプライン（発見・補完）の後工程（送信・返信対応）の参照になる。重複チェック3ステップ実施（list_knowledge全件にHarveyなし、naive検索でヒットなし、hybrid検索で関連はtreg.to/プロバイダルーティングL2c/Twenty等で、送信・返信対応までを持つものはなし）。
- **注記:** 制約を本文に明記: 日本の特定電子メール法（オプトイン原則、公表アドレスの例外と表示義務）、日本の会社の発見力が弱い（OSMは店舗のない業種で薄く有料サービスは米国中心、日本の中小企業はフォームのみが多い）、個人向けClaude Codeプランで常駐の自動営業を回すことの利用規約は要確認（代行は特に注意）、専用ドメイン・SPF/DKIM/DMARC・2〜4週間のウォームアップが必要、LinkedIn自動化は規約違反のおそれ（既定オフ）、文面は英語前提、Codexはmac/Linuxのみ。法律分野のAI企業Harveyとは無関係。L2c候補メモ（決定論的スケジューラの常駐ループ）は本文末尾に記載、実績がないため切り出しは保留。関連エントリは名前で記載。
- **関連:** treg-people-data-l3, multi-provider-data-routing-l2c, firecrawl-l3, scrapling-l3, twenty-l3, listmonk-l3, n8n-l3, agency-agents-msitarzewski-l3
- **再検討条件:**
  1. 自社のn8n導入営業でアウトバウンド（メール営業）を始める判断をした時点（特定電子メール法の確認と、日本向けの発見手段・日本語スキルへの書き換えを検討）
  2. 営業リスト自動生成パイプラインを送信・返信対応まで拡張する時点
  3. 顧客から営業メールの自動化を依頼された時点（代行の可否と月額プランの利用規約を確認）
  4. 自社で同じ型の常駐ループ（AIは文章だけ、行動は固定の優先順位）を1つ動かした時点（L2c切り出しを判断）
  5. Harveyが日本の会社の発見手段に対応した時点、またはAPIキー方式に対応した時点

---

## 2026-11-22: learnharness-l3 — L3投入

- **対象:** https://github.com/amosblomqvist/learnharness
- **判断:** L3投入(learnharness-l3)
- **根拠:** star 6.4k / fork 998 / commit 1,015、AGPL-3.0のAI学習ハーネス（デスクトップアプリ）。教える前に前提知識ごとの理解の途切れを測り（答え・自信・考え方の筋道）、目標までの前提の依存関係マップを作り、誤解を直してから積む形で教え、別の回に練習させる。学習者の記録を能力の点数ではなく「分かっている考えとそのつながり」のグラフとして手元のファイルに持つ設計が中心的な参照点。参照用途: (1) AI研修カリキュラム（AI未経験〜開発レベル、入門→実践→開発）の設計に「測る→前提の地図→誤解を直して積む」を適用、(2) L3からL2を組み立てる手順の参考（どのL3が前提かを依存マップ化、L2不足への手がかり）、(3) LightRAGのL2・L3を教材として取り込む、(4) 顧客向け社内教育・オンボーディングの学習者モデル設計。紹介動画「Agent Harness for Learning Things」（Eero Alvar、2026-10-23）をきっかけに評価。重複チェック3ステップ実施（list_knowledge・doc_statusにlearnharnessなし、naive検索でヒットなし、関連はDeepTutor・Understand-Anything・Open Notebook・SurfSenseで別系統）。
- **注記:** READMEと動画のチャプター構成から作成。動画本編の文字起こしは未反映（サーバーからのyt-dlpはYouTubeのボット判定で失敗、Chromeでの字幕取得は空、キリダスはこのチャットに未接続だったため）。制約を本文に明記: AGPL-3.0、手元保存でもAI問い合わせ・Web調査・音声入力は外部送信、Windows版は未署名、費用表示は既知API費用のみ、Ollama検索はホスト型、間隔反復の記載なし、内部構成と保存形式の詳細は未記載、open issue 261。L2c候補メモ（測ってから教える研修設計パターン）は本文末尾に記載、実績がないため切り出しは保留。関連エントリは名前で記載。
- **関連:** deeptutor-l3, understand-anything-l3, open-notebook-l3, surfsense-l3, watch-video-skill-l3, video-to-knowledge-pipeline-l2c, firecrawl-l3, lightrag-framework-l3
- **再検討条件:**
  1. AI研修カリキュラム（入門編）の設計で「測る→前提の地図→誤解を直して積む」の流れを使う時点（L2c切り出しの判断材料）
  2. 研修で受講者にLearnHarnessを配布して使う時点（Windows未署名・外部送信・AGPLの扱いを確認）
  3. L2不足の解消でL3→L2の依存マップを作る時点
  4. キリダスで紹介動画を文字起こしした時点（デモの具体的な測り方・教え方を本文に追記）
  5. 保存形式や内部のエージェント構成が文書化された時点、または間隔反復機能が追加された時点

---

## 2026-11-22: learnharness-l3 — L3投入

- **対象:** https://github.com/amosblomqvist/learnharness
- **判断:** L3投入(learnharness-l3)
- **根拠:** 【更新 v1→v2】紹介動画「Agent Harness for Learning Things」の文字起こし（キリダスのyoutube-transcript、Gemini 2.5 Flash、22,058字、22:36まで欠落なし）の内容を反映。追加した主な内容: 目的（労力あたりの理解を最大化、最大の危険は「分かった気になる」こと）、理解と使えるの区別（手がかりによる想起、教える=理解を入れる／練習=手がかりを広げる）、正誤でなく過程のデータ（考えたこと欄・自信スライダー）、探る段階の二分探索と既存グラフによる高速化、1歩=予想→教わる→確認、練習の難しさの2軸（組み合わせる考えの数・手がかりのなじみ）、学習者モデルの形式（命題と推論の流れ、矢印=推論の向き）、現状の限界（グラフは網羅のみで習得度は未反映）。参照用途に「L2を命題と推論の向きで書く手本」「網羅と習得の区別（L3投入済み／L2実案件検証済み）の裏付け」「備忘録化の説明と対策（再評価条件=手がかり）」を追加し、L2c候補メモを2本に拡充。
- **注記:** kb-opsで差し替え: count（doc-e77436f6…、doc_chunks 3）→ delete DONE（remaining 0、バックアップ /docker/lightrag/backups/kbops-delete-20261122-104519.sql、454MB）→ upload_document（5929 bytes）→ sync SYNCED（282/282、orphans 0、INDEXはno_change）。文字起こしはキリダスn8n（n8n-pantheon）の「キリダス拡張_YouTube台本取得」（sLyGhgb5aHUaB1vd）で取得、費用約0.17ドル、サーバーにキャッシュ済み（/var/lib/kiridas/yt/nfTDljFG2g0.json）。動画由来の内容はGeminiの書き起こしに基づくため細部の聞き間違いの可能性を本文に明記。
- **関連:** deeptutor-l3, understand-anything-l3, open-notebook-l3, surfsense-l3, watch-video-skill-l3, video-to-knowledge-pipeline-l2c, firecrawl-l3, lightrag-framework-l3
- **再検討条件:**
  1. AI研修カリキュラム（入門編）の設計で「測る→前提の地図→予想させて1歩ずつ教える」の流れを使う時点（L2c候補1の切り出し判断）
  2. 既存L3からL2を1本「命題と推論の向き」の形式で書いた時点（L2c候補2の切り出し判断）
  3. 研修で受講者にLearnHarnessを配布して使う時点（Windows未署名・外部送信・AGPLの扱いを確認）
  4. LearnHarnessが練習結果をグラフに反映する（習得度の表示）機能を実装した時点
  5. 保存形式が文書化された時点、または間隔反復機能が追加された時点

---

## 2026-12-01: home-assistant-l3 — L3投入

- **対象:** https://github.com/home-assistant/core
- **判断:** L3投入(home-assistant-l3)
- **根拠:** purpose:reference-primary。成熟度が非常に高い（star約91.8k、commit12万超、Apache-2.0、月次リリース）。本体の導入ではなく、LLMへのツール公開を基盤側allowlist（exposed entities）で絞る権限設計、権限段階ごとにエンドポイントを分けたMCPサーバー実装、MCPクライアント（Streamable HTTP→SSEフォールバック、tools限定）の設計を、自社エージェント開発・LightRAG MCPのスコープ分離の参照として持つ。n8n標準ノードでの連携経路と、中小企業の店舗・オフィスIoT案件の入口としての価値も記載。KVM2には同居させない（LAN内稼働前提）。
- **注記:** MCP仕様は2026-12-01時点の公式ドキュメント（HA 2026.11.3）で確認。integration総数は公称2,000超だが未検証。
- **関連:** AG-UI Protocol / A2A Protocol / MCP Apps / L0-009 自律実行の責任境界（候補）
- **再検討条件:**
  1. 店舗・オフィスのセンサー/空調/電力の自動化案件の相談が来たとき（導入評価に切り替え）
  2. 自社MCPサーバーのスコープ分離・権限設計に着手するとき（参照箇所を精査）
  3. Home AssistantのMCP仕様にメジャー変更（Sampling/Notifications対応、認証方式変更等）があったとき

---

## 2026-12-05: mimic-littledivy-l3 — L3投入

- **対象:** https://github.com/littledivy/mimic
- **判断:** L3投入(mimic-littledivy-l3)
- **根拠:** reference-primary。ツール自体は未成熟（commit 10、リリースなし、v0.1.0、star約2.9k）だが、「認証方式ごとに再生できるか」の判断表（通常トークン=可／証明書ピン留め=記録のみ妨害／DPoP=再生不可）と、通信ログからAPIクライアントを生成するプロンプトの型に参照価値がある。既存のCLI-Anything-WEB（Web専用）にないスマホアプリ対応を補完する。規約リスクのため顧客案件の本番には組み込まず調査用に限定。
- **関連:** CLI-Anything-WEB, CLI-Anything, REA（Reverse Engineer Anything）, 既存ソフトをAIに理解・操作させる選択パターン（ソースの有無 × 目的）, playwright-cli
- **再検討条件:**
  1. 顧客から「スマホアプリしかないサービスを自動化したい」相談が来たとき（実地で判断表を検証し、既存ソフトをAIに理解・操作させる選択パターン（L2c）へのモバイル分岐追加を検討）
  2. mimicが正式リリースを出す、またはAndroid対応・認証の自動更新が入ったとき（エントリ更新）

---

## 2026-12-30: open-higgsfield-wide-trace — 見送り

- **対象:** https://github.com/wide-trace/open-higgsfield
- **判断:** 見送り(open-higgsfield-wide-trace)
- **根拠:** 「Higgsfieldの無料OSS代替」を名乗るが、実体は38モデル（画像8・動画30）の操作画面（Next.js）で、生成は外部の有料APIに依存する。認証形式とAPIの呼び方がHiggsfield公式APIと一致するため接続先は同社APIと推定（HF_API_BASE_URLは空欄で明記なし）。LICENSEファイルもライセンス表記もなく流用可否が不明。コミット3件、最終更新2026-09-17。/api/blob のアップロードに認証がない。
- **注記:** Yusukeが決定カードで「見送り＋Freefield評価」を選択。star約1.3万（2026-12-30時点）。
- **関連:** ComfyUI、OpenMontage、OpenShorts。代替候補: neuregex/freefield（評価中）、Higgsfield公式MCP/CLI
- **再検討条件:**
  1. LICENSEファイルが追加され、開発が再開したとき
  2. 顧客案件で複数の生成モデルを切り替える自社UIを作ることになったとき（モデル設定カタログから画面を組み立てる設計の参照用）

---

## 2026-12-31: cinetic-leonxlnx-l3 — L3投入

- **対象:** https://github.com/Leonxlnx/cinetic
- **判断:** L3投入(cinetic-leonxlnx-l3)
- **根拠:** 製品紹介動画の演出と検品の手順（つなぎの全コマ検査、不具合があれば上限14点の採点）が既存ナレッジにない。MITで、描画の道具であるRemotion・HyperFramesと補完関係にある。reference-primaryとして投入。
- **注記:** 日本語の描画と動画の試作は未検証。作者の評価は旧版（0.1〜1.0）が対象で、中立審査は23回中7勝。
- **関連:** taste-skill（同じ作者）、Remotion、HyperFrames、OpenMontage
- **再検討条件:**
  1. 日本語の紹介動画を1本試作し、実用ツールとして使えるか判明したとき
  2. 顧客案件で製品紹介動画の制作を受注したとき
  3. Cinetic v3系の評価結果が公開されたとき、または日本語の語分割に対応したとき
