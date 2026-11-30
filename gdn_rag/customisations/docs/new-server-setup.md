# GDN RAG — Set up on a new server

Follow these steps in order. Replace `YOUR_SITE` with your site name (for example `gdn-io.localhost`).

The chat is shown **only in the LMS** (`/lms/...`). It is not shown in Desk (`/app`).

---

## 1. What you need

- Frappe v15 bench with the **LMS** app installed on the site
- MariaDB **10.11** or newer
- Redis
- A running **worker** and **scheduler** (production: supervisor; dev: `bench start`)
- A **Gemini API key** (get one at https://aistudio.google.com/apikey)

---

## 2. Get the app and install it

```bash
cd ~/frappe-bench
bench get-app gdn_rag <GIT_URL_OF_GDN_RAG>      # or copy the folder to apps/gdn_rag
bench --site YOUR_SITE install-app gdn_rag
bench --site YOUR_SITE migrate
bench build --app gdn_rag                        # copies the JS/CSS to sites/assets
```

Check it:

```bash
bench --site YOUR_SITE gdn-rag status
```

Look for `Stop-word probe : ok`. If it says `failed`, run:

```bash
bench --site YOUR_SITE gdn-rag rebuild-index
```

---

## 3. Add the Gemini API key

**Step 1.** Put the key in the site config (it stays secret, it is never sent to the browser):

```bash
bench --site YOUR_SITE set-config gdn_rag_gemini_key "PASTE_YOUR_GEMINI_KEY"
```

**Step 2.** Create the models file for this site:

```bash
mkdir -p sites/YOUR_SITE/gdn_rag
nano sites/YOUR_SITE/gdn_rag/providers.json
```

Paste this (Gemini only):

```json
{
  "chat": [
    {
      "name": "gemini",
      "enabled": true,
      "priority": 10,
      "adapter": "openai_compatible",
      "base_url": "https://generativelanguage.googleapis.com/v1beta/openai",
      "model": "gemini-2.5-flash",
      "api_key": "site_config:gdn_rag_gemini_key",
      "timeout": { "connect": 5, "read": 60 },
      "max_tokens": 800,
      "temperature": 0.2
    }
  ]
}
```

Never write the real key in `providers.json`. `site_config:gdn_rag_gemini_key` means
"read the key from site_config.json".

If you also have a local model server, copy the full example instead and edit it:
`cp apps/gdn_rag/gdn_rag/rag_config/providers.example.json sites/YOUR_SITE/gdn_rag/providers.json`
(the model with the smallest `priority` is tried first).

**Step 3.** Test it:

```bash
bench --site YOUR_SITE gdn-rag test-providers
```

You must see `OK` for `gemini`. `FAIL` usually means a wrong key, or the server cannot reach
`generativelanguage.googleapis.com` (check the firewall / proxy).

---

## 4. Build the knowledge index

The index has two sources (see `rag_config/sources.json`):

| Source | What it reads |
|---|---|
| `lms` | All LMS courses, chapters and lessons. |
| `files` | Every `.md` / `.txt` file in `apps/gdn_rag/gdn_rag/knowledge/`. |

**Step 1 (optional).** Add or change knowledge files. Put `.md` or `.txt` files in
`apps/gdn_rag/gdn_rag/knowledge/`. Use `#` headings: each heading becomes a searchable part.
All files are visible to every logged-in user, so do not put private data there.

To keep the files outside the app, set a folder per site in
`sites/YOUR_SITE/gdn_rag/sources.json`:

```json
{ "sources": [ { "key": "files", "enabled": true, "index_mode": "manual", "folder": "/home/frappe/knowledge" } ] }
```

**Step 2.** Build the index (everything):

```bash
bench --site YOUR_SITE gdn-rag reindex
```

Or only one part:

```bash
bench --site YOUR_SITE gdn-rag reindex --source lms
bench --site YOUR_SITE gdn-rag reindex --source files
```

**When to reindex again**

- LMS content: **automatic.** Saving a course/lesson updates the index, and the scheduler checks
  every 15 minutes. (The scheduler must be on: `bench --site YOUR_SITE enable-scheduler`.)
- Knowledge files: **by hand.** After you add/change/delete a file, run
  `bench --site YOUR_SITE gdn-rag reindex --source files`.

**Step 3.** Check the search without calling Gemini:

```bash
bench --site YOUR_SITE gdn-rag ask "what are the grantee obligations" --dry-run
```

Then a real answer:

```bash
bench --site YOUR_SITE gdn-rag ask "what are the grantee obligations" --user someone@example.com
```

---

## 5. Restart and try it

```bash
bench restart          # production (supervisor)
# or: bench start      # development
```

Log in, open any `/lms` page, and press **Ctrl + Alt + I** or click the round button at the bottom right.

---

## 6. Optional settings

In `sites/YOUR_SITE/site_config.json` (`bench --site YOUR_SITE set-config ...` or edit the file):

```json
{
  "gdn_rag": {
    "allowed_roles": ["LMS Student", "Course Creator"],
    "chat": { "hourly_limit_per_user": 30 }
  }
}
```

All settings: `configuration.md`.

---

## 7. Problems

| Problem | Fix |
|---|---|
| No chat button in `/lms` | Log in (guests never see it). Run `gdn-rag status`, check "Sources" shows `lms`. Check `enabled`, `surfaces.lms`, `allowed_roles`. |
| Chat says it cannot find anything | Run `gdn-rag reindex`, then try `gdn-rag ask "..." --dry-run`. |
| Answer never comes | The worker is not running. Start it (`bench start` / `sudo supervisorctl status`). |
| `test-providers` says FAIL | Check the key: `bench --site YOUR_SITE show-config`. Check the server can reach Google. |
| Old chat window after an update | `bench --site YOUR_SITE clear-cache` and restart. |
