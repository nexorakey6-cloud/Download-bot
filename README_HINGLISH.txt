UNIVERSAL MEDIA DOWNLOADER v3.0 — FULL COPY BUILD
==================================================

This is a separate copy of the uploaded original source. Original user/admin
menus, callback names, downloader workflow, queue, playlist, stats, force
channels, banner, broadcast, ban/unban, export and history logic are retained.

TERMUX INSTALL (NO SHARED STORAGE / DOCUMENTS DEPENDENCY)
---------------------------------------------------------
1) Extract this folder inside Termux HOME, e.g. ~/Universal_Media_Downloader_v3_FULL_COPY
2) cd ~/Universal_Media_Downloader_v3_FULL_COPY
3) cp .env.example .env
4) nano .env
5) Put your NEW bot token and numeric Telegram admin ID in .env.
6) chmod +x start.sh && ./start.sh

To start again after installation:
  cd ~/Universal_Media_Downloader_v3_FULL_COPY
  ./start.sh

FIXES APPLIED
-------------
- Python 3.14 main-thread asyncio event-loop initialization.
- Shared safe_edit_message() for all callback edits: text messages are edited;
  captioned media edits caption when possible; media-only messages get a new
  text reply instead of BadRequest: There is no text in the message to edit.
- BASE_DIR is initialized before logs/config are accessed.
- Logs and JSON data are stored beside bot.py, not based on current directory.
- .env configuration; no old token/admin ID copied into this source.
- Temp download directories are created and cleaned inside this project only.

SECURITY
--------
The source/screenshots previously exposed a Telegram bot token. Revoke that
old token using @BotFather and create a NEW token. Never post .env or logs.

LIMITATIONS
-----------
No one can honestly guarantee zero runtime errors: Telegram outages, DNS,
Android network/certificate issues, platform API changes, unavailable/private
videos, Telegram upload limits, and yt-dlp extractor changes are external.
This build passes static Python syntax checks; live Telegram and every platform
cannot be verified without running it with your own bot token and network.
Do not disable TLS certificate verification to work around SSL errors.
