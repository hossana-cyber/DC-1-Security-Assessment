# DC-1 Security Assessment

## Project Overview

This project documents a security assessment of the DC-1 virtual machine, focusing on network reconnaissance, service enumeration, web application vulnerability analysis, controlled exploitation, and privilege escalation.

The assessment was conducted within an isolated virtual laboratory environment using Kali Linux.

## Target Information

- **Target:** DC-1
- **Target IP:** 192.168.195.137
- **Testing Platform:** Kali Linux
- **Environment:** VMware virtual laboratory

## Assessment Scope

The assessment covers:

- Network reconnaissance and port scanning.
- Service and version enumeration.
- Web application security assessment.
- Drupal vulnerability identification and validation.
- Controlled exploitation.
- Local privilege escalation assessment.
- Security remediation recommendations.

## Tools and Technologies

- Kali Linux
- Nmap
- Metasploit Framework
- Meterpreter
- Linux command-line utilities

## Initial Findings

- OpenSSH 6.0p1 identified on port 22.
- Apache 2.2.22 identified on port 80.
- RPC service identified on port 111.
- Drupal 7 web application discovered.
- PHP 5.4.45 identified.
- Drupalgeddon2 vulnerability (CVE-2018-7600) successfully exploited.
- Initial Meterpreter access obtained as `www-data`.

## Assessment Objectives

- Identify exposed services and potential vulnerabilities.
- Evaluate web application security.
- Validate identified vulnerabilities through controlled testing.
- Assess the security impact of initial system access.
- Investigate privilege escalation opportunities.
- Recommend appropriate security improvements.

## Disclaimer

All activities were performed within an isolated virtual laboratory environment for authorized security assessment and portfolio documentation.


## Assessment Evidence

Screenshots documenting the DC-1 security assessment are available in the [`pictures`](pictures/) directory.

### Network Reconnaissance
- [Host Discovery](pictures/hostdiscovery.png)
- [Nmap Host Discovery](pictures/nmap%20host%20discovery.png)
- [Service Version Detection](pictures/serviceversion.png)

### Web Application Assessment
- [Drupal Webpage](pictures/webpage.png)
- [Application Version Detection](pictures/appversion.png)
- [Drupal Version Information](pictures/drupal%20version.png)

### Privilege Escalation
- [DC-1 Root Access](pictures/dc1%20root%20access.png)
