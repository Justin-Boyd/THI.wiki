# Scenario:

## Considering an Advanced Attacker

As you and the team continue the BrightWash Manufacturing investigation, you start to suspect you might be dealing with an advanced persistent threat targeting the network infrastructure. The subtle irregularities previously observed in server logs could be a series of sophisticated maneuvers that correspond with characteristics of APTs managing to stay undetected.

This thought prompts the team to reevaluate their approach, understanding that they are not dealing with a typical opportunistic attacker, but a potentially highly skilled and persistent adversary aiming to establish a long-term presence within their network.

In response to this escalating threat, the team thinks of implementing proactive measures to outmaneuver the APT. Leveraging insights from notable cases, you consider further enhancing the logging and monitoring capabilities into system activities that could indicate malicious behavior. Additionally, the team is considering deploying honeypots strategically through the network but needs to better understand which type will fit best.

These measures will likely provide the indications missing to understand what is happening in the environment.

* As a threat hunter at BrightWash Manufacturing, you will:
* Differentiate between advanced persistent threats (APTs) and opportunistic attackers, focusing on their unique characteristics and risks.
* Investigate notable APTs like Volt Typhoon to understand their tactics, techniques, and procedures (TTPs).
* Examine the application of living-off-the-land (LOTL) techniques by APTs, specifically focusing on examples like Certutil and Windows Management Instrumentation (WMI).
* Implement enhanced logging and monitoring techniques, including Sysmon, to detect LOTL techniques and other subtle APT activities.
* Understanding the categorization of honeypots, deployment strategies, and the insights they can provide into APT behavior.
* Review adversary simulation and emulation exercises to evaluate the effectiveness of current defenses and threat hunting strategies against APTs.
* Utilize APT simulation tools and frameworks, such as APTSimulator and Caldera, to refine threat hunting tactics and improve overall security posture.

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

## Dealing with Advanced Persistent Threats (APTs)

Use this lesson companion to help you retain and synthesize the information that is integral to your progress. As you engage with the lesson material alongside your instructor, take note of key points and extract pertinent details.

## Understanding APTs

1. What are advanced persistent threats (APTs) and what is their significance in the cybersecurity landscape?
2. Fill in the chart describing the differences between APTs and opportunistic attackers:

| Aspect | APTs | Opportunistic Attackers |
| :--- | :--- | :--- |
| Objective |  |  |
| Resources |  |  |
| Tactics |  |  |
| Target Selection |  |  |
| Duration and Persistence |  |  |

3. What strategic risks do APTs pose to organizations and how should they be addressed?
4. What are some notorious APT groups and what are their significant cyber activities?
5. Explain the naming conventions and tracking methodologies used for APT groups.
6. How are animal-based naming conventions used in APT taxonomy?
7. Why is identifying APTs crucial for enhancing organizational security postures?
8. What is Volt Typhoon and what are its objectives and tactics?
9. What observations have Microsoft made regarding Volt Typhoon's activities and the methods they employ to avoid detection?
10. How have government agencies responded to the activities of Volt Typhoon?

## Hunting for APTs

1. What makes hunting for APTs particularly challenging?
2. What are some common attack techniques used by APTs and how do they differ from those of common adversaries?
3. Explain the concept of living off the land (LOTL).
4. What are some examples of LOTL utilities commonly used on Windows systems?
5. How can Certutil be misused by attackers for malicious purposes?
6. Describe how attackers can leverage WMI for malicious purposes.
7. What are the challenges associated with detecting LOTL techniques?
8. How can organizations effectively detect and combat LOTL techniques?
9. What is Sysmon and how can it enhance logging and monitoring on Windows systems?
10. How can Sysmon be used for threat hunting, especially when hunting for APTs?
11. How can Sysmon rules be configured to detect the unauthorized use of administrative tools?

## Hunting Using Honeypots

1. Why are honeypots considered valuable tools for threat hunters combating APTs?
2. What is a honeypot and what is its primary purpose in cybersecurity?
3. What are the different levels of honeypot interaction and their respective security objectives?
4. How are honeypots categorized based on the assets they simulate and what are the purposes of each type?
5. What are the primary objectives of production and research honeypots and how do they differ in their deployment and usage?
6. What is a honeynet and why is it considered more complex than a honeypot?
7. Fill in the chart describing the differences between honeypots and honeynets:

| Aspect | Honeypots | Honeynets |
| :--- | :--- | :--- |
| Complexity |  |  |
| Objective |  |  |
| Deployment |  |  |
| Risk Management |  |  |
| Data Collection |  |  |
| Use Case |  |  |

8. What are the key considerations for deploying honeypots effectively?
9. What are some dedicated honeypot solutions available and what are their features?
10. What are the key steps for effectively setting up a dedicated honeypot solution?
11. Describe the configuration settings involved in setting up a dedicated honeypot.
12. What valuable insights can organizations gain from deploying honeypots?

## Adversary Simulation

1. What is adversary simulation and how does it help organizations improve their cybersecurity defenses against APTs?
2. What are the benefits of conducting adversary simulation exercises, particularly in the context of identifying and mitigating APT threats?
3. Fill in the chart describing the differences between adversary simulation and penetration testing:

| Aspect | Adversary Simulation | Penetration Testing |
| :--- | :--- | :--- |
| Objective |  |  |
| Approach |  |  |
| Focus |  |  |
| Outcome |  |  |

4. What are the different options available for simulating adversary actions and what are their respective use cases?
5. What is the APTSimulator project and how does it help organizations test and validate their security controls against APT-style attacks?
6. What is the Caldera framework and how does it automate adversary simulation to test cybersecurity defenses?
7. What are the key components of the Caldera framework?
8. How do Caldera agents function and what tasks do they perform?
9. What are Caldera adversaries and how do they function?
10. How are Caldera operations designed and what aspects of cybersecurity defenses do they test?
11. How can organizations leverage Caldera for APT hunting?