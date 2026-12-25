# SSH — Settings & Check Output

## Settings to Change
In ```/etc/ssh/sshd_config```:
```bash
PermitRootLogin no
PasswordAuthentication no
```

## SSH Check
Running ```sshd -T``` and checking for the two lines with ```grep -Ei "permitrootlogin|passwordauthentication"```:

![Shows "No" for both](../assets/sshd-check.png)

## _Related: [Journal Log](../docs/journal/12-17-26.md) and [Runbook](../docs/runbooks/ssh-hardening.md)_