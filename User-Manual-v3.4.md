## --- PLAYER COMMANDS ---

### 1. /register

Command: `/register <password> <password> [captcha]`

Description: Registers a new account.

### 2. /login

Command: `/login <password>`

Description: Logs you into the server.

*Note: If you have 2FA enabled, you will be asked for your code after this step.*

### 3. /changepass

Command: `/changepass <old> <new> <new>`

Description: Changes your current password.

### 4. /premium

Command: `/premium`

Description: Enables Auto-Login via IP Trust.

**Requirement: Requires Mojang account verification.**

### 5. /cracked

Command: `/cracked`

Description: Disables Auto-Login.

### 6. /2fa setup [NEW]

Command: `/2fa setup`

Description: Starts the 2FA configuration process.

**How it works:**

* The server generates a **Secret Key**.
* You must manually add this key to your **Google Authenticator** app.
* Type the code from the app to confirm setup.

### 7. /2fa remove [NEW]

Command: `/2fa remove`

Description: Disables 2FA protection.

*Note: Requires a valid code from your app to confirm identity before removal.*

## --- ADMIN COMMANDS (Permission: pureauth.admin) ---

### 8. /pureauth

Command: `/pureauth`

Description: Displays the help menu.

### 9. /pureauth unlock

Command: `/pureauth unlock <player>`

Description: Unblocks an account locked by brute-force protection.

### 10. /pureauth unregister

Command: `/pureauth unregister <player>`

Description: Deletes a player's account (including password and 2FA data).

### 11. /pureauth register

Command: `/pureauth register <player> <password>`

Description: Manually registers an account for a player.

### 12. /pureauth forcelogin

Command: `/pureauth forcelogin <player>`

Description: Forces a player to be logged in immediately (bypasses 2FA).

### 13. /pureauth setpassword

Command: `/pureauth setpassword <player> <password>`

Description: Force-changes a player's password.

### 14. /pureauth info

Command: `/pureauth info <player>`

Description: Displays detailed info: IP, Last Login, Premium Status, Lock Status, and **2FA Status**.

### 15. /pureauth accounts

Command: `/pureauth accounts <IP>`

Description: Lists all usernames registered to a specific IP address.

### 16. /pureauth location

Command: `/pureauth location <login|register>`

Description: Sets the teleport spawn points for unauthenticated players.

### 17. /pureauth reload

Command: `/pureauth reload`

Description: Reloads the `config.yml` and all plugin settings.

### 18. /pureauth stats

Command: `/pureauth stats`

Description: [CONSOLE ONLY] Shows technical statistics and configuration settings.

--- SYSTEM FEATURES ---

* **2FA:** Optional high-security verification using TOTP apps.
* **Security:** All passwords are encrypted using **BCrypt**.
* **Discord:** Embed notifications for logins and admin actions.
* **Safe Mode:** Admin commands can be restricted to Console only.

Developed by SzymeX Dev Studio.