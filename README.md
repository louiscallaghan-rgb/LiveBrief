# WaveRoom — Live Review Platform

Real-time video review tool with MP4 uploads, timecode notes, and export briefs.

## Deploy to Render (free)

1. Upload these files to a GitHub repo
2. Go to render.com → New Web Service → connect your repo
3. Set Build Command: `npm install`
4. Set Start Command: `node server.js`
5. Add environment variables for Cloudflare R2 (for MP4 uploads):
   - R2_ACCOUNT_ID
   - R2_ACCESS_KEY_ID
   - R2_SECRET_ACCESS_KEY
   - R2_BUCKET_NAME

## Files
- server.js        — Express + Socket.io server
- package.json     — Dependencies
- public/index.html — Full frontend (black/green UI)
