# 🌐 Network Issues - Complete Fix Guide

## The Problem
Your `composer install` is failing with connection timeouts when trying to download packages from GitHub.

**Error:** `Connection timed out after XXXX milliseconds`

## ✅ Your Server IS Working!
Visit: **http://localhost:8000** - You'll now see a helpful setup page instead of an error!

---

## 🔧 Solutions (Try in Order)

### Solution 1: Fix Network Connection (Most Common)

#### A. Switch Networks
```cmd
# Try these in order:
1. Switch to a different WiFi network
2. Use mobile hotspot from your phone
3. Try at a different time when network is less congested
```

#### B. Test GitHub Access
Open browser and visit: https://github.com
- If it doesn't load, GitHub is blocked or your internet is down
- If it loads slowly, your connection is unstable

#### C. Retry Installation
```cmd
cd C:\Users\a\Herd\students\Student_unity
composer clear-cache
composer install
```

---

### Solution 2: Use Laravel Herd (Easiest!)

Laravel Herd might handle dependencies automatically:

1. **Start Herd:**
   - Open Windows Start Menu
   - Search for "Laravel Herd"
   - Click to start it
   - Check system tray to confirm it's running

2. **Access Your Site:**
   - Visit: `http://student-unity.test`
   - Herd may auto-install dependencies

---

### Solution 3: Increase Timeout & Retry

```cmd
cd C:\Users\a\Herd\students\Student_unity

# Increase timeout to 10 minutes
composer config --global process-timeout 600

# Clear cache
composer clear-cache

# Try again
composer install --no-interaction
```

---

### Solution 4: Install Without Scripts

```cmd
cd C:\Users\a\Herd\students\Student_unity

composer install --ignore-platform-reqs --no-scripts --no-plugins

# Then run:
composer dump-autoload
```

---

### Solution 5: Use Composer from Different Source

If you have another computer with good internet:

1. On the other computer, create a fresh Laravel project:
   ```cmd
   composer create-project laravel/laravel temp-project
   ```

2. Copy the `vendor` folder from that project

3. Paste it into: `C:\Users\a\Herd\students\Student_unity\`

4. Run:
   ```cmd
   composer dump-autoload
   ```

---

### Solution 6: Configure Proxy (If Behind Corporate Network)

```cmd
# If you're behind a proxy, configure it:
composer config --global http-proxy http://proxy.example.com:8080
composer config --global https-proxy https://proxy.example.com:8080

# Then try again:
composer install
```

---

## 🎯 How to Know It Worked

After successful installation, you should see:

```
Package operations: 112 installs, 0 updates, 0 removals
  - Installing symfony/...
  - Installing laravel/framework...
  ...
Generating optimized autoload files
> @php artisan package:discover --ansi
```

Then visit: **http://localhost:8000** - You'll see the Laravel welcome page!

---

## 📊 Check Status Anytime

Visit these URLs in your browser:

- **http://localhost:8000** - Main site (now shows helpful setup page)
- **http://localhost:8000/check.php** - Detailed diagnostics
- **http://localhost:8000/simple-start.php** - Setup instructions

---

## 🆘 Still Not Working?

### Check These:

1. **Internet Speed:**
   ```cmd
   # Test download speed
   # Visit: https://fast.com
   # Need at least 1-2 Mbps for composer
   ```

2. **Firewall:**
   - Temporarily disable Windows Firewall
   - Try composer install again
   - Re-enable firewall after

3. **Antivirus:**
   - Some antivirus software blocks composer
   - Temporarily disable and retry

4. **DNS Issues:**
   ```cmd
   # Try changing DNS to Google DNS
   # In Network Settings, use:
   # Primary: 8.8.8.8
   # Secondary: 8.8.4.4
   ```

5. **VPN:**
   - If using VPN, try without it
   - Or try with a different VPN server

---

## 📝 What's Already Done

✅ Laravel project structure created
✅ All models created (Student, University, Department, Category)
✅ All controllers created with CRUD operations
✅ All views created with Bootstrap 5
✅ Database migrations ready
✅ Routes configured
✅ .env file configured
✅ PHP server running on port 8000
✅ Helpful error pages created

❌ Vendor dependencies not installed (network issue)

---

## 🎉 After Installation Success

Once `composer install` works, run:

```cmd
# Generate app key
php artisan key:generate

# Run migrations
php artisan migrate

# Install Breeze for authentication
composer require laravel/breeze --dev
php artisan breeze:install blade
npm install
npm run build
php artisan migrate

# Access your app
# Visit: http://localhost:8000
```

---

## 💡 Pro Tips

1. **Best Time:** Try installing late at night or early morning when network is less congested

2. **Mobile Hotspot:** Often more reliable than WiFi for composer install

3. **Coffee Shop WiFi:** Sometimes public WiFi works better than home/office

4. **Patience:** First-time Laravel install downloads ~100MB of packages

---

**Current Status:** Server running at http://localhost:8000
**Next Step:** Fix network and run `composer install`
