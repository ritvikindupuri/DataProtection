# AWS Log Security: Automated PII Masking & Data Protection

## Executive Summary

This project implements a secure, compliance-ready logging pipeline on AWS that automatically detects and masks sensitive information (PII) at the point of ingestion. By leveraging Amazon CloudWatch Logs Data Protection Policies, the system ensures that sensitive fields—specifically IP addresses in this demonstration—are redacted in real-time before they are stored or viewed by standard operators.

The workflow enforces a strict "Least Privilege" visibility model: standard users see only redacted logs (e.g., `***.***.***.***`), while authorized security auditors can temporarily unmask data for forensic investigations. This architecture decouples operational observability from sensitive data access, eliminating the need for custom parsing functions or third-party logging sidecars.

---

## Technology Stack

* **Observability:** Amazon CloudWatch Logs, CloudWatch Agent, Data Protection Policies
* **Compute & OS:** Amazon EC2, Amazon Linux 2023, NGINX Web Server
* **Security:** AWS IAM (Role-Based Access Control for `logs:Unmask`)
* **Automation:** Bash Scripting (Traffic Generation), Systemd

---

## Architecture & Workflow

The following diagram illustrates the secure logging lifecycle. Data flows from the source web server through the CloudWatch Agent, where it is immediately subjected to a Data Protection Policy upon ingestion. Access to the stored data is then bifurcated based on IAM permissions.

<p align="center">
  <img src=".assets/Architecture Diagram.png" alt="Architecture Diagram" width="800"/>
  <br>
  <b>Figure 1: High-Level Architecture</b>
  <br><br>
  The pipeline demonstrates the "Forward-Only" masking capability of CloudWatch. Raw logs are generated at the source (EC2), but the Data Protection Policy acts as a gateway, masking sensitive identifiers before they are visible in the console. Two distinct viewing paths are shown: the Standard User view (masked) and the Privileged Auditor view (unmasked capability).
</p>

---

## Implementation Phases

### Phase 1: Log Source & Ingestion Configuration

The foundation of the project is a Linux-based web server (NGINX) running on EC2. I configured the **Unified CloudWatch Agent** to tail the `/var/log/nginx/access.log` file and push events to a specific CloudWatch Log Group.

<p align="center">
  <img src=".assets/Ngnix Logs with IP.png" alt="Nginx Logs with IP" width="800"/>
  <br>
  <b>Figure 2: Source Telemetry Verification</b>
  <br><br>
  Verifying the raw data generation on the EC2 instance. The screenshot shows the CloudWatch Agent running as a system service and capturing raw NGINX access logs containing real IP addresses (e.g., `45.33.32.156`), confirming that the data is unmasked at the source.
</p>

### Phase 2: Data Protection Policy

To secure the data, I attached a **Data Protection Policy** to the log group. I configured the policy to target the managed data identifier for `IpAddress`. This instructs CloudWatch to scan every incoming log event using pattern matching and audit logic to identify and mask IPs.

<p align="center">
  <img src=".assets/Data Protection Policy config.png" alt="Data Protection Policy config" width="800"/>
  <br>
  <b>Figure 3: Policy Configuration</b>
  <br><br>
  The CloudWatch console view of the active Data Protection Policy. It confirms that the policy is active ("Status: On") and is specifically configured to target `IpAddress` identifiers for masking/auditing.
</p>

### Phase 3: Traffic Generation & Masking Validation

To test the efficacy of the policy, I developed a custom bash script (`generate-nginx-traffic`) to simulate diverse web request patterns with varying client IP addresses.

<p align="center">
  <img src=".assets/New Log traffic.png" alt="New Log traffic" width="800"/>
  <br>
  <b>Figure 4: Simulated Traffic Generation</b>
  <br><br>
  Executing the traffic simulation script on the server. This script generates standard NGINX log formats with randomized IPs, creating a stream of sensitive data to test the ingestion pipeline's masking capabilities.
</p>

Prior to applying the policy, log data (such as the simulated traffic) would appear in cleartext.

<p align="center">
  <img src=".assets/Logs before masking.png" alt="Logs before masking" width="800"/>
  <br>
  <b>Figure 5: Baseline Visibility (Unprotected)</b>
  <br><br>
  A view of the log stream before the Data Protection Policy was enforced (or identifying historical unmasked data). IP addresses are fully visible, representing the compliance risk this project aims to mitigate.
</p>

Once the policy is active, all new incoming log events are automatically redacted.

<p align="center">
  <img src=".assets/Masked Logs.png" alt="Masked Logs" width="800"/>
  <br>
  <b>Figure 6: Protected Log Stream</b>
  <br><br>
  The operational view for standard users. The sensitive IP addresses have been replaced with asterisks (`************`) in the `Message` field. This ensures that developers or ops teams can debug application errors (status codes, paths) without viewing PII.
</p>

### Phase 4: Controlled Unmasking (Auditing)

For security investigations, complete data obfuscation can hinder root cause analysis. I demonstrated the IAM-controlled unmasking feature, which allows authorized roles to reveal the underlying data for a limited session.

<p align="center">
  <img src=".assets/Temporarily unmask protected data.png" alt="Temporarily unmask protected data" width="300"/>
  <br>
  <b>Figure 7: Privilege Escalation for Audit</b>
  <br><br>
  The context menu available only to users with the `logs:Unmask` permission. This feature enables a temporary, auditable view of the original data, bridging the gap between security compliance and operational necessity.
</p>

---

## Root Cause & Threat Model

* **Threat Vector:** Internal Data Leaks. Log files are often accessible to a wide range of developers and support staff. Storing PII (like IPs, emails, or SSNs) in cleartext violates "Least Privilege" and increases the blast radius of compromised credentials.
* **Compliance Gap:** Regulations like GDPR and PCI-DSS require strict controls over PII storage and access. Standard logging often inadvertently captures this data.
* **Solution:** Implementing masking at the platform level (CloudWatch) ensures that applications do not need to implement complex redaction logic, providing a centralized guardrail for data privacy.

---

## Conclusion

This project validates that AWS native controls can effectively solve the "Logging vs. Privacy" dilemma. By implementing CloudWatch Data Protection Policies, organizations can maintain deep observability into their applications while mathematically guaranteeing that sensitive identifiers are obfuscated by default. The result is a robust, audit-friendly logging architecture that satisfies both security engineers and compliance officers.
