# Incident Response Lab: Phishing Investigation 
## Analyst** Mr_Kay 

### Overview
 Real phishing Email Investigation** Analyzed a suspicious email targeting a user with a "Microsoft Security Team" alert. The Email claimed to be from Microsoft, requesting immeditae account verification through an embedded link or the user will get suspended.

## Indicators of Compromise (IOCs) 
   **Sender:** info@libreriacies.es
   
   Display Name Spoofing 

   
 **Sender Domain:** libreriacies.es           
 
Suspicious Sender Origin (no DMARC), making it a perfect tool for phishers.


 **Embedded URL:** https[:]//tinyurl[.]com/ypu5kfts
 
 Malicious Redirection

 **IP Address:** 217.18.161.43

 ## Email Address Investigation
 Sender: info@libreriacies.es
 The phishing mail claims to be from Microsoft Security Team. Unfortunately this ia a classical phishing attemtpt.
 ## Domain analysis
 Tools Used: MXToolBox, MX lookup, MXdmarc, SPF Lookup

 ![0](https://github.com/user-attachments/assets/79910ec4-2a0a-4415-bcbd-ab79c96c6544)

 ![0](https://github.com/user-attachments/assets/b1f1dc40-3bed-452f-bbb3-bc776c6b5c8e)

![0](https://github.com/user-attachments/assets/dda29ff6-dfb1-4cb8-94ac-425d72f5ea76)

 ![0](https://github.com/user-attachments/assets/890e4b0c-1aeb-43fd-8715-71ef21543a95)

##  URL Analysis

TinyURL is a shortener, Attackers use this to hide the final destination URL because security filters might already have the "real" site blacklisted. If you just click that TinyURL, you could trigger a malware download, or at the very least, tell the attacker that your email is active and you're "vulnerable. To see where that link goes without visiting it yourself, you use tools that act as a middleman. 

** Action: Conducted safe analysis using CheckURL and VirusTotal to avoid direct interaction with the host.

Virustotal... 5 Vendors flagged as Malicious\phishing

![0](https://github.com/user-attachments/assets/4d265147-915f-41b3-a141-d143ff6be8ec)


 CheckURL.com
 
 
![0](https://github.com/user-attachments/assets/704b0225-7edb-4f1c-bbbf-9d6f74403077)

** Findings: The URL shortener was used to obfuscate a credential harvesting site
** Verdict: Malicious (Phishing)


## Conclusion
**Incident Status:** RESOLVED

**Final Verdict:** PHISHING

**Justification:**
The incident was classified as Phishing due to the mismatch between the claimed sender (Microsoft) and the actual source domain (libreriacies.es). The use of a shortened URL to mask a credential harvesting site, combined with the domain's lack of DMARC authentication, confirms malicious intent.

** End of Report

** Analyst: MR_KAY

TS Academy SOC Practice Task
