# File Monitoring Dashboard

A comprehensive web-based dashboard for monitoring file ingestion and processing from 19 Linux servers across different timezones (PST, CST, EST).

## Features

- **Real-time Dashboard**: Monitor file ingestion status and processing statistics
- **File Tracking**: View detailed records of all incoming files with timestamps and processing status
- **Server Health Monitoring**: Track individual server status and file activity
- **Alert System**: Receive alerts for missing files and processing failures
- **Advanced Search**: Search files by type, server, status, and date range
- **Multi-timezone Support**: Automatic conversion between PST, CST, and EST timezones
- **Auto-refresh**: Dashboard automatically refreshes every 30 seconds
- **Responsive Design**: Works on desktop and mobile devices

## File Types Monitored

1. **SDM Files** - Every hour (3600 seconds)
2. **IME DCS Input Volume Report** - Every 24 hours (86400 seconds)
3. **Transaction Delay (trandelay.txt)** - Every 30 minutes (1800 seconds)
4. **CGI Status (cgi_status.txt)** - Every 30 minutes (1800 seconds)
5. **EAL Files (eal.txt)** - Every 30 minutes (1800 seconds)

## Technology Stack

- **Frontend**: HTML5, CSS3, JavaScript (ES6+)
- **Backend**: PHP 9.0+
- **Database**: Oracle Database (OCI8)
- **Server**: Apache/Nginx with PHP support

## Directory Structure

```
file-monitor-dashboard/
├── backend/
│   ├── api/
│   │   ├── get_alerts.php           # Get active alerts
│   │   ├── get_files.php            # Get file records
│   │   ├── get_servers.php          # Get server list
│   │   ├── get_server_health.php    # Get server health status
│   │   ├── get_statistics.php       # Get dashboard statistics
│   │   ├── health_check.php         # API health check
│   │   └── search_files.php         # Advanced search endpoint
│   ├── classes/
│   │   └── FileMonitor.php          # Core file monitoring class
│   └── config/
│       ├── config.php               # Global configuration
│       └── Database.php             # Oracle database connection
├── frontend/
│   ├── index.html                   # Main dashboard page
│   ├── css/
│   │   └── style.css                # Stylesheet
│   └── js/
│       └── dashboard.js             # JavaScript functionality
└── DATABASE_SCHEMA.sql              # Oracle database schema
```

## Installation

### Prerequisites

- PHP 9.0 or higher
- Apache or Nginx web server
- Oracle Database 11g or higher
- OCI8 extension for PHP
- Modern web browser

### Setup Steps

1. **Database Setup**
   ```sql
   -- Run the DATABASE_SCHEMA.sql file in your Oracle database
   sqlplus user/password@database @DATABASE_SCHEMA.sql
   ```

2. **Configure Database Connection**
   - Edit `backend/config/config.php`
   - Set your Oracle database credentials:
   ```php
   define('DB_HOST', 'your_host');
   define('DB_PORT', '1521');
   define('DB_SID', 'your_sid');
   define('DB_USER', 'your_username');
   define('DB_PASS', 'your_password');
   ```

3. **Create Required Directories**
   ```bash
   mkdir -p logs
   mkdir -p cache
   ```

4. **Set File Permissions**
   ```bash
   chmod 755 backend/
   chmod 755 frontend/
   chmod 777 logs/
   chmod 777 cache/
   ```

5. **Configure Web Server**
   - Point your document root to the `frontend/` directory
   - Ensure `.htaccess` rewrites are enabled if using Apache
   - API calls will be routed to `backend/api/`

## Usage

### Accessing the Dashboard

1. Open your browser and navigate to: `http://your-server/`
2. The dashboard will load with:
   - **Dashboard Tab**: Real-time statistics and recent alerts
   - **Files Tab**: Browse all file records with pagination
   - **Servers Tab**: View health status of all 19 servers
   - **Alerts Tab**: View all active monitoring alerts
   - **Search Tab**: Advanced search with multiple filters

### API Endpoints

All API endpoints return JSON responses:

#### Get File Records
```
GET /api/get_files.php?offset=0&limit=50&file_type=SDM&server_name=SERVER-01
```

#### Get Statistics
```
GET /api/get_statistics.php
```

#### Get Alerts
```
GET /api/get_alerts.php
```

#### Get Servers
```
GET /api/get_servers.php
```

#### Get Server Health
```
GET /api/get_server_health.php?server=SERVER-01
```

#### Search Files
```
POST /api/search_files.php
Content-Type: application/json

{
  "file_type": "SDM",
  "server_name": "SERVER-01",
  "status": "SUCCESS",
  "date_from": "2025-01-01",
  "date_to": "2025-01-31"
}
```

#### Health Check
```
GET /api/health_check.php
```

## Configuration

### Timezone Settings
The dashboard is configured to work in PST timezone by default. Servers in different timezones are automatically converted:
- **PST**: America/Los_Angeles
- **CST**: America/Chicago
- **EST**: America/New_York

### Auto-refresh Settings
Edit `frontend/js/dashboard.js` to change the auto-refresh interval:
```javascript
const AUTO_REFRESH_INTERVAL = 30000; // 30 seconds
```

### Alert Thresholds
Alerts are triggered when files haven't been received within 20% of their expected interval. Modify in `backend/classes/FileMonitor.php`:
- SDM: More than 72 minutes
- IME DCS: More than 28.8 hours
- TRANDELAY/CGI_STATUS/EAL: More than 36 minutes

## Database Views

Three helpful views are created automatically:

1. **v_file_statistics**: Daily file statistics by server and type
2. **v_missing_files**: Files that haven't been received within expected interval
3. **v_file_alerts**: Active alert records

## Logging

All errors and important events are logged to `logs/YYYY-MM-DD.log`. Check these files for troubleshooting.

## Performance Optimization

- Database queries use indexes for fast lookup
- Pagination limits results to 50 items per page
- Auto-refresh can be disabled for slower networks
- CSS and JavaScript are optimized and minified

## Security Considerations

1. **Database Credentials**: Store in environment variables, not in config.php
2. **Input Validation**: All API inputs are validated and sanitized
3. **CORS Headers**: API accepts requests from any origin (adjust if needed)
4. **Error Handling**: Detailed errors are logged, generic messages shown to users
5. **SQL Injection Prevention**: Uses parameterized queries with OCI8

## Troubleshooting

### Database Connection Issues
- Check Oracle TNS listener is running
- Verify OCI8 extension is installed: `php -m | grep oci`
- Confirm database credentials in config.php
- Check logs in `logs/` directory

### Files Not Appearing
- Verify files are being inserted into `file_monitoring` table
- Check timezone conversions are working correctly
- Review database schema and ensure all tables exist

### API Not Responding
- Check web server error logs
- Verify PHP 9.0+ is installed: `php -v`
- Test health check endpoint: `http://your-server/api/health_check.php`

## Support

For issues or questions, refer to:
- Database logs: `logs/YYYY-MM-DD.log`
- Web server error logs
- API health check: `/api/health_check.php`

## License

Internal use only - Accenture

## Version

1.0.0 - Initial Release (December 2025)
