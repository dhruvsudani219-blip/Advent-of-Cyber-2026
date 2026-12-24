# Advent of Cyber 2026 – Day 23: IAM Home Alone

**Platform:** TryHackMe  
**Room Creator:** Tech with Jono  
**Category:** Cloud Security / AWS IAM / Access Control  
**Difficulty:** Easy

## 1. Room Overview

IAM Home Alone introduces AWS Identity and Access Management (IAM) through a practical cloud-security scenario.

In the room, Techo has locked down Wareville's Power Plant controls in an AWS account. McSkidy and Echo use a temporary AWS account and carefully scoped IAM roles to regain access.

The room demonstrates how to inspect IAM users, policies, and roles, assume roles using the AWS Console, access S3 objects, and execute a Lambda function.

The main lesson is understanding how cloud identities and permissions control access to AWS resources.

## 2. Learning Objectives

- Understand AWS IAM users, roles, and policies.
- Enumerate IAM permissions using the AWS Console.
- Understand the `sts:AssumeRole` permission.
- Inspect role trust relationships.
- Switch between IAM roles using the AWS Console.
- Read objects stored in an Amazon S3 bucket.
- Execute and test an AWS Lambda function.
- Understand the principle of Least Privilege.

## 3. Key Concepts Learned

### 3.1 AWS Identity and Access Management (IAM)

**AWS IAM** is a service that manages identities and permissions in Amazon Web Services.

It controls who can access AWS resources and what actions they are allowed to perform.

IAM helps administrators manage access securely instead of giving every user unrestricted permissions.

### 3.2 IAM Users

An IAM user represents an identity within an AWS account.

Users can have permissions through policies that determine which AWS services and resources they can access.

In this room, the provided temporary user was inspected to identify its permissions and discover which role it could assume.

### 3.3 IAM Policies

IAM policies are documents that define permissions.

They specify:

- **Effect:** Whether an action is allowed or denied.
- **Action:** What operation can be performed.
- **Resource:** Which AWS resource the permission applies to.

For example, the `sts:AssumeRole` action allows an identity to request temporary credentials for an IAM role, provided the relevant permissions and trust conditions allow it.

### 3.4 IAM Roles

An IAM role is an identity with a set of permissions that can be assumed by an authorised user or service.

Unlike a normal IAM user, a role is generally assumed when temporary access is required.

In this room, two separate roles were important:

| Role | Purpose |
|---|---|
| Audit Role | Read objects from the S3 bucket. |
| Ops Role | Access and execute the PowerPlantUnlock Lambda function. |

Each role provided different permissions for a specific task.

### 3.5 Trust Relationships

A role's trust policy defines **who or what is allowed to assume that role**.

It is different from the role's permission policy.

| Permission Policy | Trust Policy |
|---|---|
| Defines what the role can do. | Defines who can assume the role. |
| Controls access to AWS resources and actions. | Controls which identities can use the role. |

Both must be reviewed before assuming that a role can be used successfully.

### 3.6 AWS STS – AssumeRole

AWS Security Token Service (STS) provides temporary security credentials.

The `sts:AssumeRole` action allows an authorised identity to assume another IAM role.

After successfully assuming a role, the AWS session receives temporary permissions associated with that role.

This is useful when different tasks require different levels of access.

### 3.7 Amazon S3

Amazon Simple Storage Service (S3) is an AWS object storage service.

It stores data as objects inside containers called buckets.

In this room, the Audit Role was used to access an S3 bucket and read its stored objects.

The objects contained information required for the next stage of the investigation.

### 3.8 AWS Lambda

AWS Lambda is a serverless computing service that executes code without requiring users to manage servers.

A Lambda function can be invoked through the AWS Console, APIs, or other AWS services.

In this room, the `PowerPlantUnlock` function was tested using the console's **Test** feature.

An important lesson was that a successful Lambda execution does not necessarily mean the requested operation was successful.

The function's returned JSON must also be inspected.

### 3.9 Principle of Least Privilege

The Principle of Least Privilege means giving users, services, and applications only the permissions they need to perform their tasks.

For example:

- The Audit Role should only have the permissions required to read the relevant S3 objects.
- The Ops Role should only have the permissions required for its operational tasks.
- Unnecessary permissions should be removed.

This reduces the potential impact of compromised credentials or identities.

## 4. Practical Investigation

### Step 1: Access the AWS Environment

- Opened the room's **Cloud Details** section.
- Generated the temporary AWS environment.
- Used the provided credentials to log in to the AWS Console.
- Confirmed that the selected AWS region was `us-east-1`.

**Important:** AWS resources can be region-specific, so selecting the correct region is essential.

### Step 2: Enumerate IAM Users and Permissions

- Opened the IAM service.
- Inspected the available IAM users.
- Opened the provided user's Permissions section.
- Reviewed its attached policies.
- Identified the `sts:AssumeRole` permission and its target role.

This helped determine which role the temporary user was authorised to request.

### Step 3: Inspect the IAM Role

- Opened the IAM Roles section.
- Selected the discovered role.
- Reviewed its permission policies.
- Inspected its trust relationship.

This helped establish both what the role could access and which identities were trusted to assume it.

### Step 4: Assume the Audit Role

- Used the AWS Console's **Switch Role** feature.
- Assumed the Audit Role.
- Opened the Amazon S3 service.
- Selected the lab's S3 bucket.
- Opened or downloaded the available objects.

The objects contained an access code and information about the separate Ops Role.

### Step 5: Switch to the Ops Role

- Used **Switch Role** again.
- Assumed the Ops Role.
- Opened the AWS Lambda service.
- Located the `PowerPlantUnlock` function.

The Ops Role was used for the Lambda task rather than the S3 investigation.

### Step 6: Test the Lambda Function

- Opened the Lambda function.
- Created a test event containing empty JSON.
- Saved the event and selected **Test**.
- Inspected the returned JSON under the Details section.

The function executed, but its response indicated `ACCESS DENIED`.

This demonstrated that successful function execution at the AWS platform