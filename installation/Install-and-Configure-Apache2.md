## Install Apache2
Maybe Apache2 is already installed as HTTP server, if not, execute the following command:
```
sudo apt install apache2
```

## Configure Apache HTTP Server
GT require some modules:
```
a2enmod proxy proxy_ajp rewrite
```
In the following is an Apache Virtual Hosts configuration for the domain **example.duckdns.org**, the file **example.duckdns.org.conf** is located in `/etc/apache2/sites-available`, you have to adjust it to your needs.
```
<VirtualHost *:80>
    ServerAdmin webmaster@localhost
    ServerName example.duckdns.org
    ServerAlias www.example.duckdns.org
    DocumentRoot /var/www/example

    ProxyPass /api ajp://localhost:9090/api
    ProxyPassReverse /api ajp://localhost:9090/api

    ProxyPass /m2m ajp://localhost:9090/m2m
    ProxyPassReverse /m2m ajp://localhost:9090/m2m

    ProxyPass /socket/websocket ajp://localhost:9090/socket
    ProxyPassReverse /socket/websocket ajp://localhost:9090/socket

    ProxyPass /ws ajp://localhost:9090/ws
    ProxyPassReverse /ws ajp://localhost:9090/ws

    # OAuth discovery of the MCP server for AI assistants; only these two prefixes, never all of /.well-known/
    ProxyPass /.well-known/oauth-protected-resource ajp://localhost:9090/.well-known/oauth-protected-resource
    ProxyPass /.well-known/oauth-authorization-server ajp://localhost:9090/.well-known/oauth-authorization-server

    <Directory /var/www/example>
           Options Indexes FollowSymLinks MultiViews
            AllowOverride All
            Require all granted
    </Directory>

    # Angular deep links: a reload of e.g. /grafioschtrader/mainview/dashboard is answered with index.html
    <Directory /var/www/example/grafioschtrader>
        DirectoryIndex index.html
        FallbackResource /grafioschtrader/index.html
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/error.log
    CustomLog ${APACHE_LOG_DIR}/access.log combined
    RewriteEngine on
    RewriteCond %{SERVER_NAME} =example.duckdns.org [OR]
    RewriteCond %{SERVER_NAME} =example.duckdns.org
    RewriteRule ^ https://%{SERVER_NAME}%{REQUEST_URI} [END,NE,R=permanent]
</VirtualHost>

```
## Optimize Apache2 for GT
GT sends large data packets as JSON until the current version. Therefore, compressing the data before the data transfer can significantly increase the measured and perceived speed. The following steps are necessary for this:
```
# Normally, deflate is already turned on, but entering it won't hurt.
sudo a2enmod deflate
sudo nano /etc/apache2/mods-enabled/deflate.conf
```
Then add `AddOutputFilterByType DEFLATE application/json` in the deflate module configuration file In our case it is the last line of the `<IfModule mod_filter.c>`:
```
<IfModule mod_deflate.c>
        <IfModule mod_filter.c>
                AddOutputFilterByType DEFLATE text/html text/plain text/xml text/css text/javascript
                AddOutputFilterByType DEFLATE application/x-javascript application/javascript application/ecmascript
                AddOutputFilterByType DEFLATE application/rss+xml
                AddOutputFilterByType DEFLATE application/wasm
                AddOutputFilterByType DEFLATE application/xml
                AddOutputFilterByType DEFLATE application/json
        </IfModule>
</IfModule>
```
Save your file and restart Apache2 service to apply new settings.
```
systemctl restart apache2.service
```

## Create an index.html file
Create a **index.html** file in the **DocumentRoot**, in our case it is located in directory **/var/www/example**.
```
# Create directory for document root, replace example
mkdir /var/www/example
# Domain name with base ref
mkdir /var/www/example/grafioschtrader
```
The file may contain something like this:
```
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Grafioschtrader</title>
</head>
<body>
   Hello <a href="./grafioschtrader">Grafioschtrader</a>
</body>
</html>
```
### Restart the Apache HTTP Server
The default server page gets disabled and the your page gets enabled.
```
# Enable the domain replace it with your domain name
sudo a2ensite example.duckdns.org
sudo a2dissite 000-default
sudo systemctl restart apache2
```
With the **local IP Address** you should see your created **index.html** in the Web browser.

If calling up this website fails, the command ```apachectl configtest``` may be able to help.
### Routing of Angular deep links
**With a new installation there is nothing to do here:** the virtual host above already contains the required block, and no `.htaccess` file is needed. This section explains the block and helps with an older installation.

GT is an Angular application with client-side routing. When the browser requests a path such as `/grafioschtrader/login` or `/grafioschtrader/mainview/dashboard` directly, for example after a reload with CTRL-F5, no such file exists on the server. The `<Directory /var/www/example/grafioschtrader>` block of the virtual host above therefore answers every path that is not an existing file with `index.html`, and Angular then shows the requested page. Without it Apache responds with **404 Not Found**. nginx does the same with its `try_files` directive.

The rule belongs into the virtual host and not into a `.htaccess` file in the **grafioschtrader** directory: this keeps the whole web server configuration in one place. Adjust both the directory and the path of **FallbackResource** if you use another base-href or place grafioschtrader directly in the **DocumentRoot**.

If the **DocumentRoot** also hosts another application with rewrite rules of its own, such as the `.htaccess` file of WordPress, those rules apply to the **grafioschtrader** subdirectory as well and answer every deep link with the 404 page of that application before **FallbackResource** is reached. In that case add `RewriteEngine Off` to the `<Directory /var/www/example/grafioschtrader>` block; the redirect from HTTP to HTTPS of the virtual host is not affected by it.

If your installation still routes through a `.htaccess` file with `RewriteRule ^ /grafioschtrader/index.html`, add the block above to the virtual host of port 80 and to the one of port 443 that certbot created (`example.duckdns.org-le-ssl.conf`), check it with `apachectl configtest`, reload Apache with `systemctl reload apache2` and delete the `.htaccess` file.

## Install Let's Encrypt (Certbot) for Apache2
Follow the instructions for Apache and your system on [certbot.eff.org](https://certbot.eff.org/).

In summary:
```
sudo apt install certbot python3-certbot-apache
sudo certbot --apache
```
Certbot will create a separate SSL configuration file (e.g., `example.duckdns.org-le-ssl.conf`) in addition to your original configuration file.

Test the renewal process:
```
sudo certbot renew --dry-run
```
