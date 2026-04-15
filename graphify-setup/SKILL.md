---
name: graphify-setup
description: Install, configure, and learn to use graphify — the tool that turns any folder of files (code, docs, papers, images, video, audio) into a queryable knowledge graph. Use this skill whenever the user asks about installing graphify, setting up graphify, how to use graphify, what graphify can do, configuring graphify for their AI assistant (Claude Code, Codex, OpenCode, Cursor, Gemini CLI, Aider, Copilot, Trae, Kiro, etc.), or when they say things like "help me set up graphify", "how do I install graphify", "graphify isn't working", "how to use knowledge graph", "graph setup", "code graph", or mention graphify in the context of getting started. Also trigger when the user wants to understand graphify's features, supported languages, export formats, MCP server setup, or troubleshooting graphify issues.
---

# /graphify-setup

Install graphify, configure it for your AI coding assistant, and learn how to use every feature.

---

## What graphify Does

graphify turns any folder of files (code, docs, papers, images, video, audio) into a **queryable knowledge graph** with community detection, an honest audit trail, and multiple output formats.

Three things it does that your AI assistant alone cannot:
1. **Persistent graph** — relationships survive across sessions in `graphify-out/graph.json`
2. **Honest audit trail** — every edge tagged EXTRACTED, INFERRED, or AMBIGUOUS
3. **Cross-document surprise** — community detection finds connections you'd never think to ask about

---

## Step 1 — Install graphify

### 1.1 Install the Python package

```bash
pip install graphifyy
```

PyPI package name is `graphifyy` (double-y). The command is `graphify`.

Verify:

```bash
graphify --version
```

### 1.2 Optional dependencies

Install only what you need:

```bash
pip install "graphifyy[mcp]"          # MCP server for agent queries
pip install "graphifyy[neo4j]"        # Neo4j export
pip install "graphifyy[pdf]"          # PDF text extraction
pip install "graphifyy[watch]"        # File watcher (--watch)
pip install "graphifyy[svg]"          # SVG export
pip install "graphifyy[leiden]"       # Better clustering (Leiden algorithm)
pip install "graphifyy[office]"       # Word/Excel conversion
pip install "graphifyy[video]"        # Video/audio transcription
pip install "graphifyy[all]"          # Everything above
```

### 1.3 Install the skill for your AI assistant

```bash
# Claude Code (default)
graphify install

# Other platforms
graphify install --platform codex       # Codex
graphify install --platform opencode    # OpenCode
graphify install --platform cursor      # Cursor
graphify install --platform gemini      # Gemini CLI
graphify install --platform aider       # Aider
graphify install --platform copilot     # GitHub Copilot CLI
graphify install --platform claw        # OpenClaw
graphify install --platform droid       # Factory Droid
graphify install --platform trae        # Trae
graphify install --platform hermes      # Hermes
graphify install --platform kiro        # Kiro
graphify install --platform antigravity # Google Antigravity
```

This copies the skill file to the right location and registers it so your AI assistant knows how to run graphify.

On Windows (Claude Code only):

```powershell
graphify install --platform windows
```

After install, open your AI assistant and type `/graphify .` to build your first graph.

---

## Step 2 — Quick Start

### Build a graph

```
/graphify .
```

Or specify a path:

```
/graphify /path/to/your/project
```

This runs the full pipeline: detect files → extract entities → build graph → cluster → analyze → export.

### Query the graph

```
/graphify query "How does authentication work?"
```

### Find the shortest path between two concepts

```
/graphify path "AuthModule" "Database"
```

### Explain a concept

```
/graphify explain "SwinTransformer"
```

---

## Step 3 — Usage Reference

### Full Pipeline

```
/graphify <path>                          # full pipeline
/graphify <path> --mode deep              # richer INFERRED edges
/graphify <path> --directed               # directed graph (source→target)
/graphify <path> --update                 # incremental — only changed files
/graphify <path> --cluster-only           # re-run clustering only
/graphify <path> --no-viz                 # skip HTML visualization
```

### Query Modes

```
/graphify query "question"                # BFS — broad context
/graphify query "question" --dfs          # DFS — trace a specific chain
/graphify query "question" --budget 1500  # cap output at N tokens
```

| Mode | Best for |
|------|----------|
| BFS (default) | "What is X connected to?" — nearest neighbors first |
| DFS | "How does X reach Y?" — trace a specific dependency path |

### URL Ingestion

```
/graphify add https://arxiv.org/abs/2401.12345
/graphify add https://twitter.com/user/status/123  --author "Name"
/graphify add https://example.com/article          --contributor "Name"
```

Supported URL types (auto-detected):
- Twitter/X → tweet text + author as `.md`
- arXiv → abstract + metadata as `.md`
- PDF → downloaded as `.pdf`
- Images → downloaded, vision extraction on next build
- YouTube/video → audio via yt-dlp, transcribed (requires `[video]` extra)
- Any webpage → converted to markdown

### Export Options

```
/graphify <path> --svg                    # graph.svg (embeds in Notion, GitHub)
/graphify <path> --graphml                # graph.graphml (Gephi, yEd)
/graphify <path> --neo4j                  # Cypher file for Neo4j
/graphify <path> --neo4j-push bolt://...  # push directly to Neo4j
/graphify <path> --obsidian               # Obsidian vault export
/graphify <path> --obsidian-dir ~/vault   # custom Obsidian output path
/graphify <path> --wiki                   # Wikipedia-style markdown articles
/graphify <path> --mcp                    # start MCP stdio server
```

### File Watching

```bash
python3 -m graphify.watch <path> --debounce 3
```

- Code files changed → auto-rebuild (AST only, no LLM)
- Docs/images changed → prints notification to run `--update`

Press Ctrl+C to stop.

### Git Hooks

```bash
graphify hook install     # post-commit auto-rebuild
graphify hook uninstall   # remove hook
graphify hook status      # check if installed
```

### Native CLAUDE.md Integration

```bash
graphify claude install    # add always-on section to CLAUDE.md
graphify claude uninstall  # remove the section
```

---

## Step 4 — Output Files

All outputs go to `graphify-out/`:

| File | Description |
|------|-------------|
| `graph.html` | Interactive visualization — open in any browser |
| `graph.json` | Queryable graph data (survives across sessions) |
| `GRAPH_REPORT.md` | Human-readable audit: god nodes, communities, surprises |
| `graph.svg` | SVG export (only with `--svg`) |
| `graph.graphml` | GraphML export (only with `--graphml`) |
| `cypher.txt` | Neo4j Cypher statements (only with `--neo4j`) |
| `obsidian/` | Obsidian vault (only with `--obsidian`) |
| `wiki/` | Wiki articles (only with `--wiki`) |
| `cache/` | SHA256 extraction cache |
| `transcripts/` | Cached Whisper transcripts |
| `cost.json` | Cumulative token cost tracker |

---

## Step 5 — Configuration

### .graphifyignore

Same syntax as `.gitignore`. Place at repo root. Patterns apply even when running on a subfolder:

```
node_modules/
*.min.js
.env
secrets/
dist/
build/
__pycache__/
```

### Environment Variables

| Variable | Description |
|----------|-------------|
| `GRAPHIFY_WHISPER_MODEL` | Override default Whisper model (`base`) |
| `GRAPHIFY_WHISPER_PROMPT` | Override Whisper domain prompt |

### CLI Flags Summary

| Flag | Description |
|------|-------------|
| `--mode deep` | Aggressive INFERRED edge extraction |
| `--update` | Incremental update (only changed files) |
| `--directed` | Build directed graph |
| `--cluster-only` | Re-run clustering only |
| `--no-viz` | Skip HTML visualization |
| `--watch` | Auto-rebuild on file changes |
| `--wiki` | Generate wiki articles |
| `--obsidian` | Generate Obsidian vault |
| `--obsidian-dir <path>` | Custom Obsidian output path |
| `--svg` | Export SVG |
| `--graphml` | Export GraphML |
| `--neo4j` | Generate Cypher file |
| `--neo4j-push <uri>` | Push to Neo4j directly |
| `--mcp` | Start MCP stdio server |
| `--whisper-model <name>` | Whisper model size |
| `--dfs` | DFS traversal for queries |
| `--budget N` | Token budget for query output |
| `--graph <path>` | Custom graph.json location |

---

## Step 6 — Supported Languages (25)

graphify uses tree-sitter for AST extraction of these languages:

Python, JavaScript, TypeScript, Go, Rust, Java, C, C++, Ruby, C#, Kotlin, Scala, PHP, Swift, Lua, Zig, PowerShell, Elixir, Objective-C, Julia, Verilog/SystemVerilog, Vue, Svelte, Dart

Each language extracts: classes, functions, methods, imports, cross-file calls, docstrings, and rationale comments.

---

## Step 7 — MCP Server

Start an MCP server for live graph queries from any MCP-compatible client:

```bash
graphify --mcp
# or manually:
python3 -m graphify.serve graphify-out/graph.json
```

Exposed tools: `query_graph`, `get_node`, `get_neighbors`, `get_community`, `god_nodes`, `graph_stats`, `shortest_path`.

Claude Desktop configuration (`claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "graphify": {
      "command": "python3",
      "args": ["-m", "graphify.serve", "/absolute/path/to/graphify-out/graph.json"]
    }
  }
}
```

---

## Troubleshooting

### "No supported files found"
- Check the path is correct and contains files graphify can process
- Check `.graphifyignore` isn't excluding everything
- graphify skips binary files, `.env`, `.pem`, `.key` and other sensitive files

### "Graph is empty — extraction produced no nodes"
- All files may have been skipped or are in unsupported formats
- Check that code files have supported extensions (.py, .ts, .go, etc.)
- For doc/paper/image files, ensure semantic extraction ran (the AI subagents)

### "pip install graphifyy" fails
- Requires Python 3.10+
- On some systems: `pip install graphifyy --break-system-packages`
- Or use a virtual environment: `python3 -m venv .venv && source .venv/bin/activate`

### HTML visualization too slow
- Graphs with >5,000 nodes may lag in browser — use Obsidian vault instead (`--obsidian`)
- Use `--no-viz` to skip HTML and rely on `graph.json` + queries

### Incremental update not finding changes
- `--update` relies on the SHA256 cache in `graphify-out/cache/`
- If the cache is corrupted, delete it: `rm -rf graphify-out/cache/` then rebuild

### Semantic extraction missing or slow
- Subagents must use `subagent_type="general-purpose"` — `Explore` type is read-only
- On first run with many docs/papers/images, expect 45-90 seconds per batch
- Cached files are skipped on subsequent runs

### Whisper transcription fails
- Install the video extra: `pip install "graphifyy[video]"`
- Requires `faster-whisper` and `yt-dlp`
- Default model is `base` — use `--whisper-model medium` for better accuracy

### Windows issues
- Use `graphify install --platform windows` for Windows-compatible paths
- Ensure Python is in PATH
- Use `python` instead of `python3` if that's your setup

---

## Uninstall

```bash
pip uninstall graphifyy
```

To remove the skill from Claude Code:

```bash
graphify claude uninstall
```

To remove git hooks:

```bash
graphify hook uninstall
```
