## Path Handling

- **Home Directory Expansion**: Automatically expands `~` to the user's home directory
- **Relative Path Support**: Source paths are relative to the executable directory
- **Absolute Path Support**: Both source and target paths can be absolute

## Symlink Management

- **Duplicate Detection**: Automatically detects and removes duplicate symlinks
- **Parent Directory Creation**: Creates parent directories for symlinks if they don't exist
- **Relinking Support**: Optional automatic replacement of incorrect symlinks
- **Force Mode**: Optional removal of existing files/directories

## Safety Features

- **Dry Run Mode**: Preview changes without making them using `--dry-run`
- **Path Verification**: Checks for existence and type (file/directory) before operations
- **Error Handling**: Comprehensive error checking and reporting