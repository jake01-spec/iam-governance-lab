# IAM Governance & Access Review Lab – Microsoft Entra ID

## Overview
This project simulates a quarterly access review and remediation process for an enterprise IAM environment.  
The goal is to enforce least privilege, review privileged accounts, and document findings in alignment with Zero Trust principles.

**Skills Highlighted:**
- Role-Based Access Control (RBAC) validation
- Privileged vs standard account auditing
- Conditional Access / MFA enforcement
- Access review documentation
- Remediation and compliance reporting

---

## Step 1 — Project Setup
- Folder: `IAM-Governance-Lab`
- README.md created and initialized
- Git repository created and ready for push to GitHub

---

## Step 2 — Access Review Scenario
**Objective:** Identify users with excessive privileges and document findings.

| User | Role | Group Membership | Observation | Recommendation |
|------|------|-----------------|------------|----------------|
| John Doe | Standard User | Privileged-Admins | Excessive privileges | Remove from Privileged-Admins, maintain least privilege |
| Jane Smith | Standard User | Finance-Admins | Excessive privileges | Remove from Finance-Admins, enforce MFA |
| Michael Lee | Global Admin | Admins | Appropriate privileges | No change, MFA enforced |
| Emily Brown | Standard User | Security-Admins | Excessive privileges | Remove from Security-Admins, confirm conditional access |

> Tip: Replace names and groups with your simulated users or screenshots.

---

## Step 3 — Remediation Actions
- Removed John Doe from Privileged-Admins group  
- Removed Jane Smith from Finance-Admins group  
- Removed Emily Brown from Security-Admins group  
- Verified all remaining privileged accounts have MFA enforced  
- Confirmed Conditional Access policies are active

---

## Step 4 — Privileged Role Review
- **Global Administrators:** 2 users, MFA enforced  
- **Application Administrators:** 3 users, MFA enforced  
- **Security Administrators:** 2 users, MFA enforced  
- **Observation:** All high-privilege roles have MFA; recommend using PIM for temporary role elevation

---

## Step 5 — Governance Summary
- Simulated quarterly access review completed  
- Excessive privileges remediated  
- Least privilege enforced across all users  
- Conditional Access policies verified  
- IAM documentation and compliance reporting aligned with NIST / federal best practices

---

## Step 6 — GitHub Repository
- Repository Name: `iam-governance-lab`  
- Folder Structure:
