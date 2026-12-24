<div align="center">
  <p><img src="../images/lc-logo-wordmark.png" alt="LearnCyber wordmark" style="display: block; margin: 0 auto;"></p>
  <h1>Week 1 · Task 1 — Launch &amp; Secure a Web Server</h1>
  <p><strong>LearnCyber Academy · Cloud Security Pilot</strong></p>
  <p>Executed by <strong>Jeffrey Obi</strong> · 26th November, 2026</p>
  <p>
    <a href="./docs/Cloud%20Security%20Pilot%20Week%201%2C%20Task%201%20%E2%80%94%20Launch%20%26%20Secure%20a%20Web%20Server.pdf"><strong>📄 Full Project Report (PDF)</strong></a>
  </p>
  <p>
    <code>#CloudSecurity</code> <code>#AWS</code> <code>#EC2</code> <code>#NetworkSecurity</code> <code>#SessionManager</code> <code>#IAM</code> <code>#LeastPrivilege</code>
  </p>
</div>

---

## Disclaimer

This project was completed as part of the [**LearnCyber Academy Cloud Security Pilot**](https://lcacademy.uk/) training programme for educational and portfolio purposes. All security configurations and deployments were performed inside a temporarily provisioned AWS sandbox environment provided by LearnCyber. No real production environments, customer data, or live attack targets were involved. All screenshots are original evidence captured during execution.

---

## Overview

**Ticket KP-101** required a test landing page reachable over the public web, hardened so that it could not be administered from the internet, and tagged for ownership and cost allocation.

The solution provisions a single Amazon Linux `t3.micro` EC2 instance (`kp-101-web`) in a public subnet with no SSH key pair. Public HTTP access is permitted on TCP port 80, while inbound SSH (TCP port 22) is removed. Administrative access is handled exclusively through **AWS Systems Manager Session Manager** using an attached IAM instance profile—providing logged, IAM-controlled shell access without exposing an inbound admin port. Apache (`httpd`) and the landing page are bootstrapped via EC2 user data, and resource tags satisfy finance and operational governance.

---

## Project Architecture

<div align="center">
  <img src="./images/task-1-project-architecture.png" alt="KP-101 Architecture Diagram" width="800">
  <p><em>Figure 1: Public HTTP ingress, blocked SSH, and outbound Session Manager management path.</em></p>
</div>

*(Note: adjust `project-architecture.png` if your architecture diagram uses a different filename inside `./images/`.)*

### Design Summary

| Component | Configuration | Security Rationale |
|---|---|---|
| **EC2 Instance** | `kp-101-web` (`t3.micro`, Amazon Linux, no key pair) | Removes SSH key dependency and long-lived credential risk |
| **Network** | VPC `vpc-09f3225d76139f47a`, Subnet `subnet-02b2846f43541b1d6`, auto-assign public IPv4 | Provides public reachability for the landing page only |
| **Security Group** | `sg-04512167b818e5053` — inbound TCP 80 allowed, TCP 22 removed | Public web access allowed; remote admin ports closed |
| **IAM Instance Profile** | `lab-web-pn7e3860qjh6k4p0ry5pb3n82n8k1r6d` | Enables Session Manager management and session logging |
| **Bootstrap (User Data)** | Installs/starts `httpd`, writes `index.html` | Consistent, repeatable first-boot configuration |
| **Governance Tags** | `Name`, `Owner`, `Environment=test`, `Ticket=KP-101` | Ownership traceability and finance cost allocation |

---

## Implementation Summary

### 1. Instance Provisioning & Network Placement
The EC2 launch configuration was set to Amazon Linux (`t3.micro`), named `kp-101-web`, with **Proceed without a key pair** selected. The instance was placed in `vpc-09f3225d76139f47a` / `subnet-02b2846f43541b1d6` with auto-assign public IPv4 enabled and attached to existing security group `sg-04512167b818e5053`.

<p align="center">
  <img src="./images/step2-ec2-launch-summary.png" alt="EC2 launch summary" width="700"><br>
  <em>EC2 launch configuration: kp-101-web, Amazon Linux, t3.micro, no key pair.</em>
</p>

<p align="center">
  <img src="./images/step3-ec2-network-settings.png" alt="EC2 network settings" width="700"><br>
  <em>Network settings: target VPC, public subnet, auto-assigned public IPv4, and security group.</em>
</p>

### 2. Bootstrapping, Instance Profile & Web Verification
The IAM instance profile `lab-web-pn7e3860qjh6k4p0ry5pb3n82n8k1r6d` was attached via **Advanced details**, and user data installed Apache, wrote the personalized `KP-101` page to `/var/www/html/index.html`, and enabled `httpd`. After launch, the public IPv4 endpoint was loaded in a browser over HTTP to confirm the page served correctly.

<p align="center">
  <img src="./images/step4a-instance-details-iam-instance-profile.png" alt="IAM instance profile attached" width="700"><br>
  <em>IAM instance profile attached to kp-101-web.</em>
</p>

<p align="center">
  <img src="./images/step4b-instance-details-user-data-script.png" alt="User data script" width="700"><br>
  <em>User data script installing httpd and publishing the KP-101 landing page.</em>
</p>

<p align="center">
  <img src="./images/step4c-instance-summary.png" alt="Instance summary" width="700"><br>
  <em>Instance summary showing running state and configuration.</em>
</p>

<p align="center">
  <img src="./images/step4d-browser-page.png" alt="Landing page in browser" width="700"><br>
  <em>Landing page verified in browser over public IPv4 (HTTP).</em>
</p>

### 3. Passwordless Administration via Session Manager
Administrative access was verified through **EC2 Connect → Session Manager**. Inside the session, `systemctl status httpd` confirmed Apache was `active (running)`, proving backend access works without SSH or inbound port 22.

<p align="center">
  <img src="./images/step5-session-manager-status.png" alt="Session Manager httpd status" width="700"><br>
  <em>Session Manager terminal confirming httpd active (running).</em>
</p>

### 4. Closing the Admin Door (SSH Removal)
Security group `sg-04512167b818e5053` initially permitted TCP 22 from `0.0.0.0/0`. That rule was deleted while preserving inbound HTTP (TCP 80), eliminating internet-facing administrative exposure.

<p align="center">
  <img src="./images/step6a-inbound-rules-before.png" alt="Inbound rules before" width="700"><br>
  <em>Inbound rules before hardening: TCP 22 and TCP 80 open.</em>
</p>

<p align="center">
  <img src="./images/step6b-inbound-rules-after.png" alt="Inbound rules after" width="700"><br>
  <em>Inbound rules after hardening: TCP 22 removed, TCP 80 retained.</em>
</p>

### 5. Cost Allocation & Ownership Tagging
Four tags were applied to `kp-101-web` for finance and operational traceability: `Name = kp-101-web`, `Owner = Jeffrey Obi`, `Environment = test`, and `Ticket = KP-101`.

<p align="center">
  <img src="./images/step7-instance-tags.png" alt="Instance tags" width="700"><br>
  <em>Final resource tags on kp-101-web.</em>
</p>

---

## Change Record & Residual Risk

> **Change Record — KP-101 Secure Test Web Server**  
> Launched an Amazon Linux `t3.micro` EC2 instance (`kp-101-web`) in `vpc-09f3225d76139f47a` (`subnet-02b2846f43541b1d6`) with a public IPv4 address and no SSH key pair. Attached IAM instance profile `lab-web-pn7e3860qjh6k4p0ry5pb3n82n8k1r6d` for Session Manager access and used user data to install Apache `httpd` and publish the KP-101 landing page. Removed inbound TCP 22 (`0.0.0.0/0`) from `sg-04512167b818e5053` while retaining TCP 80. Verified page reachability in a browser, confirmed `httpd` active via Session Manager, and applied four governance tags (`Name`, `Owner`, `Environment`, `Ticket`).
>
> **Residual risk:** The site is served over HTTP without TLS, and it shares an existing security group. Production deployment would add HTTPS/TLS termination and tighter egress controls.

---

## Results & Achievements

- Provisioned `kp-101-web` (`t3.micro`, Amazon Linux) without an SSH key pair.
- Placed the instance in the designated VPC/public subnet with public IPv4 enabled and `sg-04512167b818e5053` attached.
- Attached IAM instance profile for Session Manager and bootstrapped Apache `httpd` via user data.
- Confirmed the personalized KP-101 page loads in a browser and `httpd` is `active (running)`.
- Removed inbound SSH (TCP 22) while keeping HTTP (TCP 80) available.
- Applied `Name`, `Owner`, `Environment`, and `Ticket` tags for ownership and cost tracking.

---

## Evidence Index

| File | Step | Description |
|---|---|---|
| [`step2-ec2-launch-summary.png`](./images/step2-ec2-launch-summary.png) | 2 | Launch form: name, AMI, instance type, no key pair |
| [`step3-ec2-network-settings.png`](./images/step3-ec2-network-settings.png) | 3 | VPC, subnet, public IPv4, existing security group |
| [`step4a-instance-details-iam-instance-profile.png`](./images/step4a-instance-details-iam-instance-profile.png) | 4 | IAM instance profile attached |
| [`step4b-instance-details-user-data-script.png`](./images/step4b-instance-details-user-data-script.png) | 4 | User data script |
| [`step4c-instance-summary.png`](./images/step4c-instance-summary.png) | 4 | Instance summary |
| [`step4d-browser-page.png`](./images/step4d-browser-page.png) | 4 | Landing page served in browser |
| [`step5-session-manager-status.png`](./images/step5-session-manager-status.png) | 5 | Session Manager + `systemctl status httpd` |
| [`step6a-inbound-rules-before.png`](./images/step6a-inbound-rules-before.png) | 6 | Inbound rules before removing SSH |
| [`step6b-inbound-rules-after.png`](./images/step6b-inbound-rules-after.png) | 6 | Inbound rules after removing SSH |
| [`step7-instance-tags.png`](./images/step7-instance-tags.png) | 7 | Resource tags on `kp-101-web` |

---

<div align="center">
  <p><a href="./docs/Cloud%20Security%20Pilot%20Week%201%2C%20Task%201%20%E2%80%94%20Launch%20%26%20Secure%20a%20Web%20Server.pdf"><strong>📄 View Full Detailed Report (PDF)</strong></a></p>
</div>
