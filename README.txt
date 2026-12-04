ATIF KHAN PORTFOLIO — DATABASE-FREE
====================================
Includes responsive anime-dark portfolio, generated avatar/favicon, social links,
RP career timeline, gallery, password-only admin panel, JSON file storage and
admin-only media uploads.

RUN LOCALLY (Node.js 18+):
1. Extract ZIP and open terminal in this folder.
2. Run: npm install
3. Copy .env.example to .env.
4. Set ADMIN_PASSWORD to a strong private password (12+ characters).
5. Set SESSION_SECRET to a random secret (32+ characters).
6. Run: npm start
7. Open http://localhost:3000

NO DATABASE: site content is stored in data/site.json; uploads are stored in
uploads/. No SQL, SQLite, MongoDB or other database is used.

IMPORTANT:
- A backend server is required for secure login, persistent edits and uploads.
- Never publish the .env file or put secrets in frontend code.
- Use HTTPS in production.
- This starter uses Express's in-memory session store. For production, configure
  a persistent file-backed session store; this still does not require a database.
- Free hosting must support Node.js AND persistent writable disk. Some free hosts
  erase local files on restart/deploy, which would erase JSON edits/uploads.
- Gallery supports JPG/JPEG/PNG/WEBP/GIF/MP4/WEBM up to 60 MB.
- Make regular backups of data/site.json and uploads/.

Profile details included from your answers: LIVE RUSSIA Babylon (Administrator
Level 3, Senior Administrator Level 4, Curator of Rhythm Television/RTV);
Grand RP Servers 4, 6 and 9 (Administrator Level 2). No dates added.
