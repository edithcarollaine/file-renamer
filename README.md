# File Renamer

Desktop tool for Windows that renames every file in a folder in sequence, using a base name you choose: `Report 1.pdf`, `Report 2.pdf`, `Report 3.pdf`...

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-0078D4?style=flat&logo=windows&logoColor=white)

<!-- Add a screenshot of the window here:
<p align="center"><img src="docs/screenshot.png" alt="File Renamer window" width="420"></p>
-->

## Features

- Simple graphical interface: pick the folder, type the base name, click to rename
- Files are numbered from the **newest to the oldest** (by modification date)
- Keeps each file's original extension
- Ready-to-use Windows executable, no Python needed

## 📦 Requirements

- Python 3.8+ (if you want to run the original script).
- Standard Python libraries:
- `os`
- `tkinter`

⚠️ No extra dependencies are required.

## ▶️ How to Run

### 🔹 Option 1 — Use the Executable (Recommended)

Download the ready-to-use Windows executable:  
👉 [**Download renomeador.exe**](https://www.dropbox.com/scl/fi/bzr8dqz0xgorobqoy91kd/renomeador.exe?rlkey=uig8aysrsje9kwnimws8zbuns&st=03ewwoun&dl=0)

After downloading, simply double-click on `renomeador.exe` to open the interface.

### 🔹 Option 2 — Run with Python

1. Clone or download this repository.
2. Make sure you have **Python 3.8+** installed.
3. Run the script in terminal/cmd:

```bash
python renomeador.py
```

## License

Distributed under the MIT License. See [LICENSE](LICENSE).
