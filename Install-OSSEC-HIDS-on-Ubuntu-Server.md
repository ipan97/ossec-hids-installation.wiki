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



