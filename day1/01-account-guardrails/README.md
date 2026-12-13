# Lab 01: Account Hardening, Billing Guardrails & Toolchain Setup

## 1. Requirements & Constraints
- **Business Goal:** Zero-Spend Budget for AWS
- **Key Constraints (Security / Cost / Availability):** Security, Cost

## 2. Architecture Diagram
![Architecture Diagram](./diagram.png)
*(Or Mermaid diagram embedded below)*

## 3. Design Decisions & Trade-offs
- **Services Chosen:** IAM User, IAM User Admin
- **Trade-offs Accepted:**

## 4. RMF / NIST SP 800-53 Mapping
| AWS Service / Config | NIST 800-53 Control | Implementation Note |
| :--- | :--- | :--- |
| RootMFA, IAM User, IAM Group | IA-2(1), AC-6(5) | RBAC used to monitor and alert AWS cost above 1 cent |

## 5. Free Tier & Cost Notes
- **Expected Cost:** $0.00 (Free Tier / Always Free)
- **Cost Risks to Watch:**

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