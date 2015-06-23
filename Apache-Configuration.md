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

How it works
------------

Thanks to **binfmt_misc** our `.abc` files are executable

so adding
```apache
Options +ExecCGI
AddHandler cgi-script .abc
```
is enough to run any `.abc` files as CGI

You will have to make the file executable (eg. `chmod +x`)  
otherwise when reaching for the file the server will return  
an **HTTP Error 500**.

The rewrite rules are basically this
  - if the file does not exists
  - redirect everything towards the file `index.abc`
  - the `E=REMOTE_USER:%{HTTP:Authorization` is to correct  
    a problem with Apache which does not pass trough  
    authentification credentials under CGI

This is one way to do it, here we took the choice
to compile all AS3 source code to one `index.abc` file
and to redirect all requests to that unique file.

This has the advantage to keep things simple,
for compilation and deployement on the server,
and also allow you to mix static files which
will be served directly by Apache instead of being
routed to your `index.abc`.

