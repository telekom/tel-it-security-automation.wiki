## 4. Pluggable Authentication Modules

PAM (Pluggable Authentication Modules) is a solution to provide independent modules for authentication schemes to programs. PAM is used by default in most common Linux distributions.

#### Req 42: If PAM is used, an appropriate hashing function must be configured for password protection for PAM.

If PAM is used the hashing algorithm for password protection must be configured like the configuration in 'login.defs'. This means sha512-crypt with 640.000 rounds and Salt (96 Bit) must be used.

*Motivation:* It an unauthorized person gets access to a password file, the password can be misused if not stored in a secure way.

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

#### Req 43: If PAM is used, password rules must be configured for PAM to force the use of passwords with a minimum length of 8 characters and a combination of three out of the following categories: upper cases, lower case, numbers and special characters.

PAM must be configuration that only passwords that comply with the following complexity can be used on the system:

- Minimum length of 8 characters.
- Comprising at least three of the following categories: upper/lower case letters, numbers and special characters

*Motivation:* Passwords with the above complexity offer high robustness against attacks coupled with acceptable user friendliness. Passwords with this level of complexity have proved their efficiency in practice. Trivial passwords that are too short are susceptible to brute force and dictionary attacks and are therefore easy for attackers to determine. Once a password has been ascertained it can be used by an attacker for unauthorized access to the system and the data on it.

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

#### Req 44: If PAM is used, a protection against brute force and dictionary attacks that hinder pass-word guessing must be configured in PAM.

Brute force and dictionary attacks aim to use automated guessing to passwords for user and machine accounts. To prevent these kind of attacks a limitation for invalid authentication reties must be con-figured in file `/etc/pam.d/commonauth`.  It is recommended to lock an account after 5 retries for 10 minutes.

*Motivation:* Without any protection mechanism, an attacker can possibly determine a password by executing dictionary lists or automated creation of character combinations. With the guessed password than the misuse of the according user account is possible.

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

#### Req 45: If PAM is used , PAM must be configured that motd did not contain any sensitive data.

Message of the day (motd) outputs must not contain any sensitive data like number of missing patches, used software or kernel version. The following files must be checked for such information:

- /etc/pam.d/login
- /etc/pam.d/sshd

*Motivation:* Sensitive data in motd can give attackers information that are helpful for further attacks.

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
