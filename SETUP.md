# Randomizer — deployment

1. Repository Settings > Pages > Deploy from a branch > main / root.
2. Create a standalone project at https://script.google.com/ and paste backend/Code.gs into Code.gs.
3. In Project Settings > Script properties set ADMIN_TOKEN and DRAW_TOKEN to distinct long random secrets, and RECIPIENTS to the private comma-separated recipient emails. Never commit these values.
4. Deploy > New deployment > Web app > Execute as me > Anyone (if permitted). Authorize MailApp. Copy the /exec URL.
5. Set endpoint in index.html to that URL and commit. Share the draw token privately with the designated extractor.
6. Admin opens the web app, enters admin token and clicks Nuova sessione. Verify commitment email arrives before sharing the draw link. Extractor enters draw token and integer 1–100. Verify result email. Each session allows one draw; admin may open another after completion.

The first configuration is Pizza/Jappo, 50 slots each, extractor label MiC. Options and label are currently hardcoded in the backend. The session lock prevents concurrent draws. The SHA-256 commitment detects changes to the revealed mapping if recipients retain the original email; it does not prevent a server owner from choosing a biased mapping or impersonating the extractor. Email delivery is not guaranteed; a failed delivery is reported in the draw response. Only the latest session is stored server-side. No live deployment or end-to-end test has yet been performed.
