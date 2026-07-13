# Availyn Guard regression demo

This repository is an isolated PASS/BLOCK demonstration. It must never be presented as a real customer application.

## Branch model

- `main`: `index.html` is the accessible reviewed baseline.
- `guard-block-demo`: replace `index.html` with `regression.html` and deploy a Vercel preview.

The regression page intentionally includes:

1. Missing document language (`html-has-lang`).
2. Missing image alternative text (`image-alt`).
3. Missing form label (`label`).
4. Empty button accessible name (`button-name`).
5. Low text contrast (`color-contrast`).
6. Duplicate IDs (`duplicate-id-aria`, when applicable to the rendered rule set).

## Expected proof

1. Deploy `main` and create a reviewed baseline from its production URL.
2. Enroll the repository in Availyn Workspace.
3. Create and deploy `guard-block-demo` as a Vercel preview.
4. Deployment Autopilot receives the successful deployment event.
5. Availyn scans the preview, compares it with the clean baseline, and publishes a failing Check on the regression commit.
6. Merge nothing. Delete the preview branch after evidence is captured.

See the Availyn product guide at `../accesspatch-mvp/docs/v0.15-block-demonstration.md`.
