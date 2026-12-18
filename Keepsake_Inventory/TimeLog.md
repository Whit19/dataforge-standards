# Keepsake Inventory — Time Log

| Date | Session summary |
|---|---|
| Before 2026-11-26 | Pre-kickoff prototype: a single-file Claude artifact for photographing and categorizing household items, built and tested on iPhone over several rounds. Added category and sub-category management, Antique flag, maker's mark, quantity for sets, measured pictures, the decision workflow with follow-ups and dates, photo carousel and Edit button, and a JSON export. Hit sign-in, storage-reliability and visibility problems with published artifacts, which led to the decision to rebuild as a Firebase PWA. |
| 2026-11-26 | Kickoff: moved the work into a Claude Project, reviewed the DataForge standards, scaffolded the 7 standard docs and the Project Instructions snippet. Repo, Notion row and Firebase project still to do. |
| 2026-11-26 to 2026-11-30 | Built and deployed the full app, from an empty repo to a working installed PWA: repo, Notion row, separate Firebase project and deployed rules; PWA shell and icons; sign-in and approval gates; item list, viewer with zoom, add/edit form with photo upload; Menu, Manage categories, Family members, People & access and Download backup. Deployed to Hosting, installed on iPhone, confirmed a photo upload and a backup zip with photos. |
| 2026-12-18 | Docs only: closed KII-002 (prototype export marked done by Tom) and removed the export step from the open lists; the import waits on the exported file's location. |
