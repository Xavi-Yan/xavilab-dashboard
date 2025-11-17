# XaviLab V2Board Dashboard  Deployment with aaPanel

## Table of Contents
1. [Configure aaPanel](#1-configure-aapanel)
2. [Install Redis and fileinfo](#2-install-redis-and-fileinfo)
3. [Remove Disabled Functions](#3-remove-disabled-functions)
4. [Add Website](#4-add-website)
5. [Install V2Board](#5-install-v2board)
6. [Configure Site Directory and URL Rewrite](#6-configure-site-directory-and-url-rewrite)
7. [Configure Cron Job](#7-configure-cron-job)
8. [Start Queue Service](#8-start-queue-service)
9. [Common Issues](#common-issues)

## Overview

aaPanel is the international version of BaoTa (bt.cn). This guide will walk you through deploying V2Board using aaPanel on CentOS 7+.

> **Important:** It is strongly recommended to use CentOS 7+ for installing aaPanel. Other systems may have unknown issues.

## 1. Configure aaPanel

### Installation

First, you need to select your system on the aaPanel website to get the installation method. This guide uses CentOS 7+ as the system environment.

```bash
# Latest script can be obtained from the aaPanel official website
yum install -y wget && wget -O install.sh http://www.aapanel.com/script/install_6.0.sh && bash install.sh
```

### Environment Setup

After installation is complete, log into aaPanel to install the environment.

Select the LNMP environment installation method and check the following:

- ☑️ Nginx 1.17
- ☑️ MySQL 5.6
- ☑️ PHP 7.4

Select **Fast** compilation mode and proceed with the installation.

## 2. Install Redis and fileinfo

Navigate to: **aaPanel Panel → App Store → Find PHP 7.4 → Click Setting → Install extensions**

Install the following extensions:
- `redis`
- `fileinfo`

## 3. Remove Disabled Functions

Navigate to: **aaPanel Panel → App Store → Find PHP 7.4 → Click Setting → Disabled functions**

Remove the following functions from the disabled list:
- `putenv`
- `proc_open`
- `pcntl_alarm`
- `pcntl_signal`

## 4. Add Website

Navigate to: **aaPanel Panel → Website → Add site**

Configure the following:
- **Domain**: Enter your domain name that points to the server
- **Database**: Select MySQL
- **PHP Version**: Select PHP 7.4

## 5. Install V2Board

After logging into the server via SSH, navigate to the site directory, for example: `/www/wwwroot/your-site-domain`

**All commands below must be executed in the site directory.**

### Remove Default Files

```bash
# Remove files in the directory
chattr -i .user.ini
rm -rf .htaccess 404.html index.html .user.ini
```

### Clone from GitHub

```bash
git clone https://github.com/Xavi-Yan/xavilab-dashboard.git ./
```

### Install Dependencies and V2Board

```bash
sh init.sh
```

Follow the prompts to complete the installation.

## 6. Configure Site Directory and URL Rewrite

### Configure Running Directory

Edit the added site → **Site directory → Running directory** → Select `/public` → Save

### Configure URL Rewrite

Edit the added site → **URL rewrite** → Add the following rewrite rules:

```nginx
location /downloads {
}

location / { 
    try_files $uri $uri/ /index.php$is_args$query_string; 
}

location ~ .*\.(js|css)?$ {
    expires 1h;
    error_log off;
    access_log /dev/null; 
}
```

## 7. Configure Cron Job

Navigate to: **aaPanel Panel → Cron**

Create a new cron job with the following settings:
- **Type of Task**: Shell Script
- **Name of Task**: v2board
- **Period**: N Minutes → 1 Minute
- **Script content**: `php /www/wwwroot/your-path/artisan schedule:run`

This will create a cron job that executes every 1 minute.

## 8. Start Queue Service

V2Board's system strongly depends on the queue service. You must start the queue service for V2Board to function properly. This example uses Supervisor in aaPanel to manage the queue service.

### Install Supervisor

Navigate to: **aaPanel Panel → App Store → Tools**

Find and install Supervisor. After installation, click **Settings → Add Daemon** and configure as follows:

- **Name**: V2board
- **Run User**: www
- **Run Dir**: Site directory
- **Start Command**: `php artisan horizon`
- **Processes**: 1

Click **Confirm** to add and run the service.

## Common Issues

### Q: 500 Error
**A:** Check the site root directory permissions (recursive 755) to ensure the directory has write permissions. This could also be caused by:
- Redis extension not installed
- Redis not running properly

You can check the logs in `storage/logs` to troubleshoot errors, or:
- Enable debug mode
- Disable cross-site protection in site settings

---

## Additional Notes

- Ensure your domain is properly pointed to your server's IP address
- Make sure all required ports are open in your firewall
- Keep your aaPanel and all components updated
- Regularly backup your database and files

## Resources

- [V2Board Official Documentation](https://v2board.com)
- [aaPanel Official Website](https://www.aapanel.com)
- [V2Board GitHub Repository](https://github.com/v2board/v2board)

---

**Version**: v1.7.4  
**Last Updated**: November 17, 2025
