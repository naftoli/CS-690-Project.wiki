# Deployment Documentation

## Prerequisites

Before deploying, ensure the following is installed on the target machine:

- [.NET SDK or Runtime 6.0+](https://dotnet.microsoft.com/en-us/download) (SDK needed to build; Runtime sufficient to run a published build)
- A terminal / command prompt with access to the project directory

Verify your installation with:

```bash
dotnet --version
```

---

## Building the Application

From the project root directory (where `Program.cs` lives), run:

```bash
dotnet build
```

This compiles the app into the `bin/Debug/` folder. For a release build:

```bash
dotnet build --configuration Release
```

---

## Running the Application

### Development

```bash
dotnet run
```

### From a Built Binary

```bash
dotnet bin/Release/net6.0/YourAppName.dll
```

---

## Publishing a Self-Contained Executable

To produce a single executable that does not require .NET to be installed on the target machine:

```bash
dotnet publish -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true
```

Replace `win-x64` with the appropriate runtime identifier for your target platform:

| Platform | Runtime Identifier |
|---|---|
| Windows 64-bit | `win-x64` |
| Windows 32-bit | `win-x86` |
| macOS (Intel) | `osx-x64` |
| macOS (Apple Silicon) | `osx-arm64` |
| Linux 64-bit | `linux-x64` |

The output executable will be in:

```
bin/Release/net6.0/<runtime-id>/publish/
```

---

## Data Files

The application creates and reads two files in its **working directory** at runtime:

| File | Purpose | Created by |
|---|---|---|
| `users.txt` | Stores user credentials | First registration |
| `ingredients.txt` | Stores ingredients | First ingredient added |

> **Important:** These files are created automatically. However, if the application is run from a directory where the user does not have write permissions, it will throw an error. Ensure the working directory is writable.

When deploying, make sure to either:
- Run the application from a directory the user account has read/write access to, or
- Copy any existing `users.txt` / `ingredients.txt` data files alongside the executable.

---

## Deployment on Windows

1. Publish a self-contained executable (see above).
2. Copy the contents of the `publish/` folder to the target machine.
3. Double-click the `.exe`, or run it from a terminal:

```cmd
.\YourAppName.exe
```

---

## Deployment on Linux / macOS

1. Publish for the target runtime (e.g. `linux-x64`).
2. Copy the `publish/` folder to the target machine.
3. Make the binary executable and run it:

```bash
chmod +x ./YourAppName
./YourAppName
```

---

## Running as a Background Service (Linux)

If you need the app to start automatically, create a `systemd` service unit:

```ini
# /etc/systemd/system/recipeapp.service
[Unit]
Description=Recipe Console App

[Service]
ExecStart=/path/to/publish/YourAppName
WorkingDirectory=/path/to/publish
Restart=on-failure
User=youruser

[Install]
WantedBy=multi-user.target
```

Enable and start the service:

```bash
sudo systemctl enable recipeapp
sudo systemctl start recipeapp
```

---

## Security Notes

- Passwords are stored in **plain text** in `users.txt`. Do not deploy this application in any environment where the data files could be accessed by unauthorized users.
- Restrict read access to `users.txt` using file permissions:

```bash
# Linux/macOS — restrict to owner only
chmod 600 users.txt
```

---

## Troubleshooting

| Problem | Likely Cause | Fix |
|---|---|---|
| `dotnet: command not found` | .NET not installed | Install from [dotnet.microsoft.com](https://dotnet.microsoft.com) |
| `Access to path denied` | No write permission on working directory | Run from a writable directory or adjust permissions |
| App crashes on ingredient number input | Non-numeric input entered | Enter only numbers when prompted for a selection |
| Login always fails | `users.txt` missing or empty | Register a user first |
