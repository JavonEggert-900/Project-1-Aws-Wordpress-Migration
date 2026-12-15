# Aws-Wordpress-Migration
WordPress on AWS EC2 with Apache, MySQL and PHP. Legacy system migration with database dump and restore.
# WordPress on AWS EC2: Legacy System Migration

A WordPress site moved onto AWS the way a legacy web app would be: a virtual server, the LAMP stack (Apache, MySQL, PHP), WordPress on top, and a database dump and restore to prove the data can be moved. Everything was built by hand in the AWS console and over SSH.

When the build finished, the WordPress setup screen loaded at the instance's public IP, which confirmed the whole stack worked end to end.

## Status

Built and verified on Sep 29, 2026. The instance was terminated afterward to avoid charges, so there is no live URL. The screenshots below show each checkpoint.

## Architecture

```
Browser
  |
  v  HTTP (port 80)
EC2 instance (Ubuntu 24.04 LTS, t3.micro, default VPC, public IP)
  |
  |-- Apache   serves files from /var/www/html
  |-- PHP      runs the WordPress code
  |-- MySQL    holds wordpress_db, accessed by a dedicated user
```

- Inbound rules on the security group: SSH (22) for me and HTTP (80) for visitors.
- MySQL is only reachable from the server itself (`localhost`). It is not exposed to the internet.
- WordPress connects to MySQL with its own limited user, not root.

## Tools and environment

- AWS: EC2 (Ubuntu 24.04 LTS, t3.micro), security groups, key pair
- Built manually in the AWS console, no Terraform
- Apache 2, PHP, MySQL, WordPress (latest release)
- `systemctl`, `mysql_secure_installation`, `mysqldump`, `wget`, `tar`, `nano`
- macOS terminal and VS Code for local work

## Repository layout

```
README.md             This guide
images/               Screenshots used in this README
```

## Prerequisites

- An AWS account (free tier is enough)
- A key pair (`.pem` file) downloaded when launching the instance
- A terminal with SSH
- Your public IP, for the SSH rule on the security group

## Deployment guide

Screenshots are numbered in the order they appear.

### 1. Launch the EC2 instance

Launched an Ubuntu Server 24.04 LTS instance on a t3.micro with a new key pair. The security group allows SSH (22) and HTTP (80). Without port 80 open, the site would time out at the end.

**Instance running**

![EC2 instance running](images/01-ec2-running.png)

### 2. Connect over SSH

```bash
chmod 400 your-key.pem
ssh -i "your-key.pem" ubuntu@your-public-dns-or-ip
```

`chmod 400` locks down the key file. SSH refuses to use a key that other users can read.

**Logged in to the instance**

![SSH login](images/02-ssh-login.png)

### 3. Update the system and install Apache, PHP and MySQL

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install apache2 -y
sudo apt install php libapache2-mod-php php-mysql -y
sudo apt install mysql-server -y
```

- Updating first means everything installs on a patched system.
- Apache serves the web pages.
- PHP runs WordPress's code, and `php-mysql` lets PHP talk to the database.
- MySQL stores the site's content.

### 4. Check Apache in a browser

Opened `http://<public-ip>` and the Apache default page loaded, which proves the web server works and port 80 is open before anything else is built on top of it.

**Apache default page**

![Apache default page](images/03-apache-default-page.png)

### 5. Start and enable the services, then check them

```bash
sudo systemctl start apache2
sudo systemctl start mysql
sudo systemctl enable apache2
sudo systemctl enable mysql

sudo systemctl status apache2
sudo systemctl status mysql
```

`start` launches a service now. `enable` makes it start again after a reboot. Both should show `active (running)`.

**Apache running**

![Apache status](images/04-apache-status.png)

**MySQL running**

![MySQL status](images/05-mysql-status.png)

### 6. Secure MySQL

```bash
sudo mysql_secure_installation
```

Chose the MEDIUM password policy (enter `1` at the prompt), removed anonymous users, disallowed remote root login, removed the test database and reloaded the privilege tables. On Ubuntu the script skips the root password because root uses `auth_socket` (see troubleshooting #1 and #2).

### 7. Download and deploy WordPress

```bash
wget https://wordpress.org/latest.tar.gz
tar -xvzf latest.tar.gz
sudo mv wordpress/* /var/www/html/
sudo chown -R www-data:www-data /var/www/html/
sudo chmod -R 755 /var/www/html/
```

- Apache only serves files from `/var/www/html/`, so WordPress has to live there.
- Apache runs as the `www-data` user, so that user needs to own the files.
- The order matters: download, extract, move, then set ownership.

### 8. Create the database and a dedicated user

```bash
sudo mysql -u root -p
```

```sql
CREATE DATABASE wordpress_db;
CREATE USER 'wordpress_user'@'localhost' IDENTIFIED BY 'your_password';
GRANT ALL PRIVILEGES ON wordpress_db.* TO 'wordpress_user'@'localhost';
FLUSH PRIVILEGES;
SHOW DATABASES;
EXIT;
```

WordPress gets its own user with access to one database only. If that user were ever compromised, nothing else in MySQL would be exposed.

**wordpress_db created**

![SHOW DATABASES](images/06-show-databases.png)

### 9. Point WordPress at the database

```bash
sudo mv /var/www/html/wp-config-sample.php /var/www/html/wp-config.php
sudo nano /var/www/html/wp-config.php
```

```php
define( 'DB_NAME', 'wordpress_db' );
define( 'DB_USER', 'wordpress_user' );
define( 'DB_PASSWORD', 'your_password' );
```

These three values must match what was created in MySQL in step 8. The password is covered in the screenshot.

**wp-config.php with the database settings (password redacted)**

![wp-config.php](images/07-wp-config-redacted.png)

### 10. Restart Apache, remove the default page and open the site

```bash
sudo systemctl restart apache2
sudo rm /var/www/html/index.html
```

Apache serves `index.html` before `index.php`, so the default page has to go or WordPress never shows. Then opened `http://<public-ip>` and the WordPress setup screen loaded.

**WordPress setup screen**

![WordPress setup](images/08-wordpress-setup.png)

### 11. Dump and restore the database

```bash
mysqldump -u wordpress_user -p --no-tablespaces wordpress_db > wordpress_db_backup.sql
ls -lh wordpress_db_backup.sql

mysql -u wordpress_user -p wordpress_db < wordpress_db_backup.sql
```

`>` writes the dump into a file. `<` feeds the file back into MySQL. In a real migration this is how data moves from the old server to the new one.

**Database dump**

![mysqldump](images/09-mysqldump.png)

### 12. Teardown

1. Terminate the EC2 instance in the console.
2. Check EC2, Elastic IPs and Volumes for anything left over that could still bill.
3. Optionally delete the security group and key pair.

## Key commands at a glance

| Task | Command |
|---|---|
| Download a file | `wget <url>` |
| Extract an archive | `tar -xvzf latest.tar.gz` |
| Keep a service running after reboot | `sudo systemctl enable <service>` |
| Check a service | `sudo systemctl status <service>` |
| Back up a database | `mysqldump ... > file.sql` |
| Restore a database | `mysql ... < file.sql` |

## Troubleshooting

Four things came up during the build. None were blockers, but each one is worth knowing.

### 1. Password policy prompt rejected my input

**Symptom:** `mysql_secure_installation` repeated "Invalid option provided" three times.

**Cause:** The prompt asks for a number (0 = LOW, 1 = MEDIUM, 2 = STRONG) to pick a validation policy. I typed a password and then the word "Medium" instead.

**Fix:** Entered `1`. The policy only sets how strict future passwords must be.

### 2. mysql_secure_installation skipped the root password

**Symptom:** The script printed "Skipping password set for root as authentication with auth_socket is used by default."

**Cause:** On Ubuntu, MySQL root uses `auth_socket` authentication. Login is tied to the Linux user through `sudo`, not a MySQL password. This is the default behavior, not an error.

**Fix:** Nothing to fix. I kept using `sudo mysql` for admin work and created a separate password-based user for WordPress.

### 3. wget timed out downloading WordPress

**Symptom:**

```
Connecting to wordpress.org (wordpress.org)|66.6.42.252|:443... failed: Connection timed out.
```

**Cause:** The download is outbound traffic from the instance, so it depends on the security group's outbound rules, not the inbound ones I had set up for SSH and HTTP. SSH working did not prove outbound access worked.

**Fix:** Checked the outbound rules on the security group, confirmed all outbound traffic was allowed, and ran `wget` again. It downloaded the 34 MB archive successfully.

### 4. mysqldump printed a PROCESS privilege error

**Symptom:**

```
mysqldump: Error: 'Access denied; you need (at least one of) the PROCESS privilege(s) for this operation' when trying to dump tablespaces
```

The dump file was still created (about 121 KB).

**Cause:** By default `mysqldump` also tries to dump tablespace metadata, which needs a privilege the limited WordPress user does not have. The table data itself was not affected.

**Fix:** Added the `--no-tablespaces` flag:

```bash
mysqldump -u wordpress_user -p --no-tablespaces wordpress_db > wordpress_db_backup.sql
```

The rerun finished with no errors.

## Known limitations

- The site is served over plain HTTP. No SSL certificate was installed, so there is no HTTPS.
- Built by hand in the console, so it is not repeatable the way Terraform would be.
- The web server and database share one instance, so there is no separation or failover.
- `chmod -R 755` on everything is fine for a lab. A production setup would use 755 for directories and 644 for files.
- The public IP changes if the instance is stopped and started. An Elastic IP would fix that.
- The backup is a manual dump with no schedule and no off-server copy.

## Key skills demonstrated

- Provisioning and connecting to a Linux server on EC2
- Installing and running a LAMP stack
- Managing services with systemd
- Hardening MySQL and using least-privilege database users
- Deploying an application and wiring it to its database
- Security group basics, inbound and outbound
- Database backup and restore with `mysqldump`
- Troubleshooting and technical documentation

## Lessons learned

- Order matters. Each step depends on the one before it, from install to secure to configure.
- Security group rules go both ways. Inbound controls who reaches the server, outbound controls what the server can reach.
- An open port is not the same as working HTTPS. Encryption also needs a certificate.
- Read the output before moving on. Most of the errors here were explained right in the terminal.
- Take screenshots as you go instead of rebuilding the evidence at the end.
