# create_godot_game

A simple C99 CLI program to generate a directory structure for Godot game projects. This tool allows you to quickly scaffold a project with predefined folders and optional custom subdirectories.

## Usage
```
usage: create_godot_game -n <project_name> [-r] [<dir1> <dir2> ...]</dir2></dir1>
```

### Options:
- `-n <project_name>`: Specify the name of the project. This will be the root directory.
- `-r`: Create a `README.md` file in the project root with basic project information.
- `<dir1> <dir2> ...`: Optional custom subdirectories to be created under `Scripts/` and `Scenes/`.

### Example:

`create_godot_game -n MyGame -r Player Enemy`

```
MyGame 
└───Assets 
│ └───Audio 
│ └───Fonts 
│ └───Sprites 
└───Scripts 
│ └───Player 
│ └───Enemy 
└───Scenes
│ └───Player
│ └───Enemy 
README.md
```

## Directory Structure

The default directory structure includes:
- `Assets/`: Contains subdirectories for `Audio`, `Fonts`, and `Sprites`.
- `Scripts/`: For game logic scripts.
- `Scenes/`: For Godot scene files.

Custom subdirectories (if provided) will be added under both `Scripts/` and `Scenes/`.

## Notes

- On Windows, directories are created using `_mkdir`. On POSIX systems, `mkdir` is used with permissions set to `0755`.
- If the `-r` flag is used, a `README.md` file will be generated in the project root with a summary of the project structure.
- If a directory already exists, it will be skipped without error.

## Error Handling

- If a directory cannot be created due to an error other than "already exists," the program will terminate with an error message.
- If the `README.md` file cannot be created, a warning will be displayed, but the program will continue.
