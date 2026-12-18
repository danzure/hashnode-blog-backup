---
title: "The A-Z Weekly Wrap: 18th December 2026"
seoTitle: "Azure Weekly Wrap: 18th December 2026 Platform Updates"
seoDescription: "Review the latest official Microsoft Azure updates, covering Azure Databricks, AI model updates, Azure Local, and governance releases."
datePublished: 2026-12-18T11:54:17.169Z
cuid: cmxsxkctx000007kw9k9re107
slug: weekly-wrap-18122026
cover: https://cdn.hashnode.com/uploads/covers/6862cf4acc277a35bb68ec0f/2270932f-1114-4422-92ea-0e3f9a27202f.jpg
ogImage: https://cdn.hashnode.com/uploads/og-images/6862cf4acc277a35bb68ec0f/bc33d19c-38f4-4f76-8e9b-307d97c32132.jpg
tags: ai, microsoft, azure, databases, devops, containers, compute, platform, atozazure

---

Welcome to this week’s atozazure weekly wrap for the 18th December 2026. Below are all the key platform changes, additions and retirements for the past week.

## AI & Machine Learning

- **OpenAI GPT-6.3 Astra on Unity Gateway** *(Generally Available)*\
  **Azure Databricks** now supports OpenAI GPT-6.3 Astra on Unity Gateway via Foundation Model APIs, adding text and image inputs, function calling, reasoning, and priority pay-per-token access through ADI Services.

## Compute & Containers

- **Azure Local 2611 December 2026 Security Update** *(Generally Available)*\
  **Azure Local** 2611 (solution version `12.2611.1004.13`) is now released as the final build for calendar year 2026, incorporating OS build `26100.34034`, December out-of-band security updates (`KB5143580` / `KB5134635`), .NET 8.0.34 / 10.0.16, and PowerShell 7.6.11.

## Databases & Storage

- **OpenSharing Global Distribution** *(In Preview)*\
  **Azure Databricks** providers can now replicate shared data across regions and clouds in Beta so recipients read from local replicas, reducing cross-region and cross-cloud egress costs.
- **Pipeline Events System Table** *(Generally Available)*\
  The `system.lakeflow.pipeline_events` system table is now generally available in **Azure Databricks**, recording Lakeflow pipeline lifecycle transitions, flow progress, data quality results, and errors across all workspaces in a region while retaining records after pipeline deletion.
- **Preview a Conversion to Liquid Clustering with a Dry Run** *(Generally Available)*\
  In **Azure Databricks** Runtime 19 and above, `ALTER TABLE ... REPLACE PARTITIONED BY WITH CLUSTER BY` now supports `DRY RUN` to report how many data files a conversion rewrites without modifying the underlying table.

## Governance, Management & Developer Tools

- **Lakewatch Content Library Rule Parameters** *(Generally Available)*\
  Workspace administrators in **Azure Databricks** can now configure parameters such as table names and thresholds when installing Lakewatch Content library rules, whose underlying SQL is now read-only unless cloned as a custom rule.
- **Lakewatch Explorations** *(Generally Available)*\
  **Azure Databricks** introduced Explorations to save SQL queries alongside results and per-run revisions with permalink sharing, replacing the legacy query page ahead of its scheduled retirement on 1 January 2027.
- **Send Lakewatch Alerts to Slack** *(Generally Available)*\
  **Azure Databricks** Lakewatch can now deliver alert and system error notifications directly to Slack channels through workspace notification destinations, posting up to one message per new alert.
- **Serverless Private Git** *(Generally Available)*\
  **Azure Databricks** Serverless Private Git is now generally available (off by default for admin opt-in), connecting Git folders to private Git servers using serverless compute and private connectivity without requiring a dedicated Git proxy cluster.

## Networking & Security

- **Post-Quantum TLS Rollout** *(Generally Available)*\
  **Azure App Service** and **Azure Functions** hosted on App Service are rolling out post-quantum TLS support, strengthening transport-layer encryption against future quantum decryption threats.

That’s a wrap on this weeks Azure updates, if you found this helpful make sure to follow [blog.atozazure.com](http://blog.atozazure.com) for future updates, guides, and technical insights.