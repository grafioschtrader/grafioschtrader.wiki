## Install nginx
If nginx is not already installed, execute the following command:
```
sudo apt install nginx
```

## Configure nginx Server
Create an nginx server block configuration for the domain **example.duckdns.org**. The file **example.duckdns.org** should be located in `/etc/nginx/sites-available`, adjust it to your needs.

**Important:** The configuration below includes TWO server blocks:
1. **Domain-based block** - Certbot will modify this when installing SSL
2. **IP-based block** - Ensures local IP access continues to work after SSL installation

When certbot runs, it will only modify the domain-based server block and leave the IP-based block untouched. This ensures you can still access GT via local IP address (`http://192.168.1.XXX`) even after SSL is installed.

**Initial configuration (before Let's Encrypt):**
```
# Server block for domain (certbot will modify this for SSL)
server {
    listen 80;
    listen [::]:80;

    client_max_body_size 50m;
    server_name example.duckdns.org www.example.duckdns.org;
    root /var/www/example;
    index index.html;

    # Proxy for backend API
    # Note: nginx requires HTTP proxy (not AJP)
    # Ensure GT backend accepts HTTP connections on port 9090
    location /api {
        proxy_pass http://localhost:9090/api;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # Proxy for M2M GTNet communication
    location /m2m {
        proxy_pass http://localhost:9090/m2m;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # Proxy for WebSocket connections
    location /socket/websocket {
        proxy_pass http://localhost:9090/socket;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # Proxy for WebSocket /ws endpoint
    location /ws {
        proxy_pass http://localhost:9090/ws;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # OAuth discovery of the MCP server for AI assistants; only these two prefixes, never all of /.well-known/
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

    # Frontend routing - handle Angular routes
    location /grafioschtrader {
        try_files $uri $uri/ /grafioschtrader/index.html;
    }

    # Main location
    location / {
        try_files $uri $uri/ =404;
    }

    access_log /var/log/nginx/example.duckdns.org.access.log;
    error_log /var/log/nginx/example.duckdns.org.error.log;
}

# Server block for local IP access (certbot will NOT modify this)
# Replace 192.168.1.XXX with your actual local IP address
server {
    listen 80;
    listen [::]:80;

    client_max_body_size 50m;
    server_name 192.168.1.XXX;
    root /var/www/example;
    index index.html;

    # Proxy for backend API
    location /api {
        proxy_pass http://localhost:9090/api;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # Proxy for M2M GTNet communication
      location /m2m {
          proxy_pass http://localhost:9090/m2m;
          proxy_set_header Host $host;
          proxy_set_header X-Real-IP $remote_addr;
          proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
          proxy_set_header X-Forwarded-Proto $scheme;
    }

    # Proxy for WebSocket connections
    location /socket/websocket {
        proxy_pass http://localhost:9090/socket;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # Proxy for WebSocket /ws endpoint
    location /ws {
        proxy_pass http://localhost:9090/ws;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # Frontend routing - handle Angular routes
    location /grafioschtrader {
        try_files $uri $uri/ /grafioschtrader/index.html;
    }

    # Main location
    location / {
        try_files $uri $uri/ =404;
    }

    access_log /var/log/nginx/example-local.access.log;
    error_log /var/log/nginx/example-local.error.log;
}
```

**Important Notes:**
- **Replace `192.168.1.XXX`** with your server's actual local IP address
- Unlike Apache2, nginx does not support AJP protocol natively. The configuration uses HTTP proxy instead
- **GT Backend Configuration:** Ensure your Grafioschtrader backend is configured to accept HTTP connections on port 9090 (see below)

## Backend Configuration for nginx

**Important:** The default Grafioschtrader backend uses the AJP protocol (designed for Apache2). nginx requires HTTP connections instead.

Starting from version X.XX.X, Grafioschtrader supports configurable connectors via `application.properties`.

### Configure HTTP Connector for nginx

Edit your `backend/grafioschtrader-server/src/main/resources/application.properties` file:

**For nginx (HTTP only):**
```properties
# Connector Configuration
gt.connector.ajp.enabled=false
gt.connector.ajp.port=9090
gt.connector.http.enabled=true
gt.connector.http.port=9090
```

nginx then reaches the backend's HTTP connector on port 9090, as in the `proxy_pass` directives above.

### Testing

After configuration, verify the backend is accessible via HTTP:
```bash
curl http://localhost:9090/api
# Should return a response, not "Connection refused"
```

If you get a connection error, ensure:
1. The properties are correctly set in `application.properties`
2. The backend has been rebuilt: `./gtupbackend.sh` or manual Maven build
3. The grafioschtrader service is restarted: `sudo systemctl restart grafioschtrader`

## Optimize nginx for GT
GT sends large data packets as JSON. Enable gzip compression in nginx to significantly increase speed. Edit the nginx configuration:
```
sudo nano /etc/nginx/nginx.conf
```
Ensure the following gzip settings are enabled in the `http` block:
```
http {
    # ... other settings ...

    # Gzip Settings
    gzip on;
    gzip_vary on;
    gzip_proxied any;
    gzip_comp_level 6;
    gzip_types text/plain text/css text/xml text/javascript
               application/json application/javascript application/xml+rss
               application/rss+xml application/x-javascript application/wasm
               application/ecmascript;
    gzip_disable "msie6";

    # ... other settings ...
}
```
Save your file and test the nginx configuration:
```
sudo nginx -t
```
If the test is successful, restart nginx:
```
sudo systemctl restart nginx
```

## Create an index.html file
Create a **index.html** file in the **DocumentRoot**, in our case it is located in directory **/var/www/example**.
```
# Create directory for document root, replace example
sudo mkdir -p /var/www/example
# Domain name with base ref
sudo mkdir -p /var/www/example/grafioschtrader
```
Create the index.html file with the following content:
```
sudo nano /var/www/example/index.html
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

## Enable the nginx Server Block
Enable the site configuration and restart nginx:
```
# Enable the domain (create symbolic link)
sudo ln -s /etc/nginx/sites-available/example.duckdns.org /etc/nginx/sites-enabled/
# Remove default site if needed
sudo rm /etc/nginx/sites-enabled/default
# Test nginx configuration
sudo nginx -t
# Restart nginx
sudo systemctl restart nginx
```
With the **local IP Address** you should see your created **index.html** in the Web browser.

If calling up this website fails, check the nginx error log:
```
sudo tail -f /var/log/nginx/error.log
```

**Note:** Unlike Apache2, nginx does not use `.htaccess` files. All URL rewriting and routing rules are configured directly in the server block configuration using the `try_files` directive (see the configuration above). The `try_files $uri $uri/ /grafioschtrader/index.html;` line handles Angular's client-side routing.

## Install Let's Encrypt (Certbot) for nginx
Install certbot with the nginx plugin:
```
sudo apt install certbot python3-certbot-nginx
sudo certbot --nginx
```
Certbot will **modify your existing nginx configuration file** directly (e.g., `/etc/nginx/sites-available/example.duckdns.org`) to add SSL certificates and redirect HTTP to HTTPS. Unlike Apache2, it does not create a separate configuration file.

Test the renewal process:
```
sudo certbot renew --dry-run
```
