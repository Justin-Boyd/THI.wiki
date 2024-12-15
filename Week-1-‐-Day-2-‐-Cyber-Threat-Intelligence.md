# Cyber Threat Intelligence (CTI) Overview

Cyber threat intelligence is the organized, analyzed, and refined information collection process of potential or current cyberattacks that threaten an organization.
* Goal: Aims to inform decision-makers about the threats.
* Sources: Includes open-source intelligence, social media, deep and dark web, etc.
* Output: Produces threat information such as IoCs and TTPs of adversaries.

## Importance of Threat Intelligence

Threat intelligence plays a crucial role in enhancing the efficiency and effectiveness of threat hunting activities.
* Provides context to security alerts, helping differentiate false positives from actual threats.
* Helps in anticipating the attacker's methods and motives, improving proactive defense.
* Enhances situational awareness, keeping security teams informed about emerging threats.

## Threat Hunting with vs Without Threat Intelligence

| Aspect | Threat Hunting Without TI | Threat Hunting with TI |
| :--- | :--- | :--- |
| Efficiency | More time-consuming due to lack of direction. | More efficient and focused, with informed decision-making. |
| Security | Higher risk of overlooking sophisticated threats. | Better equipped to identify and mitigate advanced threats. |
| Approach | Reactive approach that often depends on known indicators. | Proactive stance, adapting to evolving threat landscapes. |

## Threat Intelligence Types and Sources

There are several types of threat intelligence, each with distinct characteristics and sources:

| Aspect | Characteristics | Sources |
| :--- | :--- | :--- |
| Strategic | Long-term trends, threat motivations, impact on business. | Government reports, industry analyses. |
| Tactical | Specific attack methods, technical details, vulnerabilities. | Security bulletins, commercial feeds. |
| Operational | Details about specific threats and attacks, real-time information. | Law enforcement, incident reports. |
| Technical | Data-driven, IoCs, malware signatures. | Open-source databases, threat intelligence platforms. |

## Open-Source Intelligence

Open-source threat intelligence refers to the process of gathering information from publicly accessible sources about potential or current attacks targeting organizations. This may include many data sources like hacker forums, social media, open databases, and news reports.

## Open-Source Intelligence Examples

* Security Blogs and Websites: Platforms like Krebs on Security and Schneier on Security offer expert insights and analyses about the latest cyberthreats and trends, providing valuable information for security professionals.
* Open Databases and Repositories: Tools like Shodan and databases such as the Common Vulnerabilities and Exposures (CVE) database provide detailed information about known vulnerabilities and exposures, crucial for understanding potential security threats.
* Technical Documentation and White Papers: Many organizations publish white papers and technical documents that offer in-depth analyses and information about specific cybersecurity threats and mitigation strategies.

## Commercial Threat Intelligence

Commercial threat intelligence sources operate as a service that provides organizations with specialized, often real-time information about emerging cyberthreats and vulnerabilities. Like open-source intelligence, it provides several benefits:
* Specialization: Tailored intelligence specific to industry or threat types.
* Real-Time Updates: Timely information about new threats and vulnerabilities.
* Expert Analysis: Insights and context from cybersecurity experts.
* Integration Capabilities: Easy incorporation into existing security systems.

## Governmental Threat Intelligence

Some organizations, especially those responsible for critical national infrastructure, might require more sensitive information. Government sources of threat intelligence provide essential insights into national and international cyberthreats and security incidents. This intelligence often includes information about global cyberthreats, espionage, and state-sponsored attacks.

## Consider the Real World Scenario

* Considering the irregular login attempts observed, what specific types of threat intelligence (strategic, tactical, operational, technical) should BrightWash Manufacturing prioritize to develop a more accurate hypothesis about the potential cyberattack?
* What measures can BrightWash Manufacturing implement to ensure that their gathered threat intelligence is effectively used to simulate the suspected attack scenario, thereby improving their security posture and response capabilities?

## Knowledge Check

What is the primary goal of cyber threat intelligence (CTI)?

A. To provide technical support to IT teams.

B. To inform decision-makers about the threats.

C. To market security products.

D. To train new employees.

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

Which type of threat intelligence focuses on specific attack methods and technical details?

A. Tactical

B. Strategic

C. Operational

D. Technical

<details><summary>Answer</summary>
  <pre>
  A
  </pre>
</details>

Governmental threat intelligence is crucial for organizations responsible for critical national infrastructure.

<details><summary>Answer</summary>
  <pre>
  True
  </pre>
</details>

## Summary

* Cyber threat intelligence (CTI) is the process of collecting, analyzing, and refining information about cyberthreats.
* CTI aims to inform decision-makers and enhance the efficiency and effectiveness of threat hunting activities. 
* Threat intelligence sources include open-source intelligence, social media, deep and dark web, and more, producing information like IoCs and TTPs.
* Without threat intelligence, threat hunting is more time-consuming and reactive, whereas with it, the process becomes more efficient, focused, and proactive.
* Types of threat intelligence include strategic, tactical, operational, and technical, each with unique characteristics and sources.
* Open-source intelligence, derived from publicly available sources, includes data from hacker forums, social media, open databases, and news reports.
* Commercial threat intelligence offers specialized, real-time information with benefits like expert analysis and integration capabilities.
* Governmental threat intelligence provides insights into global cyberthreats, espionage, and state-sponsored attacks, crucial for critical infrastructure.

# CTI Feeds and Platforms

## Threat Feeds

Out of the various sources for CTI, some are more practical and actionable. For example, blog posts and whitepapers offer detailed analysis and comprehensive views. Threat feeds provide concise, actionable intelligence. Additionally, unlike blog posts and whitepapers that are primarily educational and provide in-depth knowledge, threat feeds are operational and can assist in immediate threat detection and response.

## Threat Feeds in Security Products

Some security products, like CrowdStrike and Proofpoint, integrate threat intelligence feeds into their products, enabling some threat hunting capabilities. However, despite the benefit of having global threat data combined with user-specific patterns, it could result in reliance on a limited set of data sources.

## Threat Intelligence Platforms

The alternative for relying on an integrated threat intelligence feed is to use one of the publicly available threat intelligence platforms:
* AlienVault OTX (Open Threat Exchange): A popular open-source threat intelligence platform where security professionals and researchers can share information about emerging threats.
* IBM X-Force Exchange: This cloud-based threat intelligence sharing platform enables users to research threats, collaborate with peers, and take action based on the latest intelligence.
* FBI lnfraGard: The result of an FBI-private sector partnership. It allows public and private entities to work with the US government to share critical infrastructure information faster.

## Parsing Threat Intelligence

Threat intelligence feeds are not intended to be read by humans; automating the parsing of information from threat feeds is crucial for maximizing efficiency and effectiveness in threat hunting.
* Speeds Up Detection: Automation allows for quicker identification of threats, reducing response time.
* Consistency in Analysis: Ensures uniform data analysis, minimizing human error.
* Scalability: Facilitates handling large volumes of data, which is impractical manually.

## Correlating CTI

Threat intelligence feeds might be packed with information, so while collecting and analyzing threats are the first steps toward threat hunting, correlation with the organizational infrastructure allows an organization to take a proactive approach. By cross-checking the specific vulnerabilities and assets within their own environment, organizations can prioritize their defenses and be relevant against the threats most likely to impact them.

## How Threat Intelligence Is Shared

While there is no specific format for sharing threat intelligence, most feeds and platforms will support STIX and TAXII.
* STIX (Structured Threat Information eXpression) is a standardized language used to describe cyberthreat information in a consistent and machine-readable format.
* TAXII (Trusted Automated eXchange of Indicator Information) is a protocol for the secure exchange of cyberthreat information, often communicated in STIX format.

## STIX Data Example

A STIX data package typically includes a range of information related to cyberthreats, such as indicators of compromise (IoCs), tactics, techniques, and procedures (TTPs) used by adversaries, attack patterns, and much more.

![STIX Data Example](https://github.com/Justin-Boyd/THI/blob/main/Images/Weeks/Week1/STIX%20Data%20Example.png)

## STIX Relationships

An important feature of the STIX format is STIX Relationships. These connections link various cyberthreat intelligence elements to each other to depict a comprehensive and contextual understanding of cyberthreats.

![STIX Relationships](https://github.com/Justin-Boyd/THI/blob/main/Images/Weeks/Week1/STIX%20Relationships.png)

## MITER ATT&CK

Aside from the many feeds and platforms, a significant knowledge source of adversary TTPs is the MITRE ATT&CK framework. It offers insights into the various stages of an attack, from initial access to data exfiltration, helping cybersecurity professionals identify and mitigate threats more effectively.

![MITER ATT&CK](https://github.com/Justin-Boyd/THI/blob/main/Images/Weeks/Week1/MITRE%20ATT%26CK.png)

## Information in the ATT&CK Framework

The ATT&CK framework provides several important pieces of information:
* Tactics: Organized as columns, representing the "why" of a group of techniques.
* Techniques: Listed under each tactic, detailing "how" a specific method is executed.
* Procedures: Examples of techniques in action, illustrating real-world applications.
* Groups: Information about known threat groups using these TTPs.
* Software: Lists malicious software and tools used in attacks.

## MITRE ATT&CK vs Other CTI Platforms

| Aspect | MITRE ATT&CK | Other CTI Platforms |
| :--- | :--- | :--- |
| Focus | Comprehensive knowledge base focused on tactics, techniques, and procedures (TTPs) of adversaries. | Often broader, including threat intelligence feeds, indicators of compromise (IoCs), and vulnerability information. |
| Structure | Matrix format organizing information based on real-world observations. | Varied formats, including databases, feeds, and reports. |
| Usage | Primarily for understanding and emulating adversary behavior and enhancing defensive strategies. | Ranges from tactical threat indicators to strategic threat analysis and risk assessment. |
| Community Involvement | High level of community involvement; regularly updated with contributions from cybersecurity professionals. | Varies; some are proprietary with limited community input, others are more open. |
| Integration | Easily integrated with security tools for simulating attacks and improving defenses. | Integration capabilities vary; primarily used for alerting and informing security measures. |

## Consider the Real World Scenario

* How can the integration of threat feeds into the incident response strategy help in identifying and mitigating the specific types of attacks that BrightWash Manufacturing is currently facing?
* How can the adoption of STIX and TAXII standards enhance BrightWash Manufacturing's ability to share and receive threat intelligence and what impact might this have on their overall cybersecurity resilience?

## Knowledge Check

Which of the following is not a threat intelligence platform?

A. AlienVault OTX

B. IBM X-Force Exchange

C. FBI InfraGard

D. TAXII

<details><summary>Answer</summary>
  <pre>
  D
  </pre>
</details>

What does STIX stand for?

A. Structured Threat Information Expression

B. Standard Threat Intelligence Exchange

C. Secure Threat Information Exchange

D. Simplified Threat Information Exchange

<details><summary>Answer</summary>
  <pre>
  A
  </pre>
</details>

Threat intelligence feeds are primarily designed for manual reading and analysis by humans.

<details><summary>Answer</summary>
  <pre>
  False - Threat intelligence feeds are not intended to be read by humans; automating the parsing of information is crucial for efficiency.
  </pre>
</details>

## Summary

* Threat feeds provide operational, concise, and actionable intelligence for immediate threat detection and response.
* Security products like CrowdStrike and Proofpoint integrate threat intelligence feeds, enhancing threat hunting capabilities.
* Public threat intelligence platforms include AlienVault OTX, IBM X-Force Exchange, and FBI lnfraGard, offering collaboration and information sharing.
* Automating the parsing of threat intelligence feeds is essential for quick detection, consistent analysis, and scalability.
* Correlating CTI with an organization's specific vulnerabilities and assets is key to proactive defense.
* Most threat intelligence feeds and platforms support STIX and TAXII for standardized and secure information sharing.
* STIX data packages include IoCs, TTPs, attack patterns, and more, while STIX Relationships provide a contextual understanding of cyberthreats.
* The MITRE ATT&CK platform offers insights into the stages of an attack, helping cybersecurity professionals identify and mitigate threats more effectively.

# Hypotheses for Threat Hunting

## What Is a Threat Hunting Hypothesis?

A threat hunting hypothesis is a predictive statement or question that guides the hunt for cyberthreats within an organization's network. A hypothesis is created based on knowledge of existing threats, system vulnerabilities, and historical data. It is then used to systematically search data and logs to identify anomalies aligning with the hypothesis.

## Hypothesis Examples

* "There is an unknown ma/ware operating in the network, which can be detected by analyzing deviations from normal network traffic patterns."
* "Attackers have compromised a user's credentials and are using them for lateral movement within the network."
* "Attackers have established persistence in the network by implanting unauthorized scheduled tasks or registry."

## The Role of Hypotheses in Proactive Threat Hunting

The main role of a hypothesis in threat hunting is to provide focus and clarity in the vast amount of information available.
* Determines Methodology: The hypothesis helps dictate the methods and tools used - analyzing network traffic, scrutinizing log files, or deploying specific detection algorithms.
* Framework for Analysis: The hypothesis offers structured guidance for analyzing data, user behavior, and system logs.

## Hypothesis-Driven vs Data-Driven Threat Hunting

| Aspect | Hypothesis-Driven Threat Hunting | Data-Driven Threat Hunting |
| :--- | :--- | :--- |
| Basis of Approach | Begins with a theory or assumption based on intelligence or known threats. | Relies on analyzing large datasets to find anomalies or patterns. |
| Initiation | Initiated by specific threat intelligence or suspicion. | Initiated by data aggregation and analysis tools. |
| Focus | Targeted toward known or anticipated threats. | Broad, exploring unknown or unexpected threats. |
| Process | Proactive, seeking to confirm or disprove a hypothesis. | Reactive, driven by data findings and trends. |
| Tools and Techniques | Threat intelligence platforms, SIEM, expert knowledge. | Big data platforms, Al/machine learning, statistical analysis. |

These methods are not entirely distinct, a hypothesis can also be made based on data rather than threat intelligence.

## Hypothesis Development Process

1. Review Current Threat Intelligence: Examine the latest threat intelligence and trends to identify potential security concerns.
2. Develop Preliminary Hypothesis: Formulate an initial hypothesis based on knowledge of existing threats, system vulnerabilities, and potential attack vectors.
3. Collect Relevant Data: Gather data from network logs, security tools, and other sources that could support or refute the preliminary hypothesis.
4. Analyze and Test Hypothesis: Employ various analytical tools and methods to test the hypothesis against the collected data.
5. Refine Hypothesis: Modify and refine the hypothesis as new information and insights are obtained from the data analysis.
6. Document and Communicate Findings: Maintain detailed records of the hypothesis development process and communicate findings to appropriate stakeholders.

## Use Case: Phishing Scenario

A financial services company has noticed increased phishing attempts targeting its employees over the past three months. These attempts often involve emails that mimic internal communication and ask for sensitive information. Additional Context:
* Increased Phishing Attempts: There has been a notable increase in sophisticated phishing attacks, suggesting a coordinated effort rather than random attempts.
* Industry Trends: Recent reports indicate that APT groups have targeted similar financial institutions.
* Data Breach Reports: There have been instances of data breaches in the industry where similar tactics were used.

## 1. Phishing Scenario: Hypothesis Development

A hypothesis for this scenario could be:
* "Advanced persistent threat (APT) groups are likely targeting our financial services company to gain access to sensitive financial data and internal systems."

## 2. Phishing Scenario: Potential Threat Hunting Steps

* Email Analysis: Examine the headers and metadata of phishing emails for patterns or indicators of compromise (IoCs).
* Threat Intelligence Feeds: Monitor threat intelligence feeds for information about APT groups targeting the financial sector.
* Employee Training and Awareness: Assess the effectiveness of current employee training on phishing and social engineering.
* Network Monitoring: Increase monitoring of network traffic for unusual outbound communications that might indicate data exfiltration.

## 3. Phishing Scenario: Validation of Assumptions

The expected outcomes if the hypothesis is true are:
* Identification of the specific APT group(s) involved, if any.
* Enhanced understanding of the attack vectors used.
* Improved defensive strategies against targeted phishing attacks.
* Strengthened overall cybersecurity posture.

If the hypothesis is not supported (i.e., the attacks are not from an APT group but are random in nature), the focus will shift to enhancing general cybersecurity measures and employee training to mitigate the risk of phishing attacks.

## Consider the Real World Scenario

* What are the potential benefits and limitations of combining hypothesis-driven and data-driven approaches in BrightWash Manufacturing's current threat hunting strategy, especially considering the recent irregular login attempts?
* How can BrightWash Manufacturing effectively integrate the latest threat intelligence and industry-specific trends into its hypothesis development process to ensure it remains relevant and accurate for its specific context?

## Knowledge Check

What is the primary purpose of a threat hunting hypothesis?

A. To predict system outages.

B. To guide the search for cyberthreats.

C. To document security policies.

D. To train new employees.

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

What should be done after testing a hypothesis in threat hunting?

A. Storing data indefinitely for comprehensive analysis.

B. Ignoring historical data for faster processing.

C. Focusing only on recent data for quick analysis.

D. Balancing between long-term storage and compliance issues.

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

Hypothesis-driven threat hunting is always more effective than data-driven threat hunting.

<details><summary>Answer</summary>
  <pre>
  False - The effectiveness of hypothesis-driven vs. data-driven threat hunting can vary depending on the specific context and threat landscape. Both approaches have their strengths and can complement each other.
  </pre>
</details>

## Summary

* A threat hunting hypothesis in threat hunting is a predictive guide for identifying cyberthreats.
* Hypotheses are based on knowledge of threats, vulnerabilities, and historical data.
* Examples include unknown malware detection, compromised credentials, and unauthorized system changes.
* Hypothesis-driven threat hunting starts with a theory, while data-driven threat hunting analyzes large datasets for anomalies.
* Developing a hypothesis involves reviewing threat intelligence, formulating an initial theory, collecting data, and testing, refining, and documenting findings.
* In a scenario of increased phishing in a financial company, a hypothesis might focus on APT group involvement.
* Validation of the hypothesis involves analyzing email metadata, monitoring threat feeds, assessing employee training, and increasing network monitoring.
* The outcome of hypothesis testing informs whether to focus on specific threats or general cybersecurity enhancements.

# Detection Capabilities Testing

## An Alternative to Threat Hunting

In environments lacking expertise and resources, testing detection capabilities offers a practical alternative to threat hunting as it provides a structured approach to identify vulnerabilities and assess system defenses without requiring advanced threat detection skills. This method allows organizations to proactively validate their security posture, making up for resource limitations by strengthening weaknesses and revealing security gaps.

## Detection Capabilities Hypothesis

When verifying detection capabilities, the hypothesis focuses on the ability to identify and neutralize a potential threat if it infiltrates the network, emphasizing proactive defense strategies. This approach centers on validating detection mechanisms rather than hunting for an active threat in the network.

## Detection Hypothesis Examples

* "If an attacker were to exfiltrate data, they might generate unusual outbound traffic patterns atypical for our network that will be detected."
* "Attackers may attempt to establish persistence by altering system configurations; we should be able to detect unauthorized changes to critical system settings or files."
* "Access requests from geographical locations that are not typical for our user base could indicate compromised credentials; a remote login from a new location should generate an alert."

## Misconfiguration of Detection Tools

A misconfigured security service could be as dangerous as a skilled attacker as it fails to detect intrusions and creates a false sense of security, diverting attention from actual vulnerabilities. In some cases, it allows threats to persist undetected and escalate, exploiting the blind spots created by the very tools meant to guard against them.

## The Dangers of Misconfiguration

Misconfiguration of security services can take several forms:
* Inadequate Coverage: Misconfigurations may result in gaps in monitoring, leaving certain areas of the network unprotected.
* False Negatives: Incorrect settings can cause the system to overlook actual threats, mistaking them for benign activities.
* Alert Fatigue: Improper configuration often leads to an overwhelming number of false alarms, causing security teams to miss genuine threats.

## Purple Teaming

One way to identify potential issues is to conduct purple teaming. This approach involves collaboration between the red team (attack simulation) and the blue team (defense). The goal is to improve detection and response capabilities by learning how the red team's tactics are identified and mitigated by the blue team.

## Gap Analysis

The result of purple teaming should be a detailed gap analysis. This involves identifying and analyzing the current detection capabilities and rule gaps. It includes assessing the detection coverage across different infrastructure layers and structuring a plan to address areas where attackers could exploit without being detected.

## Consider the Real World Scenario

* How might an organization with limited resources and expertise such as BrightWash Manufacturing effectively implement a structured approach to test their detection capabilities? What are the key areas they should focus on to compensate for their limitations?
* What strategies can be employed to prevent misconfiguration of security services and how can users ensure these tools are effectively monitoring and protecting their network without creating blind spots or alert fatigue?

## Knowledge Check

What is a consequence of misconfigured security services?

A. Increased security budget.

B. Better threat detection.

C. False sense of security.

D. More efficient security team.

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

What is an alternative to threat hunting in environments with limited resources?

A. Increasing the number of security staff.

B. Testing the detection capabilities.

C. Purchasing more advanced security software.

D. Ignoring minor security incidents.

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

A misconfiguration in security services can lead to an overwhelming number of false alarms, causing alert fatigue.

<details><summary>Answer</summary>
  <pre>
  True
  </pre>
</details>

## Summary

* Testing detection capabilities is a practical alternative to threat hunting in resource-limited environments, focusing on identifying vulnerabilities and assessing system defenses.
* The hypothesis in verifying detection capabilities emphasizes proactive defense strategies and the ability to neutralize threats.
* Examples of detection hypotheses include identifying unusual outbound traffic patterns, unauthorized changes to system configurations, and unexpected remote logins.
* Misconfigured security services can create a false sense of security, overlook actual threats, and cause alert fatigue.
* Misconfiguration issues include inadequate coverage, false negatives, and excessive false alarms.
* Purple teaming involves collaboration between attack simulation and defense teams to improve detection and response capabilities.