# Minecraft AFK Bot - Number 2

## Username and login
- Set in `settings.json` under `bot-account.username` (currently `Tenali_Rama`).
  Spaces are not allowed in Minecraft names.
- `bot1-username` must hold Bot 1's name. Bot 2 refuses to start if they match.
- Login type is `offline`, same as Bot 1. No Microsoft account or account password
  is used. This only works on servers that allow offline (cracked) players.
- `utils.auto-auth.password` is the in-game /register and /login password.

## Run (Node.js 22 or newer)
    cd bot2
    npm ci
    npm start
Dashboard: http://localhost:5010 (Bot 1 stays on 5000).
Run Bot 1 in its own terminal from its own folder.
Ctrl+C is ignored by the code (same as Bot 1): close the terminal to stop.
The dashboard Stop button disconnects the bot but keeps the web page running.
Do not set the same PORT variable for both bots on one machine.

## GitHub
1. Create a new **private** repository (settings.json contains a password).
2. From inside `bot2`:

       git init
       git add .
       git commit -m "Minecraft AFK Bot Number 2"
       git branch -M main
       git remote add origin https://github.com/YOUR_USER/YOUR_REPO.git
       git push -u origin main

`node_modules` is excluded by `.gitignore`.

## Deploy (example: Render)
1. New > Web Service, pick the Bot 2 repository (separate service from Bot 1).
2. Build command `npm ci`, start command `npm start`.
3. Render sets PORT itself. The bot pings itself using RENDER_EXTERNAL_URL.
4. The dashboard has no login: anyone with the URL can stop the bot or send
   commands as it. Keep the URL private.

## Changes from Bot 1
- Username, project name, dashboard title, default port 5010.
- Startup check of username, login type and server settings.
- Stop button fix: Bot 1's code reconnects after you press Stop.
- Bot 2 does not reply to Bot 1's chat, which would otherwise loop.

## Notes
- `leaveRejoin.js` is included, but Bot 1's `index.js` never loads it, so Bot 2
  does not either.
- Check the server allows AFK bots and second accounts.
