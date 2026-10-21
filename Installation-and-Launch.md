# Installation and Launch

## Requirements

- Python 3.10 or newer.
- A connected gamepad.
- FFmpeg's `ffprobe` is optional and is used only to show media lengths.

## Install

From the project folder:

```bash
pip install -r requirements.txt
```

## Start

```bash
python run_gcats.py
```

The alternative module entry point is:

```bash
python -m gcats
```

The application displays a splash screen, checks dependencies, and waits for
a gamepad before showing the setup pages.
