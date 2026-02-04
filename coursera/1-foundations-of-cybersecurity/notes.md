# Foundations of Cybersecurity - Course 1 Notes

## Course 1 Overview

**Course Structure**: Foundations of Cybersecurity is organized into 4 modules:

- **Module 1**: Introduction to the certificate + what cybersecurity is, entry-level analyst responsibilities, and core skills
- **Module 2**: Evolution/history of attacks + eight CISSP domains + "understand attackers / determine the type of attack"
- **Module 3**: Frameworks & controls, CIA triad, various NIST frameworks, secure design, and security ethics
- **Module 4**: Common tools (SIEM tools and network protocol analyzers) + intro to Linux, SQL, Python

**What I Should Be Able to Explain**:
- What cybersecurity is: reduce risk to protect people, data, systems (CIA triad)
- Entry-level analyst does: monitor alerts (often SIEM), triage, investigate, document, escalate, support incident response
- Why attacks matter to the business: downtime, financial loss, legal/regulatory exposure, reputation damage
- Threat basics: assets, threats, vulnerabilities → risk (likelihood × impact)
- CISSP 8 domains: broad map of the field
- Frameworks vs controls: frameworks guide strategy; controls are specific safeguards
- Secure design: least privilege, defense in depth, minimize attack surface, secure defaults, segmentation, logging/monitoring
- Ethics: protect users/org, follow laws/policies, handle data responsibly, avoid harm, be honest in reporting
- Common tools (high-level): SIEM, IDS/IPS, packet sniffers; intro to Linux/SQL/Python as analyst tools

---

## Module 1: Introduction to Cybersecurity and Entry-Level Analyst Role

### Introduction to Cybersecurity

Welcome to the world of cybersecurity—a dynamic and rapidly evolving field that plays a critical role in protecting our digital society. The cybersecurity industry offers an abundance of security roles today, with a strong growth trajectory for entry-level opportunities. As organizations increasingly recognize the importance of protecting their digital assets, the demand for skilled cybersecurity professionals continues to rise across all industries.

### The Core Purpose of Cybersecurity

The fundamental goal of cybersecurity is to protect organizations, people, data, and devices by minimizing risk. This protection extends beyond technical systems to encompass the entire digital ecosystem, including networks, applications, cloud infrastructure, and the human element that interacts with these systems.

### Essential Mindset: Question Everything

It is paramount in cybersecurity to always ask questions and seek solutions. Security professionals must maintain a curious, analytical mindset that challenges assumptions, investigates anomalies, and continuously looks for potential vulnerabilities. This investigative approach is essential for identifying threats before they can cause harm.

### Personal Background and Transferable Skills

Coming from software engineering, I bring technical communication and critical thinking skills that align with and can enhance cybersecurity work. The ability to understand complex systems, debug issues methodically, and communicate technical concepts clearly are directly applicable to security analysis, incident response, and risk assessment. Additionally, experience with software development provides valuable insight into how applications are built, which is crucial for identifying vulnerabilities and implementing secure coding practices.

### Foundational Concepts

#### Frameworks and Controls

Cybersecurity is comprised of frameworks and controls. **Frameworks** are general solutions—structured guidelines and best practices that provide a strategic approach to managing security risks. They offer a blueprint for building comprehensive security programs. **Controls** are specific solutions—tactical implementations of security measures designed to address particular risks or vulnerabilities. While frameworks provide the "what" and "why," controls provide the "how."

Examples of frameworks include:
- NIST Cybersecurity Framework (CSF)
- NIST Risk Management Framework (RMF)
- ISO/IEC 27001
- CIS Controls

Examples of controls include:
- Firewalls
- Encryption
- Access control lists
- Multi-factor authentication
- Security awareness training

#### The CIA Triad

Also paramount to cybersecurity is the **CIA triad**: confidentiality, integrity, and availability. This fundamental model helps organizations consider risk when setting up systems and security policies:

- **Confidentiality**: Ensuring that only authorized users can access specific assets or data
- **Integrity**: Ensuring that data is correct, authentic, and reliable
- **Availability**: Ensuring that data is accessible to those who are authorized to access it

The CIA triad serves as a foundation for understanding security objectives and evaluating the effectiveness of security controls. Every security measure should support one or more of these principles.

### Core Definitions

**Security (Cybersecurity)**: The minimization of risk and potential exposure; the practice of ensuring the CIA triad; the protection of networks, devices, people, and data from unauthorized access or criminal exploitation. Security is not a one-time implementation but an ongoing process of assessment, protection, detection, response, and recovery.

**Threat Actor**: A person or group that presents a security risk. Threat actors can be external (hackers, nation-states, organized crime) or internal (disgruntled employees, compromised accounts). Understanding different types of threat actors and their motivations is essential for effective threat modeling and defense strategies.

### Entry-Level Cybersecurity Analyst Responsibilities

Entry-level cybersecurity analysts play a critical role in protecting organizations by monitoring, investigating, and responding to security events. Key responsibilities include:

**Monitoring and Alert Management**:
- Monitor security alerts, often in a SIEM (Security Information and Event Management) system
- Review dashboards and security feeds for suspicious activity
- Triage alerts: decide severity/priority, determine if alerts are false positives or require investigation
- Escalate incidents when they exceed analyst capabilities or require higher-level response

**Investigation and Analysis**:
- Investigate security events and potential incidents
- Collect information from logs, network traffic, and system artifacts
- Analyze patterns and correlate events to understand attack scope
- Document findings clearly and accurately

**Incident Response Support**:
- Support incident response activities by collecting information and preserving evidence
- Follow incident response playbooks and procedures
- Assist with containment, eradication, and recovery activities
- Contribute to post-incident reviews and continuous improvement

**Communication and Documentation**:
- Communicate clearly with IT/engineering teams and non-technical stakeholders
- Track work in ticketing systems
- Write clear incident notes and reports
- Translate technical findings into business impact language

**Continuous Improvement**:
- Contribute to improving detection rules and playbooks
- Share knowledge with team members
- Stay current with threat landscape and security trends
- Participate in security awareness and training activities

---

## Module 2: Evolution of Attacks, CISSP Domains, and Understanding Attackers

### Evolution of Cybersecurity

Understanding the evolution of cybersecurity provides crucial context for modern threats, defenses, and frameworks. Cybersecurity didn't emerge overnight—it has evolved as computing advanced, networks connected, threats grew, and regulatory, technological, and cultural responses adapted.

### Early Foundations (1940s–1960s)

**Theoretical Underpinnings**:
- John von Neumann's work on self-replicating automata (1949) introduced foundational ideas behind what would later become computer viruses. This theoretical work laid the groundwork for understanding how malicious code could replicate and spread.

**Isolated Computing and Shared Resources**:
- Early mainframes were physically isolated; security concerns were minimal or limited to physical access control.
- By the 1960s, time-sharing systems (multiple users accessing shared hardware) created new security challenges.
- Access control models and authentication mechanisms began to emerge as essential security components.
- Early "hacking" was often academic or playful—experimenters finding unexpected behaviors or accessing systems not meant for them, driven more by curiosity than malicious intent.

### Emergence of Malware and Security Controls (1970s–1980s)

**Networking and ARPANET**:
- Computer networks like ARPANET allowed remote connections, making security for transmitting information critical.
- The shift from isolated systems to networked computing fundamentally changed the security landscape.

**First Worms and Viruses**:
- **Elk Cloner (1982)**: One of the first computer viruses to spread outside of a lab environment, infecting Apple II systems via floppy disks.
- **Morris Worm (1988)**: The first major internet worm, created by Robert Tappan Morris, which spread uncontrollably across networks and caused widespread disruption. This incident highlighted the need for coordinated incident response and security practices.

**Policy and Law**:
- **Computer Fraud and Abuse Act (1986)**: U.S. legislation that criminalized unauthorized access to computer systems, establishing legal consequences for hacking.
- **CERT (Computer Emergency Response Team)**: Founded in 1988 at Carnegie Mellon University to respond to cybersecurity incidents, marking the beginning of organized incident response.

**Security Models and Authentication**:
- Principles like least privilege, multiuser operating system protections, and authentication became increasingly important.
- Early ideas of auditing and logging emerged as essential security practices.
- Security models began to formalize how access control should work in shared computing environments.

### Mainstream Awareness and Regulatory Focus (1990s–2000s)

**Internet Expansion**:
- Widespread adoption of email, web browsers, and consumer internet usage pushed malware, spam, phishing, and Denial of Service (DoS) attacks into public consciousness.
- The internet became a critical infrastructure, making cybersecurity a mainstream concern.

**Firewalls and Antivirus Tools**:
- Perimeter defenses like firewalls became standard security controls.
- Antivirus software advanced to detect and remove known malware signatures.
- Intrusion detection systems (IDS) began to focus on network behavior analysis.

**Regulatory Frameworks**:
- **HIPAA (1996)**: U.S. law protecting health information, establishing requirements for healthcare organizations to safeguard Protected Health Information (PHI).
- **Sarbanes-Oxley Act (2002)**: Mandated internal controls for financial reporting, requiring public companies to implement security measures to protect financial data.
- **PCI DSS (2004)**: Security standards for payment card data, establishing requirements for organizations that handle credit card information.

**Rise of Organized Cybercrime**:
- Hackers shifted from curiosity-driven to financially motivated actors.
- Phishing emerged as a significant threat vector.
- Botnets formed to conduct large-scale attacks.
- Large-scale data breaches became common, affecting millions of users.

### Sophistication, Response, and Global Reach (2010s)

**Targeted Attacks and Nation-State Actors**:
- Governments engaged in cyber espionage, targeting critical infrastructure and supply chains.
- Advanced Persistent Threats (APTs) emerged—sophisticated, long-term attacks often sponsored by nation-states.
- Stuxnet (2010) demonstrated the potential for cyber attacks on physical infrastructure.

**Data Breaches and Ransomware**:
- Massive breaches (e.g., Target 2013, affecting 41 million customers) highlighted the scale of modern cyber threats.
- The rise of ransomware marked new levels of impact, with attackers encrypting data and demanding payment for decryption keys.
- Organizations needed comprehensive incident response, forensics, and recovery planning capabilities.

**Zero Trust Security and Policy Evolution**:
- Traditional perimeter defenses began giving way to Zero Trust approaches that verify each access request, regardless of location.
- The principle "never trust, always verify" became central to modern security architecture.
- Regulatory demands around transparency, risk management, and privacy grew significantly.

**Framework Development**:
- NIST Cybersecurity Framework (CSF) was first published in 2014, providing a voluntary framework for managing cybersecurity risk.
- Organizations began adopting structured approaches to cybersecurity management.

### Modern Era (2020–Present): Complexity, AI, and Integration

**Remote Work, Cloud, and IoT Expansion**:
- The COVID-19 pandemic massively accelerated remote operations, cloud adoption, and proliferation of IoT devices.
- Each new technology introduced new vulnerabilities and attack surfaces.
- The traditional network perimeter effectively disappeared for many organizations.

**Automation and AI**:
- Attackers and defenders increasingly use automation to scale their operations.
- AI/ML tools improve threat detection and response capabilities.
- However, AI also opens new attack surfaces, including adversarial AI and AI-generated phishing attacks.
- Deepfakes and AI-generated content create new social engineering challenges.

**Updated Frameworks**:
- **NIST Cybersecurity Framework 2.0 (2024)**: Major update introducing the "Govern" function, adding supply chain risk management, and improving scope and readability.
- Frameworks continue to evolve to address modern threats and technologies.

**Regulation Intensifies Globally**:
- **EU Cyber Resilience Act**: Expands oversight of essential services and incident reporting.
- **NIS2 (2022/2555)**: European Union directive expanding cybersecurity requirements for essential and important entities.
- Cross-border regulations and standards become increasingly important as threats are global.

**Modern Threat Landscape**:
- **Ransomware-as-a-Service (RaaS)**: Makes sophisticated ransomware attacks accessible to less-skilled attackers.
- **Supply Chain Attacks**: Targeting vendors and suppliers to distribute malicious code to their customers.
- **Deepfakes**: AI-generated audio and video used for social engineering.
- **AI-Enabled Phishing**: Automated crafting of tailored phishing messages.
- **Social Engineering**: Continues to evolve with new techniques and channels.

**Modern Defense Strategies**:
- Defense in depth with multiple layers of security controls
- Continuous monitoring and threat hunting
- Comprehensive incident response capabilities
- Resilient system design with backup and recovery
- Security awareness training that evolves with threats
- Zero Trust architecture implementation

### Key Shifts Over Time

| Component | Early (1940s–1980s) | Middle (1990s–2010s) | Modern (2020s–) |
|-----------|---------------------|----------------------|-----------------|
| **Threat Actors** | Curious students, hobbyists | Organized criminals, script kiddies | State-sponsored, cybercriminal enterprises, AI-assisted attackers |
| **Attack Types** | Local mainframe misuse | Viruses, worms, phishing | Ransomware, supply chain compromise, social engineering, AI-enabled attacks |
| **Technology** | Isolated systems, no networks | TCP/IP, Web, email | Cloud, IoT, AI/ML, zero trust, automation |
| **Defenses** | Physical security, basic access control | Firewalls, antivirus, IDS | Threat detection/response, encryption, zero trust, security frameworks |
| **Policy & Regulation** | Rare/none | First laws (HIPAA, SOX, PCI) | Global regulations, cross-border standards |
| **Scale** | Individual systems | Organizational networks | Global infrastructure, cloud ecosystems |
| **Response** | Ad-hoc | Incident response teams | Automated response, threat intelligence sharing |

### Why the Evolution Matters

**Contextual Understanding**:
- Recognizing how and why certain threats developed helps anticipate what may emerge next.
- Understanding historical incidents provides lessons for modern security practices.

**Framework Relevance**:
- Modern frameworks like NIST CSF 2.0 are the result of decades of reactive and proactive security learning.
- Each generation of frameworks builds on lessons learned from previous security failures and successes.

**Defense Best Practices**:
- Techniques like layered security (defense in depth), least privilege, encryption, and incident response all stem from earlier failings and successes.
- Understanding the evolution helps explain why certain practices are considered best practices today.

**Ethical, Legal, and Societal Dimensions**:
- Cybersecurity isn't just technical—it involves regulation, compliance, ethics, privacy, and global cooperation.
- The evolution shows how legal and regulatory frameworks have developed alongside technical threats.
- Ethical considerations have become increasingly important as cybersecurity professionals have more power and responsibility.

**Continuous Adaptation**:
- The evolution demonstrates that cybersecurity is not static—it must continuously adapt to new technologies, threats, and business models.
- Security professionals must maintain a learning mindset to keep pace with rapid changes.

### The Eight CISSP Domains

The Certified Information Systems Security Professional (CISSP) certification is based on eight domains that represent the comprehensive knowledge areas of cybersecurity. These domains provide a structured framework for understanding the breadth and depth of cybersecurity practice:

1. **Security and Risk Management**: Security governance, compliance, legal and regulatory issues, professional ethics, risk management concepts

2. **Asset Security**: Information and asset classification, ownership, privacy, retention, data security controls

3. **Security Architecture and Engineering**: Engineering processes, security models, security capabilities, cryptography, physical security

4. **Communication and Network Security**: Network architecture, secure network components, secure communication channels, network attacks

5. **Identity and Access Management (IAM)**: Physical and logical access, identification and authentication, identity as a service, third-party identity services

6. **Security Assessment and Testing**: Assessment and test strategies, security control testing, security process data collection, test outputs

7. **Security Operations**: Investigations, incident management, disaster recovery, business continuity, physical security

8. **Software Development Security**: Security in the software development lifecycle, security controls in development environments, software security effectiveness

These domains provide a comprehensive framework for understanding cybersecurity from multiple perspectives and help analysts understand how different aspects of security work together.

## Phishing

Phishing is the use of digital communications to trick people into revealing sensitive data or deploying malicious software. It is a form of social engineering attack that exploits human trust and psychology.

### Types of Phishing

**Email Phishing**: Mass emails sent to many people with generic messages, often using urgency or fear tactics (e.g., "Your account will be locked").

**Spear Phishing**: A malicious email attack targeting a specific user or group of users, appearing to originate from a trusted source. Highly personalized using victim's details gathered through reconnaissance.

**Whaling**: A form of spear phishing aimed at high-profile targets such as CEOs, CFOs, and other executives. Extremely tailored attacks often involving legal or financial language with urgent requests.

**Business Email Compromise (BEC)**: A type of phishing attack where a threat actor impersonates a known source (often a compromised or spoofed business email account) to obtain financial advantage, typically through unauthorized wire transfers or invoice fraud.

**Vishing (Voice Phishing)**: The exploitation of electronic voice communication to obtain sensitive information or to impersonate a known source. Attackers use phone calls to trick victims.

**Smishing (SMS Phishing)**: Phishing attacks conducted via SMS/text messages, often containing urgent messages with malicious links.

**Social Media Phishing**: A type of attack where a threat actor collects detailed information about their target on social media sites before initiating the attack, using gathered intelligence to craft convincing messages.

**Clone Phishing**: Attackers duplicate legitimate messages previously sent (e.g., from vendors or services) but change links or attachments to malicious ones.

**Domain Spoofing**: Pretending to be from legitimate domains or using slight misspellings (e.g., "gogle.com" vs "google.com") to mislead victims.

### How Phishing Works

1. **Reconnaissance**: Attackers gather information about targets through social media, data breaches, or public sources.
2. **Crafting the Lure**: Creating convincing messages that impersonate trusted entities, use urgency/fear tactics, and include official-looking logos and language.
3. **Delivery**: Sending messages via email, SMS, voice call, or social media.
4. **Exploitation**: Victims click links, enter credentials on fake sites, open malicious attachments, or perform requested actions.
5. **Post-Attack**: Stolen credentials used for unauthorized access, identity theft, malware deployment, or further network penetration.

### Psychological Principles Exploited

- **Authority Bias**: Trusting messages that appear to come from someone in charge
- **Urgency/Fear**: Messages forcing fast decisions compromise critical thinking
- **Scarcity/FOMO**: Limited-time offers or claims that something must be done immediately
- **Reciprocity**: Feeling obligated when someone "helps," even when it's a trick
- **Social Proof**: "Others are doing it" gives legitimacy
- **Liking/Familiarity**: Messages from people or organizations you know or trust

### Red Flags and Indicators

- Suspicious sender address (misspellings, anomalies in domain, doesn't match sender name)
- Generic greetings ("Dear user/customer") vs. personalized
- Sense of urgency or threats ("immediate action required")
- Poor grammar, misspellings, or awkward phrasing
- Links where display text doesn't match URL on hover
- Mismatched URLs or domain spoofing (homograph attacks)
- Unexpected attachments or requests for credentials or sensitive data
- Too-good-to-be-true offers or unsolicited rewards

### Prevention and Defense

**Technical Controls**:
- Email filtering and spam/phishing filters
- Email authentication frameworks: SPF (Sender Policy Framework), DKIM (DomainKeys Identified Mail), DMARC (Domain-based Message Authentication, Reporting & Conformance)
- Secure web browsing tools and browser blocklists
- Multi-Factor Authentication (MFA) to limit damage if credentials are compromised
- Anti-phishing software and secure email gateways
- Malicious link and attachment scanning

**Organizational Controls**:
- Security awareness training for all employees
- Simulated phishing tests to test readiness
- Policies for verifying high-risk requests through second channels (phone/in-person)
- Encourage reporting: easy pathways for staff to report suspected phishing without blame
- Domain monitoring

**Personal/User Controls**:
- Don't click links from unknown or suspicious senders
- Hover over links to see real URLs before clicking
- Check spelling and domain carefully
- Enable MFA on all accounts
- Use unique passwords
- Keep devices and software updated
- Pause and verify before taking action on urgent requests

### Modern Trends and Challenges

- **AI-generated phishing**: Automated crafting of tailored messages makes detection harder
- Rise of phishing targeting MFA systems using adversary-in-the-middle techniques
- Effectiveness of traditional training is limited; phishing awareness must evolve continuously

## Social Engineering

Social engineering is a manipulation technique that exploits human error to gain private information, access, or valuables. It targets the human element of security, which is often the weakest link.

### Types of Social Engineering Attacks

**Phishing**: Digital communications used to trick people (covered in detail above).

**Physical Social Engineering**: An attack in which a threat actor impersonates an employee, customer, or vendor to obtain unauthorized access to a physical location. Examples include tailgating (following authorized personnel), impersonation, or posing as maintenance staff.

**USB Baiting**: An attack in which a threat actor strategically leaves a malware USB stick for an employee to find and install, unknowingly infecting a network. Curiosity and helpfulness are exploited.

**Pretexting**: Creating a false scenario or pretext to obtain information. The attacker invents a situation to engage the target and extract sensitive data.

**Watering Hole Attack**: A type of attack when a threat actor compromises a website frequently visited by a specific group of users. When members of that group visit the compromised site, they become infected.

### Why Social Engineering Works

- Humans are naturally trusting and helpful
- Authority figures are rarely questioned
- Urgency overrides critical thinking
- People want to be helpful and avoid conflict
- Technical defenses don't protect against human manipulation

### Defense Against Social Engineering

- Comprehensive security awareness training
- Verification procedures for sensitive requests
- Clear policies and procedures
- Encouraging a culture of questioning and verification
- Technical controls as additional layers (not replacements for awareness)

## Malware

Malware is software designed to harm devices or networks. It is a broad category of malicious software.

### Types of Malware

**Computer Virus**: Malicious code written to interfere with computer operations and cause damage to data and software. Viruses require user action to spread (e.g., opening an infected file).

**Worms**: Self-replicating malware that spreads automatically across networks without user interaction.

**Trojan Horses**: Malicious software disguised as legitimate software. Users are tricked into installing it.

**Ransomware**: Malware that encrypts files and demands payment (ransom) to restore access.

**Spyware**: Software that secretly monitors and collects information about user activities.

**Adware**: Software that displays unwanted advertisements, often bundled with other software.

**Rootkits**: Malware designed to gain administrative-level access and hide its presence.

**Keyloggers**: Software or hardware that records keystrokes to capture passwords and sensitive information.

### How Malware Spreads

- Email attachments
- Infected websites and drive-by downloads
- Removable media (USB drives)
- Network propagation
- Social engineering tactics
- Software vulnerabilities

### Protection Against Malware

- Antivirus software: A software program used to prevent, detect, and eliminate malware and viruses
- Keep systems and software updated with security patches
- Use firewalls and network security controls
- Practice safe browsing habits
- Don't open suspicious attachments or click unknown links
- Use least privilege principles
- Regular backups to mitigate ransomware impact

## Password Attacks

A password attack is an attempt to access password-secured devices, systems, networks, or data.

### Types of Password Attacks

**Brute Force Attack**: Trying every possible password combination until the correct one is found.

**Dictionary Attack**: Using a list of common passwords or words from a dictionary to guess passwords.

**Credential Stuffing**: Using stolen username/password combinations from one breach to attempt access to other accounts (people often reuse passwords).

**Rainbow Table Attack**: Using precomputed tables of password hashes to quickly find passwords.

**Keylogger Attack**: Capturing keystrokes to steal passwords as they are typed.

**Shoulder Surfing**: Observing someone enter their password.

**Social Engineering**: Tricking users into revealing their passwords.

### Password Security Best Practices

- Use strong, unique passwords for each account
- Implement password complexity requirements
- Use password managers
- Enable Multi-Factor Authentication (MFA)
- Implement account lockout policies after failed attempts
- Use password hashing with salt (not plain text storage)
- Regular password changes (though this is debated in modern security)
- Avoid password reuse across accounts

## Physical Attacks

A physical attack is a security incident that affects not only digital but also physical environments where the incident is deployed.

### Types of Physical Attacks

**Theft of Devices**: Stealing laptops, mobile devices, or storage media containing sensitive data.

**Unauthorized Access**: Gaining physical access to facilities, server rooms, or workstations.

**Dumpster Diving**: Searching through trash for discarded sensitive information.

**Shoulder Surfing**: Observing screens or keyboard input in public spaces.

**USB Baiting**: Leaving infected USB drives for employees to find and use.

**Tailgating**: Following authorized personnel into secure areas.

**Eavesdropping**: Listening to conversations or intercepting communications.

### Physical Security Controls

- Access control systems (badges, biometrics, keycards)
- Security cameras and monitoring
- Visitor management procedures
- Secure disposal of sensitive materials (shredding)
- Locked server rooms and restricted access areas
- Employee training on physical security awareness
- Clean desk policies
- Encrypted storage for portable devices

## Other Attack Types

### Cryptographic Attacks

A cryptographic attack is an attack that affects secure forms of communication between a sender and intended recipient. These attacks target encryption algorithms, key management, or implementation flaws.

### Supply-Chain Attacks

A supply-chain attack is an attack that targets systems, applications, hardware, and/or software to locate a vulnerability where malware can be deployed. Attackers compromise trusted vendors or suppliers to distribute malicious code to their customers.

### Adversarial Artificial Intelligence

A technique that manipulates artificial intelligence (AI) and machine learning (ML) technology to conduct attacks more efficiently. This includes attacks on AI systems themselves or using AI to enhance traditional attacks.

## Threat Actors

A threat actor is any person or group who presents a security risk. Understanding different types of threat actors helps in threat modeling and defense strategies.

### Types of Threat Actors

**Hacker**: Any person who uses computers to gain access to computer systems, networks, or data. Can be ethical (white hat), malicious (black hat), or somewhere in between (gray hat).

**Hacktivist**: A person who uses hacking to achieve a political goal. They often target organizations they disagree with ideologically.

**Internal Threat**: A current or former employee, external vendor, or trusted partner who poses a security risk. They may have legitimate access but misuse it, or they may be compromised by external actors.

**Nation-State Actors**: Government-sponsored attackers conducting espionage, sabotage, or cyber warfare.

**Organized Crime**: Criminal groups conducting cybercrime for financial gain.

**Script Kiddies**: Inexperienced attackers using pre-made tools and scripts.

### Threat Actor Motivations

- Financial gain
- Political or ideological goals
- Espionage and intelligence gathering
- Revenge or personal grievances
- Challenge or notoriety
- Disruption or sabotage

### How Attacks Impact Business Operations

Understanding the business impact of attacks is crucial for security analysts. Attacks don't just affect technical systems—they have real-world consequences for organizations:

**Financial Impact**:
- Direct financial losses from fraud and theft
- Ransom payments (in ransomware attacks)
- Remediation costs: incident response, forensics, system restoration
- Legal fees and settlements
- Increased insurance premiums
- Loss of revenue during downtime

**Operational Impact**:
- System downtime and service disruptions
- Degraded service performance
- Lost productivity as employees cannot access systems
- Disruption to supply chains and business processes
- Inability to serve customers or fulfill orders
- Delayed projects and missed deadlines

**Legal and Regulatory Impact**:
- Regulatory fines (GDPR, HIPAA, PCI DSS violations)
- Breach notification requirements and associated costs
- Lawsuits from affected parties
- Compliance violations and audit failures
- Potential loss of licenses or certifications
- Increased regulatory scrutiny

**Reputational Impact**:
- Customer churn and loss of trust
- Brand damage and negative publicity
- Loss of business partnerships
- Difficulty attracting new customers
- Reduced investor confidence
- Long-term damage to market position

**Strategic Impact**:
- Intellectual property theft
- Competitive disadvantage from stolen trade secrets
- Loss of competitive advantage
- Compromised business strategies
- Damage to innovation capabilities
- Long-term market position erosion

Security analysts must understand these impacts to prioritize incidents appropriately and communicate effectively with business stakeholders about why security matters.

## Assets, Threats, Vulnerabilities, and Risks

**Asset**: An item perceived as having value to an organization. This includes data, systems, devices, people, and intellectual property.

**Threat**: Any circumstance or event that can negatively impact assets. Threats are potential dangers that could exploit vulnerabilities.

**Vulnerability**: A weakness or gap in security that could be exploited by a threat. Vulnerabilities can be technical (software bugs), physical (unlocked doors), or human (lack of training).

**Risk**: The likelihood and impact of a threat exploiting a vulnerability to harm an asset. Risk = Threat × Vulnerability × Asset Value.

**Risk Management**: The process of identifying, assessing, and mitigating risks to acceptable levels.

---

## Module 3: Frameworks, Controls, CIA Triad, Secure Design, and Ethics

### The CIA Triad

The CIA triad (Confidentiality, Integrity, Availability) is a model that helps inform how organizations consider risk when setting up systems and security policies.

### Confidentiality

Confidentiality means only authorized users can access specific assets or data. It ensures that sensitive information is not disclosed to unauthorized parties.

**Controls for Confidentiality**:
- Encryption
- Access controls and authentication
- Data classification
- Non-disclosure agreements
- Secure communication channels

### Integrity

Integrity is the idea that the data is correct, authentic, and reliable. It ensures that data has not been altered, tampered with, or corrupted.

**Controls for Integrity**:
- Hash functions and checksums
- Digital signatures
- Access controls
- Version control
- Audit logs
- Backup and recovery procedures

### Availability

Availability is the idea that data is accessible to those who are authorized to access it. Systems and data must be available when needed.

**Controls for Availability**:
- Redundancy and failover systems
- Backup and disaster recovery
- DDoS protection
- System monitoring and maintenance
- Business continuity planning
- Load balancing

### Balancing the CIA Triad

Organizations must balance all three principles. Sometimes increasing one may decrease another (e.g., strong encryption for confidentiality may impact availability during key management). The right balance depends on the organization's needs and risk tolerance.

## Security Frameworks

Security frameworks are guidelines used for building plans to help mitigate risk and threats to data and privacy. They provide structured approaches to cybersecurity.

### NIST Cybersecurity Framework (CSF)

The National Institute of Standards and Technology (NIST) Cyber Security Framework (CSF) is a voluntary framework that consists of standards, guidelines, and best practices to manage cybersecurity risk.

**Purpose and Usage**:
- Organize a security program by providing a structured approach
- Assess current security state and define target state
- Map security activities to functions and categories
- Communicate security posture to stakeholders
- Prioritize security investments
- Security analysts interact with CSF when understanding how their work (monitoring, detection, response) fits into the broader security program

**Five Core Functions**:

1. **Identify**: Develop organizational understanding to manage cybersecurity risk
   - Asset management
   - Business environment
   - Governance
   - Risk assessment
   - Risk management strategy

2. **Protect**: Develop and implement safeguards
   - Access control
   - Awareness and training
   - Data security
   - Protective technology
   - Information protection processes

3. **Detect**: Develop and implement activities to identify cybersecurity events
   - Anomalies and events
   - Security continuous monitoring
   - Detection processes

4. **Respond**: Develop and implement activities to take action regarding detected cybersecurity events
   - Response planning
   - Communications
   - Analysis
   - Mitigation
   - Improvements

5. **Recover**: Develop and implement activities to maintain plans for resilience
   - Recovery planning
   - Improvements
   - Communications

### NIST Risk Management Framework (RMF)

The NIST RMF provides a structured approach to managing security and privacy risk.

**Purpose and Usage**:
- System-level lifecycle approach for selecting, implementing, and assessing security controls
- More common in government and high-compliance environments (federal agencies, contractors)
- Provides a repeatable process for managing security risk at the system level
- Security analysts may interact with RMF when working in environments that require formal control assessment and authorization processes

**Key Steps**:
- Categorizing information systems based on impact
- Selecting security controls from NIST SP 800-53
- Implementing controls
- Assessing controls to verify effectiveness
- Authorizing systems for operation
- Monitoring controls continuously

### Other Important Frameworks

**OWASP (Open Web Application Security Project)**: A non-profit organization focused on improving software security. Known for the OWASP Top 10 list of common web application vulnerabilities.

**ISO/IEC 27001**: International standard for information security management systems.

**CIS Controls**: A prioritized set of cybersecurity best practices.

## Security Controls

Security controls are safeguards designed to reduce specific security risks. They are specific solutions that implement the general guidance provided by frameworks.

### Types of Security Controls

**Preventive Controls**: Designed to prevent security incidents (e.g., firewalls, access controls, encryption).

**Detective Controls**: Designed to detect and identify security incidents (e.g., intrusion detection systems, log monitoring, security cameras).

**Corrective Controls**: Designed to correct or mitigate the impact of security incidents (e.g., backup systems, incident response procedures, patches).

**Physical Controls**: Controls that protect physical assets (e.g., locks, security guards, fences).

**Technical Controls**: Technology-based controls (e.g., firewalls, antivirus, encryption).

**Administrative Controls**: Policies, procedures, and training (e.g., security policies, employee training, access reviews).

### Defense in Depth

Using multiple layers of security controls provides defense in depth. If one control fails, others can still provide protection. This is a fundamental principle in cybersecurity.

## Secure Design Principles

Secure design principles are fundamental concepts that guide the development and implementation of secure systems. These principles should be applied from the initial design phase through implementation and operation:

**Least Privilege**: Users and systems should only have the minimum level of access necessary to perform their functions. This limits the potential damage if an account is compromised.

**Separation of Duties**: Critical functions should be divided among multiple people to prevent any single individual from having too much control. This reduces the risk of fraud, errors, and abuse.

**Defense in Depth**: Implement multiple layers of security controls so that if one control fails, others can still provide protection. Never rely on a single security measure.

**Secure Defaults / Deny by Default**: Systems should be secure by default, requiring explicit permission to allow access rather than allowing everything by default. Default configurations should err on the side of security.

**Minimize Attack Surface**: Reduce the number of entry points and exposed functionality that attackers can target. Remove unnecessary services, close unused ports, and disable unused features.

**Segmentation / Compartmentalization**: Divide networks and systems into separate segments with controlled access between them. This limits the spread of attacks and contains potential breaches.

**Logging and Monitoring as Design Requirements**: Security monitoring and logging should be built into systems from the start, not added as an afterthought. Design systems to generate useful security logs and enable effective monitoring.

These principles work together to create more resilient and secure systems. Security analysts should understand these principles to evaluate system designs and identify security weaknesses.

## Security Architecture

Security architecture is a type of security design composed of multiple components, such as tools and processes, that are used to protect an organization from risks and external threats.

Key components include:
- Network security controls
- Endpoint protection
- Identity and access management
- Security monitoring and logging
- Incident response capabilities
- Data protection mechanisms

## Security Governance

Security governance refers to practices that help support, define, and direct security efforts of an organization. It includes:
- Security policies and procedures
- Risk management processes
- Compliance management
- Security awareness and training programs
- Security metrics and reporting
- Executive oversight and accountability

## Security Posture

Security posture is an organization's ability to manage its defense of critical assets and data and react to change. A strong security posture means:
- Understanding current security state
- Identifying and addressing vulnerabilities
- Having effective controls in place
- Being prepared to respond to incidents
- Continuously improving security

## Security Ethics

Security ethics are guidelines for making appropriate decisions as a security professional. Ethical considerations are crucial in cybersecurity.

### Key Ethical Principles

- **Confidentiality**: Respecting privacy and protecting sensitive information
- **Integrity**: Being honest and transparent in professional activities
- **Responsibility**: Taking ownership of security decisions and their consequences
- **Respect for Laws**: Understanding and complying with applicable laws and regulations
- **Professional Competence**: Maintaining and improving skills and knowledge
- **Avoiding Conflicts of Interest**: Acting in the best interest of clients and organizations

### Ethical Dilemmas in Cybersecurity

- Balancing security with privacy
- Responsible disclosure of vulnerabilities
- Handling discovered security incidents
- Use of offensive security tools
- Monitoring and surveillance
- Data collection and retention

## Compliance and Regulations

Compliance is the process of adhering to internal standards and external regulations. Organizations must comply with various laws and standards depending on their industry and location.

### Key Regulations and Standards

**HIPAA (Health Insurance Portability and Accountability Act)**: A U.S. federal law established to protect patients' health information. Requires safeguards for Protected Health Information (PHI).

**GDPR (General Data Protection Regulation)**: European Union regulation protecting personal data and privacy.

**PCI DSS (Payment Card Industry Data Security Standard)**: Standards for organizations that handle credit card information.

**SOX (Sarbanes-Oxley Act)**: U.S. law requiring financial reporting controls and security.

**FISMA (Federal Information Security Management Act)**: U.S. law requiring federal agencies to implement information security programs.

### Protected Information Types

**PII (Personally Identifiable Information)**: Any information used to infer an individual's identity. Examples include name, Social Security number, email address, phone number.

**SPII (Sensitive Personally Identifiable Information)**: A specific type of PII that falls under stricter handling guidelines. Examples include financial account numbers, biometric data, medical records.

**PHI (Protected Health Information)**: Information that relates to the past, present, or future physical or mental health or condition of an individual. Protected under HIPAA.

## Privacy Protection

Privacy protection is the act of safeguarding personal information from unauthorized use. It involves:
- Limiting data collection to what is necessary
- Securing data through technical and administrative controls
- Providing transparency about data use
- Giving individuals control over their data
- Complying with privacy regulations

---

## Module 4: Common Tools (SIEM, Network Protocol Analyzers) and Introduction to Linux, SQL, Python

## Security Tools and Technologies

### Network Security

**Network Security**: The practice of keeping an organization's network infrastructure secure from unauthorized access. Includes firewalls, intrusion detection/prevention systems, VPNs, and network segmentation.

### Network Protocol Analyzers (Packet Sniffers)

**Network Protocol Analyzer (Packet Sniffer)**: A tool designed to capture and analyze data traffic within a network.

**How Analysts Use Packet Sniffers**:
- **Inspect network traffic**: Capture and examine packets to understand what's happening on the network
- **Validate suspicious connections**: Verify if connections flagged by other tools are actually malicious
- **Confirm protocols and ports**: Identify what protocols are being used and which ports are active
- **Spot anomalies**: Detect unusual traffic patterns, unexpected protocols, or suspicious data transfers
- **Troubleshooting**: Diagnose network issues and understand application behavior
- **Forensics**: Analyze captured traffic as part of incident investigation

Common tools include Wireshark, tcpdump, and network monitoring solutions.

### Security Monitoring and Detection

**Intrusion Detection System (IDS)**: An application that monitors system activity and alerts on possible intrusions. Detects suspicious activity but doesn't automatically block it.

**Intrusion Prevention System (IPS)**: Similar to IDS but can automatically block detected threats.

### SIEM (Security Information and Event Management)

**SIEM (Security Information and Event Management)**: An application that collects and analyzes log data to monitor critical activities in an organization. Provides centralized security monitoring and correlation of events.

**How Analysts Use SIEM Tools**:
- **Search and filter alerts**: Use query languages to find specific events or patterns across large volumes of log data
- **Correlate events**: Connect related events from different sources to build a complete picture of an incident
- **Build timelines**: Reconstruct the sequence of events during an attack or security incident
- **Create dashboards**: Visualize security metrics and monitor key indicators
- **Tune detection rules**: Adjust alert thresholds and rules to reduce false positives and improve detection
- **Investigate incidents**: Use SIEM as the primary tool for investigating security alerts and incidents
- **Generate reports**: Create reports for compliance, management, and post-incident analysis

SIEM tools are central to an entry-level analyst's daily work, serving as the primary interface for security monitoring.

### Logging

**Log**: A record of events that occur within an organization's systems. Logs are essential for:
- **Security monitoring**: Real-time detection of security events
- **Incident investigation**: Understanding what happened during an attack
- **Compliance**: Meeting regulatory requirements for audit trails
- **Troubleshooting**: Diagnosing system and application issues
- **Auditing**: Verifying that security controls are working as intended

**Analyst Workflow with Logs**:
- Logs feed into SIEM systems where analysts search and analyze them
- Analysts use logs to investigate alerts, build attack timelines, and understand system behavior
- Logs provide the evidence needed for incident response and forensics
- Understanding log formats and sources is critical for effective analysis

### Cloud Security

**Cloud Security**: The process of ensuring that assets stored in the cloud are properly configured and access to those assets is limited to authorized users. Includes:
- Identity and access management
- Data encryption
- Network security
- Compliance with regulations
- Shared responsibility model

### Database Security

**Database**: An organized collection of information or data. Database security involves:
- Access controls
- Encryption
- SQL injection prevention
- Regular backups
- Audit logging

**SQL (Structured Query Language)**: A programming language used to create, interact with, and request information from a database. SQL injection is a common attack vector.

**How Analysts Use SQL**:
- Query security databases and SIEM systems to search for specific events
- Extract and analyze security data from databases
- Generate reports from security logs stored in databases
- Understand SQL injection attacks and how to detect/prevent them

### Linux, SQL, and Python as Analyst Tools

**Linux**: Many security tools and systems run on Linux. Analysts need to:
- Navigate the Linux command line
- Use command-line tools for log analysis, network troubleshooting, and system administration
- Understand Linux file permissions and security models
- Work with Linux-based security tools and SIEM systems

**SQL**: Essential for querying security databases and SIEM systems:
- Write queries to search logs and security events
- Extract data for analysis and reporting
- Understand database structures in security tools
- Detect and understand SQL injection attacks

**Python**: Useful for automation and analysis:
- Automate repetitive security tasks
- Parse and analyze log files
- Interact with security APIs
- Build custom analysis tools
- Script incident response workflows

These foundational skills enable analysts to work effectively with security tools and perform their daily responsibilities.

## Incident Response and Digital Forensics

### Protecting and Preserving Evidence

Protecting and preserving evidence is the process of properly working with fragile and volatile digital evidence. This is critical for:
- Incident investigation
- Legal proceedings
- Understanding attack methods
- Preventing future incidents

### Order of Volatility

Order of volatility is a sequence outlining the order of data that must be preserved from first to last, from most volatile to least volatile:

1. CPU registers and cache
2. Routing tables, ARP cache, process table, kernel statistics
3. Memory (RAM)
4. Temporary file systems
5. Disk
6. Remote logging and monitoring data
7. Physical configuration and network topology
8. Archival media

This order is important for digital forensics to ensure the most volatile (easily lost) evidence is captured first.

## Security Skills and Career Paths

### Technical Skills

Technical skills are skills that require knowledge of specific tools, procedures, and policies. Examples include:
- Network security
- Operating systems (Linux, Windows)
- Programming and scripting
- Security tools and technologies
- Incident response
- Digital forensics

### Transferable Skills

Transferable skills are skills from other areas that can apply to different careers. Examples include:
- Communication
- Problem-solving
- Critical thinking
- Attention to detail
- Collaboration
- Project management

### Common Cybersecurity Roles

- Security Analyst
- Security Engineer
- Incident Responder
- Penetration Tester
- Security Architect
- Security Manager
- Compliance Analyst
- Digital Forensics Investigator

## Key Takeaways

Cybersecurity is a dynamic field that requires:
- Understanding of threats, vulnerabilities, and risks
- Knowledge of security frameworks and controls
- Technical and non-technical skills
- Ethical decision-making
- Continuous learning and adaptation
- Balancing security with business needs
- Defense in depth strategies
- Focus on the CIA triad (Confidentiality, Integrity, Availability)
- Recognition that humans are often the weakest link
- Comprehensive approach covering people, processes, and technology

The goal of cybersecurity is to protect organizations, people, data, and devices by minimizing risk through the implementation of appropriate security controls, following established frameworks, and maintaining a strong security posture.

