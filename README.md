# Password Analyzer and Generator

Python desktop app that checks password strength in real time, suggests improvements, and generates secure passwords.

## Features

- Strength meter with five levels. A common word inside the password, such as `Password123!` or `P@ssw0rd`, limits it to weak
- List of missing requirements
- Password generator from 6 to 128 characters
- Options for uppercase, lowercase, numbers and symbols
- Copy-to-clipboard button

## Stack

Python · Tkinter · `secrets` · `re` · `unittest` (standard library only)

## Run

```bash
python app.py
```

On Windows, use `py app.py` if `python` is not available.

## Tests

```bash
python -m unittest -v
```
