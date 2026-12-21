𝐉𝐔𝐋𝐈𝐀𝐍𝐎 TUP UP — WEBSITE SOURCE
================================

នេះជា source code គេហទំព័រ JULIANO TUP UP ដែលបានកែ endpoint
ឱ្យភ្ជាប់ទៅ Cloudflare Worker ថ្មីរបស់គម្រោងនេះ។

WORKER
- Base URL: https://juioottt.kl4476327.workers.dev
- Roblox lookup: POST /lookup
- Create order: POST /order
- Order status: GET /status?id=...

ចំណាំ៖ Worker ត្រូវមាន route ទាំងនេះ និងបានកំណត់ Telegram,
BuySellRobux និង KV រួចរាល់នៅ Cloudflare។

FILES
- index.html       Main page
- roblox.html      Roblox top-up page
- payment.html     Payment page
- style.css        Existing styles
- script.js        Frontend behavior (Worker endpoints updated)
- server.js        Existing Node/Express server
- package.json     Render/npm configuration
- assets/icons/    Website icon and payment image assets

RUN
- Install dependencies: npm install
- Start: npm start
- Render Start Command: npm start

ការកែនេះផ្លាស់ប្ដូរតែ URL របស់ API ក្នុង script.js និងឯកសារ README។
មិនបានប្ដូរ layout, CSS, package prices, QR image URL,
Cloudinary image URLs ឬមុខងារផ្សេងៗទេ។
