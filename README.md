# Write Permission Demo

Push a change, then open version.txt on GitHub after the workflow finishes. For example, run 7 writes `Version 7`.

The runner can edit the file locally with `contents: read`. The final step needs `contents: write` to push the updated file back to GitHub.

Testing GitHub Actions write permissions.
