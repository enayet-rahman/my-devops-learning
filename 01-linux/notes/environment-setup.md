# Environment Setup

## Key Concepts

- WSL2 runs Ubuntu inside Windows, so I can use Linux without a separate computer
- VS Code runs in Windows but connects to Ubuntu
- Git saves changes on my laptop, and GitHub stores a copy online

## Commands

- `code .` - opens the current folder in VS Code
- `git status` - shows what has changed
- `git add .` - selects all changes to be saved
- `git commit -m "message"` - saves them on my laptop
- `git push` - uploads them to GitHub

## Examples

Checking that Docker works:

```bash
docker run hello-world
```

## What I Learned

The CoderCo shortcuts failed because `gr` was defined as both an alias and a function. Renaming the function to `grepr` fixed it.