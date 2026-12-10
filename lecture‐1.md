## intro
## Lecture Topics Covered

- Creeper (PDP-11, TENEX OS)
- Cyberwarriors and motivations for cyberattacks
- Malware
  - Worms
  - Trojans
  - Ransomware
  - Persistence
  - Command and Control (C2)
- Malware detection
  - Signature-based detection
  - Behavior-based detection
- Cyber defence
  - Anticipation
  - Cyber Domain
  - Cognitive Domain
  - Honeypots
- Computer System Security
  - Firewalls
  - Cloud security
- Computer security response
  - Prevention
  - Detection
  - Response, containment and recovery
- Security goals
  - Confidentiality
  - Integrity
  - Availability
- Security design principles
  - Least Privilege
  - Fail-Safe Defaults
  - Defence in Depth
- Attack Surface Reduction
- CVE (Common Vulnerabilities and Exposures)
- Attack Surface Analysis
  - External surface
  - Internal surface
  - Identities and access
  - Shadow IT and rogue assets
- The Morris Worm (1988)
  - Targeted systems
  - Exploits and propagation
  - Replication flaw
- Countdown to Zero Day – Stuxnet



# Cybersecurity Fundamentals

## Creeper (PDP-11, TENEX OS)

- Considered one of the earliest computer worms.
- Created in 1971 as a proof of concept.
- Spread from one machine to another.
- Did not cause significant damage.
- Demonstrated that programs could move between networked systems.

## Cyberwarriors

- Cyberwarriors may target systems for financial gain, espionage, disruption or other objectives.
- Some cybercriminals primarily aim to steal money.

## Malware

### Types of Malware

- **Worm:** Self-replicating malware that spreads between systems without necessarily requiring user interaction.
- **Trojan:** Malware disguised as legitimate software to trick users into executing it.
- **Ransomware:** Malware that locks or encrypts data and demands payment.
- **Persistence:** Techniques malware uses to remain on a system after reboot or other interruptions.
- **Command and Control (C2):** Infrastructure used by attackers to remotely communicate with and control compromised systems.

### Malware Detection

- **Signature-based detection:** Identifies malware using known patterns, signatures or characteristics.
- **Behavior-based detection:** Identifies suspicious activity based on how programs behave rather than relying solely on known signatures.

## Cyber Defence

- **Anticipation:** Preparing for threats and potential attacks before they occur.
- **Cyber Domain:** The digital environment involving networks, computers, systems and communications.
- **Cognitive Domain:** The human decision-making, perception and psychological aspects involved in cybersecurity.
- **Honeypot:** A decoy system designed to attract attackers, observe their behavior and gather intelligence.

## Computer System Security

- **Firewall:** Monitors and controls network traffic based on predefined rules. Traditional firewalls alone are insufficient for modern security threats.
- **Cloud computing:** Data and services are distributed across cloud environments, making security, access control and data protection important considerations.

## Computer Security Involves

- **Prevent:** Prevent as many attacks as possible.
- **Detect:** Detect attacks and threats that cannot be prevented.
- **Respond:** Contain incidents, recover systems and reduce the impact of attacks.

## Security Goals

- **Confidentiality:** Ensures information is accessible only to authorized individuals or systems.
- **Integrity:** Ensures information remains accurate and is not improperly modified.
- **Availability:** Ensures systems and information are accessible when needed.

## Design Principles

- **Least Privilege:** Users and processes should only have the permissions necessary to perform their tasks.
- **Fail-Safe Defaults:** Access should be denied by default unless explicitly permitted.
- **Defence in Depth:** Uses multiple layers of security controls so that one failed control does not compromise the entire system.

## Attack Surface Reduction

- **Goal:** Reduce the number of potential entry points available to attackers.
- **Rationale:** A smaller attack surface makes monitoring, protection and defence easier.

## CVE (Common Vulnerabilities and Exposures)

- A CVE is a publicly identified cybersecurity vulnerability assigned a unique identifier.
- CVEs are managed and coordinated through the CVE Program, which involves participating organizations and CVE Numbering Authorities (CNAs).

## Attack Surface Analysis

Attack surface analysis involves mapping out which parts of a system need to be reviewed and tested for security vulnerabilities.

### Attack Surface Components

- **Entry and exit points:** The sum of all paths through which data or commands enter and leave an application.
- **Protection mechanisms:** Code that protects these paths, including resource connections, authentication, authorization, activity logging, data validation and encoding.
- **Valuable data:** All valuable data used by an application, including secrets, keys, intellectual property, critical business data and personal data (PII).
- **Data protection:** Code and mechanisms protecting data, including encryption, checksums, access auditing, data integrity and operational security controls.

### Types of Attack Surface

- **External Surface:** Internet-facing websites, IP addresses, APIs, cloud services and exposed ports.
- **Internal Surface:** Internal networks, workstations, databases and lateral connections between systems.
- **Identities and Access:** User accounts, non-human identities, service accounts, API keys and overly broad permissions.
- **Shadow IT and Rogue Assets:** Unmanaged systems, forgotten staging environments or third-party integrations missing from central inventories.

## The Morris Worm (1988)

- A self-replicating computer program launched on November 2, 1988.
- Infected roughly 6,000 of the internet's 60,000 machines.
- Caused widespread crashes and slowdowns across universities, military sites and research labs.
- Written in C by 23-year-old Cornell graduate student Robert Tappan Morris and released from MIT.
- One of the first computer worms distributed over the internet.
- Triggered the first felony conviction under the U.S. Computer Fraud and Abuse Act.

### Targeted Systems

- VAX computers.
- Sun-3 workstations.
- Systems running Berkeley UNIX (4.2 and 4.3 BSD).

### Exploits and Propagation

- Buffer overflow in the finger daemon (fingerd).
- A debug feature in sendmail.
- Weak password guessing.
- Trusted host relationships, including rexec and remote shell.

### Replication Flaw

- The worm was reportedly intended to gauge the size of the internet rather than destroy files.
- A coding bug caused it to create excessive copies and repeatedly reinfect machines.
- This exhausted system resources and resulted in a denial-of-service effect.

### Mirai Botnet (2016)
- **Attack Vector:** Scanned the internet for IoT devices and routers running weak/factory-default credentials, compromising ~100,000+ devices rapidly.
- **Impact:** Used infected devices as a botnet to launch massive DDoS attacks that disrupted major online platforms.

## Melissa Email Worm (1999) 

### Attack Vector

- Social Engineering and Software Exploits, Specifically picking the first 50 contacts so its more likely to spread and utilizing a marco in Word documents allowing it to replicate itself via electronic mail, Using a stolen AOL credentials to post an infected document.

### Impact

- Since the volume of emails overloaded servers and spreading like wildfire it took down multiple companies and government institutions, it’s estimated that it costed around 80 million US Dollars of damages.


### Exploited Vulnerabilites

- Macro code in word documents to replicate itself and abusing a feature to mass email via outlook.

## Operation Olympic Games (2009)

- An unacknowledged State sponsored attack on Iranian nuclear facilities spearheaded by the United States of America and Israel to disrupt Iran’s nuclear production.
- Due to an oversight, a bug occurred in the program not realizing its not in the airgapped network it spread to computers around the world causing a scandal within the cyber division within the United States Government
### Attack Vector

- Utilizing non restrictive usb control in work computers that was supposedly an air gapped network inside the complex to spread the worm to misconfigure nuclear centrifuges to spin just a tad bit faster or slower to derail nuclear refinement.

### Impact
- Destruction of around 1,000 centrifuges at Natanz (Irans nuclear refinement plant) and spread to around 100,000 computers worldwide

### Exploited Vulnerabilites
- Four different software zero day exploits were used paired with physical infiltration into the complex.

## Ukrainian Power Grid Hack (2015)

### Attack Vector
- Social Engineering via Spear-phishing technique through email compromised three energy distribution companies within Ukraine backed by State actors from Russia.

### Impact
- The Population of Ivano-Frankivsk Oblast (around 230,000 people) were without power for around 1-6 horse during December with freezing temperatures.

### Exploited Vulnerabilites
- Social Engineering, the hackers used Malicious Microsoft Office attachments to spread the malware through the network

## Countdown to Zero Day – Stuxnet

- Stuxnet is described as the world's first digital weapon designed to cause physical damage to industrial hardware.
- Targeted centrifuges at Iran's uranium enrichment facility, Natanz.
- Centrifuges began failing at unusual rates around January 2010.
- Uncovered in June 2010 when security researchers investigated crashing computers in Iran and discovered complex malware using zero-day exploits.
- An aggressive worm update reportedly caused it to escape Natanz and spread globally across the internet, exposing the secret program.
