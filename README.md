# HIT LAB Windows build

This repository contains the source payload and GitHub Actions workflow for building the HIT LAB 2.14.1 Windows desktop distribution.

- The application uses the existing Tkinter desktop architecture.
- A Windows runner builds the onedir executable and its complete _internal directory.
- The generated release ZIP is published as a GitHub Actions artifact.
- The workflow runs unit tests, frozen-resource self-tests, and a nine-workspace UI smoke test before publishing the artifact.

The source payload is stored as a base64-encoded ZIP and is expanded by the workflow. It excludes the original v2.7.1 rollback archive and all machine-specific credentials.

To build manually, open the Actions tab and run **HIT Windows Build** using workflow_dispatch.