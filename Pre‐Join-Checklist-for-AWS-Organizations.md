🛡️ Pre-Join Checklist for AWS Organizations

🔒 Security & Identity Review

[ ] Audit IAM roles, policies, and trust relationships

[ ] Reduce overly permissive roles (e.g. AdministratorAccess)

[ ] Review cross-account trust relationships for compatibility

[ ] Ensure MFA is enabled for all users — especially root

[ ] Identify and refactor root user automation dependencies

[ ] Document IAM role dependencies (e.g., SSO, vendors)


🧩 Governance & Policy Prep


[ ] Simulate Service Control Policy (SCP) impact using Access Analyzer

[ ] List essential services and permissions

[ ] Establish tagging compliance with org-wide standards

[ ] Standardize resource naming conventions if enforced by policy


🧪 Service & Configuration Audit

[ ] Evaluate CloudTrail, AWS Config, and GuardDuty status

[ ] Assess VPC configuration and dependencies

[ ] Validate billing alerts, budgets, and commitment-based services

[ ] Review service-specific sharing configurations (S3, EC2 AMI, etc.)


📂 Operational Readiness

[ ] Determine Organizational Unit (OU) placement

[ ] Archive and document legacy configurations

[ ] Validate CI/CD pipelines against org-level restrictions

[ ] Preserve important CloudWatch metrics or logs


🧠 ML & Experimentation Considerations

[ ] Snapshot SageMaker models, notebooks, and jobs

[ ] Audit IAM access to ML services and VPC endpoints

[ ] Establish experimentation-friendly SCPs and OU placement