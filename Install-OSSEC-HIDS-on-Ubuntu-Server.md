# Install OSSEC Dependencies
OSSEC membutuhkan PHP,gcc,libc, and Apache Server jalankan perintah berikut untuk menginstall
```bash 
sudo apt install -y wget unzip make gcc build-essential
sudo apt install -y php php-cli php-common libapache2-mod-php apache2-utils sendmail inotify-tools
```
# Install OSSEC on Ubuntu
Setelah dependensi terinstall kemudian download OSSEC HIDS dengan perintah berikut :
```bash
export VER="3.1.0"
wget https://github.com/ossec/ossec-hids/archive/${VER}.tar.gz
```
Kemudian extract dengan menggunakan perintah berikut :
```bash
tar -xvzf ${VER}.tar.gz
```
Setelah mengextract maka akan terbentuk folder dan jalankan perintah berikut ini
```bash
cd ossec-hids-${VER}
sudo sh install.sh
```
**1. Setting Bahasa**
Atur bahasa menggunakan bahasa inggris
```bash
(en/br/cn/de/el/es/fr/hu/it/jp/nl/pl/ru/sr/tr) [en]: en
```
**2. Tekan <ENTER> dan continue**
```bash
OSSEC HIDS v3.1.0 Installation Script - http://www.ossec.net
 
 You are about to start the installation process of the OSSEC HIDS.
 You must have a C compiler pre-installed in your system.
 
  - System: Linux deb9 4.9.0-8-amd64
  - User: root
  - Host: deb9

  -- Press ENTER to continue or Ctrl-C to abort. --
```
**3. Pilih local type install**
```bash
What kind of installation do you want (server, agent, local, hybrid or help)? local
```
**4. Atur lokasi penginstall OSSEC HIDS ```bash /var/ossec```, kemudian enter.**
```bash
Installation will be made at  /var/ossec .
```
**5. Konfigurasi OSSEC HIDS**
```bash
  3.1- Do you want e-mail notification? (y/n) [y]: y
   - What's your e-mail address? admin@example.com
   - What's your SMTP server ip/host? localhost

  3.2- Do you want to run the integrity check daemon? (y/n) [y]: y

   - Running syscheck (integrity check daemon).

  3.3- Do you want to run the rootkit detection engine? (y/n) [y]: y

   - Running rootcheck (rootkit detection).

  3.4- Active response allows you to execute a specific 
       command based on the events received. For example,
       you can block an IP address or disable access for
       a specific user.  
       More information at:
       http://www.ossec.net/en/manual.html#active-response
       
   - Do you want to enable active response? (y/n) [y]: y

     - Active response enabled.
   
   - By default, we can enable the host-deny and the 
     firewall-drop responses. The first one will add
     a host to the /etc/hosts.deny and the second one
     will block the host on iptables (if linux) or on
     ipfilter (if Solaris, FreeBSD or NetBSD).
   - They can be used to stop SSHD brute force scans, 
     portscans and some other forms of attacks. You can 
     also add them to block on snort events, for example.

   - Do you want to enable the firewall-drop response? (y/n) [y]: y

     - firewall-drop enabled (local) for levels >= 6

   - Default white list for the active response:
      - 192.168.121.1

   - Do you want to add more IPs to the white list? (y/n)? [n]: 

  3.6- Setting the configuration to analyze the following logs:
    -- /var/log/messages
    -- /var/log/auth.log
    -- /var/log/syslog
    -- /var/log/mail.info
    -- /var/log/dpkg.log
    -- /var/log/apache2/error.log (apache log)
    -- /var/log/apache2/access.log (apache log)

 - If you want to monitor any other file, just change 
   the ossec.conf and add a new localfile entry.
   Any questions about the configuration can be answered
   by visiting us online at http://www.ossec.net .
  
 
   --- Press ENTER to continue ---
```
Tekan **Enter** untuk memulai instalasi
Gunakan perintah berikut ini untuk memanage OSSEC HIDS ```bash /var/ossec/bin/ossec-control```
Untuk menjalankan OSSEC HIDS gunakan perintah berikut ini :
```bash
$ sudo /var/ossec/bin/ossec-control start
Starting OSSEC HIDS v3.1.0 (by Trend Micro Inc.)...
Started ossec-maild...
Started ossec-execd...
Started ossec-analysisd...
Started ossec-logcollector...
Started ossec-syscheckd...
Started ossec-monitord...
Completed.
```
Untuk memberhentikan OSSEC HIDS gunakan perintah berikut ini :
```bash
sudo vim /var/ossec/etc/ossec.conf
```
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
Ubah ```bash example.com ``` dengan nama Domain atau IP Address, kemudian save dan exit dengan perintah ```bash :wq ``` .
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
BUka Link [http://ossec.example.com](http://ossec.example.com) dan masukan username dan password.



