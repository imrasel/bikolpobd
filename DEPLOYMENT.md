# Bagisto Deployment Guide for Hostinger Shared Hosting

This guide will help you deploy your Bagisto ecommerce website to Hostinger shared hosting.

## Prerequisites

- Hostinger shared hosting account
- SSH access enabled (recommended)
- Git installed on hosting (usually available by default)
- MySQL database created in Hostinger control panel
- PHP 8.1+ and Composer available

## Default Admin Credentials

**IMPORTANT**: Change these credentials after first login!

- **Admin URL**: `https://yourdomain.com/admin`
- **Email**: `admin@example.com`
- **Password**: `admin123`

## Deployment Steps

### 1. Prepare Database on Hostinger

1. Log into your Hostinger control panel (hPanel)
2. Navigate to "Databases" → "MySQL Databases"
3. Create a new database
4. Create a new database user with a strong password
5. Assign the user to the database with all privileges
6. Note down:
   - Database name
   - Database username
   - Database password
   - Database host (usually `localhost`)

### 2. Upload Files to Hostinger

#### Option A: Using Git (Recommended)

1. Connect to your Hostinger hosting via SSH
2. Navigate to your domain's directory (usually `~/domains/yourdomain.com` or `~/public_html`)
3. Clone your repository:
   ```bash
   git clone <your-repository-url> .
   ```
4. Install Composer dependencies:
   ```bash
   composer install --optimize-autoloader --no-dev
   ```

#### Option B: Using File Manager/FTP

1. Zip your entire project directory
2. Upload the zip file to your hosting
3. Extract it to your domain's directory
4. Install Composer dependencies via SSH or Terminal in Hostinger

### 3. Configure Environment

1. Copy the `.env.example` file to `.env`:
   ```bash
   cp .env.example .env
   ```

2. Edit the `.env` file with your Hostinger database credentials:
   ```
   APP_NAME=Bagisto
   APP_ENV=production
   APP_DEBUG=false
   APP_URL=https://yourdomain.com
   APP_ADMIN_URL=admin

   DB_CONNECTION=mysql
   DB_HOST=localhost
   DB_PORT=3306
   DB_DATABASE=your_database_name
   DB_USERNAME=your_database_user
   DB_PASSWORD=your_database_password
   ```

3. Generate application key:
   ```bash
   php artisan key:generate
   ```

### 4. Set Correct Permissions

```bash
chmod -R 755 storage bootstrap/cache
chmod -R 775 storage bootstrap/cache
chown -R <your-user>:<your-group> storage bootstrap/cache
```

For Hostinger, you might need:
```bash
find storage -type f -exec chmod 664 {} \;
find storage -type d -exec chmod 775 {} \;
find bootstrap/cache -type f -exec chmod 664 {} \;
find bootstrap/cache -type d -exec chmod 775 {} \;
```

### 5. Run Migrations and Seeders

If you're deploying a fresh installation:
```bash
php artisan bagisto:install
```

Or if you already have a local database and want to migrate:
```bash
php artisan migrate
php artisan db:seed
```

### 6. Link Storage

```bash
php artisan storage:link
```

### 7. Optimize for Production

```bash
php artisan config:cache
php artisan route:cache
php artisan view:cache
```

### 8. Configure Document Root

In Hostinger control panel:

1. Go to "Websites" → Select your domain → "Advanced"
2. Set the document root to: `/public_html/public` (or your path + `/public`)
3. Save changes

**Note**: If you cannot change the document root, the root `.htaccess` file will redirect all requests to the `public` folder automatically.

### 9. Set Up SSL Certificate

1. In Hostinger control panel, go to "SSL"
2. Enable free SSL certificate for your domain
3. Force HTTPS redirection

### 10. Post-Deployment Checklist

- [ ] Test the website frontend: `https://yourdomain.com`
- [ ] Test the admin panel: `https://yourdomain.com/admin`
- [ ] Log in with default credentials
- [ ] Change admin email and password immediately
- [ ] Test product creation, cart functionality, checkout
- [ ] Configure email settings in admin panel
- [ ] Configure payment gateways
- [ ] Configure shipping methods
- [ ] Test order placement

## Important Security Notes

1. **Change Default Admin Credentials** immediately after deployment
2. Set `APP_DEBUG=false` in production
3. Set `APP_ENV=production`
4. Use strong database passwords
5. Keep `.env` file secure (it's already in `.gitignore`)
6. Regularly update Bagisto and dependencies

## Troubleshooting

### 500 Internal Server Error
- Check file permissions (755 for folders, 644 for files)
- Check `.htaccess` file exists in `public` folder
- Check PHP version (needs 8.1+)
- Check error logs in `storage/logs/laravel.log`

### Database Connection Error
- Verify database credentials in `.env`
- Ensure database exists
- Check if database user has proper privileges

### Assets Not Loading
- Run `php artisan storage:link`
- Clear cache: `php artisan cache:clear`
- Rebuild assets if needed: `npm run build`

### White Screen
- Enable debug mode temporarily: `APP_DEBUG=true`
- Check `storage/logs/laravel.log`
- Ensure all Composer dependencies are installed

## Updating Bagisto

1. Backup your database and files
2. Pull latest changes: `git pull origin main`
3. Update dependencies: `composer install --no-dev`
4. Run migrations: `php artisan migrate`
5. Clear caches:
   ```bash
   php artisan cache:clear
   php artisan config:clear
   php artisan route:clear
   php artisan view:clear
   ```
6. Rebuild caches:
   ```bash
   php artisan config:cache
   php artisan route:cache
   php artisan view:cache
   ```

## Support

- Bagisto Documentation: https://devdocs.bagisto.com/
- Bagisto Forums: https://forums.bagisto.com/
- GitHub Issues: https://github.com/bagisto/bagisto/issues

## Additional Hostinger Resources

- Hostinger Knowledge Base: https://support.hostinger.com/
- PHP Version Management: Check hPanel → PHP Configuration
- Cron Jobs: Set up in hPanel → Advanced → Cron Jobs (if needed for queue workers)
