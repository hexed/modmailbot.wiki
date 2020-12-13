In order to use this with https you will need to install certbot and install the proper certificates

```
<IfModule mod_ssl.c>
<VirtualHost *:443>
    DocumentRoot "/var/www/<yourdomain>"
    ServerName <yourdomain>

    SSLCertificateFile /etc/letsencrypt/live/<yourdomain>/fullchain.pem
    SSLCertificateKeyFile /etc/letsencrypt/live/<yourdomain>/privkey.pem
    Include /etc/letsencrypt/options-ssl-apache.conf

    ProxyPreserveHost On
    ProxyPass /modmail/ http://127.0.0.1:8890/
    ProxyPassReverse /modmail/ http://127.0.0.1:8890/

    LogLevel alert rewrite:trace6

    <Directory /var/www/<yourdomain>>
        AllowOverride All
    </Directory>
</VirtualHost>
</IfModule>
```