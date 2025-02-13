hideDot supports the following command line options:

- `--dry-run`: Show what would be done without making actual changes
- `--config`: Specify an alternative config file path (default: hidedot.conf.yaml)

Example usage:
```bash
# Use default config file
hidedot

# Specify custom config file
hidedot --config ~/custom-config.yaml

# Preview changes without applying them
hidedot --dry-run
```