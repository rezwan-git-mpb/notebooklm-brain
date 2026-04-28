# NotebookLM Brain — Claude Code Plugin

Connect Claude Code to Google NotebookLM as a live research partner. Claude pushes sources in, pulls deep AI analysis back, and produces studio outputs (slides, infographics, reports) — all without leaving the terminal.

---

## How It Works

```
You ──► Claude Code ──► NotebookLM (sources + analysis)
                  ◄──────────────── analysis feeds back
                  ──► studio artifacts (slides/infographic/report)
```

Three modes, auto-detected:

| Mode | Trigger | What happens |
|------|---------|--------------|
| **Connect** | `/notebooklm-brain` | Pick or create a notebook |
| **Research** | Source appears in chat | Push → index → query → inject analysis |
| **Produce** | "create a report/slides/infographic" | Generate studio artifact → deliver link |

---

## Prerequisites

You need these before installing the plugin.

### 1. Python 3.8+

```bash
python3 --version
```

### 2. Install NotebookLM MCP

```bash
pip install nlm-mcp
```

Verify:

```bash
nlm --version
```

### 3. Authenticate with Google

```bash
nlm login
```

This opens a browser. Sign in with the Google account that has access to your NotebookLM notebooks. On success you'll see:

```
✓ Logged in as your@gmail.com
```

### 4. Add MCP server to Claude Code settings

Open `~/.claude/settings.json` and add the `notebooklm` entry under `mcpServers`:

```json
{
  "mcpServers": {
    "notebooklm": {
      "command": "nlm",
      "args": ["mcp"]
    }
  }
}
```

If `mcpServers` already exists, add `notebooklm` alongside existing entries.

Restart Claude Code after saving.

Verify MCP is connected — in a Claude Code session run:

```
! nlm status
```

Expected output: `✓ Connected to NotebookLM`

---

## Installation

### Install via Claude Code plugin system

```bash
claude plugin install rezwan/notebooklm-brain
```

### Manual install (alternative)

```bash
mkdir -p ~/.claude/skills/notebooklm-brain
curl -o ~/.claude/skills/notebooklm-brain/SKILL.md \
  https://raw.githubusercontent.com/rezwan/notebooklm-brain/main/skills/notebooklm-brain/SKILL.md
```

---

## Verification & Testing

### Step 1 — Confirm skill is discovered

Open a new Claude Code session. Type `/` and verify `notebooklm-brain` appears in the autocomplete list.

**Success criterion:** Skill appears with description "Connect Claude Code to a NotebookLM notebook..."

---

### Step 2 — Test Connect mode

In a Claude Code session, type:

```
/notebooklm-brain
```

**Expected behavior:**
1. Claude calls NotebookLM and lists your existing notebooks
2. Prompts you to pick one or type a name for a new notebook
3. After selection, confirms: "Connected to **[title]**. Open: https://notebooklm.google.com"

**Success criterion:** Notebook connected, confirmation message shown with notebook title.

**If it fails with auth error:** Run `! nlm login` and retry.

---

### Step 3 — Test Research mode (URL)

With a notebook connected, paste a YouTube URL:

```
https://www.youtube.com/watch?v=koTf7u0v41o
```

**Expected behavior:**
1. Claude announces "Pushing [URL] to NotebookLM for analysis..."
2. Waits for NotebookLM to index the video (may take 30–60 seconds)
3. Queries NotebookLM with a targeted question
4. Reports: **NotebookLM analysis of [URL]:** [analysis content]

**Success criterion:** Analysis attributed to NotebookLM appears in Claude's response.

---

### Step 4 — Test Research mode (local file)

With a notebook connected, say:

```
push this file to the notebook: /path/to/your/file.md
```

Replace `/path/to/your/file.md` with any `.md` or `.pdf` file on your machine.

**Expected behavior:**
1. Claude pushes the file to NotebookLM
2. Waits for indexing
3. Queries and injects analysis

**Success criterion:** Claude reports NotebookLM's analysis of the file content.

---

### Step 5 — Test Produce mode

With at least one source in the notebook, say:

```
create a report from the notebook
```

**Expected behavior:**
1. Claude asks for confirmation before creating
2. After you say yes: starts generating report
3. Polls every 30 seconds (generation takes 2–5 minutes)
4. Delivers: download URL + NotebookLM link

**Success criterion:** Download URL returned and report accessible.

---

### Step 6 — Test Google Drive source (optional)

Paste a Google Docs URL:

```
https://docs.google.com/document/d/<your-doc-id>/edit
```

**Expected behavior:** Claude extracts the document ID and pushes it as a Drive source.

**Success criterion:** Document indexed and analysis returned.

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| `notebooklm-brain` not in skill list | Restart Claude Code; verify `SKILL.md` at `~/.claude/skills/notebooklm-brain/SKILL.md` |
| Auth error on any MCP call | Run `! nlm login` in the terminal, then retry |
| `source_add` times out | Source may be too large or NotebookLM is slow — Claude will note this and continue; retry next turn |
| Studio generation takes >5 min | Check notebook directly at https://notebooklm.google.com |
| Drive document ID extraction fails | Paste the document ID directly (the string between `/d/` and `/edit` in the URL) |

---

## Source Types Supported

| Source | How to provide |
|--------|---------------|
| YouTube video | Paste URL in chat |
| Web article | Paste URL in chat |
| Local `.md` / `.pdf` / `.txt` | Say "push this file: /path/to/file" |
| Google Docs | Paste Google Docs URL |
| Google Slides | Paste Google Slides URL |
| Google Sheets | Paste Google Sheets URL |
| Raw text / notes | Paste text block and say "add this to the notebook" |

---

## Studio Outputs Supported

| Output | How to request |
|--------|---------------|
| Slide deck | "create slides from the notebook" |
| Infographic | "create an infographic from the notebook" |
| Report / Briefing doc | "create a report from the notebook" |

---

## License

MIT
