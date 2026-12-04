FOCUS HUB - install guide
1. Host this whole folder on any free static host (HTTPS is required for install + offline):
   - Netlify: drag the folder onto app.netlify.com/drop
   - GitHub Pages: upload the files to a repo, Settings > Pages
   - Cloudflare Pages / Vercel also work
2. Open the site URL on your phone or computer.
   - iPhone (Safari): Share > Add to Home Screen
   - Android / desktop Chrome or Edge: Install icon in the address bar, or menu > Install app
3. After the first load it works offline. Data is stored on that device only.
To ship an update, change the files and bump CACHE in sw.js (focus-hub-v1 -> v2).
