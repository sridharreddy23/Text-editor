# AGENTS.md

Guidance for AI agents working in this repository.

## Project overview

**Pytext** is a single-file desktop text editor (`writeit.py`) built with Python 3 and Tkinter. It uses only the Python standard library—no `requirements.txt` or virtual environment is required.

## Cursor Cloud specific instructions

### System dependencies

Tkinter is not included in the base Python install on Ubuntu. Install it once per VM:

```bash
sudo DEBIAN_FRONTEND=noninteractive apt-get install -y python3-tk
```

### Running the application

```bash
cd /workspace
python3 writeit.py
```

Cloud Agent VMs expose display `:1` (`DISPLAY=:1`). If no display is set:

```bash
DISPLAY=:1 python3 writeit.py
```

For fully headless environments without a display server:

```bash
xvfb-run -a python3 writeit.py
```

### Lint / test / build

| Task | Command | Notes |
|------|---------|-------|
| Syntax check | `python3 -m py_compile writeit.py` | No linter or formatter is configured in the repo |
| Functional test | Run the headless test in setup docs or import `Pytext` in a short script | No test suite in the repo |
| Build | N/A | Interpreted Python; no build step |

### Services

Only one component exists: the Tkinter GUI. No web server, database, or Docker services are involved.

### GUI automation (cloud VMs)

`xdotool` is available for driving the GUI on display `:1`:

```bash
DISPLAY=:1 python3 writeit.py &
sleep 2
DISPLAY=:1 xdotool search --name "Pytext"
```

### IDE configuration

JetBrains/PyCharm metadata lives under `.idea/` (Python 3.9 target in `misc.xml`). The system Python 3.12 runtime works fine with this codebase.
