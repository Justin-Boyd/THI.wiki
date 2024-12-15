# Introduction to Threat Hunting

Threat hunting refers to the proactive search for cyberthreats that lurk undetected in a network. It involves actively looking for signs of malicious activity within an organization's network that have evaded existing security solutions.

## Enhanced Threat Hunting Objectives and Key Aspects

Threat hunting actively mitigates potential security threats to prevent serious incidents, utilizing skilled professionals to enhance cyber defense. Key objectives and aspects include.
* Proactive Approach: Seek hidden threats and unusual activity.
* Skilled Expertise: Employ advanced analytical skills and understanding of attacker tactics.
* Incident Prevention: Tackle vulnerabilities to prevent breaches.
* Threat Intelligence: Analyze intelligence to prepare for potential threats.
* Continuous Improvement: Adapt strategies to evolving cyberthreats and organizational changes.

## Threat Hunting vs Traditional Security Monitoring

| Aspect | Traditional Security Monitoring | Threat Hunting |
| :--- | :--- | :--- |
| Definition | Reactive monitoring of networks and systems for signs of security breaches. | Proactive search for cyberthreats that evade existing security solutions. |
| Approach | Rule-based, relying on predefined security alerts. | Hypothesis-driven, looking for patterns and anomalies. |
| Goal | To detect and respond to known threats and incidents. | To identify hidden, advanced threats before they cause damage. |
| Tools and Techniques | SIEM systems, firewalls, and antivirus software. | Security monitoring tools with the addition of advanced analytics and machine learning. |

## Threat Hunting Assumptions

Threat hunting is based on several assumptions revolving around the idea that even if a security measure mitigates a risk, some residual risk remains:
* Assumption of Compromise: Assumes that the network may already be compromised, driving the need for continuous vigilance.
* Sophistication of Adversaries: Recognizes that attackers may use advanced tactics, techniques, and procedures that evade standard defenses.
* Dynamic Threat Landscape: Understands that threats evolve constantly, requiring adaptability in threat hunting strategies.

## Threat Hunting Process

The threat hunting process is iterative and comprises six main stages:
1. Preparation: Establish a baseline of normal network and system behavior.
2. Hypothesis Development: Formulate hypotheses based on threat intelligence and recent cyber events.
3. Data Collection and Analysis: Collect and analyze data to identify anomalies that could indicate threats.
4. Investigation: Dive deeper into detected anomalies to ascertain their nature and potential impact.
5. Containment: If a threat is identified, take steps to contain and eliminate it.
6. Documentation and Learning: Document the findings and learn from each incident to enhance future threat hunting efforts.

## Consider the Real World Scenario

* Given BrightWash's moderate technological adoption, what steps can the IR team take to gather and analyze threat intelligence to effectively anticipate potential threats? How can this intelligence be integrated into their routine security practices?
* Considering the dynamic nature of the threat landscape, what continuous learning and adaptation strategies should BrightWash's IR team implement to ensure their threat hunting process remains effective over time?

## Knowledge Check

What is the primary goal of threat hunting?

A. To detect and respond to ongoing security incidents.

B. To proactively identify and mitigate potential security threats.

C. To test the configuration of antivirus software.

D. To monitor employee behavior.

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

Which of the following is an assumption of threat hunting?

A. Networks are always secure.

B. There is no need for continuous vigilance.

C. Assumptions of compromise.

D. Threats are static.

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

Traditional security monitoring is proactive, while threat hunting is reactive.

<details><summary>Answer</summary>
  <pre>
  False - Traditional security monitoring is reactive, while threat hunting is proactive.
  </pre>
</details>

## Summary

* Threat hunting involves actively searching for undetected cyberthreats in a network.
* Threat hunting objectives include proactive identification of threats, incident prevention, gathering threat intelligence, and the continuous improvement of security strategies.
* Key aspects of threat hunting include a proactive approach, skilled expertise, and a continuous process.
* Threat hunting differs from traditional security monitoring by being hypothesis-driven and aiming to identify advanced threats using a combination of security tools and advanced analytics.
* Assumptions in threat hunting include the potential for existing network compromise, sophisticated adversaries, and a dynamic threat landscape.
* The threat hunting process is iterative and includes six main stages: Preparation, hypothesis development, data collection and analysis, investigation, containment, and documentation for learning and improvement.

# Threat Hunting in an Organization

## Establishing a Threat Hunting Team

Establishing a threat hunting team is a complex and resource-intensive endeavor not feasible for every organization:
* Resource Requirements: High costs for skilled personnel, advanced tools, and continuous training.
* Operational Demand: Requires a mature cybersecurity infrastructure and constant information flow.
* Organizational Impact: Not all organizations have the scale or risk profile to justify a dedicated team.

## Common Alternatives to a Threat Hunting Team

1. Outsourcing to a Managed Security Service Provider (MSSP)
* Expertise: Access to highly specialized skills and up-to-date knowledge.
* Cost: Potentially higher short-term costs, but reduces the need for in-house training and resource allocation.
* Flexibility: The service provider can quickly adapt to changing threats but may be less familiar with specific organizational traits.

2. Utilizing Automated Threat Hunting Software
* Efficiency: Automated tools can process large data volumes faster than humans.
* Cost: Lower ongoing costs but require an initial investment in software and potential integration challenges.
* Limitations: May miss subtle or new threats requiring human insight.

## Leveraging IR Teams for Threat Hunting

Another option that gains preference over time is leveraging incident response teams, which can effectively transition to threat hunting roles during periods without active incidents, enhancing an organization's overall cybersecurity posture. This approach is especially beneficial since it enhances overall cybersecurity capabilities through skill diversification and operational improvements in both reactive and proactive approaches.

## Threat Hunting Team Roles

Effective threat hunting teams may include diverse roles, each contributing specialized skills and perspectives. Some of the frequently encountered roles are:
* Threat Hunter: Identifies and investigates anomalies; deeply understands cyberthreats.
* Security Analyst: Monitors security systems to provide an initial assessment of potential threats.
* Incident Responder: Manages responses to confirmed threats; mitigates damage.
* Forensic Analyst: Conducts in-depth analysis of breaches; gathers evidence for further investigation.
* Intelligence Analyst: Gathers and analyzes cyberthreat intelligence; informs team of emerging threats.

## Threat Hunter Responsibilities

* Proactive Search: Regularly scan the network and systems for signs of unusual activity or potential threats.
* Threat Identification: Analyze data and patterns to distinguish between normal operations and potential security threats.
* Mitigation and Response: Develop strategies to neutralize threats before they escalate into incidents.
* Communication and Reporting: Effectively communicate findings and actions taken to relevant stakeholders.
* Continuous Learning: Stay updated with the latest cyberthreat intelligence and evolving attack methodologies.

## Consider the Real World Scenario

* Given the potential complexities and costs associated with establishing a dedicated threat hunting team, should BrightWash consider outsourcing to a specialized cybersecurity firm? What would be the potential benefits or drawbacks of this approach compared to enhancing the capabilities of the existing IR team?
* How would the role of a threat hunter specifically apply to BrightWash's current situation, where there are signs of potential threats but no concrete evidence of a breach? How can this role complement the existing IR team's efforts?

## Knowledge Check

What is a major challenge in establishing a threat hunting team?

A. Low operational demand.

B. High costs for skilled personnel.

C. Easy integration with existing systems.

D. Minimal organizational impact.

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

What is a limitation of using automated threat hunting software?

A. High ongoing costs.

B. Inability to process large data volumes.

C. May miss nuanced or new threats.

D. Requires no initial investment.

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

An effective threat hunting team requires a diverse range of roles, including threat hunters, security analysts, and forensic analysts.

<details><summary>Answer</summary>
  <pre>
  True
  </pre>
</details>

## Summary

* Establishing a threat hunting team is resource-intensive, requiring skilled personnel and advanced tools.
* Outsourcing to an MSSP offers specialized skills but may have higher short-term costs.
* Automated threat hunting software is efficient but may miss complex threat.
* Leveraging existing IR teams for threat hunting can enhance cybersecurity capabilities.
* A threat hunting team typically includes roles like threat hunters, security analysts, and forensic analysts.
* The primary role of a threat hunter is to proactively search for and mitigate cyberthreats.

# Data Collection and Management

## The Importance of Data in Threat Hunting

Effective data collection and management is crucial for successful threat hunting, enabling more accurate threat detection and faster response.
* Comprehensive Coverage: Collecting a wide range of data types ensures no potential threats are overlooked.
* Timely Access: Well-managed data enables quicker retrieval and analysis, accelerating threat response.
* Historical Analysis: Long-term data storage allows for trend analysis and the identification of emerging threats.

## Key Data Sources

Network Traffic
* Data packets captured in monitoring tools.
* Reports of unusual patterns or spikes in activity.

Logs
* System logs tracking system operations and errors.
* Application logs recording events in software applications.
* Security logs documenting security events like login attempts.

Endpoint Data
* User behavior analytics indicating abnormal user activities.
* Records of system changes and modifications in system configurations.

Threat Intelligence Feeds
* Information from external sources such as security communities and vendors.
* Information from internal sources such as past incidents within the organization.

## Data Storage and Retention

Data storage and retention refers to the methods and practices of storing digital data and governing the length of time and conditions under which the data is retained. Data cannot be stored indefinitely and prolonged data storage can pose issues with compliance and legal standards; on the other hand, storing data for short periods of time can result in insufficient information for threat hunting.

## Data Lifecycle

In mature organizations, data storage and retention are usually managed through a data lifecycle policy. The data lifecycle encompasses the sequence of stages that data goes through, from creation to deletion or archiving:
1. Creation: Data is generated or captured from various sources.
2. Storage: Data is saved in a secure and accessible manner.
3. Usage: Data is processed and analyzed for decision-making.
4. Sharing: Data is distributed internally or externally, as per policy.
5. Archival: Data is stored for long-term retention.
6. Deletion: Data is securely erased when no longer needed.

## Log Management Systems

Log management systems are software solutions designed for handling large volumes of log data generated by computer systems and applications. These systems offer features like log aggregation, real-time analysis, and reporting.

## The ELK Stack

The ELK stack is an acronym for a collection of three open-source products: Elasticsearch, Logstash, and Kibana, which became the industry standard for log management. The ELK stack is used to collect, index, and display logs in a simple manner that can be easily integrated into any environment. The ELK stack can be easily set up and integrated with SIEM and security solutions.

## ELK Components

* Elasticsearch: The core of the ELK stack and a JSON-based search engine. Elasticsearch uses a RESTful API, maki1ng it simple to use and implement.
* Logstash: A server-side data processing engine that intakes and analyzes data from various sources. After transformation, the data is forwarded to Elasticsearch, where it is indexed.
* Kibana: Used for the GUI, it is adapted to visualize and navigate the Elasticsearch data and the Elastic stack. Kibana is usually an internally hosted web application accessed through a reverse proxy.
* Beats: The last component of ELK is a set of small-sized data collectors called Beats (Filebeat, Winlogbeat, Packetbeat, etc.). Beats runs as services that monitor data and forward it to Logstash.

## Setting Up ELK

Setting up an ELK stack can be done in various environments, from physical servers to managed cloud environments. However, all installations require several additional steps to ensure a functional and efficient log management and analysis system.

Elasticsearch Configuration (Optional):
* Configure cluster and node settings.
* Set up index patterns for data storage.

Logstash Setup:
* Define input, filter, and output plugins.
* Create pipelines for data processing.

Kibana Integration:
* Connect to Elasticsearch.
* Create dashboards for data visualization.

## Elasticsearch Configuration

When set up as a single instance, Elasticsearch doesn't require any special modifications. Most of the settings in the file /etc/elasticsearch/elasticsearch.yml are only relevant when setting up a cluster of a few or more instances. Other configurations in the file relate to defining the listening host and port, which are by default 127.0.0.1:9200.

![Elasticsearch Configuration](https://github.com/Justin-Boyd/THI/blob/main/Images/Weeks/Week1/Elasticsearch%20Configuration.png)

## Logstash Configuration

Compared to the other components, Logstash requires some configuration. To use Logstash parser plugins, they need to be placed at /etc/logstash/conf.d/. The plugins are used to index and analyze incoming logs and put them in an Elasticsearch readable format. Documentation for the parsers can be found in the [following link](https://www.google.com/url?q=https://www.elastic.co/guide/en/logstash/current/filter-plugins.html&sa=D&source=editors&ust=1734218277689711&usg=AOvVaw32amMgfiMEAUHBGjFnGvTb).

![Logstash Configuration](https://github.com/Justin-Boyd/THI/blob/main/Images/Weeks/Week1/Logstash%20Configuration.png)

## Logstash Plugins

Logstash parser plugins are essential for transforming and interpreting diverse data formats into a structured and queryable form. Parsers are structured into three main parts:
* The input portion of the parser defines how Logstash should receive data, whether through a listening port or reading through a file.
* The filter portion of the parser is dedicated to parsing the data and extracting valuable information from within the logs using regex-like expressions.
* The output section defines where the data should be sent after parsing. This could be Elasticsearch, a file, or another syslog server.

## Kibana Configuration

Same as Elasticsearch, Kibana also doesn't require a lot of configurations. The main settings in the file /etc/kibana/kibana.yml are relevant to SSL and connection to the Elasticsearch API. By default, Kibana is set to listen on localhost and is used in combination with a reverse proxy such as Nginx.

![Kibana Configuration](https://github.com/Justin-Boyd/THI/blob/main/Images/Weeks/Week1/Kibana%20Configuration.png)

## Ingesting Data

After the complete setup, the ELK stack can be configured to receive data from multiple sources. The setup of each of the sources is slightly different but is documented in depth in the Elasticsearch documentation. The data can be logs, metrics, or security-related events.

![Ingesting Data](https://github.com/Justin-Boyd/THI/blob/main/Images/Weeks/Week1/Ingesting%20Data.png)

## ELK in Threat Hunting

The ELK stack was not initially developed to provide SIEM services or trigger alerts. However, it is extremely useful when it comes down to searching through logs. Because the main method of conducting threat hunting is searching for anomalies, the tools in ELK became a preferable choice for hunters.

![ELK in Threat Hunting](https://github.com/Justin-Boyd/THI/blob/main/Images/Weeks/Week1/ELK%20in%20Threat%20Hunting.png)

## Consider the Real World Scenario

* How can BrightWash Manufacturing leverage the ELK Stack to enhance its threat hunting capabilities, especially in the context of the unusual login attempts observed in their server logs?
* Considering the data lifecycle and retention policies, what strategies should BrightWash Manufacturing adopt to balance effective threat hunting and compliance with legal standards for data storage?

## Knowledge Check

Which ELK Stack component is responsible for data visualization?

A. Elasticsearch

B. Logstash

C. Kibana

D. Beats

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

What is a key consideration in data storage and retention for threat hunting?

A. Storing data indefinitely for comprehensive analysis.

B. Ignoring historical data for faster processing.

C. Only focusing on recent data for quick analysis.

D. Balancing long-term storage and compliance issues.

<details><summary>Answer</summary>
  <pre>
  D
  </pre>
</details>

Logstash requires significant configuration compared to other components of the ELK Stack.

<details><summary>Answer</summary>
  <pre>
  True
  </pre>
</details>

## Summary

* Effective data collection and management are critical for accurate threat detection and quick response in threat hunting.
* Key data sources for threat hunting include network traffic, logs, endpoint data, and threat intelligence feeds.
* Data storage and retention must balance adequate information for hunting and compliance with legal standards.
* The data lifecycle involves creation, storage, usage, sharing, archiving, and deletion of data.
* Log management systems like the ELK Stack are essential for handling large volumes of log data.
* The ELK Stack, comprising Elasticsearch, Logstash, Kibana, and Beats, is a standard in log management.
* Elasticsearch acts as a search engine, Logstash processes logs, Kibana visualizes data, and Beats collects data.
* The ELK Stack setup involves configuring Elasticsearch, setting up Logstash, integrating Kibana, and ingesting data.
* The ELK Stack is instrumental in threat hunting, especially for searching through logs for anomalies.

# Conceptual Models and Establishing a Baseline

## Diamond Model of Intrusion Analysis

The Diamond Model is a framework for analyzing cyber intrusions by focusing on four core interconnected components:
* Adversary: Who can attack the organization and what are their goals?
* Capability: What are the methods and tools used by said adversary?
* Infrastructure: What systems and networks will be leveraged for the attack?
* Victim (Target): Who is the entity that will be attacked and could their vulnerabilities be exploited?

## Threat Hunting Methods

When analyzing cyber intrusions, threat hunting might be conducted in several ways:

Indicator of Compromise (IoC) Based Hunting
* Search for evidence of compromise using known IoCs.
* Regularly update IoCs to keep detection methods effective.

Hypothesis-Driven Approach
* Formulate and test security hypotheses based on threat intelligence.
* Identify anomalies by applying these hypotheses to the environment.

Machine Learning and Analytics
* Employ algorithms to detect unusual patterns and behavior.
* Continuously improve models with updated data.

## Pyramid of Pain

Some aspects of an intrusion are inherently more difficult to modify than others. The Pyramid of Pain model categorizes IoCs based on their difficulty for adversaries to change, highlighting the impact of different types of IoCs in threat hunting.

![Pyramid of Pain](https://github.com/Justin-Boyd/THI/blob/main/Images/Weeks/Week1/Pyramid%20of%20Pain.png)

* Hash Values: Easy for attackers to change, offer some value in incident response.
* IP Addresses: Slightly harder to alter but still manageable for attackers.
* Domain Names: Require more effort to modify, increasing detection difficulty.
* Network Artifacts: Include complex IoCs like URI patterns, harder to change.
* Host Artifacts: Involve IoCs such as registry keys, difficult to alter without affecting functionality.
* Tools: Signatures of specific attack tools; challenging for attackers to modify.
* TTPs (Tactics, Techniques, and Procedures): Hardest to change, provide the highest value in threat hunting.

## The Use of a Baseline

Establishing a baseline with collected data is crucial for effective threat hunting and incident response.

| Aspect | Without Baseline Data | With Baseline Data |
| :--- | :--- | :--- |
| Detection of Threats | Relies on generic indicators, leading to potential false positives. | Tailored to specific network behavior, enhancing accuracy. |
| Response Time | Slower, as it requires additional analysis to understand normal behaviors. | Quicker, due to pre-established norms for quick reference. |
| Incident Analysis | More challenging, as deviations are harder to spot. | More effective, with clearly indicated deviations from the baseline. |

## Baseline Establishment Methods

Manual Establishment: Manual baseline establishment involves manually reviewing and analyzing network traffic and system logs to identify what is considered normal behavior.
* Time-consuming and labor-intensive.
* Dependent on expert knowledge.
* Potentially less consistent.

Automated Tools: Automated baseline establishment utilizes software tools that automatically analyze network behavior and logs to establish a normative profile of system activity.
* Quicker and more efficient.
* Utilizes advanced algorithms.
* Offers consistent and continual monitoring.

## Adjustments Over Time

Initial baselines are usually closely tied to the existing structure and employee behavior. Any restructuring, role shifts, and technology updates can significantly alter network patterns. As network environments and behaviors change, the baseline must be continuously updated to remain effective.

## Consider the Real World Scenario

* Considering the nature of BrightWash Manufacturing and the observed irregular login attempts, who might be potential adversaries targeting the company and what could their motivations be?
* What strategies should BrightWash adopt to ensure their baseline for normal network behavior remains relevant and effective in the face of evolving threats and changing company dynamics?

## Knowledge Check

In the Pyramid of Pain, which of the following is considered most difficult for attackers to modify?

A. Hash Values

B. IP Addresses

C. Domain Names

D. TTPs (Tactics, Techniques, and Procedures)

<details><summary>Answer</summary>
  <pre>
  D
  </pre>
</details>

What does a baseline in threat hunting represent?

A. A list of all users in the network.

B. The standard operational state of a system.

C. The highest level of security clearance.

D. A fixed set of firewall rules.

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

Domain names in the Pyramid of Pain are easier to change than host artifacts.

<details><summary>Answer</summary>
  <pre>
  True
  </pre>
</details>

## Summary

* The Diamond Model of Intrusion Analysis analyzes cyber intrusions by focusing on adversaries, their capabilities, the infrastructure they use, and their victims.
* Threat hunting can be conducted using methods like IoC-based hunting, hypothesis-driven approaches, and machine learning.
* The Pyramid of Pain categorizes IoCs based on the difficulty for adversaries to change them, ranging from hash values to TTPs.
* Establishing a baseline is crucial in threat hunting and incident response, representing a system's standard operational state.
* Baselines can be established manually or using automated tools, with the latter being more efficient and consistent.
* Baselines must be continuously updated to reflect changes in network environments and behaviors.