  <img align="right" src="images/logo-robot-200x200.png" alt="Telekom IT DevSecOps Team" height="95" width="95">\
**Telekom IT - DevSecOps Team**  

# Hardening Linux OS for Servers

## 1. Introduction
Linux is a popular operating system for server systems. It is used from single
bare metal servers to high scaling cloud environments.

This wiki includes examples for technical implementation and compliance
checks for the security requirements of [Telekom Security](https://security.telekom.com/) for Linux OS for servers (SecReq [3.65](https://ccoe-wbench.workbench.telekom.de/gitlab/teamdevsecops/telekom-it-security-automation/security-automation-wiki/blob/master/documents/tsec/3_65_Linux_OS_for_Servers_v1.3.pdf)).

The examples in this document are tested for the following Linux distributions:

* Ubuntu LTS 16.04
* Ubuntu LTS 18.04
* RedHat Enterprise Linux 7.x (RHEL)
* RedHat Enterprise Linux 8.x (RHEL)
* Amazon Linux AMI (v2)
* CentOS 7.x (CentOS)
* Suse Linux Enterprise Server 12 (SLES)
* Suse Linux Enterprise Server 15 (SLES)

RHEL, CentOS and Amazon Linux are summarized in the following documents as 'RedHat'.

> **NOTE**  
Root privileges are needed to perform compliance checks and to implement needed
configuration for the security requirements on a Linux system.

### 1.1 Scope
In scope of are server systems with Linux OS. This includes the following types of servers:

* bare metal servers
* virtualized servers (VMs)
* virtualization hosts

### 1.2 Not in Scope
It is not intended to be used for workstations with Linux OS and
container images based on Linux. Because of different use cases, associated
threats and needed software, workstations need another set of requirements.
Container images have to be treated differently as they normally do not include
a full Linux OS.

## 2. Content
- [01 Introduction](./linux-01-introduction)  
- [02 Basic Hardening](./linux-02-basic-hardening)  
- [03 Logging](./linux-03-logging)  
- [04 Pluggable Authentication Modules](./linux-04-pam)  
- [05 IPTables](./linux-05-iptables)  
- [06 Mandatory Access Control](./linux-06-mac)  
- [07 Compliance Checks](./linux-07-compliance-checks)

## 3. Links

- [Ubuntu](https://ubuntu.com/)
- [RedHat](https://www.redhat.com/)
- [CentOS](https://www.centos.org/)
- [Suse](https://www.suse.com)
- [Amazon Linux](https://aws.amazon.com/amazon-linux-ami/)
- [Telekom Security - Security Requirements](https://www.telekom.com/resource/blob/327540/0af4a73d01334926f71d5530a2c2477e/dl-security-requirements-data.zip)
- [PSA Portal (source for security requirement documents)](https://psa-portal.telekom.de) (internal only)

----
[Home](/home)