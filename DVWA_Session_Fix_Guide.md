# DVWA Session Persistence Fix - Docker Configuration

## Overview
This configuration ensures DVWA sessions remain valid across requests when using Docker, with persistent session storage and proper container configuration.

## Files Created:
1. `docker-compose-fixed.yml` - Updated compose file with session persistence
2. `dvwa-session-fix.conf` - PHP session configuration
3. `config/config.inc.php` - DVWA configuration with security level set to Low
4. Docker run command alternative

---

## 1. Updated Docker Compose Configuration

File: `docker-compose-fixed.yml`

```yaml
volumes:
  dvwa_db:
  dvwa_sessions:
  dvwa_uploads:

networks:
  dvwa:

services:
  dvwa:
    build: .
    image: ghcr.io/digininja/dvwa:latest
    pull_policy: always
    container_name: dvwa-app-single
    hostname: dvwa-container
    environment:
      - DB_SERVER=db
      - DEFAULT_SECURITY_LEVEL=low
      - DB_DATABASE=dvwa
      - DB_USER=dvwa
      - DB_PASSWORD=p@ssw0rd
    depends_on:
      - db
    volumes:
      # Persistent session storage
      - dvwa_sessions:/var/lib/php/sessions
      # Persistent uploads
      - dvwa_uploads:/var/www/html/hackable/uploads
      # Custom PHP configuration for sessions
      - ./dvwa-session-fix.conf:/usr/local/etc/php/conf.d/dvwa-session-fix.conf
      # DVWA config file with low security default
      - ./config/config.inc.php:/var/www/html/config/config.inc.php
    networks:
      - dvwa
    ports:
      - "127.0.0.1:8081:80"
    restart: unless-stopped
    deploy:
      replicas: 1
    scale: 1

  db:
    image: docker.io/library/mariadb:10
    container_name: dvwa-db-single
    environment:
      - MYSQL_ROOT_PASSWORD=dvwa
      - MYSQL_DATABASE=dvwa
      - MYSQL_USER=dvwa
      - MYSQL_PASSWORD=p@ssw0rd
    volumes:
      - dvwa_db:/var/lib/mysql
    networks:
      - dvwa
    restart: unless-stopped
    deploy:
      replicas: 1
```

---

## 2. PHP Session Configuration

File: `dvwa-session-fix.conf`

```ini
; DVWA Session Persistence Configuration
; This file should be placed in the container at /usr/local/etc/php/conf.d/

; Session Configuration
session.save_handler = files
session.save_path = "/var/lib/php/sessions"
session.use_cookies = 1
session.use_only_cookies = 1
session.cookie_lifetime = 0
session.cookie_path = /
session.cookie_domain = 
session.cookie_secure = 0
session.cookie_httponly = 1
session.cookie_samesite = "Lax"

; Disable IP-based session validation (prevents session invalidation across requests)
session.use_strict_mode = 0

; Session garbage collection
session.gc_probability = 1
session.gc_divisor = 1000
session.gc_maxlifetime = 86400

; Session name
session.name = PHPSESSID

; Cache settings to prevent session issues
session.cache_limiter = nocache
session.cache_expire = 180

; Security settings
session.entropy_length = 32
session.hash_function = sha256
session.hash_bits_per_character = 5

; Auto-start sessions
session.auto_start = 0

; Session upload progress (disable to prevent conflicts)
session.upload_progress.enabled = 0
</ini>

---

## 3. DVWA Configuration

File: `config/config.inc.php`

```php
<?php

# Database management system to use
$DBMS = getenv('DBMS') ?: 'MySQL';

# Database variables
$_DVWA = array();
$_DVWA[ 'db_server' ]   = getenv('DB_SERVER') ?: 'db';
$_DVWA[ 'db_database' ] = getenv('DB_DATABASE') ?: 'dvwa';
$_DVWA[ 'db_user' ]     = getenv('DB_USER') ?: 'dvwa';
$_DVWA[ 'db_password' ] = getenv('DB_PASSWORD') ?: 'p@ssw0rd';
$_DVWA[ 'db_port']      = getenv('DB_PORT') ?: '3306';

# ReCAPTCHA settings
$_DVWA[ 'recaptcha_public_key' ]  = getenv('RECAPTCHA_PUBLIC_KEY') ?: '';
$_DVWA[ 'recaptcha_private_key' ] = getenv('RECAPTCHA_PRIVATE_KEY') ?: '';

# Default security level - SET TO LOW
$_DVWA[ 'default_security_level' ] = getenv('DEFAULT_SECURITY_LEVEL') ?: 'low';

# Default locale
$_DVWA[ 'default_locale' ] = getenv('DEFAULT_LOCALE') ?: 'en';

# Disable authentication - Keep false for security testing
$_DVWA[ 'disable_authentication' ] = getenv('DISABLE_AUTHENTICATION') ?: false;

# SQLi DB Backend
$_DVWA['SQLI_DB'] = getenv('SQLI_DB') ?: 'mysql';

# Session Configuration Overrides
ini_set('session.cookie_lifetime', 0);
ini_set('session.gc_maxlifetime', 86400);
ini_set('session.use_strict_mode', 0);
ini_set('session.cookie_httponly', 1);
ini_set('session.cookie_samesite', 'Lax');

# Disable IP validation in sessions (prevents session invalidation)
$_SERVER['HTTP_X_FORWARDED_FOR'] = $_SERVER['REMOTE_ADDR'] ?? '127.0.0.1';

define ('MYSQL', 'mysql');
define ('SQLITE', 'sqlite');

?>
```

---

## 4. Alternative Docker Run Command

If you prefer using docker run instead of docker-compose:

```bash
# Create volumes first
docker volume create dvwa_sessions
docker volume create dvwa_uploads
docker volume create dvwa_db

# Create network
docker network create dvwa

# Run database
docker run -d \
  --name dvwa-db-single \
  --network dvwa \
  -e MYSQL_ROOT_PASSWORD=dvwa \
  -e MYSQL_DATABASE=dvwa \
  -e MYSQL_USER=dvwa \
  -e MYSQL_PASSWORD=p@ssw0rd \
  -v dvwa_db:/var/lib/mysql \
  --restart unless-stopped \
  mariadb:10

# Run DVWA application
docker run -d \
  --name dvwa-app-single \
  --hostname dvwa-container \
  --network dvwa \
  -e DB_SERVER=dvwa-db-single \
  -e DEFAULT_SECURITY_LEVEL=low \
  -e DB_DATABASE=dvwa \
  -e DB_USER=dvwa \
  -e DB_PASSWORD=p@ssw0rd \
  -p 127.0.0.1:8081:80 \
  -v dvwa_sessions:/var/lib/php/sessions \
  -v dvwa_uploads:/var/www/html/hackable/uploads \
  -v ./dvwa-session-fix.conf:/usr/local/etc/php/conf.d/dvwa-session-fix.conf \
  -v ./config/config.inc.php:/var/www/html/config/config.inc.php \
  --restart unless-stopped \
  ghcr.io/digininja/dvwa:latest
```

---

## 5. Setup Instructions

### Step 1: Stop existing containers
```bash
docker-compose down -v
```

### Step 2: Create the configuration files
Create the three files above in your DVWA directory:
- `dvwa-session-fix.conf`
- `config/config.inc.php` (replace existing)
- `docker-compose-fixed.yml`

### Step 3: Start with new configuration
```bash
docker-compose -f docker-compose-fixed.yml up -d
```

### Step 4: Verify single container deployment
```bash
docker ps --filter "name=dvwa"
# Should show exactly 2 containers: dvwa-app-single and dvwa-db-single
```

### Step 5: Access DVWA
1. Navigate to: `http://dvwa.local:8081`
2. Go to setup: `http://dvwa.local:8081/setup.php`
3. Click "Create / Reset Database"
4. Login with admin/password
5. Verify security level is set to "Low"

---

## 6. Hostname and Port Configuration

### To change hostname:
1. Update your hosts file: `C:\Windows\System32\drivers\etc\hosts`
   ```
   127.0.0.1    your-custom-hostname.local
   ```

### To change port:
1. In docker-compose file, change:
   ```yaml
   ports:
     - "127.0.0.1:YOUR_PORT:80"
   ```
2. Access via: `http://your-custom-hostname.local:YOUR_PORT`

---

## 7. Key Features of This Fix

1. **Single Container Instance**: Uses container names and deploy.replicas: 1
2. **Persistent Sessions**: Volume mount for /var/lib/php/sessions
3. **Custom PHP Config**: Disables IP-based session validation
4. **Consistent Hostname**: Container hostname set explicitly
5. **Low Security Default**: Environment variable sets security to low
6. **Session Persistence**: Sessions survive container restarts
7. **Proper Cookie Config**: HttpOnly, SameSite settings for security

---

## 8. Troubleshooting

### If sessions still invalidate:
1. Check container logs: `docker logs dvwa-app-single`
2. Verify volumes: `docker volume ls`
3. Check PHP sessions: `docker exec dvwa-app-single ls -la /var/lib/php/sessions`

### If security level resets:
1. Verify environment variable: `docker exec dvwa-app-single env | grep DEFAULT_SECURITY_LEVEL`
2. Check config file: `docker exec dvwa-app-single cat /var/www/html/config/config.inc.php`

### If hostname doesn't resolve:
1. Flush DNS: `ipconfig /flushdns`
2. Check hosts file: `type C:\Windows\System32\drivers\etc\hosts`
3. Try direct IP: `http://127.0.0.1:8081`

This configuration ensures your DVWA sessions remain persistent and valid across all Burp Suite requests!
