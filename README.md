# Caesar Cipher Tool

A Caesar Cipher encryption and decryption project featuring a Python command-line script, a Flask backend API, and a web interface.

## Features

- **CLI Encryption & Decryption (`Caesar.py`)**: Interactive Python script to encrypt or decrypt text with a custom shift value.
- **Flask API (`py.py`, `py2.py`, `py3.py`)**: Exposes `/encrypt` and `/decrypt` POST endpoints accepting JSON `{ "text": "...", "shift": N }`.
- **Web Interface (`arnav.html`, `script.js`, `styles.css`)**: Browser-based UI for entering text and shift values to encrypt or decrypt messages.

## Project Structure

- `Caesar.py` — Standalone Python CLI for Caesar Cipher encryption and decryption.
- `py2.py` — Core `caesar_cipher_encrypt` and `caesar_cipher_decrypt` functions.
- `py.py` / `py3.py` — Flask server providing `/encrypt` and `/decrypt` endpoints.
- `arnav.html`, `script.js`, `styles.css` — Frontend web interface.

## Usage

### Run the Python CLI
```bash
python Caesar.py
```

### Run the Flask Server
```bash
pip install flask
python py.py
```
Then open `arnav.html` in your browser.
