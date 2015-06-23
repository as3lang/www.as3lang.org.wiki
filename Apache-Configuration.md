To run our CGI we use Apache and so here our apache conf for as3lang.org

`/etc/apache2/sites-available/as3lang.www`
```apache
#www.as3lang.org
<VirtualHost *:80>

    ServerAdmin ${APACHE_SERVER_ADMIN}
    ServerName www.as3lang.org
    ServerAlias as3lang.org
    ServerSignature Off

    Header always set X-ProcessingTime "%D"

    #Enables DNS lookups on client IP addresses
    #HostnameLookups On|Off|Double
    HostnameLookups Double

    # Possible values include: debug, info, notice, warn, error, crit,
    # alert, emerg.
    LogLevel debug

    ErrorLog ${APACHE_LOG_DIR}/as3lang.www-error.log
    CustomLog ${APACHE_LOG_DIR}/as3lang.www-access.log vhost_combined

    ScriptLog /home/vhosts/as3lang.org/www/logs/cgi.log
    ScriptLogBuffer 1024
    ScriptLogLength 10385760

    DocumentRoot /home/vhosts/as3lang.org/www/htdocs

    <Directory />
      Options FollowSymLinks
      AllowOverride All
    </Directory>

    <Directory "/home/vhosts/as3lang.org/www/htdocs/">
      Options Indexes FollowSymLinks MultiViews Includes
      AllowOverride All
      Require all granted
      Options +ExecCGI
      AddHandler cgi-script .abc
    </Directory>

</VirtualHost>
```

You will also need an `.htaccess` file in your web root (htdocs)
```apache
ErrorDocument 500 /500.html

RewriteEngine On
RewriteCond %{REQUEST_FILENAME} !-f
RewriteRule ^ index.abc [QSA,L]
RewriteRule .* - [E=REMOTE_USER:%{HTTP:Authorization},L]
```