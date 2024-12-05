# Scenario:

## Focusing On What to Look For

With better logging and hunting capabilities, you can focus on actual endpoint and network hunting to uncover any subtle traces of what might be an ongoing cyber intrusion.

Part of the team should check the endpoints, inspecting systems for signs of misconfiguration, potential backdoors, and hidden user accounts that an adversary could leverage. The other half of the team should focus their attention on the network to check for potential command and control (C2) communication channels. Both should remember to look for behavioral anomalies that deviate from the established baseline.

These efforts mark a significant pivot in your strategy, combining the strengths of network and endpoint hunting to paint a clearer picture of the threat landscape the team is up against, setting the stage for a more targeted and effective response.

## Task 1: Define the Dependencies

* What are the potential risks and challenges associated with the scenario?
* What are the resources needed to successfully navigate the scenario?
* What ethical considerations must be taken into account when dealing with the scenario?
* What are the potential consequences of making certain decisions within the scenario?

## Task 2: Assess the Needs

* What is the purpose of the scenario and what needs does it aim to address?
* What are the different perspectives or viewpoints that should be considered when addressing the needs of the scenario?
* How can the scenario be evaluated to determine whether the identified needs have been effectively addressed?

## Task 3: Create an Implementation Plan

* How can the solution be broken down into smaller, manageable tasks?
* What priority should be given to tasks required to implement the solution?
* What stakeholders (e.g., customers, employees, shareholders, regulators) must be considered when implementing the solution and how can their needs be addressed?

# Lesson Companion

## Endpoint and Network Hunting

Use this lesson companion to help you retain and synthesize the information that is integral to your progress. As you engage with the lesson material alongside your instructor, take note of key points and extract pertinent details.

## Endpoint Threat Hunting

1. What are the primary objectives of endpoint threat hunting and the indicators hunters look for?
2. What are system misconfigurations and how do they contribute to security vulnerabilities?
3. Mention examples of system misconfigurations that threat hunters should be vigilant about.
4. What are backdoors in the context of cybersecurity and how can attackers utilize them?
5. How do attackers leverage hidden user accounts to maintain persistent access to compromised systems?
6. What methods can be employed to detect hidden user accounts on Windows systems?
7. What distinguishes service accounts from personal user accounts and why is their presence alongside user accounts concerning?
8. How do remote management services like RDP and VNC present both convenience and security risks?
9. How do attackers utilize TeamViewer, AnyDesk, and Ammyy Admin in malicious campaigns?
10. Explain the tactics used by attackers to tamper with security software on compromised systems.
11. How can organizations detect and prevent security software tampering by attackers?
12. Define the concept of a baseline in cybersecurity and its importance in threat hunting.
13. What are the implications of running outdated or unsupported software versions on system security?
14. Mention general strategies for preventing misconfigurations and maintaining system security.

## Network Threat Hunting

1. Define network threat hunting and its role in establishing organizational security posture.
2. Fill in the chart describing the differences between network and endpoint hunting:

| Aspect | Network Threat Hunting | Endpoint Threat Hunting |
| :--- | :--- | :--- |
| Focus |  |  |
| Data Sources |  |  |
| Objectives |  |  |

3. What are the benefits of integrating network and endpoint threat hunting practices?
4. What is command and control (C2) communication and why is it significant in cybersecurity?
5. List the common characteristics of command and control (C2) communication.
6. What are the typical stages involved in establishing C2 communication between a compromised system and a C2 server?
7. Define tunneling in the context of C2 communications and explain its significance for attackers.
8. What are the different methods attackers use to establish C2 channels within a network?
9. Explain why HTTP and DNS are favored by attackers for C2 communications.
10. List the steps involved in detecting and responding to C2 communications.
11. Describe different approaches to detecting C2 communications, focusing on anomaly detection, DNS monitoring, and beaconing detection.
12. What are some common open-source tools used for tunneling information in C2 communications?

## C2 Communication with iodine

1. Explain the functionality and purpose of iodine in network communication.
2. What model does iodine operate on, and how does it establish a DNS tunnel between client and server?
3. What commands are used to run the iodine server, and what parameters do they require?
4. How can iodine be installed and run on the client device?
5. Explain how network analysts can identify C2 traffic created using iodine in Wireshark.
6. Why might unusually long subdomain strings in DNS queries indicate the presence of Iodine-generated traffic?
7. Describe how the frequency of DNS requests can be an indicator of active DNS tunneling.
8. What type of information might be found in the 'Data' section of DNS queries and responses in Iodine-generated traffic?
9. Describe how consistent targeting of specific domains in DNS requests can indicate DNS tunneling activity.
10. Apart from iodine, what other tunneling protocols can adversaries use to conceal their activities?

## User and Entity Behavior Analytics (UEBA)

1. Explain the purpose and methodology of user and entity behavior analytics (UEBA) in cybersecurity.
2. What are the key aspects of UEBA, and how do they contribute to threat detection?
3. How can UEBA detect security threats through anomalies such as unusual access times and excessive file downloads?
4. What are the benefits of integrating UEBA into threat hunting practices?
5. Describe how UEBA is incorporated into modern security platforms like SIEM, EDR, and XDR solutions.
6. What are some examples of UEBA products and how do they enhance threat detection and response?
7. How does UEBA extend beyond cybersecurity defense?