![Shuvo Roy • Blue Team and Digital Forensics](./banner.png)

[LinkedIn](https://www.linkedin.com/in/shuvo-roy-2b1257374/) · [GitHub repositories](https://github.com/shuvoroy-dev?tab=repositories) · [CyberShield X case study](#cybershield-x)

I'm **Shuvo Roy**, a BCA student studying Cyber Security & Forensics at **Parul University**. I'm working toward a SOC analyst role. In my Windows lab, I build tools to answer three questions about an alert. What changed? What evidence do I have? What should I check next?

## CyberShield X

[![View Project](https://img.shields.io/badge/View_Project-CyberShield_X-FF782D?style=for-the-badge&logo=github&logoColor=white)](https://github.com/shuvoroy-dev/CyberShield-X-Showcase)

[![Demo Video](https://img.shields.io/badge/Watch-Demo_Video-DC3545?style=for-the-badge&logo=youtube&logoColor=white)](https://github.com/shuvoroy-dev/CyberShield-X-Showcase/blob/main/console-tour.mp4)

A local security console I built with Python, Flask and SQLite. It brings Windows events, file changes and incident notes into one place.

### Investigating a deleted file

In a lab test, I renamed a file and then deleted it. The alert told me one file was gone. To work out which file it was, I compared the alert time with the change history.

| Step | Evidence |
| --- | --- |
| Detect | The file monitor reported one deletion. |
| Verify | The recorded path was `TestFolder/renamed.txt`. The deletion and alert timestamps matched to the second in UTC. |
| Document | I linked the alert to a case and recorded the investigation in its timeline. |

The matching timestamps helped identify the file. Knowing who authorized the deletion required more context. That distinction is why I keep **severity** and **verdict** separate in the incident workflow.

### How I tested the project

- Installed the packaged source in a fresh virtual environment and tested sign-in, protected pages, report generation and sign-out.
- Simulated a failed database restore on a temporary copy and verified that all three core tables survived the rollback.
- Tested file creation, same-size edits, renames and deletions with temporary files.

## Tools I use

![Python](https://img.shields.io/badge/Python-20252D?style=flat-square&logo=python&logoColor=FFB454)
![Flask](https://img.shields.io/badge/Flask-20252D?style=flat-square&logo=flask&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-20252D?style=flat-square&logo=sqlite&logoColor=60BFFF)
![JavaScript](https://img.shields.io/badge/JavaScript-20252D?style=flat-square&logo=javascript)
![Linux](https://img.shields.io/badge/Linux-20252D?style=flat-square&logo=linux&logoColor=white)

I use **Splunk** to investigate logs, **Wireshark** to inspect traffic and **Wazuh** to practice endpoint monitoring in virtual machines.

**Training** · Cyber Security course, Tutedude · Certificate of completion, 2026

## GitHub activity

[![GitHub followers](https://img.shields.io/github/followers/shuvoroy-dev?label=Followers&style=flat-square&color=ff883d)](https://github.com/shuvoroy-dev?tab=followers)
[![Last profile update](https://img.shields.io/github/last-commit/shuvoroy-dev/shuvoroy-dev?label=Profile%20updated&style=flat-square&color=ff883d)](https://github.com/shuvoroy-dev/shuvoroy-dev/commits)
