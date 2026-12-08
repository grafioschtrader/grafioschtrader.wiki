The Linux installer sets up a complete Grafioschtrader (GT) server on a fresh Debian or Ubuntu host: Java,
Maven, MariaDB, Node.js and the Angular build tools, the backend and frontend built from source, a systemd
service, a web server for the local network and — for a domain — TLS, plus the mail check. It asks its questions in
dialogs, shows the complete plan before it changes anything, and can be resumed after an interruption. It is the
recommended way for a classic installation; the [Docker deployment](Grafioschtrader-with-Docker)
is the alternative with containers.

This page describes how to run the installer. The structure of the resulting installation, where its files are and
how it differs from the [manual installation](Installation-on-Debian-12-to-13-and-Ubuntu-based-Linux) are explained in the user
manual under [Linux installer](https://grafioschtrader.github.io/gt-user-manual/en/intro/installationupdate/easyinstall/linuxinstaller/); [Easy installation](https://grafioschtrader.github.io/gt-user-manual/en/intro/installationupdate/easyinstall/) compares it with Docker.

## First steps

**What you need**
- A fresh host with Debian 12 or 13 or Ubuntu 24.04 or 26.04 (Raspberry Pi OS and Armbian on these bases are
  fine), `amd64` or `arm64`, with `systemd` and a user who may run `sudo`.
- At least 4 GB RAM is recommended. Smaller hosts work, see [Memory and swap](#memory-and-swap).
- A terminal of at least 80 × 24 characters, locally or over SSH.
- At hand: the e-mail address that will become the GT administrator, and the data of a mail account (SMTP host,
  port, login, password) that GT sends its registration mails from.
- For access from the internet additionally a domain name, see [Domain, DNS and TLS](#domain-dns-and-tls).
  Without one, GT is reachable in the local network over `http://<address of the host>/grafioschtrader/`.

**Download, check, install**
```bash
curl -fsSLO https://raw.githubusercontent.com/grafioschtrader/grafioschtrader/master/util/installer/gt-install.sh
# without curl: wget https://raw.githubusercontent.com/grafioschtrader/grafioschtrader/master/util/installer/gt-install.sh

sudo bash gt-install.sh --check    # read-only: what is there, what would be installed, what blocks
sudo bash gt-install.sh            # questions, plan, installation
```
The script must be saved as a file; `curl … | bash` is refused. `--check` changes nothing and can be run as often
as you like.

**Alternatively from the APT repository.** The package `grafioschtrader-installer` installs the same installer as
the command `gt-install`; every `sudo bash gt-install.sh …` on this page then reads `sudo gt-install …`. Enroll the
signed repository once and install the package (on a minimal Debian first `sudo apt install curl ca-certificates`):
```bash
sudo install -d -m 0755 /etc/apt/keyrings
sudo curl -fsSLo /etc/apt/keyrings/grafioschtrader.asc \
  https://grafioschtrader.github.io/grafioschtrader/apt/grafioschtrader-archive-keyring.asc
sudo tee /etc/apt/sources.list.d/grafioschtrader.sources > /dev/null <<'SOURCES'
Types: deb
URIs: https://grafioschtrader.github.io/grafioschtrader/apt
Suites: stable
Components: main
Signed-By: /etc/apt/keyrings/grafioschtrader.asc
SOURCES
sudo apt update
sudo apt install grafioschtrader-installer

sudo gt-install --check
sudo gt-install
```
`gpg --show-keys /etc/apt/keyrings/grafioschtrader.asc` must show the fingerprint
`E7CE 3038 730C DC85 EF13  851F 00AC 7AB8 2A78 7ABA`. The package only delivers the command: installing or upgrading
it starts nothing, and like the downloaded script it builds the current `master`. GT itself is still updated with
`gtupdate.sh`. Removing or purging the package leaves an installed GT, its database, configuration and journal
untouched. To unenroll, delete the two files and run `sudo apt update`.

**What happens**
1. The installer inventories the host and shows its report.
2. It asks the questions — mostly the proposal can be taken with *OK*. The administrator e-mail and the mail
   account have to be typed. New passwords (database, MariaDB root, encryption) can be typed twice or
   *generated*; a generated password is shown once — write it down.
3. It shows the summary and the action plan. Nothing has been changed until you choose *Install*.
4. A progress bar follows the steps. Above it, all steps are listed (`[x]` done, `[>]` running, `[ ]` pending)
   together with the minutes of the current step and of the whole run, followed by the path of the log being
   written and its last lines. To follow the whole log, run `sudo tail -f` on that path in a second terminal. The
   first build of frontend and backend takes several minutes on a PC and can take an hour on a single-board
   computer.
5. The result is shown and printed to the terminal again. `status=complete` means GT runs, the web server
   answers and the mail account was verified (and the test mail accepted, if one was requested).
6. Open the URL from the result and register with the administrator e-mail address; this account becomes the
   administrator.

If the run is interrupted (power, network, a failed step), start `sudo bash gt-install.sh` again: it continues
where it stopped, with the same answers and passwords.

## Supported systems

| Kind | Systems |
|---|---|
| Primary | Debian 12, Debian 13, Ubuntu 24.04, Ubuntu 26.04 on `amd64` and `arm64`, including Raspberry Pi OS and Armbian on these bases |
| Legacy (warning) | Ubuntu 22.04 on `amd64` and `arm64` |
| `armhf` (32-bit ARM) | any of the above; stays on Node.js 22 and is refused from 2027-04-30 |

Debian 10 and 11 are refused: their long-term support has ended, for Debian 11 on 2026-08-31, and their security
updates can no longer be installed. Upgrade such a host to Debian 12 or 13 first. An existing MariaDB server is used only from version 10.6 on; on a
host without MariaDB the installer installs the release's own package.

The installer never adopts or changes an existing GT installation: a classic installation keeps updating with
`./gtupdate.sh`, a Docker installation with `docker/update.sh`. A non-empty GT database blocks it as well.
Other applications on the host are respected: an existing Java, Node.js or MariaDB of other consumers stays in
place (GT gets its own isolated Node.js and, where needed, its own JDK and Maven under `/opt`), and existing
web sites keep working.

### Memory and swap
- Below **4000 MB RAM** without active swap the installer offers a 2 GiB swap file `/swapfile` (question `SWAP`)
  before the first build.
- Below **3700 MB RAM** the frontend is not built on the host but downloaded as `latest.tar.gz` from the GitHub
  release [Latest](https://github.com/grafioschtrader/grafioschtrader/releases/tag/Latest). That release is
  rebuilt on every frontend change on `master` and can therefore be slightly newer than the built backend.
- The Java heap (`JAVA_HEAP`) is proposed from the RAM size.

## The dialogs

The questions appear as full-screen dialogs when the terminal has at least 80 × 24 characters and `whiptail` is
installed (it is on Debian and Ubuntu). Otherwise — or with `--plain` — the same questions are asked line by line.
Dialog texts and buttons are German when `LANG` starts with `de`, English otherwise.

| Screen | Buttons |
|---|---|
| Inventory and compatibility report | *Continue* |
| DNS checklist, only for a domain | *Continue*, *Stop here* |
| One dialog per question, then the passwords | *OK*, *Back* |
| Summary and action plan | *Install*, *Cancel* |
| Progress bar with the step list, elapsed times, log path and the last lines of the log | — |
| Result | *OK* |

- *Back* returns to the previous question. Changing an earlier answer drops the answers that no longer apply and
  recomputes proposals that depended on it.
- *Esc* asks whether to abort; nothing confirmed so far is executed.
- An invalid value reopens the dialog with an explanation of the expected form.
- Long texts scroll with the arrow keys; **Tab** moves to the buttons.
- When the last dialog closes, everything shown — report, plan, progress output and result — is printed to the
  terminal, so it stays in the scrollback.

**Passwords.** New passwords — for the GT database, a newly installed MariaDB's root account and the encryption
(Jasypt) password — are entered twice without echo, or generated: choose *Generate a password* in the dialog, or
type `!generate` at the line prompt. A generated password has 24 letters and digits and is shown exactly once; it
never appears in a log, the plan or the result. Passwords of existing accounts, the SMTP password and a DuckDNS
token are entered once and can never be generated. An answers file cannot ask for a generated password; it
refuses `!generate` as a value. Keep the encryption password: GT needs it to read the encrypted
settings and stored API keys, for example when moving to a new host.

## The questions

Only the questions that apply are asked; the proposal comes from the host's inventory.

| Question | Meaning | Proposal |
|---|---|---|
| `DOMAIN` | public domain; empty for local network only | empty |
| `DNS_FAMILY` | address families reachable from the internet: `ipv4`, `ipv6` (DS-Lite/CGNAT), `both` | from the host's addresses |
| `DUCKDNS_UPDATER`, `DUCKDNS_TOKEN` | for `*.duckdns.org`: let this host update DuckDNS | `yes`, `no` when an updater already runs |
| `TLS_SOURCE` | `letsencrypt`, `existing` certificate, or a TLS-terminating `proxy` | from existing certificates and sites |
| `LETSENCRYPT_EMAIL`, `LETSENCRYPT_CERT_NAME` | for `letsencrypt`: contact address for Let's Encrypt; the certbot certificate (lineage) to reuse with its renewal, `-` requests a new one | —, a certbot certificate of this host that covers the domain |
| `TLS_CERT`, `TLS_KEY` | for `existing`: readable full-chain certificate file and its private key | a certificate file of this host that covers the domain |
| `TLS_PROXY_LISTEN`, `TLS_PROXY_FROM` | for `proxy`: local HTTP port the proxy connects to; the proxy's IP address, empty allows every source | first free port from `8081`, empty |
| `LAN_ADDRESS` | IPv4 address of this host for the local site | source address of the default route |
| `WEBSERVER` | `nginx`, `apache2`, or `none` (your own web server) | an installed nginx/Apache, else `nginx` |
| `VHOST_INCLUDE` | include GT's routes into an existing site of this host that already serves the domain | `no` |
| `BACKEND_PORT` | internal port used by the web server to reach Grafioschtrader (AJP with Apache) | first free port starting at `9090` |
| `BACKEND_HTTP_PORT` | only for `apache2`: additional loopback HTTP port for the WebSocket routes | `8080` |
| `ADMIN_EMAIL` | registration with this address becomes administrator | — |
| `ALLOWED_USERS` | maximum number of users | `20` |
| `SMTP_CONFIGURE`, `SMTP_HOST`, `SMTP_PORT`, `SMTP_AUTH`, `SMTP_USER`, `SMTP_SECURITY`, `SMTP_PASSWORD`, `SMTP_TEST` | mail account; `SMTP_USER` is login and sender address | port `587`, `starttls` for 587, `tls` for 465, test mail `yes` |
| `DB_PASSWORD`, `DB_ROOT_PASSWORD`, `JASYPT_PASSWORD` | database, MariaDB root (new for a new server, the current one for an existing server), encryption | — (type or generate) |
| `DB_REUSE_EMPTY` | only when an empty database `grafioschtrader` exists: use it; without `yes` the plan refuses | `no` |
| `BUFFER_POOL` | write `/etc/mysql/mariadb.conf.d/60-grafioschtrader.cnf` with buffer pool, temporary-table sizes and lock wait timeout for the RAM, as on [Installation on Raspberry Pi 4 or 5](Installation-on-Raspberry-Pi-4-or-5#mariadb-and-java-heap-by-ram); restarts MariaDB | `yes` when MariaDB is new or serves only GT |
| `JAVA_HEAP` | `-Xms… -Xmx…` | from the RAM |
| `DOCROOT` | document root of the web server | `/var/www/<domain>` or `/var/www/gt` |
| `TIMEZONE` | time zone for the first scheduling of GT's daily jobs | the host's time zone |
| `SWAP`, `NODE_REPLACE`, `FIREWALL_ALLOW` | swap file; replace instead of isolate a shared Node.js; open the web ports in an active ufw | `yes`, `no`, `yes` |

**Primary backend port.** The web server uses this port to forward requests to Grafioschtrader. The port is reachable
only from the same machine via `127.0.0.1` (loopback). Normally you can accept the suggested port. If `9090` is
already in use, the installer suggests another free port. In your browser, open the LAN URL or the public HTTPS URL
shown by the installer.

SSH is never opened or changed in ufw; router and other firewalls are your task.

## Domain, DNS and TLS

A domain always means HTTPS; the local site over HTTP stays available in addition. Before the domain questions
continue, a DNS checklist is shown:

- **DuckDNS with the installer's updater** (`DUCKDNS_UPDATER=yes`): create the account and subdomain on
  duckdns.org and have the token ready. The installer installs a systemd timer that updates the records every five
  minutes, waits until the domain resolves to this host and only then requests a certificate.
- **DuckDNS updated elsewhere** (router, other client — `DUCKDNS_UPDATER=no`) and **own domain**: the A record
  (IPv4) and/or AAAA records (IPv6) must already point to this host for the chosen address families. The installer
  checks them with `dig` and stops before requesting a certificate when they do not match.
- In every case the router must forward incoming **TCP 80 and 443** to this host. Port 80 is needed for Let's
  Encrypt's HTTP-01 validation and its renewals.

| `TLS_SOURCE` | Certificate | Renewal and reload |
|---|---|---|
| `letsencrypt` | requested by the installer with certbot (webroot), or an existing matching certbot certificate reused | certbot's timer renews; the installer's hook reloads the web server |
| `existing` | your files `TLS_CERT` / `TLS_KEY`, referenced, not copied | your own tool renews and reloads the web server |
| `proxy` | held by a TLS-terminating proxy in front of this host; GT is served over HTTP on `TLS_PROXY_LISTEN` | the proxy |

With `proxy`, the proxy must keep the `Host` header and overwrite `X-Forwarded-For` / `X-Forwarded-Proto` with the
real client address and protocol; `TLS_PROXY_FROM` restricts the site to that proxy's address and lets GT's login
lockout see the real client. When an existing site of this host already serves the domain, the installer can
include GT's routes into it (`VHOST_INCLUDE`) instead of creating its own site.

**A proxy on the same host**, such as Caddy owning ports 80 and 443, cannot share those ports with the installer's
nginx or Apache, whose local site needs port 80; the plan refuses that combination before changing anything. Choose
`WEBSERVER=none` with `TLS_SOURCE=proxy` instead. The installer then sets up no web server and writes the routes to
`/root/gt-install-webserver.conf`, starting with a Caddy snippet to put into your Caddyfile once:
```
(grafioschtrader) {
	...                       # as written by the installer
}

gt.example.org {
	import grafioschtrader
}

http://192.168.1.20 {          # the LAN address of this host
	import grafioschtrader
}
```
Caddy 2.5 or later keeps the `Host` header and replaces client-supplied forwarding headers by itself. After
`systemctl reload caddy`, run the installer again; it verifies the routes and completes.

## Modes and unattended installation

| Command | What it does |
|---|---|
| `sudo bash gt-install.sh --check` | read-only inventory and compatibility report |
| `sudo bash gt-install.sh --dry-run` | additionally asks the questions and shows the plan; no passwords, no changes |
| `sudo bash gt-install.sh --list-keys` | lists the keys an answers file needs on this fresh host; no terminal, no changes |
| `sudo bash gt-install.sh --prepare` | asks questions and passwords, checks existing database accounts, shows the plan; everything is discarded |
| `sudo bash gt-install.sh` | the full installation, or its resumption |
| `--install-core`, `--install-app`, `--install-web`, `--check-mail` | the individual stages, for diagnosis and special cases |
| `sudo bash gt-install.sh --uninstall` | removes the installation; database and packages stay unless asked, see below |
| `--plain` | line prompts instead of dialogs |
| `--answers FILE` | answers and passwords from a file |
| `--yes` | confirms the plan without asking |
| `--help` | usage, also without root |

**Unattended.** `sudo bash gt-install.sh --answers /root/gt-answers --yes` installs without any question. The file
must belong to root, have mode `600` and contain one `KEY=value` per line with the keys of the table above;
everything after the first `=` is taken literally (no quotes). Omitted keys take their proposal. A local-network
host needs at least:
```
ADMIN_EMAIL=admin@example.org
SMTP_HOST=smtp.example.org
SMTP_USER=gt@example.org
SMTP_PASSWORD=...
DB_ROOT_PASSWORD=...
DB_PASSWORD=...
JASYPT_PASSWORD=...
```
Add `TIMEZONE=Europe/Zurich` when the host has no time zone set, or `SMTP_CONFIGURE=no` instead of the SMTP lines.
The installer never changes or removes the file; delete it yourself afterwards.

**Checking an answers file.** Which keys apply depends on the host and on earlier answers: `TLS_SOURCE`, for
example, only with a `DOMAIN`. `sudo bash gt-install.sh --list-keys --answers /root/gt-answers` shows them for this
host without asking anything; without `--answers` it starts from the proposals. Each line names a key, its type,
its state and the value that would be used — never a password:

| State | Meaning |
|---|---|
| `set` | taken from the file |
| `default` | not in the file; the shown proposal applies |
| `missing` | not in the file and no proposal; add it |
| `invalid` | in the file, but not accepted |
| `not-applicable` | in the file, but not asked on this host with these answers; remove it |

It ends with exit code `0` when the file is complete. A refused file stops the installation with one line
`Answers file refused: …` that names the line number, the key and the reason — for example a missing secret, a key
that does not apply, a wrong owner or mode, or a Windows line ending — but never a value.

## Result, resumption and mail

The result is printed at the end and kept in `/var/lib/gt-install/result` (readable by root only):

| `status` | Meaning | Exit code |
|---|---|---|
| `complete` | backend, web server, TLS (or skipped for local network) and mail verified | `0` |
| `incomplete` | GT runs, but web, TLS or mail is still open; the result lists what to do | `10` |
| `failed` | backend or web failed | `1` |
| `blocked` | the host's state or configuration prevents continuing | `2` |

- **Resume** after any interruption by running `sudo bash gt-install.sh` again. Saved answers cannot be changed
  on resumption.
- **Mail skipped or SMTP settings wrong:** as long as the mail check has not passed, the SMTP answers can be set or
  corrected. Write the SMTP lines into an answers file (owner root, mode `600`) — for example the four lines
  `SMTP_CONFIGURE=yes`, `SMTP_HOST`, `SMTP_USER` and `SMTP_PASSWORD` from the example above; keys you leave out keep
  their saved value or take the usual proposal (port `587`, STARTTLS, test mail) — and run
  `sudo bash gt-install.sh --check-mail --answers /root/gt-answers`. The installer shows the mail settings before and
  after, asks you to type `change-mail`, then regenerates the mail settings, rebuilds and restarts GT and repeats the
  mail check; once it passes, the result becomes `complete`. Only `SMTP_*` answers can be changed this way; other
  answers in the file must equal the saved ones.
- **Logs:** `/var/lib/gt-install/app-build.log` (build), `/var/lib/gt-install/tls.log` (certbot),
  `/var/log/grafioschtrader.log` (application), and `nginx -t` / `journalctl -u nginx` for the web server.

After completion, every further run of the installer only shows the recorded result.

## After the installation

- **Updates** work as for every classic installation: as user `grafioschtrader` in `/home/grafioschtrader` run
  `./gtupdate.sh`, see [Updating GT](Updating-GT).
- **Your settings** belong in `application.properties`; an update saves it and merges it into the new template,
  keeping only keys the template still has. Keys of your own and `server.*` overrides belong in
  `application-production.properties`, which updates leave unchanged. Both are in
  `/home/grafioschtrader/build/grafioschtrader/backend/grafioschtrader-server/src/main/resources/`.
- Keep the generated launchers and the assigned time of the daily jobs.
- **AI assistants (MCP server)** are part of every installation; the installer asks nothing about them. The MCP
  server stays closed until the administrator sets the global parameters `gt.mcp.use` to `1` and
  `gt.mcp.public.base.url` to `https://<domain>`. The domain site and the include snippet already forward the two
  OAuth discovery documents `/.well-known/oauth-protected-resource` and `/.well-known/oauth-authorization-server`;
  how to check them is described in [Updating GT](Updating-GT#0390-web-server-routes-for-ai-assistants). The local
  site serves plain HTTP, so personal access tokens are refused there.

## Removing the installation

`sudo bash gt-install.sh --uninstall` removes what the installer itself set up, after showing a plan and asking for
the word `uninstall` (or `--yes`): the service, the service user `grafioschtrader` with its home, the frontend, the
own web sites or the include in your HTTPS site (your site returns to its state before the installation), a
certificate the installer requested, its DuckDNS updater, firewall rules, swap file, the MariaDB settings file and
the toolchains it placed under `/opt`. Before the web server is reloaded, its configuration must pass the test and
your other sites must answer as before; otherwise the removed web files are put back. A file you changed after the
installation is not touched; the result lists it. Other sites, foreign services and Java versions stay as they are.

The **database** and the **packages** stay unless you ask:
```
sudo bash gt-install.sh --uninstall --remove-database --remove-packages
```
- `--remove-database` first writes and verifies a dump to `/root/grafioschtrader-<date>.sql.gz`, then drops the
  database `grafioschtrader` and its account. It asks for the MariaDB root password when root cannot log in through
  the socket (also `DB_ROOT_PASSWORD` from `--answers FILE`) and for the word `delete-database`, even with `--yes`.
- `--remove-packages` purges exactly the packages the installer installed, and only if nothing else would go with
  them. A MariaDB or web server that existed before stays. Installations made before the installer recorded its
  packages cannot use this option.

The result is printed and kept in `/root/gt-uninstall-<date>.result`. An interrupted uninstall continues with the
same command; until it has finished, the installer's other modes refuse to run. A kept database blocks a new
installation on the same host, because the installer never takes over a non-empty database; restore your data from
the dump or from an export of your data instead. Removing the `grafioschtrader-installer` package never uninstalls.

## Changes the installer does not make

The installer installs; it does not convert an existing installation. These changes are made by hand.

### Installations completed before 0.39.0
They lack the two web server routes for AI assistants that sign in with OAuth. Add them by hand as described in
[Updating GT](Updating-GT#0390-web-server-routes-for-ai-assistants).

### Adding a domain to a local-network installation
The installer's local site is `/etc/nginx/sites-available/grafioschtrader` (nginx) or
`/etc/apache2/sites-available/grafioschtrader.conf` (Apache). Leave it in place and add a second site for the
domain:

1. Set the DNS records and the router forwarding for TCP 80 and 443 as described in
   [Domain, DNS and TLS](#domain-dns-and-tls); open `443/tcp` in ufw if it is active.
2. **nginx:** copy the local site to `/etc/nginx/sites-available/grafioschtrader-domain`, remove its first comment
   line, replace the `server_name` line with `server_name example.org www.example.org;`, link it into
   `sites-enabled`, then run
   `sudo nginx -t && sudo systemctl reload nginx`. Install `certbot python3-certbot-nginx` and run
   `sudo certbot --nginx -d example.org -d www.example.org`; certbot adds the HTTPS server block, the redirect and
   its renewal timer.
3. **Apache:** copy the local site to `/etc/apache2/sites-available/grafioschtrader-domain.conf`, set
   `ServerName example.org` and add `ServerAlias www.example.org`, `sudo a2ensite grafioschtrader-domain`,
   `sudo a2enmod ssl`, `sudo systemctl reload apache2`. Install `certbot python3-certbot-apache` and run
   `sudo certbot --apache -d example.org -d www.example.org`. In the HTTPS copy certbot creates
   (`grafioschtrader-domain-le-ssl.conf`) change `RequestHeader set X-Forwarded-Proto "http"` to `"https"`.
4. Check `https://example.org/grafioschtrader/`.

To switch to another TLS source later, replace the certificate lines of the domain site
(`ssl_certificate`/`ssl_certificate_key` or `SSLCertificateFile`/`SSLCertificateKeyFile`). For a TLS-terminating
proxy, serve the domain site over HTTP on a free port instead and add the proxy's address to
`g.security.login.trusted-proxies` (comma-separated, default `127.0.0.1,::1`) in
`application-production.properties`, then restart GT.

### Moving an installation to a new host
1. On the old host: stop GT (`sudo systemctl stop grafioschtrader`) and dump the database:
   `sudo mariadb-dump --single-transaction --routines --triggers grafioschtrader > gt.sql`. Note the encryption
   password from `/home/grafioschtrader/grafioschtrader.sh` (`JASYPT_ENCRYPTOR_PASSWORD`).
2. On the new host: install with the installer and type **the same encryption password** for `JASYPT_PASSWORD`;
   otherwise stored API keys of data providers cannot be decrypted and must be entered again.
3. On the new host: stop GT, replace the empty database with the dump and start GT again — the migrations bring it
   to the installed version:
   ```bash
   sudo systemctl stop grafioschtrader
   sudo mariadb -e "DROP DATABASE grafioschtrader; CREATE DATABASE grafioschtrader CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci"
   sudo mariadb grafioschtrader < gt.sql
   sudo systemctl start grafioschtrader
   ```
   The dump must not come from a newer GT version than the installed one.

## Limitations
- The SMTP login is also the sender address of GT's mails.
- Saved answers cannot be changed after the installation has started, except the SMTP answers until the mail check
  has passed (see above). Domain and TLS changes are made by hand.
- nginx configurations with wildcard or regex server names, dynamic includes, address-specific port-80 listeners
  or a shared port 80 without `default_server` are not changed automatically; the installer's report describes
  what to integrate by hand. `WEBSERVER=none` writes the proposed routes to `/root/gt-install-webserver.conf`.
- A new password that is literally `!generate` can only be entered in the dialogs; the line prompt generates one
  instead, and an answers file refuses it.
- The encryption password (`JASYPT_PASSWORD`) must not contain `${`; Spring would read it as a placeholder. Other
  passwords may contain any printable character.
- The installer does not run on Windows, macOS or non-systemd Linux; use Docker or the
  [manual installation](Installation-on-Debian-12-to-13-and-Ubuntu-based-Linux) there.
