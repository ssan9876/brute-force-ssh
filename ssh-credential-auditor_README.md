# SSH Credential Auditor

A Python tool for auditing the strength of SSH credentials on systems **you own
or are authorized to test**. It attempts logins from a supplied password list
against a target host, using concurrency controls to manage active connections,
so you can identify weak or default credentials before an attacker does.

## What it does

- Tests SSH logins against a target host using a wordlist of candidate passwords
- Limits concurrent connections with a bounded semaphore to avoid overwhelming
  the target
- Handles connection failures and rate-limiting gracefully, retrying when the
  server drops connections
- Reports the first working credential found

## Why I built it

Weak and reused SSH passwords are a common initial-access vector. Building this
taught me how credential-based attacks work from the defender's side — which
directly informs how I harden the Linux hosts in my home lab (key-based auth,
fail2ban, disabling password login).

## Usage

```bash
pip install pexpect
python ssh_login_auditor.py <host> <username> <wordlist.txt>
```

## ⚠️ Authorized testing only

This tool is for testing systems you own or have **explicit written permission**
to assess. Using it against systems you do not own is illegal and unethical.
I use it only against virtual machines in my own isolated home lab.

## What I learned

SSH authentication flow, Python threading with bounded semaphores, graceful
handling of network errors, and — most importantly — why key-based
authentication and login rate-limiting matter for defense.
