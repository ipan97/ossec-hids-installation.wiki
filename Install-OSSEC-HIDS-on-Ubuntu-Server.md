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


