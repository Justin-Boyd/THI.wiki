# Hunting for IoCs

## Indicators of Compromise (IoCs) - Recap

IoCs are the digital footprints and artifacts that indicate a potential security breach or malicious activity in a network or system. They include unusual patterns of activity, suspicious file changes, and irregular network communications. In threat hunting, some IoCs are more valuable than others since they are harder for adversaries to modify.

## Tools of Choice

Selecting the right tools in threat hunting directly depends on the types of IoCs being searched for. The complexity of tools and effort often aligns with the value of the IoCs according to the Pyramid of Pain model. For example:
* To check IP addresses: Online databases and threat intelligence platforms can be used to check for reputation and history.
* To check domain names: DNS analysis is required to track domain registration and associated IP address changes.

![Tools of Choice](https://github.com/Justin-Boyd/THI/blob/main/Images/Weeks/Week2/Tools%20of%20Choice.png)

## IoC: Hash Values

A hash value can be generated from a file or malware suspected of being relevant to an attack.
* Example: d41d8cd98f00b204e9800998ecf8427e
* Confirmation: Hash values can be compared against databases of known values associated with malware or suspicious files. Exemplary databases include VirusTotal and threat feeds.
* Hunting Approach: Security tools can scan systems for files whose hash values match those in threat intelligence databases.
* Alternation: Adversaries can easily make minor modifications to the original file without changing its harmful functionality, resulting in modified hash values.

## Hash Manipulation Example

Attackers can ensure the hash of known malicious executables is changed by using a hex editor to change non-functional data:
* Adding or removing non-executable code: Inserting comments or modifying strings that don't affect the program's execution.
* Altering encoded metadata: Changing information encoded within the file, such as compilation timestamps, file names, or other attributes that don't impact the executable's behavior.
* Padding with non-functional data: Introducing random data at the end of the file or in areas that do not interfere with the code execution.

## IoC: IP Address

A suspicious IP address might be identified from server or network logs, indicating repeated unauthorized system access attempts.
* Example Range: 192.247.68.0 - 192.247.68.255
* Confirmation: The validity of an IP address as an loC can be confirmed by cross-referencing against threat intelligence databases containing lists of known malicious IP addresses, such as AbuselPDB.
* Hunting Approach: Network monitoring tools and intrusion detection systems can help identify unusual traffic patterns linked to identified addresses.
* Alternation: Adversaries can change their IP addresses frequently using VPNs, proxy servers, and botnets to mask their true IP addresses.

## Looking up IP Addresses

1. Open browser and go to site: Launch your web browser and enter [https://www.abuseipdb.com](https://www.abuseipdb.com) in the address bar.
2. Locate search bar: On the AbuselPDB homepage, identify the IP search bar.
3. Input and search: Type the IP address you're investigating into the search bar and select 'Search' or press 'Enter'.
4. Analyze findings: Examine the search results page, which provides detailed insights into the IP's activities, including abuse reports and trust scores.

![Looking up IP Addresses](https://github.com/Justin-Boyd/THI/blob/main/Images/Weeks/Week2/Looking%20up%20IP%20Addresses.png)

## IoC: Domain Names

Suspicious domain names can often be found in network logs, DNS request logs, or web proxy logs.
* Example: "update-microsoftsecure.com" or "xj28v5gk4zq6.com"
* Confirmation: A threat hunter can confirm a domain name by analyzing the domain's registration details and reputation scores and cross-referencing with threat intelligence databases.
* Hunting Approach: Identifying domain names can be done using SIEM solutions or security services with DNS analysis tools.
* Alternation: An adversary might change domain names by periodically switching to different domains or using domain generation algorithms (DGAs) to constantly create new domains for malicious activities.

## Looking up Domain Registration Details

1. Access a WHOIS lookup service: Open your web browser and navigate to a reputable WHOIS lookup website, such as [who.is](https://who.is).
2. Locate the domain search feature: Find the domain search field on the website, which is usually prominently displayed on the homepage.
3. Enter the domain name: Type the domain name whose registration details you wish to view into the search field. Make sure to exclude "http://" or "https://" and any webpage paths.
4. Perform the search: Click the 'Search' button or press 'Enter' to submit your query.
5. Review the results: The results page will display the domain's registration details, including the registrant's contact information, registrar details, registration dates, and name server information.

![Looking up Domain Registration Details](https://github.com/Justin-Boyd/THI/blob/main/Images/Weeks/Week2/Looking%20up%20Domain%20Registration%20Details.png)

## IoC: Network Artifacts

Network artifacts refer to suspicious network data streams or patterns that can be detected through network intrusion detection systems, packet sniffers, or network flow analyzers.
* Example: Low-volume data transfers occurring consistently, especially during off-hours, to servers in a high-risk jurisdiction.
* Confirmation: Investigate the data's content and destination's reputation and cross-reference with other information to assess the risk associated with the server.
* Hunting Approach: Setting up anomaly detection rules in network analysis tools to flag unusual data transfer patterns and scrutinize data packet contents with packet inspection techniques.
* Alternation: An adversary may alter traffic by using encryption to mask the data content, frequently changing destination servers or mimicking typical traffic patterns to blend in with regular network activity.

## Inspecting Network Traffic

In threat hunting, inspecting network traffic goes beyond real-time monitoring, focusing on comparing network traffic data across different periods. By examining how traffic patterns change over time, threat hunters can identify subtle signs of compromise that may not be evident from a single snapshot of network activity.

![Inspecting Network Traffic](https://github.com/Justin-Boyd/THI/blob/main/Images/Weeks/Week2/Inspecting%20Network%20Traffic.png)

## IoC: Host Artifacts

Host artifacts can be found in file system logs, registry entries, or system audit logs on individual computers or servers.
* Example: An unusual registry entry modification, like an unexpected autorun entry at "HKLM\Software\Microsoft\Windows\CurrentVersion\Run".
* Confirmation: Comparing the observed artifact against known and trusted baselines, checking digital signatures of files, or using antivirus scans to identify known malicious patterns.
* Hunting Approach: Threat hunters can use endpoint detection and response (EDR) tools, conduct forensic analysis of potentially affected systems, or employ scripts to scan for known improper signatures or unusual system changes.
* Alternation: An adversary might change host artifacts by altering file names and modifying registry paths, but the amount of options might be restricted.

## Registry Location for Autoruns

While the registry is vast, there are easy ways to identify programs set to start automatically, such as using Sysinternals' Autoruns. In the Autoruns interface, users can view and analyze autorun entries under the 'Logon' tab. Each listed item includes details about its source, path, and registry or file system location.

![Registry Location for Autoruns](https://github.com/Justin-Boyd/THI/blob/main/Images/Weeks/Week2/Rregistry%20Location%20for%20Autoruns.png)

## IoC: Tools

Tools used by adversaries can be identified in system logs, security event logs, or network traffic analysis, depending on the tool's signatures.
* Example: Detecting a known penetration testing tool like "Mimikatz" being executed in the environment.
* Confirmation: A threat hunter might confirm the use of a tool by examining its behavior or by comparing it against a database of known malicious tools and their signatures.
* Hunting Approach: Threat hunters may use an IDS, analyze process execution logs with SIEM systems, or use behavior-based detection mechanisms in antivirus or endpoint protection platforms.
* Alternation: An adversary may customize or obfuscate standard tools or create new ones to evade detection, but this requires advanced knowledge and time.

## Obfuscating Tool Example: Shellter

There are many tools for obfuscating different types of executables and code; one example is Shellter. Shellter provides dynamic binary obfuscation capabilities that are specifically tailored for Windows Portable Executables (PE). Unlike traditional obfuscation methods that merely alter static code patterns, Shellter uses a more sophisticated approach by injecting custom code into legitimate binaries without affecting their original functionality.

![Obfuscating Tool Example: Shellter](https://github.com/Justin-Boyd/THI/blob/main/Images/Weeks/Week2/Obfuscating%20Tool%20Example%20Shellter.png)

## IoC: TTPs

Tactics, techniques, and procedures (TTPs) are generally identified through a combination of log analysis, network traffic patterns, and system behavior observations.
* Example: An example of a TTP IoC might be a repeated pattern of lateral movement within a network, such as the use of pass-the-hash.
* Confirmation: Correlating observed activities with known adversary behaviors using attack pattern frameworks like MITRE ATT&CK to match tactics and techniques.
* Hunting Approach: Threat hunters employ behavioral analytics and conduct regular network and system logs audits to identify abnormal patterns indicative of adversary methodologies.
* Alternation: An adversary might change TTPs by varying their attack methodologies, adopting new techniques, or using different tools and procedures to evade detection and maintain operational security. However, adversaries are very unlikely to do so voluntarily.

## Consider the Real World Scenario

* In which of the IoC categories identified by the threat hunting team will log management solutions have the greatest impact on enhancing monitoring capabilities?
* How do obfuscation techniques challenge the threat hunting process and what strategies can be employed to counteract these tactics?

## Knowledge Check

Which of the following is NOT a method for altering hash values?

A. Changing encoded metadata.

B. Using a different filename.

C. Adding non-executable code.

D. Padding with non-functional data.

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

Which of the following tools can be used for DNS analysis of domain names?

A. WHOIS lookup services

B. Hex editors

C. De-obfuscation software

D. AbuseIPDB

<details><summary>Answer</summary>
  <pre>
  A
  </pre>
</details>

Adversaries can easily alter TTPs to evade detection.

<details><summary>Answer</summary>
  <pre>
  False - While adversaries can change TTPs, they are unlikely to do so voluntarily due to the complexity and risk of detection.
  </pre>
</details>

## Summary

* IoCs are crucial for identifying potential security breaches, with some being more challenging for adversaries to alter.
* The selection of threat hunting tools should align with the types of IoCs being searched for, guided by the Pyramid of Pain model.
* Hash values, although easily altered, can be effectively checked against known databases for malware association.
* IP addresses and domain names require cross-referencing with threat intelligence databases to confirm suspicious activity.
* Network and host artifacts offer insights into unusual patterns that could indicate compromise, necessitating tools like network analyzers and EDR solutions for investigation.
* Understanding the behavior of tools used by adversaries, including obfuscation methods, is essential for effective threat detection.
* Recognizing and confirming TTPs involves correlating observed activities with known adversary behaviors, utilizing frameworks like MITRE ATT&CK.

# Tools for Threat Hunting

In threat hunting, three main types of tools are utilized: Log management systems, SIEM solutions, and EDR solutions.

Log Management Systems
* Collect and store log data from various sources.
* Facilitate historical data analysis to identify past incidents.
* Essential for compliance and auditing purposes.

SIEM Solutions
* Aggregate and analyze data from different sources in real time.
* Provide correlation of events and alerting for potential threats.
* Often include advanced features like Al and machine learning for predictive analysis.

EDR Solutions
* Focus on monitoring and responding to threats on endpoint devices
* Provide detailed forensic data and analysis capabilities.
* Enable real-time response and mitigation against attacks.

## Log Management Systems

Splunk
* A powerful and versatile log management tool widely used for monitoring, searching, analyzing, and visualizing machine-generated data in real time.

Elasticsearch, Logstash, and Kibana (ELK Stack) 
* An open-source collection of three tools that provide a complete log analysis platform.

Graylog 
* An open-source log management tool known for its simplicity and efficiency in handling large amounts of data.

## SIEM Solutions

Splunk Enterprise Security (ES) 
* A scalable and comprehensive solution for real-time threat detection, analysis, and response.

IBM QRadar 
* An integrated analytics solution that helps organizations detect, prioritize, and respond to threats.

Microsoft Sentinel 
* A cloud-native SIEM solution that provides intelligent security analytics across enterprise environments.

## Using a SIEM for Monitoring vs Hunting

While a SIEM is often referred to as a monitoring solution, it can be used for threat hunting by changing the usage perspective.

| Aspect | SIEM for Monitoring | SIEM for Hunting |
| :--- | :--- | :--- |
| Usage | SIEM is used for continuous surveillance primarily to detect known threats and compliance violations through real-time analysis. | The focus is on proactively searching for sophisticated, often unknown threats that bypass standard monitoring. |
| Methodology | Relies on predefined rules and automated alerts to identify potential threats. | Involves formulating hypotheses and manually sifting through data to uncover subtle or hidden threats. |
| Outcome | Immediate identification and response to active threats, maintaining ongoing compliance. | Discovery of advanced threats and strengthening security measures based on a nuanced understanding of the threat landscape. |

## EDR Solutions

CrowdStrike Falcon 
* A cloud-native platform offering real-time threat detection and automated response.

Carbon Black Cloud 
* A cloud-native solution that combines prevention, detection, and response capabilities using a single agent and console.

Microsoft Defender for Endpoint 
* Part of Microsoft's 365 security stack, it offers integrated protection against various threats targeting endpoints.

## Log Management, SIEM, and EDR as Modern Products

Traditionally, these tools were distinct, each serving specific needs: Log management for data storage and compliance, SIEM for security analysis, and EDR for endpoint security. Modern cybersecurity products are increasingly integrating these functionalities into unified solutions. This convergence aims to provide comprehensive security insights and streamlined operations. For example, ELK is often used as a SIEM, while Microsoft Sentinel can be used to execute response strategies.

## Integrated Functions Benefits and Challenges

Benefits
* Enhanced visibility: Combining log data with EDR enriches context, aiding in more effective threat detection and response.
* Simplified management: A unified platform reduces complexity in managing separate tools and processes.
* Cost efficiency: Integrated solutions can be more cost-effective than purchasing and maintaining multiple separate tools.

Challenges
* Overlapping features: Similar functionalities across tools can lead to confusion in selecting the right product.
* Complexity: Ensuring seamless integration and compatibility between different systems can be challenging.
* Skillset requirements: Staff may require broader skill sets to use integrated platforms effectively.

## The Newer XDR

Today, it's common to see a newer term used: Extended detection and response (XDR). XDR is an integrated security solution that goes beyond endpoints, including network, cloud, and application data for threat detection and response. XDR extends the capabilities of EDR by correlating data across a broader spectrum of sources, providing a more holistic view of threats and enabling a more coordinated response strategy. It suits organizations seeking comprehensive security across their entire IT ecosystem.

## XDR Common Components

An XDR solution typically consists of four main components: Agents, indexers, servers, and dashboards.

Agents:
* Capture and collect data from various sources.
* Act as the first point of contact in data acquisition.

Indexers:
* Organize and store data for efficient retrieval.
* Play a crucial role in data processing and management.

Servers:
* Centralize data storage and processing.
* Facilitate advanced data analysis and correlation.

Dashboards:
* Provide a user interface for data visualization and interaction.
* Enable threat hunters to identify patterns and anomalies.

## Looking Beyond Individual Stations

When hunting for IoCs, such as host/network artifacts, tools, and TTPs, utilizing SIEM and EDR solutions is essential for effective threat hunting. The primary advantage of integrating SIEM and EDR solutions is their ability to cross-reference events across various systems, enhancing threat detection and response capabilities.

## Understanding Events from Context

Security events have different meanings depending on the context in which they occur. For example, a failed login often occurs when a user tries and fails to access a system; however, it could be due to typing errors, forgotten passwords, or unauthorized access attempts. Judging by the context, interpretations of failed logins could be:
* A single failed login is usually not alarming. It's often a result of user error.
* Several failed logins, especially across different systems, can indicate a coordinated attack attempt.
* Numerous failed attempts in a short period significantly increase suspicion.

## Consider the Real World Scenario

* Given the examples of tools provided (e.g., Splunk, ELK Stack, CrowdStrike Falcon), what criteria should guide BrightWash Manufacturing's IR team in selecting the most appropriate tool(s) for their specific needs?
* How does XDR's ability to correlate data across a broader spectrum of sources enhance an organization's threat hunting capabilities?

## Knowledge Check

Which of the following tools are primarily used for log management? (Select all that apply.)

A. Microsoft Sentinel

B. Splunk

C. CrowdStrike Falcon

D. IBM QRadar

<details><summary>Answer</summary>
  <pre>
  A, B, and D
  </pre>
</details>

Which functionalities are expected from EDR solutions? {Select all that apply.)

A. Encrypt data for secure communication.

B. Monitor and respond to threats on endpoints.

C. Provide forensic data and analysis capabilities.

D. Enable real-time correlation and mitigation.

<details><summary>Answer</summary>
  <pre>
  B, C, and D
  </pre>
</details>

SIEM solutions cannot aggregate data from different sources if they have different operating systems.

<details><summary>Answer</summary>
  <pre>
  False -  SIEM solutions are designed to aggregate and analyze data from various sources in real time regardless of the OS.
  </pre>
</details>

## Summary

* Threat hunting utilizes log management systems, SIEM solutions, and EDR to collect, analyze, and respond to security threats.
* Modern cybersecurity products integrate these functionalities, offering comprehensive insights and streamlined operations, though challenges such as overlapping features and integration complexity may arise.
* Tools like Splunk, ELK Stack, and CrowdStrike Falcon are examples of solutions in each category, chosen based on specific organizational needs.
* Extended detection and response (XDR) solutions provide a holistic view of threats by correlating data across various sources, extending beyond traditional endpoint security solutions.
* Essential components of XDR solutions include agents for data capture, indexers for data organization, servers for central data processing, and dashboards for interactive data visualization.
* The integration of SIEM and EDR enhances the ability to detect and respond to threats by allowing cross-referencing of events across systems, which is crucial for identifying complex threats like coordinated attack attempts.

# Hunting Using Wazuh

## From OSSEC to Wazuh

OSSEC is a versatile, open-source tool designed to monitor system logs and file integrity and detect unauthorized system changes.
* Real-time monitoring: It continuously monitors system logs for signs of intrusion, error, or misuse.
* File integrity checking: Regularly checks system file integrity, ensuring no unauthorized changes.
* Active response capabilities: Capable of executing predefined actions when specific criteria are met, enhancing system security.
* Extensive platform support: Works across different platforms, making it a flexible solution for various IT environments.

While still being maintained, nowadays, OSSEC is used more as a foundation for other projects like Wazuh.

## OSSEC vs EDR

While much of the OSSEC functionality may seem like an EDR, OSSEC is considered a host-based intrusion detection system (HIDS).
* Focus on compliance and management: OSSEC primarily provides log analysis, file integrity monitoring, and compliance management.
* Lack of behavioral analysis: Unlike EDR solutions, OSSEC does not specialize in real-time behavioral analysis of endpoints.
* Limited remediation capabilities: OSSEC offers basic response actions, whereas EDR solutions provide advanced remediation tools for endpoint threats.

## Wazuh

Wazuh is an open-source security monitoring solution primarily classified as a SIEM that is built on top of OSSEC and other projects. Unlike a SIEM, which only helps in threat detection, Wazuh is also capable of incident response and compliance auditing. In that way, Wazuh has several benefits that make it stand out:
* Threat detection: Utilizes advanced analytics and signature-based methods.
* Incident response: Streamlines the process with integrated response capabilities.
* Compliance management: Assists in meeting regulatory requirements like GDPR and PCI DSS.
* Integration: Compatible with a variety of tools and platforms.
* Customization: Highly configurable to suit specific organizational needs.

## Wazuh Components

Wazuh integrates various technologies for enhanced threat detection and response.
* OSSEC integration: Uses the OSSEC HIDS and agents, enhancing its capabilities with additional features and integrations.
* ELK Stack: Utilizes Elasticsearch, Logstash, and Kibana for efficient log management, data indexing, and visualization.
* File integrity monitoring: Employs real-time monitoring to detect unauthorized changes in critical system files and configurations.
* Vulnerability detection: Integrates with vulnerability databases to identify and assess potential security weaknesses in the system.
* Compliance management: Supports regulatory compliance by aligning with standards like PCI DSS, GDPR, and HIPAA through comprehensive reporting.

## Wazuh Deployment

A Wazuh deployment involves setting up various components, including agents, indexer, server, and dashboard, as mentioned previously.

Agents:
* Installed on monitored systems.
* Collects and forwards security data to the server.

Indexer:
* Stores and indexes security data.
* Facilitates complex search operations for threat hunting.

Server:
* Central component that manages data processing and rule execution.
* Coordinates with agents and the indexer.

Dashboard:
* Provides a user interface for monitoring and analysis.
* Offers visualizations and real-time data insights.

## Wazuh Setup

The installation process can be complex, but Wazuh provides an installation assistant script to simplify it. All that is left is to connect remotely to the target server and execute the installation assistant. In turn, the script uses a supplied configuration file and prompts users to select the components they want to install (Wazuh server, Wazuh indexer, or Wazuh dashboard). Then, it automatically installs the required packages and adjusts the needed configurations. The official documentation is available on [Wazuh's documentation page](https://www.google.com/url?q=https://documentation.wazuh.com/current/installation-guide/index.html&sa=D&source=editors&ust=1733963533823232&usg=AOvVaw2Uh_SJ_CUVuPhVxAc5FZVd).

## Wazuh Server

When accessing the Wazuh server for the first time, it provides a comprehensive view of your security data, offering insights and real-time monitoring.
* Security events: Displays real-time alerts and security incidents.
* Compliance monitoring: Tracks compliance with PCI DSS, GDPR, and HIPAA standards.
* System inventory: Offers detailed information about registered agents, including OS, version, and active modules.
* Threat intelligence: Integrates threat feeds for updated information on potential threats.

![Wazuh Server](https://github.com/Justin-Boyd/THI/blob/main/Images/Weeks/Week2/Wazuh%20Server.png)

## Agent Deployment

1. Agent package: Obtain your operating system's appropriate Wazuh agent through the Deployment Wizard.
2. Installation: Run the installation command specific to your OS.
3. Configuration: Edit the agent configuration file to specify the manager's IP address.
4. Connection verification: Ensure the agent is connected to the Wazuh manager.
5. Agent control: Use the agent control program to check the agent's status.

![Agent Deployment](https://github.com/Justin-Boyd/THI/blob/main/Images/Weeks/Week2/Agent%20Deployment.png)

## Agent Installation on Windows

Wazuh agents operate with a management and configuration system fundamentally identical to that of OSSEC, ensuring a seamless transition and familiarity for users.
* Deployment: Wazuh and OSSEC agents can be deployed across various platforms through a command that downloads and installs the agent.
* Configuration files: The agent configuration files in Wazuh remain structurally similar to OSSEC, facilitating easy migration or understanding for those familiar with OSSEC.
* Functionality: Core functionalities like log analysis, file integrity monitoring, and intrusion detection are handled similarly in both systems.

![Agent Installation on Windows](https://github.com/Justin-Boyd/THI/blob/main/Images/Weeks/Week2/Agent%20Installation%20on%20Windows.png)

## Wazuh Configuration File

The Wazuh agent configuration file, ossec.conf, can be accessed from the Agent Manager > View and defines agent behavior and data reporting. It is XML-based, requiring precise syntax for effective configuration divided into specific areas like <global>, <syscheck>, < rootcheck>, and <local file>.
* <global> Sets overall agent settings like agent name, log level, and server IP.
* <syscheck> Configures file integrity monitoring parameters, such as frequency of checks and directories to monitor.
* <rootcheck> Determines rootkit detection settings, including the time interval between scans.
* <local file> Specifies local log files to be monitored, defining log format and file paths.

![Wazuh Configuration File](https://github.com/Justin-Boyd/THI/blob/main/Images/Weeks/Week2/Wazuh%20Configuration%20File%20Example.png)

## Wazuh Modules

Once the agent has been connected, valuable information will be available in the Wazuh server:
* Log data analysis: Wazuh agents collect and analyze log data from various sources, providing insights into system and network activities that can indicate potential security threats.
* File integrity monitoring (FIM): Wazuh continuously monitors critical system and configuration files for unauthorized changes, alerting on potential malicious activities.
* Vulnerability detection: The tool scans for vulnerabilities in the software installed on the agent-hosted systems, offering timely alerts for any detected security weaknesses.

## Hunting in Wazuh

To access the data collected by Wazuh agents, navigate to the 'Security Events' section of the Wazuh dashboard. This centralized interface provides a real-time overview of all security-related events across your monitored environment. Alternatively, each agent can be inspected individually by navigating to 'Agents' and choosing the agent in focus.

![Hunting in Wazuh](https://github.com/Justin-Boyd/THI/blob/main/Images/Weeks/Week2/Hunting%20in%20Wazuh.png)

## Consider the Real World Scenario

* How can Wazuh's customization and integration capabilities be leveraged to enhance BrightWash Manufacturing's security infrastructure?
* How do agents contribute to the overall effectiveness of security monitoring and what are the challenges associated with managing these agents in a diverse IT environment?

## Knowledge Check

What is the primary purpose of file integrity monitoring (FIM) in Wazuh?

A. To ensure data privacy.

B. To detect unauthorized changes in system files.

C. To alert on system performance issues.

D. To manage user permissions.

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

Wazuh supports compliance management for standards like GDPR and PCI-DSS.

<details><summary>Answer</summary>
  <pre>
  True
  </pre>
</details>

OSSEC and Wazuh agents are fundamentally different and cannot be deployed in similar environments.

<details><summary>Answer</summary>
  <pre>
  False - Wazuh is an evolution of OSSEC and their agents operate with fundamentally identical management and configuration.
  </pre>
</details>

## Summary

* Wazuh is a versatile, open-source security monitoring solution designed for threat detection, incident response, and compliance management, evolving from OSSEC with enhanced capabilities.
* It integrates with technologies like the ELK Stack for efficient log management and data visualization, providing a comprehensive security analysis platform.
* Key components of Wazuh include file integrity monitoring for detecting unauthorized changes, vulnerability detection for identifying security weaknesses, and compliance management for adhering to regulatory standards.
* Wazuh deployment involves setting up an indexer, server, dashboard, and agents, with the installation assistant simplifying the process through a guided configuration.
* Wazuh agents, installed across monitored systems, are crucial for collecting security data, analyzing log data, monitoring file integrity, and detecting vulnerabilities, contributing significantly to the overall security posture.
* The transition from traditional HIDS like OSSEC to integrated solutions like Wazuh and further to EDR systems represents an evolution in threat detection and response capabilities, with a focus on comprehensive endpoint security and real-time incident management.

# The Power of Visualization

## Data Visualization

Data visualization in threat hunting refers to creating graphical representations of data to identify patterns, anomalies, and trends that may indicate cybersecurity threats. It transforms complex data sets into visual formats that are easier to understand and analyze, enabling threat hunters to grasp the situation and make informed decisions quickly.

## How Data Visualization Assists Hunters

Effective data visualization in threat hunting aids for several reasons:
* Speeds up threat detection: Visuals can convey complex information quickly, reducing the time to identify potential threats.
* Facilitates communication: Graphical representations can be more easily shared and understood across teams, enhancing collaboration.
* Improves decision-making: By providing a clear overview of the data, visualizations aid in making more accurate and timely decisions.

## Built-In Visualization Tools

Most contemporary threat hunting platforms are equipped with advanced visualization features to enhance threat detection and analysis, including:
* Customizable dashboards: Modern platforms provide flexible dashboards that can be personalized to display relevant security metrics, aiding in quick identification of threats.
* Real-time data visualization: These platforms support live data feeds, enabling continuous monitoring and immediate visual feedback on potential security events.
* Interactive analysis tools: Built-in visualization tools often include interactive elements, allowing one to explore data more deeply by zooming, filtering, and drilling into specific details.

## Visualization in Wazuh

Wazuh provides several graphical interfaces that aggregate and visualize data from various sources, providing a unified view of an organization's security posture. These customizable dashboards include multiple formats, such as charts, tables, and maps, making them particularly useful for tracking compliance with regulations like GDPR, PCI DSS, and HIPAA.

![Visualization in Wazuh](https://github.com/Justin-Boyd/THI/blob/main/Images/Weeks/Week2/Visualization%20in%20Wazuh.png)

## Dedicated Visualization Tools

Dedicated data analytics and visualization tools are software solutions designed to analyze large data sets and present the findings in an understandable and visually appealing format. These tools offer analysts more robust functionality, allowing them to sift through vast volumes of data to identify potential security threats and vulnerabilities. They can be loaded with information from spreadsheet reports or directly integrated with SIEM, EDR, or log management platforms.

## Data Analytics Tools

Various data analytics and visualization tools are available, each offering unique features and capabilities to aid in efficiently identifying and mitigating security threats.
* Power BI: Offers robust data integration, real-time analytics, and interactive visualization capabilities.
* Tableau: Well known for its impressive data visualization, easy-to-use interface, and capacity to handle sizable data sets.
* Qlik: Known for its advanced data integration and analytics engine, which improves data discovery and generates insights suitable for complex analysis.

## Combining Analytics with AI

Most modern data analytics and visualization tools use machine learning algorithms and other Al technologies to analyze, interpret, and visualize large data sets. This integration allows for more efficient data processing, uncovering hidden patterns, and providing actionable insights with minimal human intervention. AI augments data analytics by automating complex processes, enabling predictive analysis, and facilitating decision-making through advanced data interpretation.

## Uses for Analytics

* Automated data visualization: AI tools can automatically suggest the most effective ways to visualize data, making it easier to comprehend complex data sets.
* Intelligent data formatting: AI enhances data preparation by cleaning, structuring, and transforming data, saving time and reducing errors.
* Interactive data exploration: AI-powered analytics platforms allow users to ask natural language questions about their data, making data exploration more accessible.

## Asking Your Data

One example of the ability to interact with data using questions is Power BI's Natural Language Query feature, which leverages advanced AI to allow users to interact with their data using everyday language. Users can receive immediate visualizations and insights by typing questions in natural language.

![Asking Your Data](https://github.com/Justin-Boyd/THI/blob/main/Images/Weeks/Week2/Asking%20Your%20Data.png)

## Consider the Real World Scenario

* How can enhanced data visualization improve the speed and accuracy of threat analysis at BrightWash Manufacturing?
* Given the array of visualization tools available (e.g., Power BI, Tableau, Qlik), consider the factors that should influence BrightWash Manufacturing's choice of visualization tool.

## Knowledge Check

Data visualization in threat hunting primarily helps:

A. Reduce the storage space for data.

B. Speed up the detection of potential threats.

C. Decrease the need for collaboration among teams.

D. Eliminate the need for data analysis.

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

What is a benefit of using dedicated data analytics and visualization tools in threat hunting?

A. Analyzing and visualizing vast volumes of data efficiently.

B. Eliminating the need for cybersecurity expertise.

C. Reducing the importance of compliance standards like GDPR.

D. Allowing multiple teams to operate independently.

<details><summary>Answer</summary>
  <pre>
  A
  </pre>
</details>

Wazuh does not offer any data visualization capabilities for threat hunting.

<details><summary>Answer</summary>
  <pre>
  False - Wazuh provides graphical interfaces with customizable dashboards for aggregating and visualizing security data.
  </pre>
</details>

## Summary

* Data visualization is crucial in threat hunting for transforming complex data sets into understandable visual formats, aiding in rapidly detecting cybersecurity threats and facilitating decision-making.
* Tools like Wazuh offer built-in visualization features, including customizable dashboards and real-time data visualization, which are handy for compliance tracking and threat analysis.
* Dedicated data analytics and visualization tools such as Power BI, Tableau, and Qlik offer advanced capabilities for handling and visualizing large volumes of data, making them invaluable for identifying and mitigating security threats.
* The integration of AI with data analytics tools enhances data processing efficiency, enables predictive analysis, and supports interactive data exploration, allowing for a more nuanced understanding of threat data through features like natural language queries.
* The choice of visualization tools and the integration of AI in data analytics should be guided by the organization's specific needs, the complexity of the data, and the existing cybersecurity infrastructure.