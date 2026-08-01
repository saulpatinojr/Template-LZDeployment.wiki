# Azure Landing Zone Deployment

Welcome to the **HCW Azure Landing Zone (ALZ)** deployment wiki. This comprehensive guide covers the complete deployment of a production-ready Azure landing zone following Microsoft Cloud Adoption Framework (CAF) best practices.

## 🚀 Quick Start

**New to this project?** Start here:
1. **[Getting Started](Getting-Started)** — Overview and prerequisites
2. **[Phase Roadmap](Phase-Roadmap)** — Understand the 4-phase deployment model
3. **[Phase 1: Prerequisites](Phase-1-Prerequisites)** — Begin your deployment journey

---

## 📋 What is an Azure Landing Zone?

An Azure Landing Zone is a **preconfigured Azure environment** that follows enterprise-scale best practices. It provides:

- ✅ **Secure foundation** — Hub-spoke network with perimeter security
- ✅ **RBAC & governance** — Least-privilege access with Entra ID integration
- ✅ **Compliance ready** — Tagging, cost allocation, audit logging
- ✅ **Scalable architecture** — Support for multiple workloads and subscriptions
- ✅ **Infrastructure-as-Code** — Terraform-based, version-controlled deployment

---

## 🎯 The 4-Phase Deployment Model

| Phase | Name | Focus | Duration |
|-------|------|-------|----------|
| **Phase 0** | Planning | Decisions, standards, naming/tagging | Week 1 |
| **Phase 1** | Prerequisites | Subscriptions, RBAC, service principals, OIDC | Week 1-2 |
| **Phase 2** | Bootstrap | GitHub setup, CI/CD, Terraform backend | Week 2-3 |
| **Phase 3** | Run | Deploy platform components via Terraform | Week 3+ |

---

## 📦 Repository Documentation (migrated 2026-08-01)

The repository's `docs/` tree and session handoff material now live here. The
repo keeps only `README.md`, `CHANGELOG.md`, `TODO.md`, `CLAUDE.md`,
`USER-CHECKLIST.md`, and `docs/CROSS-DOMAIN-CONTRACTS.md` (the last two are
mirrored below; the repo copies are canonical).

### Build docs
- **[Build-README](Build-README)** — index of the build documentation set
- **[Build-Verification-Report](Build-Verification-Report)** — verification and next steps
- **[Build-Critical-Path](Build-Critical-Path)** — build critical path and timeline
- **[Build-Standards-Reference](Build-Standards-Reference)** — build standards reference
- **[Deployment-Flow](Deployment-Flow)** — deployment flow architecture

### Landing Zone Factory
- **[Factory-Design](Factory-Design)** — factory architecture and the 41-entry risk register (risk IDs like AR3/BR2/GH1 cited in code comments are defined here)
- **[Factory-Stage-7-Readiness](Factory-Stage-7-Readiness)** — workflow corpus
- **[Factory-Stage-8-Readiness](Factory-Stage-8-Readiness)** — generated documentation corpus
- **[Factory-Stage-9-Readiness](Factory-Stage-9-Readiness)** — bootstrap broker
- **[Factory-Stage-10-Readiness](Factory-Stage-10-Readiness)** — scaffold builder
- **[Factory-Stage-11-Readiness](Factory-Stage-11-Readiness)** — brownfield import generation
- **[Factory-Stage-12-Readiness](Factory-Stage-12-Readiness)** — Factory CI
- **[Factory-Stage-13-Readiness](Factory-Stage-13-Readiness)** — HCW dogfood instance
- **[Factory-Stage-14-Readiness](Factory-Stage-14-Readiness)** — release evidence attestation

### Webapp / static config generator
- **[Webapp-Plan](Webapp-Plan)** — static configuration generator build plan
- **[Quick-Start](Quick-Start)** — quick start for the static `.tfvars` generator
- **[Static-Generator-Design](Static-Generator-Design)** — generator design
- **[Static-Generator-Implementation](Static-Generator-Implementation)** — implementation guide
- **[Testing-Static-Generator](Testing-Static-Generator)** — testing guide
- **[Form-Migration-Guide](Form-Migration-Guide)** — current → official ALZ form migration
- **[Phase-1-Prep-Stage-Inventory](Phase-1-Prep-Stage-Inventory)** — ALZ configuration inventory (generator research)
- **[Phase-2-Build-Plan](Phase-2-Build-Plan)** — static generator rebuild plan
- **[Expanded-Scope](Expanded-Scope)** — full configuration generator scope
- **[Fix-Login-Error](Fix-Login-Error)** — login error fix note

### Operations (mirrors — repo copies are canonical)
- **[User-Checklist](User-Checklist)** — operator authentication, publication, and verification activities (canonical: repo root `USER-CHECKLIST.md`)
- **[Cross-Domain-Contracts](Cross-Domain-Contracts)** — load-bearing cross-file contracts (canonical: repo `docs/CROSS-DOMAIN-CONTRACTS.md`)

---

## 📚 Documentation Structure

### Planning & Architecture
- **[Phase Roadmap](Phase-Roadmap)** — Complete 4-phase overview with timelines
- **[Architecture](Architecture)** — Hub-spoke topology, security layers, scaling
- **[Subscriptions Layout](Subscriptions-Layout)** — 6-subscription design, management groups, RBAC matrix

### Standards & Best Practices
- **[Naming Convention](Naming-Convention)** — Resource naming patterns (80+ types)
- **[Tagging Strategy](Tagging-Strategy)** — 6 mandatory + 20 optional tags
- **[RBAC & Access Control](RBAC-Access-Control)** — 7 Entra groups, least-privilege roles

### Phase Execution
- **[Phase 1: Prerequisites](Phase-1-Prerequisites)** — Day-by-day execution guide (11 hours)
- **[Phase 2: Bootstrap](Phase-2-Bootstrap)** — 2-week deployment timeline
- **[Deployment Guide](Deployment-Guide)** — Terraform workflow, 6 layers, rollback procedures

### Bootstrap & Setup
- **[GitHub Integration](GitHub-Integration)** — OIDC federation, secrets, environments
- **[OIDC Best Practices](OIDC-Best-Practices)** — Zero-password authentication patterns

### Operations & Day-2
- **[Daily Operations](Daily-Operations)** — Operational checklists and procedures
- **[Incident Triage](Incident-Triage)** — Incident response playbook
- **[Change Management](Change-Management)** — Change approval and deployment process
- **[Compliance & Security](Compliance-Security)** — Security audit, GitHub hardening
- **[Sandbox Lifecycle](Sandbox-Lifecycle)** — Cleanup and resource management

### Completion & Status
- **[Phase 0 Completion](Phase-0-Completion)** — Sign-off checklist
- **[Phases 0-2 Summary](Phases-0-2-Summary)** — Progress overview
- **[Session Progress](Session-Progress)** — Detailed progress tracking

---

## ✅ Current Status

- ✅ **Phase 0** — COMPLETE (Planning & standards finalized)
- 🟡 **Phase 1** — READY TO START (Prerequisites ready for 2026-07-01)
- ⚪ **Phase 2** — BLOCKED (Awaiting Phase 1 completion)
- ⚪ **Phase 3** — BLOCKED (Awaiting Phase 2 completion)

---

## 🔗 Key Resources

- **Repository:** [HCW-Plan_LZDeployment](https://github.com/saulpatinojr/HCW-Plan_LZDeployment)
- **Microsoft CAF:** [Cloud Adoption Framework - Landing Zones](https://learn.microsoft.com/azure/cloud-adoption-framework/ready/landing-zone/)
- **Azure Verified Modules:** [AVM Terraform Requirements](https://azure.github.io/Azure-Verified-Modules/indexes/terraform/)
- **Azure Landing Zone Documentation:** [ALZ Documentation](https://azure.github.io/Azure-Landing-Zones/)
---

## 💡 Need Help?

- **Just starting?** → [Getting Started](Getting-Started)
- **Understanding the plan?** → [Phase Roadmap](Phase-Roadmap)
- **Ready to execute Phase 1?** → [Phase 1 Prerequisites](Phase-1-Prerequisites)
- **Troubleshooting?** → [Incident Triage](Incident-Triage)
- **Looking for standards?** → [Standards & Best Practices](#standards--best-practices)

---

**Last Updated:** 2026-08-01 (repository `docs/` migrated to this wiki)  
**Maintained by:** ALZ Deployment Team
