# GitHub Actions | contents: none

On each push, the runner creates message.txt and prints its contents. Both steps work without access to repository contents.

Open **Actions > Contents None Demo > demo > Set up job**. Expand **GITHUB_TOKEN Permissions**. The token has no Contents permission. GitHub may omit Contents from the list.

Open **Read the file on the runner** to see the message. The file stays on the temporary runner because the workflow never commits or pushes it. The previous demo's version.txt stays unchanged.

This repository is public. Anyone can still read its public files, so a successful download alone cannot prove the token has read access.
