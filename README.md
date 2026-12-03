# Hi, I'm Caleb Elebhose

Flutter/Dart developer and MSc Cybersecurity student at the University of Chester. I build mobile apps, tools that find security problems in them, and SIEM detections that catch attacks on a network.

## Projects

**[Flutter Security Analyzer](https://github.com/eCaleb/flutter-security-analyzer)**: an open source Python tool that scans Flutter apps for security issues and maps each finding to OWASP MASVS.

- 26 detection rules across all 8 MASVS categories, each mapped to a CWE
- 110 automated tests, run by GitHub Actions on Python 3.10 to 3.13
- Published on PyPI, and as a GitHub Action that reports to GitHub code scanning in SARIF
- Tested on six open source Flutter apps (about 384,000 lines), with all 618 findings reviewed by hand: false alarms fell by 89% (513 to 55) and valid findings rose from 14 to 27

**[Active Directory Threat Detection](https://github.com/eCaleb/active-directory-threat-detection)**: a home SOC lab that detects password spray and brute-force attacks in a Windows Active Directory domain with the Wazuh SIEM.

- Built an isolated lab with an AD domain controller, a Windows workstation, a Wazuh SIEM and a Kali attacker
- Showed the default rules miss a slow password spray, then wrote custom Wazuh rules (MITRE ATT&CK T1110) that catch it, plus a honey-account trap
- Tuned the rules to drop a false positive on normal mistyped passwords, confirming they fire on the attack but stay quiet on benign activity
- Detection-as-code: the custom rules, attack scripts and setup scripts are all in the repo

**[Bowen Student Portal](https://github.com/eCaleb/bowen-student-portal)**: a Flutter prototype of a university portal with course registration, fees, e-learning and hostel booking, plus an end-to-end login test.

**[Smart Home Controller](https://github.com/eCaleb/smart-home-controller)**: a Flutter app that controls simulated IoT devices in Cisco Packet Tracer, with Firebase sign-in and a Python (Flask) bridge.

**[Exam Scheduling App](https://github.com/eCaleb/exam-scheduling-app)**: a role-based Flutter and Firebase scheduler with separate admin, faculty and student dashboards for managing courses, exams and rooms, plus a calendar view.

## Skills

- **Mobile:** Flutter, Dart, Firebase (Auth, Firestore), Provider, Riverpod, Bloc, GoRouter, REST APIs
- **Security:** SAST, secure code review, OWASP MASVS and Mobile Top 10, threat modelling, detection engineering, Wazuh SIEM, MITRE ATT&CK, Active Directory, MobSF, Burp Suite, Ghidra
- **Tooling:** Python, GitHub Actions, Docker, PyPI, Git
- **Certification:** CompTIA Security+ (SY0-701)

## Contact

- Email: elebhosec@gmail.com
- LinkedIn: [linkedin.com/in/caleb-elebhose](https://www.linkedin.com/in/caleb-elebhose/)
