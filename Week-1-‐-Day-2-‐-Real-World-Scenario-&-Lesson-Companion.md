# Scenario:

## Gathering Intelligence on a Potential Attack

As BrightWash Manufacturing's incident response team continues investigating irregular login attempts, you look into cyber threat intelligence (CTI) to better understand potential threats. You want to explore the diverse threat intelligence sources to determine if any are relevant. You suspect you'll observe similarities between the login pattern in their logs and a known tactic used in recent cyberattacks on manufacturing companies, as reported in several threat feeds.

Once the team has gathered information, you'll be ready to develop a hypothesis. The team believes that the irregular login attempts may be part of a larger, more sophisticated attack, which could be an adversary’s reconnaissance phase. The team will need to test this hypothesis, conduct a gap analysis of their current security posture, and perhaps go as far as to simulate the suspected attack scenario to confirm their suspicions.

Assuming the role of a threat hunter at BrightWash Manufacturing, you will:
* Grasp the role of cyber threat intelligence (CTI) in shifting from a reactive to a proactive security approach.
* Explore different types of CTI, such as OSINT, commercial, and government intelligence, and their sources.
* Use OSINT to correlate data with the anomalies in server logs.
* Utilize threat intelligence platforms for analyzing CTI and gaining insights.
* Learn about CTI sharing and the use of STIX data in threat hunting.
* Develop hypotheses based on anomalies and intelligence to guide proactive hunting.
* Perform a gap analysis to determine necessary security enhancements.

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

## Cyber Threat Intelligence

Use this lesson companion to help you retain and synthesize the information that is integral to your progress. As you engage with the lesson material alongside your instructor, take note of key points and extract pertinent details.

## Cyber Threat Intelligence (CTI) Overview

1. What is cyber threat intelligence?
2. What is the goal of CTI?
3. List three sources of threat intelligence and describe the types of threat information they produce.
4. Explain how threat intelligence enhances threat hunting activities.
5. Fill in the chart describing the differences between hunting with and without threat intelligence:

| Aspect | Threat Hunting | Traditional Security Monitoring |
| :--- | :--- | :--- |
| Efficiency |  |  |
| Security |  |  |
| Approach |  |  |

6. Describe the characteristics and sources of strategic, tactical, operational, and technical threat intelligence.
7. What is open-source threat intelligence and how does it contribute to understanding potential or current cyberattacks?
8. Provide examples of open-source intelligence and explain how each contributes to threat intelligence gathering.
9. Compare commercial threat intelligence sources with open-source intelligence in terms of specialization, real-time updates, and expert analysis.
10. Explain the significance of governmental threat intelligence for organizations, particularly those responsible for critical infrastructure.

## CTI Feeds and Platforms

1. Explain how threat feeds contribute to immediate threat detection and response compared to educational resources like blog posts and whitepapers.
2. What are the benefits and potential drawbacks of integrating threat intelligence feeds into security products like CrowdStrike and Proofpoint?
3. Why might organizations choose to use threat intelligence platforms instead of relying solely on integrated threat intelligence feeds?
4. Explain why automating the parsing of information from threat feeds is crucial for maximizing efficiency and effectiveness in threat hunting.
5. How does correlating threat intelligence with organizational infrastructure enable organizations to take a proactive approach to threat hunting?
6. What is the significance of STIX and TAXII in sharing threat intelligence?
7. How does the structured nature of STIX data enhance the understanding and sharing of cyber threat information?
8. Interpret the diagram representing relationships in STIX 2.0 and explain how it links various cyber threat intelligence elements.
9. How do cybersecurity professionals use the MITRE ATT&CK framework to effectively identify and mitigate threats?
10. Explain the different pieces of information provided by the ATT&CK framework, including tactics, techniques, procedures, groups, and software.
11. Fill in the chart describing the differences between the MITRE ATT&CK framework and other CTI platforms:

| Aspect | MITRE ATT&CK | Other CTI Platforms |
| :--- | :--- | :--- |
| Focus |  |  |
| Structure |  |  |
| Usage |  |  |
| Community Involvement |  |  |
| Integration |  |  |

## Hypotheses for Threat Hunting

1. What is a hunting hypothesis in the context of threat hunting?
2. Describe the role and benefits of hypotheses in proactive threat hunting.
3. Fill in the chart describing the differences between hypothesis-driven hunting and data-driven hunting:

| Aspect | Hypothesis-Driven Hunting | Data-Driven Hunting |
| :--- | :--- | :--- |
| Basis of Approach |  |  |
| Initiation |  |  |
| Focus |  |  |
| Process |  |  |
| Tools and Techniques |  |  |

4. Outline the steps involved in the hypothesis development process for threat hunting.
5. What is the importance of continuously refining and modifying hypotheses based on new information and insights obtained from data analysis during the hunting process?
6. Explain how the phishing scenario and the provided context influence the development of a hypothesis.
7. How can the hypothesis be refined or modified based on further analysis of phishing attempts and threat intelligence?
8. Describe potential hunting steps that could be taken to validate the hypothesis in the phishing scenario.
9. What actions should be taken if the hypothesis is not supported and how can the organization adjust its cybersecurity measures to address the risk of phishing attacks?

## Detection Capabilities Testing

1. In which scenarios is detection capabilities testing considered an alternative approach to threat hunting?
2. What are the differences between detection capabilities hypotheses and threat hunting hypotheses?
3. Propose additional detection hypotheses based on different attack scenarios, emphasizing the proactive identification of security threats.
4. What are the risks associated with misconfigured security services? How can they impact an organization's cybersecurity posture?
5. Provide examples of how misconfiguration of detection tools can lead to inadequate coverage, false negatives, and alert fatigue.
6. Mention the different forms of misconfiguration in security services and their implications for threat detection and response.
7. What is the concept of purple teaming?
8. How does purple teaming help improve detection and response capabilities?
9. What is the objective of conducting a gap analysis?
10. What are the steps involved in gap analysis?