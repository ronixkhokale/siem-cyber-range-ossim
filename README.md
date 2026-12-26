
# SIEM – Cyber Range (Purple Team)

## Project Overview

A virtualized cybersecurity lab developed during my cybersecurity internship at DCDIUM Technologies in 2024, focusing on Security Information and Event Management (SIEM), threat detection, security monitoring, and incident response using AlienVault OSSIM.

The project explores Purple Team methodologies by combining offensive security simulations with defensive security monitoring in a controlled environment.

## Technologies Used

- AlienVault OSSIM
- VMware Workstation Pro 17
- Kali Linux
- Ubuntu
- Windows Server

## Lab Architecture

```mermaid
flowchart TD
    A[Kali Linux - Attack Simulation] --> B[Virtual Lab Network]
    B --> C[Windows Server]
    B --> D[Ubuntu]
    C --> E[AlienVault OSSIM]
    D --> E
    E --> F[Event Correlation]
    F --> G[Security Alerts]
    G --> H[Incident Analysis]
```

## Project Objectives

- Establish a virtualized cybersecurity lab.
- Explore SIEM deployment and configuration.
- Centralize security event collection.
- Simulate threats within an authorized environment.
- Explore detection rules and event correlation.
- Analyze security alerts and network activity.
- Develop incident investigation and reporting skills.

## Implementation Methodology

1. Virtual machine installation and configuration.
2. Virtual network configuration.
3. AlienVault OSSIM deployment.
4. Endpoint agent integration and log collection.
5. Controlled security simulations.
6. Detection rule configuration and tuning.
7. Security event monitoring and analysis.
8. Incident documentation and reporting.

## SIEM Capabilities Explored

- Real-time security monitoring
- Asset discovery
- Security event correlation
- Raw log analysis
- Intrusion detection
- Vulnerability monitoring
- NetFlow analysis
- Traffic capture
- Alarm and ticket management
- Security dashboards and reporting

## Learning Outcomes

- Practical understanding of SIEM architecture.
- Familiarity with SOC monitoring workflows.
- Understanding of offensive and defensive security collaboration.
- Security event investigation and analysis.
- Virtualized cybersecurity infrastructure management.
- Incident response fundamentals.

## Future Enhancements

- MITRE ATT&CK framework integration.
- AI-driven anomaly detection.
- Automated incident response workflows.
- Cloud security monitoring.
- Advanced detection engineering.

## Author

**Ronit Khokale**

B.Tech Computer Science and IT (Cyber Security)

Symbiosis Skills and Professional University, Pune

## Disclaimer

This project is intended exclusively for educational purposes and authorized cybersecurity research within controlled lab environments.
