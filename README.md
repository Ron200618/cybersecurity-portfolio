# Cybersecurity Portfolio

This repository documents a selection of practical cybersecurity exercises covering privacy, malware, incident analysis, and technical security planning. The original assessment documents are retained in this repository as submitted.

## Project Overview

The portfolio brings together four practical cybersecurity studies. The original documents are available here:

- [GDPR and consent audit](docs/security-audits/gdpr-audit.pdf) of Elisa's public website and cookie practices;
- [Malware comparison](docs/security-analysis/malware-comparison.docx) covering multiple malware categories and real-world examples;
- [Incident analysis: Estonia 2007](docs/incident-analysis/estonia-2007.pdf);
- [Technical security plan](docs/security-audits/technical-security-plan.pdf) for a scenario company, TechNova Solutions, including network segmentation, access control, backups, encryption, monitoring, and incident response.

The work combines document review, browser-based evidence collection, risk evaluation, policy analysis, and structured technical planning. The source documents are in Estonian.

## Screenshots

No standalone screenshots are included in the repository at present. The original assessment documents are linked above and remain available in their submitted formats.

## Security Auditing

The GDPR audit assessed public-facing privacy and security information through an auditor's checklist. The exercise examined:

- whether unnecessary cookies can be rejected;
- the usability and visual prominence of consent choices;
- category-based cookie controls and explanations;
- browser cookie activity through developer tools;
- the collection and purposes of personal data;
- data correction and deletion procedures;
- GDPR rights, including access and erasure;
- publicly disclosed security measures;
- a final trust assessment supported by specific observations.

The audit documented 40 or more cookies during the browser bonus exercise and noted that the number of stored cookies changed after consent selections. It also produced a six-point assessment of data transparency, purpose explanation, consent quality, rights usability, deletion information, and public security disclosure.

## GDPR Analysis

The GDPR study used Elisa's public website and privacy/cookie information as the review basis. It identified and classified collected or observed data types, including visitor identifiers, analytics identifiers, browser session information, campaign data, Facebook Messenger-related data, and browser or device preferences.

Each selected data category was evaluated for necessity and justification. The analysis also considered how the organisation could respond to a request to erase customer data, distinguishing between data that could be deleted and records that might need to remain for legal, operational, investigation, or statistical purposes.

The exercise evaluated:

- lawful and practical limitations on immediate erasure;
- available channels for privacy rights requests;
- exceptions or restrictions that should be explained to the data subject;
- the difference between an absolute deletion request and the actual scope of the right to be forgotten;
- the adequacy of publicly available security explanations.

The resulting trust conclusion was "Pigem jah, aga meil tekkis mõni küsimus" ("rather yes, but a question remained"), subject to clearer information about complete deletion.

## Malware Analysis

The malware comparison study compares viruses, trojans, spyware, adware, ransomware, botnets, keyloggers, worms, rootkits, and memory-resident malware.

Examples include:

- ILOVEYOU;
- Zeus (Zbot);
- Pegasus;
- Fireball;
- WannaCry;
- Mirai;
- HawkEye;
- Conficker;
- Necurs;
- Duqu 2.0.

For each malware type, the document compared the infection method, target platform, user interaction, independent propagation, information theft, file encryption, concealment, detection indicators, and defensive measures. The referenced source materials include Kaspersky, Cloudflare, and Amnesty International forensic research.

## Incident Analysis (Estonia 2007)

The incident analysis examines the 2007 cyberattacks against Estonian government, banking, and media services. The document reviews the Bronze Soldier relocation, the resulting political context, spam and cyber-vandalism activity, botnet-assisted disruption, public and private service impacts, Estonia's public reaction, and lessons for national cyber resilience.

The study discusses:

- the apparent intent and scale of the disruption;
- the use of spam and botnet activity;
- effects on government, banking, media, and private services;
- the need for long-term investment in cyber defence;
- the importance of preparedness for unexpected, high-impact cyber incidents;
- the role of public, private, and national systems in response and recovery.

The original document includes references to Postimees and Wikipedia.

## Technical Security Planning

The technical security plan is a practical exercise for TechNova Solutions, a scenario company providing software development, IT consulting, database, cloud, file, and web services.

The plan covers:

- risk assessment for Windows and Linux servers, Active Directory, Microsoft 365 or other cloud services, internal networks, Wi-Fi, databases, file servers, and backups;
- VLAN segmentation for user, server, administrator, and guest networks;
- firewall rules for web, database, remote administration, SSH, SMB, and guest access;
- password and MFA policies for administrative, employee, server, VPN, and remote-access accounts;
- Active Directory organisational units and role-based resource access;
- Group Policy examples for login restrictions, endpoint security, convenience, and required applications;
- patch prioritisation and verification;
- encryption of data at rest and data in transit;
- cryptographic key separation and access control;
- security log review and alert conditions;
- vulnerability scanning and remediation follow-up;
- 3-2-1 backup planning with RPO and RTO targets;
- employee security awareness and phishing simulations;
- incident response for a Microsoft 365 account compromise.

The incident-response portion follows detection, containment, eradication, recovery, and lessons-learned phases. It addresses password and session changes, account review, log analysis, MFA verification, endpoint action, and measures to prevent recurrence.

## Tools and Methodologies

The source work uses or proposes the following tools and techniques:

- private/incognito browser sessions;
- browser developer tools and cookie inspection;
- public privacy policies and cookie disclosure pages;
- Active Directory and organisational units;
- Microsoft 365;
- Windows 11, Windows Server, and Linux;
- VPN and SSH;
- VLAN and firewall rules;
- MFA and password policies;
- BitLocker and database/server disk encryption;
- HTTPS and TLS;
- 3-2-1 backup practices;
- RPO and RTO planning;
- vulnerability scanning and patch verification;
- security logs and account, privilege, and change alerts;
- phishing simulations and employee knowledge testing;
- risk assessment using probability, impact, and risk level;
- the incident response lifecycle used in the exercise: detection, containment, eradication, recovery, and lessons learned.

## Skills Demonstrated

- Practical privacy and GDPR rights analysis
- Cookie consent and browser storage review
- Personal-data inventory and purpose assessment
- Trust and transparency evaluation
- Comparative malware classification
- Cyber incident context analysis
- Risk identification and mitigation planning
- Network segmentation and firewall rule design
- Authentication and MFA policy design
- Active Directory OU and role-based access planning
- Encryption and key-management planning
- Backup, RPO, and RTO planning
- Vulnerability remediation prioritisation
- Security log and alert planning
- Employee awareness and phishing simulation planning
- Structured incident-response planning

## Key Takeaways

These exercises demonstrate practical experience reviewing privacy disclosures, assessing malware behaviors, analyzing a historical cyber incident, and translating security risks into concrete plans for access control, network design, backups, monitoring, and incident response.

## Project Structure

```text
cybersecurity-portfolio/
├── README.md
└── docs/
    ├── incident-analysis/
    │   └── estonia-2007.pdf
    ├── security-analysis/
    │   └── malware-comparison.docx
    └── security-audits/
        ├── gdpr-audit.pdf
        └── technical-security-plan.pdf
```

No screenshots directory is present because the repository currently contains no standalone screenshot files.
