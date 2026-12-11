---
title: "The A-Z Weekly Wrap: 11th December 2026"
seoTitle: "Explore the latest Azure platform changes for 11th Dec 2026"
datePublished: 2026-12-11T12:43:54.440Z
cuid: cmxiz97g7000008l9ajop1pe8
slug: weekly-wrap-11122026
cover: https://cdn.hashnode.com/uploads/covers/6862cf4acc277a35bb68ec0f/31a45304-82c1-4822-91f3-463fee291abf.jpg
tags: microsoft, azure, devops, containers, compute, platform, atozazure

---

Welcome to this week’s atozazure weekly wrap for the 11th December 2026. Below are all the key platform changes, additions and retirements for the past week.

## Compute & Containers

- **.NET Framework Security Updates on Azure App Service for Windows** *(Generally Available)*\
  Microsoft released .NET Framework security updates on 8 December 2026 to address critical remote code execution risks affecting [ASP.NET](http://ASP.NET) applications that use runtime compilation. Platform patching is rolling out across **Azure App Service** for Windows, while customers using App Service Environments or custom Windows containers should apply updates and rebuild images promptly.
- **React2Shell Security Update for Azure Static Web Apps** *(Generally Available)*\
  Published on 10 December 2026, guidance for CVE-2025-55182 (React2Shell) addresses remote code execution vulnerabilities affecting React Server Components and Next.js App Router applications. Because application dependencies are customer-managed, teams running **Azure Static Web Apps** must upgrade affected packages, redeploy, and rotate secrets.

## Governance, Management & Developer Tools

- **Azure Monitor Pipeline Configuration and Documentation Updates** *(In Preview)*\
  Updated documentation for **Azure Monitor** pipeline covers certificate management, TLS and mutual TLS ingestion, pod placement controls, and a corrected Traefik custom resource definition command for Kubernetes gateways. These updates help operators standardise telemetry collection and deployment resilience across **Azure Arc**\-enabled Kubernetes and Linux environments.

## Networking & Security

- **Addressing CVE-2026-105519: Upgrade Guidance and Azure WAF Mitigations** *(Generally Available)*\
  Published on 10 December 2026, Microsoft issued out-of-band remediation and web application firewall guidance for CVE-2026-105519, an actively exploited path-equivalence vulnerability in Internet Information Services (IIS). Customers should apply the Windows and .NET Framework patches and deploy custom rules on **Azure Application Gateway** or **Azure Front Door** as an interim layer.
- **Azure API Management CVE-2026-139934 Remediation and Secret Rotation** *(Generally Available)*\
  Following Microsoft's platform fix and CISA Known Exploited Vulnerabilities (KEV) listing on 4 December 2026, security advisories highlight required secret rotation for impacted Classic tiers of **Azure API Management**. The flaw allowed unauthenticated network attackers to perform administrative and secrets-management operations, requiring rotation of any stored or referenced secrets and **Azure Key Vault** credentials.

That’s a wrap on this weeks Azure updates, if you found this helpful make sure to follow [blog.atozazure.com](http://blog.atozazure.com) for future updates, guides, and technical insights.