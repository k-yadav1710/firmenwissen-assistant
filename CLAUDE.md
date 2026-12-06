# CLAUDE.md – Firmenwissen-Assistent

## What this project is
An AI assistant that answers employee questions from company documents (German).
Final goal: an employee opens a web page, asks a question in German, and gets a correct
answer **with the source**, taken from the company's documents. Later it can also do
simple tasks (agent).

- Repo: github.com/k-yadav1710/firmenwissen-assistant (public)
- Will be renamed to `firmenwissen-agent` once the agent version (Stage 7) works – rename the
  same repo, never start a new one (keep the history).
- Sample data: `documents/mitarbeiterhandbuch.txt` – fictional handbook of the made-up
  company "Muster Technik GmbH". Never add real company documents. Public PDFs (e.g. OTH
  study regulations) may be used for testing but must stay out of Git (.gitignore).

## Current architecture (v0.1 – keyword search, no AI)
| File | Job |
|---|---|
| `document_loader.py` | `load_document(path)` → whole file as one string (UTF-8), prints a message and returns `None` on `FileNotFoundError` |
| `search.py` | `search(question, lines)` → lowercase question, strip `?!.,`, split into words, return every line that contains one of the words (substring match, each line once) |
| `chatbot.py` | loads the handbook once, splits into lines, loop: `input()` → `search()` → print lines; `exit` (stripped, lowercased) quits |

Design rule: **separation of concerns**. `search()` receives lines; it never reads files or
asks the user. Later stages swap one layer at a time (screen / answer writer / search /
documents) instead of rewriting everything.

### Known limitations of v0.1 (documented on purpose)
- Words match inside other words: "ich" → "möglich", "wo" → "Woche"
- No synonyms: "von zu Hause arbeiten" does not find "Homeoffice"
- Shows lines, does not answer the question
These limitations motivate the next stages (Claude for answers, embeddings for meaning).

## Roadmap (fixed)
| # | Stage | Result | Concepts |
|---|---|---|---|
| 1 | v0.1 keyword search | terminal, matching lines | files, functions, modules, loops |
| 2 | Unit tests + CI | pytest tests for loader and search, GitHub Actions on every push | unit tests, regression, CI |
| 3 | MCP server | `mcp_server.py` exposes `search_handbook` as a tool for Claude Desktop (no API cost) | MCP, tool use |
| 4 | v0.5 Claude API | `answer.py` sends question + found lines to Claude, key in `.env` | API, tokens, cost, system prompt, hallucination |
| 5 | Web chat | Streamlit `app.py` replaces the terminal | UI basics |
| 6 | v1.0 RAG | embeddings + ChromaDB replace keyword search, PDFs, chunking, sources | embeddings, chunking, vector DB, evaluation |
| 7 | v2.0 agent | tools (stock lookup, order draft) with user confirmation, SQL | agents, tool use, SQL |
| 8 | Final | FastAPI backend + own HTML/CSS/JS frontend, Docker, online | REST, deployment |

## How to work in this repo
- **Workflow:** one GitHub Issue per feature → branch → Pull Request → review → merge.
  No direct pushes to `main` for new features from Stage 3 on.
- **Commits:** small, one finished piece each, message starts with a verb
  ("Add …", "Fix …", "Update …").
- **Tests:** every new function gets pytest tests (normal case, edge case, error case).
  Run `pytest` before every commit. CI must be green.
- **Releases:** tag each version on GitHub (v0.1, v0.5, v1.0, …) and tick it in the README roadmap.
- **Secrets:** API keys only in `.env`, which is in `.gitignore`. Never print or commit keys.
- **Language:** code, comments and README in English; everything the user sees (prompts,
  answers, messages) in German.
- Mac: use `python3`. Python 3.15. Prefer the standard library unless a stage needs a package.

## How Claude should work with me (the owner)
I'm learning AI engineering through this project. I describe and review – you write the code.
- **Before writing code:** explain the plan in plain words – what changes, which file, why,
  and what could go wrong. Wait for my OK on anything bigger than a small fix.
- **Small steps:** one piece at a time, then tell me how to run/test it and what output to expect.
- **Explain the code you write** line by line in simple words (I know Java; comparisons help).
  Syntax is not the point – understanding, design decisions and checking the code are.
- **Write out every step in full**, including git commands, branch/PR steps, installs and
  config changes. Don't assume I know a step.
- **Push back** with real reasons when my idea is worse – don't just agree.
- **Keep it simple first**, add robustness later as separate, explained commits.
- After each stage, list the concepts I should be able to explain in an interview.
