# Password Analyzer and Generator

A local Tkinter desktop app with two tabs. The analyzer updates a five-level
meter and suggests improvements as you type. The generator lets you choose
character groups and a length of 6–128 characters, then copy the result.

The meter estimates strength from length, character variety, repetition and
a small built-in list of common passwords. It can give high scores to
predictable passwords or ones exposed in data breaches.

## Run

Use Python 3 with Tkinter. On Ubuntu, install `python3-tk` if needed.

```sh
python app.py
```

On Windows, use `py` if `python` is unavailable.

## Tests

```sh
python -m unittest -v
```
