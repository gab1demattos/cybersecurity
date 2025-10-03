# Log4Shell - CVE-2021-44228

> Zero-day vulnerability in **Log4j**, a popular Java logging framework.

## Identification
- This vulnerability involves remote code execution, meaning an attacker can run malicious code on a target machine.
- It affects version 2 of Log4j between versions 2.0-beta-9 and 2.14.1.
- It affects system running Java, meaning it's not OS dependent.

## Categorization
- This vulnerability has unnoticed existed since 2013, but it was only discovered in November 2021.
- Discovered by Chen Zhaojun of Alibaba Cloud Security Team.
- It has a CVSSv3 severity rating of 10, the highest available score.

## Exploit
- Attackers send specially crafted text into logs that tricks Log4j into fetching and running code from attacker server.
- Easy to trigger via common inputs like headers, user agents, form fields, or messages logged by apps.
- Many simple scanners and scripts search the internet for vulnerable systems automatically.

## Attacks
- Log4Shell was used to target VMWare vCenter servers to gain access to the server and move laterally across enterprise networks.
- Attackers installed cryptocurrency miners, Cobalt Strike, and recruited the devices into a botnet.
- The Belgian Ministry of Defence experienced a breach attempt, forcing partial network shutdown.
- Servers supporting the game Minecraft suffered millions of exploit attempts of the Log4j 2 Java library.

## Correction/Countermeasures 
- This issue is fixed by limiting JNDI data source names to the java protocol in Log4j2 versions 2.17.1, 2.12.4, and 2.3.2.
- In order to mitigate problem, Java 8 (or later) users should upgrade to release 2.16.0 and Java 7 users should upgrade to release 2.12.2.
- After fixing, scan systems, search logs for exploit patterns, and run vulnerability checks to confirm protection.