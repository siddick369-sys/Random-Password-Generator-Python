# Random Password Generator

A bilingual (English / French) Windows desktop application built with **Python 3.11+**, **Tkinter**, and **cryptography** for cryptographically secure random password generation, theoretical strength evaluation, and local master-password protection (`scrypt` + `HKDF-SHA256` + `AES-256-GCM`).

## Features

- **Cryptographic Generation (`secrets`)**: Uses `secrets.choice` and Fisher-Yates shuffling via `secrets.randbelow`.
- **Configurable Options**:
  - Password length between `4` and `128` characters (default: `16`).
  - Character categories: lowercase (`a-z`), uppercase (`A-Z`), digits (`0-9`), and special characters (`!@#$...`).
  - Guarantees at least one character from each selected category.
  - Optional exclusion of visually ambiguous characters (`0`, `O`, `1`, `l`, `I`, `|`, `` ` ``, `'`, `"`, `~`).
- **Master-Password Protection (`src/password_generator/security/`)**:
  - Minimum 12-character master password required on startup (no recovery if forgotten).
  - Local security state encrypted with `scrypt` + `HKDF-SHA256` + `AES-256-GCM`.
  - Progressive brute-force backoff, manual lock, and configurable auto-lock timeout.
- **Strength Indicator**: Evaluates theoretical entropy ($L \times \log_2(N)$) and classifies passwords into `Weak`, `Medium`, `Strong`, or `Very Strong` (`Faible`, `Moyen`, `Fort`, `Très fort`).
- **In-Memory Temporary History**: Stores up to the last **5** generated passwords in RAM (`collections.deque(maxlen=5)`), masked by default and cleared on lock or application close.
- **Clipboard Integration**: Copies passwords to the system clipboard with `TclError` handling and conditional clipboard clearing.
- **Bilingual UI & Themes**: Instant **English / French** switching and **Light / Dark** themes, with non-sensitive preferences (`theme`, `language`, `auto_lock_minutes`) persisted in `%LOCALAPPDATA%\PasswordGenerator\preferences.json`.

## Technology Stack

- **Language**: Python 3.11+
- **GUI**: `tkinter` / `ttk` (Python standard library)
- **Cryptography**: `cryptography==50.0.0`
- **Testing**: `unittest` (Python standard library)

## Installation & Launch

### Prerequisites

- **Python 3.11+** with **Tcl/Tk (`tkinter`)** enabled.

### Setup & Run

```powershell
cd Random-Password-Generator-Python
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python main.py
```

## Running Tests

Run the full automated unit and security test suite:

```powershell
python -m unittest discover -s tests -v
python -m compileall -q src tests main.py
```

## Project Structure

```text
Random-Password-Generator-Python/
├── main.py                      # Tkinter application entry point
├── requirements.txt             # Runtime dependency (cryptography==50.0.0)
├── requirements-build.txt       # PyInstaller build dependencies
├── RandomPasswordGenerator.spec # PyInstaller configuration
├── README.md                    # Project documentation
├── .gitignore                   # Git exclusions
├── assets/
│   └── branding/                # Application icons and logos
├── release/
│   ├── RELEASE_NOTES.md
│   ├── SHA256SUMS.txt
│   ├── USER_GUIDE_EN.md
│   └── USER_GUIDE_FR.md
├── src/
│   └── password_generator/
│       ├── __init__.py
│       ├── branding.py          # Visual branding & icons
│       ├── config.py            # Constants, charsets & PasswordOptions
│       ├── validator.py         # Input & pool validation
│       ├── generator.py         # Cryptographic generation & Fisher-Yates shuffle
│       ├── strength.py          # Theoretical strength estimation
│       ├── history.py           # Bounded in-memory history (maxlen=5)
│       ├── themes.py            # Light / Dark themes
│       ├── gui.py               # Tkinter GUI
│       ├── i18n/                # EN / FR translations
│       └── security/            # Master password auth, KDF, AEAD & session lock
└── tests/                       # 61 unit, GUI, i18n, and security tests
```

## Security Notes & Known Limitations

- **Not a password manager**: Generated passwords are never written to disk or synced to the cloud; temporary history exists only in memory.
- **Python string immutability**: Because Python `str` objects are immutable, clearing references in memory does not guarantee immediate physical zeroization of RAM.
- **Clipboard**: On Windows 11, system Clipboard History (`Win+V`), if enabled, may retain copied passwords after the application closes.
- **Theoretical strength**: $L \times \log_2(N)$ is an approximate upper-bound estimate when category-inclusion constraints are active.
