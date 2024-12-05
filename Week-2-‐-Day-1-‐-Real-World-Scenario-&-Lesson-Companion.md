# Scenario:

## Engaging in a Hunt

You and the rest of the IR team have embarked on a comprehensive journey. Armed with a list of potential IoCs, each requires a different method to be confirmed. Hash values must be looked up and network traffic needs to be examined to uncover any malicious footprint. The team aims to map the information gathered to the tools required for the best results.

As the current security systems did not pick up anything, you suggest a different approach: Using Wazuh, an open-source solution, to enhance monitoring capabilities. With Wazuh's robust components, including agents for all personal computers and servers and a well-structured configuration file, the team will be able to visualize data more effectively and make sense of the data collected to advance the hunt.

## Task 1: Define the Dependencies

* What are the key factors that influence the scenario?
* What are the prerequisites required to understand the scenario?
* What are the main assumptions underlying the scenario?
* What external factors can affect the outcome of the scenario?

## Task 2: Assess the Needs

* What is the purpose of the scenario and what needs does it aim to address?
* What skills or knowledge are needed to successfully address the needs of the scenario?
* What resources are required to address the needs of the scenario and how can they be acquired?

## Task 3: Create an Implementation Plan

* What are the main steps required to implement the solution to the scenario?
* What resources (e.g., materials, personnel, time, budget) are needed to implement the solution?
* What potential challenges or obstacles may arise during the implementation process and how can they be overcome?

# Lesson Companion

## Threat Hunting Tools and Techniques

Use this lesson companion to help you retain and synthesize the information that is integral to your progress. As you engage with the lesson material alongside your instructor, take note of key points and extract pertinent details.

## Hunting for IoCs

1. Define indicators of compromise (IoCs) and mention examples of IoCs that indicate potential security breaches.
2. Why is it important to select the right tools in threat hunting based on the types of IoCs being investigated?
3. How are hash values used as IoCs in threat hunting?
4. How can attackers manipulate hash values to evade detection?
5. List the steps involved in looking up IP addresses using AbuseIPDB.
6. What are the differences between using DNS analysis tools and SIEM solutions to identify domain names as IoCs?
7. How can threat hunters differentiate between normal and abnormal network traffic?
8. What are host artifacts? Mention examples of suspicious artifacts.
9. Explain the purpose of obfuscation tools like Shellter and how they can be utilized by attackers to evade detection.
10. Define what tactics, techniques, and procedures (TTPs) are and explain their significance as IoCs in threat hunting.

## Tools for Threat Hunting

1. What are the three main types of tools utilized in threat hunting and what are their primary functions?
2. Compare and contrast Splunk, ELK Stack, and Graylog in terms of their features, scalability, and suitability for different organizational needs.
3. What distinguishes Splunk Enterprise Security (ES), IBM QRadar, and Microsoft Sentinel as SIEM solutions?
4. How do EDR solutions enhance endpoint security and enable real-time response to threats?
5. What is driving the convergence of log management, SIEM, and EDR solutions into unified platforms in modern cybersecurity?
6. What challenges do organizations face when implementing integrated security solutions and how can these challenges be mitigated?
7. How does extended detection and response (XDR) differ from traditional EDR solutions and what advantages does it offer for threat detection and response?
8. Describe the main components of an XDR solution and their respective roles in threat detection and response.
9. How do SIEM and EDR solutions complement each other in cross-referencing events for threat detection?
10. Why is it crucial for threat hunters to analyze security events within the context of the broader IT environment and organizational activities?

## Hunting Using Wazuh

1. What are the key features of OSSEC and how has its role evolved since the emergence of Wazuh?
2. Compare the functionalities of OSSEC and EDR solutions in terms of threat detection, response capabilities, and compliance management.
3. What distinguishes Wazuh from traditional SIEM solutions and how does it address the shortcomings of OSSEC?
4. Describe the components of Wazuh and their roles in threat detection, incident response, and compliance management.
5. Fill in the chart describing the differences between using SIEM for monitoring and using SIEM for hunting:

| Aspect | SIEM for Monitoring | SIEM for Hunting |
| :--- | :--- | :--- |
| Usage |  |  |
| Methodology |  |  |
| Outcome |  |  |

6. Explain the steps involved in deploying Wazuh components.
7. How does the Wazuh server facilitate security incident management and compliance reporting?
8. What steps are involved in deploying Wazuh agents? How do they contribute to system security?
9. Describe the deployment process of Wazuh agents on Windows systems and compare it to the deployment on other platforms.
10. How does the configuration file facilitate customization and optimization of Wazuh agents for specific organizational needs?
11. What functionalities do Wazuh modules offer and how do they contribute to threat detection and vulnerability management?
12. Describe the process of threat hunting using Wazuh, including accessing security events and inspecting individual agents.

## The Power of Visualization

1. Explain the importance and benefits of data visualization in threat hunting.
2. How does effective data visualization facilitate communication and collaboration among threat hunting teams?
3. Describe the advanced visualization features available in threat hunting platforms.
4. How does Wazuh utilize graphical interfaces to aggregate and visualize security data?
5. What advantages do dedicated visualization tools offer over built-in visualization features in threat hunting platforms?
6. Compare and contrast the features of Power BI, Tableau, and Qlik in terms of data integration, analytics, and visualization.
7. How do modern data analytics and visualization tools integrate AI technologies to enhance threat hunting?
8. How does AI enhance data preparation, visualization, and exploration in threat hunting?
9. Describe Power BI's Natural Language Query feature and its benefits when interacting with data.