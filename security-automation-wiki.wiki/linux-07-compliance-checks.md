## 7. Regular Compliance Checks

This chapter includes requirements that show the default behavior of a Linux OS. These requirements must normally not be configured after installation. Nevertheless, these requirements are also im-portant to mention as it is necessary to include them in regular compliance checks in order to identify misconfiguration and to guarantee an adequate security level during the complete lifecycle of a sys-tem.

### Req 57: No legacy + entries must exist in files passwd, shadows and group.


The character `+` is used as a marker in configuration files to insert data from NIS (Network Information Service) maps. Such markers must not exist in the files `/etc/passwd`, `/etc/shadows` and `/etc/group`.

*Motivation:* Attackers could possibly inject own code to gain privileged access if the character `+` exists in files `/etc/passwd`, `/etc/shadows` and `/etc/group`.

<details>
<summary>Compliance Check (all Linux versions)</summary>

```console
<tbd>Compliance Check
```

</details>
<p>
<details>
<summary>Implementation (all Linux versions)</summary>

```console
<tbd>implementation
```
</details>

---

#### Req 58: A user's home directory must be owned by the user and have mode 750 or more restrictive.

A user can change the permissions of its home directory. It must be validated regularly that the mode of all user home directories is 750 and the corresponding user is owner of its home directory.

This is only valid for accounts of real users and excludes system accounts. An exception of this requirement are home directories for users used for SFTP in a chroot environment. In this case the home directory must be owned by root.

*Motivation:* If accidently a wrong user becomes owner of another user's home directory or if permissions are wrong another user can access foreign data.

<details>
<summary>Compliance Check (all Linux versions)</summary>

```console
<tbd>Compliance Check
```

</details>
<p>
<details>
<summary>Implementation (all Linux versions)</summary>

```console
<tbd>implementation
```
</details>

---

#### Req 59: Default group for the root account must be GID 0.

The usage of GID 0 as default group for the root account is the default on most Linux systems. This must not be changed and should be checked in `/etc/passwd` file on a regular basis.

*Motivation:* Changing the GID for root may result in root-owned files that become accessible by non-privileged users.

<details>
<summary>Compliance Check (all Linux versions)</summary>

```console
<tbd>Compliance Check
```

</details>
<p>
<details>
<summary>Implementation (all Linux versions)</summary>

```console
<tbd>implementation
```
</details>

---

#### Req 60: Root must be the only UID 0 account.

Any account with UID 0 has root privileges on the server. It must be validated on a regular basis that only the root account has UID 0.

*Motivation:* A user with restricted rights can accidently become root if UID 0 is set for its account.

<details>
<summary>Compliance Check (all Linux versions)</summary>

```console
<tbd>Compliance Check
```

</details>
<p>
<details>
<summary>Implementation (all Linux versions)</summary>

```console
<tbd>implementation
```
</details>

---

#### Req 61: All groups in /etc/passwd must exist in /etc/group.

It must be checked on a regular basis that all groups exit in `etc/group` file and also in `/etc/passwd` file.

*Motivation:* Errors in group management can result in unspecific authentication and authorization behavior.

<details>
<summary>Compliance Check (all Linux versions)</summary>

```console
<tbd>Compliance Check
```

</details>
<p>
<details>
<summary>Implementation (all Linux versions)</summary>

```console
<tbd>implementation
```
</details>

---

#### Req 62: No duplicate UIDs and GIDs must exist.

It must be checked on a regular basis that no duplicate UIDs and GIDs in the files `/etc/passwd` and `/etc/group` exist on the server.

*Motivation:*Users and groups must be assigned to unique UIDs and GIDs for accountability and to ensure appropriate access protections.

<details>
<summary>Compliance Check (all Linux versions)</summary>

```console
<tbd>Compliance Check
```

</details>
<p>
<details>
<summary>Implementation (all Linux versions)</summary>

```console
<tbd>implementation
```
</details>

---

#### Req 63: No duplicate user and group names must exist.

The tools `useradd` and `groupadd` do not allow to set duplicate user or group names. Unfortunately, an administrator can do so by manually editing the corresponding configuration files. The file `/etc/passwd` and `/etc/group` must be checked for duplicate entries.

*Motivation:* Duplicate user name or group name can result in unauthorized access to data.

<details>
<summary>Compliance Check (all Linux versions)</summary>

```console
<tbd>Compliance Check
```

</details>
<p>
<details>
<summary>Implementation (all Linux versions)</summary>

```console
<tbd>implementation
```
</details>

---

#### Req 64: The shadow group must be empty (only Ubuntu Linux).

On Ubuntu Linux the shadow group allows system programs which require access the ability to read the `/etc/shadow` file. No users must be assigned to the shadow group. The shadow group must be checked in file `/etc/group` on a regular basis that no users are assigned to it.

*Motivation:* With unauthorized access to the `/etc/shadow` file it is possible to run password cracking attacks against the stored password hashes.

<details>
<summary>Compliance Check (all Linux versions)</summary>

```console
<tbd>Compliance Check
```

</details>
<p>
<details>
<summary>Implementation (all Linux versions)</summary>

```console
<tbd>implementation
```
</details>

---

#### Req 65: No files and directories without assigned user or group must exist.

If users or groups are deleted from a system, their files and directories must also be deleted, or the ownership must be transferred to another user or group. Otherwise, files and directories without a user or group are left on the system. The system must be checked for files and directories without assigned user or group on a regular basis.

*Motivation:* If files and directories without an assigned user or group exist on system, it could happen that a newly generated user can access this data if same UID or GID is assigned as used by the user or group deleted before.

<details>
<summary>Compliance Check (all Linux versions)</summary>

```console
<tbd>Compliance Check
```

</details>
<p>
<details>
<summary>Implementation (all Linux versions)</summary>

```console
<tbd>implementation
```
</details>

---

#### Req 66: Permissions of security relevant configuration files must have the distribution default values or more restrictive.

The permissions of configuration files must be correct and set to according user and group. See the following list of security relevant files:

- /etc/passwd; /etc/passwd-
- /etc/shadow; /etc/shadow-
- /etc/group; /etc/group-
- /etc/gshadow; /etc/gshadow-
- /boot/grub2/grub.cfg; /boot/grub2/user.cfg (RedHat based Linux)
- /boot/grub/grub.cfg (Ubuntu Linux)
- /var/log/*
- /etc/crontab; /etc/cron.*; /etc/cron.d
- /etc/sshd_config

*Motivation:* In configuration files sensitive information is stored. With wrong privileges, an unauthorized user can possibly access these files and misuse data or even modify configuration.

<details>
<summary>Compliance Check (all Linux versions)</summary>

```console
<tbd>Compliance Check
```

</details>
<p>
<details>
<summary>Implementation (all Linux versions)</summary>

```console
<tbd>implementation
```
</details>


----
[Home](/home)
