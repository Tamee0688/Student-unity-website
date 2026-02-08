# Fix Localhost - Student Management System

## Problem
The Laravel application is not working because the vendor dependencies are not fully installed due to network issues.

## Solution Options

### Option 1: Start Laravel Herd (Recommended)
1. **Start the Herd Desktop application** from your Windows Start menu
2. Once Herd is running, your site should be automatically available at:
   - `http://student-unity.test` or
   - `http://localhost` (check Herd settings for the exact URL)

### Option 2: Install Dependencies with Better Network
The installation failed due to network timeout. Try these steps:

1. **Check your internet connection** - Make sure you have stable internet

2. **Clear Composer cache**:
   ```cmd
   composer clear-cache
   ```

3. **Try installing again with increased timeout**:
   ```cmd
   cd Student_unity
   composer config --global process-timeout 2000
   composer install --no-interaction
   ```

4. **If still failing, try installing from a different network** or use a VPN

### Option 3: Use PHP Built-in Server (Quick Test)
If you just want to test if PHP works:

1. Open Command Prompt in the Student_unity directory
2. Run:
   ```cmd
   php -S localhost:8000 -t public
   ```
3. Visit: `http://localhost:8000/test.php`

This will show PHP info if PHP is working correctly.

### Option 4: Manual Dependency Installation
If network issues persist, you can:

1. **Download Laravel manually** from another computer with good internet
2. **Copy the vendor folder** from a working Laravel 12 installation
3. **Place it in the Student_unity directory**

## After Dependencies are Installed

Once composer install completes successfully, run these commands:

```cmd
cd Student_unity

# Generate application key
php artisan key:generate

# Run migrations to create database tables
php artisan migrate

# Install Laravel Breeze for authentication
composer require laravel/breeze --dev
php artisan breeze:install blade
npm install
npm run build
php artisan migrate

# Start the development server
php artisan serve
```

Then visit: `http://localhost:8000`

## Quick Check

To verify what's working:

1. **Check if Herd is running**:
   ```cmd
   herd status
   ```

2. **Check if PHP works**:
   ```cmd
   php -v
   ```

3. **Check if Composer works**:
   ```cmd
   composer --version
   ```

4. **Test PHP directly**:
   Visit `http://localhost/test.php` (if Herd is running)
   Or run: `php -S localhost:8000 -t public` and visit `http://localhost:8000/test.php`

## Current Status

✅ Laravel project structure created
✅ Models created (Student, University, Department, Category)
✅ Controllers created with CRUD operations
✅ Views created with Bootstrap 5
✅ Routes configured
✅ Database migrations ready
✅ .env file configured with APP_KEY
✅ SQLite database file created

❌ Vendor dependencies not fully installed (network issue)
❌ Cannot run Laravel artisan commands yet
❌ Cannot start Laravel development server yet

## Need Help?

If you continue to have issues:
1. Start Herd Desktop application first
2. Check if you can access any .test domains
3. Try the PHP built-in server option above
4. Check your firewall/antivirus settings
5. Try installing from a different network
