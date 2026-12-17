# Randomizer

GitHub Pages hosts the landing page. Google Apps Script hosts the admin and draw pages.

Copy backend/Code.gs into the Apps Script project. Set private script properties ADMIN_TOKEN (strong secret) and RECIPIENTS (comma-separated default email addresses). Deploy as web app, execute as owner, access Anyone. For updates use Deploy > Manage deployments > Edit > New version > Deploy to preserve the existing /exec URL.

Admin enters options (2–100 distinct, one per line), extractor label, optional recipient override, and admin password. Default options are Jappo Sotto Pontos and Jappo Cinema; default label MiC. Default recipients come from private properties. Create a session and share the unique link after recipients receive the commitment. No extractor login. Anyone with the link can draw once by selecting an integer 1–100. A new session is possible after the previous draw completes. Only the latest session is stored. Distribution is balanced as closely as possible over 100 slots, with remainder slots randomly assigned. The SHA-256 commitment detects changes after commitment, not malicious initial mapping or administrator impersonation. Email failures may occur. No live end-to-end test has been performed.
