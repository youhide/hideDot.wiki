## Common Issues

1. **Symlink Creation Fails**
   - Check if parent directories exist
   - Verify you have write permissions
   - Use `--dry-run` to preview changes

2. **Git Clone Fails**
   - Verify the repository URL
   - Check internet connectivity
   - Ensure the target directory doesn't exist

3. **Shell Commands Fail**
   - Verify command exists in your PATH
   - Check command permissions
   - Use `--dry-run` to preview commands

## Logging

hideDot provides detailed logging with the following prefix format:
- Normal operation: `==>`
- Dry run mode: `[DRY RUN] ==>`

This helps you understand what operations are being performed or would be performed in dry-run mode.