# Lab 01: Account Hardening, Billing Guardrails & Toolchain Setup

## 1. Requirements & Constraints
- **Business Goal:** Zero-Spend Budget for AWS
- **Key Constraints (Security / Cost / Availability):** Security, Cost

## 2. Architecture Diagram
![Architecture Diagram](./diagram.png)
*(Or Mermaid diagram embedded below)*

## 3. Design Decisions & Trade-offs
- **Services Chosen:** Root user MFA, IAM user `sa-admin` with MFA, IAM group `Admins` (AdministratorAccess), AWS Budgets, AWS CLI
- **Trade-offs Accepted:**
  - `sa-admin` uses long-term CLI access keys stored locally. That is simpler than IAM Identity Center for a one-person lab, but the keys must stay out of Git (`.gitignore`) and be rotated. Lab 02 moves audit work onto short-lived role credentials.
  - The `Admins` group has AdministratorAccess. That is acceptable for a single-person lab account, not for production, where admin rights would be split by job function.
  - A $0.01 budget alerts on any spend at all. It catches mistakes early but becomes noisy once labs use paid services such as AWS Config, so a second, higher budget gets added then.

## 4. RMF / NIST SP 800-53 Mapping
| AWS Service / Config | NIST 800-53 Control | Implementation Note |
| :--- | :--- | :--- |
| Root user MFA, no root access keys | IA-2(1) | Root is break-glass only: MFA required, no CLI keys |
| IAM user `sa-admin` with MFA | IA-2(1) | Daily admin work uses a named, MFA-protected user instead of root |
| IAM group `Admins` (AdministratorAccess) | AC-6(5) | Privileged access is granted through one group, so it is easy to review and revoke |
| AWS Budgets $0.01 alert | None (cost guardrail) | Emails on any spend; a cost control, not a security control |

## 5. Free Tier & Cost Notes
- **Expected Cost:** $0.00 (Free Tier / Always Free)
- **Cost Risks to Watch:** Resources left running after a lab; leaked access keys used to launch resources; charges from paid services in later labs (AWS Config, Security Hub).

## 6. Deploy, Verify & Teardown Commands
```bash
# Deploy
# Verify ""PS C:\Users\d_str\projects\aws-sa-weekend-labs> aws sts get-caller-identity
{
    "UserId": "AIDARBGGGD7CFAOLPX2KS",
    "Account": "REDACTED",
    "Arn": "arn:aws:iam::REDACTED:user/sa-admin"
}

PS C:\Users\d_str\projects\aws-sa-weekend-labs> git log -1 --oneline
5c52c5f (HEAD -> main, origin/main) chore(01): initialize repo structure, gitignore, and account guardrail docs""
# Teardown
```
