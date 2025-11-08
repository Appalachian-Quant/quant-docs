# GitHub Authentication Setup

## Option 1: GitHub CLI (Recommended - Easiest)

GitHub CLI (`gh`) is now installed. To authenticate:

```bash
# Start authentication (will open browser or prompt for token)
gh auth login

# Follow the prompts:
# - GitHub.com
# - HTTPS (recommended) or SSH
# - Login with a web browser (easiest) or paste token
```

**For private repos, you'll need:**
- GitHub account access
- Permission to access the private repositories

## Option 2: Personal Access Token (Alternative)

If you prefer not to use GitHub CLI:

```bash
# Create a Personal Access Token on GitHub:
# 1. Go to GitHub.com → Settings → Developer settings → Personal access tokens → Tokens (classic)
# 2. Generate new token with 'repo' scope
# 3. Copy the token

# Use token for git operations:
git clone https://<token>@github.com/username/repo.git
```

## Option 3: SSH Keys (Most Secure for Long-term)

```bash
# Generate SSH key
ssh-keygen -t ed25519 -C "your_email@example.com"

# Add to ssh-agent
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519

# Copy public key
cat ~/.ssh/id_ed25519.pub

# Add to GitHub:
# 1. Go to GitHub.com → Settings → SSH and GPG keys
# 2. New SSH key → Paste public key
```

## After Authentication

Once authenticated, I can:
1. List your repositories
2. Clone the private repos
3. Examine their contents
4. Analyze structure and dependencies
5. Optimize the directory structure

## Next Steps

Run: `gh auth login` and follow the prompts.

