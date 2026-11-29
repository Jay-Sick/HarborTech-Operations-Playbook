# Week 13: CloudFormation Infrastructure as Code and Governance Automation

## HarborTech Ticket Summary

Ticket TKT-2026-0013 involved a failed AWS CloudFormation deployment for Bright Path Services. The objective was to determine the root cause of the deployment failure, classify the error, identify whether the defect existed in the template or supplied values, and recommend the smallest correction that would support repeatable deployments across multiple client accounts. The investigation also evaluated how governance requirements can be enforced through Infrastructure as Code (IaC) using AWS CloudFormation.

## Client Impact

CloudFormation provides consistent and repeatable infrastructure deployments. When a deployment fails, organizations may experience delays, inconsistent environments, additional troubleshooting effort, and increased operational costs. Embedding governance standards into deployment templates reduces configuration drift and improves compliance across multiple AWS accounts.

## AWS Services Involved

- AWS CloudFormation
- Amazon EC2
- Amazon Machine Images (AMI)
- AWS Systems Manager Parameter Store
- Amazon VPC
- Amazon S3
- Security Groups
- AWS Identity and Access Management (IAM)

## Virtualization Connection

CloudFormation allows infrastructure to be defined as code rather than manually configured through the AWS Management Console. Virtualized resources such as networks, storage, security controls, and EC2 instances can be deployed repeatedly using standardized templates. This approach supports consistency, automation, auditing, governance, and scalability.

## Evidence Collected

### Template Values

- EnvironmentName: bps-dev
- InstanceType: t3.micro
- WebAmiId: ami-0ab19379d1cbdcb2b
- OwnerTag: cloudops

### Deployment Configuration

- Stack Name: bps-web-dev
- Region: us-west-2
- Operation: CREATE
- Previous Successful Deployment: us-east-1

### CloudFormation Events

- 14:21:48 - WebSecurityGroup CREATE_COMPLETE
- 14:21:54 - WebServer CREATE_FAILED
- Error: The image id '[ami-0ab19379d1cbdcb2b]' does not exist
- Error Code: InvalidAMIID.NotFound
- 14:21:55 - ROLLBACK_IN_PROGRESS
- 14:22:07 - WebSecurityGroup DELETE_COMPLETE
- 14:22:09 - ROLLBACK_COMPLETE

## Operational Analysis

### First Meaningful Failure

The first meaningful failure occurred at 14:21:54 when the WebServer resource entered CREATE_FAILED status. Amazon EC2 returned the error "The image id '[ami-0ab19379d1cbdcb2b]' does not exist" with the error code InvalidAMIID.NotFound. This event identified the actual deployment failure because the WebSecurityGroup had already been created successfully.

### Failure Classification

**Classification:** Parameter or Reference Error

The WebServer resource used the property:

`ImageId: !Ref WebAmiId`

The supplied WebAmiId value referenced an AMI that could not be found. The failure was therefore caused by a parameter or reference issue rather than a template syntax problem.

### Root Cause Analysis

CloudFormation successfully processed the template and created the WebSecurityGroup. The failure occurred only when EC2 attempted to launch the WebServer instance using the supplied ImageId. The evidence supports the conclusion that the invalid AMI reference supplied through the WebAmiId parameter was the root cause.

### Rollback Analysis

After the WebServer failed, CloudFormation automatically initiated rollback. Previously created resources were removed and the stack entered ROLLBACK_COMPLETE status. This final status indicates successful cleanup but does not identify the original failure reason.

## Governance Through CloudFormation

### Ownership Tracking

Governance Requirement: Every resource must have an owner.

Template Element: Owner parameter and resource tags.

Benefit: Resources deployed across multiple accounts automatically receive ownership information, improving accountability and reducing orphaned resources.

### Environment Classification

Governance Requirement: Every resource must identify its environment.

Template Element: EnvironmentName parameter and Environment tag.

Benefit: Development, testing, and production resources can be consistently classified and managed.

### Standardized Resource Configuration

Governance Requirement: Approved configurations must be used consistently.

Template Element: Parameters and resource properties.

Benefit: Approved EC2 instance types, AMIs, and security settings can be enforced across all deployments.

## Validation and Verification

The recommended correction was to replace the invalid hard-coded AMI reference with an AWS Systems Manager Parameter Store lookup. Validation should include reviewing parameter definitions, validating the template, redeploying the stack, and confirming that CREATE_FAILED events no longer occur. Successful validation would result in a CREATE_COMPLETE stack status and successful EC2 instance creation.

## Twenty-Account Deployment Considerations

CloudFormation can address consistency, repeatability, version control, governance enforcement, and deployment standardization across twenty client accounts. A single template can deploy the same infrastructure repeatedly while automatically applying required configurations and tags.

However, CloudFormation cannot eliminate every operational risk. Incorrect parameter values, changing business requirements, or unauthorized changes can still occur. One realistic risk is incorrect deployment parameters. To manage this risk, organizations should implement change review procedures, peer review, deployment approvals, and post-deployment validation of CloudFormation stack events.

## Investigation Limitations

The Bright Path Services stack had already rolled back before analysis began. No running EC2 instance, operating system logs, application logs, or metrics were available for direct inspection. The investigation relied solely on CloudFormation templates, parameters, and stack-event history.

## Recommendation

Replace hard-coded AMI values with AWS Systems Manager Parameter Store references to improve portability and reduce deployment failures. Validate templates prior to deployment, review supplied parameters, monitor stack events during deployment, and maintain governance controls within the template itself.

## Lessons Learned

This investigation demonstrated that Infrastructure as Code improves consistency, repeatability, and governance enforcement. CloudFormation stack events provide the most valuable troubleshooting evidence because final stack states may not reveal the original failure. Governance standards are more effective when embedded directly into templates rather than relying on documentation or administrator memory.

## Professional Vocabulary

- CloudFormation
- Infrastructure as Code (IaC)
- Template
- Parameter
- Stack
- Rollback
- Amazon Machine Image (AMI)
- Parameter Store
- Configuration Drift
- Governance
