## Server Configuration
The Mini-Internet should be run on an Ubuntu server or VM. This version of the Mini-Internet has been tested on Ubuntu Server 24.04.

Firstly ensure that you edit `/etc/sudo.conf` and add the following line:
```
/etc/sudo.conf
--------------
Set probe_interfaces false
```

This stops the system from probing every interface which will drastically slow down the server because of all of the virtual interfaces added by the Mini-Internet.

Ensure that the server has been updated as restarting the Mini-Internet during teaching periods is not straightforward and should be avoided where possible.

The start_304 script included in this git will check for the required packages needed to run the Mini-Internet and will install them if they are not found.

## Webserver Setup
For the 2025 implementation of the mini-internet I choose to use Apache to redirect to the mini-internet webpages. This was easiest as apache was already setup with a letsencrypt certificate on the server and it meant that both the Krill and Mini-Internet webservers could both be delivered over one port rather then opening an extra port for the Krill webserver. To redirect I added a proxy redirect to the /etc/apache2/sites-available/000-default-le-ssl.conf file (Note there may be changes to the file name but it should resemble this in the default apache configuration). The file was changed to look like this:
```
<IfModule mod_ssl.c>
<VirtualHost *:443>
        ServerName mini.cms.waikato.ac.nz

        ServerAdmin {server_admin_email}
        #DocumentRoot /var/www/html

        #LogLevel info ssl:warn

        ProxyPreserveHost On
        ProxyErrorOverride On
        RewriteEngine On

        RewriteCond %{REQUEST_URI} ^/$
        RewriteRule ^/$ /matrix [R=301,L]

        ProxyPass /static/ http://127.0.0.1:8000/static/
        ProxyPassReverse /static/ http://127.0.0.1:8000/static/

        ProxyPass /matrix http://127.0.0.1:8000/matrix
        ProxyPassReverse /matrix http://127.0.0.1:8000/matrix

        ProxyPass /looking-glass http://127.0.0.1:8000/looking-glass
        ProxyPassReverse /looking-glass http://127.0.0.1:8000/looking-glass

        ProxyPass /looking-glass/ http://127.0.0.1:8000/looking-glass/
        ProxyPassReverse /looking-glass/ http://127.0.0.1:8000/looking-glass/

        ProxyPass /as-connections http://127.0.0.1:8000/as-connections
        ProxyPassReverse /as-connections http://127.0.0.1:8000/as-connections

        ProxyPass /as-connections/ http://127.0.0.1:8000/as-connections/
        ProxyPassReverse /as-connections/ http://127.0.0.1:8000/as-connections/

        ProxyPass /krill http://127.0.0.1:3080/index.html
        ProxyPassReverse /krill http://127.0.0.1:3080/index.html

        ProxyPass / http://127.0.0.1:3080/
        ProxyPassReverse / http://127.0.0.1:3080/

        ErrorLog ${APACHE_LOG_DIR}/error.log
        CustomLog ${APACHE_LOG_DIR}/access.log combined


SSLCertificateFile {SSLCertificateFile_directory}
SSLCertificateKeyFile {SSLCertificateKeyFile_directory}
Include /etc/letsencrypt/options-ssl-apache.conf
</VirtualHost>
</IfModule>
```
Change the _server_admin_email_, _SSLCertificateFile_directory_ & _SSLCertificateKeyFile_directory_ to the correct variables.

This approach uses apache and its certificate to access the mini-internet website. The alternative is using the default python based webserver included in the mini-internet which can be setup by changing the port numbers in the variable.txt file outlined below to the normal http and https ports (80 & 443 respectively) which will allow the mini-interent’s website to be delivered using it’s native webserver as well as opening up port 3000 for the Krill webserver that is used for RPKI.

## Variables file
In the platform/config directory there is a file called variables.txt which should be updated to match the mini-internet server setup. Firstly if the hostname changes from mini.cms.waikato.ac.nz then you should update SSH_URL & WEBSERVER_HOSTNAME variables.  If using the python based web-server hosted by the mini-internet set the WEBSERVER_ACME_MAIL to a email that you have access to and ensure the http and https ports are set to 80 and 443 respectively. There is also an option to add a git link with token to a git repository for history collection but this isn’t necessary due to the 304 saves that are already implemented as part of the 304_mini_internet.

## Student Backups
Once the mini-internet has started I would recommend implementing offsite backups of the students_config directory. It may also pay to check the storage space periodically as this directory will continue to accumulate. It should only be 250mb per day which may accumulate to around 30gb in a normal teaching semester. While this should be fine for a normal teaching period it will be worth keeping an eye on if the server is running the mini-internet for long periods of time.
