# Python guidelines

Portable Python development guidelines shared across repositories.
Repositories load this file through the `instructions` array in their
`.opencode/opencode.jsonc`; do not copy these rules into a repository AGENTS.md.

## Python projects

### Python command naming

- Scripts use **kebab-case**
- Scripts use **verb-noun** naming, e.g `get-pdf`
- The verb MUST be a valid verb from the PowerShell `Get-Verb` list, e.g. `Get-Verb "split"` returns output.
- The noun SHOULD be a short simple high-level object
- Sub-commands in the CLI arguments can specify components of that high-level object, e.g `get-pdf bookmarks`,
  `get-pdf images`, `get-pdf toc`, etc.

#### Kebab-case files are entry points, not modules

A kebab-case filename is not a legal Python identifier, so `get-pdf.py` **cannot be imported**. That is fine,
and it is the reason the convention is worth keeping: it makes the boundary between "run this" and "import
this" impossible to blur. State that boundary explicitly when adding a script:

- Kebab-case file = a CLI entry point, run as `uv run ./get-pdf.py`.
- snake_case module or package = importable, imported by other code.

Two consequences worth knowing before you write an import that looks wrong:

- **A script can import its own siblings by bare name, from any working directory.** When you run
  `uv run ./prep/get-image-data.py`, Python puts the *script's own directory* first on `sys.path`, so a bare
  `import images` resolves to `prep/images/` regardless of where you invoked it from. Do not add a
  `sys.path` hack or insist on a specific working directory on the strength of a hunch — run it from a
  different directory and check.
- **The cost is that entry points are not importable from elsewhere.** Code that needs the functionality
  should import the package, not the entry-point script. If a script grows logic worth testing, push it down
  into a snake_case module and leave the kebab-case file as a thin CLI wrapper.

### Python tooling

- Use `uv`.

## Python coding guidelines

### Code quality

- Use `ruff` with repo-wide settings in the root `pyproject.toml` file.
- Use `pyright`.
- When encountering `pyright` warnings on code written in another session, fix problems opportunistically UNLESS
  there are a large number of them (e.g. 10+)

#### A clean linter run is not the same as a linter that ran

Both `ruff` and `pyright` report success when they analysed nothing at all: a wrong `include`, a bad
`exclude` glob, or a config pointing at a directory that does not exist produces `0 errors` that looks exactly
like clean code. A misconfigured gate is worse than no gate, because it is trusted.

Check the file count, not just the error count. Both tools can report what they looked at:

```powershell
uv run pyright --outputjson | ConvertFrom-Json | Select-Object -ExpandProperty summary
ruff check . --show-files
```

If `filesAnalyzed` is 0, or the file list is not what you expected, the configuration is wrong, not the code.

Prove a diagnostic rule still fires before believing a clean run: add a temporary file importing a module
that cannot exist, run the checker, confirm it reports the error, then delete the file. That catches the case
where a rule is disabled or mis-scoped and has been silently passing everything.

### Before committing

Run these against the work in hand, from the repository root, and stage whatever `ruff format` rewrote:

```powershell
uv run ruff format
uv run ruff check .
uv run pyright
uv run pytest
markdownlint-cli2 "**/*.md"
```

`ruff format` earns its place in that list. `ruff check` passes happily on code
nobody has ever formatted, so an instruction to run only ruff and pyright is what
let 25 files drift unnoticed before this was written. The formatter is the only
one of the five that changes files rather than reporting on them, which makes it
the one most easily skipped and the one that matters most.

If `ruff format` rewrote more than a line or two, prove it was safe with a
syntax-tree comparison script when the repository provides one (for example
`scripts/check-ast.py`), which compares each file's parsed syntax tree before and
after rather than asking you to trust the diff:

```powershell
uv run ./scripts/check-ast.py
```

It is worth doing for any reformat that is not obviously trivial, and it is the
check to reach for whenever a formatter touches real code rather than new code.

### Input and output

- Use `FastAPI` for API creation. The FastAPI object should be named `api()`.
- Use `FastMCP` for MCP creation. The FastMCP object should be named `mcp()`.
- Use `typer` for command-line argument handling. The Typer object should be named `cli()`.
- Use `rich` for human-readable output.
- Apps scripts, etc. should support a `--json` switch to enable machine-readable output instead of `rich` output.

#### Logging

- Use `loguru` for logging; write logs to `stderr`.
- Default logging level is `SUCCESS` (25).
- To show `INFO` level logs in the terminal needs use of a `--verbose` CLI switch.
- To show `DEBUG` level logs in the terminal needs use of a `--debug` CLI switch.
- Never use `print()` or `console.print()` for logging/debugging output.
- `logger.exception("...")` captures the full traceback. `logger.error("{}", e)` does not.
- `raise typer.Exit(code=N)` inside an `except Exception` block must use `from None` to suppress the double
  traceback.
- Use `logger.remove()` followed by `logger.add(stderr, level="DEBUG")` when configuring verbose output.
