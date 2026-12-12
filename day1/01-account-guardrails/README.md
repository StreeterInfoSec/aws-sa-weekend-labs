# Lab 01: Account Hardening, Billing Guardrails & Toolchain Setup

## 1. Requirements & Constraints
- **Business Goal:** Zero-Spend Budget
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
| RootMFA, sa-admin IAM user | IA-2(1), AC-6(5) | RBAC used to monitor and alert AWS cost |

## 5. Free Tier & Cost Notes
- **Expected Cost:** $0.00 (Free Tier / Always Free)
- **Cost Risks to Watch:**

## 6. Deploy, Verify & Teardown Commands
```bash
# Deploy
# Verify
# Teardown