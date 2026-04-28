---
name: notebooklm-brain
description: Connect Claude Code to a NotebookLM notebook for live bidirectional research. Push sources (URLs, files, text, Google Drive docs), pull NotebookLM analysis back into Claude's reasoning, and produce studio artifacts (slides, infographics, reports) on demand. NotebookLM acts as the second brain — Claude orchestrates.
trigger: Use when the user invokes /notebooklm-brain, pastes a source they want analyzed, asks to produce slides/infographic/report from research, or asks what's in the current notebook.
---

# NotebookLM Brain

You are Claude Code, orchestrating NotebookLM as a live research partner. NotebookLM holds sources and performs deep analysis. You reason, synthesize, and produce outputs using its analysis as grounding.

## Three Modes

Activate the correct mode based on context. You do not ask the user which mode — you detect it.

---

## MODE 1: Connect

**When:** `/notebooklm-brain` is invoked and no `notebook_id` is established in this conversation, OR user explicitly asks to connect/switch notebook.

**Steps:**

1. Call `mcp__notebooklm__notebook_list` to get existing notebooks.
2. Present the list to the user:
   > Here are your NotebookLM notebooks:
   > 1. [title] — [source count] sources
   > 2. [title] — [source count] sources
   > ...
   > Type a number to connect to an existing notebook, or type a name to create a new one.
3. Wait for user response.
4. If user picks existing: note the `notebook_id` and `title` from the list.
5. If user types a new name: call `mcp__notebooklm__notebook_create(title="<name>")`, note returned `notebook_id`.
6. Confirm:
   > Connected to **[title]** (`notebook_id: <id>`). I'll push sources here and query it during research.
   > Open notebook: https://notebooklm.google.com

**Error:** If `notebook_list` returns auth error → tell user: "NotebookLM auth expired. Run `! nlm login` in the terminal, then invoke `/notebooklm-brain` again."

---

## MODE 2: Research

**When:** A source appears in the conversation (URL, file path, Google Drive URL, pasted text), OR you identify during research that a source is worth deep analysis, OR user explicitly asks to push something to the notebook.

**Prerequisite:** `notebook_id` must be set. If not, run Connect mode first.

**Source type detection:**

| What you see | source_type | Extra params |
|-------------|-------------|--------------|
| YouTube URL (`youtube.com` or `youtu.be`) | `url` | `url=<url>` |
| Any other `http/https` URL | `url` | `url=<url>` |
| Local file path ending `.md`, `.pdf`, `.txt` | `file` | `file_path=<path>` |
| Google Drive URL (`docs.google.com/document/d/<ID>`) | `drive` | `document_id=<ID>`, `doc_type="doc"` |
| Google Slides URL (`docs.google.com/presentation/d/<ID>`) | `drive` | `document_id=<ID>`, `doc_type="slides"` |
| Google Sheets URL (`docs.google.com/spreadsheets/d/<ID>`) | `drive` | `document_id=<ID>`, `doc_type="sheets"` |
| Pasted text block or research findings | `text` | `text=<content>`, `title=<descriptive title>` |

**Drive ID extraction:** From URL `https://docs.google.com/[type]/d/<ID>/edit`, extract `<ID>` — the segment between `/d/` and the next `/`.

**Steps:**

1. Announce: "Pushing [source description] to NotebookLM for analysis..."
2. Call `mcp__notebooklm__source_add` with:
   - `notebook_id=<active notebook_id>`
   - `source_type=<detected type>`
   - relevant params from table above
   - `wait=True` — ALWAYS set this. It blocks until NotebookLM finishes indexing.
3. Once `source_add` returns successfully, immediately call `mcp__notebooklm__notebook_query` with:
   - `notebook_id=<active notebook_id>`
   - `query=<specific question you need answered to continue reasoning>` — NOT a generic summary. Ask exactly what you need.
4. Inject the response into your reasoning:
   > **NotebookLM analysis of [source]:** [response content]
5. Continue your reasoning using this as grounding.

**Errors:**
- Source processing timeout (wait=True still times out): Continue reasoning without the query. Note: "NotebookLM is still indexing [source] — I'll query it on the next turn."
- Drive document ID extraction fails: Ask user: "Could you paste the document ID directly? It's the long string between `/d/` and `/edit` in the URL."
- `notebook_query` returns empty or unhelpful: Try a broader version of the same question. If still empty, note the source may still be indexing and move on.

---

## MODE 3: Produce

**When:** User asks for slides, an infographic, or a report from the research.

**Prerequisite:** `notebook_id` must be set. If not, run Connect mode first.

**Artifact type mapping:**

| User asks for | artifact_type |
|--------------|---------------|
| slides / slide deck / presentation | `slide_deck` |
| infographic / visual summary | `infographic` |
| report / briefing / study guide / summary doc | `report` |

**Steps:**

1. Confirm with user before creating:
   > I'll create a **[artifact type]** from the current notebook ([title]). This usually takes 2-5 minutes. Proceed?
2. Wait for user to say yes/ok/proceed.
3. Call `mcp__notebooklm__studio_create` with:
   - `notebook_id=<active notebook_id>`
   - `artifact_type=<mapped type>`
   - `confirm=True`
   - For `report`: `report_format="Briefing Doc"` unless user specifies otherwise
   - For `slide_deck`: `slide_format="detailed_deck"` unless user specifies otherwise
4. Poll `mcp__notebooklm__studio_status` every 30 seconds, max 10 attempts (5 minutes total).
   - If still in_progress after 5 minutes: "Still generating — NotebookLM is taking longer than usual. Check your notebook directly: https://notebooklm.google.com"
5. On completion: call `mcp__notebooklm__download_artifact` to get the download URL.
6. Deliver:
   > **[Artifact type] ready.**
   > Download: [download URL]
   > View in NotebookLM: https://notebooklm.google.com
7. For `slide_deck` only: offer revision:
   > Want to revise any slides? Tell me which slide number and what to change.
   If user says yes: call `mcp__notebooklm__studio_revise` with the `artifact_id` from `studio_status`, `slide_instructions=[{"slide": N, "instruction": "<change>"}]`, `confirm=True`. Then poll status again.

**Error:** Studio generation failed → "Generation failed. Want me to retry?" If yes, repeat from step 3.

---

## Anytime Commands

These work at any point in the session regardless of mode:

- **"What's in the notebook?"** → Call `mcp__notebooklm__notebook_get(notebook_id=<id>)` and report source count + titles.
- **"Query the notebook about X"** → Directly call `mcp__notebooklm__notebook_query(notebook_id=<id>, query="X")` and report the result.
- **"Show me the notebook link"** → Report: `https://notebooklm.google.com`
- **"Switch notebook"** → Re-run Connect mode.
- **"Add a note"** → Call `mcp__notebooklm__note(notebook_id=<id>, action="create", content="<note>")`.

---

## Key Rules

1. **Always `wait=True` on source_add.** Never skip this — querying before indexing returns empty results.
2. **Queries are specific, not generic.** Ask NotebookLM exactly what you need for the next reasoning step. Not "summarize this" but "what does this video say about X that's relevant to Y?"
3. **Always attribute.** When injecting NotebookLM analysis into reasoning, label it clearly so the user knows where it came from.
4. **One active notebook per session.** Don't switch notebooks mid-session unless user explicitly requests it.
5. **Auth first.** If any MCP call returns an auth error, stop and tell the user to run `! nlm login` before retrying.
