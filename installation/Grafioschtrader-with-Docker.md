Grafioschtrader can run as a Docker Compose application on a Linux server, including a Raspberry Pi
with a 64-bit operating system. The stack contains MariaDB, the backend and Caddy, which serves the
frontend and obtains HTTPS certificates. A DuckDNS updater is optional.

This page is the starting point for a Docker installation: it covers installation, the network connection,
updates and removal. Two further documents go deeper:

- The user manual explains under [Docker Architecture](https://grafioschtrader.github.io/gt-user-manual/en/intro/installationupdate/easyinstall/dockerarchitecture/)
  which containers run, how they communicate and where configuration and data are stored.
  [Easy installation](https://grafioschtrader.github.io/gt-user-manual/en/intro/installationupdate/easyinstall/)
  compares Docker with the Linux installer.
- The [Docker README](https://github.com/grafioschtrader/grafioschtrader/blob/master/docker/README.md) is the
  complete reference: settings, memory sizing, IPv6, AI assistants, importing personal data, backups and
  troubleshooting.

**On a Mac or a Windows PC** Grafioschtrader also runs with Docker Desktop, set up with one command and
updated, backed up and restored by double-clicking a launcher. It is reachable from that computer only and
brings prices up to date only while the computer is awake, so it suits trying Grafioschtrader with your own
data or a single user whose computer runs on most days; for permanent use a Raspberry Pi or another small
Linux host remains the recommendation. The setup commands and the limitations are in the README under
[macOS and Windows (Docker Desktop)](https://github.com/grafioschtrader/grafioschtrader/blob/master/docker/README.md#macos-and-windows-docker-desktop).

## Prerequisites

- A 64-bit Linux host (x86-64 or ARM64) with [Docker Engine](https://docs.docker.com/engine/install/) and the
  Compose plugin. On a fresh system, [bootstrap.sh](#install-on-a-fresh-system) installs them for you. The
  installer relies on `docker compose up --wait --wait-timeout`, which current Compose versions provide.
- Docker 27 or newer if the host has IPv6 and the containers should use it as well (see
  [Check connectivity](#check-connectivity)).
- About 2 GB RAM or more. The installer sizes Java and MariaDB to the available memory.

## Install on a fresh system

On Debian 12 or 13, Ubuntu 22.04, 24.04 or 26.04 or Raspberry Pi OS 64-bit based on Debian 12 or 13, two commands
are enough, also with an image freshly written by Raspberry Pi Imager:

```bash
curl -fsSLO https://raw.githubusercontent.com/grafioschtrader/grafioschtrader/master/docker/bootstrap.sh
sudo bash bootstrap.sh
```

`bootstrap.sh` installs Docker from Docker's package repository, creates the user `grafioschtrader`, downloads
the installation files and starts the installer as this user. The installer's questions are explained under
[Install](#install).

If `curl` is missing, run `sudo apt install -y curl` first. If you are logged in as `root` on a system without
`sudo`, start the script with `bash bootstrap.sh`. The script can be run again safely: what already exists is
kept. If packages that conflict with Docker Engine are installed, such as `docker.io`, it stops and names them
without removing anything, because they may belong to another application.

On any other release `bootstrap.sh` stops before it changes the system, because releases out of support, such as
Debian 10 and 11, receive no security updates. Upgrade such a host first. On Ubuntu 22.04 the script warns that
standard support ends in April 2027 and continues.

## Install Docker by hand

Follow this section if you prefer to see each step or if `bootstrap.sh` does not support your system. Skip it
if `docker compose version` already prints a version.

The commands are the same for Debian 12 and 13, Ubuntu 22.04, 24.04 and 26.04 and Raspberry Pi OS 64-bit,
including images written with Raspberry Pi Imager. Other distributions, for example Fedora,
are covered by [Docker's installation guides](https://docs.docker.com/engine/install/).

First check that the system is 64-bit. The command must print `arm64` or `amd64`, because Grafioschtrader
publishes no images for 32-bit systems:

```bash
dpkg --print-architecture
```

Then install Docker from Docker's own package repository. This step needs root rights, so run it as a user
who may use `sudo`. If you are logged in as `root` on a system without `sudo`, run `apt install sudo` first.
Paste the block as a whole:

```bash
sudo apt update
sudo apt install -y ca-certificates curl git
. /etc/os-release
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL "https://download.docker.com/linux/$ID/gpg" -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/$ID
Suites: ${UBUNTU_CODENAME:-$VERSION_CODENAME}
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

Verify the installation:

```bash
sudo docker compose version
sudo docker run --rm hello-world
```

Do not use the `docker.io` package of the distribution instead: Debian 13 ships Docker 26, which is too old
to give the containers IPv6.

On a Raspberry Pi, `docker info` reports `No memory limit support` and `No swap limit support`. This does not
affect Grafioschtrader, because the stack sets no container memory limits.

## Install

`bootstrap.sh` carries out these steps for you. Follow them by hand when Docker is already installed.

Only Docker needs root rights. Grafioschtrader itself is best installed under its own user
`grafioschtrader`, which needs neither a password nor `sudo`, only membership in the `docker` group. Create
the user once Docker is installed and switch to it:

```bash
sudo useradd -m -s /bin/bash -G docker grafioschtrader
sudo -iu grafioschtrader
```

Members of the `docker` group effectively have root rights on the host, so do not give this user a password
it does not need. Then run the installation as this user:

```bash
git clone --depth 1 https://github.com/grafioschtrader/grafioschtrader.git
cd grafioschtrader/docker
bash install.sh
```

The installer asks for:

| Question | Meaning |
|---|---|
| Domain (optional) | With a domain, Caddy obtains a Let's Encrypt certificate and GT runs over HTTPS. Without one, GT runs over plain HTTP in the local network. |
| LAN address (only with a domain) | Additionally serves GT over plain HTTP at this LAN address, e.g. `http://192.168.1.20/grafioschtrader/`. Default is the host's first private address; `-` for none, which is also the default on a host without a private address. Requests to it, including the login, are unencrypted. |
| DuckDNS updater (optional) | Keeps a DuckDNS domain pointed at this host; see below. |
| Host ports (only if 80/443 are taken) | Without a domain, GT can be published on other ports such as `8080`. With a domain, 80 and 443 must be free. |
| Administrator email | The user who registers with this address receives admin rights. |
| SMTP | Registration sends a confirmation email; without SMTP, new users cannot complete registration. |
| Maximum number of users | Default 20. |

The installer generates the database passwords and the JWT secret and writes everything to `.env`. Jasypt is
not used. It then starts the stack and waits up to 30 minutes until the database migrations have finished.

Afterwards open `https://<domain>/grafioschtrader/`, or without a domain `http://<host-ip>/grafioschtrader/`,
and register with the administrator email. The domain must reach this host before Caddy can obtain a
certificate.

Running `bash install.sh` again offers to keep the existing `.env` and just (re)start; the passwords are kept
also when reconfiguring, because the database volume depends on them.

## HTTPS with Let's Encrypt

You do not need a Let's Encrypt account, and you do not request or install a certificate yourself. Enter a domain
in the installer, for example `myhost.duckdns.org`. Caddy then obtains a free certificate when the stack starts,
renews it automatically and redirects HTTP to HTTPS. Without a domain there is no certificate and GT runs over
plain HTTP in the local network.

The domain alone is not enough, because Let's Encrypt checks over the internet that it belongs to your server:

- The domain's A record (IPv4) or AAAA record (IPv6) points to the public address of this server.
- TCP ports 80 and 443 can be reached from the internet. With IPv4 this usually means port forwarding in the
  router, with IPv6 an allowance in the router's firewall for the server's address. See
  [DuckDNS](#duckdns-ipv4nat-ipv6-only-or-both) for the details.
- Ports 80 and 443 are free on this server. Let's Encrypt cannot be used with other ports.

**If the certificate cannot be obtained**, the installation still finishes and the containers run, but
`https://<domain>/` does not work. The reason is in the log of the web server:

```bash
docker compose logs web
```

There is no need to install again. Once DNS and the router are correct, Caddy gets the certificate by itself: it
keeps trying for up to 30 days, with at most one day between attempts. If Let's Encrypt refuses, Caddy tries
ZeroSSL, a second free certificate authority.

Certificates are kept in the Docker volume `caddy_data`, so updates and restarts do not touch them. A new
installation on the same domain, or `uninstall.sh --purge`, requests a new one. Let's Encrypt issues at most
[5 certificates for the same domain every 7 days](https://letsencrypt.org/docs/rate-limits/), which matters if you
reinstall repeatedly.

## VPS and other domains

The installation is not tied to DuckDNS. Any domain works, also on a rented server (VPS):

1. Point an A record, and an AAAA record if the server has IPv6, to the server's public address at your domain
   provider, for example `gt.example.com`.
2. Allow incoming TCP 80 and 443 in the provider's firewall.
3. Install as described above and enter the domain. Answer **No** to the DuckDNS question, and answer `-` to the
   LAN address unless the server has a private network that you want to use.

Docker's published ports [bypass `ufw` and `firewalld` rules](https://docs.docker.com/engine/network/packet-filtering-firewalls/),
so a block in these tools does not protect ports 80 and 443; the provider's firewall does.

## DuckDNS: IPv4/NAT, IPv6 only or both

Create the subdomain at [DuckDNS](https://www.duckdns.org/) and have its token ready. If the router or
another updater already maintains the domain, answer **No** to running an updater here. Do not run two
updaters for the same record.

When enabling the installer's updater, choose the incoming connection explicitly. There is no default:

| Installer choice | `.env` setting | DNS and router requirements |
|---|---|---|
| IPv4 only / NAT | `DUCKDNS_UPDATE_IP=ipv4` | A record points to the public IPv4; forward TCP 80/443 to the server's LAN IPv4. |
| IPv6 only, for example DS-Lite | `DUCKDNS_UPDATE_IP=ipv6` | AAAA record points to the server's public IPv6; allow incoming TCP 80/443 to that host in the router's IPv6 firewall. |
| Both | `DUCKDNS_UPDATE_IP=both` | Both records and both incoming paths must reach this server. |

Being able to access IPv4 websites from the server does not prove that it accepts incoming IPv4
connections. With DS-Lite, select IPv6 only when the provider does not supply an incoming public IPv4.
IPv6 requires a firewall allowance to the **server's** address, not an IPv4 NAT rule and not the router's
own IPv6 address.

The updater uses the host network and queries Cloudflare to detect its outgoing public addresses.
Use a stable IPv6 address and make sure the router allowance matches it, including after a prefix change.
Multiple uplinks, VPNs or temporary IPv6 addresses can cause the outgoing address to differ from the
address permitted by the router. In that situation, an existing router/updater may be more suitable.

In IPv6 mode, no IPv4 update is sent. If address detection fails, no DNS update is sent at all; there is
no fallback to IPv4. Selecting one family does not delete an existing record of the other family.
Remove obsolete A/AAAA records separately in DuckDNS, especially after reinstalling the server.

**Existing installations** without an address-family selection: run `bash install.sh` and keep the existing
configuration; the installer then asks only for the address family. Alternatively set
`DUCKDNS_UPDATE_IP=ipv6` (or `ipv4` / `both`) in `.env` and run `docker compose up -d duckdns`. Until a valid
mode is set, the updater refuses DNS updates.

## Check connectivity

Run these commands from the installation's `docker/` directory:

```bash
docker compose ps
docker compose logs --tail=100 web
docker compose logs --tail=50 duckdns
nslookup myhost.duckdns.org
```

Check both A and AAAA records against the current addresses. A healthy backend does not imply that
HTTPS is working: Caddy still needs the correct DNS records and incoming access on TCP 80/443 for
certificate validation. A stale IPv6 record after a reinstall can prevent access even while all
containers are running. The LAN address works only over plain HTTP and only if it was entered during
installation; `https://<LAN-IP>/` has no certificate.

Incoming IPv6 access to Caddy and outgoing IPv6 access from the backend are separate. When the host has an
IPv6 default route, `install.sh` and `update.sh` give the containers IPv6 as well, through a generated
`docker-compose.override.yml`. The backend then also reaches its own IPv6-only domain and IPv6-only GTNet
peers. Exceptions, verification and how to switch it off are described under
[IPv6 for the containers](https://github.com/grafioschtrader/grafioschtrader/blob/master/docker/README.md#ipv6-for-the-containers).

If `install.sh` warns that the kernel processes router advertisements itself, the containers stay IPv4-only.
This happens on Raspberry Pi OS connected over WLAN when the image was written with Raspberry Pi Imager.
It matters when the domain is IPv6-only, for example on a DS-Lite line, or when GTNet peers can only be reached
over IPv6. Let the kernel keep accepting router advertisements, as a user who may use `sudo`:

```bash
UPLINK=$(ip -6 route show default | awk '{print $5; exit}')
echo "net.ipv6.conf.$UPLINK.accept_ra = 2" | sudo tee /etc/sysctl.d/90-gt-ipv6-ra.conf
sudo sysctl --system
```

Then run `./update.sh` once as described under [Update](#update).

## Update

Run the update script as the user who installed Grafioschtrader, from the installation's `docker/` directory:

```bash
sudo -iu grafioschtrader
cd ~/grafioschtrader/docker
./update.sh            # update to the version set in .env (normally "latest")
./update.sh latest     # track the newest release
./update.sh 0.39.2.1   # switch to an exact version
```

`update.sh` does the whole update:

1. It brings the deployment files (`docker-compose.yml`, the scripts in `docker/` and two helpers) to the
   target release. If `update.sh` itself changes, the new version takes over and starts again.
2. It writes a backup set of the database, `.env` and `config/` into `docker/backups/pre-<version>-…`.
3. It renames configuration keys when a release requires it and gives the installation its own daily
   download times while they are still at the delivered defaults.
4. It pulls the new images, restarts the stack and waits until the database migrations have finished.

`.env`, `config/` and the Docker volumes are never replaced. A deployment file that you edited yourself is kept
as long as the release does not change it. If the release does change it, the update stops before anything is
changed and lists the file. Move your change to `.env` or `config/` if possible, then run the update again with
`--replace-modified`; your edited copy is saved in a `gt-deployment-….tar.gz` archive first. `--skip-files`
leaves all deployment files alone and updates only the images.

**Installations of 0.37.1 or older** need a one-time step first, because their `update.sh` does not update
itself yet; the commands are in the README under
[Update to a new release](https://github.com/grafioschtrader/grafioschtrader/blob/master/docker/README.md#update-to-a-new-release).
The same section describes building the images from source (`--build`), the manual update and going back
to a previous version.

## Backup

Every update writes a backup set automatically. `bash backup.sh` writes one at any time into `docker/backups/`
(database dump, `.env` with the passwords, `config/`, version), and `bash restore.sh <set>` loads it again into an
installation of the same release, also on a new host. Copy the sets to another device. Details are in the README
under [Backup and restore](https://github.com/grafioschtrader/grafioschtrader/blob/master/docker/README.md#backup-and-restore).

## Remove the installation

Use `uninstall.sh` next to the installation's original `docker-compose.yml` and `.env`:

```bash
cd grafioschtrader/docker
bash uninstall.sh --dry-run         # preview the target services and command
bash uninstall.sh                   # remove containers and networks; keep data
bash uninstall.sh --purge --dry-run # preview removal including data volumes
bash uninstall.sh --purge           # permanently delete data volumes after confirmation
```

The default removes all Compose project containers, including DuckDNS even when its profile is no
longer enabled, orphaned Compose services and the project networks. Database and certificate volumes
are kept; `docker compose up -d` starts the installation again with the retained data.

`--purge` also removes the Compose-managed volumes, including the database, HTTPS certificates and
Caddy state. Type `DELETE` to confirm; `--purge --yes` confirms for unattended removal. The script does not
create a backup, so take one first if the data may be needed.

Docker Engine, downloaded images, the checkout, `.env`, `config/`, backups, external volumes and
bind-mounted host files remain in both modes. This is not a secure erase of every copy of the data.
DuckDNS records and router rules also remain; stopping the updater does not delete the domain.

## Further topics in the Docker README

- [Changing settings](https://github.com/grafioschtrader/grafioschtrader/blob/master/docker/README.md#changing-settings) — `.env` versus `config/application-production.properties`, scheduled task times
- [Running alongside another web server](https://github.com/grafioschtrader/grafioschtrader/blob/master/docker/README.md#running-alongside-another-web-server-custom-ports) — custom ports, reverse proxy in front of GT
- [Memory and storage on Raspberry Pi and SBC hosts](https://github.com/grafioschtrader/grafioschtrader/blob/master/docker/README.md#memory-and-storage-on-raspberry-pi-and-sbc-hosts) — Java heap, MariaDB settings, SSD
- [AI assistants (MCP)](https://github.com/grafioschtrader/grafioschtrader/blob/master/docker/README.md#ai-assistants-mcp)
- [Import personal data from another instance](https://github.com/grafioschtrader/grafioschtrader/blob/master/docker/README.md#import-personal-data-from-another-instance)
- [Troubleshooting](https://github.com/grafioschtrader/grafioschtrader/blob/master/docker/README.md#troubleshooting) — certificates, image pulls, mail, GTNet
