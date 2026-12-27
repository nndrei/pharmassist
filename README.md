# PharmAssist

Desktop pharmacy inventory and dispensing GUI built with Python, Tkinter, and SQLite.

## Tech Stack

- Python 3.10+
- Tkinter (GUI)
- Pillow (`PIL`) for pill icons and header graphics
- SQLite (`sqlite3`) for medicine stock (`pharmassist.db`) and user accounts (`credentials.db`)

## Prerequisites & Installation

1. Install Python 3.10 or newer.
2. Install Pillow:

```bash
pip install -r requirements.txt
```

## How to Run

Run the entry script from the repository root:

```bash
python PharmAssist.py
```

## Project Structure

- `PharmAssist.py`: Launches `MainWindow`
- `main.py`: Main Tkinter window and navigation views
- `table.py`: Student and pharmacist views, table widgets, and medicine actions
- `pharmassist_database.py`: SQLite queries for inventory and dispensing
- `pharmassist.db`, `credentials.db`: Local SQLite databases
- `title.png`, `left_pill.png`, `right_pill.png`, `logo.jpg`: UI assets
