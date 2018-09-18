The system uses an Apache HTTP Server + a MariaDB SQL Server on a Linux (Debian) machine.

## Enable SSH/SFTP:
1. Install SSH server (if not already installed): `apt-get install openssh-server`
2. Edit `/etc/ssh/sshd_config`: Under "Authentication:" add line: `PermitRootLogin yes`

## MariaDB installation:
1. Install MariaDB server: `apt-get install mariadb-server`
2. Allow remote access:
    1. Edit `/etc/mysql/mariadb.conf.d/50-server.cnf` (or similiar cnf file, depending on your system)
    2. `#`-out "bind-address = ***"
    3. Create user for external use:
        1. Enter Mysql command line: `mysql`
        2. Create user: `CREATE USER 'username'@'%' IDENTIFIED BY 'password';`
        3. Grant privileges: `GRANT ALL PRIVILEGES ON *.* TO 'username'@'%' WITH GRANT OPTION;`
    4. Restart MariaDB server: `service mysql restart`

## Apache2 installation:
To ensure UTF-8 compatibility add this to the `/etc/apache2/apache2.conf` file:
```
AddDefaultCharset UTF-8    
SetEnv PYTHONIOENCODING utf8
```
### Setting up cgi:
1. Create symbolic links for these files in the `/etc/apache2/mods-available` folder to the `/etc/apache2/mods-enabled` folder:
    * cgid.load
    * cgid.conf
        * Command: `ln -s /etc/apache2/mods-available/x.x /etc/apache2/mods-enabled/x.x`
2. Edit the `/etc/apache2/apache2.conf` file:
    * Add line: `Addhandler cgi-script .cgi`
    * Edit line under `<Directory />` to say: `Options FollowSymLinks Includes ExecCGI`
    * To prevent directory index edit line under `<Directory /var/www/>` to say: `Options -Indexes +FollowSymLinks`

### Forcing HTTPS:
1. First install and enable HTTPS support (Let's Encrypt)
3. Enable mod_rewrite (create symlink for rewrite.load from mods-available to mods-enabled)
2. Edit `/etc/apache2/apache2.conf`, add lines:
```
<Directory /var/www/html/>
	RewriteEngine On
	RewriteCond %{HTTPS} off
	RewriteRule ^/?(.*) https://%{SERVER_NAME}/$1 [R,L]
</Directory>
```

## Other:
### Necessary Python modules:
(If pip is not installed execute command: `apt-get install python3-pip`)
* PyMySQL (`pip3 install PyMySQL`)
    * https://media.readthedocs.org/pdf/pymysql/latest/pymysql.pdf
* Pillow (either `pip3 install Pillow` or `apt-get install python3-pil`)
    * https://pillow.readthedocs.io/en/latest/installation.html
* Argon2_cffi (`pip3 install argon2_cffi`)
    * https://argon2-cffi.readthedocs.io/en/stable/
* Bleach (`pip3 install bleach`)
    * https://pypi.python.org/pypi/bleach
