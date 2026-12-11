# MantOS NameFlow

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Tkinter](https://img.shields.io/badge/Tkinter-GUI-2563EB?style=for-the-badge&logo=python&logoColor=white)](https://docs.python.org/3/library/tkinter.html)
[![Pillow](https://img.shields.io/badge/Pillow-Icon_Support-059669?style=for-the-badge&logo=python&logoColor=white)](https://python-pillow.org/)

A responsive Tkinter desktop tool for batch-renaming image collections in sorted order with clean numbered prefixes (`<Prefix> 1.ext`, `<Prefix> 2.ext`, ...) in a single click.

![MantOS NameFlow Preview](screenshots/preview.png)

---

## Why This Project?

Camera exports and downloaded assets often arrive with inconsistent timestamps or random filenames that clutter catalogs and web uploads.

* Sorts `.jpg`, `.jpeg`, and `.png` files inside a chosen directory and applies uniform sequential prefix names automatically.
* Eliminates manual F2 renaming typos across large image folders.

---

## Features

| Feature | Description | Status |
|---|---|---|
| Sequential Prefix Renaming | Sorts JPG/JPEG/PNG files and renames them to `<Prefix> 1.ext`, `<Prefix> 2.ext`, etc. | Complete |
| Folder Browser & Validation | Validates folder existence, required inputs, and matching image count before modifying files. | Complete |
| Responsive Dark Slate UI | Resizable High-DPI window with custom icon, taskbar integration, and built-in Help dialog. | Complete |

---

## Tech Stack & Dependencies

| Layer | Technology | Purpose |
|---|---|---|
| Core GUI | Python `tkinter` (`filedialog`, `messagebox`) | Folder picker, validation alerts, and Help modal |
| File Operations | Python `os` | Directory scanning, image filtering, sorting, and atomic `os.rename` |
| App Icon | `Pillow` (`Image`, `ImageTk`) | High-DPI titlebar and taskbar icon rendering |

---

## Project Structure

```text
MantOS NameFlow/
├── MantOS_NameFlow.py                     # Application source & entry point
├── LICENSE                                # MIT License
├── README.md                             
├── .gitignore                            
├── assets/
│   └── icons/
│       └── my_icon.ico
├── docs/
│   ├── HOW_TO_USE.txt
│   └── LICENSE.txt
├── MantOS - NameFlow Setup.exe        # Signed Windows installer
└── screenshots/
    └── preview.png
```

---

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/mantrariziya/NameFlow.git
   cd NameFlow
   ```
2. Install required Python packages:
   ```bash
   pip install pillow
   ```
3. Run the application:
   ```bash
   python MantOS_NameFlow.py
   ```
4. Optional (Windows): Install via `MantOS - NameFlow Setup.exe` (also available in **Releases**).

---

## Author

Mantra Riziya

[![Portfolio](https://img.shields.io/badge/Portfolio-mantos.in-22D3EE?style=flat&logo=googlechrome&logoColor=white)](https://mantos.in)
[![GitHub](https://img.shields.io/badge/GitHub-mantrariziya-181717?style=flat&logo=github)](https://github.com/mantrariziya)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-mantra--riziya-0A66C2?style=flat&logo=linkedin)](https://linkedin.com/in/mantra-riziya-7aa1752b6)
[![Email](https://img.shields.io/badge/Email-riziyamantra@gmail.com-D14836?style=flat&logo=gmail)](mailto:riziyamantra@gmail.com)

---

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
