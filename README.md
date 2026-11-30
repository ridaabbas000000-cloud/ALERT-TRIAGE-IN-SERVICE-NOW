# 🛡️ SOC Alert Triage & Incident Management
### Splunk Enterprise | ServiceNow | SOC Level 1

<p align="left">
  <img src="https://img.shields.io/badge/Domain-Security%20Operations-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Role-SOC%20Analyst%20L1-red?style=for-the-badge" />
  <img src="https://img.shields.io/badge/SIEM-Splunk-black?style=for-the-badge&logo=splunk" />
  <img src="https://img.shields.io/badge/ITSM-ServiceNow-green?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Project-Simulated%20Lab-orange?style=for-the-badge" />
</p>

---

## 📌 Project Overview

This project demonstrates a hands-on Security Operations Center (SOC) Level 1 alert triage and incident management workflow using Splunk Enterprise and ServiceNow.

AI-generated simulated security logs were used to develop five security incident scenarios. These scenarios were examined to understand suspicious activities, classify security alerts, assess incident severity, and document investigation findings.

Splunk Enterprise was used as the SIEM platform, while ServiceNow was used for incident management and documentation.

The project focuses on understanding the responsibilities of a SOC L1 analyst throughout the alert triage and incident handling lifecycle.

## 🎯 Project Objectives

- Understand the SOC L1 alert triage lifecycle.
- Work with simulated security event data.
- Understand SIEM-based security monitoring using Splunk.
- Analyse suspicious activities and potential threats.
- Classify security alerts based on investigation findings.
- Assess incident severity and priority.
- Document security incidents using ServiceNow.
- Understand incident escalation and closure procedures.
- Recognise relationships between multiple security events.

---

## 🛠️ Tools & Technologies

| Category | Tools | Purpose |
|---|---|---|
| SIEM | Splunk Enterprise | Security event monitoring and log analysis |
| ITSM | ServiceNow | Incident management and documentation |
| Log Data | AI-generated simulated logs | Security event scenarios for investigation |

---

## 🔍 Simulated Security Incident Scenarios

Five security incident scenarios were created using simulated security log data.

| Incident ID | Security Scenario | Classification | Severity | Disposition |
|---|---|---|---|---|
| INCOO1O145 | Multiple Failed Logins (Brute Force) | True Positive | Critical | Escalated |
| INCOO1O146 | Ransomware Mass Encryption | True Positive | Critical | Escalated |
| INCOO1O147 | Outbound Connection to Malicious IP | True Positive | High | Escalated |
| INCOO1O148 | Unusual Login Time | Benign True Positive | Low | Closed |
| INCOO1O149 | Suspicious Encoded PowerShell Execution | True Positive | Critical | Escalated |

---

## 🔄 SOC Alert Triage Methodology

Each scenario followed a structured seven-step SOC alert triage workflow.

**1. Alert Review**

Reviewed the alert description, affected host, user information, and available event details.

**2. Initial Assessment**

Identified potentially suspicious behaviour and determined whether further investigation was required.

**3. Investigation**

Examined the available simulated security event information to understand the activity and identify potential threats.

**4. Alert Classification**

Classified the alerts based on the investigation findings, including True Positive and Benign True Positive.

**5. Severity Assessment**

Evaluated the potential impact and assigned an appropriate severity level.

**6. Incident Disposition**

Determined whether the incident required escalation or could be closed based on the findings.

**7. Documentation**

Documented incident details, classification, severity, and investigation findings in ServiceNow.

---

## 🔗 Incident Correlation

Two simulated security incidents involved the same host and user:

- **INCOO1O145:** Multiple failed login attempts followed by successful authentication.
- **INCOO1O149:** Suspicious encoded PowerShell execution.

Both scenarios involved:

- **Host:** `WKSTN-014`
- **User:** `jsmith`

Examining these related scenarios demonstrates the importance of correlating security events to identify potentially suspicious activity across multiple stages of an attack.

---

## 📸 ServiceNow Incident Documentation

The following screenshots demonstrate the incident records documented in ServiceNow during the project.

### 1. Multiple Failed Logins – Brute Force

![Multiple Failed Logins](./INCOO1O145.png)

### 2. Ransomware Mass Encryption

![Ransomware Mass Encryption](./INCOO1O146.png)

### 3. Malicious Outbound IP Connection

![Malicious Outbound IP](./INCOO1O147.png)

### 4. Unusual Login Time

![Unusual Login Time](./INCOO1O148.png)

### 5. Suspicious Encoded PowerShell Execution

![Suspicious PowerShell Execution](./INCOO1O149.png)

---

## 📚 Key Learnings

- SOC L1 alert triage and incident handling procedures.
- SIEM-based security monitoring concepts.
- Working with Splunk Enterprise.
- Analysing simulated security event information.
- Identifying common security incident scenarios.
- True Positive and Benign True Positive classifications.
- Incident severity assessment and escalation.
- ServiceNow incident management and documentation.
- Correlating related security events.
- Structured security investigation and reporting.

---

## ⚠️ Project Disclaimer

This project was developed for educational and practical learning purposes.

The security logs used in this project were AI-generated simulated data and do not represent actual production security incidents.

Splunk Enterprise and ServiceNow were used as learning tools. This project does not claim automated Splunk-to-ServiceNow integration or production SOC experience.

---

## 👩‍💻 Author

**Rida Abbas**

Aspiring SOC Analyst | Cybersecurity

[![GitHub](https://img.shields.io/badge/GitHub-ridaabbas000000--cloud-black?style=for-the-badge&logo=github)](https://github.com/ridaabbas000000-cloud)
