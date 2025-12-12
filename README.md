# Merge Tool

## Development

1. Install dependencies:
   ```bash
   npm install
   ```

2. Run in development mode:
   ```bash
   npm run dev
   ```

3. Build:
   ```bash
   npm run build
   ```

## Local Installation

To make the tool available globally in your terminal without needing `npm run dev`:

1. Build the project:
   ```bash
   npm run build
   ```

2. Link the package:
   ```bash
   npm link
   ```

Now you can run `merge-tool` from anywhere.

## Usage

### CLI Command

```bash
# Open with files
merge-tool file1.txt file2.txt
```

### Development Usage

```bash
# Open with files
npm run dev:electron -- file1.txt file2.txt
```

## Git Integration

To use this application as your default git merge and diff tool:

### Linux / macOS

1. Run the setup script:
   ```bash
   chmod +x scripts/setup-git-integration.sh
   ./scripts/setup-git-integration.sh
   ```

2. Use git commands as normal:
   ```bash
   git mergetool
   git difftool file.ts
   ```

### Windows

1. Run the PowerShell setup script:
   ```powershell
   .\scripts\setup-git-integration.ps1
   ```

### Manual Configuration

If you prefer to configure git manually, add the following to your `~/.gitconfig`:

```ini
[merge]
    tool = merge-tool

[mergetool "merge-tool"]
    # If installed via npm link, you can use the command directly:
    cmd = merge-tool "$LOCAL" "$BASE" "$REMOTE" "$MERGED"
    # Otherwise provide the full path:
    # cmd = /path/to/merge-tool "$LOCAL" "$BASE" "$REMOTE" "$MERGED"
    trustExitCode = true

[diff]
    tool = merge-tool

[difftool "merge-tool"]
    cmd = merge-tool --diff "$LOCAL" "$REMOTE"
```
# merge-tool
