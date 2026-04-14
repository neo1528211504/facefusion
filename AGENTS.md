# Agents

## Cursor Cloud specific instructions

### Overview

FaceFusion is a standalone Python application (face manipulation platform) with a Gradio web UI. No external services (databases, queues, containers) are required. All AI models are ONNX format, downloaded on-demand from GitHub/HuggingFace.

### Prerequisites (already available in the VM)

- Python 3.10+ (3.12 recommended)
- FFmpeg (required at runtime, checked at startup)
- curl (required for model downloads, checked at startup)

### Dependency installation

```bash
python3 install.py --onnxruntime default --skip-conda
pip install pytest flake8 flake8-import-order mypy
```

The `--skip-conda` flag is required since there is no conda environment. The `--onnxruntime default` flag installs CPU-only onnxruntime (sufficient for dev/testing).

### Running the application

```bash
python3 facefusion.py run
```

This launches the Gradio web UI on `http://127.0.0.1:7860`. Models are auto-downloaded on first launch (~500MB+).

Do **not** pass `--open-browser` unless you want a browser tab opened automatically (it's a `store_true` flag, not a key-value flag).

### Lint

```bash
flake8 facefusion.py install.py
flake8 facefusion tests
mypy facefusion.py install.py
mypy facefusion tests
```

Note: `mypy` has 9 pre-existing type errors in the codebase (numpy type annotations, method-assign). These are expected.

### Tests

```bash
pytest
```

Tests download example assets from GitHub on first run. Some CLI tests (e.g. `test_cli_face_swapper.py`) download large ONNX models and take significant time. The fast unit tests (e.g. `test_common_helper.py`, `test_filesystem.py`, `test_config.py`) run in ~1 second.

`test_ffmpeg.py::test_merge_video` may fail due to the system FFmpeg version's AVI encoder support — this is a pre-existing environment-dependent issue.

### Key paths

- `facefusion.py` — main entry point
- `install.py` — dependency installer
- `facefusion/` — core library
- `facefusion/uis/` — Gradio web UI (layouts, components, assets)
- `tests/` — pytest test suite
- `facefusion.ini` — config file (all values blank = use defaults)

### Important notes

- `$HOME/.local/bin` must be on PATH for `pytest`, `flake8`, `mypy` to be found (pip installs to user site-packages).
