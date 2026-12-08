## Updating GT
The installation is a bit complicated, but updating GT is very simple if the installation was done
with the delivered shell scripts.

## Update with the shell scripts
As user **grafioschtrader** only the shell script `./gtupdate.sh` has to be executed. During the
update both the back end and the front end are updated in parallel, if there is enough working
memory. While the update runs the back-end service is stopped, so Grafioschtrader cannot be used
during this time.

```
su - grafioschtrader
./gtupdate.sh
```

An installation made with the [Linux installer](Installation-with-the-Linux-installer) is updated the same way.
The installer itself is only for the first installation; after completion it only shows the recorded result.

If the installation was not done with the scripts, repeat the build steps of the
[installation walkthrough](Installation-on-Debian-12-to-13-and-Ubuntu-based-Linux) for the new release.

## Update a Docker installation
A **Docker** installation is updated with `./update.sh` in its `docker/` directory. It brings the deployment
files to the new release, backs up the database and configuration, pulls the new images and waits for the
database migrations. See [Update](Grafioschtrader-with-Docker#update) on the Docker page.

## Operating system out of support
On a Debian or Ubuntu release other than those listed under
[Supported systems](Installation-on-Debian-12-to-13-and-Ubuntu-based-Linux#supported-systems), `gtupdate.sh` and
`update.sh` still complete, but end with a warning. Such a release receives no security updates, so upgrade the host.

## Version-specific steps

### 0.39.0: web server routes for AI assistants
Since 0.39.0 AI assistants can read a user's portfolios through the MCP server under `/api/mcp`. Assistants that
sign in with OAuth, such as ChatGPT in the browser or a custom connector in Claude, first read two documents that by
standard lie outside `/api`:

- `/.well-known/oauth-protected-resource/...`
- `/.well-known/oauth-authorization-server...`

The web server in front of GT must forward both to the back end. Without them the assistant reports that it cannot
reach the server, while personal access tokens (Claude Code, the ChatGPT desktop app with a fixed header) keep
working. Forward only these two prefixes, never all of `/.well-known/`, or the certificate renewal through
`/.well-known/acme-challenge/` stops working.

| Installation | What to do |
|---|---|
| Docker | Nothing. The routes are part of the Caddyfile in the new web image. If another web server in front of Caddy forwards only selected paths, add the two prefixes there. |
| Linux installer, installed with 0.39.0 or later | Nothing. |
| Linux installer, completed before 0.39.0 | Add the routes by hand to the site or vhost snippet of the domain, as below. The installer refuses changes to a completed installation. |
| Manual installation ([Apache](Install-and-Configure-Apache2), [nginx](Install-and-Configure-nginx)) | Add the routes by hand, as below. |

**Apache**, in the `VirtualHost` that serves the domain over HTTPS (for a certbot setup the `...-le-ssl.conf`),
next to the existing `ProxyPass /api ...` lines and with the same back-end port:

```
ProxyPass /.well-known/oauth-protected-resource ajp://localhost:9090/.well-known/oauth-protected-resource
ProxyPass /.well-known/oauth-authorization-server ajp://localhost:9090/.well-known/oauth-authorization-server
```

A Linux installer installation has them as `<Location>` blocks in `/etc/apache2/sites-available/grafioschtrader-domain.conf`
or in the snippet `/etc/apache2/conf-available/grafioschtrader.conf`; copy the `<Location /api>` block there and change
the path in both places. Then `sudo apache2ctl configtest && sudo systemctl reload apache2`.

**nginx**, in the `server` block of the domain, next to `location /api` and with the same `proxy_pass` port and
headers:

```
location /.well-known/oauth-protected-resource {
    proxy_pass http://localhost:9090/.well-known/oauth-protected-resource;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
}
location /.well-known/oauth-authorization-server {
    proxy_pass http://localhost:9090/.well-known/oauth-authorization-server;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```

A Linux installer installation keeps them in `/etc/nginx/sites-available/grafioschtrader-domain` or in the snippet
`/etc/nginx/snippets/grafioschtrader.conf`. Then `sudo nginx -t && sudo systemctl reload nginx`. An edited
installer file no longer matches its journaled digest, so a later `--uninstall` keeps it and lists it.

**Check** with the domain of the instance; both must return JSON once the administrator has opened the MCP server
(global parameter `gt.mcp.use` = 1) and set `gt.mcp.public.base.url`:

```
curl https://example.org/.well-known/oauth-protected-resource/api/mcp
curl https://example.org/.well-known/oauth-authorization-server
```

## Database migration
When GT is deployed to production it uses [Flyway](https://flywaydb.org/) to create the data
structure and migrate the data of the database. Depending on the version you are coming from, a set
of
[migration SQL scripts](https://github.com/grafioschtrader/grafioschtrader/tree/master/backend/grafioschtrader-server/src/main/resources/db/migration)
is executed on the first start of the new back end. No manual step is required — but do not skip
several releases at once without reading the release notes, and take a database backup before a
major update.

If a migration fails, the back end refuses to start and the reason is in the log. See
[Problem solving](Problem-solving).

## Changes on application.properties
Certain adjustments to GT can be made at runtime through the user interface. Others have to be set
before the back end is packaged.

The `grafioschtrader-server-X.X.X.jar` in the home directory of the user `grafioschtrader` is the
executable of the back end. If changes are made to `application.properties` — or better, to
`application-production.properties`, which is not overwritten by an update — this jar file has to be
recreated. As user `grafioschtrader` execute:

```
./gtupbackend.sh
```

More information on the property files, and on encrypting secrets with Jasypt, is in the
[backend README](https://github.com/grafioschtrader/grafioschtrader/blob/master/backend/README.md).
