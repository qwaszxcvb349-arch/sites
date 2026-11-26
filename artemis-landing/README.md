# Artemis landing site
Two buttons only: open the bot's WhatsApp chat, download the app. Static files, no backend, no data.
Edit `config.js` (bot number + bot server). The APK is NOT in this repo: the button links to `<server>/artemis-bridge.apk`,
which the bot server keeps serving, so each new app release updates the download without touching this site.
Deploy: its own GitHub repo + its own Vercel project (static, no build command).
