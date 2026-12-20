PHISHGUARD — ONLINE-READY HACKATHON PROJECT
============================================

CONTENTS
- public/index.html: website interface
- netlify/functions/: server-side URL reputation lookup and health check
- netlify.toml: hosting configuration and browser security headers
- PhishGuard_Online_Presentation.pdf: judge presentation
- OFFLINE_BACKUP/: previous offline demonstration website and PDF

IMPORTANT
- This is an online-ready project, not yet a published public website.
- No website can be guaranteed unhackable or guaranteed never to fail.
- Google Safe Browsing is intended for non-commercial use. Review its terms and attribution requirements.
- A "no known match" result is NOT a safety certification.
- Message/email analysis uses transparent local rules, not a trained AI model.
- The submitted URL is never fetched/opened by this application.
- The API key is stored as a server-side environment variable, not in browser code.
- Do not paste passwords, OTPs, private messages or confidential URLs.

PUBLISH ONLINE — USE GITHUB + NETLIFY (RECOMMENDED FOR SERVER FUNCTIONS)
1. Sign in to GitHub: https://github.com/
2. Create a new repository named phishguard (Public is easiest for this demo).
3. Extract this ZIP on your computer.
4. Open the extracted PhishGuard_Online_Ready folder. Upload its CONTENTS to the repository root (the public folder, netlify folder and netlify.toml should be at the top level).
5. On Netlify, sign in: https://app.netlify.com/
6. Choose Add new project -> Import an existing project -> GitHub.
7. Authorize GitHub, select the phishguard repository, and deploy. Netlify reads netlify.toml, publishes the public folder and deploys the server functions.
8. Netlify will show your public website URL ending in netlify.app.

ENABLE LIVE URL REPUTATION CHECKS
9. Create a Google Cloud project and enable Google Safe Browsing API. Create an API key:
   https://developers.google.com/safe-browsing/reference
10. In Netlify, open your project -> Project configuration / Environment variables.
11. Add:
    Name: GOOGLE_SAFE_BROWSING_API_KEY
    Value: your Google API key
12. In Google Cloud, restrict the key to the Safe Browsing API where possible. Never put the key in index.html or share it in chat.
13. Trigger a new deploy after adding the variable.
14. Open your Netlify URL. It should say "Online scanner configured".
15. Test:
    Benign example: https://www.wikipedia.org/
    Google test page: https://testsafebrowsing.appspot.com/s/phishing.html

If the online reputation lookup is not configured, the website will clearly report that checking is unavailable. Do not claim live URL protection until the configured test succeeds.

FOR THE EVENT
Keep the hosted website URL and the OFFLINE_BACKUP folder on your laptop/pendrive. The PDF is included at the project root. If the internet or hosting fails, open OFFLINE_BACKUP/index.html locally.
