# AWS AIF-C01 学習ガイド

> [!TIP]
> **CBT 模擬試験シミュレーター（GitHub Pages）**: ブラウザからそのまま本試験モード・タイムアタックモード（5分/10分/15分）・学習モードを体験できます。  
> 👉 **[AWS AIF-C01 模擬試験 (CBT) を今すぐ受験する](https://jtakasuryuji.github.io/AWS-AIF-C01-Study-Guide-JA/)**

このスタディガイドは、**AWS Certified AI Practitioner（AIF-C01）** 試験に合格するために役立つ日本語学習ガイドです。AIF-C01 の最新公式試験ガイド（2026年10月29日改訂 v1.2 準拠）に沿って、5 つの試験分野（AI/ML 基礎、生成 AI 基礎、基盤モデルの応用、責任ある AI、セキュリティ・コンプライアンス・ガバナンス）と最新の AWS AI サービス・エージェンティック AI 概念を体系的に整理し、サービス名称変更や試験範囲変更もトラッキングしています。

このガイドを参照しながら、以下の公式リソースと組み合わせて学習するのが理想的です：

  1. <a href="https://skillbuilder.aws/">AWS Skill Builder</a>（AWS Certified AI Practitioner 試験対策コース / Generative AI Essentials）
  2. <a href="https://aws.amazon.com/jp/certification/certified-ai-practitioner/">AWS 公式認定ページおよび公式練習問題集</a>
  3. 下記の推奨リーディングリストに含まれる公式ドキュメント

*備考*:
AIF-C01 はロールを問わず AI・機械学習・生成 AI の基礎知識と AWS AI サービスの適切なビジネス活用を証明する Foundational（基礎）レベルの認定資格です。モデルのコーディングやハイパーパラメータチューニング、数理統計解析は試験範囲外です。

## 目次
1. <a href="#introduction">はじめに (Introduction)</a>

2. <a href="#domain-1-fundamentals-of-ai-and-ml">分野 1: AI と ML の基礎 (Fundamentals of AI and ML - 20%)</a>

3. <a href="#domain-2-fundamentals-of-generative-ai">分野 2: 生成 AI の基礎 (Fundamentals of GenAI - 24%)</a>

4. <a href="#domain-3-applications-of-foundation-models">分野 3: 基盤モデルの応用 (Applications of Foundation Models - 28%)</a>

5. <a href="#domain-4-guidelines-for-responsible-ai">分野 4: 責任ある AI のガイドライン (Guidelines for Responsible AI - 14%)</a>

6. <a href="#domain-5-security-compliance-and-governance-for-ai-solutions">分野 5: AI ソリューションのセキュリティ・コンプライアンス・ガバナンス (14%)</a>

7. <a href="#service-name-changes-and-deprecation-tracking">Service Name Changes and Deprecation Tracking (サービス名変更・試験範囲変更トラッキング)</a>

---

## Introduction

- **公式試験ガイド（日本語）**: <a href="https://docs.aws.amazon.com/ja_jp/aws-certification/latest/ai-practitioner-01/ai-practitioner-01.html">AWS Certified AI Practitioner (AIF-C01) 試験ガイド</a>（<a href="https://docs.aws.amazon.com/ja_jp/aws-certification/latest/ai-practitioner-01/ai-practitioner-01.pdf">PDF 版</a>）
- **公式試験ガイド（英語）**: <a href="https://docs.aws.amazon.com/aws-certification/latest/ai-practitioner-01/ai-practitioner-01.html">AWS Certified AI Practitioner (AIF-C01) Exam Guide</a>（<a href="https://docs.aws.amazon.com/aws-certification/latest/ai-practitioner-01/aif-01-revisions.html">改訂履歴</a>）

### 試験概要 (AIF-C01):
| 項目 | 内容 |
| --- | --- |
| 試験レベル | Foundational（基礎） |
| 試験時間 | 90 分 |
| 問題数 | 65 問（採点対象 50 問 ＋ 採点対象外 15 問） |
| 出題形式 | 択一選択問題 / 複数選択問題 |
| 合格スコア | 700 / 1,000（100〜1,000 の換算スコア） |
| 受験料 | 100 USD |
| 推奨経験 | AWS 上での AI/ML テクノロジーに関する最大 6 か月程度の経験（非エンジニアも含む） |

### Exam Content Breakdown:

| 分野 | 内容 | 配点比率 |
| --- | --- | --- |
| 分野 1 | AI と ML の基礎（Fundamentals of AI and ML） | **20%** |
| 分野 2 | 生成 AI の基礎（Fundamentals of GenAI） | **24%** |
| 分野 3 | 基盤モデルの応用（Applications of Foundation Models） | **28%** |
| 分野 4 | 責任ある AI のガイドライン（Guidelines for Responsible AI） | **14%** |
| 分野 5 | AI ソリューションのセキュリティ・コンプライアンス・ガバナンス | **14%** |

### Recommended Reading:
1. <a href="https://aws.amazon.com/jp/bedrock/">Amazon Bedrock 公式ページ</a>
2. <a href="https://aws.amazon.com/jp/sagemaker-ai/">Amazon SageMaker AI 公式ページ</a>
3. <a href="https://aws.amazon.com/jp/ai/responsible-ai/">AWS 責任ある AI（Responsible AI）</a>
4. <a href="https://docs.aws.amazon.com/wellarchitected/latest/generative-ai-lens/generative-ai-lens.html">Generative AI Lens - AWS Well-Architected Framework</a>

---

## Domain 1: Fundamentals of AI and ML

採点対象コンテンツの **20%** を占める分野です。AI・ML・ディープラーニングの基本概念、学習手法、ML ライフサイクル、マネージド AI サービスの使い分けを理解します。

### 1.1 AI / ML / ディープラーニング / 生成 AI の関係
- **AI（人工知能）**: 人間の知能を模倣する広範な技術領域。
- **ML（機械学習）**: 明示的なルールをプログラムする代わりに、データからパターンを学習して予測・分類を行う AI のサブセット。
- **ディープラーニング（深層学習）**: 多層のニューラルネットワークを用いて画像・音声・自然言語などの複雑なパターンを学習する ML のサブセット。
- **生成 AI（Generative AI / GenAI）**: 大規模データで事前学習された基盤モデル（FM）を用い、テキスト・画像・音声・コード等の新しいコンテンツを生成するディープラーニングの応用領域。

### 1.2 機械学習の学習タイプとタスク
| 学習タイプ | 特徴 | 代表的なタスク・ユースケース |
| --- | --- | --- |
| **教師あり学習 (Supervised Learning)** | 正解ラベル付きデータで学習 | **回帰（Regression）**: 連続値の予測（売上予測、住宅価格）<br>**分類（Classification）**: カテゴリの判定（スパム判定、不正検知、解約予測） |
| **教師なし学習 (Unsupervised Learning)** | ラベルなしデータから構造を発見 | **クラスタリング（Clustering）**: 顧客セグメンテーション<br>**異常検知（Anomaly Detection）**: 異常トラフィック・故障検知<br>**次元削減（Dimensionality Reduction）**: 特徴量の圧縮 |
| **強化学習 (Reinforcement Learning)** | 環境との相互作用と報酬の最大化により学習 | ゲーム AI、ロボット制御、自動運転、RLHF（人間フィードバックによる強化学習） |
| **半教師あり / 自己教師あり学習** | 少量のラベル付き＋大量のラベルなし、またはデータ自体から擬似ラベルを生成 | 基盤モデル（LLM）の事前学習（次のトークン予測など） |

### 1.3 ML の基本用語・評価指標・ライフサイクル
- **データ種別**: 構造化データ（表形式 CSV/RDB）、半構造化データ（JSON/XML）、非構造化データ（画像・音声・テキスト・動画）。
- **推論タイプ**:
  - **リアルタイム推論**: 低レイテンシーで即座に応答が必要なオンライン処理（チャット、リアルタイム不正検知）。
  - **バッチ推論（バッチ変換）**: 大量データをまとめて非同期処理（夜間の需要予測、レコメンデーション生成）。
- **モデル評価指標**:
  - 分類：**正解率（Accuracy）**、**適合率（Precision）**、**再現率（Recall）**、**F1 スコア**、**AUC-ROC**、混同行列（Confusion Matrix）。
  - 回帰：**RMSE**、**MAE**、**R²（決定係数）**。
  - **過学習（Overfitting）**: 訓練データに適合しすぎて未知データへの汎化性能が低い状態。**学習不足（Underfitting）**: 訓練データ自体のパターンを捉えられていない状態。
- **ML 開発ライフサイクル**: 問題定義 → データ収集・前処理（AWS Glue / Glue DataBrew）→ 特徴量エンジニアリング → モデル学習（SageMaker AI）→ 評価 → デプロイ → 監視・ドリフト検知（SageMaker Model Monitor）。
- **AI/ML を使うべきでないケース**: 明確な決定論的ルールで計算できる処理（税額計算等）、コスト対効果が見合わない場合、100% の確定的な結果が必須で誤りが許容されない場合。

### 1.4 AWS マネージド AI サービス（タスク別の使い分け）
| サービス | 主な機能・ユースケース |
| --- | --- |
| **Amazon Rekognition** | 画像・動画の物体検出、顔認識・比較、コンテンツモデレーション |
| **Amazon Comprehend** | 自然言語処理（感情分析、エンティティ抽出、キーフレーズ、言語検出、PII 検出） |
| **Amazon Textract** | PDF・スキャン文書・フォーム・表からテキストと構造化データを自動抽出 |
| **Amazon Transcribe** | 音声→テキスト変換（音声認識、話者識別、PII 自動マスキング） |
| **Amazon Polly** | テキスト→自然な音声変換（音声合成） |
| **Amazon Translate** | 高精度な多言語ニューラル機械翻訳 |
| **Amazon Lex** | 音声・テキストによる会話型チャットボット構築 |
| **Amazon Personalize** | リアルタイムのパーソナライズ・レコメンデーションエンジン |
| **Amazon SageMaker AI** | カスタム ML / FM モデルの構築・学習・デプロイ・運用を行う総合 ML プラットフォーム（**SageMaker JumpStart** で事前学習済みモデルをワンクリック展開可能） |

---

## Domain 2: Fundamentals of Generative AI

採点対象コンテンツの **24%** を占める分野です。生成 AI・基盤モデル・トークン・埋め込み・エージェンティック AI・AWS の生成 AI サービスを理解します。

### 2.1 生成 AI・基盤モデル（FM）の基本概念
- **基盤モデル（Foundation Model / FM）**: 膨大なデータで事前学習され、要約・翻訳・質問応答・コード生成・画像生成など多様なタスクへ適応できる大規模モデル（LLM、マルチモーダルモデル、拡散モデル等）。
- **トークン（Tokens）**: テキストをモデルが処理する最小単位（単語やサブワード）。生成 AI の**料金（入力トークン・出力トークン）**や**コンテキストウィンドウ（一度に扱える最大長）**に直結します。
- **埋め込み（Embeddings）**: テキストや画像の意味を数値ベクトルへ変換した表現。意味的に近い文章同士はベクトル空間上で近くに配置され、セマンティック検索や RAG の基盤になります。
- **Transformer アーキテクチャ**: **Self-Attention（自己注意機構）**により文章全体の文脈を並列処理で効率よく捉える仕組み（エンコーダ / デコーダ）。
- **FM ライフサイクル**: データ選択 → モデル選択 → 事前学習（Pre-training）→ ファインチューニング / 適応 → 評価 → デプロイ → 継続的フィードバック。
- **生成 AI の制約・課題**: **ハルシネーション**（事実に基づかないもっともらしい誤情報の生成）、**非決定性**（同じ入力でも出力が揺れる）、**解釈可能性の低さ**、**知識カットオフ**（学習時点以降の最新情報を知らない）、**コンテキスト長・コスト・レイテンシー**。

### 2.2 コンテキストエンジニアリングとエージェンティック AI（Agentic AI）
2026 年改訂の AIF-C01 では、従来の単発プロンプトだけでなく**エージェンティック AI**の基礎概念が重視されます：
- **コンテキストエンジニアリング（Context Engineering）**: システムプロンプト、外部知識（RAG）、会話履歴（メモリ）、ツール定義など、モデルに渡すコンテキスト全体を最適化して精度と信頼性を高める設計手法。
- **エージェンティック AI（Agentic AI）**: 目標を達成するために自律的に計画を立て、外部ツールや API を呼び出し、結果を観察しながら複数ステップのタスクを遂行する AI システム。
  - **ツール使用（Tool Use / Function Calling）**: 検索・DB 照会・業務 API 実行などをエージェントが自律的に呼び出す仕組み。
  - **メモリ管理（Memory Management）**: 会話内の短期メモリと、ユーザー設定や過去のやり取りを保持する長期メモリ。
  - **Model Context Protocol (MCP)**: エージェント（AI モデル）と外部のデータソース・ツール・業務システムを標準化されたインターフェースで安全に接続するためのオープンプロトコル。
  - **マルチエージェントシステム**: 調査・分析・レビューなど役割分担した複数のエージェントが協調・通信して複雑なワークフローをオーケストレーションするパターン。

### 2.3 AWS の生成 AI サービスとインフラストラクチャ
- **Amazon Bedrock**: 単一の API を通じて **Amazon Nova**、Anthropic Claude、Meta Llama、Mistral AI などの主要基盤モデルをサーバーレスで利用できるフルマネージドサービス。
  - **Amazon Bedrock Knowledge Bases**: S3 等の社内文書から自動で埋め込み生成・ベクトル DB 連携を行い、RAG を簡単に構築。
  - **Amazon Bedrock Agents / Amazon Bedrock AgentCore**: 複数ステップの業務タスクを自律実行する AI エージェントの構築・セキュアな本番デプロイ・メモリ/ツール統合基盤。
  - **Amazon Bedrock Guardrails**: 有害コンテンツのフィルタリング、拒否トピック制御、PII マスキング、グラウンディングチェックによるハルシネーション抑制。
  - **料金オプション**: オンデマンド（トークン従量課金）、バッチ推論（大規模非同期処理の割引）、**プロビジョンドスループット（Provisioned Throughput）**（一定の処理能力を予約し、大量・安定した低レイテンシー推論やカスタムモデル利用に対応）。
- **Amazon Nova**: AWS が開発した高性能・高コスト効率なマルチモーダル基盤モデルファミリー（Micro / Lite / Pro / Premier / Canvas / Reel 等）。
- **Amazon SageMaker AI & SageMaker JumpStart**: インフラやハイパーパラメータを細かく制御してオープンソース FM や独自モデルを学習・ファインチューニング・ホスティングする場合に使用。
- **開発者・ビジネス向け生成 AI サービス**:
  - **Amazon Quick（旧 Amazon QuickSight）**: 生成 AI を活用した BI・データ分析・業務支援。
  - **Kiro**: 仕様駆動（Spec-driven）でソフトウェア開発を支援するエージェンティック AI IDE / 開発ツール。
  - **Strands Agents**: モデル駆動アプローチで AI エージェントをシンプルに構築できるオープンソース SDK。
  - **AWS Transform**: レガシーアプリケーション（.NET、Java、メインフレーム、VMware 等）のモダナイゼーションを自動化するエージェンティック AI サービス。
- **専用 AI チップ**: 学習向けの **AWS Trainium**、推論向けの **AWS Inferentia** により GPU コストと消費電力を最適化。

---

## Domain 3: Applications of Foundation Models

採点対象コンテンツの **28%** を占める最大の分野です。プロンプトエンジニアリング、RAG、ファインチューニング、モデル評価の実践的な使い分けを問われます。

### 3.1 モデル適応手法の選択（Prompt Engineering vs RAG vs Fine-Tuning）
コストと複雑さは **プロンプトエンジニアリング ＜ RAG ＜ ファインチューニング ＜ 継続的事前学習** の順に高くなります：

| 手法 | 適したユースケース | 特徴・注意点 |
| --- | --- | --- |
| **プロンプトエンジニアリング** | 出力形式の指定、役割設定、一般的な要約・分類 | モデル重みは変更しない。最も低コスト・迅速。まず最初に試すべき手法 |
| **RAG（検索拡張生成）** | 最新の社内規程・製品マニュアル・頻繁に更新される独自知識に基づく正確な回答 | 外部ベクトル DB（OpenSearch Serverless、Aurora pgvector、S3 Vectors 等）から関連文書を検索してプロンプトに付与。**ハルシネーション削減・出典提示・再学習不要** |
| **ファインチューニング（Instruction Fine-Tuning）** | 特定の文体・トーン・業界専門フォーマット・特定タスクの精度向上 | ラベル付き入出力ペアでモデルの重みを調整。最新情報の注入用途には RAG の方が適切 |
| **継続的事前学習（Continued Pre-training）** | 医療・金融・法律など特定ドメインの膨大な専門知識をモデルに深く定着させる場合 | ラベルなしの大量ドメインテキストを使用。コスト・計算量が最大 |

### 3.2 プロンプトエンジニアリング手法と推論パラメータ
- **主なプロンプト手法**:
  - **Zero-shot**: 例示なしで直接指示を与える。
  - **Few-shot**: 複数の入出力例をプロンプトに含めてパターンを誘導する。
  - **Chain-of-Thought (CoT)**: 「ステップバイステップで考えてください」と促し、複雑な推論・計算の精度を高める。
  - **プロンプトテンプレート / システムプロンプト**: 再利用可能な構造と役割・制約を定義。
- **代表的な推論パラメータ**:
  - **Temperature**: 出力のランダム性・創造性を制御（低いほど確定的・一貫性が高い、高いほど多様・創造的）。
  - **Top-p (Nucleus Sampling) / Top-k**: 次トークンの候補を確率累積（Top-p）または上位 k 個（Top-k）に制限。
  - **Max Tokens / Stop Sequences**: 最大生成長と生成終了トリガー文字列を制御。
- **プロンプト関連のリスク**: **プロンプトインジェクション**（悪意ある入力でシステム指示を上書き）、**ジェイルブレイク**（安全制限の回避）、データポイズニング。

### 3.3 基盤モデルの評価手法（Evaluation）
- **自動評価メトリクス**:
  - **ROUGE**: 要約タスクの評価（参照要約との n-gram 重複率）。
  - **BLEU**: 機械翻訳タスクの評価。
  - **BERTScore**: 埋め込みを用いた意味的類似度の評価。
  - **Perplexity**: 言語モデルの予測の不確実性（低いほど自然）。
- **LLM-as-a-Judge（モデルによる評価）**: 高性能な別モデルを使って回答の正確性・関連性・安全性を自動採点。
- **ヒューマン評価（Human Evaluation）**: 業務の専門家や **Amazon SageMaker Ground Truth** / **Amazon Bedrock Model Evaluation** を用いて、ニュアンス・有用性・ブランド適合性を評価。
- **ビジネスメトリクス**: ROI、応答時間（レイテンシー）、コスト/リクエスト、ユーザー満足度（CSAT）、コンバージョン率。

---

## Domain 4: Guidelines for Responsible AI

採点対象コンテンツの **14%** を占める分野です。責任ある AI の中核原則、バイアス対策、透明性・説明可能性、AWS の支援ツールを理解します。

### 4.1 AWS における責任ある AI の 8 つの主要次元
1. **公平性（Fairness）**: 特定の属性（性別、人種、年齢等）に対する不当な差別やバイアスを最小化。
2. **説明可能性（Explainability）**: モデルの予測や判断根拠を人間が理解・評価できること。
3. **プライバシーとセキュリティ（Privacy & Security）**: 個人情報（PII）や機密データの適切な保護と暗号化。
4. **安全性（Safety）**: 有害・不適切・危険な出力や誤用を防止。
5. **制御可能性（Controllability）**: 意図しない振る舞いを検知・修正・停止できる仕組み（ガードレール、Human-in-the-loop）。
6. **真実性と堅牢性（Veracity & Robustness）**: ハルシネーションの抑制と、悪意ある入力に対する耐性。
7. **ガバナンス（Governance）**: AI システムのライフサイクル全体にわたる責任体制とプロセス。
8. **透明性（Transparency）**: モデルの仕組み、学習データの特性、限界、AI によって生成されたコンテンツであることをステークホルダーへ明示。

### 4.2 責任ある AI を支援する AWS ツール・機能
- **Amazon Bedrock Guardrails**: 有害コンテンツ（憎悪、暴力、性表現等）のブロック、拒否トピック設定、PII マスキング、文脈グラウンディングチェック（ハルシネーション検出）。
- **Amazon SageMaker Clarify**: 学習前後の**データバイアス・モデルバイアス検出**および特徴量重要度（SHAP 値等）による**説明可能性レポート**を提供。
- **Amazon SageMaker Model Cards**: モデルの意図された用途、学習データ、評価結果、リスク・制限事項を標準フォーマットで文書化し透明性を確保。
- **AWS AI Service Cards**: AWS が提供するマネージド AI サービスの意図されたユースケース、制限、責任ある利用のためのベストプラクティスを公開した公式ドキュメント。
- **Amazon Augmented AI (Amazon A2I)**: モデルの信頼度スコアが低い予測や重要な意思決定に対して、人間によるレビュー（Human-in-the-loop）ワークフローを容易に組み込み。

---

## Domain 5: Security, Compliance, and Governance for AI Solutions

採点対象コンテンツの **14%** を占める分野です。AI ワークロードのデータ保護、アクセス制御、監査、コンプライアンスを理解します。

### 5.1 AI ソリューションのセキュリティとデータ保護
- **AWS 責任共有モデルとデータプライバシー**:
  - **Amazon Bedrock** では、顧客の入力プロンプトや出力・ファインチューニング用データは**ベースモデルの再学習に使用されず**、モデルプロバイダーとも共有されません。
  - データは転送中（TLS）および保存時（AWS KMS）に暗号化されます。
- **アクセス制御とネットワーク分離**:
  - **IAM**: 最小権限の原則に基づき、特定の Bedrock モデル呼び出しや S3 学習データへのアクセスを制限。
  - **Amazon VPC & AWS PrivateLink**: インターネットを経由せず、プライベートネットワーク経由で Bedrock や SageMaker AI へ安全に接続。
  - **AWS KMS / AWS Secrets Manager**: 学習データ・モデル・API キーの暗号化と機密情報管理。
- **データ保護と脆弱性対策**:
  - **Amazon Macie**: S3 上の学習データや RAG 用ドキュメントに含まれる **PII（個人識別情報）** を自動検出し、意図しない機密情報の学習・露出を防止。
  - **Amazon Inspector**: AI アプリケーションを支える EC2・コンテナ・Lambda の脆弱性を自動スキャン。

### 5.2 ガバナンス・監査・コンプライアンス
- **AWS CloudTrail**: 誰がいつどのモデルや API を呼び出したかの監査ログを記録。
- **Amazon CloudWatch**: 推論レイテンシー、トークン使用量、エラー率、Bedrock モデル呼び出しログ（Model Invocation Logging）を監視。
- **AWS Config**: AI 関連リソース（S3 バケット暗号化、VPC 設定等）の構成変更を追跡し、コンプライアンス違反を自動検知。
- **AWS Artifact**: AWS のコンプライアンス認証レポート（ISO、SOC、HIPAA、GDPR 等）を取得。
- **AWS Trusted Advisor / AWS Well-Architected Tool（Generative AI Lens）**: セキュリティ・コスト・信頼性の観点から AI アーキテクチャを継続的にレビュー・最適化。
- **データガバナンス**: データリネージ（データの出所・変換履歴の追跡）、データ保持ポリシー、ライセンス・著作権コンプライアンス、モデルバージョニング。

---

## Service Name Changes and Deprecation Tracking

過去の教材・問題集と現行の AWS 公式試験ガイド（AIF-C01 v1.2、2026年10月29日改訂）との対応を把握できるよう、主なサービス名称変更・新規追加・試験範囲変更をトラッキングしています。

### サービス名称変更・最新追加（AIF-C01 準拠）
| 旧名称 / 関連概念 | 現名称・追加サービス（AIF-C01 準拠） | 備考 |
| --- | --- | --- |
| Amazon SageMaker | **Amazon SageMaker AI** | 試験ガイド上で Amazon SageMaker AI として記載 |
| Amazon QuickSight | **Amazon Quick** | 試験ガイド上で Amazon Quick として記載 |
| Amazon Elasticsearch Service | **Amazon OpenSearch Service** | ベクトル検索（RAG のベクトルストア）としても頻出 |
| （新規追加） | **Amazon Nova** | AWS 独自のマルチモーダル基盤モデルファミリー |
| （新規追加） | **Amazon Bedrock AgentCore / Strands Agents** | エージェンティック AI の構築・本番運用基盤 |
| （新規追加） | **Kiro / AWS Transform** | 生成 AI 開発ツール・レガシーモダナイゼーション |
| （新規追加概念） | **Model Context Protocol (MCP) / コンテキストエンジニアリング** | エージェントと外部システム連携・コンテキスト設計 |

### 試験範囲改訂履歴（2026年10月29日 v1.2）
| 項目 | 内容 |
| --- | --- |
| **v1.2（2026年10月29日）** | 試験対象外リストから廃止済みサービス（Amazon Elastic Transcoder、AWS Elemental MediaStore、AWS IoT 1-Click、AWS IoT Analytics、AWS IoT Events、Amazon Nimble Studio）を削除 |
