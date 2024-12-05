# Scenario:

## A Good Day to Start Threat Hunting

BrightWash Manufacturing is a well-established manufacturer of cleaning solutions. While not at the forefront of technological innovation, BrightWash has maintained a basic level of digital security, primarily relying on standard security protocols and a small yet dedicated IR team.

You and the rest of the IR team usually spend most of your time managing routine security tasks. Lately, however, a growing sense of unease has permeated the team. In light of the extreme lack of security alerts, you have begun to question the effectiveness of the existing defenses.

During a routine check, one of the team members notices an irregularity in the server logs. A pattern of login attempts during off-hours didn’t trigger any alarms but appears inconsistent with normal employee behavior. This discovery raises a question: Is it just a benign anomaly or are your defenses less robust than you thought?

Faced with this uncertainty, you and the IR team must step beyond your usual reactive role to proactively investigate this anomaly, venturing into the domain of threat hunting to determine whether it's a sign of a more sophisticated threat lurking beneath the surface.

Assuming the role of a threat hunter at BrightWash Manufacturing, you will be required to:
* Articulate the specific objectives of threat hunting in BrightWash Manufacturing's current situation.
* Develop and execute a structured plan to investigate the anomaly, applying the steps of the threat hunting process.
* Propose how the IR team at BrightWash can incorporate regular threat hunting activities into their routine security tasks.
* List and explain the key responsibilities you will assume as a threat hunter in this scenario.
* Identify and utilize relevant data sources to support your investigation of the anomaly.
* Set up and configure a log management system like the ELK Stack for effective monitoring and analysis.
* Establish a baseline of normal network and user behavior for BrightWash and adjust it over time as necessary.
* Consider various threat hunting methods, such as hypothesis-driven or data-driven approaches, to investigate anomalies.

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

## Threat Hunting Foundations

Use this lesson companion to help you retain and synthesize the information that is integral to your progress. As you engage with the lesson material alongside your instructor, take note of key points and extract pertinent details.

## Introduction to Threat Hunting

1. What is threat hunting and why is it considered a proactive approach in cybersecurity?
2. What are the four main objectives of threat hunting?
3. What role do security professionals play in the success of threat hunting activities?
4. Explain the importance of skilled expertise in threat hunting.
5. Fill in the chart describing the differences between threat hunting and traditional security monitoring:

| Aspect | Threat Hunting | Traditional Security Monitoring |
| :--- | :--- | :--- |
| Definition |  |  |
| Approach |  |  |
| Goal |  |  |
| Tools and Techniques |  |  |

6. Why is the assumption of compromise and the recognition of the sophistication of adversaries crucial in threat hunting?
7. Name the main stages of the threat hunting process and explain why each stage is essential.

## Threat Hunting in an Organization

1. What challenges does an organization face in establishing a threat hunting team?
2. What types of organizations might need to establish a threat hunting team?
3. List two advantages and two disadvantages of outsourcing to a specialized cybersecurity firm for threat hunting.
4. What are the potential limitations of using automated threat hunting software?
5. How can incident response teams contribute to threat hunting?
6. In what situations does transitioning incident response teams to threat hunting roles become a practical strategy?
7. What roles are usually found in a threat hunting team?
8. Explain why having a diverse threat hunting team is essential for an effective threat hunting strategy.
9. What are the responsibilities of a threat hunter?

## Data Collection and Management

1. Why is comprehensive coverage, timely access, and historical analysis crucial for successful threat hunting?
2. What are the four key data sources? Briefly describe them.
3. What challenges can organizations face if they store data for too short a period and what issues can arise from storing data indefinitely?
4. Describe the stages in a data lifecycle and explain the importance of each stage for effective data management.
5. What are log management systems and why are they important?
6. Explain the components of the ELK Stack (Elasticsearch, Logstash, Kibana, Beats) and their collective role in log management.
7. What are the essential steps in setting up an ELK Stack?
8. What Elasticsearch configurations are relevant for a single instance setup?
9. Why does Logstash require configuration? What role do parser plugins play in Logstash?
10. Describe the main settings in Kibana's configuration file.
11. After setting up the ELK Stack, how can it be configured to receive data from multiple sources and what types of data can be ingested?
12. Why has the ELK Stack become popular for threat hunting and searching through logs?

## Data Collection and Management

1. What are the core components of the Diamond Model and why is it essential for analyzing cyber intrusions?
2. Compare and contrast IoC-based hunting with threat hunting’s hypothesis-driven approach.
3. Why is machine learning and analytics increasingly important in modern threat hunting methods?
4. What is the Pyramid of Pain? Describe which IoCs are considered easier or harder for attackers to modify.
5. Define what a baseline is in the context of threat hunting and incident response.
6. In what ways does having baseline data enhance the detection of threats in a network?
7. Fill in the chart describing the differences between using and not using a baseline with collected data:

| Aspect | Without Baseline Data | With Baseline Data |
| :--- | :--- | :--- |
| Detection of Threats |  |  |
| Response Time |  |  |
| Incident Analysis |  |  |

8. Compare the advantages and disadvantages of establishing a baseline manually versus using automated tools.
9. How do changes in network environments, employee behavior, and technology updates impact the ongoing effectiveness of the baseline in threat hunting?