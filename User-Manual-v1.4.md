## --- PLAYER COMMANDS ---

### 1. /register

Command: `/register <password> <password> [captcha]`

Description: Registers a new account.

*Note: If Captcha is enabled, a code will appear in the chat which must be entered as the 3rd argument.*

### 2. /login

Command: `/login <password>`

Description: Logs the player into their account.

### 3. /changepass

Command: `/changepass <old password> <new password> <new password>`

Description: Allows a logged-in player to change their password.

## --- ADMIN COMMANDS (Permission: pureauth.admin) ---

### 4. /pureauth

Command: `/pureauth`

Description: Displays the help menu with a list of available administrative commands.

### 5. /pureauth reload

Command: `/pureauth reload`

Description: Reloads the plugin configuration (messages, settings, and language) without restarting the server.

### 6. /pureauth unregister

Command: `/pureauth unregister <player>`

Description: Deletes a player's account from the database.

**Safe Mode: Subject to SAFE-MODE restrictions.**

### 7. /pureauth register

Command: `/pureauth register <player> <password>`

Description: Manually registers an account for a player (online or offline).

**Safe Mode: Subject to SAFE-MODE restrictions.**

### 8. /pureauth forcelogin

Command: `/pureauth forcelogin <player>`

Description: Forcefully logs in a specific player (bypassing the password requirement).

**Safe Mode: Subject to SAFE-MODE restrictions.**

### 9. /pureauth location

Command: `/pureauth location <login|register>`

Description: Sets the global teleport location for authentication.

* **'login':** Where players are teleported when they join and need to log in.
* **'register':** Where unregistered players are teleported.

*Note: Set this at your current physical position.*

### 10. /pureauth info

Command: `/pureauth info <player>`

Description: Displays detailed information about a player: Registration IP, Last Login IP, and Last Login Timestamp.

### 11. /pureauth setpassword

Command: `/pureauth setpassword <player> <new password>`

Description: Administratively changes a player's password (does not require the old password).

**Safe Mode: Subject to SAFE-MODE restrictions.**

### 12. /pureauth accounts

Command: `/pureauth accounts <IP>`

Description: Lists all usernames registered to a specific IP address.

### 13. /pureauth stats

Command: `/pureauth stats`

Description: [CONSOLE ONLY] Displays a comprehensive report of the plugin status, including users, database, and all settings.

--- CONFIGURATION & SYSTEM NOTES ---

* **Configuration:** To change messages, colors, and limits, see the `config.yml` file.
* **Language Support:** Switch between EN and PL in `config.yml`.
* **Captcha System:** Adds a required verification code during registration (can be disabled).
* **Safe Mode:** Sensitive admin commands are blocked in-game and only work from Console if enabled.
* **Blindness Toggle:** Option to enable/disable the blindness effect during login.
* **Fail-Safe:** Automatically blocks connections if `online-mode=true` is detected.

The plugin is for Minecraft version 1.21.X (Paper engine). JDK-21.

Developed by SzymeX Dev Studio.