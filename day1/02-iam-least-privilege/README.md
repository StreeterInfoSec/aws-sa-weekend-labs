# Lab02: IAM Least Privilege

## 1. Requirements & Constraints
- **Business Goal:** Securely audit storage
- **Key Constraints (Security / Cost / Availability):** Security

## 2. Architecture Diagram
![Architecture Diagram](./diagram.png)
*(Or Mermaid diagram embedded below)*

## 3. Design Decisions & Trade-offs
- **Services Chosen:** AWS STS Assume Role, IAM Role, IAM User
- **Trade-offs Accepted:**
  - Static RBAC maintenance: the trusted user and permissions live in the template, so every change needs a stack update.
  - The role trusts one named user and requires MFA. That is tighter than trusting the whole account, but each new auditor means a template change.
  - The role reads bucket security settings but not object contents. That is enough for a configuration audit, not for a data review.

## 4. RMF / NIST SP 800-53 Mapping
| AWS Service / Config | NIST 800-53 Control | Implementation Note |
| :--- | :--- | :--- |
| Auditor role with read-only S3 actions | AC-6 | Reads bucket inventory and security settings; explicit deny on every s3:Put* and s3:Delete* |
| Trust policy limited to `sa-admin`, MFA required | AC-3, IA-2(1) | Only one named user can assume the role, and only with a current MFA code |
| 1-hour temporary credentials (MaxSessionDuration 3600) | IA-5 | Short-lived credentials replace long-term keys for audit work |

## 5. Free Tier & Cost Notes
- **Expected Cost:** $0.00 (Free Tier / Always Free)
- **Cost Risks to Watch:** None expected. IAM and STS have no charge, and the stack is deleted after each run.

## 6. Deploy, Verify & Teardown Commands
```bash
# Deploy ""PS C:\Users\d_str\projects\aws-sa-weekend-labs> # 1. Validate YAML syntax against AWS before deploying
PS C:\Users\d_str\projects\aws-sa-weekend-labs> aws cloudformation validate-template `
>>   --template-body file://day1/02-iam-least-privilege/template.yaml `
>>   --region us-east-1
{
    "Parameters": [
        {
            "ParameterKey": "RoleNamePrefix",
            "DefaultValue": "lab02-s3-auditor",
            "NoEcho": false,
            "Description": "Prefix for the IAM Role name (no account IDs hardcoded)"
        }
    ],
    "Description": "Lab 02: Least-Privilege IAM Role for Read-Only S3 Auditing (RMF AC-6)",
    "Capabilities": [
        "CAPABILITY_NAMED_IAM"
    ],
    "CapabilitiesReason": "The following resource(s) require capabilities: [AWS::IAM::Role]"
}

PS C:\Users\d_str\projects\aws-sa-weekend-labs>
PS C:\Users\d_str\projects\aws-sa-weekend-labs> # 2. Deploy the CloudFormation stack
PS C:\Users\d_str\projects\aws-sa-weekend-labs> aws cloudformation deploy `
>>   --stack-name lab02-iam-least-privilege `
>>   --template-file day1/02-iam-least-privilege/template.yaml `
>>   --capabilities CAPABILITY_NAMED_IAM `
>>   --region us-east-1

Waiting for changeset to be created..
Waiting for stack create/update to complete
Successfully created/updated stack - lab02-iam-least-privilege""

# Verify ""PS C:\Users\d_str\projects\aws-sa-weekend-labs> # 1. Grab the new Role ARN from CloudFormation Outputs
PS C:\Users\d_str\projects\aws-sa-weekend-labs> $roleArn = aws cloudformation describe-stacks `
>>   --stack-name lab02-iam-least-privilege `
>>   --region us-east-1 `
>>   --query "Stacks[0].Outputs[?OutputKey=='AuditorRoleArn'].OutputValue" `
>>   --output text
PS C:\Users\d_str\projects\aws-sa-weekend-labs>
PS C:\Users\d_str\projects\aws-sa-weekend-labs> # 2. Assume the role via STS (returns 1-hour temporary credentials)
PS C:\Users\d_str\projects\aws-sa-weekend-labs> $sts = aws sts assume-role `
>>   --role-arn $roleArn `
>>   --role-session-name "sa-weekend-audit" `
>>   --region us-east-1 | ConvertFrom-Json
PS C:\Users\d_str\projects\aws-sa-weekend-labs>
PS C:\Users\d_str\projects\aws-sa-weekend-labs> # 3. Load temporary credentials into ONLY this PowerShell window
PS C:\Users\d_str\projects\aws-sa-weekend-labs> $env:AWS_ACCESS_KEY_ID     = $sts.Credentials.AccessKeyId
PS C:\Users\d_str\projects\aws-sa-weekend-labs> $env:AWS_SECRET_ACCESS_KEY = $sts.Credentials.SecretAccessKey
PS C:\Users\d_str\projects\aws-sa-weekend-labs> $env:AWS_SESSION_TOKEN     = $sts.Credentials.SessionToken
PS C:\Users\d_str\projects\aws-sa-weekend-labs>
PS C:\Users\d_str\projects\aws-sa-weekend-labs> # 4. Confirm your identity changed from user/sa-admin to assumed-role/...
PS C:\Users\d_str\projects\aws-sa-weekend-labs> aws sts get-caller-identity
{
    "UserId": "AROARBGGGD7CCOX27R37L:sa-weekend-audit",
    "Account": "REDACTED",
    "Arn": "arn:aws:sts::REDACTED:assumed-role/lab02-s3-auditor-role/sa-weekend-audit"
}

PS C:\Users\d_str\projects\aws-sa-weekend-labs>
PS C:\Users\d_str\projects\aws-sa-weekend-labs> # 5. Test ALLOWED action (should return empty Buckets list, zero errors)

PS C:\Users\d_str\projects\aws-sa-weekend-labs> aws s3api list-buckets
{
    "Buckets": [],
    "Owner": {
        "ID": "61e9119513f3a8d5c9710996dc62c4c5795495f94bc5c7b985d68fc913f0d8c2"
    },
    "Prefix": null
}

PS C:\Users\d_str\projects\aws-sa-weekend-labs>
PS C:\Users\d_str\projects\aws-sa-weekend-labs> # 6. Test IMPLICITLY DENIED action (should fail with UnauthorizedOperation)
PS C:\Users\d_str\projects\aws-sa-weekend-labs> aws ec2 describe-instances --region us-east-1

aws: [ERROR]: An error occurred (UnauthorizedOperation) when calling the DescribeInstances operation: You are not authorized to perform this operation. User: arn:aws:sts::REDACTED:assumed-role/lab02-s3-auditor-role/sa-weekend-audit is not authorized to perform: ec2:DescribeInstances because no identity-based policy allows the ec2:DescribeInstances action. Go to https://us-east-1.console.aws.amazon.com/iam/home?region=us-east-1#/authorization-details/ae53yr9bpn4fay1g98ekoih1l for complete details, or call the GetRequestAuthorizationDetails API with the following authorization id: ae53yr9bpn4fay1g98ekoih1l""

# Teardown ""PS C:\Users\d_str\projects\aws-sa-weekend-labs> Remove-Item Env:AWS_ACCESS_KEY_ID, Env:AWS_SECRET_ACCESS_KEY, Env:AWS_SESSION_TOKEN
PS C:\Users\d_str\projects\aws-sa-weekend-labs> aws sts get-caller-identity
{
    "UserId": "AIDARBGGGD7CFAOLPX2KS",
    "Account": "REDACTED",
    "Arn": "arn:aws:iam::REDACTED:user/sa-admin"
}""

""PS C:\Users\d_str\projects\aws-sa-weekend-labs> aws cloudformation delete-stack `
>>   --stack-name lab02-iam-least-privilege `
>>   --region us-east-1
PS C:\Users\d_str\projects\aws-sa-weekend-labs>
PS C:\Users\d_str\projects\aws-sa-weekend-labs> aws cloudformation wait stack-delete-complete `
>>   --stack-name lab02-iam-least-privilege `
>>   --region us-east-1
PS C:\Users\d_str\projects\aws-sa-weekend-labs>
PS C:\Users\d_str\projects\aws-sa-weekend-labs> Write-Host "Lab 02 stack deleted cleanly."
Lab 02 stack deleted cleanly.""
```

## 7. Version 2: MFA-only trust policy and config read access

Changes from the run above: the role now trusts only `sa-admin`, requires MFA, and can read bucket security settings. Re-run these and paste the output here.

```powershell
# Deploy v2
PS C:\Users\d_str\projects\aws-sa-weekend-labs> aws cloudformation deploy `
>>   --stack-name lab02-iam-least-privilege `
>>   --template-file day1/02-iam-least-privilege/template.yaml `
>>   --parameter-overrides TrustedUserName=sa-admin `
>>   --capabilities CAPABILITY_NAMED_IAM `
>>   --region us-east-1

Waiting for changeset to be created..
Waiting for stack create/update to complete
Successfully created/updated stack - lab02-iam-least-privilege
PS C:\Users\d_str\projects\aws-sa-weekend-labs>
PS C:\Users\d_str\projects\aws-sa-weekend-labs> $roleArn = aws cloudformation describe-stacks `
>>   --stack-name lab02-iam-least-privilege `
>>   --region us-east-1 `
>>   --query "Stacks[0].Outputs[?OutputKey=='AuditorRoleArn'].OutputValue" `
>>   --output text
PS C:\Users\d_str\projects\aws-sa-weekend-labs> $mfaArn = aws iam list-mfa-devices --user-name sa-admin --query "MFADevices[0].SerialNumber" --output text

# Negative test: no MFA code, expect AccessDenied
PS C:\Users\d_str\projects\aws-sa-weekend-labs> aws sts assume-role --role-arn $roleArn --role-session-name "no-mfa-test" --region us-east-1

aws: [ERROR]: An error occurred (AccessDenied) when calling the AssumeRole operation: User: arn:aws:iam::REDACTED:user/sa-admin is not authorized to perform: sts:AssumeRole on resource: arn:aws:iam::REDACTED:role/lab02-s3-auditor-role. Go to https://us-east-1.console.aws.amazon.com/iam/home?region=us-east-1#/authorization-details/8sg1yq6osb6cu3637yx4l5bac for complete details, or call the GetRequestAuthorizationDetails API with the following authorization id: 8sg1yq6osb6cu3637yx4l5bac

# Positive test: replace 000000 with the current code from your authenticator app
PS C:\Users\d_str\projects\aws-sa-weekend-labs> $sts = aws sts assume-role `
>>   --role-arn $roleArn `
>>   --role-session-name "sa-weekend-audit" `
>>   --serial-number $mfaArn `
>>   --token-code 015329 `
>>   --region us-east-1 | ConvertFrom-Json
PS C:\Users\d_str\projects\aws-sa-weekend-labs> $env:AWS_ACCESS_KEY_ID     = $sts.Credentials.AccessKeyId
PS C:\Users\d_str\projects\aws-sa-weekend-labs> $env:AWS_SECRET_ACCESS_KEY = $sts.Credentials.SecretAccessKey
PS C:\Users\d_str\projects\aws-sa-weekend-labs> $env:AWS_SESSION_TOKEN     = $sts.Credentials.SessionToken

# New read permission: expect settings or NoSuchPublicAccessBlockConfiguration, not AccessDenied
PS C:\Users\d_str\projects\aws-sa-weekend-labs> $acct = aws sts get-caller-identity --query Account --output text
PS C:\Users\d_str\projects\aws-sa-weekend-labs> aws s3control get-public-access-block --account-id $acct --region us-east-1

aws: [ERROR]: An error occurred (NoSuchPublicAccessBlockConfiguration) when calling the GetPublicAccessBlock operation: The public access block configuration was not found

# Teardown
PS C:\Users\d_str\projects\aws-sa-weekend-labs> Remove-Item Env:AWS_ACCESS_KEY_ID, Env:AWS_SECRET_ACCESS_KEY, Env:AWS_SESSION_TOKEN
PS C:\Users\d_str\projects\aws-sa-weekend-labs> aws cloudformation delete-stack --stack-name lab02-iam-least-privilege --region us-east-1
PS C:\Users\d_str\projects\aws-sa-weekend-labs> aws cloudformation wait stack-delete-complete --stack-name lab02-iam-least-privilege --region us-east-1
```

Bucket-level reads (`get-bucket-encryption`, `get-public-access-block`) can be tested once Lab 03 creates a bucket.
