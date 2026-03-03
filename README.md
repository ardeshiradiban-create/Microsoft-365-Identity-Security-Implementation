# Microsoft-365-Identity-Security-Implementation
A professional showcase of User Lifecycle Management and Advanced Identity Protection (MFA) for HIGREENWALL using Microsoft 365 and Entra ID.
---
 Advanced Security with MFA Registration Policy
**Scenario:** To secure **HIGREENWALL** identities, I implemented a conditional registration policy that forces users to register for Multi-Factor Authentication (MFA) using their **Entra ID P2** capabilities.

### Step 1: Configuring MFA Registration Policy
I navigated to the **Microsoft Entra admin center** under **Identity Protection**. Here, I configured the "Multifactor authentication registration policy" to ensure that all users, including **Leo King**, are prompted to set up MFA upon their next login.

* **Action:** Targeted "All users" and required "Microsoft Entra multifactor authentication registration."
* **Platform:** Microsoft Entra Identity Protection.

![Step 1 - MFA Policy](step1.png)

### Step 2: Verification of Policy Enforcement
By enabling the policy, I ensured that **HIGREENWALL** remains protected against identity-based attacks. The system now automatically challenges new users to provide secondary verification methods, ensuring zero-trust compliance.

* **Action:** Set Policy enforcement to "Enabled."
* **Outcome:** Automated security enrollment for the entire organization.

![Step 2 - Verification](step2.png)

## 🎯 Conclusion
This project successfully demonstrates the end-to-end lifecycle of modern identity management within the **HIGREENWALL** ecosystem. By integrating **Microsoft 365 Administration** with advanced **Entra ID P2** security features, I have achieved the following:

* **Operational Efficiency:** Streamlined the onboarding process for new employees like **Leo King**, ensuring they have the right tools and access from Day 1.
* **Security Hardening:** Implemented a **Zero-Trust** approach by enforcing **Multi-Factor Authentication (MFA)** registration policies, significantly reducing the risk of unauthorized access.
* **Compliance & Governance:** Validated that all user identities at **HIGREENWALL** are managed under industry-standard security protocols and properly licensed for enterprise-grade protection.

