# Deployment Guide

## Prerequisites

You will need two tools installed before getting started:

- **Git** — to download the project from GitHub
- **.NET 10 SDK** — to build and run the application

### Install Git

- **Windows:** Download and install from [git-scm.com](https://git-scm.com/download/win). Accept all default options during setup.
- **macOS:** Open Terminal and run `git --version`. If Git is not installed, macOS will prompt you to install it automatically.

### Install .NET 10 SDK

Download and install the .NET 10 SDK from [dotnet.microsoft.com/download](https://dotnet.microsoft.com/en-us/download).

Verify both tools are ready by opening a terminal and running:

```bash
git --version
dotnet --version
```

Both commands should print a version number without errors.

---

## Step 1 — Clone the Repository

Open a terminal (Command Prompt or PowerShell on Windows, Terminal on macOS) and run:

```bash
git clone https://github.com/naftoli/CS-690-Project.git
```

This will create a folder called `CS-690-Project` in your current directory.

---

## Step 2 — Navigate to the Project Folder

```bash
cd CS-690-Project/MainProject
```

---

## Step 3 — Run the Application

```bash
dotnet run
```

.NET will automatically restore dependencies, build the project, and launch the application. You should see the main menu appear in your terminal:

```
1. Login
2. Register
3. Exit
Choose an option:
```
---

## Updating to the Latest Version

To pull down the latest changes from GitHub:

```bash
git pull
```

Run this from inside the `CS-690-Project` folder. Your data files (`users.txt`, `ingredients.txt`) will not be affected.
