<div align="center">
  <p><img src="../images/lc-logo-wordmark.png" alt="LearnCyber Academy wordmark"></p>
  <h1>Week 2 · Task 2 — Set Up Users &amp; Groups with Least Privilege</h1>
  <p><strong>LearnCyber Academy · Cloud Security Pilot</strong></p>
  <p>
    <svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" style="vertical-align: middle;"><path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"/></svg>
    Executed by <strong>Jeffrey Obi</strong> &nbsp;·&nbsp; 1st December, 2026
  </p>
  <p>
    <a href="./docs/task2-setup-users-groups-least-privilege.pdf">
      <svg xmlns="http://www.w3.org/2000/svg" width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" style="vertical-align: middle;"><path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/><polyline points="14 2 14 8 20 8"/><line x1="16" y1="13" x2="8" y2="13"/><line x1="16" y1="17" x2="8" y2="17"/></svg>
      <strong>Full Project Report (PDF)</strong>
    </a>
  </p>
  <p>
    <code>#CloudSecurity</code> <code>#AWS</code> <code>#IAM</code> <code>#LeastPrivilege</code> <code>#PolicySimulator</code> <code>#LabBoundary</code>
  </p>
</div>

---

## Disclaimer

This project was undertaken in response to a training prompt from the [**LearnCyber Academy**](https://lcacademy.uk/) **Cloud Security Pilot** programme for educational and exhibition purposes. All IAM users, groups, inline policies, and simulations were executed inside a temporarily provisioned virtual sandbox environment provided by LearnCyber. No real identities, production environments, or live customer workloads were modified. All screenshots are original evidence captured during execution.

---

## Overview & Justification

This project enforces the **Principle of Least Privilege** in AWS IAM. The starting state contained a single shared user group granting unrestricted administrative access (`"Action": "*"`, `"Resource": "*"`), allowing any member to delete buckets, alter IAM identities, or shut down servers.

That shared access is replaced with three scoped, role-based groups—**Developers**, **Auditors**, and **Support**—paired with one named user per role, a maximum permissions boundary (`LabBoundary`), zero long-lived credentials (no console passwords, no access keys), and explicit allow/deny validation in the IAM Policy Simulator. The legacy shared group and its customer managed policy (`kp-shared-full-access`) are deleted.

### Architecture

<p align="center">
  <img src="./images/task-2-project-architecture.png" alt="Task 2 IAM Project Architecture" width="800">
  <br>
  <em>IAM architecture showing retirement of the shared full-access group, role-based group inheritance, and permissions boundary enforcement.</em>
</p>

### IAM Design Matrix

| Identity / Group | Policy | Permissions Boundary | Credentials | Tags |
|---|---|---|---|---|
| `SharedGroupName` (retired) | `kp-shared-full-access` (`*` on `*`) | N/A | — | — |
| `Developers` / `kp-developer` | Inline: `developers-access` | `LabBoundary` | None | `Team=engineering`, `Owner=Jeffrey Obi` |
| `Auditors` / `kp-auditor` | Inline: `auditors-access` | `LabBoundary` | None | `Team=audit`, `Owner=Jeffrey Obi` |
| `Support` / `kp-support` | Inline: `support-access` | `LabBoundary` | None | `Team=support`, `Owner=Jeffrey Obi` |

---

## Implementation Summary

### Baseline Audit & Legacy Group Removal
The existing shared group policy was inspected first to establish the before-state baseline (`"Action": "*"`, `"Resource": "*"`). After migrating to scoped role groups and validating behaviour, the shared group and its customer managed policy `kp-shared-full-access` were deleted to prevent accidental reuse.

<p align="center">
  <img src="./images/step1-shared-group-policy.png" alt="Shared group full-access policy baseline" width="720">
  <br>
  <em>Baseline audit of the shared group showing unrestricted full administrative access.</em>
</p>

<p align="center">
  <img src="./images/step6-shared-group-policy-removed.png" alt="Shared group and policy removed" width="720">
  <br>
  <em>Legacy shared group and customer managed full-access policy removed.</em>
</p>

### Role-Based Groups & Inline Policies
Access is attached to groups rather than individual users so personnel changes only require updating group membership. Each group receives only the actions required for its function, with all unspecified actions denied by default.

- **Developers (`developers-access`):** Manage EC2 instance lifecycle (`DescribeInstances`, `StartInstances`, `StopInstances`, `RebootInstances`) and read-only access to the project bucket (`s3:ListBucket`, `s3:GetObject`). Write, delete, termination, and IAM changes are refused.
- **Auditors (`auditors-access`):** Read-only visibility across EC2 (`Describe*`), S3 (`ListAllMyBuckets`, `GetBucket*`, `ListBucket`), and IAM (`Get*`, `List*`). All mutating actions are refused.
- **Support (`support-access`):** Minimum operational recovery actions (`ec2:DescribeInstances`, `ec2:RebootInstances`). Start, stop, and terminate are refused.

<p align="center">
  <img src="./images/step3a-developers-group-with-access-policy.png" alt="Developers group inline policy" width="720">
  <br>
  <em>Developers group with inline policy for EC2 instance management and read-only bucket access.</em>
</p>

<p align="center">
  <img src="./images/step3b-auditors-group-with-access-policy.png" alt="Auditors group inline policy" width="720">
  <br>
  <em>Auditors group with inline read-only policy across EC2, S3, and IAM.</em>
</p>

<p align="center">
  <img src="./images/step3c-support-group-with-access-policy.png" alt="Support group inline policy" width="720">
  <br>
  <em>Support group with narrowly scoped describe and reboot permissions.</em>
</p>

<details>
<summary><strong>Inline Policy Definitions (JSON)</strong></summary>

#### Developers — `developers-access`
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ManageInstances",
      "Effect": "Allow",
      "Action": [
        "ec2:DescribeInstances",
        "ec2:StartInstances",
        "ec2:StopInstances",
        "ec2:RebootInstances"
      ],
      "Resource": "*"
    },
    {
      "Sid": "ListProjectBucket",
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "<ProjectBucketArn>"
    },
    {
      "Sid": "ReadProjectBucket",
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "<ProjectBucketArn>/*"
    }
  ]
}
```

#### Auditors — `auditors-access`
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadOnly",
      "Effect": "Allow",
      "Action": [
        "ec2:Describe*",
        "s3:ListAllMyBuckets",
        "s3:GetBucket*",
        "s3:ListBucket",
        "iam:Get*",
        "iam:List*"
      ],
      "Resource": "*"
    }
  ]
}
```

#### Support — `support-access`
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DescribeAndReboot",
      "Effect": "Allow",
      "Action": [
        "ec2:DescribeInstances",
        "ec2:RebootInstances"
      ],
      "Resource": "*"
    }
  ]
}
```
</details>

### Named Users, Boundaries & Traceability
Three named IAM users (`kp-developer`, `kp-auditor`, `kp-support`) were created without console access and without access keys. Each user is assigned to its matching group, constrained by the `LabBoundary` permissions boundary, and tagged with `Team` and `Owner` for audit traceability.

<p align="center">
  <img src="./images/step4-users-list.png" alt="IAM users list with groups, boundaries, and tags" width="720">
  <br>
  <em>Named IAM users mapped to role groups, protected by permissions boundaries and ownership tags.</em>
</p>

### Policy Simulator Validation
Each role was tested in the IAM Policy Simulator to prove both intended allow results and out-of-scope deny results without issuing live credentials.

| User | Allowed Action Tested | Denied Action Tested |
|---|---|---|
| `kp-developer` | `ec2:StopInstances` (`SampleInstanceArn`) | `s3:PutObject` (`<ProjectBucketArn>/report.csv`) |
| `kp-auditor` | `ec2:DescribeInstances` | `ec2:TerminateInstances` |
| `kp-support` | `ec2:RebootInstances` | `ec2:StopInstances` |

<p align="center">
  <img src="./images/step5a-kp-developer-policy-simulator-1.png" alt="kp-developer StopInstances allowed" width="720">
  <br>
  <em>Policy Simulator confirming kp-developer is allowed to stop EC2 instances.</em>
</p>

<p align="center">
  <img src="./images/step5b-kp-developer-policy-simulator-2.png" alt="kp-developer PutObject denied" width="720">
  <br>
  <em>Policy Simulator confirming kp-developer is denied S3 PutObject access.</em>
</p>

<p align="center">
  <img src="./images/step5c-kp-auditor-policy-simulator-1.png" alt="kp-auditor simulator result" width="720">
  <br>
  <em>Policy Simulator verification for kp-auditor read-only access versus mutating actions.</em>
</p>

<p align="center">
  <img src="./images/step5d-kp-support-policy-simulator-1.png" alt="kp-support simulator result" width="720">
  <br>
  <em>Policy Simulator verification for kp-support reboot allowance versus stop denial.</em>
</p>

---

## Access Review Note

### Before-and-After Access Table

| Identity / Group | Before | After | Permissions Boundary |
|---|---|---|---|
| Shared group (`SharedGroupName`) | Full access (`Action: *`, `Resource: *`) on all AWS services | **Deleted** (group and `kp-shared-full-access` policy removed) | N/A |
| Developers (`kp-developer`) | Inherited full access via shared group | EC2 instance management (`Describe`, `Start`, `Stop`, `Reboot`) + read-only project bucket (`ListBucket`, `GetObject`) | `LabBoundary` |
| Auditors (`kp-auditor`) | Inherited full access via shared group | Read-only across EC2 (`Describe*`), S3 (`ListAllMyBuckets`, `GetBucket*`, `ListBucket`), and IAM (`Get*`, `List*`) | `LabBoundary` |
| Support (`kp-support`) | Inherited full access via shared group | EC2 `DescribeInstances` and `RebootInstances` only | `LabBoundary` |

### Role Justifications

- **Developers (`kp-developer`):** Requires instance lifecycle control to deploy and troubleshoot workloads and read-only bucket access for artifacts/configuration. Object writes/deletes, instance termination, and IAM management are refused.
- **Auditors (`kp-auditor`):** Requires read-only inventory and configuration visibility across EC2, S3, and IAM for compliance reviews. All write, delete, and execution actions are refused.
- **Support (`kp-support`):** Requires instance state inspection and reboot as a first-line recovery action. Start, stop, terminate, and broader service access are refused.

---

## Results & Achievements

- Audited the legacy shared full-access group (`"Action": "*"`, `"Resource": "*"`) as the before-state baseline.
- Created three role-based groups (`Developers`, `Auditors`, `Support`) with dedicated inline least-privilege policies.
- Provisioned three named users (`kp-developer`, `kp-auditor`, `kp-support`) with no console sign-in and no access keys.
- Applied the `LabBoundary` permissions boundary and `Team` / `Owner` tags to all three users.
- Verified intended allow and deny outcomes for every role using the IAM Policy Simulator.
- Removed the shared full-access group and deleted the `kp-shared-full-access` customer managed policy.
- Produced a complete access review note mapping before/after states and role justifications.

### Conclusion

The high-risk shared full-access group was replaced with scoped, role-based IAM access backed by default-deny policies, named users without long-lived credentials, a permissions boundary, and simulator evidence. Access is now traceable, auditable, and aligned with least privilege.

---

## Evidence Index

| File | Step | Description |
|---|---|---|
| [`task-2-project-architecture.png`](./images/task-2-project-architecture.png) | Arch | IAM group, user, and boundary relationship diagram |
| [`step1-shared-group-policy.png`](./images/step1-shared-group-policy.png) | 1 | Baseline shared group full-access policy JSON |
| [`step3a-developers-group-with-access-policy.png`](./images/step3a-developers-group-with-access-policy.png) | 3 | Developers group inline policy (`developers-access`) |
| [`step3b-auditors-group-with-access-policy.png`](./images/step3b-auditors-group-with-access-policy.png) | 3 | Auditors group inline policy (`auditors-access`) |
| [`step3c-support-group-with-access-policy.png`](./images/step3c-support-group-with-access-policy.png) | 3 | Support group inline policy (`support-access`) |
| [`step4-users-list.png`](./images/step4-users-list.png) | 4 | IAM users list with group membership, boundary, and tags |
| [`step5a-kp-developer-policy-simulator-1.png`](./images/step5a-kp-developer-policy-simulator-1.png) | 5 | `kp-developer`: `ec2:StopInstances` allowed |
| [`step5b-kp-developer-policy-simulator-2.png`](./images/step5b-kp-developer-policy-simulator-2.png) | 5 | `kp-developer`: `s3:PutObject` denied |
| [`step5c-kp-auditor-policy-simulator-1.png`](./images/step5c-kp-auditor-policy-simulator-1.png) | 5 | `kp-auditor`: read-only allowed vs. terminate denied |
| [`step5d-kp-support-policy-simulator-1.png`](./images/step5d-kp-support-policy-simulator-1.png) | 5 | `kp-support`: reboot allowed vs. stop denied |
| [`step6-shared-group-policy-removed.png`](./images/step6-shared-group-policy-removed.png) | 6 | Shared group and `kp-shared-full-access` policy deleted |

---

<div align="center">
  <p>
    <a href="./docs/task2-setup-users-groups-least-privilege.pdf">
      <svg xmlns="http://www.w3.org/2000/svg" width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" style="vertical-align: middle;"><path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/><polyline points="14 2 14 8 20 8"/></svg>
      <strong>View Full Detailed Report (PDF)</strong>
    </a>
  </p>
</div>
