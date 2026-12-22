# Token Permissions

Each push to main starts the demo. The workflow saves its run number in demo.txt and pushes the file back to the repository.

With `contents: read`, the runner can edit a local file. With `contents: write`, the built-in GITHUB_TOKEN can also push the commit to GitHub.

Open demo.txt on GitHub to see the result.
