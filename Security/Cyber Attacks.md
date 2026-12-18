<h1 align='center'>Cyber Attacks</h1>

Copyright &copy; 2025, [Pexers](https://github.com/Pexers)

Cyber attacks are deliberate attempts to compromise the confidentiality, integrity or availability of digital assets. They can disrupt operations, steal sensitive data, cause financial loss and damage reputations.

## Common Types of Cyber Attacks

### 1. Malware-based Attacks

- **Ransomware:** Encrypts data and demands payment for decryption.
- **Trojans:** Disguised as legitimate software, but perform malicious actions.
- **Viruses & Worms:** Viruses attach to legitimate files and spread when those files run. Worms spread across networks on their own.
- **Spyware & Keyloggers:** Secretly monitor user activity, such as keystrokes, to steal data like passwords.
- **Rootkits:** Gain root or administrative access and hide their presence.
- **Drive-by Download Attacks:** Malicious code is installed when visiting compromised websites.
- **Cryptojacking:** Unauthorized use of computing resources to mine cryptocurrency.

### 2. Social Engineering Attacks

- **Phishing:** Deceptive emails, messages or websites that trick users into revealing sensitive information.
	- *Spear Phishing:* Targets specific individuals or organizations.
	- *Whaling:* Targets high-profile individuals, such as executives.
	- *Smishing & Vishing:* Phishing through SMS and voice calls.
- **Pretexting:** The attacker makes up a scenario, such as posing as IT support, to gain the victim's trust and get information or access.
- **Baiting:** Lures victims with something appealing, such as a free download or an infected USB drive left in public.
- **Business Email Compromise (BEC):** The attacker impersonates an executive or supplier by email to request payments or sensitive data.

### 3. Network Attacks

- **Man-in-the-Middle (MitM):** Intercepts and possibly alters communication between two parties.
- **Denial of Service (DoS) & Distributed Denial of Service (DDoS):** Overwhelm systems with excessive traffic.
- **DNS Tunneling:** Uses the DNS protocol to exfiltrate data or establish covert channels.
- **DNS Spoofing (Poisoning):** Forges DNS responses or corrupts resolver caches to redirect users to malicious sites (see [DNSSEC](../Networking/Domain%20Name%20System.md#dnssec)).

### 4. Web Application Attacks

- **SQL Injection:** Injects malicious SQL code through user input to read or modify the database.
- **Cross-site Scripting (XSS):** Injects malicious scripts into trusted websites, which then run in other users' browsers.
- **Cross-site Request Forgery (CSRF):** Tricks a logged-in user's browser into sending unwanted requests to a website, such as changing their password.
- **URL Manipulation:** Alters URL parameters to access unauthorized data or perform malicious actions.

### 5. Credential Attacks

- **Password Attacks:** Attempts to obtain or crack passwords (brute force, dictionary, credential stuffing).
- **Session Hijacking:** Steals or manipulates session tokens to impersonate users.

### 6. Insider Threats

- **Insider Threats:** Malicious or negligent actions by people within an organization, such as employees or contractors.

## Prevention and Mitigation

- Keep software and systems updated.
- Use strong, unique passwords and multi-factor authentication.
- Educate users about phishing and social engineering.
- Validate user input and use parameterized queries, anti-CSRF tokens and security headers such as [CSP](./Web%20Security.md#csp).
- Employ firewalls, antivirus, and intrusion detection systems.
- Regularly back up data and test recovery procedures.
- Monitor network traffic and system logs for suspicious activity.

## References

- [OWASP Top Ten](https://owasp.org/www-project-top-ten)
- [CISA Cybersecurity Best Practices](https://www.cisa.gov/topics/cybersecurity-best-practices)
