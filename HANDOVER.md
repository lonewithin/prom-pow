# HANDOVER

## Dec 2, 2026: rebrand PROM → Tripogap
Promise renamed the "PROM" brand to **Tripogap** (the phone app "PROM Terminal" is now "Tripogap"). In this repo only user-facing labels changed: the standalone 'PROM' wordmark/title in `apps/unfollow.html` and `apps/prompack.html` now reads 'Tripogap'. Left as is on purpose (Promise to decide): his own name/handle uses ('Promise · PROM', 'Built by PROM · @promiseishere') and the product names PROMCHAT / PROMKIT / PROMWALLET / PROMPACK, because their internal strings (backup file id `PROMKIT`, chat code checks, the `PROMCHAT-SAFETY-v1` safety-number salt) must stay the same or old backups and chats between old/new versions would break.
No ids, paths, env var names, wallet addresses or behaviour changed. No tests exist in this repo; the edited files were syntax-checked.

— tripogaphills, 2026-12-02
