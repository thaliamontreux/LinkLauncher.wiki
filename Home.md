<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Link Launcher</h1>
<p>A Windows <strong>taskbar-style launcher</strong> that pulls systems &amp; connections from a <strong>PHP/MariaDB API</strong> and launches them with the right client (Browser, PuTTY, WinSCP, RDP). Supports multi-monitor docking, Windows accent colors or custom colors, per-user settings, users/groups/ACLs, default icons, and token-based auth.</p>
<hr>
<h2>Table of Contents</h2>
<ul>
<li>
<p><a href="https://chatgpt.com/c/68d73f20-b44c-832b-9c0f-9f0c2bbfc97d#what-is-it">What is it?</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68d73f20-b44c-832b-9c0f-9f0c2bbfc97d#features">Features</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68d73f20-b44c-832b-9c0f-9f0c2bbfc97d#prerequisites">Prerequisites</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68d73f20-b44c-832b-9c0f-9f0c2bbfc97d#server-installation-api">Server Installation (API)</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68d73f20-b44c-832b-9c0f-9f0c2bbfc97d#windows-app-installation">Windows App Installation</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68d73f20-b44c-832b-9c0f-9f0c2bbfc97d#first-run">First Run</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68d73f20-b44c-832b-9c0f-9f0c2bbfc97d#key-concepts">Key Concepts</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68d73f20-b44c-832b-9c0f-9f0c2bbfc97d#daily-use">Daily Use</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68d73f20-b44c-832b-9c0f-9f0c2bbfc97d#admin-tasks">Admin Tasks</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68d73f20-b44c-832b-9c0f-9f0c2bbfc97d#security-tips">Security Tips</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68d73f20-b44c-832b-9c0f-9f0c2bbfc97d#troubleshooting">Troubleshooting</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68d73f20-b44c-832b-9c0f-9f0c2bbfc97d#uninstall--reset">Uninstall / Reset</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/68d73f20-b44c-832b-9c0f-9f0c2bbfc97d#quick-start-checklist">Quick Start Checklist</a></p>
</li>
</ul>
<hr>
<h2>What is it?</h2>
<ul>
<li>
<p><strong>Server API (PHP + MariaDB):</strong> stores users, groups, permissions, systems, and their connection links. Enforces visibility &amp; edit rights and serves the Windows app.</p>
</li>
<li>
<p><strong>Windows App (Python/PyQt or packaged EXE):</strong> a dockable bar (top/left/right) that shows system icons and launches connections (HTTP/HTTPS/SSH/Telnet/FTP/FTPS/SFTP/SCP/RDP) with the correct program.</p>
</li>
</ul>
<hr>
<h2>Features</h2>
<ul>
<li>
<p><strong>Docking &amp; Multi-Monitor:</strong> top/left/right; reserves screen space so full-screen apps don’t cover it.</p>
</li>
<li>
<p><strong>Look &amp; Feel:</strong> uses Windows accent color or <strong>custom colors</strong> (taskbar, buttons, text, tables).</p>
</li>
<li>
<p><strong>Scopes:</strong> <strong>System-wide</strong> (admin), <strong>Group</strong> (visible to assigned groups), <strong>User</strong> (personal).</p>
</li>
<li>
<p><strong>Permissions (per-group bitmask):</strong> READ, WRITE, MODIFY, EDIT, DELETE, ARCHIVE.</p>
</li>
<li>
<p><strong>Default icons</strong> (HTTP, HTTPS, SSH, TELNET, FTP, FTPS, SFTP, SCP, RDP, etc.).</p>
</li>
<li>
<p><strong>Token-based auth:</strong> per-user tokens (rotate-able; emailed if mail is configured).</p>
</li>
<li>
<p><strong>Launchers supported:</strong></p>
<ul>
<li>
<p><strong>Browser</strong> (HTTP/HTTPS)</p>
</li>
<li>
<p><strong>PuTTY</strong> (TELNET/SSH)</p>
</li>
<li>
<p><strong>WinSCP</strong> (FTP/FTPS/SFTP/SCP)</p>
</li>
<li>
<p><strong>MSTSC</strong> (RDP)</p>
</li>
</ul>
</li>
</ul>
<p><strong>Default Ports</strong> (auto-filled; you can override):</p>

Type | Port
-- | --
http | 80
https | 443
ssh | 22
telnet | 23
ftp | 21
ftps | 990*
sftp | 22
scp | 22
rdp | 3389


<p>*FTPS implicit default; explicit FTPS may still use 21.</p>
<hr>
<h2>Prerequisites</h2>
<h3>Server (your website host)</h3>
<ul>
<li>
<p>PHP 8.0+ with <code inline="">pdo_mysql</code></p>
</li>
<li>
<p>MariaDB/MySQL 10.4+</p>
</li>
<li>
<p>Ability to upload PHP files (e.g., <code inline="">https://yourdomain.com/api/</code>)</p>
</li>
<li>
<p>Optional (recommended): PHP <code inline="">mail()</code> works for token emails</p>
</li>
</ul>
<h3>Windows PC(s)</h3>
<ul>
<li>
<p><strong>Option A:</strong> Use a prebuilt EXE/installer</p>
</li>
<li>
<p><strong>Option B (source):</strong> Python 3.11+ with:</p>
<pre><code class="language-powershell">pip install PyQt6 requests
</code></pre>
</li>
<li>
<p>External clients (install and/or configure paths in Settings → Applications):</p>
<ul>
<li>
<p><strong>PuTTY</strong> (<code inline="">putty.exe</code>) for Telnet/SSH</p>
</li>
<li>
<p><strong>WinSCP</strong> (<code inline="">winscp.exe</code>) for FTP/FTPS/SFTP/SCP</p>
</li>
<li>
<p><strong>MSTSC</strong> (<code inline="">%windir%\system32\mstsc.exe</code>) for RDP (built-in)</p>
</li>
</ul>
</li>
</ul>
<hr>
<h2>Server Installation (API)</h2>
<ol>
<li>
<p><strong>Upload the installer</strong></p>
<ul>
<li>
<p>Copy <code inline="">install.php</code> to your site’s API folder, e.g. <code inline="">https://yourdomain.com/api/install.php</code></p>
</li>
</ul>
</li>
<li>
<p><strong>Open in a browser</strong></p>
<ul>
<li>
<p>Fill in:</p>
<ul>
<li>
<p>MariaDB <strong>root</strong> user/password (temporary for setup)</p>
</li>
<li>
<p><strong>Database name</strong> (default <code inline="">taskapp1</code>)</p>
</li>
<li>
<p><strong>App DB user</strong> (default <code inline="">taskapp1_app</code>)</p>
</li>
<li>
<p><strong>Admin</strong> username/display/email</p>
</li>
<li>
<p>Leave passwords blank to <strong>auto-generate</strong> strong passwords/tokens</p>
</li>
<li>
<p>Optional mail “From” &amp; “Sender” (for token emails)</p>
</li>
</ul>
</li>
</ul>
</li>
<li>
<p><strong>Click Install</strong></p>
<ul>
<li>
<p>Creates DB + tables, an app DB user, seeds groups/icons, creates/updates admin user/token</p>
</li>
<li>
<p>Writes:</p>
<ul>
<li>
<p><code inline="">config.php</code> (DB + mail configuration)</p>
</li>
<li>
<p><code inline="">api1.php</code> (the API)</p>
</li>
</ul>
</li>
</ul>
</li>
<li>
<p><strong>Copy credentials</strong></p>
<ul>
<li>
<p><strong>App DB password</strong> and <strong>Admin Token</strong> are shown with “Copy” buttons—save them.</p>
</li>
</ul>
</li>
<li>
<p><strong>Test</strong></p>
<ul>
<li>
<p>Click “Test API” → should show <code inline="">{"ok":true,...}</code></p>
</li>
</ul>
</li>
</ol>
<blockquote>
<p>If you prefer raw SQL, import <code inline="">taskapp1_schema.sql</code> instead and then place <code inline="">api1.php</code> + <code inline="">config.php</code>.</p>
</blockquote>
<hr>
<h2>Windows App Installation</h2>
<h3>Option A: Prebuilt installer/EXE</h3>
<ul>
<li>
<p>Run the installer and launch <strong>Link Launcher</strong> from Start Menu.</p>
</li>
</ul>
<h3>Option B: Run from source</h3>
<pre><code class="language-powershell">pip install PyQt6 requests
python .\taskbarapp.py
</code></pre>
<p>(Optional) Build an EXE:</p>
<pre><code class="language-powershell">pip install pyinstaller
pyinstaller --noconsole --onefile --name LinkLauncher taskbarapp.py
</code></pre>
<hr>
<h2>First Run</h2>
<ul>
<li>
<p>The app prompts for:</p>
<ul>
<li>
<p><strong>API URL:</strong> e.g. <code inline="">https://yourdomain.com/api/api1.php</code></p>
</li>
<li>
<p><strong>User Token:</strong> paste the <strong>Admin Token</strong> from the installer (or the token for your user)</p>
</li>
</ul>
</li>
<li>
<p>The bar <strong>docks to the top</strong> (26px). Drag to <strong>left/right</strong> (76px width). It spans the full edge and reserves space.</p>
</li>
</ul>
<p><strong>Colors</strong></p>
<ul>
<li>
<p>Default: Windows accent color</p>
</li>
<li>
<p><strong>Settings → Appearance</strong> → enable <strong>Custom Colors</strong> to override taskbar, button, text, table colors. Buttons auto-adjust text color for contrast.</p>
</li>
</ul>
<p><strong>Applications</strong></p>
<ul>
<li>
<p><strong>Settings → Applications</strong>: set custom paths if PuTTY/WinSCP aren’t on PATH.</p>
</li>
</ul>
<hr>
<h2>Key Concepts</h2>
<ul>
<li>
<p><strong>User</strong> — logs in with a <strong>token</strong> (like a password). Can edit profile &amp; password; can request token rotation.</p>
</li>
<li>
<p><strong>Group</strong> — users can belong to multiple groups.</p>
</li>
<li>
<p><strong>Permissions (per-group)</strong> — READ (1), WRITE (2), MODIFY (4), EDIT (8), DELETE (16), ARCHIVE (32). Admins manage per user per group.</p>
</li>
<li>
<p><strong>System</strong> — a named collection (e.g., “Accounting”). Scope:</p>
<ul>
<li>
<p><strong>System-wide</strong> (admin only)</p>
</li>
<li>
<p><strong>Group</strong> (assign one/more groups)</p>
</li>
<li>
<p><strong>User</strong> (personal)</p>
</li>
<li>
<p><strong>Locked</strong>: only owner/admin can change</p>
</li>
</ul>
</li>
<li>
<p><strong>Connection</strong> — an entry under a System (protocol + host + port + username + path/params). Shown in a dropdown from the System’s icon.</p>
</li>
</ul>
<hr>
<h2>Daily Use</h2>
<h3>Launch a link</h3>
<ol>
<li>
<p>Click a <strong>System</strong> on the left-aligned bar.</p>
</li>
<li>
<p>Pick a connection from the dropdown (if multiple).</p>
</li>
<li>
<p>App launches the right client:</p>
<ul>
<li>
<p>Browser (HTTP/HTTPS)</p>
</li>
<li>
<p>PuTTY (Telnet/SSH)</p>
</li>
<li>
<p>WinSCP (FTP/FTPS/SFTP/SCP)</p>
</li>
<li>
<p>MSTSC (RDP)</p>
</li>
</ul>
</li>
</ol>
<h3>Add a System (if permitted)</h3>
<ol>
<li>
<p><strong>☰ → Manage Systems → Add</strong></p>
</li>
<li>
<p>Set <strong>Name</strong> and <strong>Scope</strong></p>
<ul>
<li>
<p>System (admin only)</p>
</li>
<li>
<p>Group (select groups)</p>
</li>
<li>
<p>User (personal)</p>
</li>
</ul>
</li>
<li>
<p>Save → <strong>Connections</strong> → add protocols as needed.</p>
</li>
</ol>
<h3>Add a Connection (auto-ports)</h3>
<ul>
<li>
<p>Select <strong>Type</strong>; <strong>Port</strong> auto-fills (80/443/22/etc.). Override if needed.</p>
</li>
<li>
<p>Fill Host, Username (if needed), Path/Params (if needed). Save.</p>
</li>
</ul>
<h3>Edit Profile</h3>
<ul>
<li>
<p><strong>☰ → Profile</strong> — change display name, email, password; rotate token.</p>
</li>
</ul>
<hr>
<h2>Admin Tasks</h2>
<ul>
<li>
<p><strong>☰ → User Editor</strong> (only for admin)</p>
<ul>
<li>
<p>Add/Edit/Delete users <em>(cannot delete/disable admins; cannot demote the <strong>last</strong> admin)</em></p>
</li>
<li>
<p>Disable / enable user accounts</p>
</li>
<li>
<p><strong>Add Group</strong>: assign multiple groups to a user (selectable list)</p>
</li>
<li>
<p><strong>Copy Token</strong>: copy a user’s token</p>
</li>
<li>
<p>Set per-group <strong>permissions</strong> (READ/WRITE/MODIFY/EDIT/DELETE/ARCHIVE)</p>
</li>
</ul>
</li>
<li>
<p><strong>☰ → Manage Groups</strong></p>
<ul>
<li>
<p>Create, rename, delete groups</p>
</li>
</ul>
</li>
<li>
<p><strong>☰ → Manage Systems</strong></p>
<ul>
<li>
<p>Lock/unlock systems, change scope, assign groups</p>
</li>
</ul>
</li>
</ul>
<hr>
<h2>Security Tips</h2>
<ul>
<li>
<p>Treat <strong>tokens</strong> like passwords. Rotate when employees leave or tokens leak.</p>
</li>
<li>
<p>Use <strong>valid HTTPS</strong> on your server to protect tokens in transit.</p>
</li>
<li>
<p>Use strong admin credentials; restrict DB access (ideally local-only).</p>
</li>
<li>
<p>Back up your database regularly.</p>
</li>
</ul>
<hr>
<h2>Troubleshooting</h2>
<p><strong>API “Server error” or HTTP 500</strong></p>
<ul>
<li>
<p>Check PHP error logs.</p>
</li>
<li>
<p>Ensure <code inline="">pdo_mysql</code> is enabled.</p>
</li>
<li>
<p>Verify <code inline="">config.php</code> DB credentials.</p>
</li>
<li>
<p>If tables are missing, re-run <code inline="">install.php</code> (or import <code inline="">taskapp1_schema.sql</code>).</p>
</li>
</ul>
<p><strong>“Auth error: Invalid token”</strong></p>
<ul>
<li>
<p>Use the admin token from install (or the user’s current token).</p>
</li>
<li>
<p>If you rotated, update the app with the <strong>new</strong> token.</p>
</li>
</ul>
<p><strong>Cannot launch SSH/Telnet/FTP/SFTP/SCP</strong></p>
<ul>
<li>
<p>Install PuTTY/WinSCP and set their paths in <strong>Settings → Applications</strong> (or ensure they’re on PATH).</p>
</li>
</ul>
<p><strong>Colors unreadable</strong></p>
<ul>
<li>
<p><strong>Settings → Appearance</strong> → switch to <strong>Custom Colors</strong> and adjust. Button text auto-contrasts.</p>
</li>
</ul>
<p><strong>Bar covered by apps</strong></p>
<ul>
<li>
<p>The bar reserves space when docked. Toggle docking or restart if needed.</p>
</li>
</ul>
<hr>
<h2>Uninstall / Reset</h2>
<ul>
<li>
<p><strong>Windows settings</strong>: <code inline="">%APPDATA%\LinkLauncher\</code> (delete to reset).</p>
</li>
<li>
<p><strong>Server</strong>: remove <code inline="">/api/api1.php</code> + <code inline="">/api/config.php</code>.<br>
To delete all data: <code inline="">DROP DATABASE taskapp1;</code> <em>(irreversible!)</em></p>
</li>
</ul>
<hr>
<h2>Quick Start Checklist</h2>
<ul class="contains-task-list">
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Upload <code inline="">install.php</code> → run it → copy <strong>Admin Token</strong></p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Test <code inline="">api1.php?action=sanity</code></p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> Launch Windows app → set API URL + token</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> (Admin) <strong>User Editor</strong> → create a normal user → <strong>Copy token</strong> &amp; send</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> <strong>Manage Groups</strong> → create “IT”, “Sales”, …</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> <strong>Manage Systems</strong> → add a system (scope as needed) and <strong>Connections</strong> (HTTP/SSH/RDP…)</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> <strong>Settings → Applications</strong> → set PuTTY/WinSCP paths if required</p>
</li>
<li class="task-list-item">
<p><input type="checkbox" disabled=""> <strong>Settings → Appearance</strong> → choose Windows accent or custom colors</p>
</li>
</ul>
<hr>
<p><strong>Questions?</strong> Open an issue with:</p>
<ul>
<li>
<p>What you clicked</p>
</li>
<li>
<p>The exact error text</p>
</li>
<li>
<p>API endpoint (if relevant) and a brief description of what you expected to happen</p>
</li>
</ul></body></html><!--EndFragment-->
</body>
</html># Link Launcher

A Windows **taskbar-style launcher** that pulls systems & connections from a **PHP/MariaDB API** and launches them with the right client (Browser, PuTTY, WinSCP, RDP). Supports multi-monitor docking, Windows accent colors or custom colors, per-user settings, users/groups/ACLs, default icons, and token-based auth.

---

## Table of Contents

* [[What is it?](https://chatgpt.com/c/68d73f20-b44c-832b-9c0f-9f0c2bbfc97d#what-is-it)](#what-is-it)
* [[Features](https://chatgpt.com/c/68d73f20-b44c-832b-9c0f-9f0c2bbfc97d#features)](#features)
* [[Prerequisites](https://chatgpt.com/c/68d73f20-b44c-832b-9c0f-9f0c2bbfc97d#prerequisites)](#prerequisites)
* [[Server Installation (API)](https://chatgpt.com/c/68d73f20-b44c-832b-9c0f-9f0c2bbfc97d#server-installation-api)](#server-installation-api)
* [[Windows App Installation](https://chatgpt.com/c/68d73f20-b44c-832b-9c0f-9f0c2bbfc97d#windows-app-installation)](#windows-app-installation)
* [[First Run](https://chatgpt.com/c/68d73f20-b44c-832b-9c0f-9f0c2bbfc97d#first-run)](#first-run)
* [[Key Concepts](https://chatgpt.com/c/68d73f20-b44c-832b-9c0f-9f0c2bbfc97d#key-concepts)](#key-concepts)
* [[Daily Use](https://chatgpt.com/c/68d73f20-b44c-832b-9c0f-9f0c2bbfc97d#daily-use)](#daily-use)
* [[Admin Tasks](https://chatgpt.com/c/68d73f20-b44c-832b-9c0f-9f0c2bbfc97d#admin-tasks)](#admin-tasks)
* [[Security Tips](https://chatgpt.com/c/68d73f20-b44c-832b-9c0f-9f0c2bbfc97d#security-tips)](#security-tips)
* [[Troubleshooting](https://chatgpt.com/c/68d73f20-b44c-832b-9c0f-9f0c2bbfc97d#troubleshooting)](#troubleshooting)
* [[Uninstall / Reset](https://chatgpt.com/c/68d73f20-b44c-832b-9c0f-9f0c2bbfc97d#uninstall--reset)](#uninstall--reset)
* [[Quick Start Checklist](https://chatgpt.com/c/68d73f20-b44c-832b-9c0f-9f0c2bbfc97d#quick-start-checklist)](#quick-start-checklist)

---

## What is it?

* **Server API (PHP + MariaDB):** stores users, groups, permissions, systems, and their connection links. Enforces visibility & edit rights and serves the Windows app.
* **Windows App (Python/PyQt or packaged EXE):** a dockable bar (top/left/right) that shows system icons and launches connections (HTTP/HTTPS/SSH/Telnet/FTP/FTPS/SFTP/SCP/RDP) with the correct program.

---

## Features

* **Docking & Multi-Monitor:** top/left/right; reserves screen space so full-screen apps don’t cover it.
* **Look & Feel:** uses Windows accent color or **custom colors** (taskbar, buttons, text, tables).
* **Scopes:** **System-wide** (admin), **Group** (visible to assigned groups), **User** (personal).
* **Permissions (per-group bitmask):** READ, WRITE, MODIFY, EDIT, DELETE, ARCHIVE.
* **Default icons** (HTTP, HTTPS, SSH, TELNET, FTP, FTPS, SFTP, SCP, RDP, etc.).
* **Token-based auth:** per-user tokens (rotate-able; emailed if mail is configured).
* **Launchers supported:**

  * **Browser** (HTTP/HTTPS)
  * **PuTTY** (TELNET/SSH)
  * **WinSCP** (FTP/FTPS/SFTP/SCP)
  * **MSTSC** (RDP)

**Default Ports** (auto-filled; you can override):

| Type   | Port |
| ------ | ---- |
| http   | 80   |
| https  | 443  |
| ssh    | 22   |
| telnet | 23   |
| ftp    | 21   |
| ftps   | 990* |
| sftp   | 22   |
| scp    | 22   |
| rdp    | 3389 |

*FTPS implicit default; explicit FTPS may still use 21.

---

## Prerequisites

### Server (your website host)

* PHP 8.0+ with `pdo_mysql`
* MariaDB/MySQL 10.4+
* Ability to upload PHP files (e.g., `https://yourdomain.com/api/`)
* Optional (recommended): PHP `mail()` works for token emails

### Windows PC(s)

* **Option A:** Use a prebuilt EXE/installer
* **Option B (source):** Python 3.11+ with:

  ```powershell
  pip install PyQt6 requests
  ```
* External clients (install and/or configure paths in Settings → Applications):

  * **PuTTY** (`putty.exe`) for Telnet/SSH
  * **WinSCP** (`winscp.exe`) for FTP/FTPS/SFTP/SCP
  * **MSTSC** (`%windir%\system32\mstsc.exe`) for RDP (built-in)

---

## Server Installation (API)

1. **Upload the installer**

   * Copy `install.php` to your site’s API folder, e.g. `https://yourdomain.com/api/install.php`

2. **Open in a browser**

   * Fill in:

     * MariaDB **root** user/password (temporary for setup)
     * **Database name** (default `taskapp1`)
     * **App DB user** (default `taskapp1_app`)
     * **Admin** username/display/email
     * Leave passwords blank to **auto-generate** strong passwords/tokens
     * Optional mail “From” & “Sender” (for token emails)

3. **Click Install**

   * Creates DB + tables, an app DB user, seeds groups/icons, creates/updates admin user/token
   * Writes:

     * `config.php` (DB + mail configuration)
     * `api1.php` (the API)

4. **Copy credentials**

   * **App DB password** and **Admin Token** are shown with “Copy” buttons—save them.

5. **Test**

   * Click “Test API” → should show `{"ok":true,...}`

> If you prefer raw SQL, import `taskapp1_schema.sql` instead and then place `api1.php` + `config.php`.

---

## Windows App Installation

### Option A: Prebuilt installer/EXE

* Run the installer and launch **Link Launcher** from Start Menu.

### Option B: Run from source

```powershell
pip install PyQt6 requests
python .\taskbarapp.py
```

(Optional) Build an EXE:

```powershell
pip install pyinstaller
pyinstaller --noconsole --onefile --name LinkLauncher taskbarapp.py
```

---

## First Run

* The app prompts for:

  * **API URL:** e.g. `https://yourdomain.com/api/api1.php`
  * **User Token:** paste the **Admin Token** from the installer (or the token for your user)
* The bar **docks to the top** (26px). Drag to **left/right** (76px width). It spans the full edge and reserves space.

**Colors**

* Default: Windows accent color
* **Settings → Appearance** → enable **Custom Colors** to override taskbar, button, text, table colors. Buttons auto-adjust text color for contrast.

**Applications**

* **Settings → Applications**: set custom paths if PuTTY/WinSCP aren’t on PATH.

---

## Key Concepts

* **User** — logs in with a **token** (like a password). Can edit profile & password; can request token rotation.
* **Group** — users can belong to multiple groups.
* **Permissions (per-group)** — READ (1), WRITE (2), MODIFY (4), EDIT (8), DELETE (16), ARCHIVE (32). Admins manage per user per group.
* **System** — a named collection (e.g., “Accounting”). Scope:

  * **System-wide** (admin only)
  * **Group** (assign one/more groups)
  * **User** (personal)
  * **Locked**: only owner/admin can change
* **Connection** — an entry under a System (protocol + host + port + username + path/params). Shown in a dropdown from the System’s icon.

---

## Daily Use

### Launch a link

1. Click a **System** on the left-aligned bar.
2. Pick a connection from the dropdown (if multiple).
3. App launches the right client:

   * Browser (HTTP/HTTPS)
   * PuTTY (Telnet/SSH)
   * WinSCP (FTP/FTPS/SFTP/SCP)
   * MSTSC (RDP)

### Add a System (if permitted)

1. **☰ → Manage Systems → Add**
2. Set **Name** and **Scope**

   * System (admin only)
   * Group (select groups)
   * User (personal)
3. Save → **Connections** → add protocols as needed.

### Add a Connection (auto-ports)

* Select **Type**; **Port** auto-fills (80/443/22/etc.). Override if needed.
* Fill Host, Username (if needed), Path/Params (if needed). Save.

### Edit Profile

* **☰ → Profile** — change display name, email, password; rotate token.

---

## Admin Tasks

* **☰ → User Editor** (only for admin)

  * Add/Edit/Delete users *(cannot delete/disable admins; cannot demote the **last** admin)*
  * Disable / enable user accounts
  * **Add Group**: assign multiple groups to a user (selectable list)
  * **Copy Token**: copy a user’s token
  * Set per-group **permissions** (READ/WRITE/MODIFY/EDIT/DELETE/ARCHIVE)

* **☰ → Manage Groups**

  * Create, rename, delete groups

* **☰ → Manage Systems**

  * Lock/unlock systems, change scope, assign groups

---

## Security Tips

* Treat **tokens** like passwords. Rotate when employees leave or tokens leak.
* Use **valid HTTPS** on your server to protect tokens in transit.
* Use strong admin credentials; restrict DB access (ideally local-only).
* Back up your database regularly.

---

## Troubleshooting

**API “Server error” or HTTP 500**

* Check PHP error logs.
* Ensure `pdo_mysql` is enabled.
* Verify `config.php` DB credentials.
* If tables are missing, re-run `install.php` (or import `taskapp1_schema.sql`).

**“Auth error: Invalid token”**

* Use the admin token from install (or the user’s current token).
* If you rotated, update the app with the **new** token.

**Cannot launch SSH/Telnet/FTP/SFTP/SCP**

* Install PuTTY/WinSCP and set their paths in **Settings → Applications** (or ensure they’re on PATH).

**Colors unreadable**

* **Settings → Appearance** → switch to **Custom Colors** and adjust. Button text auto-contrasts.

**Bar covered by apps**

* The bar reserves space when docked. Toggle docking or restart if needed.

---

## Uninstall / Reset

* **Windows settings**: `%APPDATA%\LinkLauncher\` (delete to reset).
* **Server**: remove `/api/api1.php` + `/api/config.php`.
  To delete all data: `DROP DATABASE taskapp1;` *(irreversible!)*

---

## Quick Start Checklist

* [ ] Upload `install.php` → run it → copy **Admin Token**
* [ ] Test `api1.php?action=sanity`
* [ ] Launch Windows app → set API URL + token
* [ ] (Admin) **User Editor** → create a normal user → **Copy token** & send
* [ ] **Manage Groups** → create “IT”, “Sales”, …
* [ ] **Manage Systems** → add a system (scope as needed) and **Connections** (HTTP/SSH/RDP…)
* [ ] **Settings → Applications** → set PuTTY/WinSCP paths if required
* [ ] **Settings → Appearance** → choose Windows accent or custom colors

