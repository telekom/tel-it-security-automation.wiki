  <img align="right" src="images/logo-guideline-200x200.png" alt="Telekom IT DevSecOps Team" height="95" width="95">\
**Telekom IT - DevSecOps Team**  

# Guidelines for Ansible Development

This page describes important guidelines and rules for the development of the Ansible roles used for automated hardening of Linux OS for servers and SSH. This rules are mandatory to get working and consistent Ansible scripts for the different Linux versions. 

Our intention is it to provide Ansible roles that can be used to implement security requirements on virtual machines and also bare metal servers. We as DevSecOps team will use the Ansible roles to prepare hardened images for the CCOE customers to use them with their applications on OTC, AWS and in future Azure.

The security requirements we implement in the Ansible roles are coming from the Telekom Security requirement documents. These security requirements are part of the PSA process. The following documents are relevant:

- [3.65 Linux OS for Servers](./documents/tsec/3_65_Linux_OS_for_Servers_v1.2.pdf)
- [3.04 Secure Shell (SSH)](./documents/tsec/3_04_Secure_Shell_SSH_v2.5.pdf)

Additional information and help how to implement the security requirements on the different Linux distributions can be found in the [CIS Benchmark](./documents/cis) documents.

The following projects for the Ansible roles are available on GitLab:

- [Hardening Linux Server](/https://ccoe-wbench.workbench.telekom.de/gitlab/teamdevsecops/telekom-it-security-automation/hardening-linux-server)
- [Hardening SSH](https://ccoe-wbench.workbench.telekom.de/gitlab/teamdevsecops/telekom-it-security-automation/hardening-ssh)

---
### Before you begin ...

> **IMPORTANT** Never work on the master branch of the repositories!

It is necessary to create a branch for any change on the repositories including Ansible code, CI configuration etc. This can be done with:

```console
$ git branch [branch-name]
```

To switches to the specified branch use:
```console
$ git checkout [branch-name]
```
The above named GitLab projects for Linux and SSH include CI chains that perform automatically the following stages when you push an update of the Ansible role to the repository.

![Automated Hardening](images/gitlab_ci.png "Automated Hardening")

| Stage | Description |
|-------|-----|
| **Build** | Virtual machines with the needed Linux OS versions are automatically deployed to AWS and OTC. |
| **Hardening** | Ansible-playbook will be started to harden all systems with the corresponding role. |
| **Testing** | Automated tests are performed to check if the hardening for the requirements are successful and working. |
| **Check_Mode** | Ansible-playbook is executed in "check-mode" to verify if scripts can be used for compliance checking. | 
| **Destroy** | Test systems on OTC and AWS are destroyed.


### 1 Supported Linux Versions

The Ansible roles (for Linux and SSH) must tested and run on the following Linux distributions and versions:

- Ubuntu 16.04 LTS
- Ubuntu 18.04 LTS
- RedHat Enterprise Linux 7
- RedHat Enterprise Linux 8
- CentOS 7
- Amazon Linux 2
- Suse Linux Enterprise Server 12
- Suse Linux Enterprise Server 15

**Not in scope** are Linux based workstations and containers as they have different demands for security. 

### 2 Naming Conventions

It is important to follow a strict naming convention for the Ansible tasks and variables. This is important to use the log data of Ansible to validate the implemented security status after hardening.

#### 2.1 Task Naming

The following code is an example for requirement 1 for Linux.

```yml
# Req-1: Unused services and protocols must be deactivated.

- name: req-001.1 stop default network services
  systemd:
    name: "{{ item }}"
    state: stopped
    enabled: no
  with_items: "{{ os_network_service }}"
  when: disable_network_services and os_disable_network_services
```
All needed tasks for a requirement are introduced with a comment naming the `req. number` and `req. text`. Both are coming from the corresponding security requirement document from Telekom Security.

```yml
# Req-1: Unused services and protocols must be deactivated.
```
The task itself gets a number (`req-001.1`) and a text that briefly describes the function of the task. 

```yml
- name: req-001.1 stop default network services
   ...
```
In most cases more than one task are necessary for the implementation of a security requirement. Therefor, a numbering schema is needed. The number is build from the req. number of the associated security requirement and a continuous number for any task needed to implement the complete requirement. 

Example:
```yml
# Req-22: Very important requirement

- name: req-022.1 do this
  ...

- name: req-022.2 do that
  ...

- name: req-022.n do something else
  ...
```

#### 2.2 Variable Naming

The naming of the variables is also important. They are used to influence and change the configuration of the tasks in the Ansible role. To understand what the intended use of a variable is it must have a meaningful name.

There are three types of variables:

1. Variables that performs an action. There name is a combination of a verb (what should be done) and the use case.

Example:
```yml
disable_ports: true
```

2. Variables that define services, ports, functions etc. that should be changed. 

Example: 
```yml
network_services:
   - ssh
   - https
```

3. Specific variables for an OS type. This variables are the same as 1. and 2. But they start with `os_`.

Example:
```yml
os_disable_ports: false

os_network_services:
   - rsync
   - rpc
```

For more details about variables and how to use them see chapter [4 Variables](#4-variables).

### 3 Tasks 

The tasks are organized in files following the chapters of the corresponding security requirement documents. You can find the following file structure in the `tasks` folder of the Ansible roles.

**Linux**

```
tasks\__
        |_main.yml
        |_linux(01)basic-hardening.yml
        |_linux(02)logging.yml
        |_linux(03)pluggable-authentication-modules.yml
        |_linux(04)iptables.yml
        |_linux(05)mandatory-access-control.yml
        |_linux(06)compliance-checks.yml
```

**SSH**

```
tasks\__
        |_main.yml
        |_ssh(01)all.yml
```

In the file `main.yml` are common tasks located that are needed for the overall functionality of the Ansible role. The other task files named following the chapters of the corresponding security requirement document include the tasks for the requirements.

The tasks for one security requirement should be developed in a way that they are independent from tasks of other security requirements. This means all tasks from one security requirements can be executed alone without that another security requirements must also been executed. This is necessary as it could happen that for special use cases single security requirements must be disabled.  

### 4 Variables 

The variables are organized in files following the chapters of the corresponding security requirement documents. You can find the following file structure in the folders `default` and `vars` of the Ansible roles.

The file `main.yml` in the folder `default` includes only a minimal set of default variables needed for the role to run. In this files are variables located that must be edited by the user of the Ansible role to specify system dependent configuration data.

```
defaults\__
           |_main.yml
````

**Linux**
```
vars\__
       |_main.yml
       |_vars_linux(01)basic-hardening.yml
       |_vars_linux(02)logging.yml
       |_vars_linux(03)pluggable-authentication-modules.yml
       |_vars_linux(04)iptables.yml
       |_vars_linux(05)mandatory-access-control.yml
       |_vars_linux(06)compliance-checks.yml
       |_vars_os_amazon_2.yml
       |_vars_os_redhat_7.yml
       |_vars_os_redhat_8.yml
       |_vars_os_suse_12.yml
       |_vars_os_suse_15.yml
       |_vars_os_ubuntu-16.yml
       |_vars_os_ubuntu-18.yml
```

**SSH**
```
vars\__
       |_main.yml
       |_vars_ssh(01)ssh-requirements
       |_vars_os_amazon_2.yml
       |_vars_os_redhat_7.yml
       |_vars_os_redhat_8.yml
       |_vars_os_suse_12.yml
       |_vars_os_suse_15.yml
       |_vars_os_ubuntu-16.yml
       |_vars_os_ubuntu-18.yml
```

The file `main.yml` in the folder `vars` is not used in our Ansible roles!

All variables for the security requirements are located in the files named following the chapters of the security requirement documents include the variables for the security requirements. 

The files `var_os_[Linux-version].yml` include specific variables for configuration data that are different between the different Linux distributions and versions supported by the Ansible roles.

Please see the chapter [2.2 Variable Naming](22-variable-naming) for the naming conventions for variables.

#### 4.2 OS Specific Variables

During start of the Ansible playbook an inventory check of the system that should be configured will be done. The OS family (`ansible_os_family`), the distribution (`ansible_distribution`), the major version (`ansible_distribution_major_version`) and the specific version (`ansible_distribution_version`) will be discovered. Based on this data we load the specific `var_os_[Linux-version].yml` file with specific variables for the detected Linux version.

To have a clear and more easy to understand structure we control tasks for specific use cases with variables in these files. It should be avoided to use construct like the following example:

```yml
- name: task onyl relevant for Ubuntu
     ...
  when: ansible_distribution == "Ubuntu" and not ansible_distribution == "RedHat"
```

The much better way is to add a variable that enables or disables the task in the `var_os_[Linux-version].yml` files. Example:

```yml
# variable in var_os_[Linux-version].yml file

os_disable_network_services: true
os_network_services: 
  - "rpcbind"

# task

- name: req-001.1 stop default network services
  systemd:
    name: "{{ item }}"
    state: stopped
    enabled: no
  with_items: "{{ os_network_service }}"
  when: disable_network_services and os_disable_network_services
```
In this example the variable `disable_network_services` is the default variable that enables or disables the task in general. While the variable `os_disable_network_services` enables or disables if this task is relevant for a specific OS. 

### 5 Ansible Check Mode

Ansible is *idempotent*. This means that after 1 run of a playbook to set things to a desired state, further runs of the same playbook should result in 0 changes.  In simplest terms, idempotency means you can be sure of a consistent state of a system.

The tasks in our role must be developed that *idempotence* is always guaranteed! This is a mandatory precondition for a consistent state and also to use the Ansible role in so called "check mode" or "dry run".

When an Ansible playbook is started with `ansible-playbook playbook.yml --check` it only simulates the run and did not change anything on the system. We will use this for compliance checks. This means we are able to check the security status on a system that has been hardened with our Ansible roles by executing the role in check mode again.

### 6 Testing

On important part of CI/CD is automated testing before a newly developed solution is delivered. This guarantees in best case that only error free software will be delivered and deployed to production. In our CI/CD chain on GitLab are two stages for testing:

- `Testing` and
- `Check_Mode`.

During the stage `Check_Mode` the ansible_role will be executed a second time to find out if Ansible "dry-run" is working. But more important is the previous stage `Testing`. During this stage independent functional tests are performed on any test system and for every supported Linux version. The test cases are implemented as shell scripts. They give back the result of the tests and they also generate a Statement of Compliance (SoC) file (format: .csv) usable for PSA process.

>**IMPORTANT** Test cases must be developed by another person than the corresponding Ansible tasks for a security requirement!

To have a proper validation of the Ansible tasks during development and to have independent test cases it is mandatory that test cases are always developed and implemented by another person as the person that has developed the Ansible task!

### File Header

We plan to share the Ansible roles with the world in an official Telekom GitHub repo. This repo comes with an important precondition. For licensing reason must be a header used in any file. The following header must be placed at the beginning of any file:

```
# tel-it-security-automation :- Ansible roles for automated security hardening.  
# Copyright (c) 2019 Markus Schumburg, [...] Deutsche Telekom AG 
# contact: devsecops@telekom.de 
# This file is distributed under the conditions of the Apache-2.0 license. 
# For details see the files LICENSING, LICENSE, and/or COPYING on the toplevel.
```

### 8 Merge Request

Following our [DevSecOps Git Team Guidelines](https://ccoe-wbench.workbench.telekom.de/gitlab/teamdevsecops/devsecops-team-documentation/wikis/git-guidelines) it is mandatory to use merge request to merge a branch into master. This means the developer of branch has to request the merge that this will be done by another person of the team. The person who merges the branch into master hast to validate the following before merging:

- Tasks implemented and proper naming.
- Variables implemented and there naming.
- If tests in shell script are implemented.
- If `.gitlab_ci.yml` file is correct.
- If CI/CD pipeline has been executed without errors.
- Other changes to files.

After these checks the branch can be merged to master. CI/CD pipeline will be executed for master and must be checked for errors. If CI/CD run was successful don't forget to delete the branch from GitLab as it is not longer needed!

----
[Home](/home)