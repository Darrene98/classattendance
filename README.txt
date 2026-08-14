CLASS ATTENDANCE PWA

Files:
- index.html
- manifest.json
- sw.js
- icon-192.png
- icon-512.png

HOW TO USE LOCALLY
Open index.html in a browser. Core attendance features work locally.
PWA installation/service worker requires HTTPS or localhost, so installability becomes active after hosting.

HOW TO DEPLOY TO VERCEL
1. Put all files in one folder/repository.
2. Import the repository into Vercel, or upload as a static project.
3. No build step is required for this version.
4. Once deployed over HTTPS, supported browsers can install it as an app.

IMPORTANT
This version still stores attendance in browser localStorage.
That means data does NOT automatically sync between devices.

For multi-device/cloud storage, connect the frontend to a server-side API.
A practical architecture is:
Browser/PWA -> Vercel API route/serverless function -> Google Sheets API

Do not put a Google service-account private key directly in index.html.
Keep credentials in Vercel Environment Variables and call Google Sheets only from the server-side function.


NEW IN THIS VERSION
- Two workspaces: Institute and Individual Class.
- Institute workflow remains unchanged.
- Individual sessions store name, date, start/end time, flexible fee, payment status and notes.
- Default individual session is 2 hours and Rs. 2,000.
- Individual records can be edited, deleted, filtered and exported to Excel.
- Editor Mode includes separate institute, individual and combined income totals.
