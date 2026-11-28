
# Snort-Based Intrusion Detection System (IDS)

## Project Overview

This project focuses on building a simple Network Intrusion Detection System (IDS) using Snort in a controlled virtual cybersecurity lab.

The main objective is to monitor network traffic, identify suspicious activities and generate alerts whenever potentially malicious traffic is detected.

For implementation, Kali Linux is used as the attacker machine, while Metasploitable 2 acts as the vulnerable target machine. Snort monitors the network traffic using custom rules to detect activities such as port scanning and selected suspicious attack attempts.

This project demonstrates how network monitoring and intrusion detection can help identify potential security threats.

## Project Objectives

- Understand the working of an Intrusion Detection System.
- Learn Snort installation and configuration.
- Create a virtual cybersecurity lab.
- Configure custom Snort detection rules.
- Detect port scanning activities.
- Monitor suspicious network traffic.
- Generate and analyse security alerts.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Snort | Intrusion Detection System |
| Kali Linux | Attacker machine |
| Metasploitable 2 | Vulnerable target machine |
| UTM | Virtualization platform |
| macOS | Host operating system |
| Nmap | Network scanning and testing |

## Project Architecture

The project uses two virtual machines connected through a virtual network.

```text
       KALI LINUX
        (Attacker)
            |
            |
      Test Network Traffic
            |
            |
        SNORT IDS
     (Traffic Monitoring)
            |
            |
     METASPLOITABLE 2
         (Target)
            |
            |
     Alerts and Logs
```

Snort monitors the network traffic and compares packets against predefined custom rules. When suspicious traffic matches a rule, an alert is generated.

## Working Methodology

### 1. Virtual Lab Setup
- Install UTM on macOS.
- Create a Kali Linux virtual machine.
- Create a Metasploitable 2 virtual machine.
- Configure network connectivity between both machines.

### 2. Snort Installation
- Install Snort in the monitoring environment.
- Check the Snort installation.
- Identify the network interface.
- Configure Snort for traffic monitoring.

### 3. Custom Rule Configuration
Create custom Snort rules to identify suspicious activities, including:

- Port scanning attempts.
- Suspicious connection attempts.
- Selected exploit-related traffic patterns.

### 4. Attack Simulation
Use Kali Linux to generate controlled test traffic towards Metasploitable 2.

Nmap will be used to perform port scanning within the isolated virtual lab.

### 5. Intrusion Detection
Snort monitors the network traffic and checks incoming packets against the configured rules.

### 6. Alert Generation
When a packet matches a configured rule, Snort generates an alert.

The generated alerts and logs are examined to understand the detected activity.

## Detection Capabilities

| Activity | Detection Purpose |
|---|---|
| Port Scanning | Identify attempts to discover open ports |
| Suspicious Connections | Detect traffic matching configured rules |
| Exploit-Related Traffic | Identify selected suspicious traffic patterns |
| Alert Logging | Record detected network activities |

*Detection capabilities depend on the custom rules configured in Snort.*

## Repository Structure

```text
Snort-Based-IDS/
│
├── README.md
│
├── rules/
│   └── local.rules
│
├── screenshots/
│   ├── virtual-lab.png
│   ├── snort-setup.png
│   ├── port-scan.png
│   └── alert-output.png
│
├── logs/
│   └── README.md
│
└── documentation/
    └── project-report.md
```

## Expected Results

- Successful Snort configuration.
- Successful communication between virtual machines.
- Detection of controlled port-scanning activities.
- Generation of alerts through custom Snort rules.
- Analysis of generated security logs.

Actual screenshots and test results will be added after implementation.

## Learning Outcomes

Through this project, I aim to gain practical experience in:

- Network security monitoring.
- Intrusion Detection Systems.
- Snort configuration.
- Custom rule creation.
- Network scanning.
- Security alert analysis.
- Virtual machine networking.

## Limitations

- The project operates within a small virtual lab.
- Detection depends on the configured Snort rules.
- The system identifies suspicious activities but does not automatically block them.
- It does not guarantee detection of every type of cyberattack.

## Future Scope

- Add more custom Snort rules.
- Test additional attack scenarios.
- Improve detection capabilities.
- Analyse more network traffic patterns.
- Evaluate detection accuracy.

## Ethical Considerations

All experiments are performed in an isolated virtual environment using intentionally vulnerable machines.

This project is developed strictly for educational purposes and authorised cybersecurity testing.

## Conclusion

This project demonstrates the implementation of a Snort-based Intrusion Detection System using Kali Linux and Metasploitable 2.

It provides practical exposure to network traffic monitoring, suspicious activity detection, custom Snort rules and security alert analysis.

## Project Information

- **Project Name:** Snort-Based Intrusion Detection System
- **Domain:** Cybersecurity / Network Security
- **IDS Tool:** Snort
- **Attacker:** Kali Linux
- **Target:** Metasploitable 2
- **Virtualization:** UTM
- **Implementation:** Terminal-Based
- **Project Status:** Under Development

---
*Developed as part of hands-on cybersecurity training.*
