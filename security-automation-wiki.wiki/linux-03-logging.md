## 3. Logging

#### Req 28: Logging must be enabled in bootloader configuration.

It is important to configure logging during system boot in grub.cfg to ensure the logging of security events before auditd daemon is started.

*Motivation:* Logging security-relevant events is a basic requirement for detecting ongoing attacks as well as at-tacks that have already occurred. This is the only way in which suitable measures can be taken to maintain or restore system security. Logging data could be used as evidence to take legal steps against attackers.

<details>
<summary>Compliance Check (all Linux versions)</summary>
<p>

Use the following command to check grub configuration in file `/etc/default/grub`:
```console
# grep -i "GRUB_CMDLINE_LINUX=" /etc/default/grub
```
Expected output: `GRUB_CMDLINE_LINUX="audit=1"`

</details>
<p>
<details>
<summary>Implementation (all Linux versions)</summary>
<p>

Add the following line to the file `/etc/default/grub`
```console
GRUB_CMDLINE_LINUX="audit=1"
```

Grub must be reloaded after configuration has changed with the following command:

Ubuntu Linux:
```console
# update-grub
```

RedHat & Suse Linux:
```console
# grub2-mkconfig -o /boot/grub2/grub.cfg
```
</details>

---

#### Req 29: Log rotation for logfiles must be configured.

Log rotation for logfiles must be enabled. Files must be rotated based on file size and max lifetime of file.

*Motivation:* An attacker can trigger log events to fill up the disk space of the server. This could lead to a denial of service of the server.

<details>
<summary>Compliance Check (all Linux versions)</summary>
<p>

Check the file `/etc/logrotate.conf` for correct parameters for default configuration with following commands:

Value in which interval log files should be rotated.
```console
# grep -i <logrotate-time> /etc/logrotate.conf
```
Possible outputs: `daily`, `weekly`, `monthly`  (recommended `weekly`)

Value how many times should be rotated before oldest file will be deleted.
```console
# grep -i "^rotate" /etc/logrotate.conf
```
Recommended value: `4`

Additionally must be checked if the execution of logrotate will be done on a daily basis. Check folder `/etc/cron.daily` with the following command:
```console
# ls -la logrotate
```
Expected output (beside existents of file check privileges, user and group):
`-rwxr-xr-x 1 root root 372 Jan 22  2014 logrotate`

>**NOTE**  
Additional specific configurations can be found in files located in directory
`logrotate.d/`.

</details>
<p>
<details>
<summary>Implementation (all Linux versions)</summary>
<p>

The following entries must be added to file `/etc/logrotate.conf`:
```console
weekly
rotate 4
```

Additionally specific configurations can be changed in file `/etc/logrotate.conf`
and files in folder `logrotate.d/` if needed (`<time>` = `daily`, `weekly`, `monthly`; `<rotate_value>`).

Example:
```console
/var/log/wtmp {
    missingok
    <time>
    create 0660 root utmp
    maxsize 10
    rotate <rotate_value>
}
```
</details>

---

#### Req 30: System time must be synchronized against a reference time source.

A service like NTP (client programs: ntp, crony) must be used for time synchronization. Example for Deutsche Telekom AG NTP server pools are:

- ntp-pool-info_ntpp10.telekom.de
- ntp-pool-info_ntpp21.telekom.de

*Motivation:* Time synchronization must be done on a server to support time sensitive security mechanisms like the usage of certificates or solutions like Kerberos. A precise time is also mandatory to ensures consistent time records for logging events.

<details>
<summary>Compliance Check (all Linux versions)</summary>
<p>

Check with the following command if time synchronization is enabled:
```console
# timedatectl
```
Expected output (example): Command shows if time is synchronization (`NTP synchronized: yes`) and timezone (`Europe/Berlin`).

```console
Local time: Mon 2019-02-04 15:50:50 CET
  Universal time: Mon 2019-02-04 14:50:50 UTC
        RTC time: Mon 2019-02-04 14:50:49
        Timezone: Europe/Berlin (CET, +0100)
     NTP enabled: yes
NTP synchronized: yes
 RTC in local TZ: no
      DST active: no
```

**Chrony**

Use the following command to check the status of `chronyd`:
```console
# systemctl status chronyd -l
```
Expected output: `active` if chrony is running properly.

Use the following command to check chrony sources:
```console
# chronyc sources
```
Expected output (example):
```console
MS Name/IP address         Stratum Poll Reach LastRx Last sample
############################################################################===
^* ntp1.sul.t-online.de          2   6    37    41   +133us[ +320us] +/-   50ms
```

**timesyncd (Ubuntu LTS 16.04/18.04)**

Ubuntu 16.04 and 18.04 uses `timesyncd` as default time synchronization. It works
in the in lightweight way to synchronize system time.

To check the status of time synchronization use:
```console
# systemctl status systemd-timesyncd.service
```
Expected output (example) - check for following line in output:
`Status: "Synchronized to time server 194.25.134.196:123 (ntp1.t-online.de)."`

</details>
<p>
<details>
<summary>Implementation (all Linux versions)</summary>
<p>

You can use the following NTP servers and pools:  
- NTP pool of DTAG: [NTP Pool Infosystem](https://yam.telekom.de/groups/ntp-pool-infosystem)
- Timeserver on AWS: `169.254.169.123` (always reachable! No security group rule needed)
- Timeserver on OTC: `ntp01.otc-service.com` (IP: `100.125.4.28`); `ntp02.otc-service.com` (IP: `100.125.4.29`) (reachable by all VMs without an external IP)

**Chrony**

>**NOTE**  
Chrony should be preferred. Other than NTP in default configuration chrony acts only as a client for time synchronization.

Add NTP servers to use in file `/etc/crony.conf` with following variable:
```console
server <ntp_server_1>
server <ntp_server_n>
```

Additionally, configure that NTP will be executed with user `chrony` in file
`/etc/sysconfig/chronyd`:
```console
OPTIONS="-u chrony"
```

**NTP**

Add NTP servers to use in file `/etc/ntp.conf` with following variable:
```console
server <ntp_server_1>
server <ntp_server_n>
```

Additionally, configure that NTP will be executed with user `ntp` in file
`/etc/init.d/ntp`:
```console
RUNASUSER=ntp
```

**timesyncd (Ubuntu 16.04/18.04)**

Ubuntu 16.04 and 18.04 uses `timesyncd` as default time synchronization.

To configure own NTP servers edit file `/etc/systemd/timesyncd.conf` with following entry (example):
```console
[Time]
NTP=<ntp_server_1> <ntp_server_2> ... <ntp_server_n>
```

Optional the following entry can be added to define a fallback NTP server:
```console
FallbackNTP=<ntp_server_fallback>
```

</details>

---

### 3.1 Auditd

The auditd subsystem is an access monitoring and accounting for Linux. It can be used to define granular log events to be monitored under Linux OS. From security point of view log events can be used to detect malicious activities and to analyze possible breaches.

#### Req 31: Auditd service must be used to log security relevant events.

On Linux server, the auditd daemon must be installed and configured to log security events. Every security event must be logged with a precise timestamp and a unique system reference.

*Motivation:* Logging security-relevant events is a basic requirement for detecting ongoing attacks as well as at-tacks that have already occurred. This is the only way in which suitable measures can be taken to maintain or restore system security. Logging data could be used as evidence to take legal steps against attackers.

<details>
<summary>Compliance Check (Ubuntu LTS 16.04/18.04)</summary>
<p>

Use the following commands to search for an installed software:
```console
# dpkg -l | grep auditd
```
Alternative use: `# apt list --installed | grep auditd`

</details>
<p>
<details>
<summary>Compliance Check (RedHat 7/8, CentOS 7/8, Amazon Linux 2, Suse 12/15)</summary>
<p>

Use the following commands to search for an installed software:
```console
# rpm -qa | grep audit
```

</details>
<p>
<details>
<summary>Implementation (Ubuntu LTS 16.04/18.04)</summary>
<p>

Use the following command to uninstall a software package:
```console
# apt install auditd
```

</details>
<p>
<details>
<summary>Implementation (RedHat 7/8, CentOS 7/8, Amazon Linux 2)</summary>
<p>

Use the following command to uninstall a software package:
```console
# yum install audit
```

</details>
<p>
<details>
<summary>Implementation (Suse 12/15)</summary>
<p>

Use the following command to uninstall a software package:
```console
# zypper install audit
```

</details>
<p>
<details>
<summary>Implementation (all Linux versions)</summary>
<p>

Additionally, logrotate must be enabled in the file `/etc/audit/auditd.conf` with
following configuration:
```console
max_log_file = <max_file_size>
num_logs = <number_of_logs>
max_log_file_action = ROTATE
```
Value `<max_file_size>` is max size in MB. `<number_of_logs>` specifies the number of log files to keep.  

</details>

---

#### Req 32: System events must be logged.

On Linux servers, the following System events must be logged:

| Event Type | Description        | Category |
|------------|--------------------|----------|
| System Startup Shutdown | All restarts or shutdowns of the OS must be logged.<p> | Mandatory |
| (Un)Installation of software<p> | After the commissioning of the server, every uninstallation and installation of software must be logged. | Mandatory |
|Change of system time | Modification of the local system time and change of ntp settings must be logged. | Mandatory |
| Connection of external device (storage) | The connection of external devices like USB-Flash drives, which can mount on the running server, must be logged. |Mandatory |
| Privileged commands execution | The use of privileged commands with SUID/SGID must be logged.<p> | Mandatory |
| Loading/unloading of kernel modules |The loading and unloading of kernel module must be logged. | Mandatory |
| Change of scheduled jobs | Jobs which are executed periodically, must be monitored, if they are changed or deleted. | Optional |

*Motivation:* It is unusual to make system changes when the OS is put into operation. An attacker who has access to the server could change the system for its malicious purpose. The logging of the system events is necessary to detect and backtrack these attacks.

<details>
<summary>Compliance Check (all Linux versions)</summary>
<p>

Check Auditd configuration for system shutdown:
```console
# auditctl -l | grep -E "$(echo "a always,exit -F arch=b64 -S execve -F path=/sbin/reboot" | sed 's/ -/ \\-/g')" 
# auditctl -l | grep -E "$(echo "a always,exit -F arch=b64 -S execve -F path=/sbin/poweroff" | sed 's/ -/ \\-/g')"
# auditctl -l | grep -E "$(echo "a always,exit -F arch=b64 -S execve -F path=/sbin/shutdow" | sed 's/ -/ \\-/g')"
```

Check Auditd configuration for system time changes:
```console
# auditctl -l | grep -E "$(echo "a always,exit -F arch=b64 -S adjtimex -S settimeofday -k time-change" | sed 's/ -/ \\-/g')"
# auditctl -l | grep -E "$(echo "a always,exit -F arch=b64 -S clock_settime -k time-change" | sed 's/ -/ \\-/g')"
# auditctl -l | grep -E "$(echo "w /etc/localtime -p wa -k time-change" | sed 's/ -/ \\-/g')"
```
  
Check Auditd configuration external device (storage) are connected:
```console
# auditctl -l | grep -E "$(echo "a always,exit -F arch=b64 -S mount -F auid>=1000 -F auid!=4294967295 -k mounts" | sed 's/ -/ \\-/g')"
# auditctl -l | grep -E "$(echo "a always,exit \-F arch=b64 -S mount -F auid>=500 -F auid!=4294967295 \-k export" | sed 's/ -/ \\-/g')"
```
  
Check Auditd configuration for loading/unloading of kernel modules:
```console
# auditctl -l | grep -E "$(echo "w /sbin/insmod -p x -k modules" | sed 's/ -/ \\-/g')"
# auditctl -l | grep -E "$(echo "w /sbin/rmmod -p x -k modules" | sed 's/ -/ \\-/g')"
# auditctl -l | grep -E "$(echo "w /sbin/modprobe -p x -k modules" | sed 's/ -/ \\-/g')"
# auditctl -l | grep -E "$(echo "a always,exit -F arch=b64 -S  | sed 's/ -/ \\-/g')"init_module \-S delete_module \-k modules"
```

Check Auditd configuration for changes of scheduled jobs:
```console  
# auditctl -l | grep -E "$(echo "w /etc/at.allow" | sed 's/ -/ \\-/g')"
# auditctl -l | grep -E "$(echo "w /etc/at.deny" | sed 's/ -/ \\-/g')"
# auditctl -l | grep -E "$(echo "w /var/spool/at/" | sed 's/ -/ \\-/g')"
# auditctl -l | grep -E "$(echo "w /etc/crontab" | sed 's/ -/ \\-/g')"
# auditctl -l | grep -E "$(echo "w /etc/anacrontab" | sed 's/ -/ \\-/g')"
# auditctl -l | grep -E "$(echo "w /etc/cron.allow" | sed 's/ -/ \\-/g')"
# auditctl -l | grep -E "$(echo "w /etc/cron.deny" | sed 's/ -/ \\-/g')"
# auditctl -l | grep -E "$(echo "w /etc/cron.d/" | sed 's/ -/ \\-/g')"
# auditctl -l | grep -E "$(echo "w /etc/cron.hourly/" | sed 's/ -/ \\-/g')"
# auditctl -l | grep -E "$(echo "w /etc/cron.daily" | sed 's/ -/ \\-/g')"
# auditctl -l | grep -E "$(echo "w /etc/cron.weekly/" | sed 's/ -/ \\-/g')"
# auditctl -l | grep -E "$(echo "w /etc/cron.monthly/" | sed 's/ -/ \\-/g')"
```

>**NOTE**  
If no output is given the checks have failed and event will not be logged!

</details>
<p>
<details>
<summary>Compliance Check (Ubuntu LTS 16.04/18.04)</summary>
<p>

Check Auditd configuration if software is installation or uninstalled:
```console
# auditctl -l | grep -E "$(echo "w /usr/bin/dpkg -p x -k software_mgmt" | sed 's/ -/ \\-/g')"
# auditctl -l | grep -E "$(echo "w /usr/bin/apt-add-repository -p x -k software_mgmt" | sed 's/ -/ \\-/g')"
# auditctl -l | grep -E "$(echo "w /usr/bin/apt-get -p x -k software_mgmt" | sed 's/ -/ \\-/g')"
# auditctl -l | grep -E "$(echo "w /usr/bin/aptitude -p x -k software_mgmt" | sed 's/ -/ \\-/g')"
```

>**NOTE**  
If no output is given the checks have failed and event will not be logged!

</details>
<p>
<details>
<summary>Compliance Check (RedHat 7/8, CentOS 7/8, Amazon Linux 2)</summary>
<p>

Check Auditd configuration if software is installation or uninstalled:
```console
# auditctl -l | grep -E "$(echo "w /usr/bin/rpm -p x -k software_mgmt" | sed 's/ -/ \\-/g')"
# auditctl -l | grep -E "$(echo "w /usr/bin/yum -p x -k software_mgmt" | sed 's/ -/ \\-/g')"
```

>**NOTE**  
If no output is given the checks have failed and event will not be logged!

</details>
<p>
<details>
<summary>Compliance Check (Suse 12/15)</summary>
<p>

Check Auditd configuration if software is installation or uninstalled:
```console
# auditctl -l | grep -E "$(echo "w /usr/bin/rpm -p x -k software_mgmt" | sed 's/ -/ \\-/g')"
# auditctl -l | grep -E "$(echo "w /usr/bin/zypper -p x -k software_mgmt" | sed 's/ -/ \\-/g')"
```

>**NOTE**  
If no output is given the checks have failed and event will not be logged!
</details>
<p>
<details>
<summary>Implementation (all Linux versions)</summary>
<p>

Add the following lines to the file `/etc/audit/audit.rules` (Ubuntu) or `/etc/audit/rules.d/audit.rules` (RedHat, CentOS, Amazon Linux Suse):
```console
-a always,exit -F arch=b64 -S execve -F path=/sbin/reboot -k reboot
-a always,exit -F arch=b64 -S execve -F path=/sbin/poweroff -k reboot
-a always,exit -F arch=b64 -S execve -F path=/sbin/shutdow -k reboot
-a always,exit -F arch=b64 -S adjtimex -S settimeofday -k time-change
-a always,exit -F arch=b64 -S clock_settime -k time-change
-w /etc/localtime -p wa -k time-change
-a always,exit -F arch=b64 -S mount -F auid>=1000 -F auid!=4294967295 -k mounts
-a always,exit -F arch=b64 -S mount -F auid>=500 -F auid!=4294967295 -k export
-w /sbin/insmod -p x -k modules
-w /sbin/rmmod -p x -k modules
-w /sbin/modprobe -p x -k modules
-a always,exit -F arch=b64 -S init_module -S delete_module -k modules
-w /etc/at.allow
-w /etc/at.deny
-w /var/spool/at/
-w /etc/crontab
-w /etc/anacrontab
-w /etc/cron.allow
-w /etc/cron.deny
-w /etc/cron.d/
-w /etc/cron.hourly/
-w /etc/cron.daily
-w /etc/cron.weekly/
-w /etc/cron.monthly/
```

Restart auditd daemon: 
```console
# service auditd restart
```

</details>
<p>
<details>
<summary>Implementation(Ubuntu LTS 16.04/18.04)</summary>
<p>

Add the following lines to the file `/etc/audit/audit.rules`:
```console
-w /usr/bin/dpkg -p x -k software_mgmt
-w /usr/bin/apt-add-repository -p x -k software_mgmt
-w /usr/bin/apt-get -p x -k software_mgmt
-w /usr/bin/aptitude -p x -k software_mgmt
```

Restart auditd daemon: 
```console
# service auditd restart
```

</details>
<p>
<details>
<summary>Implementation (RedHat 7/8, CentOS 7/8, Amazon Linux 2)</summary>
<p>

Add the following lines to the file `/etc/audit/rules.d/audit.rules`:
```console
-w /usr/bin/rpm -p x -k software_mgmt
-w /usr/bin/yum -p x -k software_mgmt
```

Restart auditd daemon: 
```console
# service auditd restart
```

</details>
<p>
<details>
<summary>Implementation (Suse 12/15)</summary>
<p>

Add the following lines to the file `/etc/audit/rules.d/audit.rules`:
```console
-w /usr/bin/rpm -p x -k software_mgmt
-w /usr/bin/zypper -p x -k software_mgmt
```

Restart auditd daemon: 
```console
# service auditd restart
```

</details>

---

#### Req 33: Access and Authentication events must be logged.

On Linux servers, the following Access and Authentication events must be logged:

| Event Type | Description        | Category |
|------------|--------------------|----------|
| Logon and Logoff | The Logon and Logoff of a User via external or local access must be logged. |Mandatory |
| Password Change | User Password changes or resets must be logged. | Mandatory |
| Account Expiration | It must be logged when an account expires. | Mandatory |
| Account Lockout / Reactivation | It must be logged, if an account will be locked or reactivated. | Mandatory |
| Escalation of privileges | It must be logged, if a user with administrator equivalent rights logs on. | Mandatory |


*Motivation:* The logging of authentication and access events can be useful to backtrack who has access to a certain time. With these logs it is for example possible to detect a captured account which is used by an attacker.

<details>
<summary>Compliance Check (all Linux versions)</summary>
<p>

Check Auditd configuration for logon and logoff activities:
```console
# auditctl -l | grep -E "$(echo "w /var/log/lastlog -p wa -k logins" | sed 's/ -/ \\-/g')"
```

Check Auditd configuration for password changes:
```console
# auditctl -l | grep -E "$(echo "w /etc/shadow -p wa -k identity" | sed 's/ -/ \\-/g')"
# auditctl -l | grep -E "$(echo "w /etc/gshadow -p wa -k identity" | sed 's/ -/ \\-/g')"
# auditctl -l | grep -E "$(echo "w /etc/security/opasswd -p wa -k identity" | sed 's/ -/ \\-/g')"
```

Check Auditd configuration for escalation of privileges:
```console
# auditctl -l | grep -E "$(echo "w /etc/sudoers -p wa -k scope" | sed 's/ -/ \\-/g')"
# auditctl -l | grep -E "$(echo "w /etc/sudoers.d -p wa -k scope" | sed 's/ -/ \\-/g')"
# auditctl -l | grep -E "$(echo "w /var/log/sudo.log -p wa -k actions" | sed 's/ -/ \\-/g')"
```

Check Auditd configuration for modification of discretionary access control permissions:
```console
# auditctl -l | grep -E "$(echo "a always,exit -F arch=b64 -S chmod -S fchmod -S fchmodat -F auid>=1000 -F auid!=4294967295 -k perm_mod" | sed 's/ -/ \\-/g')"
# auditctl -l | grep -E "$(echo "a always,exit -F arch=b64 -S chown -S fchown -S fchownat -S lchown # auditctl -l | grep -E "$(echo "F auid>=1000 -F auid!=4294967295 -k perm_mod" | sed 's/ -/ \\-/g')"
# auditctl -l | grep -E "$(echo "a always,exit -F arch=b64 -S setxattr -S lsetxattr -S fsetxattr -S removexattr -S lremovexattr -S fremovexattr -F auid>=1000 -F "auid!=4294967295 -k perm_mod" | sed 's/ -/ \\-/g')"
```

Check Auditd configuration for logging for priviledged commands:

First: search priviledged commands
```console
# df --local -P | awk {'if (NR!=1) print $6'} | xargs -I '{}' find '{}' -xdev -type f \( -perm -4000 -o -perm -2000 \) -print 2>/dev/null
```

Second: Check Auditd configuration for any priviledged command
```console
# auditctl -l | grep -E "$(echo "a always,exit -F path=<priv command> -F perm=x -F auid>=1000 -F auid!=4294967295 -k privileged" | sed 's/ -/ \\-/g')"
```

>**NOTE**  
If no output is given the checks have failed and event will not be logged!

</details>
<p>
<details>
<summary>Compliance Check (Ubuntu LTS 16.04/18.04)</summary>
<p>

Check Auditd configuration for logon and logoff events:
```console
# auditctl -l | grep -E "$(echo "w /var/log/faillog -p wa -k logins" | sed 's/ -/ \\-/g')"
# auditctl -l | grep -E "$(echo "w /var/log/tallylog -p wa -k logins" | sed 's/ -/ \\-/g')"
```

Check Auditd configuration for AppArmor events:
```console
# auditctl -l | grep -E "$(echo "w /etc/apparmor/ -p wa -k MAC-policy" | sed 's/ -/ \\-/g')"
# auditctl -l | grep -E "$(echo "w /etc/apparmor.d/ -p wa -k MAC-policy" | sed 's/ -/ \\-/g')"
```

>**NOTE**  
If no output is given the checks have failed and event will not be logged!

</details>
<p>
<details>
<summary>Compliance Check (RedHat 7/8, CentOS 7/8, Amazon Linux 2)</summary>
<p>

Check Auditd configuration for logon and logoff events:
```console
# auditctl -l | grep -E "$(echo "w /var/run/faillock/ -p wa -k logins" | sed 's/ -/ \\-/g')"
```

Check Auditd configuration for SELinux events:
```console
# auditctl -l | grep -E "$(echo "w /etc/selinux/ -p wa -k MAC-policy" | sed 's/ -/ \\-/g')"
```
>**NOTE**  
If no output is given the checks have failed and event will not be logged!

</details>
<p>
<details>
<summary>Compliance Check (Suse 12/15)</summary>
<p>

Check Auditd configuration for logon and logoff events:
```console
# auditctl -l | grep -E "$(echo "w /var/log/faillog -p wa -k logins" | sed 's/ -/ \\-/g')"
```

Check Auditd configuration for AppArmor events:
```console
# auditctl -l | grep -E "$(echo "w /etc/apparmor/ -p wa -k MAC-policy" | sed 's/ -/ \\-/g')"
# auditctl -l | grep -E "$(echo "w /etc/apparmor.d/ -p wa -k MAC-policy" | sed 's/ -/ \\-/g')"
```

>**NOTE**  
If no output is given the checks have failed and event will not be logged!

</details>
<p>
<details>
<summary>Implementation (all Linux versions)</summary>
<p>

Add the following lines to the file `/etc/audit/audit.rules` (Ubuntu) or `/etc/audit/rules.d/audit.rules` (RedHat, CentOS, Amazon Linux Suse):
```console
-w /var/log/lastlog -p wa -k logins
-w /etc/shadow -p wa -k identity
-w /etc/gshadow -p wa -k identity
-w /etc/security/opasswd -p wa -k identity
-w /etc/sudoers -p wa -k scope
-w /etc/sudoers.d -p wa -k scope
-w /var/log/sudo.log -p wa -k actions
-a always,exit -F arch=b64 -S chmod -S fchmod -S fchmodat -F auid>=1000 -F auid!=4294967295 -k perm_mod
-a always,exit -F arch=b64 -S chown -S fchown -S fchownat -S lchown -F auid>=1000 -F auid!=4294967295 -k perm_mod
-a always,exit -F arch=b64 -S setxattr -S lsetxattr -S fsetxattr -S removexattr -S lremovexattr -S fremovexattr -F auid>=1000 -F auid!=4294967295 -k perm_mod
```

Add auditd configuration for logging of priviledged commands to file `/etc/audit/audit.rules` (Ubuntu) or `/etc/audit/rules.d/audit.rules` (RedHat, CentOS, Amazon Linux Suse):

First: search priviledged commands
```console
# df --local -P | awk {'if (NR!=1) print $6'} | xargs -I '{}' find '{}' -xdev -type f \( -perm -4000 -o -perm -2000 \) -print 2>/dev/null
```

Second: add line to auditd config file for any priviledged command
```console
-a always,exit -F path=<priv command> -F perm=x -F auid>=1000 -F auid!=4294967295 -k privileged"
```

Restart auditd daemon: 
```console
# service auditd restart
```

</details>
<p>
<details>
<summary>Implementation(Ubuntu LTS 16.04/18.04)</summary>
<p>

Add the following lines to the file `/etc/audit/audit.rules`:
```console
-w /var/log/faillog -p wa -k logins
-w /var/log/tallylog -p wa -k logins
-w /etc/apparmor/ -p wa -k MAC-policy
-w /etc/apparmor.p/ -p wa -k MAC-policy
```

Restart auditd daemon: 
```console
# service auditd restart
```

</details>
<p>
<details>
<summary>Implementation (RedHat 7/8, CentOS 7/8, Amazon Linux 2)</summary>
<p>

Add the following lines to the file `/etc/audit/rules.d/audit.rules`:
```console
-w /var/run/faillock/ -p wa -k logins
-w /etc/selinux/ -p wa -k MAC-policy
```

Restart auditd daemon: 
```console
# service auditd restart
```

</details>
<p>
<details>
<summary>Implementation (Suse 12/15)</summary>
<p>

Add the following lines to the file `/etc/audit/rules.d/audit.rules`:
```console
-w /var/log/faillog -p wa -k logins
-w /etc/apparmor/ -p wa -k MAC-policy
-w /etc/apparmor.d/ -p wa -k MAC-policy
```

Restart auditd daemon: 
```console
# service auditd restart
```

</details>

---

#### Req 34: Account and Group Management events must be logged.

On Linux servers, the following Account and Group Management events must be logged:

| Event Type | Description        | Category |
|------------|--------------------|----------|
|Create User | If a new user is created, it must be logged. | Mandatory |
| Modify User | If a user is modified (e.g. Membership, User rights), it must be logged. | Mandatory |
| Delete User | If a user is deleted, it must be logged. | Mandatory |
| Create Group | If a new group is created, it must be logged.<p> | Mandatory |
| Modify Group | If a group is modified (e.g. Members, Group Rights), it must be logged. | Mandatory |
| Delete Group | If a group is deleted, it must be logged.<p> | Mandatory |

*Motivation:* The logging of account and group management events can be useful to backtrack user and group management.
With these logs it is possible to detect malicious modification, creation and deletion of users and groups.

<details>
<summary>Compliance Check (all Linux versions)</summary>
<p>

Check Auditd configuration for events for user creation/modification/deletion 
```console
# auditctl -l | grep -E "$(echo "w /etc/passwd -p wa -k identity" | sed 's/ -/ \\-/g')"
```

Check Auditd configuration for events for group creation/modification/deletion 
```console
# auditctl -l | grep -E "$(echo "w /etc/group -p wa -k identity" | sed 's/ -/ \\-/g')"
```

>**NOTE**  
If no output is given the checks have failed and event will not be logged!

</details>
<p>
<details>
<summary>Implementation (all Linux versions)</summary>
<p>

Add the following lines to the file `/etc/audit/audit.rules` (Ubuntu) or `/etc/audit/rules.d/audit.rules` (RedHat, CentOS, Amazon Linux Suse):
```console
-w /etc/passwd -p wa -k identity
-w /etc/group -p wa -k identity
```

Restart auditd daemon: 
```console
# service auditd restart
```

</details>

---

#### Req 35: Configuration Change events must be logged.

On Linux servers, the following Configuration Change events must be logged:

| Event Type | Description        | Category |
|------------|--------------------|----------|
| Disable logging | It must be logged, if the logging service is disabled. | Mandatory |
| Deletion and unauthorized modification of logs | The deletion of events must be logged. The unauthorized modification of logs must be logged. | Mandatory |
| Change of logging configuration | It must be logged, if there is a change of the logging configuration. | Mandatory |
| Authentication Subsystem changes | Changes of Authentication Subsystems (e.g. LDAP- or Kerberos-Policy) must be logged. | Optional |
| Security Subsystem change | Changes of Security Subsystems shall be logged. | Optional | 
| Backup configuration change | It shall be logged, if there is a change of the backup configuration. | Optional |
| OS FW configuration change | The change of the OS Firewall configuration shall be logged. | Optional |
| Critical Registry/ Flags/File changes | Depending on the use case, critical registry-, flags- or file-changes should be logged. | Optional |

*Motivation:* Configuration changes could have a massive impact of the OS and consequently could be a security risk.
It is necessary to identify all important configurations on the OS and log the changes.

<details>
<summary>Compliance Check (all Linux versions)</summary>
<p>

Check Auditd configuration for deletion of logs:
```console
# auditctl -l | grep -E "$(echo "w /var/log/audit/audit.log" | sed 's/ -/ \\-/g')"
# auditctl -l | grep -E "$(echo "w /var/log/audit/audit[1-4].log" | sed 's/ -/ \\-/g')"
```

Check Auditd configuration for changes of logging configuration:
```console
# auditctl -l | grep -E "$(echo "w /etc/syslog." | sed 's/ -/ \\-/g')"
# auditctl -l | grep -E "$(echo "w /etc/rsyslog.conf" | sed 's/ -/ \\-/g')"
# auditctl -l | grep -E "$(echo "w /etc/rsyslog.d/conf" | sed 's/ -/ \\-/g')"
# auditctl -l | grep -E "$(echo "w /etc/audit/auditd.conf -p wa" | sed 's/ -/ \\-/g')"
# auditctl -l | grep -E "$(echo "w /etc/audit/audit.rules -p wa" | sed 's/ -/ \\-/g')"
```

Check Auditd configuration for network configuration changes:
```console
# auditctl -l | grep -E "$(echo "a always,exit -F arch=b64 -S sethostname -S setdomainname -k system-locale" | sed 's/ -/ \\-/g')"
# auditctl -l | grep -E "$(echo "w /etc/issue -p wa -k system-locale" | sed 's/ -/ \\-/g')"
# auditctl -l | grep -E "$(echo "w /etc/issue.net -p wa -k system-locale" | sed 's/ -/ \\-/g')"
# auditctl -l | grep -E "$(echo "w /etc/hosts -p wa -k system-locale" | sed 's/ -/ \\-/g')"
# auditctl -l | grep -E "$(echo "w /etc/network -p wa -k system-locale" | sed 's/ -/ \\-/g')"
# auditctl -l | grep -E "$(echo "w /etc/networks -p wa -k system-locale" | sed 's/ -/ \\-/g')"
```

Check Auditd configuration for authentication subsystem changes:
```console
# auditctl -l | grep -E "$(echo "w /etc/pam.d/" | sed 's/ -/ \\-/g')"
# auditctl -l | grep -E "$(echo "w /etc/nsswitch.conf" | sed 's/ -/ \\-/g')"
```

Check Auditd configuration for critical file changes:
```console
# auditctl -l | grep -E "$(echo "w /etc/ssh/sshd_config" | sed 's/ -/ \\-/g')"
# auditctl -l | grep -E "$(echo "w /etc/sysctl.conf" | sed 's/ -/ \\-/g')"
# auditctl -l | grep -E "$(echo "w /etc/modprobe.conf" | sed 's/ -/ \\-/g')"
# auditctl -l | grep -E "$(echo "w /etc/profile.d/" | sed 's/ -/ \\-/g')"
# auditctl -l | grep -E "$(echo "w /etc/profile" | sed 's/ -/ \\-/g')"
# auditctl -l | grep -E "$(echo "w /etc/shells" | sed 's/ -/ \\-/g')"
```

>**NOTE**  
If no output is given the checks have failed and event will not be logged!

</details>
<p>
<details>
<summary>Compliance Check (Ubuntu LTS 16.04/18.04)</summary>
<p>

Check Auditd configuration for modification of logs:
```console
# auditctl -l | grep -E "$(echo "w /var/log/auth.log" | sed 's/ -/ \\-/g')"
# auditctl -l | grep -E "$(echo "w /var/log/system.log" | sed 's/ -/ \\-/g')"
```

Check Auditd configuration for network configuration changes:
```console
# auditctl -l | grep -E "$(echo "w /etc/network/interfaces -p wa -k system-locale" | sed 's/ -/ \\-/g')"
```

>**NOTE**  
If no output is given the checks have failed and event will not be logged!

</details>
<p>
<details>
<summary>Compliance Check (RedHat 7/8, CentOS 7/8, Amazon Linux 2)</summary>
<p>

Check Auditd configuration for modification of logs:
```console
# auditctl -l | grep -E "$(echo " -w /var/log/messages" | sed 's/ -/ \\-/g')"
```

Check Auditd configuration for network configuration changes:
```console
# auditctl -l | grep -E "$(echo "w /etc/sysconfig/network -p wa -k system-locale" | sed 's/ -/ \\-/g')"
# auditctl -l | grep -E "$(echo "w /etc/sysconfig/network-scripts/ -p wa -k system-locale" | sed 's/ -/ \\-/g')"
```

>**NOTE**  
If no output is given the checks have failed and event will not be logged!

</details>
<p>
<details>
<summary>Compliance Check (Suse 12/15)</summary>
<p>

Check Auditd configuration for modification of logs:
```console
# auditctl -l | grep -E "$(echo "w /var/log/messages" | sed 's/ -/ \\-/g')"
```

Check Auditd configuration for network configuration changes:
```
# auditctl -l | grep -E "$(echo "w /etc/sysconfig/network -p wa -k system-locale" | sed 's/ -/ \\-/g')"
# auditctl -l | grep -E "$(echo "w /etc/sysconfig/network-scripts/ -p wa -k system-locale" | sed 's/ -/ \\-/g')"
```

>**NOTE**  
If no output is given the checks have failed and event will not be logged!

</details>
<p>
<details>
<summary>Implementation (all Linux versions)</summary>
<p>

Add the following lines to the file `/etc/audit/audit.rules` (Ubuntu) or `/etc/audit/rules.d/audit.rules` (RedHat, CentOS, Amazon Linux Suse):
```console
-w /var/log/audit/audit.log
-w /var/log/audit/audit[1-4].log
-w /etc/syslog.
-w /etc/rsyslog.conf
-w /etc/rsyslog.d/conf
-w /etc/audit/auditd.conf -p wa
-w /etc/audit/audit.rules -p wa
-a always,exit -F arch=b64 -S sethostname -S setdomainname -k system-locale
-w /etc/issue -p wa -k system-locale
-w /etc/issue.net -p wa -k system-locale
-w /etc/hosts -p wa -k system-locale
-w /etc/network -p wa -k system-locale
-w /etc/networks -p wa -k system-locale
-w /etc/pam.d/
-w /etc/nsswitch.conf
-w /etc/ssh/sshd_config
-w /etc/sysctl.conf
-w /etc/modprobe.conf
-w /etc/profile.d/
-w /etc/profile
-w /etc/shells
```

Restart auditd daemon: 
```console
# service auditd restart
```

</details>
<p>
<details>
<summary>Implementation(Ubuntu LTS 16.04/18.04)</summary>
<p>

Add the following lines to the file `/etc/audit/audit.rules`:
```console
-w /var/log/auth.log
-w /var/log/system.log
-w /etc/network/interfaces -p wa -k system-locale
```

Restart auditd daemon: 
```console
# service auditd restart
```

</details>
<p>
<details>
<summary>Implementation (RedHat 7/8, CentOS 7/8, Amazon Linux 2)</summary>
<p>

Add the following lines to the file `/etc/audit/rules.d/audit.rules`:
```console
-w /var/log/messages
-w /etc/sysconfig/network -p wa -k system-locale
-w /etc/sysconfig/network-scripts/ -p wa -k system-locale
```

Restart auditd daemon: 
```console
# service auditd restart
```

</details>
<p>
<details>
<summary>Implementation (Suse 12/15)</summary>
<p>

Add the following lines to the file `/etc/audit/rules.d/audit.rules`:
```console
-w /var/log/messages
-w /etc/sysconfig/network -p wa -k system-locale
-w /etc/sysconfig/network-scripts/ -p wa -k system-locale
```
Restart auditd daemon: 
```console
# service auditd restart
```

</details>

---

#### Req 36: Auditd configuration must be immutable.

Immutable mode must be set for auditd to avoid that audit rules can be modified with `auditctl` command.

*Motivation:* If auditd is not in immutable mode, unauthorized users can initiate changes to hide malicious activity.

<details>
<summary>Compliance Check (all Linux versions)</summary>
<p>

```console
<tbd>Compliance Check
```

</details>
<p>
<details>
<summary>Implementation (all Linux versions)</summary>
<p>

Add the following line to the end of file `/etc/audit/audit.rules` (Ubuntu) or `/etc/audit/rules.d/audit.rules` (RedHat, CentOS, Amazon Linux and Suse):
```console
-e 2
```

Restart auditd daemon: 
```console
# service auditd restart
```

</details>

---

### 3.2 External Logging

#### Req 37: Security relevant logging data must be send to an external system direct after their creation.

Security relevant logging data must be forwarded to a logging server as soon as possible after their creation. Logging solutions like rsyslog or syslog-ng can be used.

*Motivation:* If logging data is only stored locally, it can be manipulated by an attacker to conceal the attack and any manipulation done on the system. This is the reason why the events must be forwarded immediately after occurrence.

<details>
<summary>Compliance Check (Ubuntu LTS 16.04/18.04)</summary>
<p>

Use the following commands to search for an installed software:
```console
# dpkg -l | grep rsyslog
```
Alternative use: `# apt list --installed | grep rsyslog`

Check if rsyslog is running with the following command:
```console
# ps -A | grep rsyslog
```
Output gives back a line with information about the running service.

</details>
<p>
<details>
<summary>Compliance Check (RedHat 7/8, CentOS 7/8, Amazon Linux 2, Suse 12/15)</summary>
<p>

Use the following commands to search for an installed software:
```console
# rpm -qa | grep rsyslog
```

Check if rsyslog is running with the following command:
```console
# ps -A | grep rsyslog
```
Output gives back a line with information about the running service.

</details>
<p>
<details>
<summary>Implementation (Ubuntu LTS 16.04/18.04)</summary>
<p>

Use the following command to uninstall a software package:
```console
# apt install rsyslog
```

</details>
<p>
<details>
<summary>Implementation (RedHat 7/8, CentOS 7/8, Amazon Linux 2)</summary>
<p>

Use the following command to uninstall a software package:
```console
# yum install rsyslog
```

</details>
<p>
<details>
<summary>Implementation (Suse 12/15)</summary>
<p>

Use the following command to uninstall a software package:
```console
# zypper install rsyslog
```
</details>

---

#### 3.2.1 RSyslog

#### Req 38: If RSyslog is used, the default permission of 640 or more restrictive for logfiles must be configured.

For RSyslog the default permissions of 640 or more restrictive used for new generated logging files must be configured in file `rsyslog.conf`.

*Motivation:* Unauthorized access to logging files is possible if they have wrong file permissions. This is a risk of unwanted information leakage, as such files can contain sensitive information.

<details>
<summary>Compliance Check (all Linux versions)</summary>

Check with the following command permissions of file `/etc/rsyslog.conf`:
```console
# stat -c %a /etc/rsyslog.conf
```
Expected output: `640`

Check with the following command user of file `/etc/rsyslog.conf`:
```console
# stat -c %U /etc/rsyslog.conf
```
Expected output: `root`

Check with the following command group of file `/etc/rsyslog.conf`:
```console
# stat -c %G /etc/rsyslog.conf
```
Expected output: `root`

</details>
<p>
<details>
<summary>Implementation (all Linux versions)</summary>

Set correct user/group combination and file permissions for file `/etc/rsyslog.conf`:
```console
# chown root:root /etc/rsyslog.conf
# chrmod 0640 /etc/rsyslog.conf
```
</details>

---

#### Req 39: If RSyslog is used, at least one central logging server must be configured.

One or several external log servers must be configured in RSyslog configuration.

*Motivation:* If logging data is only stored locally, it can be manipulated by an attacker to conceal the attack and any manipulation done on the system. This is the reason why the events must be forwarded immediately after occurrence.

<details>
<summary>Compliance Check (all Linux versions)</summary>

Check file `/etc/rsyslog.conf` or `/etc/rsyslog.d/99-remote.conf` for IP address and port (default UDP/514) of used syslog server:
```console
grep "<ip address>:<port>" /etc/rsyslog.conf
```
Example output:
```console
   *.*   @192.0.2.10:514
```

</details>
<p>
<details>
<summary>Implementation (all Linux versions)</summary>

Add the following configuration to file `/etc/rsyslog.conf`:
```console
   *.* <ip address>:<port>
```
Example:
```console
   *.*   @192.0.2.10:514
```

After changing the configuration rsyslog service must be restarted:
```console
# service rsyslog restart
```
</details>

---

#### 3.2.2 Syslog-NG

#### Req 40: If Syslog-NG is used, the default permission of 640 or more restrictive for logfiles must be configured.

For Syslog-NG the default permissions of 640 or more restrictive used for new generated logging files must be configured in file `syslog-ng.conf`.

*Motivation:* Unauthorized access to logging files is possible if they have wrong file permissions. This is a risk of unwanted information leakage, as such files can contain sensitive information.

<details>
<summary>Compliance Check (all Linux versions)</summary>

Check with the following command permissions of file `/etc/syslog-ng/syslog-ng.conf`:
```console
# stat -c %a /etc/syslog-ng/syslog-ng.conf
```
Expected output: `640`

Check with the following command user of file `/etc/syslog-ng/syslog-ng.conf`:
```console
# stat -c %U /etc/syslog-ng/syslog-ng.conf
```
Expected output: `root`

Check with the following command group of file `/etc/syslog-ng/syslog-ng.conf`:
```console
# stat -c %G /etc/syslog-ng/syslog-ng.conf
```
Expected output: `root`

</details>
<p>
<details>
<summary>Implementation (all Linux versions)</summary>

Set correct user/group combination and file permissions for file `/etc/syslog-ng/syslog-ng.conf`:
```console
# chown root:root /etc/syslog-ng/syslog-ng.conf
# chrmod 0640 /etc/syslog-ng/syslog-ng.conf
```
</details>

---

#### Req 41: If Syslog-NG is used, at least one central logging server must be configured.

One or several external log servers must be configured in Syslog-NG configuration.

*Motivation:* If logging data is only stored locally, it can be manipulated by an attacker to conceal the attack and any manipulation done on the system. This is the reason why the events must be forwarded immediately after occurrence.

<details>
<summary>Compliance Check (all Linux versions)</summary>

Use the following command to verify IP address and port (default UDP/514) of used syslog  server:
```console
# grep "destination remote" /etc/syslog-ng/syslog-ng.conf
```
Example output:
```console
destination remote { network("192.0.2.10" transport("udp") port(514)); };
```

</details>
<p>
<details>
<summary>Implementation (all Linux versions)</summary>

Add the following configuration to file `/etc/syslog-ng/syslog-ng.conf`:
```console
destination remote { network("<ip address" transport("udp") port(<port>)); };
```
Example:
```console
destination remote { network("192.0.2.10" transport("udp") port(514)); };
```

After changing the configuration syslog-ng service must be restarted:
```console
# service syslog-ng restart
```
</details>

----
[Home](/home)

