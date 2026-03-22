# Docker Deployment Documentation

## Prerequisites

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (Windows/macOS) or [Docker Engine](https://docs.docker.com/engine/install/) (Linux) installed on the target machine
- The application source code (including `Program.cs` and `.csproj` file)

Verify Docker is installed:

```bash
docker --version
```

---

## Project Structure

Before building, your project directory should look like this:

```
project/
├── Program.cs
├── YourAppName.csproj
└── Dockerfile
```

---

## Dockerfile

Create a file named `Dockerfile` in the project root with the following contents:

```dockerfile
# Build stage
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /app

# Copy project file and restore dependencies
COPY *.csproj ./
RUN dotnet restore

# Copy remaining source and publish
COPY . ./
RUN dotnet publish -c Release -o /app/publish

# Runtime stage
FROM mcr.microsoft.com/dotnet/runtime:8.0 AS runtime
WORKDIR /app

# Copy published output from build stage
COPY --from=build /app/publish .

# Create a directory for data files
RUN mkdir -p /app/data

# Set working directory to data folder so files are written there
WORKDIR /app/data

ENTRYPOINT ["dotnet", "/app/YourAppName.dll"]
```

> Replace `YourAppName.dll` with the actual name of your project's output DLL. This matches the `<AssemblyName>` in your `.csproj`, or defaults to the project folder name.

---

## Data Persistence

The application writes `users.txt` and `ingredients.txt` to its working directory. Inside Docker, this is `/app/data`. To persist this data across container restarts, mount a volume at that path (covered in the run steps below).

Without a volume, all data is lost when the container stops.

---

## Building the Image

From the project root directory (where the `Dockerfile` is), run:

```bash
docker build -t recipe-app .
```

Verify the image was created:

```bash
docker images
```

---

## Running the Container

### Interactive mode (required — this is a console app)

Since the application reads from standard input, it must be run with `-it` flags:

```bash
docker run -it --name recipe-app-container \
  -v recipe-app-data:/app/data \
  recipe-app
```

| Flag | Purpose |
|---|---|
| `-it` | Enables interactive terminal (required for console input) |
| `--name` | Assigns a name to the container for easy reference |
| `-v recipe-app-data:/app/data` | Mounts a named volume to persist `users.txt` and `ingredients.txt` |

### Using a host directory instead of a named volume

If you prefer to store data files in a specific folder on the host machine:

```bash
docker run -it --name recipe-app-container \
  -v /path/to/your/data:/app/data \
  recipe-app
```

On Windows:

```powershell
docker run -it --name recipe-app-container `
  -v C:\path\to\your\data:/app/data `
  recipe-app
```

---

## Stopping the Container

To exit the app, choose the "Exit" option from the menu, or press `Ctrl+C` in the terminal.

To stop a running container from another terminal:

```bash
docker stop recipe-app-container
```

---

## Restarting the Container

To relaunch the container and resume with existing data:

```bash
docker start -i recipe-app-container
```

The `-i` flag re-attaches the interactive terminal.

---

## Viewing Data Files

To inspect the contents of the data volume while the container is stopped:

```bash
docker run --rm -v recipe-app-data:/app/data busybox cat /app/data/users.txt
docker run --rm -v recipe-app-data:/app/data busybox cat /app/data/ingredients.txt
```

Or open a shell inside the container:

```bash
docker run -it --rm -v recipe-app-data:/app/data busybox sh
```

---

## Removing the Container and Image

Remove the container:

```bash
docker rm recipe-app-container
```

Remove the image:

```bash
docker rmi recipe-app
```

Remove the data volume (**this deletes all saved data**):

```bash
docker volume rm recipe-app-data
```

---

## Troubleshooting

| Problem | Likely Cause | Fix |
|---|---|---|
| `Error: No such file or directory` for DLL | Wrong DLL name in `Dockerfile` | Check your `.csproj` for `<AssemblyName>` or use the project folder name |
| Container exits immediately | Missing `-it` flags | Always run with `docker run -it` |
| Data not persisting between runs | No volume mounted | Use the `-v` flag when running |
| `docker: command not found` | Docker not installed | Install from [docker.com](https://www.docker.com) |
| Permission denied writing files | Volume mount permissions | Ensure the host path is writable, or use a named volume instead |

---

## Security Notes

- Passwords are stored in **plain text** in `users.txt`. Ensure the mounted volume or host directory has restricted access permissions.
- On Linux, restrict access to the data directory:

```bash
chmod 700 /path/to/your/data
```

- Avoid committing `users.txt` or `ingredients.txt` to version control. Add them to `.gitignore`:

```
users.txt
ingredients.txt
```
