# Lab 00 – Baseline Microsoft Entra ID Tenant State

## Purpose

This lab documents the **default (unconfigured) state** of a Microsoft Entra ID tenant before any identity security controls are applied.

The goal is to establish a **known-good baseline** so that all future labs can clearly distinguish between:

- Default Microsoft Entra ID behavior
- Behavior introduced by configuration (users, groups, roles, Conditional Access, MFA, etc.)

This lab intentionally makes **no changes** to the tenant.

---

## Tenant Context

- **Tenant Type:** Microsoft 365 Business Premium
- **Identity Platform:** Microsoft Entra ID
- **Included Identity License:** Microsoft Entra ID Premium P1
- **Primary Admin Role:** Global Administrator

This tenant is used exclusively for **hands-on learning and SC-300 preparation**.

---

## Configuration Scope

### Explicitly Not Configured

The following features are **not enabled** in this lab:

- Security Defaults
- Conditional Access policies
- Per-user Multi-Factor Authentication
- Identity Protection
- Privileged Identity Management
- Identity Governance features
- Device management (Intune)
- Any custom roles or role assignments

This represents a **factory-like identity state**.

---

## Users

- **Total users:** 1
- **User type:** Member
- **Account type:** Cloud-only
- **Role assigned:** Global Administrator
- **Licensing:** Microsoft 365 Business Premium assigned to this user

### Observations

- User objects can exist without licenses.
- Licensing controls **entitlement**, not **existence**.
- A Global Administrator account does **not** require MFA by default when:
  - Security Defaults are disabled
  - No Conditional Access policies exist
  - Per-user MFA is disabled

---

## Groups

- **Microsoft 365 Groups:**  
  - `All Company` (default group)
- **Security Groups:**  
  - None custom
- **Role-assignable Groups:**  
  - None

### Observations

- Microsoft 365 groups are **Microsoft Entra ID groups** with workload metadata.
- No groups are currently used for access control or policy targeting.

---

## Authentication and Access Behavior

With the tenant in this baseline state:

- Authentication is **username + password only**
- No MFA challenges occur
- No location, device, or risk-based restrictions apply
- Legacy authentication is permitted when Security Defaults are disabled and no Conditional Access policy explicitly blocks it.
- All sign-ins are permitted unless manually restricted

---

## Portal Behavior

- **Microsoft 365 Admin Center** and **Microsoft Entra ID Admin Center** display the same user and group objects.
- Microsoft Entra ID is the **system of record** for identity.
- Microsoft 365 surfaces identity objects for workload consumption.

---

## Key Learning Outcomes

This lab establishes the following foundational truths:

1. Microsoft Entra ID initializes with Security Defaults enabled, which enforce baseline security controls by default. In this tenant, Security Defaults were intentionally disabled to allow controlled, incremental configuration and observation of identity behavior. As a result, no baseline security enforcement is currently applied unless explicitly configured.
2. Administrative accounts are **not automatically protected**.
3. Identity security is **explicitly additive**, not implicit.
4. Understanding default behavior is essential for reasoning about:
   - Conditional Access
   - MFA enforcement
   - Exam “edge case” questions

---

## Why This Lab Matters for SC-300

SC-300 frequently tests scenarios that assume:

- No Conditional Access policies exist
- MFA has not yet been enforced
- Security Defaults are disabled
- Only basic identity objects are present

This lab serves as the **reference point** for all subsequent labs.

---

## Next Lab

**Lab 01 – User Creation and Identity Types**

The next lab introduces additional users and examines:

- Cloud-only users vs guest users
- Licensing vs authentication behavior
- How user properties affect access decisions

No security enforcement is introduced until after user behavior is understood.

---

# SC-300 Addendum — Lab 00: Baseline Tenant State

## Why Lab 00 Is Exam-Relevant

Many SC-300 questions implicitly assume a **starting tenant state** and then ask what *will* or *will not* happen when a configuration is applied.

Without a clear understanding of the **baseline**, these questions feel ambiguous or unfair.

Lab 00 establishes the **identity control baseline** against which all changes are evaluated.

---

## SC-300 Connection 1 — Security Defaults vs Conditional Access

### Baseline State
- Microsoft Entra ID initializes with **Security Defaults enabled**
- In this tenant, **Security Defaults were intentionally disabled**
- No Conditional Access policies exist

### Resulting Behavior
- No Multi-Factor Authentication (MFA) enforcement
- No legacy authentication blocking
- No admin protection policies
- No sign-in risk evaluation

### SC-300 Exam Pattern
Common question phrasing:
- “Why is MFA not being enforced?”
- “Why are users able to sign in without additional verification?”
- “Why is legacy authentication still allowed?”

### Correct Reasoning Path
Security enforcement in Entra ID comes from:
- Security Defaults **or**
- Conditional Access policies

If **both are absent**, no enforcement occurs.

### Exam Trap
Assuming Entra ID enforces MFA or blocks legacy authentication automatically.

---

## SC-300 Connection 2 — Legacy Authentication Behavior

### Baseline State
- Legacy authentication is **permitted**
- Reason:
  - Security Defaults are disabled
  - No Conditional Access policy blocks legacy authentication

### SC-300 Exam Pattern
- “Legacy authentication sign-ins are succeeding. What should you configure?”

### Correct Answers Usually Include
- Enable Security Defaults
- Create a Conditional Access policy that blocks legacy authentication

### Exam Trap
Confusing “Microsoft recommends blocking legacy authentication” with “legacy authentication is blocked by default.”

---

## SC-300 Connection 3 — Global Administrator Risk Posture

### Baseline State
- Global Administrator:
  - Cloud-only account
  - No MFA enforced
  - Username + password authentication only

### SC-300 Exam Pattern
- Questions referencing:
  - Admin account compromise
  - Privileged role security
  - MFA requirements for administrators

### Correct Reasoning
- Privileged accounts are **not automatically protected**
- Admin MFA must be enforced via:
  - Security Defaults **or**
  - Conditional Access targeting privileged roles

### Exam Trap
Believing Global Administrator accounts are inherently secured by the platform.

---

## SC-300 Connection 4 — Users vs Licensing

### Baseline State
- A user object can:
  - Exist
  - Authenticate
  - Be targeted by Conditional Access
- **Without a license**

### SC-300 Exam Pattern
- “Does this user need a license for X to apply?”

### Correct Distinction
- Licenses control **entitlement to services**
- Identity objects and access policies operate **independently of licensing**

### Exam Trap
Equating “licensed” with “can authenticate” or “can be targeted by policy.”

---

## SC-300 Connection 5 — Microsoft 365 Groups vs Entra ID Groups (Expanded)

### Core Truth (Critical to the Exam)
> **Microsoft 365 groups are Microsoft Entra ID group objects with additional workload-specific metadata attached.**

There is **not** a separate “Microsoft 365 group directory.”

---

### What This Means Technically

At the directory level:
- A Microsoft 365 group is stored as a **group object in Entra ID**
- It has:
  - An object ID
  - Membership
  - Ownership
  - Group type attributes

On top of that, Microsoft adds **workload bindings**, such as:
- Exchange Online mailbox
- SharePoint Online site
- Microsoft Teams team
- Planner plan

These bindings are **metadata and service integrations**, not a different identity object.

---

### Why This Matters for SC-300

Because Microsoft 365 groups:
- **Can be targeted by Conditional Access**
- **Can be used in access decisions**
- **Behave like Entra ID groups for identity evaluation**

Even though:
- They are created via Microsoft 365
- They appear prominently in Microsoft 365 Admin Center

---

### SC-300 Exam Patterns

Typical question traps:
- “Can a Microsoft 365 group be used for Conditional Access targeting?”
- “Why does this group appear in both portals?”
- “Which group types can be used for access control?”

### Correct Reasoning
- Conditional Access evaluates **Entra ID group objects**
- Microsoft 365 groups are Entra ID group objects
- Therefore, Microsoft 365 groups are valid for identity policy targeting

---

### Exam Trap
Assuming Microsoft 365 groups are “collaboration-only” and separate from identity enforcement.

---

## SC-300 Connection 6 — Portal Separation Is a UI Choice, Not a System Boundary

### Baseline Observation
- Same users and groups appear in:
  - Microsoft 365 Admin Center
  - Microsoft Entra ID Admin Center

### SC-300 Exam Pattern
- “Where would you configure X?”
- “Why is this setting not visible in Microsoft 365 Admin Center?”

### Correct Rule
- **Identity logic** (authentication, authorization, policies)  
  → Microsoft Entra ID Admin Center
- **Workload configuration** (mail, Teams, SharePoint, licensing)  
  → Microsoft 365 Admin Center

### Exam Trap
Treating portals as separate systems instead of separate management surfaces.

---

## SC-300 Edge Case Awareness Introduced by Lab 00

Lab 00 prepares you for subtle but real exam scenarios:

- A tenant with:
  - No Conditional Access
  - Security Defaults disabled
  - Privileged roles assigned
- Result:
  - Completely valid but insecure state

SC-300 expects you to:
- Recognize insecure-but-valid configurations
- Identify **what is missing**, not just what is present

---

## Key Exam Takeaway from Lab 00

Before answering any SC-300 question, ask:

- What security features are actually enabled?
- What enforcement mechanisms exist?
- What is assumed vs explicitly configured?
- What *should* happen vs what *will* happen?

Lab 00 is the reference point for all those questions.

---

