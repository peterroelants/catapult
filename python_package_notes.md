## Python packaging notes for Catapult (tracing)

This document summarizes the work to make the Catapult tracing tooling installable as a Python package, both editable and non‑editable, and how to use it.

### What is packaged
- Root distribution name: `catapult`
- Packages included:
  - `tracing` (and subpackages)
  - `tracing_build`
  - `py_vulcanize`
  - `py_utils`
  - `py_trace_event` (and `py_trace_event.trace_event_impl`)
  - `third_party` (Catapult’s tracing third_party assets)
  - `polymer` (Polymer components and `webcomponentsjs` polyfill)
  - Top‑level module: `tracing_project` (shim and path resolver)

### Install
- Non‑editable:
```bash
pip install /path/to/catapult
```
- Editable:
```bash
pip install -e /path/to/catapult
```

### Imports and usage
- Import names are the packages themselves:
  - `import tracing`
  - `from tracing_build import trace2html`
  - `import tracing_project`
  - `from py_vulcanize import generate`
- Run the HTML generator as a module:
```bash
python -m tracing_build.trace2html --help
```
- Programmatic example:
```python
from tracing_build import trace2html
with open("out.html", "w") as f:
    trace2html.WriteHTMLForTracesToFile(["trace.json"], f)
```

### Dependencies
- Added runtime deps needed by the HTML parser:
  - `six>=1.15`
  - `beautifulsoup4>=4.8`
  - `html5lib>=1.1`

### Packaging configuration (root `pyproject.toml`)
- Uses setuptools with PEP 621 metadata.
- Package discovery searches multiple roots:
  - `tracing`, `third_party`, `common/py_vulcanize`, `common/py_utils`, `common/py_trace_event`
- Includes package data so assets ship in wheels/sdists:
  - `tracing = ["**/*"]`
  - `"tracing.third_party" = ["**/*"]`  ← note the quoted dotted key
  - `polymer = ["**/*"]`
  - `"third_party" = ["**/*"]`
- Keep `py-modules = ["tracing_project"]` to preserve `import tracing_project`.

### Files created/modified (key changes)
- Added at repo root:
  - `pyproject.toml` (primary packaging entry, multi-root package discovery, dependencies, and asset inclusion).
  - `python_package_notes.md` (this document).
  - Updated `tracing_project.py` to resolve installed paths using `importlib.util.find_spec`, set search roots for site‑packages installs, and prefer installed `polymer`/`third_party` packages.
- Added under `tracing`:
  - `tracing/tracing/tracing_project.py` (re‑export shim so `import tracing.tracing_project` works).
  - `tracing/third_party/__init__.py` (package marker so `tracing.third_party` assets are included).
- Added under `third_party`:
  - `third_party/polymer/__init__.py` (package marker so `polymer` assets ship and can be discovered at runtime).
- Sub‑package `pyproject.toml` files (optional standalone installs):
  - `common/py_vulcanize/pyproject.toml`
  - `common/py_utils/pyproject.toml`
  - `common/py_trace_event/pyproject.toml`
  - Note: the root install (`pip install /path/to/catapult`) already bundles these; separate installs are optional.

### Import names vs. distribution names
- The wheel/distribution name can be `catapult`, but Python import names are the packages:
  - Use `import tracing`, `from tracing_build import trace2html`, `import tracing_project`, `from py_vulcanize import generate`.
  - There is no `import catapult` or `import catapult_tracing`.

### Path resolution at runtime
`tracing_project.TracingProject` was updated to work both from source and from an installed wheel:
- Resolves the installed `tracing` package directory using `importlib.util.find_spec` (no import to avoid cycles).
- When installed:
  - `catapult_path` → the site‑packages parent directory
  - `tracing_src_path` → `<site-packages>/tracing`
  - `tracing_third_party_path` → prefers the installed `third_party` package; falls back to `<tracing>/third_party`
  - `polymer_path` → prefers the installed `polymer` package; falls back to `<tracing>/third_party/polymer`
- These paths are added to the `py_vulcanize` search paths so resources like:
  - `/tracing/...` modules
  - `/components/webcomponentsjs/webcomponents.js`
  - `/gl-matrix-min.js` (from `tracing/third_party/gl-matrix/dist`)
  resolve correctly at runtime.

### Troubleshooting
- Missing import (pyright) for `tracing_build` or others:
  - Ensure your editor uses the same venv you installed into, or add a `pyrightconfig.json` with `extraPaths` pointing at:
    - `<repo>/tracing`
    - `<repo>/common/py_vulcanize`, `<repo>/common/py_utils`, `<repo>/common/py_trace_event`
- `ModuleNotFoundError: html5lib` / `FeatureNotFound`:
  - Reinstall after the dependency additions, or `pip install beautifulsoup4 html5lib`.
- Circular import `tracing` ↔ `tracing_project`:
  - The shim avoids importing `tracing` during path detection (uses `find_spec`).
- “No resource for module 'tracing.trace2html'”:
  - Typically means the search roots were wrong. The updated `TracingProject` sets roots for site‑packages installs.
- “<script src='/components/...'> cannot be loaded”:
  - Ensure `polymer` is present (it’s packaged). If running from source, verify `third_party/polymer` exists.
- “<script src='/gl-matrix-min.js'> cannot be loaded”:
  - Confirm `tracing/third_party/gl-matrix/dist/gl-matrix-min.js` is included. It’s packaged via the `third_party` package data.

### Notes on sub‑package pyprojects
- Root‑only install policy: we removed the optional sub‑package `pyproject.toml` files and the `tracing/pyproject.toml` to reduce duplication and maintenance. The root package already bundles everything.
- If you ever need standalone installs again, re‑introduce minimal `pyproject.toml` files under:
  - `common/py_vulcanize/`
  - `common/py_utils/`
  - `common/py_trace_event/`
  - `tracing/`

### Console scripts (optional)
- Currently, tools are invoked with `python -m ...`. If desired, console entry points (e.g., `trace2html`) can be added in the root `pyproject.toml` under `[project.scripts]`.

### Verification recipe
```bash
pip install /path/to/catapult
python - <<'PY'
from tracing_build import trace2html
with open("out.html", "w") as f:
    trace2html.WriteHTMLForTracesToFile(["trace.json"], f)
print("ok")
PY
```

---

## Rationale and change log (what we changed and why)

This section captures the sequence of issues encountered and the motivation behind each edit/addition so future maintainers can understand the packaging shape.

1) Start: make `tracing/` installable via pip
- Attempt: add `tracing/pyproject.toml` (PEP 621, setuptools) to expose `tracing`, `tracing_build`, and `tracing_project`.
- Outcome: Editable install worked locally, but users imported the distribution name (`catapult-tracing`) instead of Python package names, which caused `ModuleNotFoundError: catapult_tracing`.
- Resolution: Documented correct imports (e.g., `import tracing`, `from tracing_build import trace2html`).

2) Root install (“single pip install everything”)
- Motivation: `tracing_build.trace2html` depends on `py_vulcanize`, `py_utils`, `py_trace_event` which live in sibling directories; installing just `tracing/` left runtime deps unresolved.
- Change: add root `pyproject.toml` with multi-root discovery to package:
  - `tracing`, `tracing_build`, `py_vulcanize`, `py_utils`, `py_trace_event` (+ subpackages).
- Issue: Initially used `[tool.setuptools.packages] packages=[...]`, which setuptools rejected.
- Fix: switched to the supported finder:
  - `[tool.setuptools.packages.find] where=[...] include=[...]`.

3) Asset inclusion (non-editable installs)
- Problem: `FileNotFoundError: .../tracing/ui/extras` because only `.py` files were in the wheel by default.
- Change: broaden package-data for `tracing` to include all assets (`["**/*"]`) so HTML/JS/CSS/images are shipped.
- TOML pitfall: dotted keys like `tracing.third_party` must be quoted; otherwise TOML treats it as a dotted table → parse error.
- Fix: use `"tracing.third_party" = ["**/*"]` with quotes.

4) Runtime path resolution and circular imports
- Problem: `tracing/__init__.py` eagerly imports `tracing_project` which modifies `sys.path`; naive shims caused circular imports and wrong paths (pointing to `/lib/pythonX.Y/tracing`).
- Change: updated root `tracing_project.py` to:
  - Use `importlib.util.find_spec('tracing')` (no import) to find the installed package directory.
  - When installed, set search roots to site‑packages parent (so `tracing/...` relative lookups work).
  - Prefer installed `polymer` and `third_party` packages if present.
- Addition: `tracing/tracing/tracing_project.py` re-export shim so `import tracing.tracing_project` keeps working.

5) HTML parsing runtime dependencies
- Problem: `FeatureNotFound: html5lib` when parsing HTML modules in `py_vulcanize`.
- Change: added `beautifulsoup4` and `html5lib` to root package dependencies.

6) Polymer and webcomponents polyfill
- Problem: `In tracing.ui.base.webcomponentsjs_polyfill, <script src="/components/webcomponentsjs/webcomponents.js"> cannot be loaded`.
- Cause: Dev server historically served `/components/...` from `third_party/polymer/components`; wheel lacked a discoverable path.
- Changes:
  - Added `third_party/polymer/__init__.py` so it can be a Python package (`import polymer`) and be discoverable in site‑packages.
  - Included `polymer = ["**/*"]` package-data.
  - In `tracing_project.TracingProject`, prefer `polymer` package location if available; else fall back to `tracing/third_party/polymer`.

7) Other third_party assets (e.g., gl-matrix)
- Problem: `In tracing.base.math.math, <script src="/gl-matrix-min.js"> cannot be loaded`.
- Cause: historically mapped by dev server URL; at runtime we must have the backing file under a search root.
- Changes:
  - Added `tracing/third_party/__init__.py` and packaged the whole `tracing/third_party` tree as:
    - `tracing.third_party` (under `tracing`), and also as a top-level `third_party` package for convenience.
  - Included `"third_party" = ["**/*"]` in package-data and added it to discovery `include`.
  - Updated `TracingProject` to prefer the `third_party` package if present; else fall back to `<tracing>/third_party`.

8) Editor/type checker configuration
- Observation: Editors may flag imports (e.g., `tracing_build`) as missing if not using the same venv.
- Guidance: point the editor to the venv or add `pyrightconfig.json` with `extraPaths` to the relevant source roots when working from source.

9) Subpackage pyprojects (optional)
- Added minimal `pyproject.toml` files to `common/py_vulcanize`, `common/py_utils`, `common/py_trace_event` to allow independent installs or for tooling that expects each to be individually buildable.
- Root install already bundles these; separate installs are optional.

10) Known design choice
- We kept the original Catapult source expectations intact (module names like `tracing.trace2html`, absolute hrefs like `/components/...`, `/gl-matrix-min.js`). Rather than rewriting references, we curated search paths and packaged assets to match expectations. This reduces maintenance risk and aligns with the existing dev server mapping.


