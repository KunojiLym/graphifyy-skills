# graphify-skills

Extends [graphify](https://github.com/Graphify-Labs/graphify) to index **Jupyter/Databricks notebooks** and **Lakeview dashboards** as first-class knowledge graph assets.

Stock Graphify v8 ([0.9.127](https://pypi.org/project/graphifyy/0.9.127/) as of 2026-12-05) still skips `.ipynb` (not in `CODE_EXTENSIONS` or `DOC_EXTENSIONS`) and has no Lakeview `.lvdash.json` SQL extractor. 0.9.127 (with 0.9.96–0.9.126) adds weakest-hop path confidence and parallel-edge `also_seen` provenance, centralises LLM rationale credential redaction, fixes case-distinct type/function node ids and JVM cross-file import resolution, incremental content-only `graphify update`, query depth/budget from `.graphifyrc`, broad call-resolution and cache/watch fixes, and skill runbook scan-root hardening via `.graphify_root`. These skills remain the working path: they split notebooks and dashboards into per-language sidecars so graphify can extract AST nodes, SQL references, and semantic concepts from pipeline logic and dashboard queries.

## Features

- **ipynb-graphify**: Converts `.ipynb` notebooks into per-language sidecars (`.ipynb.py`, `.ipynb.sql`, `.ipynb.md`, etc.)
- **databricks-graphify**: Orchestrates both notebook and Lakeview dashboard conversion
- **No external dependencies** — stdlib-only, works with any Python 3.8+
- **Smart cell routing** — `%sql` → SQL AST, `%md` → semantic extraction, code cells → tree-sitter AST
- **Graphify-native** — Sidecars work with existing graphify extractors; no fork needed

## Skills

### ipynb-graphify

Splits Jupyter/Databricks notebooks into per-language sidecar files, preserving AST information that graphify can extract:

| Cell Type | Sidecar | Extraction |
|-----------|---------|-----------|
| Unmarked code cell | Supported kernel-language sidecar; Python if metadata is absent | AST where supported; unknown languages retained as fenced text |
| Markdown / `%md` | `<stem>.ipynb.md` | Semantic concept extraction |
| `%sql` | `<stem>.ipynb.sql` | SQL AST (table references) |
| `%sh` / `%bash` | `<stem>.ipynb.sh` | Shell AST |
| `%scala` | `<stem>.ipynb.scala` | Scala AST |
| `%r` | `<stem>.ipynb.r` | R AST |

**Usage:**
```bash
/ipynb-graphify                    # convert notebooks in cwd, then graphify
/ipynb-graphify <path>             # convert + graphify a specific folder
/ipynb-graphify <path> --clean     # remove generated sidecars
/ipynb-graphify <path> --outdir <dir>  # mirror sidecars to alternate location
```

### databricks-graphify

Orchestrates both notebook and dashboard conversion:

| Asset | Converter | Output |
|-------|-----------|--------|
| Notebooks | `ipynb_split.py` | `*.ipynb.{py,md,sql,sh,scala,r}` |
| Lakeview dashboards | `lvdash_split.py` | `*.lvdash.sql`, `*.lvdash.md` |

**Usage:**
```bash
/databricks-graphify                    # convert all notebooks + dashboards, then graphify
/databricks-graphify <path>             # scoped to subfolder
/databricks-graphify <path> --clean     # remove all generated sidecars
/databricks-graphify <path> --outdir <dir>  # mirror sidecars to alternate root
```

## Installation

Clone as a **nested** skills tree so sibling paths match what `databricks-graphify` expects:

| Layout | Command |
|--------|---------|
| Global | `git clone https://github.com/KunojiLym/graphifyy-skills.git ~/.claude/skills/graphifyy-skills` |
| Project-local | `git clone … <repo>/.claude/skills/graphifyy-skills` |

`CLAUDE.md` and each `SKILL.md` resolve converters by probing the install paths above (optional `GRAPHIFYY_SKILLS_ROOT`; `$PSScriptRoot` / `BASH_SOURCE` only when non-empty). Set `$ScanTarget` / `SCAN_TARGET` explicitly for ad-hoc agent shells. Supported layouts:

```
graphifyy-skills/
  lib/safe_write.py
  ipynb-graphify/{SKILL.md,ipynb_split.py}
  databricks-graphify/{SKILL.md,lvdash_split.py}
```

Recommended graphifyy pin: **[0.9.127](https://pypi.org/project/graphifyy/0.9.127/)** (2026-12-05).

Then use in Claude Chat:
- `/ipynb-graphify` — for notebooks only
- `/databricks-graphify` — for full Databricks workspace coverage (notebooks + dashboards)

## Architecture

```
Input Files (.ipynb, .lvdash.json)
    ↓
Converters (ipynb_split.py, lvdash_split.py)
    ↓
Per-language Sidecars (*.ipynb.{py,sql,md}, *.lvdash.{sql,md})
    ↓
graphify Pipeline (detect → extract → build → cluster → label → consolidate)
    ↓
Knowledge Graph
    ├─ SQL nodes (table references from notebooks and dashboards)
    ├─ Code nodes (functions, classes, method calls)
    ├─ Semantic nodes (markdown concepts, data dependencies)
    └─ Dashboard metadata (datasets, pages, data sources)
```

## Examples

### Notebook Conversion

Before:
```
my_pipeline.ipynb (opaque to graphify)
```

After running `/ipynb-graphify`:
```
my_pipeline.ipynb.py      # code cells → AST nodes
my_pipeline.ipynb.sql     # %sql cells → SQL table refs
my_pipeline.ipynb.md      # %md + markdown cells → concepts
```

### Dashboard Conversion

Before:
```
daily_metrics.lvdash.json (generic JSON, no semantic meaning)
```

After running `/databricks-graphify`:
```
daily_metrics.lvdash.sql  # dataset queries → SQL AST (table refs)
daily_metrics.lvdash.md   # dashboard summary + "Consumes" table list
```

## How It Works

### ipynb_split.py

1. **Scan** for `.ipynb` files (respecting ignore dirs: `.git`, `.venv`, `__pycache__`, etc.)
2. **Parse** notebook JSON
3. **Route** each cell by magic/type:
   - Whole-cell magic (`%sql`) → matched bucket
   - No magic, code cell → Python (sanitize inline magics)
   - Markdown cell → Markdown
4. **Sanitize** Python cells (comment out `%time`, `!shell` to keep tree-sitter happy)
5. **Write** sidecars with cell index markers in headers
6. **Report** JSON summary

Sidecar writes use `lib/safe_write.py`: outputs stay under the scan root or `--outdir`, refuse path escape, replace dangling symlinks in-place, and atomically overwrite on legitimate reruns.

### lvdash_split.py

1. **Scan** for `.lvdash.json` files
2. **Parse** Lakeview dashboard JSON
3. **Extract** datasets and queries
4. **Regex-match** `FROM`/`JOIN` to collect table references
5. **Write** sidecars:
   - `.lvdash.sql` — dataset queries with `-- %% dataset` headers
   - `.lvdash.md` — dashboard title, "Consumes" table list, dataset summary
6. **Report** JSON summary (dashboards, unique tables, errors)

## Upstream Graphify

Native notebook support is proposed in [Graphify-Labs/graphify#1498](https://github.com/Graphify-Labs/graphify/pull/1498) (`KunojiLym feat/ipynb-notebook-support` → `v8`; open, not merged). Until it lands, stock Graphify still drops `.ipynb`.

That PR uses a different representation: one markdown sidecar classified as a document (semantic extraction, kernel-language fenced code, outputs stripped). It does not split cells into per-language AST sidecars and does not route Databricks `%sql`/`%md`/`%sh` magics. These skills provide per-language AST inputs and dashboard query extraction, while a single document preserves cross-language cell order. Choose the representation for the question; neither establishes complete runtime lineage. Use `/ipynb-graphify` or `/databricks-graphify`; do not open a new PR to `safishamsi/graphify`. Graphify itself lives at [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify).

## Interpretation and freshness

Unmarked code cells use supported `language_info.name` or `kernelspec.language`
metadata. Explicit recognised cell magics override it. Missing metadata retains
the Python default; an unknown declared language is fenced as text in Markdown.
The converter never executes notebook cells. Outputs are omitted, but source and
Markdown may still contain credentials or personal data.

Grouping preserves order within each language, not across languages. Original
cell numbers are markers, not a full source map or dependency graph. Dashboard
SQL matching is partial and can miss dynamic references or misread comments;
widget layout and complete runtime lineage are outside this representation.

Only nonempty language buckets are written. When a notebook loses a language,
its old sidecar can remain. Prefer a fresh dedicated `--outdir` for each scan;
verify representative known relationships before trusting results. Do not use
`--clean` in a directory containing hand-authored files with sidecar-like names.
AST refresh alone does not produce semantic documentation relationships.

## Limitations

- **Inline line magics** (e.g., `%time result = foo()`) in the middle of a cell are commented out but not extracted separately
- **Dynamic table names** in SQL (e.g., CTEs, subqueries) may not be detected by regex pattern
- **SQL comments** in dashboards could cause false matches (rare in practice)
- **Sidecars are generated files** — marked with "do not edit" headers; regenerate to refresh

## Dependencies

- **Python 3.8+** (no pip packages required)
- graphify (for the final pipeline)
- PowerShell (for skill invocation on Windows; Linux/Mac use equivalent shell)

## Development

```bash
python3 -m pip install pytest
python3 -m pytest -q
```

CI runs the same suite on pushes and pull requests (`.github/workflows/test.yml`).

## Contributing

PRs welcome! Focus areas:
- Improve SQL regex for complex queries (CTEs, dynamic tables)
- Add support for additional notebook magics or cell types
- Enhance sidecar metadata for better graphify extraction
- Regression tests for converter safety and edge cases

## License

Pair with [graphify](https://github.com/Graphify-Labs/graphify) — same license.

## See Also

- [graphify](https://github.com/Graphify-Labs/graphify) — knowledge graph extraction from any input
- [graphify changelog](https://github.com/Graphify-Labs/graphify/blob/v8/CHANGELOG.md) / [releases](https://github.com/Graphify-Labs/graphify/releases)
- [PR 1498 — native `.ipynb` markdown sidecars](https://github.com/Graphify-Labs/graphify/pull/1498)
- [Databricks Notebooks](https://docs.databricks.com/en/notebooks/index.html)
- [Lakeview Dashboards](https://docs.databricks.com/en/dashboards/index.html)
