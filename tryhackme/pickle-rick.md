# TryHackMe — Pickle Rick

**Platform:** TryHackMe  
**Difficulty:** Easy  
**Category:** Web enumeration, command execution and Linux privilege escalation  
**Progress note:** I found the first two ingredients and investigated how to reach the third. The final root-access step was not confirmed in the notes at the time this write-up was prepared.  
**Scope:** These steps are for the authorised TryHackMe Pickle Rick room only.

## 1. Room objective

Rick has been turned into a pickle. The challenge is to investigate the target website, find three ingredients and learn how the web application and Linux permissions can expose them.

The room is useful for practising:

- Nmap service discovery
- Inspecting HTML source and `robots.txt`
- Web directory enumeration
- Finding exposed login clues
- Understanding a web command-execution panel
- Linux file navigation and filenames containing spaces
- Sudo permission checks and privilege escalation

## 2. Start the target and scan it

Start the room, deploy the target machine and copy its IP address from TryHackMe.

Run:

```bash
nmap -sC -sV -oN pickle-rick-scan.txt MACHINE_IP
```

Explanation:

- `nmap`: Network scanner.
- `-sC`: Runs Nmap's default script set.
- `-sV`: Attempts to identify service versions.
- `-oN`: Saves the scan in normal text format.
- `MACHINE_IP`: The target IP assigned by the lab.

In the classic room, the web server is available on TCP port 80 and SSH is commonly available on port 22. Always trust the scan output from your own deployed target rather than assuming ports.

Open the web service in a browser:

```text
http://MACHINE_IP/
```

## 3. Inspect the website source

Use `Ctrl + U` in the browser or use the browser's developer tools to inspect the HTML source.

Look for HTML comments. Comments are not normally rendered as visible page content, but they are still sent to the browser and can reveal developer notes or accidentally exposed clues.

Record any username clue you find, but do not publish credentials or room answers in this repository.

## 4. Check robots.txt

Visit:

```text
http://MACHINE_IP/robots.txt
```

`robots.txt` gives crawler instructions. It is public and is not an access-control mechanism. Developers sometimes accidentally leave paths or clues in it.

Inspect the contents and record any useful password clue privately for the lab login.

## 5. Enumerate web paths

Use Gobuster to look for common directories and files:

```bash
gobuster dir -u http://MACHINE_IP/ \
  -w /usr/share/wordlists/dirb/common.txt
```

Explanation:

- `dir`: Directory and file discovery mode.
- `-u`: Target base URL.
- `-w`: Wordlist containing candidate paths.

Look for interesting results such as `login.php`. A discovered path is only a lead; open it and inspect what it does.

## 6. Log in to the web application

Open:

```text
http://MACHINE_IP/login.php
```

Use the username clue from the page source and the password clue from `robots.txt` in the deployed room.

After successful login, the application provides a command-execution interface. Treat commands entered there as commands executed by the web server's account, not automatically as your own local terminal.

## 7. Understand the command panel

Start with basic identification and navigation commands:

```bash
whoami
id
pwd
ls -la
```

- `whoami`: Prints the effective username.
- `id`: Shows the UID, primary group and supplementary groups.
- `pwd`: Prints the current working directory.
- `ls -la`: Lists files, including hidden entries and permissions.

The first ingredient is stored in a file in the web application's accessible area. The room's command interface may block the `cat` command. This is a useful reminder that blocking one command is not a secure way to prevent command execution.

For a file you are authorised to read, alternatives include:

```bash
less FILENAME
grep . FILENAME
```

- `less` displays a file page by page.
- `grep .` prints non-empty lines.

The first ingredient filename is intentionally not reproduced here.

## 8. Find the second ingredient

Inspect the home directories:

```bash
ls -la /home
ls -la /home/rick
```

The second ingredient is in a file named:

```text
second ingredients
```

There is a space in the filename. Quote it so the shell treats the full name as one argument:

```bash
less "/home/rick/second ingredients"
```

Or escape the space:

```bash
less /home/rick/second\ ingredients
```

Why this matters: without quotes or an escape, the shell splits the filename into two separate arguments, `second` and `ingredients`.

## 9. Check sudo permissions for the final ingredient

The web command panel commonly runs commands as the low-privilege web account `www-data`. Confirm the actual account first:

```bash
whoami
id
```

Then inspect sudo permissions:

```bash
sudo -l
```

In the classic room, the important misconfiguration is commonly shown as:

```text
(ALL) NOPASSWD: ALL
```

Meaning:

- `ALL`: The rule allows commands to be run as any target user.
- `NOPASSWD`: Sudo does not require a password for commands covered by this rule.
- Together, this is an excessively broad privilege grant.

Do not assume this output without checking your own target. Sudo permissions are configured by the machine and can differ between environments.

If the rule is present, an interactive root shell may be possible with:

```bash
sudo -i
```

Verify the identity:

```bash
whoami
id
```

A root shell should report username `root` and UID `0`.

**Non-interactive web panel note:** A browser command panel may not provide a real terminal (TTY), so an interactive shell such as `sudo -i` may not behave as expected. Read the exact `sudo -l` output. If it permits a specific command, use only the permitted command in the lab. Do not confuse a command-panel output issue with successful privilege escalation.

## 10. Locate the third ingredient

The final ingredient is stored under the root user's home directory:

```bash
ls -la /root
```

The file is:

```text
/root/3rd.txt
```

If your verified sudo rule permits it, read the file using an allowed command. For example, where the rule permits unrestricted commands:

```bash
sudo less /root/3rd.txt
```

If you have obtained a root shell, you can instead navigate to `/root` and read the file from there.

Do not publish the ingredient text or room flags in this repository.

## 11. Key concepts learned

### HTML comments

HTML comments are client-visible source. They should never contain secrets.

### robots.txt

This file is public guidance for crawlers, not a security boundary. Do not put credentials or sensitive paths in it.

### Directory enumeration

Gobuster tests candidate paths from a wordlist. It helps discover pages that are not linked from the homepage.

### Web command execution

A web command panel that passes user input to an operating-system shell can turn a web vulnerability into server-side command execution. Blocking a few command names does not fix the underlying issue.

### Linux permissions and sudo

Use `whoami`, `id` and `sudo -l` to understand the current account and its privileges. A broad `NOPASSWD: ALL` rule for a web service account is dangerous because compromise of the web application can become root compromise.

## 12. Defensive takeaways

- Never place passwords or secret clues in HTML comments or public files.
- Treat `robots.txt` as public.
- Avoid passing untrusted web input to shell commands. Prefer safe APIs and strict input validation.
- Run web applications as dedicated, unprivileged accounts.
- Do not grant web service accounts broad sudo rules.
- Follow least privilege: allow only the exact command and target identity required.
- Monitor web processes for unexpected child processes and suspicious command execution.

## 13. My learning checklist

- [x] Inspect the website and find a username clue in its source.
- [x] Check `robots.txt` for a clue.
- [x] Enumerate web paths and find the login page.
- [x] Access the command panel.
- [x] Find the first ingredient.
- [x] Find the second ingredient in `/home/rick/second ingredients`.
- [ ] Verify sudo permissions with `sudo -l`.
- [ ] Confirm root access using `whoami` and `id`.
- [ ] Read the third ingredient from `/root/3rd.txt`.

**Reminder:** This write-up documents the workflow and concepts, not the secret ingredient values. Update the checklist after personally verifying the remaining steps.
