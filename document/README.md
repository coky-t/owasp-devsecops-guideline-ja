# OWASP DevSecOps ガイドライン

OWASP DevSecOps ガイドラインはどのようにしてセキュアなパイプラインを実装するかを説明し、ベストプラクティスを使用し、この事象に使用できるツールを紹介します。また、このプロジェクトは開発プロセスにおいてシフトレフトのセキュリティ文化を促進することに役立てようとしています。
このプロジェクトは開発パイプライン、つまり DevOps パイプラインを持つあらゆる規模の企業に役立ちます。
このプロジェクトでは、セキュアな DevOps パイプラインの展望を描き、カスタマイズされた要件に基づいてそれを改善していきます。

理想とする目標は **"(設計やアプリケーションの脆弱性による) セキュリティ問題をできるだけ早く検出すること"** です。

## ガイドラインの構成方法

このガイドラインは三つの柱を中心に構成されています。

- **要員 (People)** — チーム、役割、文化、トレーニング。
- **プロセス (Process)** — すべての SDLC ステージ (**設計 (Design)**、**開発 (Develop)**、**ビルド (Build)**、**テスト (Test)**、**リリース (Release)**、**デプロイ (Deploy)**、**運用 (Operate)**) に編み込まれたセキュリティ活動。
- **ガバナンス (Governance)** — コンプライアンス、Policy as Code、報告、ASPM、AI ガバナンス。

最新版は 2025/2026 年向けに改訂されており、NIST SSDF, OWASP SAMM, OWASP DSOMM, SLSA などのフレームワークと整合されています。以下の [目次](#table-of-contents) を参照するか、[最新バージョン](current-version/README.md) を閲覧してください。

## 最初のステップ

DevSecOps とは DevOps にセキュリティを取り込むことです。しかし CI/CD のペースに追いつくためにはソフトウェア作成やテストの初期段階でセキュリティを注入する必要があります。

![DevSecOps cycle](assets/images/DevSecOps-cycle.png)

[OWASP プロアクティブコントロール](https://owasp.org/www-project-proactive-controls/) にはすべての開発者がアプリケーションをコーディングする際に実装しなければならないセキュリティコントロールのトップ 10 をリストしています。このセットは DevSecOps サイクルでコードを設計、記述、またはテストしなければならないときの出発点と考えてください。

また [OWASP ソフトウエアセキュリティ保証成熟度モデル (Software Assurance Maturity Model, SAMM)](https://owaspsamm.org/model/) にしたがって、成熟度に応じたセキュリティ要件 (およびその他) に対して考慮すべきことを確立することができます。

## パイプラインに追加するもの

![DevSecOps pipeline](assets/images/DevSecOps-pipeline.png)
最初に、基本的なパイプラインに以下のステップを実装することを検討します。

- 潜在的なクレデンシャルの漏洩を発見するために git リポジトリをスキャンする
- SCA (ソフトウェアコンポジション解析)
- SAST (静的アプリケーションセキュリティテスト)
- IaC スキャン (Terraform, HelmChart コードをスキャンして設定ミスを発見する)
- ソフトウェアサプライチェーンセキュリティ (SBOM、アーティファクトの署名と来歴、CI/CD パイプラインセキュリティ)
- IAST (インタラクティブアプリケーションセキュリティテスト)
- API セキュリティ
- DAST (動的アプリケーションセキュリティテスト)
- CNAPP (クラウドネイティブアプリケーション保護)
- インフラストラクチャスキャン
- 他のツールからの継続的なスキャン
- コンプライアンスチェックと Policy as Code
- セキュリティゲート (リスクのあるビルドやリリースをブロックする品質ゲート)
- 一元化されたレポーティングと ASPM (Application Security Posture Management)
- AI/LLM セキュリティおよび AI ガバナンス (AI 支援開発と AI 搭載機能のセキュリティ保護)

ソフトウェア開発ライフサイクル (SDLC) やソフトウェアアーキテクチャにしたがってパイプラインのステップをカスタマイズし、始めていれば段階的に自動化を追加することができます。
たとえば SAST/DAST からセキュリティコントロールが組み込まれた通常のテストスイートに切り替えたり、既知の脆弱な依存関係をチェックする監査スクリプトを追加することができます。

CI/CD は SecOps にとって有利であり、セキュリティ対策やコントロールのための特権的なエントリポイントとなります。
ただし、CI/CD ツールを使用して自動化を行う場合にはツール自体が攻撃対象領域を拡大することがよくあることに注意します。そのため、ソフトウェアのビルド、デプロイメント、および自動化にセキュリティコントロールを配置します。

---

## 目次 <a name="table-of-contents"></a>

- [0-概論 (Intro)](current-version/0-Intro)
  - [0-1-序文 (Intro)](current-version/0-Intro/0-1-Intro.md)
  - [0-2-概要 (Overview)](current-version/0-Intro/0-2-Overview.md)
  - [0-3-フレームワークと標準 (Frameworks-and-Standards)](current-version/0-Intro/0-3-Frameworks-and-Standards.md)
  - [0-4-規制マッピング: CRA, NIS2, SSDF (Regulatory-Mapping-CRA-NIS2-SSDF)](current-version/0-Intro/0-4-Regulatory-Mapping-CRA-NIS2-SSDF.md)
- [1-要員 (People)](current-version/1-People)
  - [1-1-チーム形成 (Shape-the-team)](current-version/1-People/1-1-Shape-the-team)
    - [1-1-1-セキュリティチャンピオン (Security-champions)](current-version/1-People/1-1-Shape-the-team/1-1-1-Security-champions.md)
    - [1-1-2-役割と責任 (Roles-and-Responsibilities)](current-version/1-People/1-1-Shape-the-team/1-1-2-Roles-and-Responsibilities.md)
    - [1-1-3-セキュリティチャンピオンプレイブックテンプレート (Security-champions-playbook-templates)](current-version/1-People/1-1-Shape-the-team/1-1-3-Security-champions-playbook-templates.md)
  - [1-2-トレーニング (Training)](current-version/1-People/1-2-Training)
    - [1-2-1-セキュアコーディング (Secure-coding)](current-version/1-People/1-2-Training/1-2-1-Secure-coding.md)
    - [1-2-2-セキュリティ CI/CD (Security-CICD)](current-version/1-People/1-2-Training/1-2-2-Security-CICD.md)
    - [1-2-3-セキュリティ文化と意識 (Security-culture-and-awareness)](current-version/1-People/1-2-Training/1-2-3-Security-culture-and-awareness.md)
- [2-プロセス (Process)](current-version/2-Process)
  - [2-1-設計 (Design)](current-version/2-Process/2-1-Design)
    - [2-1-1-脅威モデリング (Threat-modeling)](current-version/2-Process/2-1-Design/2-1-1-Threat-modeling.md)
    - [2-1-2-セキュアな設計と要件 (Secure-design-and-requirements)](current-version/2-Process/2-1-Design/2-1-2-Secure-design-and-requirements.md)
  - [2-2-開発 (Develop)](current-version/2-Process/2-2-Develop)
    - [2-2-1-コミット前 (Pre-commit)](current-version/2-Process/2-2-Develop/2-2-1-Pre-commit)
      - [2-2-1-1-プレコミット (Pre-commit)](current-version/2-Process/2-2-Develop/2-2-1-Pre-commit/2-2-1-1-Pre-commit.md)
      - [2-2-1-2-シークレット管理 (Secrets-Management)](current-version/2-Process/2-2-Develop/2-2-1-Pre-commit/2-2-1-2-Secrets-Management.md)
      - [2-2-1-3-コードのリンティング (Linting-code)](current-version/2-Process/2-2-Develop/2-2-1-Pre-commit/2-2-1-3-Linting-code.md)
      - [2-2-1-4-リポジトリ堅牢化 (Repository-Hardening)](current-version/2-Process/2-2-Develop/2-2-1-Pre-commit/2-2-1-4-Repository-Hardening.md)
    - [2-2-2-IDE と AI 支援開発 (IDE-and-AI-assisted-development)](current-version/2-Process/2-2-Develop/2-2-2-IDE-and-AI-assisted-development.md)
    - [2-2-3-セキュアコードレビュー (Secure-Code-Review)](current-version/2-Process/2-2-Develop/2-2-3-Secure-Code-Review.md)
    - [2-2-4-開発者ワークステーションと開発コンテナセキュリティ (Developer-Workstation-and-Dev-Container-Security)](current-version/2-Process/2-2-Develop/2-2-4-Developer-Workstation-and-Dev-Container-Security.md)
    - [2-2-5-AI エージェントと MCP セキュリティ (AI-Agent-and-MCP-Security)](current-version/2-Process/2-2-Develop/2-2-5-AI-Agent-and-MCP-Security.md)
  - [2-3-ビルド (Build)](current-version/2-Process/2-3-Build)
    - [2-3-1-静的解析 (Static-Analysis)](current-version/2-Process/2-3-Build/2-3-1-Static-Analysis)
      - [2-3-1-1-静的アプリケーションセキュリティテスト (Static-Application-Security-Testing)](current-version/2-Process/2-3-Build/2-3-1-Static-Analysis/2-3-1-1-Static-Application-Security-Testing.md)
    - [2-3-2-ソフトウェアコンポジション解析 (Software-Composition-Analysis)](current-version/2-Process/2-3-Build/2-3-2-Software-Composition-Analysis)
      - [2-3-2-1-ソフトウェアコンポジション解析 (Software-Composition-Analysis)](current-version/2-Process/2-3-Build/2-3-2-Software-Composition-Analysis/2-3-2-1-Software-Composition-Analysis.md)
      - [2-3-2-2-依存関係管理とクールダウンポリシー (Dependency-Management-and-Cooldown-Policies)](current-version/2-Process/2-3-Build/2-3-2-Software-Composition-Analysis/2-3-2-2-Dependency-Management-and-Cooldown-Policies.md)
    - [2-3-3-コンテナセキュリティ (Container-Security)](current-version/2-Process/2-3-Build/2-3-3-Container-Security)
      - [2-3-3-1-コンテナスキャン (Container-Scanning)](current-version/2-Process/2-3-Build/2-3-3-Container-Security/2-3-3-1-Container-Scanning.md)
      - [2-3-3-2-コンテナ堅牢化 (Container-Hardening)](current-version/2-Process/2-3-Build/2-3-3-Container-Security/2-3-3-2-Container-Hardening.md)
    - [2-3-4-Infrastructure as Code セキュリティ (Infrastructure-as-Code-Security)](current-version/2-Process/2-3-Build/2-3-4-Infrastructure-as-Code-Security)
      - [2-3-4-1-Infrastructure as Code スキャン (Infrastructure-as-Code-Scanning)](current-version/2-Process/2-3-Build/2-3-4-Infrastructure-as-Code-Security/2-3-4-1-Infrastructure-as-Code-Scanning.md)
    - [2-3-5-セキュリティゲート (Security-Gates)](current-version/2-Process/2-3-Build/2-3-5-Security-Gates.md)
    - [2-3-6-サプライチェーンセキュリティ (Supply-Chain-Security)](current-version/2-Process/2-3-Build/2-3-6-Supply-Chain-Security)
      - [2-3-6-1-SBOM (SBOM)](current-version/2-Process/2-3-Build/2-3-6-Supply-Chain-Security/2-3-6-1-SBOM.md)
      - [2-3-6-2-アーティファクトの署名と来歴 (Artifact-Signing-and-Provenance)](current-version/2-Process/2-3-Build/2-3-6-Supply-Chain-Security/2-3-6-2-Artifact-Signing-and-Provenance.md)
      - [2-3-6-3-CICD パイプラインセキュリティ (CICD-Pipeline-Security)](current-version/2-Process/2-3-Build/2-3-6-Supply-Chain-Security/2-3-6-3-CICD-Pipeline-Security.md)
  - [2-4-テスト (Test)](current-version/2-Process/2-4-Test)
    - [2-4-1-インタラクティブアプリケーションセキュリティテスト (Interactive-Application-Security-Testing)](current-version/2-Process/2-4-Test/2-4-1-Interactive-Application-Security-Testing.md)
    - [2-4-2-動的アプリケーションセキュリティテスト (Dynamic-Application-Security-Testing)](current-version/2-Process/2-4-Test/2-4-2-Dynamic-Application-Security-Testing.md)
    - [2-4-3-モバイルアプリケーションセキュリティテスト (Mobile-Application-Security-Test)](current-version/2-Process/2-4-Test/2-4-3-Mobile-Application-Security-Test.md)
    - [2-4-4-API セキュリティ (API-Security)](current-version/2-Process/2-4-Test/2-4-4-API-Security.md)
    - [2-4-5-構成ミスチェック (Misconfiguration-Check)](current-version/2-Process/2-4-Test/2-4-5-Misconfiguration-Check.md)
    - [2-4-6-AI/LLM アプリケーションセキュリティテスト (AI-LLM-Application-Security-Testing)](current-version/2-Process/2-4-Test/2-4-6-AI-LLM-Application-Security-Testing.md)
    - [2-4-7-ファズテスト (Fuzz-Testing)](current-version/2-Process/2-4-Test/2-4-7-Fuzz-Testing.md)
    - [2-4-8-セキュリティリグレッションテスト (Security-Regression-Testing)](current-version/2-Process/2-4-Test/2-4-8-Security-Regression-Testing.md)
  - [2-5-リリース (Release)](current-version/2-Process/2-5-Release)
    - [2-5-1-リリース (Release)](current-version/2-Process/2-5-Release/2-5-1-Release.md)
  - [2-6-デプロイ (Deploy)](current-version/2-Process/2-6-Deploy)
    - [2-6-1-デプロイ (Deploy)](current-version/2-Process/2-6-Deploy/2-6-1-Deploy.md)
    - [2-6-2-Kubernetes と GitOps のシークレット (Secrets-in-Kubernetes-and-GitOps)](current-version/2-Process/2-6-Deploy/2-6-2-Secrets-in-Kubernetes-and-GitOps.md)
  - [2-7-運用 (Operate)](current-version/2-Process/2-7-Operate)
    - [2-7-1-クラウドネイティブセキュリティ (Cloud-Native-Security)](current-version/2-Process/2-7-Operate/2-7-1-Cloud-Native-Security.md)
    - [2-7-2-ログ記録と監視 (Logging-and-Monitoring)](current-version/2-Process/2-7-Operate/2-7-2-Logging-and-Monitoring.md)
    - [2-7-3-ペンテスト (Pentest)](current-version/2-Process/2-7-Operate/2-7-3-Pentest.md)
    - [2-7-4-脆弱性管理 (Vulnerability-Management)](current-version/2-Process/2-7-Operate/2-7-4-Vulnerability-Management.md)
    - [2-7-5-VDP とバグバウンティ (VDP-and-Bug-bounty)](current-version/2-Process/2-7-Operate/2-7-5-VDP-and-Bug-bounty.md)
    - [2-7-6-侵害と攻撃のシミュレーション (Breach-and-attack-simulation)](current-version/2-Process/2-7-Operate/2-7-6-Breach-and-attack-simulation.md)
    - [2-7-7-Kubernetes ランタイムポリシーの強制 (Kubernetes-Runtime-Policy-Enforcement)](current-version/2-Process/2-7-Operate/2-7-7-Kubernetes-Runtime-Policy-Enforcement.md)
    - [2-7-8-WAF, WAAP, RASP (WAF-WAAP-and-RASP)](current-version/2-Process/2-7-Operate/2-7-8-WAF-WAAP-and-RASP.md)
    - [2-7-9-サーバーレスと PaaS のランタイムセキュリティ (Serverless-and-PaaS-Runtime-Security)](current-version/2-Process/2-7-Operate/2-7-9-Serverless-and-PaaS-Runtime-Security.md)
    - [2-7-10-インシデント対応と検知エンジニアリング (Incident-Response-and-Detection-Engineering)](current-version/2-Process/2-7-Operate/2-7-10-Incident-Response-and-Detection-Engineering.md)
    - [2-7-11-セキュリティカオスエンジニアリング (Security-Chaos-Engineering)](current-version/2-Process/2-7-Operate/2-7-11-Security-Chaos-Engineering.md)
- [3-ガバナンス (Governance)](current-version/3-Governance)
  - [3-1-コンプライアンス監査 (Compliance-Auditing)](current-version/3-Governance/3-1-Compliance-Auditing)
    - [3-1-1-コンプライアンス監査 (Compliance-Auditing)](current-version/3-Governance/3-1-Compliance-Auditing/3-1-1-Compliance-Auditing.md)
    - [3-1-2-Policy as Code (Policy-as-code)](current-version/3-Governance/3-1-Compliance-Auditing/3-1-2-Policy-as-code.md)
    - [3-1-3-セキュリティベンチマーク (Security-benchmarking)](current-version/3-Governance/3-1-Compliance-Auditing/3-1-3-Security-benchmarking.md)
  - [3-2-データ保護 (Data-protection)](current-version/3-Governance/3-2-Data-protection.md)
  - [3-3-レポーティング (Reporting)](current-version/3-Governance/3-3-Reporting)
    - [3-3-1-成熟度追跡 (Tracking-maturities)](current-version/3-Governance/3-3-Reporting/3-3-1-Tracking-maturities.md)
    - [3-3-2-脆弱性一元管理ダッシュボード (Central-vulnerability-management-dashboard)](current-version/3-Governance/3-3-Reporting/3-3-2-Central-vulnerability-management-dashboard.md)
    - [3-3-3-ASPM (ASPM)](current-version/3-Governance/3-3-Reporting/3-3-3-ASPM.md)
    - [3-3-4-エクスポージャー管理と CTEM (Exposure-Management-CTEM)](current-version/3-Governance/3-3-Reporting/3-3-4-Exposure-Management-CTEM.md)
  - [3-4-AI ガバナンスとリスク (AI-Governance-and-Risk)](current-version/3-Governance/3-4-AI-Governance-and-Risk.md)

---

## 貢献

貢献を歓迎します。誤記の修正、ツールの追加、あるいは新しいトピックの提案などを issue やプルリクエストを開いてください。ツールリストはベンダー中立とし、アルファベット順にしてください。また、ファイルの追加や名前変更を行う際には、目次を更新してください (目次生成器については [doc-utilities](https://github.com/OWASP/DevSecOpsGuideline/blob/master/doc-utilities/README.md) を参照してください)。

### ローカルでのチェックの実行

CI はすべてのプルリクエストで [pre-commit](https://pre-commit.com/) (マークダウンのリント、行末の空白、ファイル末尾の改行、YAML/JSON 妥当性) を実行します。プッシュ前にローカルで同じフックを実行すれば、CI エラー (赤色表示) を防ぎます。

```bash
python3.13 -m pip install pre-commit
pre-commit install          # run the hooks automatically on every commit
pre-commit run --all-files  # or run them once across the whole repository
```

プルリクエストでは CI は変更されたファイルのみをチェックしますが、`master` へのプッシュではリポジトリ全体をチェックします。

## 以前のバージョン

以前の版は [old-versions](old-versions/) にあります (V0.1, V0.2, V0.3)。

## ライセンス

このプロジェクトは [Creative Commons Attribution-ShareAlike 4.0 International License](LICENSE.md) の下でライセンスされています。

OWASP ウェブサイトのプロジェクトページは [OWASP DevSecOps Guideline Project](https://owasp.org/www-project-devsecops-guideline/) にあります
