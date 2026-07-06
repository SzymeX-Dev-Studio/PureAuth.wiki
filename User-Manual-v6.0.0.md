```md
# PureAuth 6.0.0 - User Manual

PureAuth is an advanced authentication plugin for Minecraft servers running on Paper/Purpur.  
It provides registration, login, sessions, CAPTCHA, 2FA, recovery questions, Premium Auto-Login, admin tools, proxy sync, backups, Discord webhooks and PlaceholderAPI support.

---

## 1. Requirements

### Server software

PureAuth Paper module requires:

- Paper-compatible server
- Recommended: Paper or Purpur
- Not supported:
  - Spigot
  - Bukkit
  - Folia

Why not Spigot?  
PureAuth uses Paper-specific API, including Paper chat events. Because of that, the backend jar is named:

```text
pureauth-paper-6.0.0.jar
```

### Java version

PureAuth 6.0.0 requires:

```text
Java 25
```

The plugin is compiled for Java 21 but it requires Java 25 to be installed!

### Minecraft / API

PureAuth Paper uses:

```yaml
api-version: '26.2'
```

Use a Paper/Purpur version compatible with this API line.

### Server online-mode

Your backend Paper server must have:

```properties
online-mode=false
```

PureAuth has a fail-safe check. If `online-mode=true`, the plugin will disable itself.

This is required because PureAuth handles authentication itself.

---

## 2. Plugin files

PureAuth 6.0.0 produces three main jars:

```text
pureauth-paper-6.0.0.jar
pureauth-bungee-6.0.0.jar
pureauth-velocity-6.0.0.jar
```

### Which jar should I use?

#### Single Paper/Purpur server

Use only:

```text
pureauth-paper-6.0.0.jar
```

#### Network with BungeeCord

Use:

```text
pureauth-paper-6.0.0.jar
pureauth-bungee-6.0.0.jar
```

Put `pureauth-paper` on backend Paper servers.  
Put `pureauth-bungee` on the BungeeCord proxy.

#### Network with Velocity

Use:

```text
pureauth-paper-6.0.0.jar
pureauth-velocity-6.0.0.jar
```

Put `pureauth-paper` on backend Paper servers.  
Put `pureauth-velocity` on the Velocity proxy.

---

## 3. Installation

### Basic installation

1. Stop your server.
2. Put `pureauth-paper-6.0.0.jar` into the `plugins` folder.
3. Make sure `server.properties` contains:

```properties
online-mode=false
```

4. Start the server.
5. Edit the generated config.
6. Restart the server after changing important database settings.

### Recommended database setup

For a small standalone server:

```yaml
database:
  type: "SQLITE"
```

For a larger server or network:

```yaml
database:
  type: "MYSQL"
```

For networks, MySQL/MariaDB is strongly recommended.

---

## 4. Main features

PureAuth includes:

- Player registration
- Player login
- Password changing
- CAPTCHA
- Login timeout
- Maximum login attempts
- Account locking
- Sessions
- Premium Auto-Login
- Cracked mode toggle
- Two-Factor Authentication
- 2FA backup codes
- Recovery questions
- Admin Guard
- Ghost mode before login
- Login/register spawn locations
- Discord webhooks
- Automatic backups
- PlaceholderAPI support
- BungeeCord and Velocity sync
- SQLite and MySQL/MariaDB support

---

## 5. Player commands

### `/register`

Registers a new account.

Usage without CAPTCHA:

```text
/register <password> <password>
```

Usage with CAPTCHA enabled:

```text
/register <password> <password> <captcha>
```

Example:

```text
/register mySecret123 mySecret123 A8K2P
```

Requirements:

- Player must not already be logged in.
- Player must not already be registered.
- Passwords must match.
- Password must meet `settings.min_password_length`.
- IP must not exceed `settings.max_accounts_per_ip`.
- If CAPTCHA is enabled, the correct CAPTCHA code must be provided.

Permission:

```text
None
```

---

### `/login`

Logs into an existing account.

Usage:

```text
/login <password>
```

Example:

```text
/login mySecret123
```

Requirements:

- Player must be registered.
- Account must not be locked.
- Password must be correct.
- If 2FA is enabled, the player must also complete 2FA.

Permission:

```text
None
```

---

### `/changepass`

Changes the player's password.

Usage:

```text
/changepass <old_password> <new_password> <new_password>
```

Example:

```text
/changepass oldPass123 newPass456 newPass456
```

Requirements:

- Player must be logged in.
- Old password must be correct.
- New passwords must match.
- New password must meet minimum length.

Permission:

```text
None
```

---

### `/premium`

Enables Premium Auto-Login for the player.

Usage:

```text
/premium
```

What it does:

- Checks the player's Minecraft username using Mojang API.
- If the name belongs to a premium account, Premium mode is enabled.
- Future logins can be automatic if the IP matches, depending on config.

Requirements:

- Player must be logged in.
- `settings.premium_login.enabled` must be `true`.

Permission:

```text
None
```

Important:

Premium Auto-Login in PureAuth is IP-trust based. It does not replace Mojang authentication and does not require ProtocolLib.

---

### `/cracked`

Disables Premium Auto-Login for the player.

Usage:

```text
/cracked
```

Requirements:

- Player must be logged in.
- Player must currently have Premium mode enabled.

Permission:

```text
None
```

---

## 6. Two-Factor Authentication commands

Main command:

```text
/2fa <setup|remove|recovery>
```

---

### `/2fa setup`

Starts 2FA setup.

Usage:

```text
/2fa setup
```

What happens:

1. PureAuth generates a secret key.
2. Player adds the key to an authenticator app.
3. Player types the 6-digit code in chat.
4. If the code is correct, 2FA is enabled.
5. Backup codes are generated.

Requirements:

- Player must be logged in.
- Player must not already have 2FA enabled.

Permission:

```text
None
```

---

### `/2fa remove`

Starts 2FA removal.

Usage:

```text
/2fa remove
```

What happens:

1. Player is asked to enter a 2FA code in chat.
2. If the code is correct, 2FA is disabled.

Requirements:

- Player must be logged in.
- Player must have 2FA enabled.

Permission:

```text
None
```

---

### `/2fa recovery`

Uses a 2FA backup code to disable 2FA.

Usage:

```text
/2fa recovery <backup_code>
```

Example:

```text
/2fa recovery A1B2C3D4
```

Requirements:

- Player must be logged in or currently waiting for 2FA during login.
- Backup code must be valid.

Permission:

```text
None
```

Important:

After successful recovery, previous backup codes become invalid.

---

## 7. Recovery commands

Main command:

```text
/recovery <setup|remove|start|pass>
```

Recovery system must be enabled:

```yaml
settings:
  recovery:
    enabled: true
```

---

### `/recovery setup`

Sets up a recovery question.

Usage:

```text
/recovery setup
```

What happens:

1. Player selects one of the configured questions.
2. Player types an answer.
3. Answer is hashed and saved.

Requirements:

- Player must be logged in.
- Recovery must not already be configured.

Permission:

```text
None
```

---

### `/recovery remove`

Removes recovery questions from the account.

Usage:

```text
/recovery remove
```

Requirements:

- Player must be logged in.
- Recovery must already be configured.

Permission:

```text
None
```

---

### `/recovery start`

Starts account recovery.

Usage:

```text
/recovery start
```

What happens:

1. Player is asked their configured recovery question.
2. Player types the answer in chat.
3. If correct, they can set a new password using `/recovery pass`.

Requirements:

- Player must not be logged in.
- Recovery must be configured.

Permission:

```text
None
```

---

### `/recovery pass`

Sets a new password after successful recovery verification.

Usage:

```text
/recovery pass <new_password> <new_password>
```

Example:

```text
/recovery pass newPass123 newPass123
```

Requirements:

- Player must have completed `/recovery start`.
- Recovery answer must be verified.
- Passwords must match.
- Password must meet minimum length.

Permission:

```text
None
```

---

## 8. Admin commands

Main admin command:

```text
/pureauth
```

Running `/pureauth` with no arguments displays basic plugin information.

Important:

Although `pureauth.admin` exists, the current command checks specific permissions for each subcommand.  
If you use a permissions plugin, give admins the specific permissions listed below or configure inheritance yourself.

---

### `/pureauth reload`

Reloads the config and restarts the backup task.

Usage:

```text
/pureauth reload
```

Permission:

```text
pureauth.admin.reload
```

---

### `/pureauth stats`

Shows plugin statistics.

Usage:

```text
/pureauth stats
```

Permission:

```text
pureauth.admin.stats
```

Important:

This command is console-only.

---

### `/pureauth unlock`

Unlocks a locked account.

Usage:

```text
/pureauth unlock <player>
```

Example:

```text
/pureauth unlock Steve
```

Permission:

```text
pureauth.admin.unlock
```

Affected by safe mode:

```yaml
settings:
  safe_mode: true
```

If safe mode is enabled, this command can only be used from console.

---

### `/pureauth unregister`

Deletes a player's registered account.

Usage:

```text
/pureauth unregister <player>
```

Example:

```text
/pureauth unregister Steve
```

Permission:

```text
pureauth.admin.unregister
```

Affected by safe mode:

```yaml
settings:
  safe_mode: true
```

If safe mode is enabled, this command can only be used from console.

---

### `/pureauth register`

Manually registers an account for a player.

Usage:

```text
/pureauth register <player> <password>
```

Example:

```text
/pureauth register Steve strongPassword123
```

Permission:

```text
pureauth.admin.register
```

Affected by safe mode:

```yaml
settings:
  safe_mode: true
```

If safe mode is enabled, this command can only be used from console.

---

### `/pureauth forcelogin`

Forcefully logs in an online player.

Usage:

```text
/pureauth forcelogin <player>
```

Example:

```text
/pureauth forcelogin Steve
```

Permission:

```text
pureauth.admin.forcelogin
```

Affected by safe mode:

```yaml
settings:
  safe_mode: true
```

If safe mode is enabled, this command can only be used from console.

---

### `/pureauth info`

Shows account information for a player.

Usage:

```text
/pureauth info <player>
```

Example:

```text
/pureauth info Steve
```

Permission:

```text
pureauth.admin.info
```

Shows information such as:

- UUID
- IP
- Last login
- Registration date
- Premium mode
- Locked status
- Recovery status
- 2FA status

---

### `/pureauth setpassword`

Sets a new password for a player.

Usage:

```text
/pureauth setpassword <player> <new_password>
```

Example:

```text
/pureauth setpassword Steve newPassword123
```

Permission:

```text
pureauth.admin.setpassword
```

Affected by safe mode:

```yaml
settings:
  safe_mode: true
```

If safe mode is enabled, this command can only be used from console.

---

### `/pureauth accounts`

Shows accounts registered from an IP address.

Usage:

```text
/pureauth accounts <IP>
```

Example:

```text
/pureauth accounts 127.0.0.1
```

Permission:

```text
pureauth.admin.accounts
```

---

### `/pureauth location`

Sets login or register spawn location.

Usage:

```text
/pureauth location <login|register>
```

Examples:

```text
/pureauth location login
/pureauth location register
```

Permission:

```text
pureauth.admin.location
```

Requirements:

- Sender must be a player.
- Player's current location is saved.

---

## 9. Permissions list

### General admin permission

```text
pureauth.admin
```

Description:

General admin permission defined in `plugin.yml`.

Important:

Current command logic checks specific sub-permissions.  
Recommended: assign the permissions below directly.

---

### Admin command permissions

```text
pureauth.admin.reload
pureauth.admin.stats
pureauth.admin.unlock
pureauth.admin.unregister
pureauth.admin.register
pureauth.admin.forcelogin
pureauth.admin.info
pureauth.admin.setpassword
pureauth.admin.accounts
pureauth.admin.location
```

---

### Admin Guard permission

```text
pureauth.admin.guard
```

Default:

```text
false
```

What it does:

Players with this permission are forced to enable 2FA if Admin Guard is enabled.

Config:

```yaml
settings:
  admin_guard:
    enabled: true
```

If a player with `pureauth.admin.guard` logs in without 2FA, PureAuth will force them into 2FA setup.

---

## 10. PlaceholderAPI

PureAuth supports PlaceholderAPI if PlaceholderAPI is installed.

Soft dependency:

```yaml
softdepend: [PlaceholderAPI]
```

Available placeholders:

### `%pureauth_logged%`

Returns:

```text
true
false
```

Description:

Shows whether the player is currently logged in.

---

### `%pureauth_has_2fa%`

Returns:

```text
true
false
```

Description:

Shows whether the player has 2FA enabled according to PureAuth cache.

Important:

This placeholder uses cached data for performance. It is designed to avoid direct database queries from PlaceholderAPI calls.

---

## 11. Config explanation

Main config file:

```text
plugins/PureAuth/config.yml
```

---

# Database configuration

```yaml
database:
  type: "SQLITE" # Options: SQLITE, MYSQL
  pool:
    maximum_pool_size: -1
    minimum_idle: -1
    connection_timeout_ms: 10000
    idle_timeout_ms: 600000
    max_lifetime_ms: 1800000
  mysql:
    host: "localhost"
    port: 3306
    database: "minecraft"
    username: "root"
    password: "password"
    table_prefix: "pureauth_"
```

This section controls where PureAuth stores accounts, passwords, 2FA data, sessions data, recovery data and account information.

---

## `database.type`

```yaml
type: "SQLITE"
```

Available options:

```text
SQLITE
MYSQL
```

### `SQLITE`

Uses a local database file:

```text
plugins/PureAuth/database.db
```

Good for:

- small servers
- testing
- simple standalone setups

Not recommended for:

- large networks
- multiple backend servers
- multiple proxy instances

### `MYSQL`

Uses MySQL or MariaDB.

Recommended for:

- production servers
- networks
- many players
- multiple backend servers
- BungeeCord/Velocity setups

---

## `database.pool`

The pool controls how many database connections PureAuth can keep open and reuse.

A connection pool is like a queue of ready database connections.  
Instead of opening a new database connection every time a player logs in, PureAuth reuses existing ones.

This improves performance, especially when many players log in at once.

---

### `maximum_pool_size`

```yaml
maximum_pool_size: -1
```

Controls the maximum number of database connections.

`-1` means:

```text
Use PureAuth default
```

PureAuth defaults:

```text
SQLite: 1
MySQL/MariaDB: 16
```

Recommended values:

#### SQLite

```yaml
maximum_pool_size: 1
```

SQLite works best with one database writer.  
Do not set this high for SQLite.

#### MySQL / MariaDB - small server

```yaml
maximum_pool_size: 8
```

#### MySQL / MariaDB - medium server

```yaml
maximum_pool_size: 16
```

#### MySQL / MariaDB - large network

```yaml
maximum_pool_size: 16-32
```

Do not randomly set this to 100.  
More connections are not always better. Too many connections can overload MySQL.

---

### `minimum_idle`

```yaml
minimum_idle: -1
```

Controls how many database connections should stay ready even when the server is calm.

`-1` means:

```text
Use PureAuth default
```

PureAuth default:

```text
SQLite: 1
MySQL/MariaDB: up to 4
```

Recommended values:

#### SQLite

```yaml
minimum_idle: 1
```

#### MySQL / MariaDB

```yaml
minimum_idle: 4
```

For very large networks:

```yaml
minimum_idle: 8
```

---

### `connection_timeout_ms`

```yaml
connection_timeout_ms: 10000
```

How long PureAuth waits for a database connection before failing.

Value is in milliseconds.

```text
10000 ms = 10 seconds
```

Recommended:

```yaml
connection_timeout_ms: 10000
```

If your database is remote or sometimes slow:

```yaml
connection_timeout_ms: 15000
```

If this timeout is reached, it usually means:

- database is offline,
- database is overloaded,
- pool is too small,
- network connection to database is slow,
- too many login operations are happening at once.

---

### `idle_timeout_ms`

```yaml
idle_timeout_ms: 600000
```

How long an unused database connection can stay open before the pool closes it.

Value is in milliseconds.

```text
600000 ms = 10 minutes
```

Recommended:

```yaml
idle_timeout_ms: 600000
```

Usually you do not need to change this.

---

### `max_lifetime_ms`

```yaml
max_lifetime_ms: 1800000
```

Maximum lifetime of a database connection.

Value is in milliseconds.

```text
1800000 ms = 30 minutes
```

Recommended:

```yaml
max_lifetime_ms: 1800000
```

This helps prevent old/stale MySQL connections from staying open forever.

---

## `database.mysql`

This section is used only when:

```yaml
database:
  type: "MYSQL"
```

---

### `host`

```yaml
host: "localhost"
```

Database host.

Examples:

```yaml
host: "localhost"
host: "127.0.0.1"
host: "mysql.example.com"
```

---

### `port`

```yaml
port: 3306
```

MySQL/MariaDB port.

Default:

```text
3306
```

---

### `database`

```yaml
database: "minecraft"
```

Name of the MySQL/MariaDB database.

Example:

```yaml
database: "pureauth"
```

---

### `username`

```yaml
username: "root"
```

Database username.

Recommended:

Do not use `root` in production.  
Create a separate database user for PureAuth.

---

### `password`

```yaml
password: "password"
```

Database password.

Use a strong password.

---

### `table_prefix`

```yaml
table_prefix: "pureauth_"
```

Prefix added before PureAuth table names.

Default table:

```text
pureauth_users
```

Useful when multiple plugins or multiple PureAuth instances share one database.

Allowed characters:

```text
letters, numbers, underscores
```

Example:

```yaml
table_prefix: "lobby_auth_"
```

---

# Performance configuration

```yaml
performance:
  async:
    database_threads: 8
    crypto_threads: 4
    network_threads: 4
    queue_size: 512
```

This section controls PureAuth internal async workers.

PureAuth does heavy operations outside the main server thread, for example:

- database reads/writes,
- BCrypt password hashing,
- Mojang API checks,
- network-related tasks.

This helps avoid lag when many players log in at the same time.

---

## `database_threads`

```yaml
database_threads: 8
```

How many worker threads can process database tasks.

Examples of database tasks:

- checking if player is registered,
- loading account snapshot,
- updating login IP,
- saving 2FA status,
- saving recovery data,
- saving logout location.

Recommended:

### Small server

```yaml
database_threads: 2
```

### Medium server

```yaml
database_threads: 4
```

### Large server/network

```yaml
database_threads: 8
```

Important:

This should make sense with your database pool.

Example:

```yaml
database_threads: 8
database:
  pool:
    maximum_pool_size: 16
```

That is reasonable.

Bad example:

```yaml
database_threads: 32
database:
  pool:
    maximum_pool_size: 4
```

That creates too many database tasks waiting for too few connections.

---

## `crypto_threads`

```yaml
crypto_threads: 4
```

How many worker threads can process password hashing/checking.

PureAuth uses BCrypt, which is intentionally CPU-heavy.  
This is good for security, but it must be controlled.

Used for:

- checking `/login` password,
- hashing `/register` password,
- changing passwords,
- recovery answers,
- backup codes.

Recommended:

### Small server

```yaml
crypto_threads: 2
```

### Medium server

```yaml
crypto_threads: 4
```

### Large server

```yaml
crypto_threads: 4-8
```

Do not set this too high.  
If your CPU has 6 cores and you set this to 32, login attempts can overload your CPU.

---

## `network_threads`

```yaml
network_threads: 4
```

How many worker threads can process network/API tasks.

Used mainly for:

- Premium Auto-Login Mojang API checks,
- external network operations.

Recommended:

```yaml
network_threads: 2-4
```

For most servers, `4` is enough.

---

## `queue_size`

```yaml
queue_size: 512
```

Maximum number of queued async tasks per worker group.

This prevents unlimited task creation.

Example:

If 200 players all type `/login` at once, PureAuth will queue work instead of spawning unlimited threads.

Recommended:

### Small server

```yaml
queue_size: 128
```

### Medium server

```yaml
queue_size: 256
```

### Large server/network

```yaml
queue_size: 512
```

Very large networks can use:

```yaml
queue_size: 1024
```

Do not set this absurdly high unless you know why.  
A giant queue can hide overload instead of solving it.

---

# Network configuration

```yaml
network:
  mode: "LOCAL"
  redis:
    host: "localhost"
    port: 6379
    password: ""
    database: 0
    channel: "pureauth:network"
```

This section is for network/proxy behavior.

---

## `network.mode`

```yaml
mode: "LOCAL"
```

Available values:

```text
LOCAL
REDIS
```

### `LOCAL`

Default mode.

Use this when:

- you have one standalone Paper server,
- or one proxy instance,
- or one normal backend network path.

In `LOCAL` mode, PureAuth uses normal plugin messaging and local memory/session state.

This is the currently active production mode.

---

### `REDIS`

Reserved for future multi-proxy shared session state.

Important:

In PureAuth 6.0.0, Redis config exists, but Redis sync is not fully implemented yet.

That means:

```text
Do not enable REDIS expecting full multi-proxy Redis synchronization yet.
```

For now, keep:

```yaml
mode: "LOCAL"
```

unless Redis support is finished in a future release.

---

## `network.redis`

This section prepares connection details for Redis.

Current status:

```text
Prepared in config, not fully active yet.
```

---

### `host`

```yaml
host: "localhost"
```

Redis server host.

Example:

```yaml
host: "127.0.0.1"
```

---

### `port`

```yaml
port: 6379
```

Default Redis port.

---

### `password`

```yaml
password: ""
```

Redis password.

Empty means no password.

Example:

```yaml
password: "myStrongRedisPassword"
```

---

### `database`

```yaml
database: 0
```

Redis database index.

Default:

```text
0
```

---

### `channel`

```yaml
channel: "pureauth:network"
```

Redis pub/sub channel name planned for PureAuth network messages.

Recommended to leave unchanged.

---

# Settings configuration

```yaml
settings:
  safe_mode: false
  language: "EN"
  blindness_effect: true
```

---

## `safe_mode`

```yaml
safe_mode: false
```

If enabled, sensitive admin commands can only be used from console.

Affected commands:

```text
/pureauth unlock
/pureauth unregister
/pureauth register
/pureauth forcelogin
/pureauth setpassword
```

Recommended for public production servers:

```yaml
safe_mode: true
```

This protects against compromised admin accounts.

---

## `language`

```yaml
language: "EN"
```

Available:

```text
EN
PL
```

Example:

```yaml
language: "PL"
```

---

## `blindness_effect`

```yaml
blindness_effect: true
```

If enabled, unauthenticated players get blindness effect during ghost mode.

Ghost mode is used before login/register to prevent players from interacting normally before authentication.

---

# Premium Auto-Login

```yaml
premium_login:
  enabled: true
  require_same_ip: true
```

---

## `enabled`

```yaml
enabled: true
```

Enables `/premium`.

If disabled, players cannot enable Premium Auto-Login.

---

## `require_same_ip`

```yaml
require_same_ip: true
```

If enabled, Premium Auto-Login only works when the player's IP matches the last saved IP.

Recommended:

```yaml
require_same_ip: true
```

This is safer.

If disabled:

```yaml
require_same_ip: false
```

Premium players may auto-login even if their IP changes.

---

# Backup system

```yaml
backup:
  enabled: true
  interval_hours: 24
  max_backups: 10
```

---

## `enabled`

Enables automatic backups.

```yaml
enabled: true
```

---

## `interval_hours`

How often backups are created.

```yaml
interval_hours: 24
```

This means once every 24 hours.

---

## `max_backups`

Maximum number of backup files to keep.

```yaml
max_backups: 10
```

Older backups are removed automatically.

---

# Recovery system

```yaml
recovery:
  enabled: true
  questions:
    - "What is your mother's maiden name?"
    - "What was the name of your first pet?"
```

---

## `enabled`

Enables or disables `/recovery`.

```yaml
enabled: true
```

---

## `questions`

List of available recovery questions.

Players choose one question during `/recovery setup`.

You can translate or customize them.

Example:

```yaml
questions:
  - "Jak miał na imię twój pierwszy zwierzak?"
  - "W jakim mieście się urodziłeś?"
  - "Jaki jest twój ulubiony kolor?"
```

Important:

Do not reorder/remove questions carelessly if players already configured recovery.  
The plugin stores question ID, so changing order may make old accounts display a different question.

---

# Discord webhooks

```yaml
discord:
  enabled: false
  webhook_url: "YOUR_WEBHOOK_HERE"
  events:
    server_lifecycle: true
    user_login: false
    user_register: true
    user_changepass: true
    user_premium_toggle: true
    failed_attempts: true
    account_locked: true
    admin_usage: true
    admin_sensitive: true
```

---

## `enabled`

Enables Discord webhook notifications.

```yaml
enabled: true
```

---

## `webhook_url`

Discord webhook URL.

```yaml
webhook_url: "https://discord.com/api/webhooks/..."
```

---

## `events`

Controls which events are sent.

Examples:

```yaml
user_register: true
failed_attempts: true
account_locked: true
admin_sensitive: true
```

Recommended:

Keep sensitive admin actions enabled if you want audit logs.

---

# Security settings

```yaml
security:
  account_lock_enabled: true
  kicks_before_lock: 3
```

---

## `account_lock_enabled`

If enabled, accounts can be locked after too many failed attempts/kicks.

```yaml
account_lock_enabled: true
```

---

## `kicks_before_lock`

How many failed login kick events are allowed before account is locked.

```yaml
kicks_before_lock: 3
```

If a player repeatedly fails login and reaches this limit, account becomes locked and must be unlocked by admin.

Admin unlock command:

```text
/pureauth unlock <player>
```

---

# CAPTCHA

```yaml
captcha:
  enabled: true
  length: 5
  characters: "ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789"
```

---

## `enabled`

If enabled, registration requires CAPTCHA.

```yaml
enabled: true
```

Then players must use:

```text
/register <password> <password> <captcha>
```

If disabled:

```text
/register <password> <password>
```

---

## `length`

Length of generated CAPTCHA.

```yaml
length: 5
```

---

## `characters`

Characters used for CAPTCHA generation.

```yaml
characters: "ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789"
```

---

# Login limits

```yaml
login_timeout: 60
max_attempts: 3
min_password_length: 4
max_accounts_per_ip: 3
```

---

## `login_timeout`

How many seconds player has to login/register before being kicked.

```yaml
login_timeout: 60
```

---

## `max_attempts`

How many wrong login attempts are allowed before kick.

```yaml
max_attempts: 3
```

---

## `min_password_length`

Minimum password length.

```yaml
min_password_length: 4
```

Recommended:

```yaml
min_password_length: 6
```

or higher.

---

## `max_accounts_per_ip`

Maximum number of accounts from the same IP.

```yaml
max_accounts_per_ip: 3
```

Useful against account spam.

---

# Sessions

```yaml
sessions:
  enabled: true
  time_minutes: 1
```

---

## `enabled`

If enabled, players can reconnect without logging in again for a short time.

```yaml
enabled: true
```

---

## `time_minutes`

How long the session lasts.

```yaml
time_minutes: 1
```

Example:

```yaml
time_minutes: 5
```

Means session is valid for 5 minutes after logout.

---

# Admin Guard

```yaml
admin_guard:
  enabled: true
```

If enabled, players with this permission:

```text
pureauth.admin.guard
```

must enable 2FA.

Recommended:

Give `pureauth.admin.guard` to owners, admins and staff accounts.

---

# Update checker

```yaml
update_checker: true
```

Checks for plugin updates.

---

# Message interval

```yaml
message_interval: 10
```

How often login/register reminder messages are sent.

Value is in seconds.

```yaml
message_interval: 10
```

---

# Locations

```yaml
locations:
  spawn_login: ""
  spawn_register: ""
```

Do not edit manually unless you know the format.

Use commands:

```text
/pureauth location login
/pureauth location register
```

---

# Messages

```yaml
messages:
  en:
    ...
  pl:
    ...
```

PureAuth supports English and Polish messages.

Set language here:

```yaml
settings:
  language: "EN"
```

or:

```yaml
settings:
  language: "PL"
```

You can edit all messages manually.

---

## 12. Recommended configs

### Small standalone server

```yaml
database:
  type: "SQLITE"
  pool:
    maximum_pool_size: 1
    minimum_idle: 1

performance:
  async:
    database_threads: 2
    crypto_threads: 2
    network_threads: 2
    queue_size: 128

network:
  mode: "LOCAL"
```

---

### Medium MySQL server

```yaml
database:
  type: "MYSQL"
  pool:
    maximum_pool_size: 16
    minimum_idle: 4

performance:
  async:
    database_threads: 4
    crypto_threads: 4
    network_threads: 4
    queue_size: 256

network:
  mode: "LOCAL"
```

---

### Large network

```yaml
database:
  type: "MYSQL"
  pool:
    maximum_pool_size: 16
    minimum_idle: 4
    connection_timeout_ms: 10000
    idle_timeout_ms: 600000
    max_lifetime_ms: 1800000

performance:
  async:
    database_threads: 8
    crypto_threads: 4
    network_threads: 4
    queue_size: 512

network:
  mode: "LOCAL"
```

For very large networks, you may test:

```yaml
maximum_pool_size: 32
database_threads: 8
crypto_threads: 8
queue_size: 1024
```

But do this only after checking CPU and database usage.

---

## 13. Notes for networks

For BungeeCord/Velocity networks:

- Use MySQL/MariaDB.
- Install `pureauth-paper` on backend Paper servers.
- Install `pureauth-bungee` or `pureauth-velocity` on proxy.
- Keep backend servers in `online-mode=false`.
- Keep `network.mode: "LOCAL"` for now.
- Redis config is reserved for future multi-proxy shared state.

---

## 14. Troubleshooting

### Plugin disables itself on startup

Check:

```properties
online-mode=false
```

PureAuth will disable itself if backend server is in online mode.

---

### Players cannot register with `/register <pass> <pass>`

Check if CAPTCHA is enabled:

```yaml
captcha:
  enabled: true
```

If CAPTCHA is enabled, command is:

```text
/register <pass> <pass> <captcha>
```

---

### SQLite does not work on a network

SQLite is not recommended for proxy networks.

Use:

```yaml
database:
  type: "MYSQL"
```

---

### Premium Auto-Login does not work

Check:

```yaml
premium_login:
  enabled: true
  require_same_ip: true
```

If `require_same_ip` is true, player must connect from the same IP as before.

Also make sure Mojang API is reachable.

---

### PlaceholderAPI placeholders do not work

Make sure PlaceholderAPI is installed.

Available placeholders:

```text
%pureauth_logged%
%pureauth_has_2fa%
```

---

### Admin command says no permission

Give the specific permission.

Example:

```text
pureauth.admin.reload
pureauth.admin.unlock
pureauth.admin.setpassword
```

Do not rely only on `pureauth.admin` unless your permissions plugin is configured to inherit children.

---

## 15. Quick command reference

### Player commands

```text
/register <password> <password> [captcha]
/login <password>
/changepass <old> <new> <new>
/premium
/cracked
/2fa setup
/2fa remove
/2fa recovery <code>
/recovery setup
/recovery remove
/recovery start
/recovery pass <new> <new>
```

### Admin commands

```text
/pureauth
/pureauth reload
/pureauth stats
/pureauth unlock <player>
/pureauth unregister <player>
/pureauth register <player> <password>
/pureauth forcelogin <player>
/pureauth info <player>
/pureauth setpassword <player> <newpass>
/pureauth accounts <IP>
/pureauth location <login|register>
```

---

## 16. Quick permission reference

```text
pureauth.admin
pureauth.admin.reload
pureauth.admin.stats
pureauth.admin.unlock
pureauth.admin.unregister
pureauth.admin.register
pureauth.admin.forcelogin
pureauth.admin.info
pureauth.admin.setpassword
pureauth.admin.accounts
pureauth.admin.location
pureauth.admin.guard
```
```