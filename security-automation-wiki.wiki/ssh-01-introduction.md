  <img align="right" src="images/logo-robot-200x200.png" alt="Telekom IT DevSecOps Team" height="95" width="95">\
**Telekom IT - DevSecOps Team**  

# Hardening Secure Shell (SSH)

## 1. Introduction

SSH (Secure Shell) is a client/server application inclusive a network protocol that can be used to access systems on terminal level and to transfer data. As SSH is typically used for management access, this service has a high security demand.
This document includes security requirements for SSH server, SFTP server and the SSH protocol. It is recommended to use OpenSSH as this is a well-known solution with a huge developer community.

This documents includes examples for technical implementation and compliance checks for the security requirements of [Telekom Security](https://security.telekom.com/) for Secure Shell (SSH) (SecReq [3.04](https://ccoe-wbench.workbench.telekom.de/gitlab/teamdevsecops/telekom-it-security-automation/security-automation-wiki/blob/master/documents/tsec/3_04_Secure_Shell_SSH_v2.6.pdf)).


The examples in this document are tested for the following SSH software:

- OpenSSH 7.4 and later

Tested on the following Linux versions: 
- Ubuntu 16.04/18.04 (LTS)
- RedHat Enterprise Linux 7.x/8.x
- CentOS 7.x
- Amazon Linux 2
- Suse Linux Enterprise Server 12/15

>**NOTE** Root privileges are needed to perform compliance checks and to implement needed configuration for the security requirements for SSH.

## 2. Content
- [01 Introduction](./ssh-01-introduction)  
- [02 Requirements](./ssh-02-requirements)

## 3. Links

- [OpenSSH](https://www.openssh.com/)
- [OpenSSH Release Notes – Information for rhost support](https://www.openssh.com/releasenotes.html#3.7)
- [OpenSSH Release Notes – Information for SSHv1](https://www.openssh.com/releasenotes.html#7.4)
- [Telekom Security - Security Requirements](https://www.telekom.com/resource/blob/327540/0af4a73d01334926f71d5530a2c2477e/dl-security-requirements-data.zip)
- [PSA Portal (source for security requirement documents)](https://psa-portal.telekom.de) (internal only)

## 4. Configuration Examples

### 4.1 Restart SSH Deamon

SSH daemon must be restarted after the implementation of the configuration!  

Use the following command to restart SSH daemon:
```console
# service [ssh-daemon] restart
```

Values for `[ssh-daemon]`:  
- Debian based Linux distributions: `ssh`  
- RedHat based Linux distributions: `sshd`  
- Suse Linux: `sshd`

### 4.2 Verification of SSH Version

Before configuring SSH the running version must be verified and validated if current version is used! Check version on [openssh.com](https://www.openssh.com/).

Use the following commands the check installed OpenSSH version:

Debian based Linux (e.g. Ubuntu) distributions:
```console
# dpkg -l | awk '/openssh-server/ {print $3}'
```

RedHat based Linux (e.g. CentOS, Amazon Linux) distributions:
```console
# rpm -qa | awk -F- '/openssh-server/ {print $3}'
```

Alternative command (all Linux versions):
```console
# ssh -V
```
Expected output: version of installed OpenSSH software

### 4.3 SSH Public/Private Key

It is recommended to use only RSA (Rivest–Shamir–Adleman) keys with 4096 bit length. The alternative DSA (Digital Signature Algorithm) is not longer recommended as the possible key length is restricted to 1024 bit.

Use the following command to create keypair:
```console
$ ssh-keygen -t rsa -b 4096
```
It is important to set a passphrase during the key generation. Otherwise anybody who gets hand on the private key can misuse it to access your SSH servers!

>**NOTE**  
The private key (`id_rsa.`) file should never be given to somebody else. As the name says: it is private and intended to used only by you!


### 4.4 Add SSH User with Public Key Authentication

1. Generate a user account on server
```console
# useradd -m [user-name]
```

2. Add user to SSH group on server
```console
# usermod -a -G [ssh-group] [user-name]
```

3. Copy public key from client to users home directory on server

The file public key (`id_rsa.pub`) must be copied in the following directory: `/home/[user-name]/.ssh/`. From remote client via SSH:
```console
# ssh-copy-id -i ~/.ssh/id_rsa.pub <user>@<server-address>
```

----
[Home](/home)