# Awesome-Cloud-Identity-Governance

## Top Cloud Identity Governance Platforms Ecosystem
**Curated List of SaaS Products & Open-Source GitHub Projects**
*Focused on Identity Governance & Administration (IGA), Access Reviews, Entitlement Management, Joiner-Mover-Leaver, SoD & Cloud Identity Security*
**Last updated: August 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Cloud Identity Governance**. These systems help organizations discover, certify, provision, and revoke access across applications and infrastructure — enforcing least privilege, segregation of duties, and audit-ready access reviews.

**Examples** include Microsoft Entra ID Governance, SailPoint, Saviynt, Omada, ConductorOne, Veza, Pathlock, StrongDM, Okta Identity Governance, and One Identity (the category leaders).

**Open-source emphasis**: Full enterprise IGA is largely commercial, but solid open foundations exist. **MidPoint**, **Keycloak** (with emerging IGA extensions), **OpenIAM**, and policy-as-code tools provide self-hosted identity governance building blocks. This section is expanded with these tools.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-products)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

| Product | Focus / Description | Starting Pricing | Free Tier / Free Trial Limits |
| :--- | :--- | :--- | :--- |
| **[Microsoft Entra ID Governance](https://www.microsoft.com/en-us/security/business/identity-access/microsoft-entra-id-governance)** | Native identity governance capabilities (access reviews, entitlement management, lifecycle workflows) for Microsoft Entra environments. | $7.00/user/month (requires base Entra ID P1/P2 license; guest access billed per active governance user/month) | 30-day free trial (up to 100 licenses within an active Entra tenant) |
| **[SailPoint Identity Security Cloud](https://www.sailpoint.com/)** | Enterprise IGA platform featuring entitlement modeling, AI risk scoring, access certifications, and broad connector coverage. | ~$75,000/year base entry tier (~$3–$5/identity/month on annual contracts) | No free tier; 30-day free trial limited to the SailPoint Discovery tool & POC upon sales approval |
| **[Saviynt Enterprise Identity Cloud](https://saviynt.com/)** | Cloud-native IGA platform strong in ERP governance (SAP, Oracle), converged IGA + PAM, and compliance reporting. | ~$2.00–$4.50/user/month (enterprise contracts typically starting from ~$30,000–$50,000/year) | No perpetual free tier; 14-day to 30-day proof-of-concept trial upon request via AWS Marketplace / Sales |
| **[Omada Identity Cloud](https://www.omadaidentity.com/)** | Hybrid and cloud IGA platform focused on access lifecycle, certifications, and policy-driven control. | ~$6.00/identity/month on annual agreements (standard 12-week accelerator deployment packages) | No perpetual free tier; 30-day guided POC trial available upon enterprise consultation |
| **[ConductorOne](https://www.conductorone.com/)** | Modern identity governance platform oriented toward SaaS access, just-in-time permissions, and developer workflows. | ~$4,300/year starting tier (~$2.50–$5.00/managed identity/month) | No perpetual free tier; 14-day free trial with full feature access and no credit card required |
| **[Veza](https://www.veza.com/)** | Data-centric authorization and identity platform that maps effective permissions across identity providers, data systems, and cloud apps. | ~$20,000–$30,000/year base deployment tier (volume-based pricing per data system/user) | No perpetual free tier; 14-day guided proof-of-value sandbox trial upon demo request |
| **[Pathlock](https://pathlock.com/)** | Application access governance, segregation of duties (SoD), and continuous compliance monitoring for ERPs (SAP, Oracle). | $7,500/year starting tier (SAP Security Essentials; enterprise AAG starting ~$3,000/month) | Free tier available: Pathlock SAP Cybersecurity Free Edition (limited to basic vulnerability & config scans); 30-day enterprise POC trial |
| **[StrongDM](https://www.strongdm.com/)** | Infrastructure access platform providing zero-trust just-in-time access, governance, and audit trails for servers, DBs, and K8s. | $50.00/user/month (flat per-user rate including all core resource integrations and auditing) | 14-day free trial with unlimited resources, full platform access, and no credit card required |
| **[Okta Identity Governance](https://www.okta.com/products/identity-governance/)** | Native governance extension for Okta Workforce Identity Cloud providing access certifications, requests, and lifecycle management. | $17.00/user/month (Essentials suite with base governance; standalone OIG add-on from $4–$6/user/month with $1,500/yr minimum) | 30-day free trial for Workforce Identity Cloud with OIG capabilities enabled upon request |
| **[One Identity (Identity Manager)](https://www.oneidentity.com/)** | Enterprise IGA solution suited for hybrid Active Directory-heavy, complex on-premises, and cloud environments. | ~$6.00–$7.00/managed identity/month (annual enterprise contracts starting at ~$25,000/year) | No perpetual free tier; 30-day guided evaluation / virtual appliance trial upon request |

## Open-Source GitHub Projects
- **[MidPoint](https://github.com/Evolveum/midpoint)**  
  Comprehensive open-source Identity Governance and Administration (IGA) platform — provisioning, access certification, organizational structure, roles, auditing, and compliance.

- **[Keycloak](https://github.com/keycloak/keycloak)**  
  Leading open-source IAM server (OIDC/SAML, federation, fine-grained authorization). Community and PoC extensions add draft/approval workflows and basic IGA controls.

- **[Keycloak-IGA and governance forks](https://github.com/)**  
  Experimental and community projects that layer approval workflows, quorum, and auditability onto Keycloak for high-stakes identity changes.

- **[OpenIAM](https://www.openiam.com/)**  
  Open-source / open-core identity and access management with provisioning, RBAC, and certification-oriented features.

- **[OPA (Open Policy Agent) & Cerbos](https://www.openpolicyagent.org/)**  
  Policy-as-code engines used to enforce authorization and governance decisions as code across applications and infrastructure.

- **[Authentik, Zitadel, and modern open IdPs](https://github.com/)**  
  Self-hosted identity providers that can serve as the source of truth for smaller governance programs.

- **[SPIFFE/SPIRE](https://spiffe.io/)**  
  Open standards and tooling for workload identity — foundational for governing non-human and service identities in cloud-native environments.

- **[FreeIPA / 389 Directory Server](https://www.freeipa.org/)**  
  Open identity management for Linux/Unix environments including central authentication, policy, and host-based access control.

- **[Access review and certification open scripts](https://github.com/)**  
  Community tooling that exports entitlements from IdPs and apps into review campaigns (spreadsheet or lightweight workflow based).

- **[SCIM and provisioning open connectors](https://github.com/)**  
  Open SCIM servers and connectors that enable lifecycle automation between HR systems, IdPs, and applications.

### Additional Strong Open-Source Options
- Running MidPoint as a full self-hosted IGA core with connectors to AD, LDAP, and major SaaS apps.
- Combining Keycloak (or Authentik) with OPA/Cerbos for governed authorization decisions.
- Using open BI tools on identity data exports for access certification campaigns.
- Policy-as-code (Rego/YAML) for SoD and least-privilege rules versioned in Git.
- Workload identity (SPIFFE) plus secrets managers (OpenBao/Vault) for non-human identity governance.

**Frameworks for building custom systems**: Deploy **MidPoint** for provisioning, roles, and access certifications; use **Keycloak** (or another open IdP) as the authentication plane; enforce fine-grained decisions with **OPA/Cerbos**; and manage service identities with **SPIFFE/SPIRE**. This stack provides meaningful open IGA for mid-size and technically strong organizations. Large, complex, multi-ERP enterprises with heavy compliance requirements still typically rely on mature commercial platforms (SailPoint, Saviynt, Microsoft Entra ID Governance, Okta IGA, One Identity, Omada, etc.) for connector depth, AI risk scoring, and enterprise support.

## How to Contribute
1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer
- This is a **community-curated** list — not exhaustive and not an endorsement.
- Identity governance systems control who can access critical systems and data. Open-source deployments must be hardened, audited, and operated with proper change control, break-glass procedures, and compliance evidence. Misconfiguration can create privilege escalation or audit gaps. Always involve identity, security, and compliance stakeholders when designing or selecting IGA solutions.
- This list is not legal or compliance advice.

---
**Made for identity, security, and compliance teams enforcing least privilege at scale.**
Let's make identity governance more open, auditable, and under organizational control.
