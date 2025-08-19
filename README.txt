
Rewards — Farcaster Mini App
============================

Files included:
- index.html               → your Mini App UI (static)
- og.png                   → 1200x800 share image (3:2)
- icon-1024.png            → 1024x1024 app icon (no alpha)
- splash-200.png           → 200x200 splash icon
- .well-known/farcaster.json → manifest
- (this) README.txt

Deploy (super simple):
1) Put these files in a new GitHub repo and connect to Vercel (or Netlify/Cloudflare Pages).
2) After deployment you get a domain like: rewards-yourname.vercel.app
3) Replace YOUR_DOMAIN in:
     - index.html (two places inside <meta name="fc:miniapp"> and <meta name="fc:frame">)
     - .well-known/farcaster.json (iconUrl, homeUrl, splashImageUrl)
   with your actual domain (no extra path for the manifest URLs).
4) Visit https://farcaster.xyz/~/settings/developer-tools and enable Developer Mode.
5) Open the Mini App Debug Tool in Warpcast (desktop) and preview your deployed URL.
6) Use the 'Publishing' guide to host the manifest or create a Farcaster-hosted manifest,
   then optionally set up a redirect from /.well-known/farcaster.json to the hosted manifest.

Notes:
- The SDK is loaded via CDN; no build step is required.
- The footer links to your profile: https://warpcast.com/aminphantom.eth
- To change text or style, edit index.html.
