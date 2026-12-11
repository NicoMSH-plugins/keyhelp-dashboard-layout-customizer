# KeyHelp Dashboard Layout Customizer

A lightweight drag-and-drop layout and visibility manager for the KeyHelp admin dashboard (`admin_dashboard`), persisted server-side via a small PHP endpoint (`dashboard_layout.json`).

<img width="800" height="408" alt="demo" src="https://github.com/user-attachments/assets/3730030b-c8c0-4909-9236-9f2d0d58b04c" />

> [!IMPORTANT]
>
> **Requirements**
>
> - **Panel:** KeyHelp admin dashboard (`admin_dashboard`) with `jQuery` available.
> - **PHP & Web Access:** PHP endpoint (`dashboard_layout.php`) reachable under `dashboard-layout/` with write/delete permissions for `dashboard_layout.json`.
> - **Permissions:** Directory and scripts owned by `keyhelp:keyhelp` so `dashboard_layout.json` can be created, updated, and removed on reset.

***

## Features

- Drag and drop dashboard boxes up/down or between columns inside a compact preview modal.
- Hide or show individual dashboard boxes directly inside the preview modal.
- Persist column order and hidden box IDs server-side in `dashboard_layout.json`.
- Reset the saved layout with one click to restore the default KeyHelp dashboard.
- Automatic German / English UI labels based on the `html lang` attribute.
- Built-in update check against `origin/main` (or GitHub releases) with a changelog preview tooltip and one-click update button inside the preview overlay.

***

## File Structure

```text
dashboard-layout/
├── dashboard_layout.php   # Backend API (GET, POST, Reset, Update) & JSON persistence
└── dashboard_layout.js    # Frontend preview modal, drag-and-drop & layout logic
```

***

## Step-by-Step Installation

### Step 1: Create Directory & Download Files

Create the target directory inside KeyHelp and download the files via `wget`:

```bash
mkdir -p /home/keyhelp/www/keyhelp/dashboard-layout
cd /home/keyhelp/www/keyhelp/dashboard-layout

wget -O dashboard_layout.php https://github.com/NicoMSH-plugins/keyhelp-dashboard-layout-customizer/releases/download/1.0.4/dashboard_layout.php
wget -O dashboard_layout.js https://github.com/NicoMSH-plugins/keyhelp-dashboard-layout-customizer/releases/download/1.0.4/dashboard_layout.js

if [ -d "/home/keyhelp/www/keyhelp/public" ]; then
    ln -sfn /home/keyhelp/www/keyhelp/dashboard-layout /home/keyhelp/www/keyhelp/public/dashboard-layout
    chown -h keyhelp:keyhelp /home/keyhelp/www/keyhelp/public/dashboard-layout
fi
```

### Step 2: Set Ownership and Permissions

Set ownership to `keyhelp:keyhelp` and apply standard file/directory permissions so `dashboard_layout.json` can be written and deleted cleanly:

```bash
chown -R keyhelp:keyhelp /home/keyhelp/www/keyhelp/dashboard-layout
chmod 755 /home/keyhelp/www/keyhelp/dashboard-layout
chmod 644 /home/keyhelp/www/keyhelp/dashboard-layout/dashboard_layout.php /home/keyhelp/www/keyhelp/dashboard-layout/dashboard_layout.js
```

### Step 3: Apache Alias for KeyHelp 26.3+ (`public/` DocumentRoot)

Starting with KeyHelp 26.3, the panel uses `/home/keyhelp/www/keyhelp/public/` as its document root. If `/home/keyhelp/www/keyhelp/public` exists, configure an Apache alias so `/dashboard-layout` remains accessible (skipped automatically on older KeyHelp versions):

```bash
if [ -d "/home/keyhelp/www/keyhelp/public" ] && [ -d "/etc/apache2/conf-available" ]; then
    cat <<'EOF' > /etc/apache2/conf-available/keyhelp-dashboard-layout.conf
Alias /dashboard-layout /home/keyhelp/www/keyhelp/dashboard-layout

<Directory /home/keyhelp/www/keyhelp/dashboard-layout>
    Options -Indexes +FollowSymLinks
    AllowOverride All
    Require all granted
</Directory>
EOF
    a2enconf keyhelp-dashboard-layout
    apache2ctl configtest && systemctl reload apache2
fi
```

### Step 4: Add the Loader in KeyHelp White-Label JavaScript

Open your KeyHelp admin panel, go to **White-Label -> JavaScript**, and add the following snippet:

```javascript
if ('admin_dashboard' === getUrlQueryParameterValue('page')) {
    $(function() {
        const ts = '?_=' + Date.now();
        $.getScript('dashboard-layout/dashboard_layout.js' + ts); // Load first if other dashboard scripts depend on layout/IDs
    });
}
```

Save the White-Label settings.

### Step 5: Test in the KeyHelp Dashboard

1. Open the KeyHelp Dashboard.
2. Click **Edit Layout** in the footer area.
3. Drag boxes up/down or between columns, and use **Hide / Show** if needed.
4. Click **Save & Reload** to store the layout in `dashboard_layout.json`, or click **Reset** to remove it and restore defaults.

***

> [!NOTE]
> Some dashboard widgets load or adjust asynchronously; therefore the script reapplies the saved layout on initial load and once shortly after.

## Changelog
<details>
<summary><b>Show / Expand Changelog History</b></summary>

#### v1.0.1 (2026-11-22)
- **Per-Language Layout Storage**: Stored column order and hidden widget states separately per language (`locales.<lang>`) within a single `dashboard_layout.json` file via `dashboard_layout.php` and `dashboard_layout.js`.
- **Cross-Language Layout Stability**: Prevented dashboard widgets from shifting or overflowing across columns when switching the interface language.
- **Reliable Edit Button Placement**: Ensured the layout editor trigger button renders consistently in the dashboard footer across languages.

#### v1.0.2 (2026-11-22)
- **Fixed Widget ID Preservation**: Preserved fixed custom widget IDs in `dashboard_layout.js` instead of overwriting them with localized title slugs.
- **Locale Layout Fallback**: Added fallback layout selection in `dashboard_layout.js` when no layout entry exists yet for the active interface language, preventing unexpected shifts during language switches.
- **Event-Driven Layout Re-Application**: Re-applied saved layouts when asynchronous dashboard widgets finish rendering so column placement and visibility stay consistent.

#### v1.0.3 (2026-11-24)
- **Security**: Added KeyHelp session cookie recognition (`KEYHELP_SESSION_ID`), CSRF token validation, same-origin checks, and a write rate-limit cooldown on `POST` requests in `dashboard_layout.php`.

#### v1.0.4 (2026-11-24)
- **Added**: Full-width **Top** (`full_width_top`) and **Bottom** (`full_width_bottom`) drop zones in the preview modal and layout persistence so widgets can span across columns above or below the main grid.
- **Fixed**: Preserved visibility of widgets moved into full-width top/bottom zones inside the preview overlay so they remain accessible when dragging back to columns or bottom/top zones.
</details>
