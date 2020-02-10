 <img align="right" src="images/logo-robot-200x200.png" alt="Telekom IT DevSecOps Team" height="95" width="95">\
**Telekom IT - DevSecOps Team**  

# Wiki for Security Automation


[Deutsche Telekom IT GmbH](https://www.telekom.com) - DevSecOps Team ([devsecops@telekom.de](devsecops@telekom.de))

-------------------------------------------------------------------------------

## Introduction

Our intention of the Security Automation project is to provide an automated solution to implement security hardening for operating systems and applications. This is needed to reach an adequate security level and to be compliant to the security requirements from Telekom Security. The solution helps to prepare systems that can easily pass the technical part of the [Privacy & Assessment Process](https://www.telekom.com/en/corporate-responsibility/data-protection-data-security/security/details/privacy-and-security-assessment-process-358312) (PSA) of Telekom Security and Group Privacy.

We develop the scripts in a way, that they can be used to automatically harden operating systems and applications and also to perform compliance checks.  

![Automated Hardening](images/hardening-pipeline.png "Automated Hardening")

## Technical Documentation

Technical information how to check and implement the Telekom Security requirements can be found on the following pages:

### Linux Server Hardening  
[01 Introduction](./linux-01-introduction)  
[02 Basic Hardening](./linux-02-basic-hardening)  
[03 Logging](./linux-03-logging)  
[04 Pluggable Authentication Modules](./linux-04-pam)  
[05 IPTables](./linux-05-iptables)  
[06 Mandatory Access Control](./linux-06-mac)  
[07 Compliance Checks](./linux-07-compliance-checks)

### SSH Hardening  
[01 Introduction](./ssh-01-introduction)  
[02 Requirements](./ssh-02-requirements)

## Documents

The following documents are used for scripts and solutions used for security automation:

**Telekom Security - Security Requirements**
- 3.65 Linux OS for Servers
- 3.04 Secure Shell (SSH)

Source: [Telekom Security - Requirements](https://www.telekom.com/resource/blob/327540/0af4a73d01334926f71d5530a2c2477e/dl-security-requirements-data.zip) (ZIP file)

**Center of Internet Security - Benchmarks**
- CIS - Amazon Linux 2
- CIS - CentOS Linux 7
- CIS - RedHat Enterprise Linux 7
- CIS - Suse Linux Enterprise 7
- CIS - Ubuntu 16.04 LTS
- CIS - Ubuntu 18.04 LTS

Source: [CIS Benchmarks](https://learn.cisecurity.org/benchmarks)