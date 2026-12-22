This page explains how to keep a dynamic domain name at [DuckDNS](https://www.duckdns.org/) pointed at a home server (such as a Raspberry Pi) during a [manual installation](Installation-on-Debian-12-to-13-and-Ubuntu-based-Linux) of Grafioschtrader.

> **When you do not need this page**
> - On a VPS or root server with a static IP address, point an `A` and/or `AAAA` record at your domain provider instead.
> - If you only access Grafioschtrader inside your local network, no domain is needed.
> - Both the [Linux installer](Installation-with-the-Linux-installer) and the [Docker deployment](Grafioschtrader-with-Docker) can set up the DuckDNS updater for you automatically.

**Only one updater per domain.** If your router or another client already updates the same DuckDNS subdomain, do not run a second updater on this host — two updaters will overwrite each other. Note that for **IPv6**, a router's built-in DDNS client usually publishes the *router's* own IPv6 address rather than this server's address, so each IPv6 host should run its own updater. In that case, remove the subdomain from the router's DDNS settings.

## IPv4 (NAT) vs. IPv6 — choose the right mode first

The default script suggested on [duckdns.org/install.jsp](https://www.duckdns.org/install.jsp) only updates **IPv4** and relies on automatic IPv4 detection. That does **not** work in every home network:

- **IPv4 with NAT:** Your home connection has at most **one** public IPv4 address shared by all devices behind the router. TCP ports 80 and 443 can only be forwarded to **one** server in your LAN (unless a central reverse proxy routes by hostname). If several servers in the same home network each publish the router's public IPv4 address under their own DuckDNS subdomains, IPv4 traffic and Let's Encrypt validation will hit the wrong server or fail.
- **DS-Lite / CGNAT:** Many modern cable and fiber connections do not provide an incoming public IPv4 address at all — outgoing IPv4 works, so DuckDNS can still detect an IPv4 address, yet incoming connections only work over **IPv6**.
- **IPv6 (no NAT):** Your provider delegates an IPv6 prefix to your router, and **every host** in your home network receives its own globally unique IPv6 address. Multiple servers in the same LAN can therefore each have their own DuckDNS subdomain and Let's Encrypt certificate on ports 80 and 443.

Choose the `family` setting that matches how **this server** is actually reachable from the internet:

| `family` | When to use | Multiple servers in the same LAN? | Router setup (TCP 80 & 443) |
|---|---|---|---|
| `ipv6` | No incoming public IPv4 (DS-Lite / CGNAT), or multiple servers behind one router | **Yes** — each host publishes its own global IPv6 | Allow incoming TCP 80/443 in the router's **IPv6 firewall** for **this host** (not the router) |
| `ipv4` | Real incoming public IPv4 and only **one** web server behind NAT | **No** (only with a central reverse proxy) | Forward TCP 80/443 (**NAT port forwarding**) to this host's LAN IPv4 |
| `both` | Real incoming public IPv4 **and** IPv6 both reaching **this same host** | **No** (limited by IPv4 NAT) | Configure **both** IPv4 port forwarding and the IPv6 firewall allowance |

> **Note on IPv6-only (`family=ipv6`):** A host with only an `AAAA` record is reachable from modern home connections, mobile networks and Let's Encrypt. Clients on legacy IPv4-only networks (such as some hotel or corporate Wi-Fi networks without IPv6) cannot connect directly.

## 1. Create a subdomain on DuckDNS

1. Sign in at [www.duckdns.org](https://www.duckdns.org/) and copy your account **token** (a UUID).
2. Add a new subdomain (for example `example` for `example.duckdns.org`).

**Watch out for the automatic IPv4 entry:** As soon as you create a subdomain on DuckDNS, the website automatically fills `current ip` with your browser's public IPv4 address. A later IPv6-only update does **not** remove an existing IPv4 `A` record. If you use `family=ipv6`, you will clear that record in step 3 below.

## 2. Store the token in a protected file

Complete this step **after** creating the `grafioschtrader` user and **before** requesting a Let's Encrypt certificate.

Only for **`family=both`**: install `dig` first, while you are still in your administrative shell. The script needs it to determine the public IPv4 address:

```bash
sudo apt install -y bind9-dnsutils
```

Switch to the `grafioschtrader` user, create `~/duckdns` and save only your token into `~/duckdns/token`:

```bash
sudo -iu grafioschtrader
install -d -m 700 ~/duckdns
install -m 600 /dev/null ~/duckdns/token
nano ~/duckdns/token
```

Paste your DuckDNS token on a single line, save and exit `nano`. Keeping the token in a mode-`600` file ensures it never appears in the script, in logs or in process listings (`ps`).

## 3. Clear an obsolete IPv4 record (required for `family=ipv6`)

If you use **`family=ipv6`**, clear the IPv4 `A` record that DuckDNS created automatically (otherwise clients and Let's Encrypt may still try the unreachable or wrong IPv4 address). Replace `example` with your subdomain:

```bash
printf 'url = "https://www.duckdns.org/update?domains=example&token=%s&clear=true"\n' \
  "$(tr -d '[:space:]' < ~/duckdns/token)" | curl -4 -fsS -K - && echo
```

The command must print `OK`. `curl` reads the URL from standard input (`-K -`), so the token does not appear in the process listing. Note that `clear=true` clears both `A` and `AAAA`; the script in step 4 sets the `AAAA` record again. (Likewise, if you switch from IPv6 to `family=ipv4`, run `clear=true` once so no stale `AAAA` record remains.)

## 4. Create `~/duckdns/duck.sh`

Create the updater script as user `grafioschtrader`:

```bash
nano ~/duckdns/duck.sh
```

Copy the script below and adjust **`domains`** (subdomain only, without `.duckdns.org`) and **`family`** (`ipv6`, `ipv4` or `both`):

```bash
#!/bin/bash
set -uo pipefail
umask 077

# === Configuration ===
dir=/home/grafioschtrader/duckdns
domains=example   # Subdomain only, without .duckdns.org
family=ipv6       # ipv6 (DS-Lite/CGNAT or multiple hosts behind NAT), ipv4, or both
# =====================

log() {
  printf '%s %s\n' "$(date -u +%Y-%m-%dT%H:%M:%SZ)" "$1" >> "$dir/duck.log"
  if (( $(wc -l < "$dir/duck.log") > 2000 )); then
    tail -n 1000 "$dir/duck.log" > "$dir/duck.log.new" && mv -f "$dir/duck.log.new" "$dir/duck.log"
  fi
}

case "$family" in
  ipv4|ipv6|both) ;;
  *) log "KO invalid family '$family' (use ipv4, ipv6 or both)"; exit 2 ;;
esac

token=$(< "$dir/token") || { log 'KO token file unreadable'; exit 2; }
token=${token//[[:space:]]/}
if [[ ! "$token" =~ ^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$ ]]; then
  log 'KO token file invalid'
  exit 2
fi

params="domains=${domains}&token=${token}"

if [[ "$family" == ipv6 || "$family" == both ]]; then
  # Read the stable global IPv6 address of the default-route interface (no temporary privacy addresses).
  interface=$(ip -6 route show default | awk '{for (i = 1; i < NF; i++) if ($i == "dev") {print $(i + 1); exit}}')
  ipv6=''
  if [[ -n "$interface" ]]; then
    ipv6=$(ip -6 addr show dev "$interface" scope global -temporary -deprecated |
      awk '$1 == "inet6" && $2 ~ /^[23]/ {sub(/\/.*/, "", $2); print $2; exit}')
  fi
  # Never send an empty ipv6 parameter: DuckDNS would fall back to IPv4 autodetection.
  [[ "$ipv6" =~ ^[23][0-9a-fA-F:]+$ ]] || { log 'KO no stable global IPv6 address'; exit 3; }
  params="${params}&ipv6=${ipv6}"
fi

if [[ "$family" == ipv4 ]]; then
  # Without an ipv6 parameter, DuckDNS auto-detects the public IPv4 from the connection.
  params="${params}&ip="
elif [[ "$family" == both ]]; then
  # Per DuckDNS spec, supplying ipv6 disables ip auto-detection, so detect IPv4 explicitly.
  ipv4=$(dig +short +time=5 +tries=1 ch txt whoami.cloudflare -4 @1.1.1.1 2>/dev/null | tr -d '"')
  [[ "$ipv4" =~ ^[0-9]{1,3}(\.[0-9]{1,3}){3}$ ]] || { log 'KO no public IPv4 address'; exit 3; }
  params="${params}&ip=${ipv4}"
fi

config=$(mktemp "$dir/.curl.XXXXXX") || exit 2
trap 'rm -f -- "$config"' EXIT
printf 'url = "https://www.duckdns.org/update?%s"\n' "$params" > "$config"

# www.duckdns.org has IPv4 addresses only; the IPv6 address travels in the ipv6 parameter.
answer=$(curl -4 --proto '=https' --tlsv1.2 -fsS --connect-timeout 10 --max-time 30 -K "$config" \
  2>/dev/null) || { log "KO curl exit $?"; exit 2; }

if [[ "$answer" == OK ]]; then
  log "OK ($family)"
  exit 0
fi

log 'KO rejected by DuckDNS'
exit 1
```

Make the script executable only by `grafioschtrader`, run it once and check the log:

```bash
chmod 700 ~/duckdns/duck.sh
~/duckdns/duck.sh
tail -n 1 ~/duckdns/duck.log
```

The log must end with `OK (ipv6)` (or `OK (ipv4)` / `OK (both)`). `KO rejected by DuckDNS` means the subdomain or token does not match. With `family=both`, `KO no public IPv4 address` usually means that `dig` is missing (see step 2).

### Why the script works this way
- **No hard-coded interface name:** It finds the active default-route interface (`eth0`, `end0`, `wlan0`, …) automatically.
- **Stable IPv6 only:** `-temporary -deprecated` skips temporary privacy IPv6 addresses, which rotate regularly and are often listed first by `ip addr`.
- **Fail-closed on IPv6:** If no global IPv6 address is present, the script aborts without calling DuckDNS. Sending an empty `ipv6=` would trigger DuckDNS's IPv4 autodetection and silently create an `A` record.
- **Correct dual-stack (`family=both`):** According to the DuckDNS API specification, passing `ipv6=` disables automatic `ip` detection. Therefore `family=both` resolves the public IPv4 explicitly with `dig` (package `bind9-dnsutils`) and sends both `ip=` and `ipv6=`.
- **IPv4 transport (`curl -4`):** `www.duckdns.org` itself only resolves to IPv4 addresses; the host's IPv6 address is sent inside the `ipv6=` query parameter.

## 5. Run automatically every 5 minutes

Choose **either** `cron` (simplest) **or** a `systemd` timer (no `cron` required, same mechanism as the [Linux installer](Installation-with-the-Linux-installer)). Do not enable both.

### Option A: `cron` (simplest)

While still logged in as `grafioschtrader`, open the crontab:

```bash
crontab -e
```

Add the following line at the bottom, save and exit:

```cron
*/5 * * * * /home/grafioschtrader/duckdns/duck.sh
```

Then return to your administrative shell:

```bash
exit
```

*(If `crontab: command not found` appears, install `cron` first as an administrative user with `sudo apt install -y cron`.)*

### Option B: `systemd` timer (alternative, no `cron` required)

Return to your administrative shell (`exit`), then create `/etc/systemd/system/grafioschtrader-duckdns.service`:

```bash
sudo tee /etc/systemd/system/grafioschtrader-duckdns.service > /dev/null <<'EOF'
[Unit]
Description=Grafioschtrader DuckDNS update
Wants=network-online.target
After=network-online.target

[Service]
Type=oneshot
User=grafioschtrader
ExecStart=/home/grafioschtrader/duckdns/duck.sh
EOF
```

Create `/etc/systemd/system/grafioschtrader-duckdns.timer`:

```bash
sudo tee /etc/systemd/system/grafioschtrader-duckdns.timer > /dev/null <<'EOF'
[Unit]
Description=Grafioschtrader DuckDNS update every five minutes

[Timer]
OnCalendar=*:0/5
RandomizedDelaySec=120
OnBootSec=1min
AccuracySec=1s

[Install]
WantedBy=timers.target
EOF
```

Reload `systemd`, test the service once and enable the timer:

```bash
sudo systemctl daemon-reload
sudo systemctl start grafioschtrader-duckdns.service
sudo tail -n 1 /home/grafioschtrader/duckdns/duck.log
sudo systemctl enable --now grafioschtrader-duckdns.timer
systemctl list-timers grafioschtrader-duckdns.timer
```

## 6. Verify the DNS records

Install `bind9-dnsutils` if `dig` is not yet installed:

```bash
sudo apt install -y bind9-dnsutils
```

Check both record types separately with `dig` (do not rely on `ping`, which tests only one of the two). Ask a public DNS server such as `1.1.1.1` instead of your router, because the router may filter the answer (see below):

```bash
dig +short @1.1.1.1 example.duckdns.org A
dig +short @1.1.1.1 example.duckdns.org AAAA
```

Expected results:

| `family` | `A` | `AAAA` |
|---|---|---|
| `ipv6` | *(empty)* | this host's stable global IPv6 address |
| `ipv4` | your router's public IPv4 address | *(empty)* |
| `both` | your router's public IPv4 address | this host's stable global IPv6 address |

Compare the `AAAA` output with `ip -6 addr show scope global -temporary -deprecated` on the server. Only an address starting with `2` or `3` is public; one starting with `fc` or `fd` is valid in your local network only.

**The domain works from outside but not at home?** Some routers suppress DNS answers that point to a device in their own home network (*DNS rebind protection*). On a FRITZ!Box, add the full name `example.duckdns.org` to the [host name exceptions](https://en.fritz.com/service/knowledge-base/dok/FRITZ-Box-7590/3565_The-FRITZ-Box-reports-Your-DNS-rebind-protection-rejected-your-query-for-reasons-of-security).

## 7. Open TCP ports 80 and 443 in your router

Before configuring [nginx](Install-and-Configure-nginx) or [Apache2](Install-and-Configure-Apache2) and requesting a Let's Encrypt certificate, allow incoming **TCP 80** (required for Let's Encrypt HTTP-01 validation and renewal) and **TCP 443** (HTTPS) in your router:

- **`family=ipv6`:** Add an **IPv6 firewall allowance** for TCP 80 and 443 pointing to **this server** (bound to the device / IPv6 interface identifier so it survives provider prefix changes). No IPv4 NAT rule is needed.
- **`family=ipv4`:** Add an **IPv4 port forwarding (NAT)** rule for TCP 80 and 443 pointing to this server's local IPv4 address (for example `192.168.1.20`).
- **`family=both`:** Configure both rules above, both targeting the same server.

If a firewall such as `ufw` is active on the server itself (`sudo ufw status`), open the ports there as well. With the default `IPV6=yes` in `/etc/default/ufw`, the rule covers IPv4 and IPv6:

```bash
sudo ufw allow 80,443/tcp
```
