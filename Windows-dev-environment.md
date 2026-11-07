## Requirements

Use Python 3.14 or newer, uv, FFmpeg, and an Opus library matching your Python
architecture. Run commands below in PowerShell from the source checkout.

```powershell
uv sync --dev
uv run --group build python scripts/build.py
Copy-Item configuration.example.ini configuration.ini
uv run botamusique --config configuration.ini
```

Edit `configuration.ini` before starting the bot, especially the Mumble server and
music and temporary folders. Choose a writable Windows temporary directory instead
of the default `/tmp/`.

Current releases use `filetype`; the old python-magic/libmagic DLL setup is no
longer required. If Opus cannot be found, install its DLL and any runtime dependencies
for the same architecture as Python, and make them discoverable by the Opus loader.
FFmpeg must be available on `PATH`.

To run the tests:

```powershell
uv run pytest tests/ --basetemp=tmp/pytest-windows
```

Use a fresh `--basetemp` path if a previous test directory is inaccessible.
