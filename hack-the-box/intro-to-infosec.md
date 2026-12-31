# Core Principles
**Confidentiality** - only the people who need to see it see it

**Integrity** - data is up to date and must be authorised to be modified

**Availability** - ensure data is available when needed

**Non-repudiation** - legal - ensures a party cannot deny that something that's theirs is theirs

**Authentication** - users and accounts - ensures access can be properly restricted and filtered

**Privacy** - Ensures data storage and collection complies with relevant laws

## Processes
**Risk assessment** - find and evaluate threats and vulnerabilities

**Security planning** - allocate resources and develop strategies for any risks you've identified

**Implementation of security controls** - deploying solutions both active and preventative

**Monitoring and detection** - continuously watches for anomalies to identify security incidents as quickly as possible

**Incident response** - reacts to security incidents that were detected and follows procedure to eliminate it

**Disaster recovery** - rebuilding and restoring after a major incident

**Continuous improvement** - learn from security incidents and update security accordingly

## Purpose of Information Security
**Protecting sensitive data from unauthorised access** - self explanatory

**Ensuring business continuity** - keep critical systems/data available and continue operations when actively fixing a security incident

**Maintaining regulatory compliance** - makes sure data laws are followed

**Preserving brand reputation** - protects image to the public and to investors

**Safeguarding intellectual property** - protects valuable ideas or information from unauthorised use to keep an upper hand in the market

**Enabling secure digital transformation** - enables adopting new technologies while managing any risks that can arise

## Tools in infromation security
**Firewalls** - control incoming and outgoing network traffic

**Intrusion detection/prevention systems** - check for and block suspicious activities

**Vulnerability scanners** - identify potential weaknesses in systems

**Penetration testing tools** - simulate attacks to find vulnerabilities

**Encryption tools** - encrypt data to protect it's confidentiality and integrity

**Access control systems** - manage user permission levels

**Security awareness training platforms** - educates staff or users about security practices

# Network Security
losses from an attack can be financial, reputational or legal

## Responsibility
IT department -> Network security manager -> CISO

# Application security
Applications must be developed, deployed and maintained in a way that preserves the confidentiality, integrity, and availability (CIA triad)

Application security must be considered at the earliest stages of the software development life cycle

## Pseudo-Software-Application
**Development** - ensure access rights are in place, code should have no weaknesses, and data must be encrypted

**Testing for vulnerabilities** - penetration testing, review code, try to access encrypted files

**Ongoing security monitoring** - monitor for threats and regularly update

Security isn't an afterthought, design with it in mind

**Threat modeling** - imagine ways an attacker could break in

**Secure code reviews** - check code for weak spots

**Servers and databases** - if these are insecure the whole system is at risk

**Authentication and authorisation** - only the right people can get in, and when they're in they can only access what they should

## Application Security Responsibility
**Developers** - responsible for writing secure code

**Security architects** - design overall structure of applications and supporting infrastructure

**IT operations** - maintain the security of the production environment where these apps run

**Application security manager** - responsible for the overall management of application security

**Penetration testers** - responsible for testing the security of an application

# Operational Security
Opsec  aims to maintain a secure environment for an organisaton's everyday operations

**Assets identification** - figure out what items are the most important to protect. These are "critial infromation assets"

**Threat identification** - what could possibly go wrong?

**Vulnerability identification** - take action to defend vulnerabilities through passwords, cameras etc

**Access control** - decide who gets to access sensitive data, audited regularly to update permissions

**Monitoring** - monitor for new threats and adapt accordingly

Opsec is about identifying critical information, seeing what could be a threat or a vulnerability, and implementing measures to protect against them

**Change management** - any changes done must be done in a secure manner

Staff should be trained on security awareness, including phishing attacks, strong passwords, and proper handling of sensitive info

## OpSec Responsibility
responsibility falls on InfoSec team, led by the CISO, who works closely with IT, HR, and Legal

Testing of OpSec measures is often done by internal or external consultants and pentesters to identify weaknesses and fix them before hackers can exploit them

# Disaster Recovery and Business Continuity
The goal of disaster recovery and Business continuity is to minimise downtime and data loss following a catastrophic event. A DR plan includes how to back up data, replicate systems, and fallover to altenative sites/systems

## Disaster Recovery
DR focuses on restoring the essential systems as quickly as possible

## Business Continuity
BC is a broader plan. It means figuring out how to maintiain operations during and after a disruption

A good DR/BC strategy is essential for protecting against financial losses, maintaining customer trust, and safeguarding reputation

## Responsibiliity
DR and BC responsibility falls to a dedicated team within an organisation, usually led by a business continuity manager or a similar role.

They set **recovery time objectives** and **recovery point objectives** and design strategies to meet these goals.

Pentesters will help test these plans and prove if they actually work in the real world

# Cloud Security
Cloud is like a shared storage facility, which needs it's own security

You rely on the provider's management for certain parts of security. You take care of your own data and applications, this is the **shared responsibility model**

some things that can go wrong are **data breaches**, where your data is stolen, **insecure APIs**, where unauthorised people can enter, or **misconfigured cloud storage**, where improper settings expose your data to the public, or if someone can gain control over your account without your permission, they can **hijack your account**

## Key Areas of Cloud Security
**Data protection** - encrypting both stored data and data in transit

**Identity and Access Management** - ensuring only authorised users can see certain data

**Network Security** - protecting data as it moves through the network

**compliance** and **governance** - adhering to laws and regulations about data handling

## Responsibility
**Cloud service providers** - handle overall security infrastructure of the cloud

**You** - responsible for implementing a strong password, managing user access, and safeguarding your data

**Security teams** - develop strategies and conduct risk assessments

Ongoing testing of cloud security through penetration testing is essential as new tools are always emerging

This means that cloud security will need constant updating to defend against new threats

# Physical Security
The protection of the actual hardware - servers, network equipment, printed documents

If one security measure fails, there should be others in place to maintain protection

### Why it's important:
- protects expensive equipment and critical data
- keeps employees and visitors safe
- helps prevent disruptions and keep the normal workflow
- follows regulatory compliance

## Responsibility
Physical security responsibility falls to a dedicated department usually, who report to a CISO or CSO, working closely with HR and IT

**Facilities management team** - maintain building and ensure security measures are in place and functioning

**IT security team** - secure hardware and network equipment

**All employees** - all given a role or instructions for security protocols

Physical security must also be penetration tested by a **red teamer**

### Some vulnerabilities could be:
- doors or windows left unlocked
- easily pickable locks
- lack of fencing or surveilance around the perimeter
- improper handling of keys or access cards
- poor lighting/visibility
- servers or network devices that are accessible to anyone
- weak protocols for handling visitors within a secure area
- computers left unlocked in a public space

Physical security is just as crucial as cybersecurity. Your digital security can be amazing but it's pointless if they can walk in and see all your sensitive data in person

# Mobile Security
Your mobile device is like a treasure chest with loads of sensitive information on it that you carry everywhere

Hackers will try to steal your personal info, corrupt your device, or expose your data

The data we're trying to protect - contacts, messages, bank info, corporate data and business documents

## Device Protection
**Device security** - prevent unauthorised access through passwords, faceID etc.

**Data security** - encrypt data so that if an attacker has access to your data, it cannot be read, and that backups are made

**network security** - secure communication protocols are essential to ensure the data between your device and other services are confidential

**Application security** - controling what apps you download and what each app can access, only giving nessecary permissions

## Responsibility
**IT departments** - implement + manage security solutions like device encryption and secure networks

**CISO** - assess risks with mobile use and general security strategies and compliance with legal requirements

**Security teams** - test security measures through pentesting

**IT security managers** - oversee daily operations, ensure policies are followed, tools function, and adapting to new threats

Mobile devices bridge the gap between personal and professional for many of us, so are a huge target

# Internet of Things Security
IoT is the network of everyday objects which connect to the internet like smart home devices or fitness trackers or even cars. Since these are so integrated into our daily lives, it is essential that they are secured

IoT devices have limited processing power and memory, so security features are hard to implement. Many of these devices are deployed at once so have a high chance of one being hacked. A hacked smart device could escalate to someone having control over your whole network

## Responsibility
Overall management falls to the company's infoSec team, led by the CISO or a dedicated IoT security manager. However sometimes the responsibility is shared between others:
- **Device manufacturers** are the architechts who design the devices with security in mind to begin with
- **Network administrators** secure the networks that the IoT devices connect to
- **Application developers** ensure that the applications that interact with these devices are secure

# Distributed Denial of Service
a **DDoS** attack is a malicious attempt to interrupt the normal function of a website, server, or online service by overwhelming it with a flood of internet traffic. Where a **DoS** attack comes from a single source, a **DDoS** attack comes from multiple locations, usually infected computers (called a **botnet**)

## How it works
The attacker sends a command to the **botnet** telling all the infected devices to send requests to the victim simultaneously. This surge of traffic uses all the target's bandwidth and processing capacity causing it to slow down or crash. This prevents legitimate users accessing the service

## Impact
IoT devices are common targets for a botnet

the main impacts are **financial** - the businesses can lose money from lost sales, and **reputational** - a prolonged outage can damage customer trust and divert customers to competitors

DDoS attacks can be used as a smokescreen to perform more nefarious activities because the security teams are busy with the attack

## Ransomware
Ransomware infects a server, network or computer and encrypts valuable files so that they become inaccesible. They then demand a payment in exchange for a decryption key

Goal is pretty much always financial gain

## How it works
WannaCry was a ransomware in 2017 that took over things like the NHS demanding payments in Bitcoin

The ransomware usually initially enters via a deceptive phishing email or some other form of infiltration

Paying the ransom never gaurantees release of the files and also marks the victim for future attacks because the attackers know that they will pay

## Impact
Ransomware is dangerous in critical sectors like healthcare as it can endanger lives

**Data loss** is a big concern, as well as **reputational** and **financial** damage

# Social Engineering
Relies on decieveing people into revealing confidential information or taking actions that compromise security.

## How it works
### Some examples are:
- **Phishing** - a deceptive email that appears to come from a legitimate source which can capture your sensitive information

- **Pretexting** - creating a fake scenario to extract information, for example calling you claiming to be from the IT department asking for your login details

- **Baiting** - using the promise of something to lure victims into a trap e.g. leaving a USB labelled "Employee Salaries", so the employee finds it cna plugs it in because they were curious

- **Tailgating** - someone holding the door for you to be polite, allowing you access into a secure area

- **Quid pro quo** - offering a benefit in exchange for information or access e.g. offering to upgrade software for free in exchange for login details

## Impact
**Data breaches** - unauthorised access to sensitive data, can affect millions of users

**Financial losses** - self explanatory

**Reputational damage** - self explanatory

**Operational disruption** - critical systems can become compromised leading to downtime

social engineering allows sophisticated technological defences to be bypassed by the weakest link: people

# Insider Threat
Refers to employees, contractors, or business partners who have authorised access and could misuse their privileges

**Malicious insiders** - aim to steal sensitive info, sabotage systems or commit fraud for personal gain, revenge or to benefit another organisation

**Negligent insiders** - accidentally cause harm

**Compromised insiders** - external attackers gain access to an insider's credentials, then operate as them

Insider threats are hard to detect because it usually doesn't look much different from their normal activity

## How it works
Insider threats follow the **insider threat kill chain**. This works in stages:
- **Motivation** - the insider develops a reason to act against the organisation
- **Planning** - they assess their privileges and identify valuable assets to exploit
- **Preparation** - gathering nessecary tools or info to execute their plan
- **Execution** - malicious activity is taken, including data theft, system sabotage or unauthorised sharing of confidential information
- **Concealment** - atempts to avoid detection by covering their tracks by deleting logs, using others' credentials or disguising their activities as normal tasks

Since insiders act inside a trusted environment, their actions usually dont raise red flags. They likely know the security measures in place and how to avoid them

## Impact
**Financial impact** can be from direct theft to the cost associated with dealing with the problem caused. **Reputational damage** can also be caused by an insider breach, leading to loss of business and decreased market value

If intellectual property is stolen, an organisation can lose it's competitive edge. Internal morale and trust can be damaged too.

If data protection laws are broken there will be substantial fines

**Legal ramifications** can extend to lawsuits, with affected customers or partners filing suits for damages, while shareholders of public companies might sue for negative impact to stock value. All in all, it's very very bad for the company

# Advanced Persistent Threats
Continuous cyber attack where an attacker gains access but also remains undetected for a long time. These require significant resources and planning, so are usually state sponsored or done by criminal organisations

The primary objective is **long-term access** to sensitive info or critical systems

Some APTs aim to disrupt critical infrastructure like power grids or communication networks

## How it works
It begins with **reconnaissance**, where the attackers gather information on the target. Then the initial **infiltration**, often via phishing emails or exploiting vulnerabilities. Once inside, the attackers establish a foothold by installing malware and creating backdoors

They then escalate priviliges and compromise systems. They then attempt to sneakily transfer valuable info out of the network. Since they have so many backdoors, if discovered they can sometimes get back in

## Impact
APT attacks can be devastating, the **financial** cost from theft of sensitive info, cost of recovery, and operational downtime can seriously affect an organisation. This also leaves room for **reputational** damage

**Legal** compliances often follow, with big fines, and potential lawsuits. APTs can also lead to increased security costs and psychological impacts on employees

# Threat Actors
A threat actor team is a group of people working together to carry out cyber attacks. They're the same as a red team, but where a red team acts to secure a company, threat actors have malicious intent

**Programmers** create malware to exploit systems, **network specialists** navigate digital infrastructure to locate weak points. **Social engineers** use psychological manipulation to decieve individuals into revealing sensitive info. **Data analysts** process stolen info to extract intelligence, and the whole operation is overseen by a **team leader** who coordinates the attack

A threat actor may also be an individual with a very diverse skill set

An **exfiltration specialist** safely extracts data or deploys ransomware while avoiding detection and covering tracks

### They may use many tools:
- the recon specialist may use network scanners, OSINT, and social engineering
- malware, rootkits, or custom scripts may be used to gain access
- encrypted communication, data obfuscation, and VPNs may be used to reduce the trace

They will refrain from loud methods of access like brute forcing because they trigger alarms and get them caught

## Objectives
Primary objective - infiltrate and exploit
Motivations - **Financial** or **espionage** for governments or corporations

Political, religious, or social **ideologies** can also be a motivator for some teams. There are a million different motivations a threat actor(s) could have

# Red team
A specialised group of cybersecurity professionals who pentest an organisation - they test not just the technology but the people too and physical security

A typical red team is made from people with different specialties. A red team is basically a team of threat actors that act for good to test the companies defenses

## Purpose
Primary purpose is to improve an organisation's security by identifying weaknesses regular checks might miss

Red team engagements are usually long term projects - weeks or months

Most people in the company don't know that the attack is happening so that the responses are genuine

They document everything they do for the organisation in detail

Then, at the end they produce a report including how they got in, what they could access and how to strengthen their defenses. This report is usually shown to the CISO

Some improvements that they could suggest are employee training, upgrading technology, or improving physical security

## Objectives
They focus heavily on the human aspect

They also assess current employee training and how it can be enhanced. Third party vendors that work with the organisation are also investigated

# Blue Team
The group who protect a company

### The team usually consists of:

- **Security analysts** who monitor networks constantly for suspicious activity
- **Incident responders** who react to breaches, containing the threat and mitigate any damage

- **Threat hunters** who proactively search for hidden threats or vulnerabilities inside the system before they can be exploited by the bad guys

- **Security engineers** who design, implement, and maintain security measures

- The **security operations centre**, which is staffed 24/7 and coordinates all security activities

## Purpose
The primary mission is to protect an organisation's digital assets from cyber threats. They focus on **prevention** by implementing security measures like firewalls, intrusion detection systems etc. as a deterrent to attackers. They **monitor** the system constantly scanning for threats to identify threats

When a threat is detected, they are trained to respons quickly and contain the threat before too much damage is caused

Blue teamers must keep learning and adapting to stay one step ahead of attackers as tech changes so fast

The blue team is like the immune system of an organisation

## Objectives
### The blue team focuses on 4 main objectives:
- **Continuous monitoring** - tools like Security Information and Event Management, **SIEM** and Intrusion Detection Systems, **IDS**, Endpoint Detection and Response, **EDR** to identify potential security issues, detect unauthorised devices, and spot patterns

- **Implementing security controls** - firewalls, to manage traffic, access controls to restrict data and system access etc.

- **Incident response** - when a security incident happens, the incident response team follow a structured approach to investigate the breach, contain it and eradicate it, and learn from it

- **Collaboration and training** - working with other departments to align security measures and protocols, and educate employees

# Purple Team
The purple team is where red and blue teams come together to work

## Composition of purple team
### Purple team includes members from both red team and blue team:
- **Penetration testers**/ethical hackers who attempt to break into systems and exploit vulnerabilities

- **Incident responders** and **security analysts** who detect attacks, respond to incidents, and mitigate damage

In a purple team, they work together

## Purpose
Enhance an organisation's overall security posture

### By combining security efforts, they aim to:
- Improve security defenses
- Enhance detection and response
- Encourage continuous improvement

### Purple teams strive to achieve the following objectives:
- **Collaborative security testing** - red team members will simulate attacks while blue team members defend in real time

- **Knowledge sharing and skill development** - they can exchange their expertise, which helps each side understand the other's goals better

- **Continuous monitoring and adaptation** - they will jointly monitor the latest threats, vulnerabilities, and defense mechanisms

- **Enhanced incident response** - Purple teams allow for faster development and make the team more coordinated when responding to threats

# Chief Information Security Officer
A senior level executive who shapes the strategy and programs to protect the business from cyber threats and ensure all sensitive data is confidential, untampered, and available to those who need it

They develop security strategies, implement policies, and manage risk, which involves identifying vulnerabilities, determining how to fix it, and assessing acceptable risk levels

In a security incident, the CISO oversees the response team. They also establish and enforce security policies, standards and controls. **Collaboration** is a key aspect of their role, working with executives accross departments and to align security measures

## Purpose
To ensure the organisation's assets are protected from threats

The CISO works with other executives to ensure that the business operates properly while implementing security measures

The CISO ensures that the **CIA** are met - Confidentiality, Integrity, and Availability of data

## Incident handling
The CISO will take lead in coordinating response efforts accross teams

Daily activities might include reviewing security reports, meeting with executives to discuss security strategies' alignment with business objectives, overseeing risk assessments, or responsing to an incident if one occurs

The CISO must also stay updated on the latest cybersecurity threats and trends

# Penetration Testers
Someone who acts like a real hacker but without the malicious intent to test a company's security

### Key functions of a penetration tester:
- **Ethical hacking** - simulating attacks on systems to find vulnerabilities

- **Identifying security flaws** - using tools or techniques to find weaknesses hackers might exploit

- **Reporting findings** - communicate the findings to the organisation's management and IT teams and recommend solutions

- **Continuous learning** - staying updated on the latest techniques, tools, and security practices to stay one step ahead of cyber criminals

### Penetration testers share a similar skill set:
- **Technical expertise** - in depth knowledge of OS, programming languages, network protocols, and common software vulnerabilities

- **Analytical thinking** - methodically test systems and interpret results

- **Communication skills** - writing detailed reports and explaining complex findings in a non-technical way for stakeholders who aren't technical

Pentesters may be part of the organisation's internal team or hired from a cybersecurity firm

## Purpose
Primary purpose is to simulate real world cyber attacks to identify vulnerabilities in an organisation's infrastructure

They don't just identify vulnerabilities but assess the assosiated risks too and provide fixes based on potential impact

They may also educate staff about potential attack vectors like phishing, social engineering etc.

## Impact
Aswell as reducing risk of data breaches, regular pentesting shows that an organisation is committed to protecting sensitive data and are adhering to compliance

They typically report to a CISO, collaborating with whoever is relevant

# Security Operations Centre
A SOC is a centralised unit who act as the core or an organisation's cybersecurity operations. A SOC is staffed with a diverse team of cybersecurity professionals, each with an area of expertise

**SOC analysts** are the primary defenders who monitor alerts, investigate suspicious activities, and respond to incidents. They are typically organised into 3 tiers:
- **Tier 1** analysts - handle initial alerts and basic threat analysis

- **Tier 2** analysts - manage more complex incidents, conduct deeper investigations, and mentor their junior counterparts

- **Tier 3** analysts - serve as incident responders, tackle critical security issues, and perform advances threat analysis

The **SOC manager** oversees the operation, coordinating activities, managing the team, and ensures procedures and objectives are followed

**Threat hunters** proactively search for hidden threats that may have evaded standard detection. **Security engineers/architechts** maintain and enhance the SOC's technological infrastructure and tools

## Purpose
Primary purpose - guard an organisation's digital landscape

a SOC enables reapid response to incidents, and maintains business continuity

The SOC falls under the responsibility of a CISO, and the SOC team works closely with **IT departments** and **Management and executive teams**

The SOC provides valuable insights and metrics useful to enhance the overall security posture of the organisation

# Bug Bounty Hunter
Skilled cybersecurity proffessionals who work on their own to find vulnerabilities in digital assets (software, websites, or complex systems)

## Bug bounty programs
Organisations will implement a bug bounty program to invite bug bounty hunters to find bugs and report it to them. They reward them with public recognition and usually, financial compensation.

More severe flaw found = more money. Bug bounty programs can be public or invite only

### Bug bounty programs are ususally structured around these key components:
- **Scope definition** - a detailed description of what is off limits and what they can test

- **Rules of engagement** - outline what actions are allowed/prohibited to ensure legal and ethical boundaries are followed, protecting both parties

- **Reward structure** - the compensation is clearly defined, typically tiered, with rewards varying on severity and potential impacts of the vulnerability

## Purpose
To enhance an organisation's security posture by inviting others to find and report vulnerabilities.
### Organisations can achieve multiple objectives:
- **Identify hidden vulnerabilities** - an external perspective is useful

- **Improve security posture** - identified vulnerabilities are remedied

- **Conduct cost effective testing** - allows access to high talent individuals without hiring anyone

- **encourage responsible disclosure** - establish and maintain an ethical and legal channel for cybersecurity researchers to report vulnerabilities

### For hunters, benefits/opportunities include:
- **Skill enhancement and application** - test skill in the real world

- **Earn substantial rewards** - recieve financial compensation

- **Gain industry recognition** - build respect and visibility to the cybersecurity community

- **Contribute to cybersecurity advancement** - help create a safer digital world

# Reccomendations
## What am I doing this for?
I'm learning and teaching myself about cybersecurity mainly because I find it interesting and I like the idea of understanding this whole digital world most people don't even know exists, but is so important to our lives and will only increase in importance