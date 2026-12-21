𝐉𝐔𝐋𝐈𝐀𝐍𝐎 TUP UP — WEBSITE SOURCE
================================

This package contains the supplied website files with the visible store branding
renamed to 𝐉𝐔𝐋𝐈𝐀𝐍𝐎 TUP UP. Existing layout, package prices, QR/payment UI,
image URLs, Roblox lookup URL, and Telegram order/status URLs were preserved.

FILES
- index.html       Main page
- roblox.html      Roblox top-up page
- payment.html     Payment page
- style.css        Existing styles
- script.js        Existing frontend behavior
- server.js        Existing Node/Express server
- package.json     Render/npm configuration

RUN
- Install dependencies with: npm install
- Start with: npm start
- Render Start Command: npm start

IMPORTANT BACKEND NOTE
The original URLs are intentionally unchanged at this branding stage:
- Roblox lookup: https://jn-roblox-lookup.azhary01966.workers.dev/lookup
- Telegram order: https://jn-telegram-api.azhary01966.workers.dev/order-3
- Telegram status: https://jn-telegram-api.azhary01966.workers.dev/status?id=...
These still point to the previous shared services. The new dedicated Telegram bot
and Worker for this separate project have NOT been configured yet. We can replace
these endpoints after the new bot/Worker is created and deployed.

ASSETS NOTE
The supplied source references local files under assets/icons/ (bank icons, QR,
Telegram icon, and fallback avatar). Those binary image files were not included
in the files supplied for this edit, so copy the original assets/icons folder into
this project before deployment. External Cloudinary image URLs remain unchanged.
