<div align="center">
  <p><img src="../images/lc-logo-wordmark.png" alt="LearnCyber Academy wordmark"></p>
  <h1>Week 3 · Task 3 — Build a Two-Tier Network</h1>
  <p><strong>LearnCyber Academy · Cloud Security Pilot</strong></p>
  <p>
    <svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" style="vertical-align: middle;"><path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"/></svg>
    Executed by <strong>Jeffrey Obi</strong> &nbsp;·&nbsp; 6th December, 2026
  </p>
  <p>
    <a href="./docs/task3-build-a-two-tier-network.pdf">
      <svg xmlns="http://www.w3.org/2000/svg" width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" style="vertical-align: middle;"><path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/><polyline points="14 2 14 8 20 8"/><line x1="16" y1="13" x2="8" y2="13"/><line x1="16" y1="17" x2="8" y2="17"/></svg>
      <strong>Full Project Report (PDF)</strong>
    </a>
  </p>
  <p>
    <code>#CloudSecurity</code> <code>#AWS</code> <code>#Networking</code> <code>#TwoTierVPC</code> <code>#SubnetIsolation</code>
  </p>
  <p>
    <img src="https://img.shields.io/badge/CloudSecurity-AWS-232F3E?style=flat-square&logo=amazonaws&logoColor=white" alt="AWS Cloud Security">
    <img src="https://img.shields.io/badge/Networking-Two_Tier_VPC-3F8624?style=flat-square" alt="Two Tier VPC">
    <img src="https://img.shields.io/badge/Isolation-Public_%2F_Private-FF9900?style=flat-square" alt="Public Private Isolation">
    <img src="https://img.shields.io/badge/Teardown-Cost_Aware-DD344C?style=flat-square" alt="Cost Aware Teardown">
  </p>
</div>

---

## Disclaimer

This project was undertaken in response to a training prompt from the [**LearnCyber Academy**](https://lcacademy.uk/) **Cloud Security Pilot** programme for educational and exhibition purposes. All network creations, routing configurations, security groups, and EC2 deployments were performed inside a temporarily provisioned virtual sandbox environment provided by LearnCyber. No real production environments, identities, or customer workloads were modified. All screenshots are original evidence captured during execution.

---

## Overview & Justification

This project builds a two-tier AWS network for **Kente Pay** from an empty account, separating a public-facing web tier from a private payment API tier.

The architecture provisions a custom VPC (`kp-103-vpc`) split into `public-web` and `private-app` subnets in the same Availability Zone. An Internet Gateway (`kp-103-igw`) provides outbound/inbound internet routing exclusively to the public route table associated with `public-web`, while the main/private route table retains only local VPC routing. Security-group chaining ensures `kp-app` accepts TCP port 8080 traffic solely from instances wearing the `web` security group. A temporary NAT Gateway (`kp-103-nat`) proves outbound-only internet connectivity for the private tier before being deleted along with its Elastic IP to prevent ongoing charges.

### Architecture

<p align="center">
  <img src="./images/task-3-project-architecture.png" alt="Task 3 Two-Tier Network Architecture" width="800">
  <br>
  <em>Two-tier VPC architecture (10.0.0.0/16) showing public HTTP ingress via the Internet Gateway, local-only private routing, security-group-chained port 8080 access to the payment API, temporary NAT gateway, and Session Manager administration without an open admin port.</em>
</p>

### Network Design Matrix

| Component | Configuration | Security / Isolation Role |
|---|---|---|
| **VPC** | `kp-103-vpc` (`10.0.0.0/16`) | Primary network boundary |
| **Public Subnet** | `public-web` (`10.0.1.0/24`) | Hosts internet-facing web tier (`kp-web`) and temporary NAT |
| **Private Subnet** | `private-app` (`10.0.2.0/24`) | Hosts isolated payment API tier (`kp-app`) with no public IP |
| **Internet Gateway** | `kp-103-igw` | Attached to VPC; routed only from `public` route table |
| **Route Tables** | `public` (`0.0.0.0/0` → `kp-103-igw`); `private` (local only) | Restricts internet path to public subnet exclusively |
| **Security Groups** | `web` (TCP 80 from `0.0.0.0/0`); `app` (TCP 8080 from `web` SG) | Stateful tier-to-tier micro-segmentation |
| **Administration** | Session Manager via IAM instance profile on `kp-web` | Logged back-end access with no inbound SSH port |

---

## Implementation Summary

### 1. VPC & Subnet Segmentation
A custom VPC (`kp-103-vpc`) was created and split into two subnets in the same Availability Zone: `public-web` (`10.0.1.0/24`) and `private-app` (`10.0.2.0/24`).

<p align="center">
  <img src="./images/1-vpc-subnets.png" alt="VPC subnets list" width="720">
  <br>
  <em>Custom VPC subnets showing public-web and private-app CIDR blocks.</em>
</p>

### 2. Internet Gateway & Route Table Separation
An Internet Gateway (`kp-103-igw`) was attached to `kp-103-vpc`. The main route table was renamed `private` with no internet route, while a new `public` route table routes `0.0.0.0/0` to `kp-103-igw` and is explicitly associated only with `public-web`. Consequently, `private-app` remains implicitly associated with the local-only `private` route table.

<p align="center">
  <img src="./images/2a-public-route-table-showing-route.png" alt="Public route table route" width="720">
  <br>
  <em>Public route table routing 0.0.0.0/0 to Internet Gateway kp-103-igw.</em>
</p>

<p align="center">
  <img src="./images/2b-public-route-table-public-web-subnet.png" alt="Public route table subnet association" width="720">
  <br>
  <em>Public route table associated exclusively with public-web.</em>
</p>

<p align="center">
  <img src="./images/2c-private-route-table-showing-no-route.png" alt="Private route table no internet route" width="720">
  <br>
  <em>Private (main) route table containing only local VPC routing.</em>
</p>

<p align="center">
  <img src="./images/2d-private-route-table-private-app-subnet.png" alt="Private route table subnet association" width="720">
  <br>
  <em>private-app subnet implicitly inheriting the local-only private route table.</em>
</p>

### 3. Stateful Security Groups & Security-Group Chaining
Two security groups were created in `kp-103-vpc`. The `web` group allows inbound HTTP (TCP 80) from `0.0.0.0/0`. The `app` group allows inbound Custom TCP 8080 sourced strictly from the `web` security group ID, enabling dynamic IP-independent tier isolation.

<p align="center">
  <img src="./images/3a-web-security-inbound-rules.png" alt="Web security group inbound rules" width="720">
  <br>
  <em>Web security group allowing inbound HTTP port 80 from anywhere.</em>
</p>

<p align="center">
  <img src="./images/3b-app-security-inbound-rules.png" alt="App security group inbound rules" width="720">
  <br>
  <em>App security group allowing TCP port 8080 exclusively from the web security group.</em>
</p>

### 4. Public Web & Private App Instance Deployment
The `kp-web` instance (`t3.micro`) was launched in `public-web` with auto-assigned public IPv4, the `web` security group, and an IAM instance profile for Session Manager. The `kp-app` instance (`t3.micro`) was launched in `private-app` with public IPv4 disabled, only the `app` security group, and base64 user data starting a test listener on port 8080.

<p align="center">
  <img src="./images/4-web-instance-summary.png" alt="kp-web instance summary" width="720">
  <br>
  <em>kp-web instance summary showing public-web placement, public IPv4 address, and web security group.</em>
</p>

<p align="center">
  <img src="./images/5-app-instance-summary.png" alt="kp-app instance summary" width="720">
  <br>
  <em>kp-app instance summary showing private-app placement, private-only IP addressing, and app security group.</em>
</p>

### 5. Private Isolation Verification
From `kp-web` via Session Manager, `curl` to `kp-app`’s private address on port 8080 returned `Kente Pay payment API: test listener`. Attempting to reach the same private address from an external browser timed out, confirming the payment API is unreachable from outside the VPC.

<p align="center">
  <img src="./images/6a-web-instance-curl-output.png" alt="curl output from web instance" width="720">
  <br>
  <em>Session Manager terminal on kp-web confirming connectivity to the payment API listener on port 8080.</em>
</p>

<p align="center">
  <img src="./images/6b-browser-timed-out.png" alt="Browser timeout on private IP" width="720">
  <br>
  <em>External browser failing to reach kp-app private IP, proving private tier isolation.</em>
</p>

### 6. Temporary NAT Gateway Validation & Cost-Aware Teardown
A temporary public NAT Gateway (`kp-103-nat`) and Elastic IP were provisioned in `public-web` and added to the `private` route table to prove outbound-only internet access from `kp-app` (`curl https://aws.amazon.com`). After verification, the private NAT route was removed, the NAT Gateway was deleted, and the Elastic IP was released.

<p align="center">
  <img src="./images/7a-private-route-table-showing-route.png" alt="Temporary private NAT route" width="720">
  <br>
  <em>Private route table temporarily routing 0.0.0.0/0 to kp-103-nat for outbound validation.</em>
</p>

<p align="center">
  <img src="./images/7b-app-server-session-manager-output.png" alt="Outbound HTTPS test from kp-app" width="720">
  <br>
  <em>Session Manager terminal on kp-app confirming outbound HTTPS connectivity via NAT Gateway.</em>
</p>

<p align="center">
  <img src="./images/7c-delete-nat-gateway-1.png" alt="NAT Gateway deletion confirmation" width="720">
  <br>
  <em>Initiating deletion of the billable NAT Gateway kp-103-nat.</em>
</p>

<p align="center">
  <img src="./images/7d-delete-nat-gateway-2.png" alt="NAT Gateway deleted state" width="720">
  <br>
  <em>NAT Gateway confirmed deleted.</em>
</p>

<p align="center">
  <img src="./images/7e-release-elastic-ip.png" alt="Elastic IP released" width="720">
  <br>
  <em>Temporary Elastic IP released to eliminate idle billing.</em>
</p>

### 7. Traffic Flow Table

| Source | Destination | Port | Reason |
|---|---|---|---|
| Internet (`0.0.0.0/0`) | `kp-web` | TCP 80 | Customers load the website |
| `kp-web` (`web` Security Group) | `kp-app` (`app` Security Group) | TCP 8080 | Web tier calls the payment API over the private network |
| `kp-app` | Internet (via NAT Gateway, temporary) | TCP 443 | Outbound updates/test request; NAT deleted after verification |
| Session Manager (AWS) | `kp-web` | TCP 443 (outbound from instance) | Administrative shell without inbound SSH |

---

## Results & Achievements

- Created custom VPC `kp-103-vpc` with `public-web` and `private-app` subnets in the same Availability Zone.
- Attached Internet Gateway `kp-103-igw` and configured `0.0.0.0/0` routing only in the `public` route table associated with `public-web`.
- Maintained a local-only `private` (main) route table implicitly associated with `private-app`.
- Configured `web` security group for inbound HTTP 80 and `app` security group for inbound TCP 8080 exclusively from `web`.
- Deployed `kp-web` in `public-web` with public IPv4, `web` security group, and Session Manager instance profile.
- Deployed `kp-app` in `private-app` with no public IPv4, `app` security group, and a port 8080 test listener via user data.
- Verified private-to-web API connectivity (`curl` listener banner) and external isolation (browser timeout).
- Validated temporary outbound internet access from `kp-app` through NAT Gateway `kp-103-nat`.
- Removed the temporary NAT route, deleted `kp-103-nat`, and released its Elastic IP.
- Documented all allowed traffic flows in the traffic-flow table.

### Conclusion

The two-tier network is deployed and verified. Only the web tier is reachable from the internet, while the payment API tier is isolated by both subnet routing and the absence of a public IP, accepting port 8080 traffic only from the `web` security group. Temporary NAT validation confirmed outbound-only access for the private tier before all billable NAT resources were removed.

---

## Evidence Index

| File | Step | Description |
|---|---|---|
| [`task-3-project-architecture.png`](./images/task-3-project-architecture.png) | Arch | Two-tier VPC architecture diagram |
| [`1-vpc-subnets.png`](./images/1-vpc-subnets.png) | 1 | Subnets list for `kp-103-vpc` (`public-web`, `private-app`) |
| [`2a-public-route-table-showing-route.png`](./images/2a-public-route-table-showing-route.png) | 2 | `public` route table showing `0.0.0.0/0` → `kp-103-igw` |
| [`2b-public-route-table-public-web-subnet.png`](./images/2b-public-route-table-public-web-subnet.png) | 2 | `public` route table subnet association (`public-web`) |
| [`2c-private-route-table-showing-no-route.png`](./images/2c-private-route-table-showing-no-route.png) | 2 | `private` route table with no internet route |
| [`2d-private-route-table-private-app-subnet.png`](./images/2d-private-route-table-private-app-subnet.png) | 2 | `private-app` under Subnets without explicit associations |
| [`3a-web-security-inbound-rules.png`](./images/3a-web-security-inbound-rules.png) | 3 | `web` SG inbound rules: HTTP 80 from `0.0.0.0/0` |
| [`3b-app-security-inbound-rules.png`](./images/3b-app-security-inbound-rules.png) | 3 | `app` SG inbound rules: TCP 8080 from `web` SG |
| [`4-web-instance-summary.png`](./images/4-web-instance-summary.png) | 4 | `kp-web` summary: `public-web`, public IP, `web` SG, IAM profile |
| [`5-app-instance-summary.png`](./images/5-app-instance-summary.png) | 5 | `kp-app` summary: `private-app`, no public IP, `app` SG |
| [`6a-web-instance-curl-output.png`](./images/6a-web-instance-curl-output.png) | 6 | Terminal on `kp-web` showing `curl` listener response |
| [`6b-browser-timed-out.png`](./images/6b-browser-timed-out.png) | 6 | Browser timeout proving private IP unreachable externally |
| [`7a-private-route-table-showing-route.png`](./images/7a-private-route-table-showing-route.png) | 7 | Temporary NAT route in `private` route table |
| [`7b-app-server-session-manager-output.png`](./images/7b-app-server-session-manager-output.png) | 7 | Terminal on `kp-app` showing outbound HTTPS `HTTP/1.1 200` output |
| [`7c-delete-nat-gateway-1.png`](./images/7c-delete-nat-gateway-1.png) | 7 | NAT Gateway deletion confirmation |
| [`7d-delete-nat-gateway-2.png`](./images/7d-delete-nat-gateway-2.png) | 7 | NAT Gateway deleted state |
| [`7e-release-elastic-ip.png`](./images/7e-release-elastic-ip.png) | 7 | Elastic IP released |

---

<div align="center">
  <p>
    <a href="./docs/task3-build-a-two-tier-network.pdf">
      <svg xmlns="http://www.w3.org/2000/svg" width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" style="vertical-align: middle;"><path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/><polyline points="14 2 14 8 20 8"/></svg>
      <strong>View Full Detailed Report (PDF)</strong>
    </a>
  </p>
</div>
