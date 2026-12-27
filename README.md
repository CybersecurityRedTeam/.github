<p align="center">
  <img src="banner.svg" alt="Cybersecurity Red Team: think like the attacker, detect like the defender" width="100%">
</p>

<p align="center">
  <a href="https://cybersecurityredteam.com"><img src="https://img.shields.io/badge/Web-cybersecurityredteam.com-ff3b3b?style=for-the-badge&labelColor=0d1117" alt="Website"></a>
  <a href="https://youtube.com/@CybersecurityRedTeam"><img src="https://img.shields.io/badge/YouTube-Watch-ff3b3b?style=for-the-badge&logo=youtube&logoColor=white&labelColor=0d1117" alt="YouTube"></a>
  <a href="https://x.com/CyberSecRedTeam"><img src="https://img.shields.io/badge/X-Follow-ff3b3b?style=for-the-badge&logo=x&logoColor=white&labelColor=0d1117" alt="X"></a>
</p>

## `> ./attack-and-detect`

Every technique has two sides: how it is abused and what it leaves behind.

| Attack | ATT&CK | Detection |
|---|---|---|
| DCSync | T1003.006 | [Sigma rule](https://github.com/CybersecurityRedTeam/ad-detection-samples/blob/main/sigma/dcsync_4662.yml) |
| Kerberoasting | T1558.003 | [Sigma rule](https://github.com/CybersecurityRedTeam/ad-detection-samples/blob/main/sigma/kerberoast_rc4_4769.yml) |
| AS-REP Roasting | T1558.004 | [Sigma rule](https://github.com/CybersecurityRedTeam/ad-detection-samples/blob/main/sigma/asrep_roast_4768.yml) |
| Domain Admins persistence | T1098 | [Sigma rule](https://github.com/CybersecurityRedTeam/ad-detection-samples/blob/main/sigma/domain_admins_member_added_4728.yml) |
| Audit log clearing | T1070.001 | [Sigma rule](https://github.com/CybersecurityRedTeam/ad-detection-samples/blob/main/sigma/security_log_cleared_1102.yml) |

## `> ls ./field-notes`

- [Set up a free Active Directory lab](https://cybersecurityredteam.com/how-to-set-up-a-free-active-directory-lab/)
- [Detecting Kerberoasting with Event ID 4769](https://cybersecurityredteam.com/detecting-kerberoasting-windows-event-id-4769-defense/)
- [Detecting and preventing Pass-the-Hash](https://cybersecurityredteam.com/detecting-and-preventing-pass-the-hash/)

## `> cat ./arsenal`

- [ad-detection-samples](https://github.com/CybersecurityRedTeam/ad-detection-samples): free Sigma rules (experimental, test before production)
- [Active Directory & BloodHound Defense Toolkit](https://norte12.gumroad.com/l/ad-bloodhound-defense-toolkit-2026): full paid toolkit

## `> cat ./rules-of-engagement`

```
[!] Authorized testing only. Use these techniques on systems you own
    or have written permission to assess.
```
