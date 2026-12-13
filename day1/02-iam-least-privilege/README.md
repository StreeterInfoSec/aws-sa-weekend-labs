# Lab02: IAM Least Privilege

## 1. Requirements & Constraints
- **Business Goal:** Securely audit storage
- **Key Constraints (Security / Cost / Availability):** Security

## 2. Architecture Diagram
![Architecture Diagram](./diagram.png)
*(Or Mermaid diagram embedded below)*

## 3. Design Decisions & Trade-offs
- **Services Chosen:** AWS STS Assume Role, IAM Role, IAM User
- **Trade-offs Accepted:** Static RBAC maintenance

## 4. RMF / NIST SP 800-53 Mapping
| AWS Service / Config | NIST 800-53 Control | Implementation Note |
| :--- | :--- | :--- |
| STS Assume IAM Role per IAM User | AC-3 / AC-6 / IA-5 | Enforces least privilege s3 auditing via RBAC |

## 5. Free Tier & Cost Notes
- **Expected Cost:** $0.00 (Free Tier / Always Free)
- **Cost Risks to Watch:**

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