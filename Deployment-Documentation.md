# Deployment Guide

## Prerequisites

You will need the **.NET 10 SDK** installed to build and run the application.

Download and install it from [dotnet.microsoft.com/download](https://dotnet.microsoft.com/en-us/download).

Verify it is ready by opening a terminal and running:

```bash
dotnet --version
```

This should print a version number without errors.

---

## Step 1 — Download the Release

Go to the releases page:
**[https://github.com/naftoli/CS-690-Project/releases/tag/v2.0.0](https://github.com/naftoli/CS-690-Project/releases/tag/v2.0.0)**

Under **Assets**, download the file for your operating system:

- **Windows** — download `Source code (zip)`
- **macOS** — download `Source code (tar.gz)`

---

## Step 2 — Extract the Files

**Windows:**

Right-click the downloaded `.zip` file and select **Extract All**, then choose a destination folder.

**macOS:**

Double-click the `.tar.gz` file in Finder and it will extract automatically. Or in Terminal:

```bash
tar -xzf CS-690-Project-2.0.0.tar.gz
```

---

## Step 3 — Navigate to the Project Folder

Open a terminal and navigate into the extracted folder:

**Windows (Command Prompt or PowerShell):**

```powershell
cd CS-690-Project-2.0.0\MainProject
```

**macOS (Terminal):**

```bash
cd CS-690-Project-2.0.0/MainProject
```

---

## Step 4 — Run the Application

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

## Step 5 — Run the Tests

```bash
dotnet test
```

.NET will automatically restore dependencies, build the project, and run the tests and show you the results.

---

## First Time Setup

When you run the app for the first time, you will need to create an account:

1. Choose option `2` to **Register**
2. Enter a username and password when prompted
3. Go back to the main menu and choose option `1` to **Login**

---

## Data Files

The application saves your data to two text files inside the `MainProject` folder:

- `users.txt` — stores registered user accounts
- `ingredients.txt` — stores your ingredient inventory
- `recipes.txt` - stores your recipes

These files are created automatically the first time you register, add an ingredient, or add a recipe. Do not delete them or your data will be lost.
