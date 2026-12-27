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

Why it's important:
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

Some vulnerabilities could be:
- doors or windows left unlocked
- easily pickable locks
- lack of fencing or surveilance around the perimeter
- improper handling of keys or access cards
- poor lighting/visibility
- servers or network devices that are accessible to anyone
- weak protocols for handling visitors within a secure area
- computers left unlocked in a public space

Physical security is just as crucial as cybersecurity. Your digital security can be amazing but it's pointless if they can walk in and see all your sensitive data in person