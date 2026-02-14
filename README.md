### Secure Cloud Web Application with WAF & SIEM Integration

---

## 📌 Project Summary

This project documents the **design, deployment, and security hardening** of a modern web application using **cloud-native services**, a **Web Application Firewall (WAF)**, and **SIEM-based observability**.

The goal was to demonstrate how a **production-grade, security-aware web stack** can be built **end-to-end** using low-cost and free-tier services, while still following **real-world security and operational best practices**.

This repository serves as both a **technical reference** and a **professional portfolio showcase**.

---

## 🎯 Objectives

- Acquire and configure a **custom domain** at minimal cost  
- Set up a **domain-based admin email** for security tooling  
- Deploy a **dynamic Flask web application**  
- Protect the application with **Imperva Cloud WAF**  
- Enforce **TLS/SSL** with proper domain ownership validation  
- Stream **application and WAF logs** into **Rapid7 InsightIDR SIEM**  
- Validate security controls using **safe, non-intrusive testing**  
- Maintain **production-safe deployment practices**

---

## 🧱 High-Level Architecture

Client
↓
Imperva Cloud WAF (Edge Security)
↓
Render (Flask App + Gunicorn)
↓
Application Logs
↓
Rapid7 InsightIDR (SIEM)

---

> **Why this matters**  
> This architecture mirrors how real SaaS platforms separate **edge security**, **application logic**, and **security monitoring** to improve visibility and resilience.

---

## 🛠️ Technology Stack

| Layer | Tool | Purpose |
|------|------|---------|
| Domain & DNS | Spaceship | Low-cost domain registration & DNS control |
| Email | Zoho Mail | Admin and security communications |
| Hosting | Render | PaaS hosting for Flask |
| Backend | Flask | Dynamic web application |
| Web Server | Gunicorn | Production-grade WSGI server |
| WAF | Imperva Cloud WAF | Traffic inspection and attack mitigation |
| SIEM | Rapid7 InsightIDR | Centralized security monitoring |
| Version Control | GitHub | Source control and deployment workflow |

---

## 🚀 Implementation Walkthrough

### 1️⃣ Domain Registration & DNS Control

- Registered a domain using a registrar
- Completed ICANN-required identity verification
- Enabled full DNS management

> **Why**  
> Full DNS control is foundational for email authentication, SSL issuance, WAF routing, and hosting integrations.

---

### 2️⃣ DNS Record Configuration

Configured and validated the following records:

- **A records** (`@`, `www`)  
- **CNAME records** ( hosting and Imperva WAF)  
- **TXT records** (verification, SPF, DKIM, DMARC)  
- **MX records** (Mail)

> **Why**  
> Correct DNS configuration prevents email spoofing, SSL validation failures, and traffic routing issues.

---

### 3️⃣ Admin Email Setup (Mail)

- Created a business email
- Verified domain ownership via TXT record
- Implemented SPF, DKIM, and DMARC
- Confirmed mailbox access and email delivery

> **Why**  
> Security platforms depend on trusted domain-based admin emails for alerts, verification, and incident response.

---

### 4️⃣ Dynamic Web Application Deployment

- Built a Flask-based dynamic website
- Hosted on **free tier Hosting platform**
- Connected the custom domain
- Enabled HTTPS automatically
- Migrated from Flask development server to **Gunicorn**

> **Why**  
> Flask’s development server is not suitable for production; Gunicorn provides reliability, performance, and security.

---

### 5️⃣ Application Enhancements & Workflow

- Modular HTML templates and static assets
- Framer-inspired motion using JavaScript and CSS
- Git branch-based workflow for redesigns and testing

> **Why**  
> Clean structure and version control reflect real-world engineering and team collaboration standards.

---

### 6️⃣ Imperva Cloud WAF Integration

- Onboarded the domain into Imperva Cloud WAF
- Addressed the single-server deployment constraint
- Completed CNAME-based SSL/TLS domain validation
- Routed DNS traffic through Imperva
- Verified WAF inspection and TLS coverage

> **Why**  
> The WAF must sit in front of the application and terminate TLS in order to inspect and protect traffic effectively.

---

### 7️⃣ WAF Logging & Traffic Visibility

- Enabled Imperva access and security logs
- Verified incoming traffic visibility
- Confirmed request inspection and event generation

> **Why**  
> A security control without logging provides no operational or investigative value.

---

### 8️⃣ SIEM Integration (Rapid7 InsightIDR)

#### Imperva → InsightIDR
- Forwarded WAF logs using Syslog integration

#### Flask Application → InsightIDR
- Implemented structured JSON application logging
- Streamed logs directly to an InsightIDR collector

> **Why**  
> Combining edge-level and application-level logs enables correlation, detection, and incident investigation.

---

### 9️⃣ Secure AppSec Meta Tag Integration

- Injected verification meta tag via environment variables
- Avoided hard-coding or user-controlled inputs
- Maintained compatibility with CSP and WAF policies

> **Why**  
> Enables AppSec tool validation without increasing the application’s attack surface.

---

### 🔐 10️⃣ Security Validation & Testing

- TLS and certificate verification
- HTTP header inspection
- Controlled WAF rule testing
- SIEM log ingestion validation

> **Why**  
> Validates security controls safely without disrupting service availability.

---

## 🧠 Key Takeaways

- Production-grade security is achievable using free and low-cost services
- DNS correctness underpins email, SSL, WAF, and hosting integrations
- WAF and SIEM integration is essential for security visibility
- Application-layer logging overcomes PaaS platform limitations
- The final architecture closely mirrors real-world SaaS security deployments

---

