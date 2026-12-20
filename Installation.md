# Installation

## Requirements

- Windows 10 or Windows 11, 64-bit
- No Java installation is needed. The setup file includes its own Java runtime and JavaFX.
- No internet connection is needed after the download.

## Download

Download **`University Exam Scheduling System-1.0.0.exe`** from the [v1.0.0 release](https://github.com/RegalVortex/CE302---Quiz-Scheduler/releases/tag/Release).

## Install

1. Double-click `University Exam Scheduling System-1.0.0.exe`.
2. If Windows SmartScreen shows "Windows protected your PC", click **More info** and then **Run anyway**. The warning appears because the setup file is not signed by a registered publisher.
3. If Windows asks whether the app may make changes to your device, click **Yes**.
4. Wait until the setup finishes. The first installation can take a few minutes.

The setup installs the application, its help pages, a Start menu entry and a desktop shortcut.

## Start the application

Open **University Exam Scheduling System** from the desktop shortcut or from the Start menu. On the first start the Data tab opens, because no files have been imported yet. Continue with the [Usage](Usage) page.

## Where your data is kept

Imported files, the exam period and the last schedule are saved in the `.examscheduler` folder in your user folder (for example `C:\Users\<name>\.examscheduler`). They are loaded again the next time the application starts.

## Uninstall

Open **Settings → Apps → Installed apps**, find **University Exam Scheduling System** and click **Uninstall**. The `.examscheduler` folder is not removed. Delete it by hand if you also want to remove your saved data.

## Build the setup file from source

The steps for building the setup file with `jpackage` (JDK 23 and WiX Toolset) are in the [README](https://github.com/RegalVortex/CE302---Quiz-Scheduler#readme).
