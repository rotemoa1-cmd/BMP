Burnham Feedstock Calculator — Progressive Web App (PWA)

Files:
- index.html               (PWA-ready HTML with manifest + SW registration)
- manifest.json            (app metadata + icons)
- service-worker.js        (offline caching)
- icon-192.png, icon-512.png, apple-touch-icon-180.png

How to host:
1) Put ALL these files in the SAME folder on an HTTPS host (GitHub Pages, Netlify, etc.).
2) Visit the URL on your phone.
3) On Android Chrome you'll see 'Install app'; on iOS Safari use Share → Add to Home Screen.

Note: Service workers require top-level context; SharePoint embed iframes usually block SW scope.
Host at a dedicated origin for best results (e.g. GitHub Pages) and link/embed from SharePoint if needed.
