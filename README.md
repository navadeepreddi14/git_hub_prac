# From local edits to a live site

[Open the source](index.html) for an interactive beginner’s guide to Git, GitHub and Vercel. The page includes command examples, copy controls, a deployment checklist and troubleshooting steps.

## Run locally

From this directory run `python -m http.server 8000 --bind 127.0.0.1` and open [the guide](http://127.0.0.1:8000/). No build or account is needed to read it.

## Practice safely

Use a disposable sample repository. Review staged files with `git diff --cached` before pushing. Keep secrets and local environment files out of commits.

For a deployment exercise, compare the commit ID on GitHub with the one shown in Vercel. If they differ, check the project’s production branch and deployment log before changing the application.
