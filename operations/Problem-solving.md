## Problem solving
This page describes solutions for common problems that may occur during operation of Grafioschtrader.
For the update procedure itself see [Updating GT](Updating-GT).

## SSL Certificate Problems
Grafioschtrader reads data from many providers over HTTPS. Java accepts such a connection only when it can build a
chain from the provider's certificate to a root in the JDK's truststore (`cacerts`).

### Providers with an incomplete certificate chain — handled automatically
Some providers send a wrong or incomplete chain. `fx.sauder.ubc.ca` (connector `gt.datafeed.fxubc`) is the known
case: it presents the intermediate *Entrust OV TLS Issuing RSA CA 1* although its certificate was issued by
*Entrust OV TLS Issuing RSA CA 2*. A browser repairs this by downloading the missing issuer from the address in the
certificate (Authority Information Access, AIA); Java does so only on request.

Grafioschtrader requests it at startup, for the issuer locations it knows (currently `http://crt.sectigo.com/`).
The downloaded certificate must still chain to a root of the truststore, so nothing becomes trusted that was not
trusted before. **No certificate has to be imported, and nothing has to be redone after a Java upgrade or when the
provider renews its certificate.** This applies to every kind of installation: the Linux installer, a manual
installation, Docker and Windows.

Certificates imported by hand in earlier versions (for example `fx.sauder.ubc.ca` with the former
`importCertificate.sh`) are no longer needed; they do no harm and may be removed with the `keytool` of that JDK:
`keytool -delete -cacerts -alias fx.sauder.ubc.ca`.

### Detecting Certificate Problems
A provider that still fails shows up in two ways:

**1. Retry counter in the application**
In the watchlist or other views showing instruments, the retry counter (`retryHistoryLoad` or `retryIntraLoad`)
keeps increasing for all instruments using a specific connector.

**2. Error message in the log file**
```
2026-01-10 09:03:07.133 ERROR 372441 --- [ool-4-worker-11] g.p.h.HistoryquoteThruConnector          : (certificate_unknown) PKIX path building failed: sun.security.provider.certpath.SunCertPathBuilderException: unable to find valid certification path to requested target Currencypair [fromCurrency=CHF, toCurrency=DEM, idSecuritycurrency=3585, idConnectorHistory=gt.datafeed.fxubc, ...
```
The key indicator is `PKIX path building failed` and `unable to find valid certification path to requested target`.

### Another provider with an incomplete chain
Check whether the provider's certificate names an issuer location:
```
openssl s_client -connect hostname:443 -servername hostname </dev/null 2>/dev/null |
  openssl x509 -noout -ext authorityInfoAccess
```
If it shows `CA Issuers - URI:http://...`, allow that location in addition to the built-in one by starting Java with
the system property below; a value ending in `/` allows every file below it. Please also report the provider as a
GitHub issue, so the location can become part of Grafioschtrader.
```
-Dcom.sun.security.allowedAIALocations="http://crt.sectigo.com/ http://example-ca.com/certs/"
```
For a classic installation, add it to the `java` command in `~/grafioschtrader.sh` and restart the service; with
Docker, add it to `JAVA_OPTS` in `.env`. Never allow `any`: the address comes from the remote server, and allowing
every location would let a manipulated certificate make Grafioschtrader fetch arbitrary addresses.

### Last resort: import a certificate manually
Only when a provider's chain cannot be repaired this way (no issuer location, or a self-signed certificate) import
its **issuing CA** certificate — not the short-lived server certificate — into the truststore of the JDK that runs
Grafioschtrader, after you have verified it. The import must be repeated after every JDK change.

Linux, as a user with sudo rights. Use the `keytool` next to the `java` that `~/grafioschtrader.sh` starts, for
example `/usr/lib/jvm/java-25-openjdk-arm64/bin/keytool`; another Java on the `PATH` has its own truststore:
```
sudo /usr/lib/jvm/java-25-openjdk-arm64/bin/keytool -importcert -trustcacerts -cacerts -storepass changeit \
  -noprompt -alias example-ca -file example-ca.crt
sudo systemctl restart grafioschtrader.service
```
Windows, in an elevated PowerShell (`JAVA_HOME` must point to the JDK that runs Grafioschtrader):
```powershell
& "$env:JAVA_HOME\bin\keytool.exe" -importcert -trustcacerts -cacerts -storepass changeit -noprompt `
  -alias example-ca -file example-ca.crt
```
Then restart Grafioschtrader. A certificate can be saved from a browser or with
`openssl s_client -connect hostname:443 -servername hostname -showcerts </dev/null`.

## GTNet Communication Problems

GTNet enables machine-to-machine (M2M) communication between Grafioschtrader instances for sharing price data. If GTNet communication fails, messages will show `deliveryStatus = FAILED` and you may see errors in the log.

### Detecting GTNet Problems

**1. Error message in the log file**
The log file will contain an error message similar to:
```
GTNet server at https://example.duckdns.org returned error status 404 NOT_FOUND: 404 Not Found from POST https://example.duckdns.org/m2m/gtnet
```

**2. Messages with FAILED delivery status**
In the GTNet message view, sent messages will show `deliveryStatus = 2` (FAILED) instead of `1` (DELIVERED).

### Common Causes

#### Missing Proxy Configuration for /m2m Endpoint
The most common cause is a missing proxy configuration for the `/m2m` endpoint in your web server. The GTNet M2M endpoint uses the path `/m2m/gtnet` which must be proxied to the backend.

**Apache2 Configuration**
Ensure your Apache2 virtual host configuration includes:
```apache
ProxyPass /m2m ajp://localhost:9090/m2m
ProxyPassReverse /m2m ajp://localhost:9090/m2m
```

**nginx Configuration**
Ensure your nginx server block includes:
```nginx
location /m2m {
    proxy_pass http://localhost:9090/m2m;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```

**Important:** If you have multiple server blocks (e.g., one for domain access and one for local IP access), ensure the `/m2m` proxy is configured in **all** blocks that need GTNet communication.

After updating the configuration, restart your web server:
```bash
# Apache2
sudo systemctl restart apache2

# nginx
sudo nginx -t && sudo systemctl restart nginx
```
