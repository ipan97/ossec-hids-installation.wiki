# Install OSSEC Web UI
Download dan install OSSEC HIDS Web UI dengan menggunakan perintah berikut :
```bash
git clone https://github.com/ossec/ossec-wui.git
sudo mv  ossec-wui /srv
cd /srv/ossec-wui
sudo ./setup.sh
```
Atur Dashboard admin ```bash username/password``` dan web server username
```bash
trap: SIGHUP: bad trap
Setting up ossec ui...

Username: admin
New password: <ENTER PASSWORD>
Re-type new password:<CONFIRM PASSWORD>
Adding password for user admin
Enter your web server user name (e.g. apache, www, nobody, www-data, ...)
www-data
You must restart your web server after this setup is done.

Setup completed successfully.
```
Buatlah Konfigurasi file Apache Virtual Host
```bash
sudo vim /etc/apache2/sites-enabled/ossec-wui.conf
```
masukan script berikut
```bash
<VirtualHost *:80>
     DocumentRoot /srv/ossec-wui/
     ServerName ossec.example.com
     ServerAlias www.ossec.example.com
     ServerAdmin admin@example.com
 
     <Directory /srv/ossec-wui/>
        Options +FollowSymlinks
        AllowOverride All
        Require all granted
     </Directory>

     ErrorLog /var/log/apache2/moodle-error.log
     CustomLog /var/log/apache2/moodle-access.log combined
</VirtualHost>
```
Ubah ```example.com ``` dengan nama Domain atau IP Address, kemudian save dan exit dengan perintah ``` :wq ```

Aktifkan Apache rewrite module
```bash
sudo a2enmod rewrite
sudo systemctl restart apache2
```
```bash
$ sudo systemctl status apache2.service 
● apache2.service - The Apache HTTP Server
   Loaded: loaded (/lib/systemd/system/apache2.service; enabled; vendor preset: enabled)
   Active: active (running) since Fri 2018-11-23 09:05:56 UTC; 16s ago
  Process: 9504 ExecStop=/usr/sbin/apachectl stop (code=exited, status=0/SUCCESS)
  Process: 9511 ExecStart=/usr/sbin/apachectl start (code=exited, status=0/SUCCESS)
 Main PID: 9516 (apache2)
    Tasks: 6 (limit: 4915)
   CGroup: /system.slice/apache2.service
           ├─9516 /usr/sbin/apache2 -k start
           ├─9517 /usr/sbin/apache2 -k start
           ├─9518 /usr/sbin/apache2 -k start
           ├─9519 /usr/sbin/apache2 -k start
           ├─9520 /usr/sbin/apache2 -k start
           └─9521 /usr/sbin/apache2 -k start

Nov 23 09:05:56 deb9 systemd[1]: Starting The Apache HTTP Server...
```
Buka Link [http://ossec.example.com](http://ossec.example.com) dan masukan username dan password.