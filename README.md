# Threat Intelligence Project

A cybersecurity capstone project demonstrating practical **Security Operations Center (SOC)** investigation and threat detection techniques through a simulated investigation for Harmony Health, a fictional healthcare provider. The project focuses on phishing email analysis, Open-Source Intelligence (OSINT), Indicators of Compromise (IOCs), and endpoint threat detection using Wazuh, YARA, and Rootcheck.

## **Table of Contents**

- Project Overview
- Tools and Technologies
- Part A: Overview
- Results and Findings
- Part B: Prepare and Verify Monitoring
- Detecting Malware Using YARA Integration
- Detecting Suspicious Binaries
- Detecting a Shellshock Attack Pattern
- Recommendations
- Author

## **Project Overview**

This project involved a simulated cybersecurity investigation conducted in the role of a **SOC Analyst** for Harmony Health, a fictional community healthcare provider.

The project was divided into two main parts:

**Part A: Phishing Email Investigation and Threat Intelligence**

The first part focused on identifying and analyzing potential phishing threats through the examination of suspicious email samples. The investigation involved:

- Reviewing email headers and message content.
- Identifying suspicious sender addresses and domain mismatches.
- Analyzing social engineering techniques used in phishing campaigns.
- Investigating suspicious IP addresses and URLs.
- Examining email authentication protocols, including SPF, DKIM, and DMARC.
- Extracting and enriching Indicators of Compromise (IOCs) using OSINT platforms.

**Part B: Wazuh Endpoint Detection and Monitoring**

The second part focused on implementing and validating three endpoint detection scenarios using Wazuh:

- Malware detection through YARA integration.
- Identification of suspicious system binaries using Rootcheck.
- Detection of Shellshock attack patterns through web server logs.

The overall objective was to develop practical skills in cybersecurity investigation, threat intelligence, endpoint monitoring, alert analysis, and evidence-based incident response.

## **Tools and Technologies**

The following tools, platforms, and technologies were used throughout the project:

- **Wazuh Manager and Dashboard** - Centralized security monitoring, event collection, and threat detection.
- **Ubuntu Virtual Machine** - Monitored endpoint used for Wazuh detection exercises.
- **Kali Linux Virtual Machine** - Used to simulate security attacks against the monitored Ubuntu endpoint.
- **Email Samples (.eml)** - Suspicious email files used for phishing investigation and header analysis.
- **VirusTotal** - Used to investigate suspicious IP addresses and assess malicious indicators.
- **AbuseIPDB** - Used to investigate IP reputation and reported malicious activities.
- **MXToolbox** - Used to analyze email headers and authentication results.
- **URLScan.io** - Used to investigate suspicious URLs and domain information.
- **YARA** - Signature-based malware identification.
- **Rootcheck** - Host-based detection of suspicious system binaries and modifications.
- **Apache Web Server** - Used to support the Shellshock attack simulation.
- **MITRE ATT&CK Framework** - Used to identify relevant attack techniques and tactics.
- **Wazuh Proof-of-Concept Guides** - Documentation used to configure YARA integration, suspicious binary detection, and Shellshock detection.

## **Part A: Overview**

Part A focused on investigating suspicious emails and identifying potential phishing activity targeting Harmony Health.

Four email samples were examined in detail, representing common phishing scenarios involving account suspension notifications, fraudulent invoices, delivery notices, and banking security alerts.

The investigation used email header analysis and OSINT enrichment to identify suspicious indicators and determine the likelihood and objectives of potential phishing attacks.

**Steps Taken**

1. Reviewed the suspicious email samples and examined their message content.
2. Inspected email headers, including the **From**, **Reply-To**, and **Return-Path** fields, to identify inconsistencies.
3. Examined email authentication results to determine whether SPF, DKIM, and DMARC checks passed or failed.
4. Identified originating IP addresses and extracted suspicious URLs and domains from the emails.
5. Enriched the identified IP addresses using VirusTotal and AbuseIPDB to investigate their reputation and reported malicious activities.
6. Used MXToolbox to analyze email headers and verify authentication results.
7. Investigated suspicious URLs using URLScan.io.
8. Documented findings, assigned confidence levels, and identified suspected phishing objectives.
9. Compiled relevant Indicators of Compromise into an IOC register and documented recommended response actions.

## **Results and Findings**

The investigation identified several indicators consistent with phishing activity across the four email samples. All four emails were assessed as **likely phishing attempts with high confidence**.

**Summary of Email Investigation Findings**

| Email Sample                 | Suspected Objective                                | Verdict         |
| ---------------------------- | -------------------------------------------------- | --------------- |
| Microsoft Account Suspension | Credential theft                                   | Likely phishing |
| Vendor Invoice               | Payment redirection                                | Likely phishing |
| DHL Delivery Notice          | Credential theft and fraudulent payment collection | Likely phishing |
| Bank Security Alert          | Credential theft                                   | Likely phishing |

**Key Findings**

- **Email 1 – Microsoft Account Suspension:** Identified suspicious sender information, malicious IP reputation reports, authentication failures, and suspicious URLs. The suspected objective was credential theft.
- **Email 2 – Vendor Invoice:** Identified mismatched sender information, suspicious originating IP activity, and failed email authentication checks. The suspected objective was payment redirection.
- **Email 3 – DHL Delivery Notice:** Identified suspicious IP addresses, failed SPF, DKIM, and DMARC checks, and previously unseen URLs. The suspected objective was credential theft and fraudulent payment collection.
- **Email 4 – Bank Security Alert:** Identified inconsistencies between the sender addresses, suspicious IP activity, failed authentication checks, and a potentially fraudulent password-reset URL. The suspected objective was credential theft.

**Overall Results**

- Identified multiple indicators associated with email spoofing and phishing.
- Successfully used OSINT platforms to investigate suspicious IP addresses and URLs.
- Identified authentication failures involving SPF, DKIM, and DMARC.
- Documented suspected phishing objectives and supporting evidence.
- Assigned confidence levels and recommended appropriate response actions.
- Compiled identified indicators into an **IOC Register**.

The investigation demonstrated the importance of correlating multiple indicators before classifying an email as malicious. URLScan.io results indicating that a URL had never been seen or could not be resolved were not treated as proof that the URL was harmless or malicious.

## **Part B: Prepare and Verify Monitoring**

Part B focused on configuring and validating a centralized endpoint monitoring environment using **Wazuh**.

The objective was to demonstrate how Wazuh can detect potentially malicious files, suspicious system binary modifications, and attack patterns recorded in web server logs.

Three detection exercises were conducted using the Wazuh Manager, an Ubuntu endpoint, and a Kali Linux virtual machine.

**Environment Configuration**

The Wazuh environment was prepared using the relevant Wazuh proof-of-concept documentation.

The initial verification confirmed that the Ubuntu agent was successfully enrolled, connected to the Wazuh Manager, and ready to report security events.

**Environment Details**

| Component               | Configuration      |
| ----------------------- | ------------------ |
| Wazuh Manager           | `196.58.32.8`      |
| Wazuh Dashboard         | `Wazuh v4.14.10`   |
| Ubuntu Endpoint         | `Ubuntu-dev`       |
| Ubuntu IP Address       | `192.168.100.223`  |
| Ubuntu Operating System | Ubuntu 26.04.1 LTS |
| Ubuntu Agent ID         | `005`              |
| Agent Status            | Active             |
| Kali Linux Endpoint     | `192.168.100.213`  |

**Preparation Steps**

1. Prepared the Ubuntu virtual machine as the monitored endpoint.
2. Configured the Wazuh Manager and Dashboard.
3. Enrolled the Ubuntu agent with the Wazuh Manager.
4. Verified that the Ubuntu agent was active and communicating with the manager.
5. Followed the Wazuh proof-of-concept guides to prepare the environment for YARA, Rootcheck, and Shellshock detection.
6. Confirmed that security events could be monitored and investigated through the Wazuh Dashboard.

## **Detecting Malware Using YARA Integration**

This exercise focused on integrating **YARA with Wazuh** to identify potentially malicious files introduced into a monitored directory on the Ubuntu endpoint.

YARA was configured to scan files and identify matches against predefined detection rules. File monitoring was also used to generate alerts when new files were introduced.

**Steps and Findings**

1. Followed the Wazuh documentation to integrate YARA into the monitoring environment.
2. Configured the monitored directory `/tmp/yara/malware/` on the Ubuntu endpoint.
3. Introduced an EICAR test file into the monitored directory to simulate the presence of a potentially malicious file.
4. Observed the resulting alerts in the Wazuh Dashboard.
5. Investigated the generated alerts and examined the associated YARA detection rule and file hash.

**Detection Results**

Two significant alerts were generated:

- **Rule ID 100301:** File added to `/tmp/yara/malware/` directory.
- **Rule ID 108001:** File identified as a positive match against the YARA rule `SUSP_Just_EICAR_RID2C24`.

The file was introduced on November 25, 2026, at 18:28:17.

Its SHA-256 hash was recorded as:

`275a021bbfb6489e54d471899f7db9d1663fc695ec2fe2a2c4538aabf651fd0f`

The subsequent YARA scan at 18:28:19 successfully identified the file as a positive match.

**Outcome**

The exercise successfully demonstrated how YARA integration enables Wazuh to monitor suspicious file activity and generate alerts when files match configured malware detection rules.

However, detecting a suspicious file does not establish that the file was executed or that the endpoint was compromised.

## **Detecting Suspicious Binaries**

This exercise focused on using **Wazuh Rootcheck** to identify suspicious modifications to system binaries on the Ubuntu endpoint.

Rootcheck provides host-based security monitoring capabilities that help identify potentially compromised system utilities and other suspicious system-level activity.

**Steps and Findings**

1. Followed the Wazuh proof-of-concept guide for detecting suspicious binaries.
2. Prepared the Ubuntu endpoint and Rootcheck monitoring configuration.
3. Emulated a suspicious binary modification scenario.
4. Monitored the resulting security events through the Wazuh Dashboard.
5. Investigated the generated alerts to identify the affected system utility.

**Detection Results**

On November 26, 2026, at approximately 10:27, the Ubuntu endpoint generated multiple alerts under:

- **Rule ID 510:** Host-based anomaly detection event (Rootcheck).
- **Detected File:** `/bin/chown`
- **Detection:** Trojaned version of the system utility identified.

The detection demonstrated Wazuh's ability to identify potentially unauthorized modifications to critical system binaries.

**Outcome**

The exercise successfully demonstrated the value of Rootcheck for identifying suspicious system-level changes.

One limitation was that a SHA-256 hash of the affected binary was not available in the recorded evidence. This restricted the ability to independently verify the file's integrity through hash comparison.

## **Detecting a Shellshock Attack Pattern**

This final exercise focused on configuring Wazuh to identify **Shellshock attack patterns** through Apache web server logs.

The objective was to simulate a suspicious HTTP request from the Kali Linux virtual machine to the monitored Ubuntu endpoint and verify whether Wazuh could identify the activity.

**Steps and Findings**

1. Followed the Wazuh proof-of-concept guide for detecting Shellshock attacks.
2. Installed and configured the Apache web server on the Ubuntu endpoint.
3. Verified that Apache was functioning using the Ubuntu endpoint's IP address.
4. Used the Kali Linux virtual machine to emulate a Shellshock attack against the Ubuntu endpoint.
5. Monitored the Apache web server logs and resulting Wazuh security alerts.
6. Investigated the generated event and examined its source IP address, HTTP request, response details, and associated MITRE ATT&CK information.

**Detection Results**

On November 26, 2026, at 11:03:52, the simulated attack successfully triggered:

- **Rule ID 31168:** Shellshock attack detected.
- **Source IP Address:** `192.168.100.213`
- **Source Endpoint:** Kali Linux
- **Target Endpoint:** Ubuntu-dev (`192.168.100.223`)

The recorded HTTP request and response included:

- **HTTP Request:** `GET / HTTP/1.1`
- **HTTP Response:** `200 10927`
- **Suspicious Payload:** `() { :; }; /bin/cat /etc/passwd`

The enriched alert also displayed relevant MITRE ATT&CK information, including:

- `T1068` – Exploitation for Privilege Escalation.
- `T1190` – Exploit Public-Facing Application.

**Outcome**

The exercise successfully demonstrated how Wazuh can identify suspicious HTTP request patterns through centralized web server log monitoring.

Importantly, the detection alert confirmed that a request matched a known Shellshock attack pattern. It did not independently establish that the vulnerability was successfully exploited or that commands were executed on the Ubuntu endpoint. Additional endpoint evidence, such as process execution records, would be required to confirm successful exploitation.

## **Recommendations**

Based on the findings from the investigation and Wazuh detection exercises, the following recommendations are proposed to strengthen Harmony Health's cybersecurity monitoring and incident response capabilities.

**1. Maintain and Improve YARA-Based Malware Detection**

- Maintain YARA integration with Wazuh.
- Regularly review and update YARA detection rules to identify emerging malware threats.
- Investigate positive matches using file hashes, file characteristics, and threat intelligence sources.
- Isolate and investigate suspicious files according to established incident response procedures.

**2. Strengthen System Binary Integrity Monitoring**

- Maintain Rootcheck monitoring on critical Linux endpoints.
- Investigate alerts involving potentially modified system utilities promptly.
- Establish trusted baseline hashes for critical system binaries.
- Compare suspicious files against known-good versions to identify unauthorized modifications.

**3. Improve Web Server Log Monitoring and Attack Detection**

- Continue collecting and analyzing web server logs through Wazuh.
- Investigate suspicious HTTP requests associated with known vulnerabilities and attempted command execution.
- Regularly patch web servers and associated software.
- Maintain secure web server configurations to reduce exposure to known vulnerabilities.

**4. Strengthen Phishing Detection and Email Security**

- Implement and maintain SPF, DKIM, and DMARC email authentication policies.
- Educate employees about phishing techniques, email spoofing, and suspicious links.
- Investigate suspicious sender domains, URLs, and IP addresses using reliable threat intelligence sources.
- Block confirmed malicious indicators and notify potentially affected users.

**5. Improve Incident Investigation and Evidence Collection**

- Correlate security alerts with additional endpoint evidence before confirming a compromise.
- Preserve relevant logs, file hashes, and investigation records.
- Assign confidence levels to findings and document investigation limitations.
- Establish clear incident response procedures for investigating and containing security threats.

**Final Recommendation**

Wazuh should be maintained as part of a broader security monitoring strategy, supported by regular system updates, reliable endpoint monitoring, threat intelligence enrichment, and evidence-based incident response procedures.

Combining these measures would strengthen Harmony Health's ability to identify suspicious activity, investigate potential threats, and respond appropriately before security incidents develop into more serious operational disruptions.

## **Author**

**Gabrielle Lewis**

- **Location:** Trinidad and Tobago
- **Field:** IT | Networking | Cybersecurity
- **Focus Areas:** SOC Analysis, Threat Intelligence, Network Security, and Incident Response
- **GitHub:** github.com/GabrielleLewis90
- **LinkedIn:** [Add your LinkedIn profile link]
- **Email:** [Add your professional email address]
