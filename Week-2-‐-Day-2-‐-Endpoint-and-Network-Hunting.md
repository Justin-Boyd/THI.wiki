# Endpoint Threat Hunting



## System Misconfigurations



## Misconfiguration Examples



## Potential Backdoors



## Hidden Users



## Finding Hidden Users



## Mix in User and Service Accounts



## Remote Management



## Remote Management Software Abuse



## Security Software Tampering



## Addressing Security Software Tampering

| Aspect | Shutdown | Exceptions |
| :--- | :--- | :--- |
| Detection |  |  |
| Prevention |  |  |

## Deviations From the Baseline



## Deviation Examples on Endpoints



## General Strategies to Prevent Misconfigurations



## Consider the Real World Scenario

* 

## Knowledge Check

a

A. By appending a '#' symbol to the username.

B. By using a unique color code.

C. By appending a '$' symbol to the username.

D. By using a special font.

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

a

A. A scheduled task checking for software updates.

B. Creation of new user accounts with administrative privileges.

C. Presence of encrypted network traffic.

D. Logs of users logging in during working hours.

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

a

<details><summary>Answer</summary>
  <pre>
  True
  </pre>
</details>

## Summary



# Network Threat Hunting



## Network vs Endpoint Threat Hunting

| Aspect | Network Threat Hunting | Endpoint Threat Hunting |
| :--- | :--- | :--- |
| Focus |  |  |
| Data Sources |  |  |
| Objective |  |  |

## Benefits of Combining Network and Endpoint Hunting



## C2 Communication



![C2 Communication](https://github.com/Justin-Boyd/THI/blob/main/Images/Weeks/Week2/C2%20Communication.png)

## C2 Communication Characteristics



## Communication Flow



## Tunneling for C2 Communications



## Common Protocols Used for C2 Tunneling



## Advantages of HTTP and DNS in C2 Communications



## Detection and Response



## Approach to C2 Detection



## Tunneling Tools



## Consider the Real World Scenario

* 

## Knowledge Check

a

A. Reduced need for security tools.

B. Enhanced detection capabilities for multi-stage attacks.

C. Increased response time to detected attacks.

D. Lowered IT operational costs.

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

a

A. Because these protocols are rarely monitored by security tools.

B. Because they offer the highest data transfer speeds.

C. Due to their ubiquity and the fact that they are less likely to be blocked by firewalls.

D. Because they are the only protocols that support encryption.

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

a

<details><summary>Answer</summary>
  <pre>
  False - 
  </pre>
</details>

## Summary



# C2 Communication with iodine



## iodine for DNS Tunneling



## Setting Up an iodine Server



## Running the iodine Client



## Tunneled Traffic in Wireshark



## Subdomain Length



![Subdomain Length](https://github.com/Justin-Boyd/THI/blob/main/Images/Weeks/Week2/Subdomain%20Length.png)

## Query Frequency



![Query Frequency](https://github.com/Justin-Boyd/THI/blob/main/Images/Weeks/Week2/Query%20Frequency.png)

## Encoded Data



![Encoded Data](https://github.com/Justin-Boyd/THI/blob/main/Images/Weeks/Week2/Encoded%20Data.png)

## Destination Domain Consistency



![Destination Domain Consistency](https://github.com/Justin-Boyd/THI/blob/main/Images/Weeks/Week2/Destination%20Domain%20Consistency.png)

## Adapting for Other Tools



## Consider the Real World Scenario

* 

## Knowledge Check

a

A. Decreased frequency of DNS requests.

B. Shorter than normal subdomain strings.

C. Consistent targeting of the same domain in frequent DNS requests.

D. Lack of encoded data sections in DNS queries.

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

a

A. Start subdomain lengths.

B. Unusually long subdomain strings.

C. Varying query frequency.

D. Targeting of known domains.

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

a

<details><summary>Answer</summary>
  <pre>
  True
  </pre>
</details>

## Summary



# User and Entity Behavior Analytics (UEBA)



## UEBA Main Aspects



## Behavior Anomalies



## Benefits of Integrating UEBA



## UEBA in Security Platforms



## UEBA Beyond Security



## Consider the Real World Scenario

* 

## Knowledge Check

a

A. Anomaly detection

B. Behavioral profiling

C. Contextual analysis

D. Statistical algorithms

<details><summary>Answer</summary>
  <pre>
  B
  </pre>
</details>

a

A. A scheduled software update.

B. Regular data backup activities.

C. Logging in at unusual hours.

D. Using a company-approved application.

<details><summary>Answer</summary>
  <pre>
  C
  </pre>
</details>

a

<details><summary>Answer</summary>
  <pre>
  False - 
  </pre>
</details>

## Summary

