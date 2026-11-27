---
title: "The A-Z Weekly Wrap: 27th November, 2026"
seoTitle: "The A-Z Weekly Wrap: Azure Updates 27th Nov 2026"
seoDescription: "Azure updates for 27th Nov 2026: Microsoft Foundry agent governance & insights, Java 8–17 retirement dates, Ultra disk zonal DR, and ECMP routing."
datePublished: 2026-11-27T11:00:00.000Z
cuid: cmwyver9z000008lbdt3ncb8d
slug: weekly-wrap-27112026
cover: https://cdn.hashnode.com/uploads/covers/6862cf4acc277a35bb68ec0f/39dfc6d1-9158-4f48-aca8-c6f1fe2c3c5b.jpg
ogImage: https://cdn.hashnode.com/uploads/og-images/6862cf4acc277a35bb68ec0f/637da7c6-6c2c-4b14-ae33-1c1e0f87d171.jpg
tags: ai, microsoft, azure, cloud-computing, azure-networking, ai-agents

---

Welcome to this week’s atozazure weekly wrap for the 27th November 2026. Below are all the key platform changes, additions and retirements for the past week.

## AI & Machine Learning

- **Agent insights in Microsoft Foundry** *(Generally Available)* Analyzes agent traces to surface recurring execution patterns and group related failure modes so teams can investigate root causes and validate candidate fixes with agent optimizer before promoting updated versions in **Microsoft Foundry**.
- **Central governance of hosted-agent outbound domains in Foundry Agent Service** *(In Preview)* Enables administrators to use Azure Policy to audit and enforce compliant egress policies across subscriptions, resource groups, and management groups before hosted agent versions are published and run in **Microsoft Foundry Agent Service**.
- **Cost controls for model and agent spending in Microsoft Foundry** *(In Preview)* Sets real-time dollar or token budgets with daily, weekly, or monthly resets at the resource or project level to emit Azure Event Grid alerts or block requests when thresholds are breached in **Microsoft Foundry**.
- **Files knowledge source for Foundry IQ** *(Generally Available)* Allows direct file uploads to a managed knowledge source for indexing and retrieval without provisioning a separate storage account or scheduled indexer in **Foundry IQ**.
- **Govern MCP tools with your own gateway in Microsoft Foundry Agent Service** *(In Preview)* Routes Model Context Protocol (MCP) tool traffic through organization-managed AI Gateway or Azure API Management endpoints so platform teams can apply centralized routing, authentication, and policy controls in **Microsoft Foundry Agent Service**.
- **Native A2A passthrough for hosted agents in Foundry Agent Service** *(In Preview)* Forwards incoming Agent2Agent (A2A) v1.0 JSON-RPC requests directly to hosted agent containers without protocol translation while **Microsoft Foundry Agent Service** manages endpoint routing, authentication, and compute.
- **Optimize agents from insights in Foundry Agent Service** *(In Preview)* Connects trace-derived insights to agent optimization workflows so teams can test candidate improvements and evaluate outcomes against isolated or read-only resources before promoting a new version in **Microsoft Foundry Agent Service**.
- **Use Azure Storage permissions in Azure AI Search and Foundry IQ** *(Generally Available)* Applies supported Azure Storage access controls to filter search and retrieval results according to each user's permissions, reducing custom security-filter maintenance across **Azure AI Search** and **Foundry IQ**.

## Compute & Containers

- **Support for Java 8, 11 and 17 in Azure Functions ends on September 1, 2027** *(Retiring)* Retires managed runtime support for Java 8, 11, and 17 on 1 September 2027, requiring teams running **Azure Functions** to migrate workloads to supported Java runtimes such as Java 21 or Java 25 ahead of the deadline.

## Databases & Storage

- **Azure Site Recovery support for zonal disaster recovery for Ultra disks** *(Generally Available)* Adds zone-to-zone disaster recovery protection for Azure Ultra disks so mission-critical virtual machine workloads can fail over across availability zones via **Azure Site Recovery**.

## Governance, Management & Developer Tools

- **Azure Developer CLI extension for Azure Document Intelligence and Content Understanding in Foundry Tools** *(In Preview)* Adds `azd ai cu` commands to run document analysis—including prebuilt layout extraction without requiring language or embedding model deployments—and export results as Markdown or JSON directly from the **Azure Developer CLI**.

## Networking & Security

- **ECMP Nexthop** *(In Preview)* Adds equal-cost multipath routing support in Azure route tables with `VirtualApplianceEcmp` next hops across 2 to 64 virtual appliance IP addresses in **Azure Virtual Network**.

That’s a wrap on this weeks Azure updates, if you found this helpful make sure to follow [blog.atozazure.com](http://blog.atozazure.com) for future updates, guides, and technical insights.