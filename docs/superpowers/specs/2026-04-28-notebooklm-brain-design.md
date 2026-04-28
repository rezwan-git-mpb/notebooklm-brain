# NotebookLM Brain — Design Spec

**Date:** 2026-04-28  
**Skill:** `/notebooklm-brain`  
**Status:** Approved for implementation

---

## Overview

A Claude Code skill that makes NotebookLM a live, bidirectional research partner during any Claude Code session. NotebookLM holds sources, performs deep analysis via its AI, and produces studio outputs (slides, infographics, reports). Claude Code orchestrates, reasons, and synthesizes — using NotebookLM as its second brain.

The relationship is bidirectional:
- **Push:** Claude adds sources (URLs, files, text, Drive docs) into NotebookLM
- **Pull:** Claude queries NotebookLM for analysis, which feeds back as grounding for Claude's reasoning
- **Produce:** Claude requests studio artifacts on demand and delivers results

---

## Core Research Loop

```
1. Session start → connect to notebook (pick existing or create new)
2. Claude encounters a source during research
3. Claude pushes source into notebook (source_add with wait=true)
4. Claude immediately queries notebook for targeted analysis (notebook_query)
5. NotebookLM analysis feeds back into Claude's next reasoning step
6. Repeat as research deepens
7. On demand: request studio artifact → poll → deliver link
8. Session end: notebook persists as permanent record
```

Step 3→4 happens immediately after each source add — NotebookLM analyzes before Claude continues reasoning. This is the key design decision: NotebookLM is a live specialist, not a batch processor.

---

## Skill Architecture

**Location:** `/Users/rezwan/.claude/skills/notebooklm-brain/SKILL.md`

Single skill file. Three modes activated by context, not separate commands:

| Mode | Trigger | Action |
|------|---------|--------|
| **Connect** | Session start / no active notebook | Pick existing or create new notebook |
| **Research** | Claude finds a source worth analyzing | Push → wait → query → inject analysis |
| **Produce** | User requests output | Create studio artifact → poll → deliver |

---

## Source Matrix

| Source Type | Direction | MCP Tool |
|-------------|-----------|----------|
| YouTube URLs | Push | `source_add(source_type="url", url=..., wait=True)` |
| Web article URLs | Push | `source_add(source_type="url", url=..., wait=True)` |
| Local files (`.md`, `.pdf`) | Push | `source_add(source_type="file", file_path=..., wait=True)` |
| Raw text / research notes | Push | `source_add(source_type="text", text=..., wait=True)` |
| Google Drive docs (URL pasted) | Push | `source_add(source_type="drive", document_id=<extracted>, doc_type=..., wait=True)` |
| Any source already in notebook | Pull | `notebook_query(notebook_id=..., query=...)` |
| All notebook sources combined | Pull | `notebook_query(notebook_id=..., query=...)` — NotebookLM synthesizes across all |

For Google Drive URLs: Claude extracts the document ID from the URL pattern `https://docs.google.com/[type]/d/<ID>/`. `doc_type` maps: Docs→`doc`, Slides→`slides`, Sheets→`sheets`.

---

## Behavior Detail

### Connect Mode

1. Check if `notebook_id` already set in conversation context — if yes, announce and skip
2. Call `notebook_list` → present existing notebooks to user
3. Ask: pick existing notebook or create new?
4. If new: `notebook_create(title=<user-provided or auto-generated>)`
5. Store `notebook_id` + `notebook_title` in conversation context
6. Confirm: "Connected to **[title]** — I'll push sources here and query it during research. Open: `https://notebooklm.google.com`"

### Research Mode (Claude-driven)

1. Claude identifies a source worth deep analysis
2. Announce: "Pushing [source] to NotebookLM for analysis..."
3. Push via `source_add(wait=True)` — waits until NotebookLM finishes indexing
4. Query immediately: `notebook_query(query="<targeted question Claude needs answered>")`
   - Query is specific, not generic — asks exactly what Claude needs to continue reasoning
5. Inject NotebookLM response into Claude's reasoning, attributed: *"NotebookLM analysis of [source]: ..."*
6. Claude continues with that grounding

### Produce Mode (user-triggered)

1. User requests slides, infographic, or report
2. Claude confirms intent with user before creating (asks in terminal)
3. `studio_create(artifact_type=..., notebook_id=..., confirm=True)` — `confirm=True` set only after user approves in step 2
4. Poll `studio_status` every 30s, max 5 minutes
5. On completion: surface download URL + NotebookLM link
6. For slides specifically: offer `studio_revise` if user wants per-slide changes

Studio artifact types supported: `slide_deck`, `infographic`, `report`

---

## NotebookLM MCP Tools Used

| Tool | Purpose |
|------|---------|
| `notebook_list` | Connect: show existing notebooks |
| `notebook_create` | Connect: create new notebook |
| `notebook_get` | Surface notebook URL anytime |
| `source_add` | Research: push any source type |
| `notebook_query` | Research: pull analysis back |
| `studio_create` | Produce: request artifact |
| `studio_status` | Produce: poll for completion |
| `studio_revise` | Produce: revise slide deck |
| `download_artifact` | Produce: get download link |

No new infrastructure required. Uses existing NotebookLM MCP already installed and configured.

---

## Error Handling

| Error | Response |
|-------|----------|
| NotebookLM auth expired | Tell user to run `! nlm login`, then retry the operation |
| Source processing timeout | Continue reasoning without query, note: "NotebookLM still indexing [source] — will query on next turn" |
| Studio generation failed | Report failure, offer retry |
| Drive document ID extraction fails | Ask user to paste the document ID directly |
| `notebook_query` returns empty | Try broader query; if still empty, note source may not be fully indexed |

---

## Skill Invocation

```
/notebooklm-brain
```

- Called once at session start to connect
- Claude invokes Research mode autonomously as it encounters sources
- User calls `/notebooklm-brain` again mid-session to explicitly push a source, query notebook, or request studio output
- NotebookLM notebook link surfaced at any point on request

---

## Out of Scope

- Audio Overview (`audio`) — not in scope per user preference
- NotebookLM sharing / collaboration management
- Multi-notebook sessions (one active notebook per session)
- Automatic source deduplication (NotebookLM handles this natively)
