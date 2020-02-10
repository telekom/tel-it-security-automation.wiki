## 6. Mandatory Access Control

#### Req 50: If a system has Internet facing services or is a virtualization host, a MAC solution must be used.

Mandatory access control (MAC) enforces additional security policies for access. A MAC solution like SELinux or AppArmor must be used on systems with a higher security demand like:

- Servers with Internet facing services.
- Host systems for hypervisor virtualization
- Host systems for container solutions

>**NOTE**  
On Debian based Linux (e.g. Ubuntu) and Suse Enterprise Linux AppArmor is used by default. On RedHat based Linux (e.g. RHEL, Oracle Linux, CentOS) SELinux is used. It is recommended to use the pre-installed MAC solution of the used Linux OS.

*Motivation:* The stricter access model of MAC protects services better as Linux did it by default. In case of a successful compromise of a service the attacker is limited in accessing the system.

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

### 6.1 SELinux

#### Req 51: If SELinux is used, it must not be disabled in bootloader configuration.

SELinux must be activated in bootloader configuration of Grub to be executed during system boot.

*Motivation:* The stricter access model of MAC protects services better as Linux did it by default. In case of a successful compromise of a service the attacker is limited in accessing the system.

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

#### Req 52: If SELinux is used, its state must be enforced.

Profiles for SELinux must be enforced for daemons with high security risk like hypervisor, container software or Internet reachable network service on the server.

*Motivation:* The stricter access model of MAC protects services better as Linux did it by default. In case of a successful compromise of a service the attacker is limited in accessing the system.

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

#### Req 53: If SELinux is used, the policy must be configured.

The SELinux policy must be configured at least for targeted network daemons or stricter if needed.

*Motivation:* The stricter access model of MAC protects services better as Linux did it by default. In case of a successful compromise of a service the attacker is limited in accessing the system.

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

#### Req 54: If SELinux is used, SETroubleshoot and MCS Translation Service must not be installed.

The SETroubleshoot is an unnecessary daemon to have running on a server, especially if X Windows is disabled. The MCS Translation Service service is also not needed for operating SELinux. Both services must not be installed or deleted.

*Motivation:* Not needed software and services must not be installed on a system to reduce the amount of potentially vulnerable code.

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

### 6.2 AppArmor

#### Req 55: If AppArmor is used, it must not be disabled in bootloader configuration.

AppArmor must be activated in bootloader configuration of Grub to be executed during system boot.

*Motivation:* The stricter access model of MAC protects services better as Linux did it by default. In case of a successful compromise of a service the attacker is limited in accessing the system.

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

#### Req 56: AppArmor is used, its state must be enforced.

Profiles for AppArmor must be enforced for daemons with high security risk like hypervisor, container software or Internet reachable network service on the server.

*Motivation:* The stricter access model of MAC protects services better as Linux did it by default. In case of a successful compromise of a service the attacker is limited in accessing the system.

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

#### Req 58: If AppArmor is used, events must be logged if configuration of AppArmor is modified.

Change of AppArmor files must be monitored and logged.

*Motivation:* Changes to AppArmor files could indicate that an unauthorized user is attempting to modify access controls and change security contexts.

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
