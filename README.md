# Game Helper Bot

A Telegram bot for browsing and managing game mods, with user accounts, compatibility checks and an admin panel.

## Features

**For users**
- Registration and login with email and password (bcrypt hashing, email domain validation)
- Mod catalog for 4 games, grouped by game version
- Compatibility check against the user's PC specifications
- Bug and complaint reports sent automatically to administrators
- Profanity filter

**For administrators** ("Editor" menu)
- Ban and unban users by ID (`active` / `banned` status in the database)
- Add and remove mods
- Broadcast announcements to all users
- View user info (ID, registration date) and reset email or password
- Password-protected emergency shutdown

## Tech stack

- Python, pyTelegramBotAPI
- PostgreSQL (psycopg2)
- bcrypt

## Getting started

1. Create the database from `gamehelper.sql`.
2. Install dependencies:

   ```bash
   pip install pyTelegramBotAPI psycopg2-binary bcrypt
   ```

3. In `ghbot.py`, set the database connection, the bot token from @BotFather and the admin chat IDs.
4. Run:

   ```bash
   python ghbot.py
   ```

## Note

Built as a learning project.
