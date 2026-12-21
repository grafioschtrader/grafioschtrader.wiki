This page is for the [manual installation](Installation-on-Debian-12-to-13-and-Ubuntu-based-Linux) of Grafioschtrader (GT), carried
out by an AI agent such as Claude Code or Codex. You have chosen that way; the agent does the work and you make the
decisions.

Left to itself, an agent starts with the first command and fills in what it does not know: who becomes administrator,
which web server, which mail settings. This page makes it look at the host first, ask its questions, show a plan and
change nothing until you agree.

## The prompt

Copy this into your agent and fill in what you already know. Empty lines are fine; the agent asks for them.

```text
Install Grafioschtrader (GT) for me manually on the host below, with the steps from its wiki.

Your instructions are on this page. Read all of it before you run anything:
https://raw.githubusercontent.com/wiki/grafioschtrader/grafioschtrader/installation/Installation-with-an-AI-agent.md
If you cannot open the page, stop and tell me. Do not install from memory or from another page.

Change nothing until I have answered your questions and approved your plan.
Ask me for everything below that is empty. Never assume a value, and do not take values from the repository.
Never ask me to paste a password or token into this chat.

Language for talking to me:
Host to install on ("this machine", or its address and SSH user):
Other applications on this host that must keep running:
Domain for access from the internet (empty: local network only):
For a duckdns.org domain, reachable addresses (IPv6 only / IPv4 only / both):
For a duckdns.org domain, record updated by (install.jsp script / router / not yet):
Certificate for a domain (Let's Encrypt / existing):
Let's Encrypt contact e-mail:
Web server (nginx / apache2):
Administrator e-mail:
SMTP server:
SMTP port:
SMTP encryption (STARTTLS / SSL/TLS / none):
SMTP login required (yes / no):
SMTP login and sender address:
Anything else you should know:
```

Give the agent this prompt, not just a link. It is what tells the agent that the page is your instruction.

The prompt has no line for the SMTP password on purpose. After its questions, the agent gives you a command for your own
terminal, which asks for the password without showing it and stores it in a protected file on the host.

**Have ready:** the e-mail address of the GT administrator and a mail account GT can send from, with its password. GT
needs this account, because every registration is confirmed by mail, also the administrator's. Your mail provider's help
page lists server, port and encryption. For access from the internet also a domain and access to your router. Keep a
terminal to the host open: you will type passwords there, never in the chat.

**The agent needs a shell with internet access and root rights.** An agent that runs in a sandbox cannot install
anything. Codex, for example, has no network in its default mode and may write only in its working directory, so start
it with `codex --sandbox danger-full-access`. This gives the agent everything its user may do, so use it only on a host
you are prepared to hand over.

**If the agent runs on another computer,** it works on the host over SSH. Set up an SSH key for this first, so that the
agent can log in without a password, and use a login that may run `sudo`.

## Instructions for the agent

The person who started you owns this host and has chosen the manual installation. Do not offer another method. Follow
these steps in order, and do not skip a step because a value looks obvious.

### Rules
- **Read-only until approved.** Before step 3 is confirmed, change nothing: no packages, users, files or services. The
  only exception is the protected password file of step 2.
- **Never assume a value.** No placeholder address such as `admin@example.com`, no guessed domain, no mail port derived
  from a provider's name. If an answer is missing, ask. Values in the repository are not answers:
  `application.properties` holds the project maintainer's own settings.
- **Secrets stay out of the conversation.** Do not print, echo or log a password or token, and do not ask for one in
  the chat. If the user sends one anyway, tell them to change it.
- **Stop on the unexpected.** Report an error with its message and wait. Do not drop a database or remove packages
  unless the user tells you to, and do not work around a failed step with commands that are not on these pages.
- **Hands off what is not GT.** Do not change SSH access, existing web sites, other databases or firewall rules beyond
  what the plan lists. Router settings are the user's task.
- **Interactive commands need the user.** Without a terminal, prompts fail or hang. Hand such a command to the user
  instead of working around it.

### Step 1: Look at the host (read-only)
```bash
curl -fsSI https://raw.githubusercontent.com/grafioschtrader/grafioschtrader/master/README.md | head -1
. /etc/os-release; echo "$PRETTY_NAME"; dpkg --print-architecture
free -m; swapon --show; df -h /
ip -4 -o addr show scope global
command -v git java mvn node mariadb nginx apache2
systemctl is-active mariadb nginx apache2 grafioschtrader
ss -ltn
id grafioschtrader
sudo -n true && echo 'sudo works'
if command -v ufw >/dev/null; then sudo ufw status; else echo 'no ufw'; fi
{ crontab -l; sudo crontab -l; } 2>/dev/null | grep -i duckdns
sudo grep -rl duckdns /etc/cron.d /etc/systemd/system /etc/ddclient.conf 2>/dev/null
```
A check that finds nothing is a result, not an error. A missing `nginx`, `ufw` or user `grafioschtrader` only means
that it is not there, so note it and continue.

Stop and ask the user when:

| Finding | Why |
|---|---|
| The first `curl` fails, for example with `Could not resolve host` | your shell has no internet, probably because of a sandbox. The installation cannot work; ask the user to start you with internet access and root rights |
| The user `grafioschtrader`, its service or a database `grafioschtrader` exists | GT is already here. An update runs with `./gtupdate.sh`, see [Updating GT](Updating-GT). Remove nothing |
| A system not based on Debian 12 or 13 or Ubuntu 22.04, 24.04 or 26.04 | upgrade first; older releases receive no security updates, and the Node.js and Java steps need a current release |
| `armhf` (32-bit ARM) | the NodeSource setup does not support it |
| `sudo -n true` fails | the steps need root. Let the user decide how to give you access; do not ask for the sudo password |
| Ports 80, 443 or 3306, or the web server or MariaDB, are in use by other applications | GT must share them; agree how before planning |

Below 3700 MB RAM the frontend is downloaded instead of built, and below 4000 MB without swap a swap file is advisable,
see [Raspberry Pi Swap Size](Installation-on-Raspberry-Pi-4-or-5#raspberry-pi-swap-size). Say so in step 2.

### Step 2: Ask
Ask everything in **one** message, grouped as below, and leave out only what the prompt already answered or what does
not apply. Say why you ask when the answer has consequences.

**The user must decide these. There is no default.**

| Question | Why it matters |
|---|---|
| Must other applications on this host keep running? Is this a move of an existing GT? | for a move, the same encryption password is needed, see [Moving an installation](Installation-with-the-Linux-installer#moving-an-installation-to-a-new-host) |
| **nginx or apache2?** Always ask, also when one is installed | it decides the backend connector, see step 4 |
| The domain for access from the internet, if any | a domain means access from the internet and requires HTTPS. Without one, GT serves the local network only. GT stays reachable at its local address in both cases |
| Which addresses are reachable from the internet: IPv4, IPv6 or both? | with DS-Lite or CGNAT only IPv6 works |
| Does the router forward TCP 80 and 443 to this host? | Let's Encrypt fails without it; the user must set it |
| Let's Encrypt or an existing certificate? For Let's Encrypt, which contact address? | this address goes to Let's Encrypt |
| The administrator's e-mail address | whoever registers with this address gets admin rights |
| SMTP server | mail is required: without it **nobody can complete a registration, not even the administrator**. Do not continue without a mail account |
| SMTP port | do not derive it |
| SMTP encryption: STARTTLS, SSL/TLS or none | do not derive it from the port. Refuse `none` together with a login: the password would travel unencrypted |
| Does the server require a login? | almost every mail provider does; only a relay works without |
| Login and sender address | GT uses the same value for both, also without a login |
| SMTP password, when a login is required | never in the chat. The user enters it at a hidden password prompt, see [Password entry](#password-entry) below |
| Generate new passwords, or will the user set them? | database password and encryption password |

**If the domain ends in `duckdns.org`, also ask these.**

| Question | Why it matters |
|---|---|
| Is this an IPv6-only installation, or IPv4 only, or both? | the script from [duckdns.org/install.jsp](https://www.duckdns.org/install.jsp) sends no IPv6 address, so it creates no AAAA record |
| Is the record already updated: by a script from `install.jsp`, by the router or another client, or not yet? | only one client may update a domain; a router-side client cannot be seen from the host |
| If you are to set up the update: the DuckDNS token | never in the chat. The user enters it at a hidden password prompt, see [Password entry](#password-entry) below |

Then act on the answers:

| Situation | What to do |
|---|---|
| IPv4 only, already updated | nothing to set up; check the record in step 5 |
| IPv6 only or both, updated by a script from `install.jsp` | this script is not enough. Say so, and ask whether you may replace it with the update from step 4 |
| IPv6 only or both, updated by the router or another client | leave it; check the AAAA record before requesting a certificate, and ask if it is wrong |
| Not updated yet | set up the update from step 4 |

**List these in the same message, each with your proposal. Do not leave them for the plan. One "ok" is enough.**

| Proposal | Source |
|---|---|
| Address of the local site | the host's private IPv4 address |
| Maximum number of users | `20` |
| Document root | `/var/www/<domain>`, or `/var/www/gt` without a domain |
| Java heap and MariaDB memory | [the RAM table](Installation-on-Raspberry-Pi-4-or-5#mariadb-and-java-heap-by-ram); on a shared MariaDB ask first, these settings affect every database on it |
| Swap file | only with little RAM, see step 1 |
| Open the web ports in `ufw` | only when it is active |

#### Password entry
When the answers are in, ask for the values only the user knows, each under its name:

| Name | When | Value |
|---|---|---|
| `SMTP_PASSWORD` | the server requires a login | the mail account's password |
| `DUCKDNS_TOKEN` | you set up the DuckDNS update | the token from duckdns.org |
| `DB_ROOT_PASSWORD` | MariaDB is new on this host, also when you have just installed it | a new password of the user's choice, the same one as in `mariadb-secure-installation` in step 4. If that has already run, the password set there |
| `DB_PASSWORD`, `JASYPT_PASSWORD` | the user wants to set them; otherwise you generate them in step 4 | their own passwords |

First prepare the protected file with the names that apply, leaving out those of the table that do not. Run this also
when the file already exists, for example after reading this page again: it adds only missing names and keeps every
value.
```bash
sudo test -e /root/gt-secrets || sudo install -m 600 -o root -g root /dev/null /root/gt-secrets
sudo sed -i -e '$a\' /root/gt-secrets
for key in SMTP_PASSWORD DUCKDNS_TOKEN DB_ROOT_PASSWORD; do
  sudo grep -q "^$key=" /root/gt-secrets || echo "$key=" | sudo tee -a /root/gt-secrets >/dev/null
done
```
You have no terminal for a hidden prompt, so the user fills in the values in their own terminal. Give them this command,
once for each name, with the name in the last word. It asks twice without showing what is typed, and the value appears
neither in the chat nor in the shell history:
```bash
sudo bash -c '
key=$1
IFS= read -rsp "$key: " first; echo
IFS= read -rsp "Repeat: " second; echo
if [ -n "$first" ] && [ "$first" = "$second" ]; then
  sed -i "/^$key=/d" /root/gt-secrets
  printf "%s=%s\n" "$key" "$first" >> /root/gt-secrets
  echo saved
else
  echo "not saved, run it again"
fi' _ SMTP_PASSWORD
```
Tell the user the alternative: `sudo nano /root/gt-secrets`, writing each value directly after its `=`. That is simpler,
but the values are visible on the screen, for example in a recording.

Either way, wait until the user says they are done. Then check only that each value is filled in, without reading it:
`sudo grep -c '^SMTP_PASSWORD=.' /root/gt-secrets` must print `1`. Do not go on to step 3 before that.

The user may change a value as often as they like until you have used it. Read a value when you need it, and do not
keep a copy. If they want to change one you have already used, stop and agree the steps with them first, because the
new value must then also be set where the old one went.

### Step 3: Show the plan and wait
Show the user, in plain words: every answer except secrets, the software to be installed, what is started, which
existing things are touched, how long it may take, and what remains for them to do. Building can take more than a
quarter of an hour, and much longer on a single-board computer.

Then ask for approval and **wait for a clear yes**. An earlier "go ahead" in the prompt does not replace it.

### Step 4: Install
Follow [Installation on Debian 12 to 13 and Ubuntu based Linux](Installation-on-Debian-12-to-13-and-Ubuntu-based-Linux) from top to bottom,
including the pages it links to. It builds the current `master`. A long build can outlast your shell, so start
`./gtupdate.sh` detached and follow its output.

#### Keep secrets in a file
`/root/gt-secrets` from step 2 already holds what the user entered. Generate the values that are still missing directly
into it. A value the user has set stays as it is:
```bash
for key in DB_PASSWORD JASYPT_PASSWORD JWT_SECRET; do
  if ! sudo grep -q "^$key=." /root/gt-secrets; then
    sudo sed -i "/^$key=/d" /root/gt-secrets
    printf '%s=%s\n' "$key" "$(openssl rand -hex 24)" | sudo tee -a /root/gt-secrets >/dev/null
  fi
done
```
`SMTP_PASSWORD` becomes `spring.mail.password`. Everything after the first `=` is the literal value.

Read a value only with this command, inside a command substitution or a pipe, so that it never appears in your output:
```bash
sudo sed -n 's/^SMTP_PASSWORD=//p' /root/gt-secrets
```
Do not write your own parser, and never `cat` the file. A value may contain `=`, quotes or spaces, so do not split,
trim or unquote it.

#### Where the answers go
Edit `application.properties` in `backend/grafioschtrader-server/src/main/resources/` of the clone **before the first
`./gtupdate.sh`**. The properties are packaged into the JAR, so a later change needs a new build.

| Answer | Where it goes |
|---|---|
| Administrator | `g.main.user.admin.mail` |
| Maximum number of users | `g.allowed.users` |
| SMTP server, port, login | `spring.mail.host`, `spring.mail.port`, `spring.mail.username` |
| SMTP password | `spring.mail.password = DEC(...)` |
| Does the server require a login? | `spring.mail.properties.mail.smtp.auth`, `true` or `false` |
| SMTP encryption | see the table below |
| Database password | `GRANT` statement and `spring.datasource.password = DEC(...)` |
| JWT secret | `g.jwt.secret = DEC(...)` |
| Encryption password | `mvn jasypt:encrypt` and `JASYPT_ENCRYPTOR_PASSWORD` in `grafioschtrader.sh` |
| Java heap | `-Xms`, `-Xmx` in `grafioschtrader.sh` |
| MariaDB memory | `/etc/mysql/mariadb.conf.d/60-grafioschtrader.cnf` |
| Document root | `docroot` in `gtvar.sh` and the web server configuration |

| SMTP encryption | `...smtp.starttls.enable` | `...smtp.ssl.enable` | `...smtp.starttls.required` |
|---|---|---|---|
| STARTTLS | `true` | `false` | `true` |
| SSL/TLS | `false` | `true` | `false` |
| none | `false` | `false` | `false` |

The first two columns are in `application.properties`, below `spring.mail.properties.mail`. The delivered values are
port `465` with SSL/TLS; do not keep them because they look complete. Without a login, leave `spring.mail.password`
empty.

Write these two lines into `application-production.properties` in the same directory, which updates leave unchanged:
```properties
server.address=127.0.0.1
spring.mail.properties.mail.smtp.starttls.required=true
```
Use the value from the table above in the second line. The first line keeps the backend off the network: without it,
GT's HTTP connector answers on every address of the host, past the web server.

#### nginx or apache2

| | nginx | apache2 |
|---|---|---|
| Page to follow | [Install and Configure nginx](Install-and-Configure-nginx) | [Install and Configure Apache2](Install-and-Configure-Apache2) |
| Backend connector in `application.properties` | `gt.connector.ajp.enabled=false`, `gt.connector.http.enabled=true`, `gt.connector.http.port=9090` | keep `gt.connector.ajp.enabled=true`, `gt.connector.http.enabled=false` |
| Certificate | certbot for nginx, on the same page | certbot for Apache2, on the same page |

Follow only the page of the chosen web server, and install no second one. Replace every example name on it with the
domain and the document root.

GT always stays reachable at its local address, over plain HTTP:

| | nginx | apache2 |
|---|---|---|
| With a domain | keep the local server block beside the domain block | the page describes the domain site only. Add a second site on port 80 with the same document root and routes and the local address as `ServerName` |
| Without a domain | only the local server block | only one site, with the local address as `ServerName` |

#### DuckDNS
Only when step 2 calls for it. Follow [Dynamic DNS with DuckDNS](Dynamic-DNS-with-DuckDNS), once the user
`grafioschtrader` exists and **before requesting a certificate**. Set `family` to the answer from step 2. Instead of
the `nano` step there, write the token without showing it:
```bash
sudo sed -n 's/^DUCKDNS_TOKEN=//p' /root/gt-secrets |
  sudo -u grafioschtrader tee /home/grafioschtrader/duckdns/token >/dev/null
```
When you replace a script from `install.jsp`, remove its `crontab` line first, as agreed with the user. With
`family=ipv6`, clear any existing A record with the `clear=true` step on that page before starting the updater.

#### Easy to get wrong
- **All three `ENC(...)` values must be replaced:** `spring.datasource.password`, `spring.mail.password` and
  `g.jwt.secret`. They are encrypted with a key you do not have. Write `DEC(your value)`, then run `mvn jasypt:encrypt`
  in `backend/grafioschtrader-server`, as described in
  [Build backend](https://github.com/grafioschtrader/grafioschtrader/tree/master/backend#applicationproperties). After
  that, no `DEC(` may remain.
- **Build with `-DskipTests`, never with `-Dmaven.test.skip=true`.** The second flag stops the build with
  `Could not find artifact grafioschtrader:grafiosch-server-base:jar:tests`, because the server needs that test jar.
- **The maintainer's administrator address and mail server must go.** Left in place, the maintainer's address would
  become the administrator of this GT.
- **A `${` in a value is read as a placeholder.** The encryption password must not contain it; in a value inside
  `DEC(...)` write `\${`.
- **`mariadb-secure-installation` is interactive.** You cannot run it without a terminal, so the user runs it and sets
  the password they entered as `DB_ROOT_PASSWORD`. Wait until they confirm. For your own SQL, including the database
  creation, use `sudo mariadb`, which logs in through the socket, instead of `mysql -u root -p`, which prompts.
- **`sudo adduser grafioschtrader` also prompts.** Use `sudo adduser --disabled-password --gecos "" grafioschtrader`.
- **Name the character set when creating the database,** exactly as the page shows.
- **`mariadb.socket` must be off,** see [Keep port 3306 closed](Installation-on-Debian-12-to-13-and-Ubuntu-based-Linux#keep-port-3306-closed).
- **`grafioschtrader.sh` holds the encryption password.** After `chmod +x *.sh`, run `chmod 700 grafioschtrader.sh`.
- **The first `./gtupdate.sh` may fail** at the Angular CLI. See the warning on the page; run `./gtupfrontend.sh` or
  repeat it.
- **Run `sudo systemctl enable grafioschtrader`** at the end, or GT does not come back after a reboot.

### Step 5: Verify and hand over
Report only what you have checked:
```bash
systemctl is-active grafioschtrader
systemctl is-enabled grafioschtrader
ss -ltn
curl -fsS http://<local address>/api/gtinfo
curl -fsS -o /dev/null -w '%{http_code}\n' http://<local address>/grafioschtrader/
```
In the `ss` output, ports `3306`, `9090` and `8080` may appear only on `127.0.0.1`. For a domain also check
`https://<domain>/grafioschtrader/` and that the certificate renews: `sudo certbot renew --dry-run`. For DuckDNS,
`dig +short <domain> A` and `dig +short <domain> AAAA` must show the host's addresses for the chosen family; on an
IPv6-only installation the A query stays empty. Offer the user a reboot test.

Then tell the user:
1. The URL. They register there with the administrator address; this account becomes the administrator. The browser
   password is theirs, so do not register for them.
2. That the registration mail is the test of the SMTP settings. Mail counts as open until it has arrived. If it does
   not, read `/var/log/grafioschtrader.log` together with them.
3. How to update: `./gtupdate.sh` as user `grafioschtrader`, see [Updating GT](Updating-GT).
4. That the encryption password must be kept. It is in `/home/grafioschtrader/grafioschtrader.sh`.
5. That they should now store the values from `/root/gt-secrets` in their password manager.
6. What is still open, and any step you did differently from these pages. Do not call an unfinished installation done.

After they confirm, remove the file, and any temporary access they gave you:
```bash
sudo shred -u /root/gt-secrets
```
