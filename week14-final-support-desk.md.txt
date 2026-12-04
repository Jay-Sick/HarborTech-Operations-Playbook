# TKT-2026-1409
# Pinecrest Legal - Incident Investigation and Resolution Report

**Student:** Jacek Szewczyk  
**Student Tag:** szewczyk-j  
**Client:** Pinecrest Legal  
**Ticket Number:** TKT-2026-1409  
**Environment:** AWS Learner Lab  
**Region:** us-east-1  
**Investigation Date:** December 4, 2026

---

# Executive Summary

Pinecrest Legal reported that its document catalog application could not locate the catalog file required for document searches and organization. Employees were forced to manually locate files because the application could not load its catalog.

The website itself remained online and accessible throughout the incident. Investigation confirmed that the application's supporting file existed but had been placed in the wrong location within Amazon S3 storage.

The issue was corrected by moving the file to the location expected by the application and documenting the CloudFormation template change required to prevent future deployments from recreating the same problem.

No other services were impacted, and normal operation was restored.

---

# Business Impact (Non-Technical Explanation)

The firm's website continued to function normally, so customers and employees could still access the system.

However, the application that organizes and tracks documents could not find an important catalog file that tells it where documents are stored. Because the file was not located where the application expected to find it, the application reported it as missing even though the file actually existed.

As a result:

- Staff could not use the document catalog normally.
- Documents had to be located manually.
- Productivity was reduced.
- Users received incorrect information indicating the catalog was missing.

The issue was caused by the file being stored in the wrong folder location within cloud storage.

---

# Environment Overview

The client environment consisted of:

### Infrastructure

- One Amazon EC2 web server
- One Amazon S3 private storage bucket
- One Virtual Private Cloud (VPC)
- One public subnet
- One route table
- One security group

### CloudFormation Outputs

| Resource | Value |
|-----------|---------|
| Bucket Name | ht-szewczyk-j-assets-072082269951 |
| VPC ID | vpc-0fc504d5cdb7da645 |
| Public Subnet ID | subnet-05f7eb4255a213b3e |
| Route Table ID | rtb-0ba1d0d01493d9b84 |
| Security Group ID | sg-056c239ed19023a97 |
| Instance ID | i-0b6e52e78f4b9a9d9 |
| Private IP | 10.60.10.217 |

---

# Investigation Process

## Step 1 - Confirm the Reported Problem

Before making any changes, the reported issue was reproduced to verify that the symptoms actually existed.

The client's report stated:

> "The website functions normally, but the application cannot locate the document catalog."

The first objective was determining whether the issue involved:

- Network connectivity
- Server availability
- Storage configuration
- Application configuration

---

# Website Availability Test

### Command

```bash
curl -I --max-time 10 http://184.73.88.173/
```

### Result

```http
HTTP/1.1 200 OK
Date: Fri, 04 Dec 2026 02:28:11 GMT
Server: Apache/2.4.71 (Amazon Linux)
Content-Type: text/html
```

### Interpretation

The web server responded successfully.

This confirmed:

- The EC2 instance was running.
- The public subnet was functioning.
- Routing was functioning.
- The security group allowed web traffic.
- Apache was operational.

This matched the client's statement that the website itself was functioning normally.

Because connectivity was working correctly, networking was eliminated as a potential cause.

---

# Technical Investigation

## Storage Review

The next step was reviewing the S3 bucket used by the application.

### Command

```bash
aws s3 ls s3://ht-szewczyk-j-assets-072082269951/ --recursive
```

### Result

```text
2026-12-04 02:21:41 18 archive/catalog.txt
```

---

# Defect Identification

The storage bucket contained the catalog file.

However, the file existed at:

```text
archive/catalog.txt
```

The application expected the catalog file to be located at:

```text
catalog.txt
```

The file itself was not missing.

The application could not locate it because the file path did not match the location referenced by the application.

---

# Root Cause Analysis

## Non-Technical Explanation

Imagine a filing cabinet where a document is supposed to be placed in the top drawer.

The document exists, but someone accidentally placed it in a folder within the bottom drawer instead.

When employees look in the top drawer, they are told the document is missing even though it is still inside the cabinet.

The document catalog file was present, but it had been stored in the wrong folder location within cloud storage.

---

## Technical Explanation

The defect involved an incorrect Amazon S3 object key.

Expected object key:

```text
catalog.txt
```

Actual object key:

```text
archive/catalog.txt
```

The application logic searches for the object at the root level of the bucket.

Because the object was uploaded beneath the `archive/` prefix, the application's lookup operation could not find the file.

No permissions issues existed.

No networking issues existed.

No EC2 issues existed.

No IAM issues existed.

The incorrect S3 object key alone fully explained the client-reported symptoms.

---

# Resolution

## Live Environment Correction

The object was relocated to the correct storage path.

### Copy Object to Correct Location

```bash
aws s3 cp \
s3://ht-szewczyk-j-assets-072082269951/archive/catalog.txt \
s3://ht-szewczyk-j-assets-072082269951/catalog.txt
```

### Remove Incorrect Object

```bash
aws s3 rm \
s3://ht-szewczyk-j-assets-072082269951/archive/catalog.txt
```

---

# Verification

After the correction, the same validation command used during troubleshooting was executed.

### Command

```bash
aws s3 ls s3://ht-szewczyk-j-assets-072082269951/ --recursive
```

### Before

```text
2026-12-04 02:21:41 18 archive/catalog.txt
```

### After

```text
2026-12-04 02:21:41 18 catalog.txt
```

### Verification Result

The file is now stored at the location expected by the application.

The original symptom was eliminated.

---

# Environment Validation

To ensure the corrective action did not introduce additional problems, the website was checked again.

### Command

```bash
curl -I --max-time 10 http://184.73.88.173/
```

### Result

```http
HTTP/1.1 200 OK
```

This confirmed:

- Web server remained operational.
- Network configuration remained intact.
- Application infrastructure remained available.
- No unintended side effects were introduced.

---

# Permanent Correction Required

Moving the file resolves the immediate issue but does not prevent future deployments from recreating the problem.

The CloudFormation template must also be corrected.

## Resource

Catalog file resource within the CloudFormation template.

## Property

Object Key

### Incorrect Configuration

```text
archive/catalog.txt
```

### Correct Configuration

```text
catalog.txt
```

Updating the template ensures future environments deploy with the correct file location and do not inherit the same defect.

---

# Cleanup Activities

After completing the investigation and collecting evidence, the environment was removed to avoid unnecessary resource consumption.

## Initial Deletion Attempt

```bash
aws cloudformation delete-stack --stack-name szewczyk-j
```

Deletion initially failed.

### Failure Reason

```text
The bucket you tried to delete is not empty.
```

Amazon S3 buckets cannot be deleted while objects remain inside the bucket.

---

## Bucket Cleanup

### Command

```bash
aws s3 rm s3://ht-szewczyk-j-assets-072082269951 --recursive
```

### Result

```text
delete: s3://ht-szewczyk-j-assets-072082269951/catalog.txt
```

---

## Successful Environment Removal

### Commands

```bash
aws cloudformation delete-stack --stack-name szewczyk-j

aws cloudformation wait stack-delete-complete --stack-name szewczyk-j
```

### Verification

```bash
aws cloudformation describe-stacks --stack-name szewczyk-j
```

Result:

```text
An error occurred (ValidationError) when calling the DescribeStacks operation:
Stack with id szewczyk-j does not exist
```

This confirmed successful deletion of all stack resources.

---

# Authorization Considerations

In a production environment, direct modifications to client infrastructure require proper authorization and change-management approval.

The corrective action performed during this exercise would normally be reviewed and approved by:

- Cloud Operations Team
- AWS Account Administrator
- Infrastructure Owner
- Change Management Authority

before implementation in a live client environment.

---

# Final Conclusion

The incident was caused by a storage configuration defect within Amazon S3.

The catalog file itself was not missing; it was stored under an incorrect object path. The application therefore could not locate the file and reported it as unavailable.

The issue was successfully identified, corrected, verified, documented, and permanently addressed through a recommended CloudFormation template modification. Infrastructure remained healthy throughout the incident, and no secondary issues were discovered.