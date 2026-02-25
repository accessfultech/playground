# Playground Project

## Purpose

This is a test project to verify connectivity and confirm the new AI PC is working correctly with Claude Code running in WSL (Windows Subsystem for Linux).

## Goals

- [x] Verify Claude Code works in WSL environment
- [x] Create dummy HTML pages
- [ ] Initialize git repository and make initial commit
- [ ] Pull from DigitalOcean droplet server

## Environment

- **Platform**: WSL2 on Windows (AI PC)
- **Shell**: bash
- **Working directory**: `/home/hibor/projects/playground`
- **Claude model**: claude-sonnet-4-6 (via Claude Code CLI)

## Project Structure

```
playground/
├── CLAUDE.md         # This file - project documentation
├── index.html        # Main landing page
├── about.html        # About page
└── contact.html      # Contact page
```

## Git Workflow

### Initial setup (local)
```bash
git init
git add .
git commit -m "Initial commit"
```

### Remote (DigitalOcean Droplet)
```bash
# Add the remote
git remote add origin <droplet-user>@<droplet-ip>:/path/to/repo.git

# Push to droplet
git push -u origin main

# On the droplet - pull latest
git pull origin main
```

### Bare repo on droplet (if serving via git)
```bash
# On the droplet, create a bare repo
git init --bare /var/repo/playground.git

# Add as remote locally
git remote add origin <user>@<droplet-ip>:/var/repo/playground.git
git push -u origin main
```

## Notes

- Created: 2026-02-24
- This project serves as a connectivity and workflow test for the new development setup.
