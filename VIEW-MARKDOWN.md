# How to View Markdown Files

## In Cursor IDE (Easiest)

1. **Open the file** in Cursor
2. **Press `Ctrl+Shift+V`** (or `Cmd+Shift+V` on Mac) to open preview
3. **Or right-click** on the file → "Open Preview"
4. **Or click the preview icon** (split screen icon) in the top-right of the editor

The preview will show formatted markdown with proper headings, lists, code blocks, etc.

## Command Line Options

### Basic Viewing
```bash
# View file
cat /home/quant/FILENAME.md

# View with pagination (press 'q' to quit)
less /home/quant/FILENAME.md

# View first 50 lines
head -50 /home/quant/FILENAME.md
```

### With Markdown Viewer (if installed)
```bash
# Using glow (if installed)
glow /home/quant/FILENAME.md

# Using mdless (if installed)
mdless /home/quant/FILENAME.md
```

## Available Markdown Files

- `/home/quant/MIGRATION-COMPLETE.md` - Migration summary
- `/home/quant/REPO-ANALYSIS-COMPLETE.md` - Repository analysis
- `/home/quant/REPO-VERIFICATION-TODO.md` - Verification checklist
- `/home/quant/QUANT-STACK-ANALYSIS.md` - Stack analysis
- `/home/quant/LEAN-FORK-EXPLANATION.md` - Lean fork explanation
- `/home/quant/STRUCTURE-OVERVIEW.md` - Structure overview
- `/home/quant/MIGRATION-PLAN.md` - Migration plan
- `/home/quant/repos/README.md` - Repos directory guide
- `/home/quant/repos/ADD-REPOS.md` - Adding repos guide
- `/home/quant/data/README.md` - Data directory guide
- `/home/quant/processes/README.md` - Processes directory guide
- `/home/quant/environments/README.md` - Environments directory guide
- `/home/quant/infrastructure/README.md` - Infrastructure directory guide

## Quick Commands

```bash
# List all markdown files
find /home/quant -name "*.md" -type f | sort

# View a specific file
cat /home/quant/MIGRATION-COMPLETE.md

# View with line numbers
cat -n /home/quant/MIGRATION-COMPLETE.md | less
```

