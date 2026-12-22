# Token Permissions

On each push, GitHub Actions comments "Code received successfully!" on the latest commit in that push.

The GitHub CLI uses the built-in `GITHUB_TOKEN`. Posting a commit comment requires `contents: write`.

Open the commit on GitHub and scroll down to see the comment.
