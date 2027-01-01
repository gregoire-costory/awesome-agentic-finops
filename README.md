# Awesome Agentic FinOps [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated, opinionated map of agentic and open-source tooling for cloud cost management (FinOps): MCP servers, AI cost agents and assistants, assistant skills, and the broader open-source FinOps ecosystem.

This list leads with the **agentic layer** (the tools that let you query, analyze, and act on cloud cost through an AI assistant) because that is the part the older FinOps lists do not cover, and keeps a complete map of the established open-source FinOps tooling underneath it.

Maintained by the team at [Costory](https://costory.io). Costory is a vendor and is tagged `vendor` in the list, the same as every other vendor, and its entry is held to the same bar. Additions, corrections, and removals (including of our own entry) are welcome by pull request or issue. See [Contributing](CONTRIBUTING.md) for the inclusion criteria.

## What is "agentic FinOps"?

A rough maturity ladder, useful for reading the list:

- **L0 - Dashboards.** You read charts and pull reports by hand.
- **L1 - Chat with your costs.** Ask questions in natural language and get answers (most MCP servers and assistants today).
- **L2 - The agent acts, with approval.** It creates alerts, reports, annotations, or tickets on your say-so.
- **L3 - Closed loop.** It proposes and executes changes (rightsizing, commitments) within guardrails.

Two capabilities separate the genuinely useful from the demo: whether a tool understands your **business context** (allocation, unit economics, virtual dimensions, not just raw service spend), and whether it can safely **act** rather than only answer. The comparison table notes both.

## Contents

- [Agentic FinOps](#agentic-finops)
  - [Comparison](#comparison)
  - [MCP servers](#mcp-servers)
  - [AI cost agents & assistants](#ai-cost-agents--assistants)
  - [Assistant skills & plugins](#assistant-skills--plugins)
  - [Evals & benchmarks](#evals--benchmarks)
- [The broader open-source FinOps ecosystem](#the-broader-open-source-finops-ecosystem)
  - [Kubernetes & container cost](#kubernetes--container-cost)
  - [Infrastructure as code cost](#infrastructure-as-code-cost)
  - [Multi-cloud platforms & scanners](#multi-cloud-platforms--scanners)
  - [AWS](#aws)
  - [Azure](#azure)
  - [GCP & other clouds](#gcp--other-clouds)
  - [Pricing data & calculators](#pricing-data--calculators)
  - [GreenOps & sustainability](#greenops--sustainability)
  - [Standards & foundations](#standards--foundations)
  - [Learning & reference](#learning--reference)
  - [Related lists](#related-lists)

## Agentic FinOps

### Comparison

Vendor tools and the most active open-source MCP servers, side by side. "Acts" means it can take an action (create an alert, report, or annotation) and not only answer. "Context" means it models allocation or unit economics, not just raw service spend.

| Tool | Kind | Cost sources | License | Delivery | Acts | Context | Note |
|------|------|--------------|---------|----------|------|---------|------|
| [Costory](https://docs.costory.io/features/mcp) `vendor` | Assistant + MCP | Multi (cloud, LLM, data platforms) | Commercial (Starter from $300/month, 30-day trial) | Hosted, OAuth | Yes (alerts, reports, dashboards) | Yes | Context layer: business metrics, unit economics, virtual dimensions. |
| [Vantage](https://www.vantage.sh) `vendor` | Agent + MCP | Multi (cloud + SaaS) | Commercial; MCP servers open source | Hosted + self-host MCP | Yes (agent buys SP/RI, human-in-loop) | Partial | FinOps Certified Platform; open-sourced local and remote MCP servers. |
| [CloudZero](https://www.cloudzero.com) `vendor` | Assistant + MCP | Multi (cloud + SaaS) | Commercial | Hosted | Chat | Yes | "Ask Advisor"; strong unit-cost / cost-per-customer focus. |
| [AWS FinOps Agent](https://aws.amazon.com/blogs/aws-cloud-financial-management/aws-finops-agent-is-now-public-preview/) `vendor` | Agent | AWS only | Free in preview (usage cap) | AWS console (us-east-1) | Yes (reports, Jira tickets) | Partial (context files) | Public preview June 2026. Root-causes anomalies via CloudTrail; no MCP; multi-account via management account. |
| [Solvicus](https://solvicus.com) `vendor` | MCP | GCP public pricing only; no billing access | Commercial (free tier) | Hosted, OAuth or API key | No (recommends; you purchase in GCP) | No | Sizes GCP CUD commitments from forward demand (contracts, renewals, pipeline) rather than usage history. |
| [aws-cost-explorer-mcp-server](https://github.com/aarora79/aws-cost-explorer-mcp-server) | MCP | AWS | OSS (MIT) | Self-host | Read | No | Cost Explorer plus Bedrock invocation logs. |
| [aws-finops-mcp-server](https://github.com/ravikiranvm/aws-finops-mcp-server) | MCP | AWS | OSS (MIT) | Self-host | Read + audit | No | Cost analysis, waste audit, budgets across CLI profiles. |
| [AzurePricingMCP](https://github.com/msftnadavbh/AzurePricingMCP) | MCP | Azure | OSS (MIT) | Self-host | Read | No | Retail pricing, Spot and savings analysis, orphaned-resource detection. |
| [cloud-cost-mcp](https://github.com/jasonwilbur/cloud-cost-mcp) | MCP | AWS, Azure, GCP, OCI | OSS (Apache-2.0) | Self-host | Read | No | Multi-cloud price comparison from public APIs. |
| [aws-calculator-mcp](https://github.com/Musheer360/aws-calculator-mcp) | MCP | AWS | OSS (MIT) | Self-host | Read | No | Drives the AWS Pricing Calculator, no credentials. |

### MCP servers

Model Context Protocol servers that expose cloud cost data and actions to AI assistants.

- [aarora79/aws-cost-explorer-mcp-server](https://github.com/aarora79/aws-cost-explorer-mcp-server) - AWS spend via Cost Explorer plus Amazon Bedrock model-invocation logs. Good if you want cloud and LLM spend in one place.
- [ravikiranvm/aws-finops-mcp-server](https://github.com/ravikiranvm/aws-finops-mcp-server) - AWS cost analysis, waste audit, and budgets across CLI profiles; credentials stay local.
- [prashantgupta123/aws-finops-mcp-server](https://github.com/prashantgupta123/aws-finops-mcp-server) - AWS FinOps MCP packaged for the Amazon Bedrock AgentCore runtime.
- [msftnadavbh/AzurePricingMCP](https://github.com/msftnadavbh/AzurePricingMCP) - Azure retail pricing with Spot and savings analysis and orphaned-resource detection.
- [julianobarbosa/azure-finops-mcp-server](https://github.com/julianobarbosa/azure-finops-mcp-server) - Azure cost analysis, waste audit, and budgets over MCP.
- [chaandannn/finopsmcp](https://github.com/chaandannn/finopsmcp) - "nable", connects an assistant to AWS, Azure, GCP, and SaaS billing (such as Datadog) in plain English.
- [Musheer360/aws-calculator-mcp](https://github.com/Musheer360/aws-calculator-mcp) - Drives the AWS Pricing Calculator (436 services) via headless Chrome; no credentials required.
- [jasonwilbur/cloud-cost-mcp](https://github.com/jasonwilbur/cloud-cost-mcp) - Multi-cloud price comparison (AWS, Azure, GCP, OCI) from public pricing APIs.
- [connormatthewdouglas/agent-work-stack-deals](https://github.com/connormatthewdouglas/agent-work-stack-deals) - Free MCP server (the local uvx package is read-only; the hosted endpoint adds optional price watches and alerts) for GPU cloud rental prices, price changes and deals across providers. Hosted at `https://lantern-works-mcp.lantern-works.workers.dev/mcp` with no API key, or run locally with `uvx lantern-works-deals-mcp`.
- [ecos-labs/ecos](https://github.com/ecos-labs/ecos) - Open FinOps data stack with a CLI and an MCP server.
- [aws-samples/sample-cfm-tips-mcp](https://github.com/aws-samples/sample-cfm-tips-mcp) - MCP server built on AWS Cloud Financial Management playbooks.
- [Clozq/spendfuse](https://github.com/Clozq/spendfuse) - AWS spending kill switch that runs as a Lambda function in your own account, estimates spend from CloudWatch usage metrics every 5 minutes, and throttles or stops the resource causing a runaway (dry-run by default, never deletes). Its stdio MCP server's `check_budget` tool lets AI agents check the budget before provisioning and denies when the fuse has tripped or its status is stale.
- [Cloudaware MCP](https://docs.cloudaware.com/DOCS/cloudaware-mcp-overview) `vendor` - Connects assistants to the Cloudaware CMDB graph and BigQuery cost and usage exports via read-only SQL, joining infrastructure metadata with spend.
- [CloudQuell MCP](https://docs.cloudquell.com/mcp/get-started/overview/) `vendor` - Connects assistants to multi-cloud and AI cost data across AWS, Azure, GCP, Snowflake, Anthropic, and OpenAI, with tools for cost analysis, commitments, savings recommendations, anomalies, allocation, and budgets.
- [Solvicus](https://solvicus.com/finops-mcp-server) `vendor` - Sizes Google Cloud committed use discount (CUD) commitments against forward demand you already know (signed contracts, renewals, and weighted pipeline) instead of usage history. Recommend-only, with no billing or console access.
- [ZopDev MCP](https://zop.dev/learn/mcp-server) `vendor` - Cloud cost and infrastructure governance across AWS, Azure, GCP, Databricks and Snowflake; 263 tools (155 read, 108 write) over a hosted remote MCP endpoint, read-only by default with optional scoped writes.
- [towardsthecloud/cloudburn](https://github.com/towardsthecloud/cloudburn) `vendor` - MCP server for read-only AWS cost checks in Terraform, CloudFormation, and live accounts, with a CLI and a Claude Code/Codex plugin.
- [markatdataandbeyond/dbu-waste-finder](https://github.com/markatdataandbeyond/dbu-waste-finder) `vendor` - Read-only Databricks DBU cost and waste checks from system tables (idle SQL warehouses, long auto-stop, jobs on all-purpose, Delta OPTIMIZE/VACUUM needs). Proposes Asset Bundle diffs and SQL; never applies them. MIT-licensed notebook and stdio MCP server.
- [Compare Cloud Costs MCP Server](https://comparecloudcosts.com/mcp) `vendor` - MCP server for cross-provider cloud pricing: compare prices, search AI models, estimate workload architecture costs, and check datacenter compliance across 33 cloud providers.
- [77eggs](https://77eggs.com/agents) `vendor` - Hosted Streamable HTTP MCP server (OAuth 2.1 or personal access token) for modeling cloud, AI and SaaS costs and pricing before launch, computed over open pricing packs. Free tier. For founders and engineering leads.
- [QuorumProof MCP Server](https://quorumproof.com/docs/) - Free, no-signup read-only Streamable HTTP MCP server (`https://quorumproof.com/mcp`, `com.quorumproof/quorumproof-mcp`) providing deterministic AWS RDS (MySQL 8.0, PostgreSQL 14) and SQL Server 2016/2017 Extended Support surcharge calculators, 2026-2027 database EOL lookups, and invoice rounding tie-outs.
- [CloudCut](https://cloudcut.mayleaf.dev) `vendor` - Hosted Streamable HTTP MCP server (`dev.mayleaf/cloudcut`) and browser auditor for AWS, GCP, and Vercel egress, Graviton, and R2 savings, with an open-source CLI (`mayleaf/cloudcut`).
- [QueryTroll](https://github.com/redpeak-software/querytroll-action) `vendor` - Offline Snowflake and BigQuery SQL/dbt cost and silent-correctness linter (MIT CLI, GitHub Action, and local stdio MCP server; commercial Founding Team plans at [querytroll.com/pricing](https://querytroll.com/pricing)) for data and FinOps teams.
- [NGrey9/dataexit-eu-act](https://github.com/NGrey9/dataexit-eu-act) `vendor` - Offline EU Data Act Article 29 cloud-egress and switching-fee compliance auditor (MIT CLI, local stdio MCP server, n8n workflow, and browser workbench; optional commercial Pro packs) for FinOps and platform teams.
- [Clayton Cybersecurity FinOps MCP](https://github.com/claytoncybersecurity/claytoncyber-mcp) `vendor` - Hosted, no-signup read-only Streamable HTTP MCP server (`https://claytoncyber.com/mcp/finops`, `io.github.claytoncybersecurity/claytoncyber-mcp`) for AWS/GCP/Azure vs Cloudflare R2 egress and LLM API token/prompt-cache/GPU break-even TCO estimates, 3-year and 5-year SaaS vs owned-software ROI modeling, Kubernetes ResourceQuota/VPA/Karpenter/GPU waste audits, and cloud/AI budget, anomaly-alert, and FOCUS tag checks. For platform, cloud, and FinOps teams.
- [99plug FinOps & TCO MCP](https://99plug.com/mcp) `vendor` - Free, no-signup read-only Streamable HTTP MCP server (`https://99plug.com/api/mcp`) covering 459+ SaaS tools, 80 open-source alternatives, and 3-year TCO calculators, paired with a zero-dependency MIT CLI, GitHub Action, and Claude Skill ([Vishal52525/99plug-finops-cli](https://github.com/Vishal52525/99plug-finops-cli)) that scans codebases offline for closed-SaaS SDKs and emits starter Docker Compose stacks plus Timed-Restore RTO rubrics. Commercial starter kits and deployment services at [99plug.com/store](https://99plug.com/store). For founders, agencies, and engineering teams comparing SaaS vs. self-hosted spend.
- [NGrey9/burnclamp](https://github.com/NGrey9/burnclamp) `vendor` - Offline AI agent and MCP FinOps circuit-breaker and `tools/list` context-bloat X-Ray with 32-model BigInt micro-USD accounting, 5-minute prompt-cache TTL miss detection, Luhn/MOD-97 DLP redaction, SHA-256 SQLite WAL audit ledger, and local stdio MCP server (MIT CLI, Docker image, and offline browser configurator; optional commercial Pro packs) for developers, agencies, and FinOps teams.
- [motsell/vps-catalog-mcp](https://github.com/motsell/vps-catalog-mcp) `vendor` - Local MIT stdio MCP server (Go SDK v1.7.0) with one read-only tool (`find_vps_plans`) querying public MOTSELL `catalog.json` VPS prices in USD cents by CPU, RAM, disk, plan code, and term without an API key or location filter. For developers and engineering teams comparing VPS compute costs.
- [gabhack/aws-finops-guard](https://github.com/gabhack/aws-finops-guard) `vendor` - Zero-dependency MIT Python 3.10+ read-only local stdio MCP server, CLI, GitHub Action, and VS Code/Cursor extension that audits AWS infrastructure snapshots (unattached/gp2 EBS volumes, idle NAT Gateways, missing S3/DynamoDB VPC endpoints, oversized non-prod RDS, unassociated EIPs) and LLM/Bedrock prompt waste; optional paid Pro license unlocks Terraform HCL remediation and SARIF 2.1.0 output. For engineering and FinOps teams running local or CI/CD cost gates.
- [ChronoVM MCP](https://chronovm.com/docs/mcp) `vendor` - Hosted Streamable HTTP MCP server (`https://chronovm.com/mcp`, `io.github.apenugon/chronovm`) with a zero-signup `agent_swarm_cost_calculator` comparing monthly parallel coding-agent sandbox spend across ChronoVM (`$0/hr` idle Merkle freeze, live `virtio-balloon` downscaling), E2B, Daytona, Agent37, and Modal, plus authenticated per-worker LLM spend-cap proxy tokens (`HTTP 402` cutoff). Apache-2.0 SDKs and Agent Skill at [apenugon/chronovm](https://github.com/apenugon/chronovm).

### AI cost agents & assistants

Agents and copilots that analyze and act on cloud cost. Includes the commercial leaders for completeness (tagged `vendor`).

- [AWS FinOps Agent](https://aws.amazon.com/blogs/aws-cloud-financial-management/aws-finops-agent-is-now-public-preview/) `vendor` - AWS's own agent (public preview, June 2026): investigates anomalies to root cause via CloudTrail, answers cost questions, schedules reports, and files optimization recommendations as Jira tickets. AWS only, console-based, free during preview with a usage cap.
- [Vantage](https://www.vantage.sh) `vendor` - FinOps Agent that proactively finds savings and can execute commitment purchases with approval; ships open-source MCP servers.
- [CloudZero](https://www.cloudzero.com) `vendor` - "Ask Advisor" conversational assistant plus an MCP server; strong on unit cost and cost-per-customer.
- [Costory](https://www.costory.io) `vendor` - Cloud and LLM cost context for platform teams. One provider and one reader: build it yourself with the open-source finops-skills. Several providers and teams: Costory allocates every bill and answers in Claude, Slack and any MCP client. Read-only on your cloud. Starter from $300/month, 30-day free trial.
- [Atmoz](https://atmoz.co) `vendor` - Real-time cloud and AI efficiency platform; its Finius agent detects waste as it happens and pushes recommendations into Slack, Teams, and the IDE; read-only, with budgets, SSO, and RBAC.
- [NudgeBee](https://github.com/nudgebee/nudgebee) `vendor` - Self-hosted agent that detects idle resources, spend anomalies, and rightsizing opportunities across AWS, Azure, GCP, and Kubernetes, and applies fixes through approval-gated runbooks. For platform and FinOps teams that want the optimization running inside their own cluster.
- [Oodle AI](https://www.oodle.ai/product/ai-cost-management) `vendor` - AI cost management for coding agents (Claude Code, Codex): spend by user, model, team, and repo, session-level waste detection, and cost per PR. Part of Oodle's observability platform, with an MCP server.
- [Nife Cost](https://cost.nife.io) `vendor` - Reads AWS spend (Azure, Google Cloud, and several smaller clouds in beta) and shows cost by service and account with savings recommendations; also offers a browser-based billing CSV savings estimator and a CloudFormation cost estimator. For platform and FinOps teams.
- [Watchtower](https://watchtower.cerebrixos.com) `vendor` - Scans Azure, AWS and Google Cloud accounts for cost, security and drift findings, with an MCP server at `https://watchtower.cerebrixos.com/mcp`; for platform and FinOps teams.
- [Cavelight for AWS](https://cavelight.larsdev.com) `vendor` - Read-only AWS cost analysis by an AI agent (Claude on Amazon Bedrock) running on a deterministic rules engine: builds a cost ledger reconciled to the bill, ranks findings by risk and effort, and writes a remediation plan with CLI steps. Free scan, then paid documents billed through AWS Marketplace. For AWS account owners and platform teams.
- [MrigankJaiswal-hub/finops-Agent](https://github.com/MrigankJaiswal-hub/finops-Agent) - Open-source FinOps agent on AWS Bedrock with analyze, recommend, and execute steps.
- [danjamk/slack-aws-cost-guardian](https://github.com/danjamk/slack-aws-cost-guardian) - AI-driven AWS cost monitoring and anomaly alerts in Slack.
- [Caprock Teams](https://caprock.dev/teams/?ref=finops) `vendor` - Server a company runs in its own network that records what each developer's coding agents did and what they cost per pull request; for engineering and platform teams. Free for 30 days with the team.

### Assistant skills & plugins

Skills and plugins that turn an AI coding assistant into a cost operator.

- [costory-io/finops-skills (open-source set)](https://github.com/costory-io/finops-skills/tree/main/plugins/finops-skills) `vendor` - Five MIT agent skills that run on your own billing data, read-only, with no Costory account: cost allocation audit, cloud bill jump, BigQuery cost audit, LLM cost allocation and AI coding spend per developer.
- [costory-io/finops-skills](https://github.com/costory-io/finops-skills) `vendor` - Claude Code plugin that wires up the hosted [Costory MCP server](https://docs.costory.io/features/mcp) and packages nine Costory MCP skills (cost-change investigation, query, virtual dimensions, dashboards, reports, recipes, BigQuery, Scout explanation and its critique), next to the five open-source skills above.
- [Aboudjem/aws-cost-audit-skill](https://github.com/Aboudjem/aws-cost-audit-skill) - Claude skill that audits an AWS bill; evidence-first, read-only, follows AWS Well-Architected and the FinOps Foundation framework.
- [mindaugasnakrosis/azure-costs-analyzer](https://github.com/mindaugasnakrosis/azure-costs-analyzer) - Claude Code skill for a read-only Azure cost review against Microsoft and FinOps Foundation rules.
- [prajapatimehul/claude-aws-cost-saver](https://github.com/prajapatimehul/claude-aws-cost-saver) - Claude Code and Codex plugin with 160+ AWS cost checks.
- [zxkane/aws-skills](https://github.com/zxkane/aws-skills) - Claude Code plugins for AWS including cost optimization, CDK, serverless, and Bedrock AgentCore.
- [shivamsriva31093/gcp-ironclad](https://github.com/shivamsriva31093/gcp-ironclad) - Claude Code skills plus a gcp-finops MCP for GCP API-key audit and safe spend hardening.
- [unfunco/claude-aws-billing-summary](https://github.com/unfunco/claude-aws-billing-summary) - GitHub Action that posts a Claude-generated monthly AWS billing summary.
- [OptimNow/cloud-finops-skills](https://github.com/OptimNow/cloud-finops-skills) - FOCUS-aligned FinOps knowledge skill and MCP for AI coding assistants.
- [OptimNow/finops-mcp-resources](https://github.com/OptimNow/finops-mcp-resources) - Curated MCP servers and resources for cloud FinOps practitioners.
- [Cletrics/finops-agents](https://github.com/Cletrics/finops-agents) - Collection of FinOps specialist agents for assistants.
- [ccarter01011/traxagent-claude-plugin](https://github.com/ccarter01011/traxagent-claude-plugin) `vendor` - Claude Code plugin and remote MCP server (also works in ChatGPT, Cursor and VS Code) for AI spend: the Anthropic, OpenAI and Gemini APIs, Claude Code, Codex and Cursor by team, person, model and API key, with ranked cost fixes. Read-only, OAuth sign-in. For engineering and finance teams tracking LLM spend.
- [admin-aicapitalist/claude-code-vernier](https://github.com/admin-aicapitalist/claude-code-vernier) `vendor` - Claude Code plugin that forecasts a subagent's cost before it starts and asks first when the run would push the five-hour or weekly plan window past a set share, or a session past a USD cap on API keys; also a status line with plan usage and per-agent spend from local transcripts. For Claude Code users on plans or API keys.
- [77eggsdotcom/pricing-packs (skills)](https://github.com/77eggsdotcom/pricing-packs/tree/main/skills) `vendor` - MIT agent skills for Claude Code, Cursor and Codex that estimate a repo's cost economics from its manifests and author pricing packs.
- [RunMargin Pricing](https://github.com/jihwankim128/runmargin/tree/main/skills/runmargin-pricing) `vendor` - Agent skill for AI app teams that estimates LLM cost per task from token rates, retries and tool fees, then calculates a free-tier quota per account for a target margin.
- [cheaper-inference/reduce-ai-costs](https://github.com/cheaper-inference/reduce-ai-costs) `vendor` - MIT-licensed skill and CLI for developers to find OpenAI and Anthropic calls in code and compare usage exports with Cheaper Inference rates for the same models.

### Evals & benchmarks

Emerging. There is not yet a credible, neutral public benchmark for FinOps assistants. If you are building one, open a PR.

## The broader open-source FinOps ecosystem

### Kubernetes & container cost

- [opencost/opencost](https://github.com/opencost/opencost) - CNCF project and spec for Kubernetes and cloud cost monitoring. The de facto open standard for K8s cost.
- [robusta-dev/krr](https://github.com/robusta-dev/krr) - Prometheus-based Kubernetes CPU and memory recommendations.
- [gocrane/crane](https://github.com/gocrane/crane) - FinOps platform for Kubernetes cost and resource analytics.
- [gocrane/fadvisor](https://github.com/gocrane/fadvisor) - Cost exporters for Kubernetes guided by FinOps.
- [koordinator-sh/koordinator](https://github.com/koordinator-sh/koordinator) - QoS-based scheduling for higher cluster utilization.
- [aporia-ai/kubesurvival](https://github.com/aporia-ai/kubesurvival) - Finds the cheapest machine types that can run your workloads.
- [traas-stack/kapacity](https://github.com/traas-stack/kapacity) - Cloud-native capacity and utilization management.
- [realopslabs/kubeledger](https://github.com/realopslabs/kubeledger) - Per-namespace Kubernetes cost accounting with an MCP interface.
- [kaskol10/karpenter-optimizer](https://github.com/kaskol10/karpenter-optimizer) - Cost optimization for Karpenter NodePools.
- [cloudpilot-ai/karpenter-provider-gcp](https://github.com/cloudpilot-ai/karpenter-provider-gcp) - Karpenter provider for Google Cloud.
- [tanrikuluozlem/burn](https://github.com/tanrikuluozlem/burn) - Shows what is consuming your Kubernetes budget.
- [kube-ns-suspender/kube-ns-suspender](https://github.com/kube-ns-suspender/kube-ns-suspender) - Scales idle namespaces down on demand.
- [AxaFrance/dailyclean](https://github.com/AxaFrance/dailyclean) - Turns pods off outside office hours.
- [truefoundry/CruiseKube](https://github.com/truefoundry/CruiseKube) - Kubernetes resource optimization controller.

### Infrastructure as code cost

- [infracost/infracost](https://github.com/infracost/infracost) - Cloud cost estimates for Terraform in CI and pull requests. The category leader for shift-left cost.
- [cycloidio/terracost](https://github.com/cycloidio/terracost) - Terraform cost estimation library and CLI.
- [terrateamio/openinfraquote](https://github.com/terrateamio/openinfraquote) - Cost estimates from Terraform plans and state files.
- [xmpuspus/cloudwright](https://github.com/xmpuspus/cloudwright) - Estimates monthly cost by component and region from a proposed cloud architecture.
- [TheCloudTheory/arm-estimator](https://github.com/TheCloudTheory/arm-estimator) - Azure cost estimates for ARM, Bicep, and Terraform.
- [revant-io/cdk-cost-limit](https://github.com/revant-io/cdk-cost-limit) - Cost-aware, self-limiting AWS CDK constructs.
- [rshade/finfocus](https://github.com/rshade/finfocus) - FinOps CLI for Pulumi: projected and actual spend, budgets.
- [alikzao/terraform-cost-guard](https://github.com/alikzao/terraform-cost-guard) - Detects idle AWS resources using CUR, Athena, and Grafana.

### Multi-cloud platforms & scanners

- [hystax/optscale](https://github.com/hystax/optscale) - FinOps and cost optimization across AWS, Azure, GCP, Alibaba Cloud, and Kubernetes.
- [cloud-custodian/cloud-custodian](https://github.com/cloud-custodian/cloud-custodian) - Policy-as-code engine for cost, security, and governance.
- [mlabouardy/komiser](https://github.com/mlabouardy/komiser) - Cloud-agnostic resource manager for cost, usage, security, and governance.
- [openops-cloud/openops](https://github.com/openops-cloud/openops) - No-code FinOps automation platform.
- [similarweb/finala](https://github.com/similarweb/finala) - Scanner for wasteful and unused cloud resources.
- [wearedevilabs/CloudSlash](https://github.com/wearedevilabs/CloudSlash) - Local-first AWS waste detection via dependency-graph analysis.
- [kosty-cloud/kosty](https://github.com/kosty-cloud/kosty) - Scans AWS services for cost waste and security gaps.
- [cleancloud-io/cleancloud](https://github.com/cleancloud-io/cleancloud) - Read-only waste detection for AWS, Azure, and GCP.
- [galaxy-future/costpilot](https://github.com/galaxy-future/costpilot) - Multi-cloud cost management platform.
- [electrolux-oss/infrawallet](https://github.com/electrolux-oss/infrawallet) - Backstage plugin for cloud cost control.
- [ssp-data/cloud-cost-analyzer](https://github.com/ssp-data/cloud-cost-analyzer) - Open framework for multi-cloud cost visibility.
- [xudukongju/actburn](https://github.com/xudukongju/actburn) - MIT-licensed, zero-backend CLI and GitHub Action that audits GitHub Actions spend: attributes minutes to macOS/Windows runner multipliers, `actions/cache` misses, `fail-fast: false` matrix waste, and superseded AI-agent/bot PR runs. For engineering teams watching CI minute budgets.
- [HiGrp/finopsradar-lite](https://github.com/HiGrp/finopsradar-lite) `vendor` - Read-only SQL checks for Databricks teams on Azure, AWS, or GCP, run against their own system tables. Covers jobs on all-purpose clusters, auto-termination and auto-stop settings, serving endpoints, pipelines, failed runs, and untagged spend. MIT-licensed.
- [kundan121/minutelint](https://github.com/kundan121/minutelint) - MIT-licensed linter for GitHub Actions workflows that finds settings which waste CI minutes, such as missing timeouts, no concurrency cancel and duplicate push and pull_request runs. Adds timeouts and concurrency with `fix`, and estimates past run minutes with `history`. For teams watching their Actions minutes.
- [Maffiay/runnerbill-guard-action](https://github.com/Maffiay/runnerbill-guard-action) - MIT-licensed, zero-dependency Node.js 24 GitHub Action and browser YAML scanner that detects 10 GitHub Actions runner billing traps (missing timeouts, missing concurrency cancel-in-progress, 10x macOS runner waste, uncached installs) using 2026 runner rates and emits copy-paste YAML patches. For engineering teams cutting CI minute spend.
- [Maffiay/metricguard](https://github.com/Maffiay/metricguard) - MIT-licensed, zero-dependency offline static linter CLI and browser playground that catches 16 Prometheus, OpenTelemetry, Datadog, and AWS CloudWatch high-cardinality metric label traps before merge, estimates monthly series bill impact (including Prometheus `buckets + 2`), and emits copy-paste `--guardrails` YAML. For FinOps and SRE teams preventing observability bill spikes.

### AWS

- [alexcasalboni/aws-lambda-power-tuning](https://github.com/alexcasalboni/aws-lambda-power-tuning) - Step Functions state machine that finds the cost and performance sweet spot for Lambda functions, data-driven.
- [nilbuild/aws-cost-cli](https://github.com/nilbuild/aws-cost-cli) - AWS cost analysis in the terminal with a Slack summary.
- [mlevit/aws-auto-cleanup](https://github.com/mlevit/aws-auto-cleanup) - Deletes AWS resources by allowlist and time to live.
- [jcjorel/ec2-spot-converter](https://github.com/jcjorel/ec2-spot-converter) - Converts EC2 instances between On-Demand and Spot in place.
- [sqlxpert/lights-off-aws](https://github.com/sqlxpert/lights-off-aws) - Stops EC2 and RDS on a cron schedule via resource tags.
- [toricls/acos](https://github.com/toricls/acos) - Interactive CLI for AWS cost across an Organization.
- [c1982/awsdtc](https://github.com/c1982/awsdtc) - AWS data-transfer cost explorer, the cost nobody can otherwise explain.
- [jimzucker/aws-forecast](https://github.com/jimzucker/aws-forecast) - Reproduces the Cost Explorer forecast and posts it to Slack.
- [realadeel/CloudVac](https://github.com/realadeel/CloudVac) - Cleans up unused AWS resources across profiles and regions.
- [robsonbittencourt/aws-cost-miner](https://github.com/robsonbittencourt/aws-cost-miner) - Extracts useful information from the AWS billing report.
- [idvoretskyi/aws-s3-cost-explorer](https://github.com/idvoretskyi/aws-s3-cost-explorer) - Single-binary CLI for S3 storage costs and tiers.
- [turbot/steampipe-mod-aws-thrifty](https://github.com/turbot/steampipe-mod-aws-thrifty) - Checks AWS accounts for unused and under-used resources.
- [aws-solutions-library-samples/cloud-intelligence-dashboards-framework](https://github.com/aws-solutions-library-samples/cloud-intelligence-dashboards-framework) - Deploys the AWS Cloud Intelligence Dashboards.
- [sls-mentor/sls-mentor](https://github.com/sls-mentor/sls-mentor) - Audits serverless AWS apps across cost and other pillars.
- [auditaz/auditaz-cli](https://github.com/auditaz/auditaz-cli) `vendor` - Read-only AWS waste collector that runs locally with your own credentials and writes a JSON snapshot you can inspect before uploading; the rule engine and pricing run server-side at Auditaz.
- [trackit/trackit](https://github.com/trackit/trackit) - Tooling to understand and improve AWS usage.

### Azure

- [mivano/azure-cost-cli](https://github.com/mivano/azure-cost-cli) - CLI for Azure cost with daily cost, budgets, and anomaly detection; assistant-friendly output.
- [thgossler/AzSaveMoney](https://github.com/thgossler/AzSaveMoney) - Flags unused Azure resources for cleanup via tagging.
- [rowilson/azure-cost-management-pbit](https://github.com/rowilson/azure-cost-management-pbit) - Power BI template for Azure Cost Management.
- [microsoft/finops-toolkit](https://github.com/microsoft/finops-toolkit) - Microsoft tooling and FOCUS exports for Azure FinOps.
- [bgwinanature/azure-bill-check](https://github.com/bgwinanature/azure-bill-check) `vendor` - Python CLI for Azure teams to compare daily usage charges in local FOCUS exports before and after a change. Flags missing dates.

### GCP & other clouds

- [Cyclenerd/google-cloud-pricing-cost-calculator](https://github.com/Cyclenerd/google-cloud-pricing-cost-calculator) - GCP cost estimates from YAML files and a CLI.
- [Cyclenerd/poweroff-google-cloud-cap-billing](https://github.com/Cyclenerd/poweroff-google-cloud-cap-billing) - Caps GCP billing by automating shutdown.
- [doitintl/iris3](https://github.com/doitintl/iris3) - Automatic GCP resource labeling for cost allocation.
- [dennisklappe/cf-ledger](https://github.com/dennisklappe/cf-ledger) - Per-application Cloudflare cost attribution.

### Pricing data & calculators

- [vantage-sh/ec2instances.info](https://github.com/vantage-sh/ec2instances.info) - EC2 and related instance pricing comparison.
- [doitintl/gcpinstances.info](https://github.com/doitintl/gcpinstances.info) - GCP instance pricing comparison.
- [bytebase/dbcost](https://github.com/bytebase/dbcost) - Cloud database pricing comparison.
- [TUM-DIS/cloudspecs](https://github.com/TUM-DIS/cloudspecs) - Browser explorer for EC2 instances powered by DuckDB-WASM.
- [AI Spend Doctor](https://aispenddoctor.com) `vendor` - Browser check of Claude and OpenAI API usage or cost CSV exports: daily spend spikes, prompt cache and batch share, and what older Claude model spend would cost at current list prices. Runs locally, the file is not uploaded. For teams reviewing their AI API bill.
- [ishboogoo/tokentank](https://github.com/ishboogoo/tokentank) - Windows desktop widget that reads AI API spend and credit balances from Anthropic, OpenAI, xAI, OpenRouter and other providers' billing APIs, with budgets, spend-spike alerts and credit-expiry warnings; for developers paying for AI APIs.
- [Basileion/vpsledger](https://github.com/Basileion/vpsledger) - VPS true-cost calculator and open JSON dataset comparing list price plus IPv4, backups and egress across providers.
- [computecomparison.com](https://computecomparison.com/) - GPU cloud and LLM API price comparison with a free public pricing API.
- [CIOQuest LLM Cost Calculator](https://cioquest.com/llm-cost-calculator) `vendor` - Free calculator: monthly LLM API cost from requests per day, tokens, cache share and retry share, using dated provider list prices.
- [alvaroluceroo/llm-api-pricing-dataset](https://github.com/alvaroluceroo/llm-api-pricing-dataset) - LLM API prices per 1M tokens as each maker publishes them, with the source page and verification date on every row and a dated log of price changes, in JSON and CSV. For estimating and tracking LLM API spend.
- [SOMA LLM API Cost Calculator](https://somaai.earth/ai-footprint/llm-api-cost-calculator) `vendor` - Free calculator that compares models' list-price cost for a given token mix, with caching and batch discounts and CO2e shown next to cost.
- [TokenMargin.dev](https://tokenmargin.dev) `vendor` - LLM API cost simulator: per-token prices for 470+ models across 230+ inference providers, prompt-cache and agent-loop cost estimates, and a SaaS seat-margin stress test, plus a no-auth Streamable HTTP MCP server for pricing lookups. Free tools, paid audit pack.
- [ByteCosts](https://bytecosts.com) `vendor` - Free, no-login calculators and pricing index for AI workload cost: LLM token prices for 8,600+ models, cloud GPU rental rates, and self-host vs API break-even, each price linked to its source.
- [77eggsdotcom/pricing-packs](https://github.com/77eggsdotcom/pricing-packs) `vendor` - MIT-licensed declarative pricing packs for cloud, AI API, database and SaaS providers, with a Node CLI/SDK and browser calculators.
- [MeetNewAI LLM API Cost Calculator](https://meetnewai.com/models/api-cost-calculator) `vendor` - Compares 30-day API costs across models for a given input, output and cached-token mix, with a Markdown table for budget reviews.
- [Straitly LLM Price Index](https://straitly.ai/llm-inference-cost-statistics) `vendor` - Monthly snapshot of LLM API list prices across providers, with a downloadable CSV ([November 2026 report](https://straitly.ai/reports/llm-prices-2026-11)). Prices sourced from each maker's public pricing page, with the source URL and check date on every row. For teams tracking inference cost over time.
- [LLM Cost](https://llmcost.tech) - Free LLM API price calculator and comparison, no sign-up: 107 models from 12 providers, each price linked to the provider's official pricing page. Prices are also published as an open JSON dataset ([prices.json](https://llmcost.tech/prices.json), CC BY 4.0).
- [TokenCut](https://tokencut.mayleaf.dev) `vendor` - Interactive LLM API cost, prompt-caching, and tiered-routing calculator across Claude, GPT, Gemini, and DeepSeek with an open-source CLI (`mayleaf/tokencut`) and stateless remote MCP endpoint (`/api/mcp`).
- [MixAI model pricing](https://imixai.xyz/pricing) `vendor` - Lets developers compare input and output token prices for the same model across MixAI routing groups.
- [Kunavo LLM Cost Calculator](https://kunavo.com/tools/llm-cost-calculator) `vendor` - Compares provider list prices with Kunavo rates for the same GPT or Claude workload, including cache reads, cache writes and long-context tiers.
- [StartupPerks Free AI API Calculator](https://startupperks.co/tools/free-ai-api-calculator) `vendor` - Shows which free LLM API tiers cover a given number of requests and tokens, which limit stops each first, how long free credits last, and the monthly cost on 16 models. For developers choosing where to start before paying.
- [The Story Desk FinOps Calculators](https://github.com/Deepgarg1/finops-calculators) - Open-source calculation modules and ungated browser calculators ([thestorydesk.in/tools](https://thestorydesk.in/tools)) covering observability (Datadog, SigNoz, Middleware, Grafana Cloud, Logz.io, self-hosted ClickHouse), object storage egress (AWS S3, Cloudflare R2, Backblaze B2), 4-tier LLM inference and GPU break-evens (including India H100 clouds), and SaaS CAC payback, with dated source links and CSV/Markdown export. For engineering and FinOps teams modeling cloud and AI spend.
- [DropRouter LLM API cost calculator](https://droprouter.com/llm-cost-calculator) `vendor` - Estimates what one input and output token total would cost on each text model at current DropRouter rates, assuming uncached requests, with a copyable estimate link. For developers choosing a model by cost.
- [Tech Meridian Spend Analyzer](https://techmeridian.news/models/spend-analyzer) `vendor` - Compares the cost of the same token usage across models for teams reviewing OpenAI or Anthropic CSV exports. Files are processed in the browser.
- [2026-2027 LLM API & GPU Cost Calculator](https://maffiay.github.io/outbound-armor-b2b-domain-kyb-mcp/tools/llm-gpu-cost-calculator/) - Free, MIT-licensed, no-signup client-side calculator comparing monthly LLM API token bills (including prompt-cache hit rates) against self-hosted GPU instance break-even across 21 mainstream models. For engineering teams deciding between API calls and self-hosted GPUs.
- [QuotaRail AI Spend Check](https://quotarail.ai/us/ai-spend-check/) `vendor` - Browser check of OpenAI and Anthropic daily cost CSV exports: month-to-date total, month-end forecast, and days with unusual spend by provider. Files stay in the browser tab. For teams tracking monthly AI API spend.
- [Trusty AI Token Cost Calculator](https://trustycalculator.com/business/ai-token-cost-calculator) - Estimate LLM API spend with separate rates for uncached input, cache reads, cache writes and output.
- [true-compute/compute-price-index](https://github.com/true-compute/compute-price-index) - Daily CC-BY-4.0 CSV/JSON dataset and web index ([offers.ninja](https://offers.ninja/)) covering 227 VPS, cloud GPU, sandbox, and LLM API providers with renewal-adjusted TCO and prompt-cache calculators; for developers and FinOps teams comparing compute rates.
- [aquawoodx/llm-reconcile](https://github.com/aquawoodx/llm-reconcile) `vendor` - MIT-licensed, offline Python CLI that compares LLM usage logs with the provider's invoice by day and model, and lists possible causes of differences such as missing usage, duplicate rows, cached tokens and time zones. For teams checking their LLM API bills.
- [Hosting costs beyond the smallest plan](https://usebeep.dev/data/hosting-costs) `vendor` - CC BY 4.0 CSV and JSON dataset of 132 prices and rules for traffic, seats, static outbound IPs, disk, and app and database sizes on app hosting platforms and VPS providers, with the source page and date read on every row. For developers and FinOps teams comparing application hosting costs.

### GreenOps & sustainability

- [omrdev1/greenops-cli](https://github.com/omrdev1/greenops-cli) - Carbon-footprint linting for CI/CD pipelines.
- [vinayalodha/greenbot](https://github.com/vinayalodha/greenbot) - AWS cost optimization tool.
- [SOMA AI Emission Factors (SAEF)](https://doi.org/10.5281/zenodo.20443585) `vendor` - Estimated per-token energy, CO2e and water factors for AI inference by model class and cloud region, with a Python package and an MCP server, for teams adding carbon to AI cost reporting. Non-commercial data licence from v3.3.0 (up to v3.2.0 CC BY 4.0); each release becomes CC BY 4.0 six months after publication.

### Standards & foundations

- [FinOps-Open-Cost-and-Usage-Spec/FOCUS_Spec](https://github.com/FinOps-Open-Cost-and-Usage-Spec/FOCUS_Spec) - FOCUS, the open specification for billing and usage data. FOCUS 1.2+ supports non-monetary pricing units (such as tokens), the hook for AI-spend reporting.
- [finopsfoundation](https://github.com/finopsfoundation) - The FinOps Foundation framework, definitions, and KPIs. Note the distinction between "FinOps for AI" (managing AI and token spend) and "AI for FinOps" (agents doing FinOps work).
- [project-koku/koku](https://github.com/project-koku/koku) - Open cost management for hybrid cloud, from Red Hat.

### Learning & reference

- [kdeldycke/awesome-billing](https://github.com/kdeldycke/awesome-billing) - Billing and payments knowledge for cloud platforms.
- [ravsau/aws-cloud-cost-management](https://github.com/ravsau/aws-cloud-cost-management) - AWS cost optimization notes and a video playlist.
- [vantage-sh/handbook.vantage.sh](https://github.com/vantage-sh/handbook.vantage.sh) - The Cloud Cost Handbook, plain-English guides to cloud pricing.
- [ahmadalibagheri/finops-tutorial](https://github.com/ahmadalibagheri/finops-tutorial) - A FinOps tutorial series.
- [Cost per successful resolution for AI agents](https://pastagi.com/engineering/cost-per-successful-resolution-ai-agent/) - PastAGI guide to measuring AI agent cost per successful resolution, counting failed attempts, and comparing it to a human baseline.

### Related lists

- [jmfontaine/awesome-finops](https://github.com/jmfontaine/awesome-finops) - The original Awesome FinOps list.
- [Funkmyster/awesome-cloud-cost-control](https://github.com/Funkmyster/awesome-cloud-cost-control) - Tools, blogs, podcasts, and standards for cloud cost control.
- [ElementTech/awesome-cloud-cost](https://github.com/ElementTech/awesome-cloud-cost) - Tips, tricks, and hacks for saving cloud cost.
- [lcenchew/awesome-aws-cost-management](https://github.com/lcenchew/awesome-aws-cost-management) - Resources for managing AWS cost.
- [OptimNow/finops-mcp-resources](https://github.com/OptimNow/finops-mcp-resources) - A focused list of MCP servers and resources for FinOps.

## Contributing

Contributions are welcome, including from vendors and competitors, under the same rules. Read the [contribution guidelines](CONTRIBUTING.md): inclusion criteria, the `vendor` disclosure tag, and the annotation style (factual, no negative editorializing).

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](LICENSE)

To the extent possible under law, the maintainers have waived all copyright and related or neighboring rights to this work. See [LICENSE](LICENSE).
