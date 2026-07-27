# Apache2 & SSL

Apache2 runs on the EC2 instance as a reverse proxy in front of Gunicorn,
handling the public-facing side of the application (ports 80/443, SSL
termination).

## Reverse proxy config

```apacheconf
<VirtualHost *:80>
    ServerName school-platform.example.com
    Redirect permanent / https://school-platform.example.com/
</VirtualHost>

<VirtualHost *:443>
    ServerName school-platform.example.com

    SSLEngine on
    SSLCertificateFile /etc/letsencrypt/live/school-platform.example.com/fullchain.pem
    SSLCertificateKeyFile /etc/letsencrypt/live/school-platform.example.com/privkey.pem

    ProxyPreserveHost On
    ProxyPass /static/ !
    ProxyPass / http://127.0.0.1:8000/
    ProxyPassReverse / http://127.0.0.1:8000/

    Alias /static/ /var/www/school_platform/static/
    <Directory /var/www/school_platform/static/>
        Require all granted
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/school_platform_error.log
    CustomLog ${APACHE_LOG_DIR}/school_platform_access.log combined
</VirtualHost>
```

Required Apache modules: `proxy`, `proxy_http`, and `ssl` (enabled via
`a2enmod proxy proxy_http ssl`).

## SSL setup

- Certificates issued via Let's Encrypt/Certbot, terminated at the Apache
  layer so Gunicorn only ever needs to speak plain HTTP internally.
- HTTP (port 80) requests redirected to HTTPS.
- Certificate renewal handled via Certbot's renewal process (cron/systemd
  timer) rather than manual reissuing.

## Logs

- Apache access/error logs (`/var/log/apache2/`) are a second log source
  alongside the Gunicorn/nohup logs — both feed into log monitoring (see
  [Monitoring & Server Ops](06-monitoring-server-ops.md)).
