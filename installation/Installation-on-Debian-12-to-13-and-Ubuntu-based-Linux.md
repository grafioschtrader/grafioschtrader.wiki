**We are grateful for your ideas, which simplify or improve this installation process.**

> **Use the [Linux installer](Installation-with-the-Linux-installer) instead.** On Debian 12/13 and Ubuntu
> 24.04/26.04 it performs every step of this page — and the web server, TLS and mail check — with a few
> answers, and it can be resumed. A
> **[Docker deployment](Grafioschtrader-with-Docker)**
> is the alternative with containers. The manual steps below are for anyone who wants full control over every
> component, on the systems listed under [Supported systems](#supported-systems). Where the installer's result
> differs from these steps, and why, is listed in the user manual under
> [Differences to the manual installation](https://grafioschtrader.github.io/gt-user-manual/en/intro/installationupdate/easyinstall/linuxinstaller/#differences-to-the-manual-installation).

> **Installing with an AI agent?** Follow [Installation with an AI agent](Installation-with-an-AI-agent) first. It
> holds the prompt for the user and the steps for the agent: inspect the host, ask, show a plan, then carry out this page. Several
> values on this page have to be decided by the user before the first command runs.

There is a series [YouTube videos](https://www.youtube.com/playlist?list=PLHbd4_zqbsPJZjoZktsKBQVx7JR_9AuGR) in German language showing the installation.

## Supported systems
This procedure applies to **Debian 12 and 13** and **Ubuntu 22.04, 24.04 and 26.04**, including Raspberry Pi OS and Armbian on these bases. The standard support of Ubuntu 22.04 ends in April 2027.

Debian 10 and 11 are no longer supported, because they receive no security updates from the Debian project any more. Upgrade such a host to Debian 12 or 13 before installing GT.

## What the target computer needs
For GT to deploy and run at all, the following software packages may still need to be installed.
+ Git
+ Java JDK 25
+ MariaDB 10.6+
+ Node.js 26 LTS, including npm; see [Install npm](#install-npm) for other Angular-compatible versions.
+ HTTP Server (Apache HTTP Server or nginx)

## Install Git
GT is downloaded as source code from GitHub during installation and then compiled and deployed. For this we need Git. This may already be installed on your system.

or install it as follows:
```
sudo apt update
# For Git, may already be installed
sudo apt install git
```
## Install Java JDK 25
Follow the instructions under [Install Java](Install-Java).

## Install Maven
To build the **backend**, **Maven** 3.8 or newer is needed. Install the package of the distribution and check its version:
```
sudo apt install maven
mvn -version
```
If `mvn -version` reports a version below 3.8, as the package of Ubuntu 22.04 does, follow the steps of "[Installing the Latest Release of Apache Maven](Installing-the-Latest-Release-of-Apache-Maven)" instead.

On Debian 12 the package will probably also install and activate Java 17. The manual installation of Maven avoids this. However, GT requires Java 25, see [Install Java](Install-Java).

## Install npm

npm is the package manager for the **frontend**; it is included in the NodeSource `nodejs` package. Angular CLI builds the frontend.

For Angular 22, use the latest **Node.js 26 LTS** release. Node.js 26 has been the active LTS line since 2026-10-28 and receives security updates until 2029-04-30. The [Angular compatibility table](https://angular.dev/reference/versions) lists `^22.22.3 || ^24.15.0 || ^26.0.0`, so an existing installation of one of the older lines can stay in place as long as it meets that minimum:

| Node.js line | Minimum for GT | Security updates until |
|---|---|---|
| 26 LTS (recommended) | 26.0.0 | 2029-04-30 |
| 24 LTS | 24.15.0 | 2028-04-30 |
| 22 LTS | 22.22.3 | 2027-04-30 |

### Why not the package of the distribution
A plain `sudo apt install nodejs npm` without an additional package source installs the version of the distribution. As of 2026-12-18, **each of them is too old for Angular 22**:

| System | `nodejs` from the distribution | Usable for GT |
|---|---|---|
| Debian 12 | 18.20.4 | no |
| Debian 13 | 20.19.2 | no |
| Ubuntu 22.04 | 12.22.9 | no |
| Ubuntu 24.04 | 18.19.1 | no |
| Ubuntu 26.04 | 22.22.1 | no, 22.22.3 is required |

The following command shows what APT would install on your system, without installing anything. Look at the line `Candidate:`.

```sh
apt-cache policy nodejs
```

### Install Node.js from NodeSource
Configure the [NodeSource](https://github.com/nodesource/distributions) 26.x repository and install Node.js through APT. This procedure supports `amd64` and `arm64`, including the Radxa ROCK 4C+ and Raspberry Pi with a 64-bit operating system. The NodeSource 26 setup script does not support `armhf` (32-bit ARM).

```sh
sudo apt-get update
sudo apt-get install -y ca-certificates curl
curl -fsSL https://deb.nodesource.com/setup_26.x -o nodesource_setup_26.sh && \
  sudo bash nodesource_setup_26.sh
sudo apt-get install -y nodejs
node --version
npm --version
```

Check that `node --version` reports **v26.x** before continuing. Updates within Node.js 26 are subsequently installed through APT. Do not run a separate `apt install npm`: npm is already included in the NodeSource package.

The same commands move an existing NodeSource installation of Node.js 22 or 24 to 26. Node.js is replaced for the whole system, so check first whether other applications on the host depend on the older version.

The GT shell scripts call `ng` directly, so install the global CLI for **Angular 22**:

```sh
sudo npm install -g @angular/cli@22
ng version
```

The project's own Angular dependencies are installed later by `npm ci` in `frontend`, using `package-lock.json`.

If an `Unsupported engine` warning appears, check the active executables and the versions required by the package named in the warning:

```sh
command -v node
command -v npm
node --version
npm --version
apt-cache policy nodejs
```

A Node.js installation from `n`, `nvm` or `/usr/local/bin` can take precedence over `/usr/bin/node`. Correct the active installation or PATH, then retry with the supported Node.js version. Do not use `n stable` as a generic repair: it can switch to another major Node.js version and bypass the APT-managed installation.

## Create an user grafioschtrader
In my a case I created a user **grafioschtrader** where I going to clone the repository of grafioschtrader.
```
sudo adduser grafioschtrader
```
## Install MariaDB and create Database
Maybe MariaDB is already installed on your system otherwise we will install it with the following command:
```
sudo apt-get install mariadb-client mariadb-server
```
After installing MariaDB, be sure to set the root password.
```
# Up to Debian 12.
sudo mysql_secure_installation
# With Debian 13 and higher
sudo mariadb-secure-installation
```
### Keep port 3306 closed
Debian's `mariadb-server` package may also enable the systemd unit `mariadb.socket`. It listens on port 3306 on every address and thereby bypasses `bind-address = 127.0.0.1`, so the database would be reachable from the network. GT connects locally and does not need it. On a MariaDB you installed for GT, switch it off, as the [Linux installer](Installation-with-the-Linux-installer) does:
```
sudo systemctl disable --now mariadb.socket
sudo systemctl restart mariadb
ss -ltn | grep 3306
```
The output must show only `127.0.0.1:3306`. If other applications on the host use this MariaDB over the network, ask whoever runs them first.
### MariaDB 11.5 and later (Debian 13, Raspberry Pi OS Trixie)
Check the installed version first:
```
mariadb --version
```
From MariaDB 11.5 on, `utf8mb3` and `utf8mb4` default to the `uca1400_ai_ci` collations instead of `general_ci`. GT expects `general_ci` throughout. **Up to and including GT 0.37.3** the first start on such a server stops in Flyway with:
```
Failed to execute script V0_36_3__gt_import_platform_calendar_index_scope_and_rule_sets.sql
Illegal mix of collations (utf8mb3_uca1400_ai_ci,IMPLICIT) and (utf8mb3_general_ci,IMPLICIT) for operation '='
```
To prevent this, add the following line to the `[mysqld]` section of `/etc/mysql/my.cnf` **before GT is started for the first time** (create the section at the end of the file if it does not exist yet):
```
[mysqld]
loose-character_set_collations=utf8mb3=utf8mb3_general_ci,utf8mb4=utf8mb4_general_ci
```
The `loose-` prefix matters: MariaDB before 11.2 does not know this variable and would otherwise refuse to start. Restart MariaDB and check the setting:
```
sudo systemctl restart mariadb
sudo mariadb -e "SELECT VERSION(), @@global.character_set_collations"
```
The second column must show the two `general_ci` mappings.

Later GT releases set this mapping themselves on each of their database connections, so the line is then no longer required; leaving it in `my.cnf` does no harm.

**If the first start has already failed with the error above**, the database cannot be repaired, because the tables created so far already carry the wrong collation. Add the line as described, restart MariaDB, then drop the database and create it again as shown in the next section (the grant remains in place):
```
sudo mariadb -e "DROP DATABASE grafioschtrader; CREATE DATABASE grafioschtrader CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci"
```
After GT has started successfully, the following query must return no rows:
```
SELECT table_name, column_name, collation_name FROM information_schema.columns
 WHERE table_schema = 'grafioschtrader' AND collation_name LIKE '%uca1400%';
```
### Create database for grafioschtrader
Create a database for grafioschtrader as follows. The password 'YOUR_DB_PASSWORD' should match the property **spring.datasource.username** in **application.properties**.
```
mysql -u root -p -e "CREATE DATABASE grafioschtrader CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci; GRANT ALL PRIVILEGES ON grafioschtrader.* TO grafioschtrader@localhost IDENTIFIED BY 'YOUR_DB_PASSWORD'"
```
Always name the character set and collation explicitly. On MariaDB 11.5 and later the database would otherwise receive a `uca1400_ai_ci` default (see the section above).
#### Optimize MariaDB
Set GT's MariaDB values for your RAM in `/etc/mysql/mariadb.conf.d/60-grafioschtrader.cnf` as described in [MariaDB and Java heap by RAM](Installation-on-Raspberry-Pi-4-or-5#mariadb-and-java-heap-by-ram); the Linux installer writes the same file.

## Install and configure HTTP Server
You can use either **Apache2** or **nginx** as HTTP server. Choose one of the following options:
- [Install and Configure Apache2](Install-and-Configure-Apache2)
- [Install and Configure nginx](Install-and-Configure-nginx)

### Domain Name for your HTTP Server
A domain name and TLS certificate is needed if you want to access GT outside a local network. If you don't have one, a recommend a free dynamic DNS provider. I used [Duck DNS](//www.duckdns.org/) on a Raspberry PI 4 with [Let's Encrypt](https://letsencrypt.org/) and it works as expected.

## Create frontend and backend
The installation can be done manually or with [scripts](//github.com/grafioschtrader/grafioschtrader/tree/master/util/shellscripts), in both ways you need to be aware of the directory structure.
The backend artifact named **grafioschtrader-server-X.XX.X.jar** is placed in **home directory** of **grafioschtrader**.
The webserver directory structure of deployed **frontend** will look as follow, when **example** is the **DocumentRoot**:
```
example
│   favicon.ico
│   index.html    
└───grafioschtrader
│   │   index.html
│   │   ...
|   └───assets
```
In our example we used **grafioschtrader** as **base-href** and **deploy-url**.

### Clone GT
Change to user **grafioschtrader** and follow this steps:
```
mkdir build
cd build
git clone https://github.com/grafioschtrader/grafioschtrader.git
```
### Copy shell scripts
In this documentation we will follow the path of a shell script installation. Execute the follow:
```
cd
cp ~/build/grafioschtrader/util/shellscripts/*.sh .
chmod +x *.sh
```
### Create backend artifacts
Follow the steps of [Build backend](//github.com/grafioschtrader/grafioschtrader/tree/master/backend) at least to section **GT dependencies**. If the [scripts](//github.com/grafioschtrader/grafioschtrader/tree/master/util/shellscripts) are going to be used follow the instruction over there and continue with section **Create startup of grafioschtrader**.

#### Configure the mail account
GT sends its registration mails through a mail account. Without one, nobody can complete a registration, not even the administrator. Set the account in `backend/grafioschtrader-server/src/main/resources/application.properties` of your clone, before you run `mvn jasypt:encrypt` and before the first build, because the properties are packaged into the JAR. The delivered values belong to the project's own server, so replace them all. Your mail provider's help page lists server, port and encryption.
```properties
spring.mail.host=smtp.example.org
spring.mail.port=587
# Login and sender address of GT's mails, also without a login
spring.mail.username=gt@example.org
spring.mail.password=DEC(YOUR_SMTP_PASSWORD)
# false when the server requires no login; then leave spring.mail.password empty
spring.mail.properties.mail.smtp.auth=true
```
The encryption is set by these properties, of which the last one belongs into `application-production.properties` in the same directory:

| Encryption | `spring.mail.properties.mail.smtp.starttls.enable` | `spring.mail.properties.mail.smtp.ssl.enable` | `spring.mail.properties.mail.smtp.starttls.required` |
|---|---|---|---|
| STARTTLS, usually port 587 | `true` | `false` | `true` |
| SSL/TLS, usually port 465 | `false` | `true` | `false` |
| none, only for a relay without login | `false` | `false` | `false` |

`starttls.required` makes GT refuse to send when the server does not offer encryption, instead of falling back to an unencrypted connection.

#### Keep the backend off the network
Add this line to `application-production.properties` as well. Updates leave this file unchanged:
```properties
server.address=127.0.0.1
```
Without it, GT's HTTP connector, which nginx uses, answers on every address of the host and can be reached past the web server. After the first start, check it with `ss -ltn`: ports `9090` and `8080` may appear only on `127.0.0.1`.

#### Modifiy some scripts
Please change **YOUR_Jasypt_PASSWORD** with your password in the startup file `grafioschtrader.sh`. The arguments **-Xms** and **Xmx** should be changed to available memory of your system, the following values in the script may be good for a 8GB system:
```
#!/bin/sh
export JASYPT_ENCRYPTOR_PASSWORD=YOUR_Jasypt_PASSWORD
java -Xms512m -Xmx2048m -Duser.language=en -jar /home/grafioschtrader/grafioschtrader-server-*.jar >> /var/log/grafioschtrader.log
```
The pattern of script expecting only one version of grafioschtrader jar in the home directory.
The file `gtvar.sh`should must be adjusted to your needs:
```
# DocumentRoot is the same as it is defined in the configuration of the http server
export docroot=/var/www/example
# Directory where grafioschtrader get its clone 
export builddir=~/build
# Directory where grafioschtrader is placed inside docroot
export basehref=grafioschtrader/
```
If Java 25 has not been installed for system-wide use, a user-specific adaptation for Java must be made, see [Java only for GT user](Install-Java).

### Create a Systemd Service
Create a **Systemd Service** with `sudo nano /etc/systemd/system/grafioschtrader.service` and copy the following content into:
```
[Unit]
Description=Grafioschtrader
After=network.target

[Service]
User=grafioschtrader
ExecStart=/home/grafioschtrader/grafioschtrader.sh
Type=simple

[Install]
WantedBy=multi-user.target
```
The next thing to do is start the application service, but first, reload systemd so that it knows of the new application added.
```
sudo systemctl daemon-reload
```

### Allow user "grafioschtrader" stop and start grafioschtrader.service
Create and edit the file `sudo nano /etc/sudoers.d/grafioschtrader` copy the following content:
```
Cmnd_Alias MYSERVICE = \
    /bin/systemctl stop grafioschtrader.service, \
    /bin/systemctl start grafioschtrader.service

grafioschtrader ALL = (root) NOPASSWD: MYSERVICE    
```

### Building and distribute GT artifacts
Now everything is prepared for building GT and distribute it. The script `installroot.sh` will change the owner of the grafioschtrader log file and also of the document root, otherwise build and execution of GT would fail. Execute the follow:
```
sudo ./installroot.sh
./gtupdate.sh
```
The execution of `./gtupdate.sh` can take a few minutes but also more than a quarter of an hour, depending on the performance of your system. It will to every thing which is needed for an installation. 

> :warning: **The first execution of ./gtupdate.sh** may fail. Since the Angular CLI makes one or more queries in the terminal when first called. The first creation of the frontend with `./gtupdate.sh` may fail. In this case you can run `./gtupfrontend.sh` or repeat `./gtupdate.sh` again. The failure can be detected if the "$docroot/$basehref" directory contains no `index.html`.

- Depending on the size of the physical memory, the frontend and backend are built in parallel or sequentially. If possible, the system should have 4GB RAM of free memory for the creation of the frontend. The construction of the backend is less demanding regarding the size of the RAM.  If the RAM is less than 3700MB, the latest frontend is obtained from GitHub. Thereby [actions](//github.com/grafioschtrader/grafioschtrader/actions) is used, which means the frontend was created by GitHub. 
- The shell scripts `gtup{front,back}*.sh` also get an update with the execution of `./gtupdate.sh`. Therefore, you should not change them or modify the `./gtupdate.sh` script so that this update is no longer performed.

### Check Systemd is running
Since shell script `gtupdate.sh` starts grafioschtrader back end we should check it.  To check the status, use:
```
 systemctl status grafioschtrader.service
```
It should state an active or running state. If the status check is not successful, the log file ```/var/log/grafioschtrader.log``` may help.

Finally, use the enable command to ensure that the service starts whenever the system boots:
```
sudo systemctl enable grafioschtrader
```

### If a dynamic DNS is used
If you use a dynamic DNS with a corresponding provider, there are various aspects to consider. We can only give you a hint regarding DuckDNS here.
#### DuckDNS
Only one client may update a domain. If your router or another client already does it, skip this section. Which update you need depends on the addresses that are reachable from the internet:

| Reachable | Update |
|---|---|
| IPv4 only | the `linux cron` script from [duckdns.org/install.jsp](https://www.duckdns.org/install.jsp), or the script below with `family=ipv4` |
| IPv6 only (DS-Lite, CGNAT), or IPv4 and IPv6 | the script below with `family=ipv6` or `family=both`. The script from `install.jsp` sends no IPv6 address, so the domain gets no AAAA record |

With `family=ipv6`, an A record left by an earlier update is not removed. Delete it on duckdns.org, otherwise clients and Let's Encrypt may try that address.

The script publishes the stable global IPv6 address of the interface with the default route. It does not publish a temporary privacy address, which is often the first one that `ip addr` lists and changes about once a day. The token stays in its own protected file and never appears in a command line or log. Requests go over IPv4, because `www.duckdns.org` has no IPv6 address. As user **grafioschtrader**, create the directory and the token file:
```
mkdir -m 700 ~/duckdns
install -m 600 /dev/null ~/duckdns/token
nano ~/duckdns/token
```
Create `~/duckdns/duck.sh` with the following content, set `domains` to your subdomain without `.duckdns.org` and `family` to `ipv4`, `ipv6` or `both`, then run `chmod 700 ~/duckdns/duck.sh`:
```bash
#!/bin/bash
set -uo pipefail
umask 077
dir=/home/grafioschtrader/duckdns domains=example family=ipv6
log() {
  printf '%s %s\n' "$(date -u +%Y-%m-%dT%H:%M:%SZ)" "$1" >> "$dir/duck.log"
  if (( $(wc -l < "$dir/duck.log") > 2000 )); then
    tail -n 1000 "$dir/duck.log" > "$dir/duck.log.new" && mv -f "$dir/duck.log.new" "$dir/duck.log"
  fi
}
token=$(< "$dir/token") || { log 'KO token file unreadable'; exit 2; }
if [[ ! "$token" =~ ^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$ ]]; then
  log 'KO token file invalid'
  exit 2
fi
ipv6=''
if [[ "$family" != ipv4 ]]; then
  # A delegated prefix changes, so the stable global address is read again on every run.
  interface=$(ip -6 route show default | awk '{for (i = 1; i < NF; i++) if ($i == "dev") {print $(i + 1); exit}}')
  if [[ -n "$interface" ]]; then
    ipv6=$(ip -6 addr show dev "$interface" scope global -temporary -deprecated |
      awk '$1 == "inet6" && $2 !~ /^(f[cd]|fe[89ab])/ {sub(/\/.*/, "", $2); print $2; exit}')
  fi
  [[ "$ipv6" =~ ^[0-9a-f:]+$ ]] || { log 'KO no stable global IPv6 address'; exit 3; }
fi
config=$(mktemp "$dir/.curl.XXXXXX") || exit 2
trap 'rm -f -- "$config"' EXIT
printf 'url = "https://www.duckdns.org/update?domains=%s&token=%s&ip=&ipv6=%s"\n' "$domains" "$token" "$ipv6" \
  > "$config"
answer=$(curl -4 --proto '=https' --tlsv1.2 -fsS --connect-timeout 10 --max-time 30 -K "$config" \
  2>/dev/null) || { log "KO curl exit $?"; exit 2; }
if [[ "$answer" == OK ]]; then log OK; exit 0; fi
log 'KO rejected by DuckDNS'
exit 1
```
Run it every five minutes with a systemd timer, as the [Linux installer](Installation-with-the-Linux-installer) does. Create `/etc/systemd/system/grafioschtrader-duckdns.service`:
```
[Unit]
Description=Grafioschtrader DuckDNS update
Wants=network-online.target
After=network-online.target

[Service]
Type=oneshot
User=grafioschtrader
ExecStart=/home/grafioschtrader/duckdns/duck.sh
```
and `/etc/systemd/system/grafioschtrader-duckdns.timer`:
```
[Unit]
Description=Grafioschtrader DuckDNS update every five minutes

[Timer]
OnCalendar=*:0/5
RandomizedDelaySec=120
OnBootSec=1min
AccuracySec=1s

[Install]
WantedBy=timers.target
```
Update once and check the result. `duck.log` must end with `OK`, and the domain must show this host's addresses before you request a certificate:
```
sudo systemctl daemon-reload
sudo systemctl start grafioschtrader-duckdns.service
sudo tail -n 1 /home/grafioschtrader/duckdns/duck.log
dig +short example.duckdns.org A
dig +short example.duckdns.org AAAA
sudo systemctl enable --now grafioschtrader-duckdns.timer
```
`KO rejected by DuckDNS` means a wrong token or subdomain. `dig` is in the package `bind9-dnsutils`.

### Get a SSL certificate
**HTTPS** is required outside a local network, since GT works with a token and does implements its own login process. The port **443** must be open in the **firewall** or **router** to install and operate well. [Let's Encrypt](https://letsencrypt.org/) provides you with a free TLS certificate if your domain does not have one.

For detailed Let's Encrypt installation instructions, see:
- [Install and Configure Apache2](Install-and-Configure-Apache2#install-lets-encrypt-certbot-for-apache2)
- [Install and Configure nginx](Install-and-Configure-nginx#install-lets-encrypt-certbot-for-nginx)
