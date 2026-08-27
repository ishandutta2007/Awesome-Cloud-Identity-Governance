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
- **[Microsoft Entra ID Governance](https://www.microsoft.com/en-us/security/business/identity-access/microsoft-entra-id-governance)**  
  Native identity governance capabilities (access reviews, entitlement management, lifecycle workflows) for organizations standardized on Microsoft Entra ID.

- **[SailPoint](https://www.sailpoint.com/)**  
  Market-leading Identity Security / IGA platform with deep entitlement modeling, AI-driven risk scoring, access certifications, and broad connector coverage.

- **[Saviynt](https://saviynt.com/)**  
  Cloud-native identity governance platform strong in application governance (including SAP/Oracle/Salesforce), converged IGA + PAM capabilities, and compliance reporting.

- **[Omada](https://www.omadaidentity.com/)**  
  Identity governance and administration platform focused on access lifecycle, certifications, and policy-driven control for hybrid environments.

- **[ConductorOne](https://www.conductorone.com/)**  
  Modern identity governance platform oriented toward cloud and SaaS access, automation, and developer-friendly workflows.

- **[Veza](https://www.veza.com/)**  
  Authorization and identity security platform that maps who can take what action on which data — strong visibility into effective permissions across systems.

- **[Pathlock](https://pathlock.com/)**  
  Application access governance and controls platform, particularly strong around ERP and business-application SoD and compliance.

- **[StrongDM](https://www.strongdm.com/)**  
  Infrastructure access platform with governance, auditing, and just-in-time access controls for servers, databases, and Kubernetes.

- **[Okta Identity Governance](https://www.okta.com/products/identity-governance/)**  
  Identity governance capabilities integrated with the Okta Workforce Identity Cloud — access certifications, lifecycle, and policy for Okta-centric estates.

- **[One Identity](https://www.oneidentity.com/)**  
  Identity Manager and related IGA solutions suited to hybrid Active Directory–heavy and complex enterprise environments.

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
