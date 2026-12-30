# ClipHarbor
React, Tailwind, Express and SQLite. Downloads direct media files from admin-approved https hosts only.

## Install
1. Install Node.js 22.13 or newer. Install FFmpeg for MP3 and 480p (optional).
2. `npm install`
3. `cp .env.example .env` and set ADMIN_EMAIL and ADMIN_PASSWORD (10+ characters). They create the first admin only.
4. `npm run dev`, then open http://localhost:3000 and http://localhost:3000/admin
5. In Admin > Sources, add a host you are authorized to use (exact hostname).

Rerun `npm run dev` after code changes. Keep NODE_ENV=development on plain http.

## Deploy (Linux server with HTTPS)
1. Install Node and FFmpeg, copy the project, run `npm install && npm run build`.
2. In .env set NODE_ENV=production and TRUST_PROXY=1.
3. Run `node --env-file=.env server.js` under systemd or PM2.
4. Put Caddy in front: `your-domain.com { reverse_proxy localhost:3000 }`
5. Back up data.db (and its location must be on persistent storage).

## Notes
- Roles: admin (everything), editor (dashboard, history, website content).
- The browser holds a file in memory while downloading, so keep MAX_MB modest.
- Only add hosts you trust: the server connects to them.
