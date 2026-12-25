# DaVinci Resolve Media Bin Creator

A small desktop tool that organises skydiving footage in DaVinci Resolve. Point it at a day's folder and it creates one media bin per jumper, then imports that jumper's clips along with the video of the load they jumped in. Built for the Skydive Sri Lanka editing workflow.

## Features

- Creates a dated bin for every subfolder
- Matches each jumper to the right load video
- Safe to run again: existing bins are kept and only missing clips are imported
- Shows a log and summary of everything it did

## Folder structure

```
2024-11-22 Project/
├── load_01.mp4                 first load video  → L1
├── load_02.mp4                 second load video → L2
├── Alexii - Russ - L2/
│   ├── clip1.mp4
│   └── clip2.mp4
└── ...
```

- The main folder name should contain the date as `YYYY-MM-DD`. Without one, today's date is used.
- Subfolder names must end with the load number, such as `L2`. Others are skipped.
- Load videos go directly in the main folder with a number in their names. They are sorted by that number, and `L1` gets the first, `L2` the second, and so on.
- Supported formats: `.mp4`, `.mov`, `.mxf`, `.avi`.

The example above creates a bin named `2024-11-22 - Alexii - Russ - L2` containing both clips and `load_02.mp4`.

## Requirements

- DaVinci Resolve with external scripting enabled (Preferences → System → General → External scripting using: Local)
- Python 3.8 or later with Tkinter
- Resolve's scripting module available to Python. Blackmagic's scripting README, under Help → Documentation → Developer in Resolve, lists the environment variables for each operating system.

There are no other packages to install.

## Usage

1. Open DaVinci Resolve and load your project.
2. Run the tool:
   ```bash
   python run.py
   ```
3. Choose the main folder and click **Create Media Bins**.

Open the project before starting the tool, because it connects to Resolve once at launch.

## Files

| File | Purpose |
|---|---|
| `run.py` | Starts the application |
| `gui.py` | Tkinter interface |
| `main.py` | Bin creation, matching and import logic |

## Author

Nimesh Muthunayaka
