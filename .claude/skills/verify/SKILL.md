---
name: verify
description: Build Duck Duck Debug and drive its real UI, API and database by uploading Java files. Use to prove a change to this repo works.
---

# Verify

Start at the repo root. Needs Node 18+, `python3`, and free ports 3000, 8000, 27099. It works on a temp copy with a throwaway MongoDB, so re-copy after editing.

## Run the upload flow end to end

```bash
ROOT=$PWD
rm -rf /tmp/ddd && mkdir -p /tmp/ddd && cp -r "$ROOT" /tmp/ddd/repo
mkdir -p /tmp/ddd/mongo
(cd /tmp/ddd/mongo && npm i mongodb-memory-server@10 >/dev/null && exec node -e "require('mongodb-memory-server').MongoMemoryServer.create({instance:{port:27099}}).then(()=>{console.log('ready');setInterval(()=>{},1e6)})" > log) &
MONGO=$!
until grep -q ready /tmp/ddd/mongo/log 2>/dev/null; do sleep 2; done
cd /tmp/ddd/repo/Backend
npm ci
[ -e schemas/user.js ] || ln -s User.js schemas/user.js
[ -e schemas/code.js ] || ln -s Code.js schemas/code.js
MONGO_URI=mongodb://127.0.0.1:27099/test PORT=8000 node server.js > /tmp/ddd/api.log 2>&1 &
API=$!
until grep -q "Connected to MongoDB" /tmp/ddd/api.log; do sleep 1; done
cd ../Frontend
npm ci && npm run build
python3 -m venv /tmp/ddd/venv && /tmp/ddd/venv/bin/pip -q install playwright && /tmp/ddd/venv/bin/playwright install chromium
npx webpack serve --no-open > /tmp/ddd/web.log 2>&1 &
WEB=$!
until curl -sf localhost:3000 >/dev/null; do sleep 1; done
SAMPLE="$ROOT/DummyProj" /tmp/ddd/venv/bin/python - <<'PY'
import os
from playwright.sync_api import sync_playwright
with sync_playwright() as p:
    page = p.chromium.launch().new_page(viewport={"width": 1280, "height": 800})
    page.goto("http://localhost:3000")
    page.get_by_role("button", name="Start Debugging").click()
    page.locator("input[type=file]").set_input_files(os.environ["SAMPLE"])
    page.get_by_text("Java files").wait_for()
    print(page.locator(".bubble").inner_text())
    page.screenshot(path="/tmp/ddd/debug.png")
PY
curl -s -X POST localhost:8000/api/user -H 'content-type: application/json' -d '{"name":"v","email":"v@example.com","password":"throwaway"}'; echo
curl -s localhost:8000/api/user/email/v@example.com; echo
```

Expect `4 Java files scraped and saved.` in the bubble and a user returned by both calls. Look at `/tmp/ddd/debug.png` for UI changes, and extend the script to click through what you changed.

```bash
kill $WEB $API $MONGO
```

The temp copy gets lowercase symlinks because the code requires `schemas/user` and `schemas/code` but the files are `User.js` and `Code.js`; without them the server only starts on a case-insensitive filesystem (macOS default).

Not covered: the voice, retrieval, answer and speech steps. They need `OPENAI_API_KEY`, `ELEVENLABS_API_KEY`, `LANGCHAIN_API_KEY`, a microphone, and the model weights `models/bert4.pth`, which are not in git. Never report these as verified from this recipe.

## Python service

```sh
cd Backend/rag_services && pip install -r requirements.txt python-dotenv requests && python3 app.py
```

Unverified: it has not been run. It also reads `MONGO_URI` and `LANGCHAIN_API_KEY` at import.
