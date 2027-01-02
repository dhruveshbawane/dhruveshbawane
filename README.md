<img src="assets/banner-night-lab.png" width="100%" alt="Dhruvesh Bawane. Security engineering, detection, automation.">

<p align="center">
  <a href="https://dhruveshbawane.vercel.app"><b>Portfolio</b></a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/dhruvesh-bawane/"><b>LinkedIn</b></a> &nbsp;·&nbsp;
  <a href="mailto:dhruveshbawane@gmail.com"><b>Email</b></a>
</p>

Hi, I'm Dhruvesh. I like understanding how systems work and then building the security around them. In my own labs I set up log pipelines, write and test detections, and automate the repetitive parts with Python.

I'm growing towards security engineering, and I'm increasingly curious about security architecture: how all the pieces fit together, and why.

## What I work on

- **Security engineering:** building defences and checking that they really work
- **Detection engineering:** turning attacker behaviour into tested rules, mapped to MITRE ATT&CK
- **SIEM and log pipelines:** moving events from endpoints and networks to one place where they are useful
- **Automation:** scripts that collect, clean and report security data
- **Endpoint security:** application control, endpoint telemetry and response
- **Vulnerability management:** ranking weaknesses by risk, so the important ones come first
- **Identity and network security:** least-privilege access, firewalls and traffic monitoring
- **Infrastructure and labs:** virtual networks, servers and containers for testing ideas safely

## Featured projects

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/dhruveshbawane/VANTAGE"><img src="assets/vantage.png" alt="VANTAGE dashboard with alerts, severity and validated rules"></a>
      <h3>VANTAGE</h3>
      <p>A self-hosted SIEM lab, designed and tested from log source to alert.</p>
      <ul>
        <li><b>Architecture:</b> Elastic Stack in Docker, with agents on Windows and Linux and a Suricata network sensor</li>
        <li><b>Log pipeline:</b> encrypted transport, and private values replaced before events are stored</li>
        <li><b>Detection:</b> 36 rules, all mapped to MITRE ATT&amp;CK</li>
        <li><b>Validation:</b> a rule passes only when a real event on a lab machine raises its alert</li>
      </ul>
      <p><b>36 of 36</b> rules passed · <b>24</b> live test scenarios · <b>6</b> investigations</p>
      <p><a href="https://github.com/dhruveshbawane/VANTAGE/blob/main/docs/architecture.md">Design decisions</a> · <a href="https://dhruveshbawane.github.io/VANTAGE/dashboard/">Dashboard</a> · <a href="https://github.com/dhruveshbawane/VANTAGE">Code</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/dhruveshbawane/Overwatch"><img src="assets/overwatch.png" alt="Overwatch dashboard with severity totals and top priority findings"></a>
      <h3>Overwatch</h3>
      <p>A Python pipeline that turns raw vulnerability scans into a ranked list of what to fix first.</p>
      <ul>
        <li><b>Collection:</b> downloads scans through the Nessus REST API</li>
        <li><b>Processing:</b> brings severity, CVSS, EPSS and CVE data into one clean format per system</li>
        <li><b>Prioritisation:</b> severity × asset criticality, with known exploited flaws marked</li>
        <li><b>Reporting:</b> CSV and an interactive dashboard, checked for private values before publishing</li>
      </ul>
      <p><b>361</b> findings · <b>3</b> lab systems · <b>32</b> automated tests</p>
      <p><a href="https://github.com/dhruveshbawane/Overwatch#how-it-works">How it works</a> · <a href="https://dhruveshbawane.github.io/Overwatch/">Dashboard</a> · <a href="https://github.com/dhruveshbawane/Overwatch">Code</a></p>
    </td>
  </tr>
</table>

<sub>Personal lab projects. The dashboards show recorded lab data, not live monitoring. VANTAGE also includes 7 Sigma rules, which were compared with stored events only.</sub>

## Technical toolkit

| Capability | Technologies |
|:--|:--|
| **Programming and automation** | Python, PowerShell, Bash, REST APIs, Pytest, Git, GitHub Actions |
| **SIEM and detection engineering** | Elasticsearch, Logstash, Kibana, KQL, EQL, Sigma, YARA, Suricata, MITRE ATT&CK |
| **Endpoint and application security** | Elastic Agent, Sysmon, Microsoft Defender XDR, SentinelOne, application allowlisting |
| **Vulnerability management** | Tenable Nessus, CVSS, EPSS, CISA KEV |
| **Networking and infrastructure** | Docker, VMware, Windows Server, Linux, Microsoft Azure, Cisco Meraki, Palo Alto Panorama |
| **Identity and access management** | Active Directory, Group Policy, MFA, least-privilege access |

<sub>From hands-on work, my own labs and study.</sub>

## Education and certifications

**Bachelor of Technology in Computer Science and Engineering**, Parul University, India (2021–2025)

| Certification | Issuer | |
|:--|:--|:--|
| CompTIA Network+ CE | CompTIA | [Verify](https://cp.certmetrics.com/comptia/en/public/verify/credential/9497ea3a65b34a5187be8d73e2a9adf6) |
| CompTIA Tech+ | CompTIA | [Verify](https://cp.certmetrics.com/comptia/en/public/verify/credential/c77ead1261fc440699c728e4abd38a8d) |
| Azure Fundamentals (AZ-900) | Microsoft | [View](https://learn.microsoft.com/api/credentials/share/en-us/dhruvesh-bawane/8F088C60CC8668CA?sharingId=A43EA0E61CB029F4) |
| Security, Compliance, and Identity Fundamentals (SC-900) | Microsoft | [View](https://learn.microsoft.com/api/credentials/share/en-us/dhruvesh-bawane/2999F716E6C0301?sharingId=A43EA0E61CB029F4) |
| ITIL 4 Foundation | PeopleCert | [View](https://drive.google.com/file/d/140ZnLeEmTtGnOT9jQHVGJd0_EBdStYfh/view?usp=drive_link) |
| CS50's Introduction to Programming with Python | CS50, Harvard University | [View](https://cs50.harvard.edu/certificates/0f299962-ed39-4806-b1e3-76fad77dbd61) |

## Outside the terminal

Guitar, chess and reading about new security research.

## Contact

Happy to talk about security engineering, labs or research: [email](mailto:dhruveshbawane@gmail.com), [LinkedIn](https://www.linkedin.com/in/dhruvesh-bawane/), [portfolio](https://dhruveshbawane.vercel.app) or [GitHub](https://github.com/dhruveshbawane).
