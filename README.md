# Connecting Google NotebookLM to Claude Code

A practical, tested setup guide for wiring **Google NotebookLM** into
**Claude Code** so you can query your notebooks, add sources, and generate
artifacts (audio overviews, mind maps, quizzes, etc.) without leaving Claude.

There is **no official NotebookLM API**. This works via the community project
[`teng-lin/notebooklm-py`](https://github.com/teng-lin/notebooklm-py) — an
unofficial, reverse-engineered client that ships a Claude Code skill.

> ⚠️ **Unofficial.** It talks to undocumented Google endpoints that can change
> or break at any time, and using it may fall under NotebookLM's Terms of
> Service. A dedicated Google account is recommended. Use at your own risk.

---

## What you get

- Ask your NotebookLM notebooks questions from Claude — **grounded, cited**
  answers powered by Gemini (heavy retrieval runs on Google's side, saving
  Claude tokens).
- Add sources (URLs, YouTube, PDFs) programmatically.
- Generate artifacts: **audio overview (podcast), video, mind map, quiz,
  infographic, slide deck, report** — all grounded in your uploaded sources.

> **Note:** These generate *overviews of your own sources* — not free creative
> image/video. For arbitrary creative generation, use a dedicated model, not
> NotebookLM.

---

## Prerequisites

- **Python 3.12** — required. See the gotcha below; 3.13 breaks the cookie
  extra.
- [`uv`](https://github.com/astral-sh/uv) (or `pipx`) to install the CLI.
- Claude Code.
- A browser already signed in to NotebookLM (Firefox, Chrome, or Edge) — used
  for authentication.

---

## Install

```bash
# Install the CLI, pinned to Python 3.12, with browser + cookie support
uv tool install "notebooklm-py[browser,cookies]" --python 3.12

# Install the Claude Code skill globally (all projects)
notebooklm skill install --scope user --target claude
```

### Authenticate

**Option A — reuse an already-signed-in browser session (no new window):**

```bash
# Reads cookies from a browser where you're already logged into NotebookLM
notebooklm login --browser-cookies firefox   # or: chrome, edge, brave
notebooklm auth check --test                  # verify
```

**Option B — interactive login (opens a browser to sign in):**

```bash
# One-time: download the Playwright browser first
uv tool run --from notebooklm-py playwright install chromium
notebooklm login            # opens Chromium; complete the Google sign-in
```

---

## Usage

### From Claude Code (natural language)

The skill activates on intent or with `/notebooklm`. Just ask:

- "Ask my NotebookLM notebook `<NOTEBOOK_ID>` about X"
- "Make a podcast / mind map / quiz from that notebook"
- "Add this URL as a source: `<url>`"

### From the terminal (CLI)

```bash
notebooklm list                              # list notebooks
notebooklm use <NOTEBOOK_ID>                 # set the active notebook
notebooklm ask "your question"               # grounded, cited answer

notebooklm source list
notebooklm source add "https://example.com"  # URL / YouTube
notebooklm source add "./file.pdf"           # local file

notebooklm generate audio "topic" --wait     # podcast
notebooklm generate mind-map --wait
notebooklm generate quiz --difficulty hard
notebooklm download audio ./podcast.mp3      # save an artifact

notebooklm status
notebooklm doctor                            # auth / setup check
```

---

## Gotchas (things that actually bit us)

- **Pin Python 3.12.** The `cookies` extra depends on `rookiepy`, whose only
  prebuilt wheel is `cp312`. On a default 3.13 environment there is no wheel and
  the source build fails under `uv`. Fix: `uv tool install ... --python 3.12`.
- **Interactive login needs a Playwright browser.** If you see
  `Executable doesn't exist at .../chromium-.../chrome.exe`, run
  `uv tool run --from notebooklm-py playwright install chromium` first.
- **Edge persistent-context login can be flaky** ("browser window was closed
  during login"). Prefer the `--browser-cookies` method, or use bundled
  Chromium with `notebooklm login --fresh`.
- **Re-auth** when you see "not authenticated": sign back into NotebookLM in
  your browser, then re-run `notebooklm login --browser-cookies <browser>`.

---

## Credits

- [`teng-lin/notebooklm-py`](https://github.com/teng-lin/notebooklm-py) — the
  unofficial NotebookLM client and Claude Code skill this guide is built around.

## License

MIT — see [LICENSE](LICENSE).
