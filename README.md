# 🛡️ Awesome Cloud Identity & Access Governance (IGA)

<p align="center">
  <img src="assets/banner.svg" alt="Awesome Cloud Identity Governance Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Cloud-Identity-Governance/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Cloud-Identity-Governance?style=flat-square&logo=github&color=gold" alt="GitHub Stars" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Cloud-Identity-Governance/network/members"><img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Cloud-Identity-Governance?style=flat-square&logo=github&color=blue" alt="GitHub Forks" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Cloud-Identity-Governance/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-MIT-green.svg?style=flat-square" alt="License" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Cloud-Identity-Governance/pulls"><img src="https://img.shields.io/badge/PRs-Welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

---

## 🧭 Overview & Ecosystem Highlights

A curated collection of leading **Cloud Identity Governance & Administration (IGA)** SaaS solutions, cloud entitlement management (CIEM) systems, and open-source frameworks. This ecosystem empowers security teams, enterprise architects, and compliance officers to automate **access certifications**, enforce **segregation of duties (SoD)**, streamline **Joiner-Mover-Leaver (JML) lifecycle workflows**, and implement **least privilege / Zero Trust** across multi-cloud and enterprise applications.

* **Key Capabilities Tracked:** Identity Governance & Administration (IGA), Access Reviews & Certifications, Entitlement Management, Role-Based & Attribute-Based Access Control (RBAC/ABAC), Policy-as-Code, Just-in-Time (JIT) Access, and Workload Identity Federation.
* **Last Updated:** August 2026

---

## 📑 Table of Contents
- [☁️ SaaS / Hosted Platforms](#-saashosted-platforms)
  - [Market Overview & Structure](#-market-overview--industry-dynamics)
  - [Comparative SaaS Table](#-saas-identity-governance-platforms)
- [⚡ Open-Source GitHub Projects](#-open-source-github-projects)
- [🏗️ Architectural Frameworks for Self-Hosted IGA](#-architectural-frameworks-for-self-hosted-iga)
- [📈 Star History](#-star-history)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#️-disclaimer)

---

## ☁️ SaaS / Hosted Platforms

### 📊 Market Overview & Industry Dynamics
> **Market Size & Dynamics:** The global Identity Governance and Administration (IGA) market is valued at approximately **$9.57B – $11.04B in 2026** (projected to surpass **$25B–$30B by 2033** at a CAGR of ~13.5%), exhibiting a **moderately fragmented market concentration** where dominant enterprise titans (Microsoft, Okta, SailPoint) share substantial market volume with agile, high-growth cloud-native and authorization innovators (Saviynt, ConductorOne, Veza, StrongDM).

### 🏢 SaaS Identity Governance Platforms

| Product | Focus / Description | Starting Pricing | Free Tier / Free Trial Limits | Scale / Valuation / Revenue |
| :--- | :--- | :--- | :--- | :--- |
| **[Microsoft Entra ID Governance](https://www.microsoft.com/en-us/security/business/identity-access/microsoft-entra-id-governance)** | Native identity governance capabilities (access reviews, entitlement management, lifecycle workflows) across Microsoft 365 and Azure environments. | $7.00/user/month (requires base Entra ID P1/P2 license; guest access billed per active governance user/month) | 30-day free trial (up to 100 licenses within an active Entra tenant) | **~$3.70 Trillion Market Cap** ($331.8B annual revenue) |
| **[Okta Identity Governance](https://www.okta.com/products/identity-governance/)** | Native governance extension for Okta Workforce Identity Cloud providing access certifications, requests, and lifecycle management. | $17.00/user/month (Essentials suite with base governance; standalone OIG add-on from $4–$6/user/month with $1,500/yr minimum) | 30-day free trial for Workforce Identity Cloud with OIG capabilities enabled upon request | **~$30.0 Billion Market Cap** (~$2.99B ARR) |
| **[Saviynt Enterprise Identity Cloud](https://saviynt.com/)** | Cloud-native converged IGA, Application Access Governance (SAP, Oracle, Salesforce), and PAM platform. | ~$2.00–$4.50/user/month (enterprise contracts typically starting from ~$30,000–$50,000/year) | No perpetual free tier; 14-day to 30-day proof-of-concept trial upon request via AWS Marketplace / Sales | **~$3.0 Billion Valuation** ($700M Series B raised) |
| **[SailPoint Identity Security Cloud](https://www.sailpoint.com/)** | Enterprise IGA platform featuring entitlement modeling, AI risk scoring, access certifications, and broad connector coverage. | ~$75,000/year base entry tier (~$3–$5/identity/month on annual contracts) | No free tier; 30-day free trial limited to the SailPoint Discovery tool & POC upon sales approval | **~$1.04 Billion ARR** (Market-leading standalone IGA) |
| **[Veza](https://www.veza.com/)** | Data-centric authorization and identity platform that maps effective permissions across IdPs, data systems, and cloud infra. | ~$20,000–$30,000/year base deployment tier (volume-based pricing per data system/user) | No perpetual free tier; 14-day guided proof-of-value sandbox trial upon demo request | **~$808 Million Valuation** ($108M Series D raised) |
| **[StrongDM](https://www.strongdm.com/)** | Infrastructure access platform providing zero-trust just-in-time access, governance, and audit trails for servers, DBs, and K8s. | $50.00/user/month (flat per-user rate including all core resource integrations and auditing) | 14-day free trial with unlimited resources, full platform access, and no credit card required | **Acquired by Delinea** (Enterprise scale PAM / JIT leader) |
| **[Omada Identity Cloud](https://www.omadaidentity.com/)** | Hybrid and cloud IGA platform focused on access lifecycle, certifications, and policy-driven control. | ~$6.00/identity/month on annual agreements (standard 12-week accelerator deployment packages) | No perpetual free tier; 30-day guided POC trial available upon enterprise consultation | **~$260M–$340M Annual Revenue** (Leading European / Global IGA) |
| **[One Identity (Identity Manager)](https://www.oneidentity.com/)** | Enterprise IGA solution suited for hybrid Active Directory-heavy, complex on-premises, and cloud environments. | ~$6.00–$7.00/managed identity/month (annual enterprise contracts starting at ~$25,000/year) | No perpetual free tier; 30-day guided evaluation / virtual appliance trial upon request | **~$200M+ Estimated Revenue** (Independent enterprise provider) |
| **[Pathlock](https://pathlock.com/)** | Application access governance, segregation of duties (SoD), and continuous compliance monitoring for ERPs (SAP, Oracle). | $7,500/year starting tier (SAP Security Essentials; enterprise AAG starting ~$3,000/month) | Free tier available: Pathlock SAP Cybersecurity Free Edition (basic vulnerability scans); 30-day enterprise POC trial | **~$100M+ Estimated Revenue** (>100% YoY ARR growth) |
| **[ConductorOne](https://www.conductorone.com/)** | Modern identity governance platform oriented toward SaaS access, just-in-time permissions, and developer workflows. | ~$4,300/year starting tier (~$2.50–$5.00/managed identity/month) | No perpetual free tier; 14-day free trial with full feature access and no credit card required | **~$110M Total Funding** ($79M Series B; ~$21M+ ARR) |

---

## ⚡ Open-Source GitHub Projects

Curated open-source projects providing self-hosted IGA components, authentication backbones, policy-as-code engines, workload identity infrastructure, and access certification toolsets.

*Sorted by GitHub Star Count (Descending):*

| Project | Github_Stars | Focus & Governance Role | Primary Use Case |
| :--- | :---: | :--- | :--- |
| **[Keycloak](https://github.com/keycloak/keycloak)** | [![GitHub stars](https://img.shields.io/github/stars/keycloak/keycloak?style=social&color=white)](https://github.com/keycloak/keycloak/stargazers) | Open-source IAM server (OIDC/SAML, federation, user federation, fine-grained authorization, and RBAC). | Central Authentication & Identity Federation plane |
| **[Authentik](https://github.com/go-authentik/authentik)** | [![GitHub stars](https://img.shields.io/github/stars/go-authentik/authentik?style=social&color=white)](https://github.com/go-authentik/authentik/stargazers) | Modern open-source Identity Provider focused on flexibility, multi-tenancy, custom flows, and fine-grained access policies. | Identity Provider & Flow-driven Access Control |
| **[Zitadel](https://github.com/zitadel/zitadel)** | [![GitHub stars](https://img.shields.io/github/stars/zitadel/zitadel?style=social&color=white)](https://github.com/zitadel/zitadel/stargazers) | Cloud-native Identity management platform with turnkey multi-tenancy, RBAC, and audit trail generation. | Multi-tenant Identity Management & RBAC |
| **[Ory Kratos](https://github.com/ory/kratos)** | [![GitHub stars](https://img.shields.io/github/stars/ory/kratos?style=social&color=white)](https://github.com/ory/kratos/stargazers) | API-first identity and user management system implementing robust self-service flows, MFA, and profile lifecycle. | Headless Identity Lifecycle Management |
| **[Open Policy Agent (OPA)](https://github.com/open-policy-agent/opa)** | [![GitHub stars](https://img.shields.io/github/stars/open-policy-agent/opa?style=social&color=white)](https://github.com/open-policy-agent/opa/stargazers) | General-purpose policy engine enabling unified, context-aware policy-as-code (Rego) across microservices, Kubernetes, and CIEM. | Policy-as-Code & Entitlement Verification |
| **[Pomerium](https://github.com/pomerium/pomerium)** | [![GitHub stars](https://img.shields.io/github/stars/pomerium/pomerium?style=social&color=white)](https://github.com/pomerium/pomerium/stargazers) | Identity-aware reverse proxy and context-based access gateway enforcing continuous authorization. | Zero Trust Contextual Gateway & Reverse Proxy |
| **[Cerbos](https://github.com/cerbos/cerbos)** | [![GitHub stars](https://img.shields.io/github/stars/cerbos/cerbos?style=social&color=white)](https://github.com/cerbos/cerbos/stargazers) | Scalable, stateless authorization engine providing declarative ABAC/RBAC policies for application permissions. | Fine-Grained Application Authorization (ABAC/RBAC) |
| **[SPIFFE / SPIRE](https://github.com/spiffe/spire)** | [![GitHub stars](https://img.shields.io/github/stars/spiffe/spire?style=social&color=white)](https://github.com/spiffe/spire/stargazers) | Production-ready implementation of the SPIFFE APIs that establishes cryptographic workload identity in distributed systems. | Non-Human & Workload Identity Governance |
| **[FreeIPA](https://github.com/freeipa/freeipa)** | [![GitHub stars](https://img.shields.io/github/stars/freeipa/freeipa?style=social&color=white)](https://github.com/freeipa/freeipa/stargazers) | Integrated security information management solution combining Linux (Fedora/RHEL), 389 Directory Server, MIT Kerberos, and NTP. | Centralized Linux/Unix Domain & Policy Management |
| **[Evolveum MidPoint](https://github.com/Evolveum/midpoint)** | [![GitHub stars](https://img.shields.io/github/stars/Evolveum/midpoint?style=social&color=white)](https://github.com/Evolveum/midpoint/stargazers) | Comprehensive, dedicated open-source Identity Governance and Administration (IGA) platform — full provisioning, certifications, roles, and SoD. | Full-Featured Open-Source Enterprise IGA Core |
| **[OpenIAM](https://github.com/openiam)** | [![GitHub stars](https://img.shields.io/github/stars/openiam?style=social&color=white)](https://github.com/openiam/stargazers) | Enterprise-grade open-core identity and access management with automated provisioning, access review campaigns, and workflow engines. | Open-Core Automated Provisioning & Governance |

---

## 🏗️ Architectural Frameworks for Self-Hosted IGA

For teams designing a custom, self-hosted, or hybrid identity governance plane:

```
                  ┌─────────────────────────────────────────┐
                  │    Self-Hosted IGA Core Engine          │
                  │         (Evolveum MidPoint)             │
                  └──────────────────┬──────────────────────┘
                                     │
         ┌───────────────────────────┼───────────────────────────┐
         ▼                           ▼                           ▼
┌──────────────────┐       ┌──────────────────┐        ┌──────────────────┐
│ Identity Source  │       │ Policy Decision  │        │ Workload Auth    │
│ Keycloak /       │       │ OPA / Cerbos     │        │ SPIFFE / SPIRE   │
│ Authentik        │       │ (ABAC/SoD/RBAC)  │        │ (mTLS / Machine) │
└──────────────────┘       └──────────────────┘        └──────────────────┘
```

1. **IGA & Lifecycle Core:** Deploy **Evolveum MidPoint** for identity provisioning, organizational hierarchy, segregation of duties (SoD) policies, and access certification campaigns.
2. **Authentication Plane:** Integrate **Keycloak**, **Authentik**, or **Zitadel** as the single source of truth for SSO, MFA, and user authentication.
3. **Decoupled Authorization:** Enforce runtime entitlement decisions via **OPA** or **Cerbos** using policy-as-code versioned directly in Git.
4. **Machine & Workload Identity:** Manage non-human, container, and service accounts using **SPIFFE/SPIRE** coupled with a secrets engine (e.g., OpenBao or HashiCorp Vault).

---

## 📈 Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Cloud-Identity-Governance&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Cloud-Identity-Governance&type=date&legend=top-left)

---

## 🤝 How to Contribute

Contributions are highly appreciated! To maintain high community standards:
1. Fork the repository.
2. Add or update entries with factual information, official links, pricing details, and star badges.
3. Follow the established formatting conventions (tables, links, emojis).
4. Submit a Pull Request with a clear description of changes.

---

## ⚠️ Disclaimer

- This repository is a community-curated directory intended for educational, architectural, and evaluation purposes.
- Identity governance platforms control mission-critical access permissions and data privacy. Ensure proper hardening, change control procedures, break-glass accounts, and audit logging are implemented in all deployments.
- Mention of products does not constitute a formal commercial endorsement.

---

<p align="center">
  <b>Made with ❤️ for identity architects, security engineers, and compliance teams enforcing least privilege.</b>
</p>
