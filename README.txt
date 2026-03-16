TikTok LIVE Rewards - mobile and Render ready

How to use on Mac and phone:
1. Open Terminal in this folder
2. Run:
   npm install
   node server.js
3. Find your Mac IP:
   ipconfig getifaddr en0
4. Open on phone:
   http://YOUR_MAC_IP:3000

Important:
- Use node server.js only
- Do not use python http.server for this package
- Mac and phone must be on same Wi-Fi

How to deploy on Render:
1. Upload all files to GitHub
2. Create Render Web Service
3. Build Command: npm install
4. Start Command: npm start

Then open your Render URL.
