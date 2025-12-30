# Installation & Configuration Guide

## File Monitoring Dashboard Setup

### System Requirements

- **OS**: Linux (CentOS/RHEL 7+, Ubuntu 18.04+)
- **Web Server**: Apache 2.4+ or Nginx 1.18+
- **PHP**: 9.0 or higher
- **Database**: Oracle 11g R2 or higher
- **Oracle Client**: 19c or compatible version
- **Memory**: Minimum 2GB RAM
- **Storage**: 10GB for logs and cache

### Step 1: Install PHP and Required Extensions

#### For CentOS/RHEL:
```bash
sudo yum install php php-cli php-common php-pdo
sudo yum install oracle-instantclient-basic oracle-instantclient-devel oracle-instantclient-sqlplus
```

#### For Ubuntu:
```bash
sudo apt-get update
sudo apt-get install php php-cli php-common
sudo apt-get install oracle-instantclient-basic oracle-instantclient-devel
```

#### Install PHP OCI8 Extension:
```bash
# Download and install PECL OCI8
pecl install oci8

# Add to php.ini
sudo bash -c 'echo "extension=oci8.so" >> /etc/php.ini'

# Or for PHP-FPM
sudo bash -c 'echo "extension=oci8.so" >> /etc/php/9.0/fpm/php.ini'

# Verify installation
php -m | grep oci
```

### Step 2: Configure Oracle Connection

#### Set Oracle Environment Variables:
```bash
# Add to ~/.bashrc or /etc/profile.d/oracle.sh
export ORACLE_HOME=/usr/lib/oracle/19.0/client64
export LD_LIBRARY_PATH=$ORACLE_HOME/lib:$LD_LIBRARY_PATH
export PATH=$ORACLE_HOME/bin:$PATH
export TNS_ADMIN=$ORACLE_HOME/network/admin
```

#### Create TNS Names Entry:
```bash
# Edit $TNS_ADMIN/tnsnames.ora
your_database = (DESCRIPTION =
    (ADDRESS = (PROTOCOL = TCP)(HOST = your_oracle_host)(PORT = 1521))
    (CONNECT_DATA =
        (SID = your_sid)
    )
)
```

#### Test Connection:
```bash
sqlplus username/password@your_database
```

### Step 3: Set Up Database Schema

```bash
# Connect to Oracle and run the schema script
sqlplus username/password@your_database < DATABASE_SCHEMA.sql

# Or run line by line in SQL*Plus
sqlplus username/password@your_database
SQL> @DATABASE_SCHEMA.sql
```

### Step 4: Configure Web Server

#### For Apache:

1. **Create Virtual Host** (`/etc/apache2/sites-available/dashboard.conf`):
```apache
<VirtualHost *:80>
    ServerName your-dashboard.com
    DocumentRoot /var/www/html/file-monitor-dashboard/frontend

    <Directory /var/www/html/file-monitor-dashboard/frontend>
        AllowOverride All
        Order allow,deny
        Allow from all
    </Directory>

    <Directory /var/www/html/file-monitor-dashboard/backend/api>
        AllowOverride All
        <IfModule mod_php.c>
            php_flag display_errors Off
            php_value memory_limit 256M
        </IfModule>
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/dashboard_error.log
    CustomLog ${APACHE_LOG_DIR}/dashboard_access.log combined
</VirtualHost>
```

2. **Enable Module and Site**:
```bash
sudo a2enmod rewrite
sudo a2enmod php9.0
sudo a2ensite dashboard
sudo systemctl restart apache2
```

#### For Nginx:

Create `/etc/nginx/sites-available/dashboard`:
```nginx
server {
    listen 80;
    server_name your-dashboard.com;
    
    root /var/www/html/file-monitor-dashboard/frontend;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/run/php/php9.0-fpm.sock;
    }

    location ~ /\.ht {
        deny all;
    }

    error_log /var/log/nginx/dashboard_error.log;
    access_log /var/log/nginx/dashboard_access.log;
}
```

Enable and restart:
```bash
sudo ln -s /etc/nginx/sites-available/dashboard /etc/nginx/sites-enabled/
sudo systemctl restart nginx
```

### Step 5: Configure Application

1. **Copy Configuration Files**:
```bash
cp backend/config/config.php.example backend/config/config.php
cp .env.example .env
```

2. **Update config.php**:
```bash
nano backend/config/config.php
```

Set these values:
```php
define('DB_HOST', 'your_oracle_host');
define('DB_SID', 'your_oracle_sid');
define('DB_USER', 'your_oracle_user');
define('DB_PASS', 'your_oracle_password');
```

3. **Create Directories**:
```bash
mkdir -p logs cache
chmod 777 logs cache
```

### Step 6: File Permissions

```bash
# Set proper permissions
sudo chown -R www-data:www-data /var/www/html/file-monitor-dashboard
sudo chmod 755 /var/www/html/file-monitor-dashboard
sudo chmod 755 /var/www/html/file-monitor-dashboard/backend
sudo chmod 777 /var/www/html/file-monitor-dashboard/logs
sudo chmod 777 /var/www/html/file-monitor-dashboard/cache

# Or for Nginx (usually nginx:nginx)
sudo chown -R nginx:nginx /var/www/html/file-monitor-dashboard
```

### Step 7: Verify Installation

```bash
# Test database connection
curl http://your-dashboard.com/api/health_check.php

# Expected response:
# {
#   "status": "success",
#   "message": "Health check completed",
#   "data": {
#     "status": "healthy",
#     "database": "connected",
#     ...
#   }
# }
```

### Step 8: Configure Data Import

Set up a cron job to import file records from your Oracle tables:

```bash
# Add to crontab
crontab -e

# Example: Import file records every 5 minutes
*/5 * * * * /usr/bin/php /var/www/html/file-monitor-dashboard/backend/jobs/import_files.php

# Example: Check for missing files every hour
0 * * * * /usr/bin/php /var/www/html/file-monitor-dashboard/backend/jobs/check_alerts.php
```

### Step 9: Set Up SSL/HTTPS (Optional but Recommended)

```bash
# Install Let's Encrypt certificate
sudo certbot certonly --standalone -d your-dashboard.com

# For Apache
sudo certbot --apache -d your-dashboard.com

# For Nginx
sudo certbot --nginx -d your-dashboard.com
```

Update Virtual Host for HTTPS:
```apache
<VirtualHost *:443>
    ...
    SSLEngine on
    SSLCertificateFile /etc/letsencrypt/live/your-dashboard.com/fullchain.pem
    SSLCertificateKeyFile /etc/letsencrypt/live/your-dashboard.com/privkey.pem
</VirtualHost>
```

### Step 10: Monitoring and Maintenance

1. **Check Logs**:
```bash
tail -f logs/$(date +%Y-%m-%d).log
tail -f /var/log/apache2/dashboard_error.log
```

2. **Monitor Disk Usage**:
```bash
du -sh logs/
du -sh cache/
```

3. **Cleanup Old Logs** (Optional):
```bash
# Add to crontab to clean logs older than 90 days
0 2 * * * find /var/www/html/file-monitor-dashboard/logs -type f -name "*.log" -mtime +90 -delete
```

### Troubleshooting

#### OCI8 Connection Issues:
```bash
# Check Oracle client installation
ls -la $ORACLE_HOME/lib

# Test connection
sqlplus username/password@database

# Check PHP configuration
php -i | grep oci
```

#### Permission Denied Errors:
```bash
# Check file ownership
ls -la /var/www/html/file-monitor-dashboard

# Fix permissions
sudo chown -R www-data:www-data /var/www/html/file-monitor-dashboard
sudo chmod -R 755 /var/www/html/file-monitor-dashboard
sudo chmod 777 /var/www/html/file-monitor-dashboard/{logs,cache}
```

#### Database Connection Timeout:
```bash
# Check Oracle listener
sqlplus /nolog
SQL> connect username/password@database
# If successful, issue is with TNS configuration

# Check firewall
sudo iptables -L | grep 1521
```

### Performance Tuning

1. **Enable Query Caching**:
```bash
# In backend/config/config.php
define('ENABLE_CACHE', true);
define('CACHE_TTL', 300); // 5 minutes
```

2. **Increase PHP Memory Limit**:
```bash
# In php.ini
memory_limit = 512M
```

3. **Optimize Database Indexes**:
```sql
-- Analyze table statistics
ANALYZE TABLE file_monitoring COMPUTE STATISTICS;

-- Check index usage
SELECT * FROM all_indexes WHERE table_name = 'FILE_MONITORING';
```

### Support & Contact

For issues or questions:
- Review logs in `logs/` directory
- Check `/api/health_check.php` endpoint
- Review application error messages
- Contact your system administrator

---

**Version**: 1.0.0  
**Last Updated**: December 2025
