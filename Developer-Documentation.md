# Developer Documentation

## Project Structure

```
project/
├── Program.cs        # All application logic
├── users.txt         # Stores registered user credentials (auto-created)
└── ingredients.txt   # Stores ingredient data (auto-created)
└── recipes.txt       # Stores recipes data (auto-created)
```

## Architecture

The application is a single-file console app with no external dependencies. All logic is contained in `Program.cs` under the `Project` namespace.

## Data Storage

All data is stored in plain-text CSV files in the application's working directory.

### `users.txt`

Each line represents one user in the format:

```
username,password
```

**Example:**
```
alice,password123
bob,securepass
```

### `ingredients.txt`

Each line represents one ingredient in the format:

```
name,quantity
```

**Example:**
```
flour,500g
eggs,12
butter,200g
```

### `recipes.txt`

Each line represents one recipe in the format:

```
name, comma separated list of ingredients, quantity
```

**Example:**
```
bbq ribs,ribs,5,bbq sauce,10,cover ribs with sauce and add to bbq for 20 min
```

---

## Features

### Authentication

- **Register** — Appends a new `username,password` line to `users.txt`.
- **Login** — Reads all lines from `users.txt` and compares credentials. On success, navigates to `MainMenu()`.

### Ingredient Management

Accessible from the main menu. Supports the following operations:

- **Add** — Prompts for name and quantity, appends to `ingredients.txt`.
- **Edit** — Lists all ingredients by number, prompts for selection, overwrites that line with new values.
- **Delete** — Lists all ingredients by number, removes the selected line.
- **List** — Prints all ingredients to the console.

### Recipes Management

Accessible from the main menu. Supports the following operations:

- **Add** — Prompts for name, list of ingredients, and instructions. Appends to `recipes.txt`.
- **Edit** — Lists all recipes by number, prompts for selection, overwrites that recipe with new values.
- **Delete** — Lists all recipes by number, removes the selected recipe.
- **List** — Prints all recipes to the console.

### Find Recipe

Finds a recipe based on the name or a search term.

### Find Missing Ingredients for Recipe

Asks user to choose a recipe from the list and then checks the current ingredients to see what's missing. Prints the missing ingredients to screen.

---

## Requirements

- .NET SDK 10.0 or later
