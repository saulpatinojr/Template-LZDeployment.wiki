<!-- Getting Started Guide -->

# Getting Started with Azure Landing Zone Deployment

Welcome! This guide walks you through everything you need to know before starting your Azure Landing Zone deployment.

---

## 📌 What You Need to Know First

### Prerequisites
Before beginning Phase 1, ensure you have:

- ✅ **Azure Account** — At least 6 subscriptions available (or enough quota for auto-provisioning)
- ✅ **GitHub Account** — With permissions to create/manage repositories
- ✅ **GitHub Enterprise Cloud** (recommended) — For advanced OIDC federation features
- ✅ **Entra ID (Azure AD)** — Admin access to create security groups and service principals
- ✅ **Local Tools** — az CLI, gh CLI, git, Terraform 1.6+ (all installable via scripts)
- ✅ **Owner/Contributor Access** — In your primary subscription for bootstrapping

### Estimated Timeline
- **Phase 0 (Planning):** ✅ COMPLETE — 4 hours
- **Phase 1 (Prerequisites):** 🟡 READY — 11 hours (Mon-Fri)
- **Phase 2 (Bootstrap):** ⚪ QUEUED — 2 weeks
- **Phase 3 (Deployment):** ⚪ QUEUED — 2-4 weeks
- **Total:** ~5-6 weeks to production-ready ALZ

### Estimated Costs
- **Baseline ALZ:** ~$4,100/month (hub, management, minimal workloads)
- **Optional modules:** +$300-3,000/month (Defender, Sentinel, CMK)
- **Terraform Cloud:** Free tier included (25 users)

---

## 🎯 The 4-Phase Model Explained

### Phase 0: Planning ✅ COMPLETE
**What:** Decisions on naming, tagging, structure  
**Who:** Architecture & decision-makers  
**Duration:** 1 week  
**Status:** ✅ Done — standards documented, ready to execute

### Phase 1: Prerequisites 🟡 READY (Starts July 1, 2026)
**What:** Create subscriptions, RBAC groups, service principals, OIDC federation  
**Who:** Platform admin + Azure admin  
**Duration:** 1 week (11 hours hands-on)  
**Blocking:** Must complete before Phase 2  
**[Start Phase 1 →](Phase-1-Prerequisites)**

### Phase 2: Bootstrap ⚪ QUEUED (After Phase 1)
**What:** GitHub repo setup, CI/CD pipelines, Terraform backend  
**Who:** Platform team + DevOps  
**Duration:** 1-2 weeks  
**Blocking:** Requires Phase 1 completion

### Phase 3: Run ⚪ QUEUED (After Phase 2)
**What:** Deploy actual platform resources via Terraform  
**Who:** Platform team + workload teams  
**Duration:** 2+ weeks  
**Output:** Production-ready hub, management plane, workload subscriptions

---

## 🚀 Quick Links by Role

### 👨‍💼 Project Managers / Decision-Makers
1. **Understand the big picture:** [Phase Roadmap](Phase-Roadmap)
2. **Review costs:** [Subscriptions Layout](Subscriptions-Layout) (cost estimates)
3. **Track progress:** [Session Progress](Session-Progress)

### 🔐 Security / Compliance Teams
1. **Review RBAC model:** [RBAC & Access Control](RBAC-Access-Control)
2. **Understand zero-password auth:** [OIDC Best Practices](OIDC-Best-Practices)
3. **Review security layers:** [Architecture - Security Layers](Architecture)
4. **GitHub hardening:** [GitHub Security](GitHub-Security)

### 👨‍💻 Platform / DevOps Teams
1. **Learn the deployment model:** [Phase Roadmap](Phase-Roadmap)
2. **Review standards:** [Naming Convention](Naming-Convention) + [Tagging Strategy](Tagging-Strategy)
3. **Phase 1 day-by-day:** [Phase 1 Prerequisites](Phase-1-Prerequisites)
4. **Terraform workflow:** [Deployment Guide](Deployment-Guide)

### 🏃 Ready to Execute Phase 1?
1. **Read:** [Phase 1 Prerequisites](Phase-1-Prerequisites) (10 min)
2. **Understand tasks:** Each of the 4 Phase 1 tasks linked from that page
3. **Start:** Follow the day-by-day guide

---

## 📚 Key Concepts

### Hub-Spoke Network
The ALZ uses a **hub-spoke topology:**
- **Hub:** Central platform subscription with firewall, logging, VPN
- **Spokes:** Workload subscriptions connected to hub for traffic routing
- **Benefit:** Centralized security, scalable to 100+ workloads

**Read more:** [Architecture Overview](Architecture)

### Management Groups
Azure's hierarchical governance layer:
- **Root:** Cloud Adoption Framework hierarchy
- **Platform:** Management, connectivity, identity resources
- **Workload:** Application teams' resources
- **Sandbox:** Non-production, auto-cleanup after 30 days

**Read more:** [Subscriptions Layout](Subscriptions-Layout)

### Service Principals & OIDC
**The zero-password way to deploy:**
- GitHub Actions authenticate to Azure using OpenID Connect (OIDC)
- No secrets stored in GitHub
- Credentials are temporary, short-lived tokens
- Scoped to specific GitHub branches/environments

**Read more:** [OIDC Best Practices](OIDC-Best-Practices)

### Resource Naming & Tagging
**Every resource is named & tagged for:**
- Automation (Terraform patterns)
- Cost allocation (chargeback)
- Compliance (audit trails)
- Operations (resource discovery)

**Read more:** [Naming Convention](Naming-Convention) | [Tagging Strategy](Tagging-Strategy)

---

## ❓ Frequently Asked Questions

**Q: Can we skip Phase 0?**  
A: No. Phase 0 decisions (naming, tagging, structure) are prerequisites for Phases 1-3.

**Q: How long does Phase 1 actually take?**  
A: 11 hours of hands-on work across Mon-Fri. You can spread it over a week or compress to 2 days if needed.

**Q: Can we run Phases in parallel?**  
A: No. Each phase blocks the next:
- Phase 1 → Phase 2 (GitHub/Terraform setup required)
- Phase 2 → Phase 3 (backend + CI/CD required)

**Q: What if we mess up?**  
A: All changes are in Terraform state. We can rollback, destroy, and redeploy. See [Rollback Procedures](Rollback-Procedures).

**Q: Is this Azure Verified Modules (AVM) compliant?**  
A: Yes! All Terraform follows AVM standards for TFNFR4 (naming), best practices, and testability.

---

## 📞 Need Help?

- **Confused about the phases?** → [Phase Roadmap](Phase-Roadmap)
- **Want to start Phase 1 NOW?** → [Phase 1 Prerequisites](Phase-1-Prerequisites)
- **Something broke?** → [Incident Triage](Incident-Triage)
- **Looking for a specific standard?** → Use search or [Documentation Index](Documentation-Index)

---

**Next Step:** [Phase Roadmap](Phase-Roadmap) or jump straight to [Phase 1 Prerequisites](Phase-1-Prerequisites)

**Last Updated:** 2026-06-30
