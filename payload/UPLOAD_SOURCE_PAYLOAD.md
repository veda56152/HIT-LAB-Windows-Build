# Source payload upload

The Windows build workflow is ready. Upload this one file from the ChatGPT conversation:

`HIT_LAB_v2_14_1_SOURCE_PAYLOAD.zip`

Steps:
1. Open this repository's `payload/` folder.
2. Choose **Add file → Upload files**.
3. Upload `HIT_LAB_v2_14_1_SOURCE_PAYLOAD.zip` without renaming it.
4. Commit to `main`.

The push automatically starts **HIT Windows Build**. It verifies the source ZIP SHA-256, installs CPython 3.12 x64 and Tesseract OCR, runs all tests, builds the Windows onedir EXE, self-tests the frozen EXE, opens all nine workspaces in a frozen UI smoke test, and uploads the finished EXE + complete `_internal` folder as a downloadable ZIP artifact.

The original v2.7.1 archive and customer credentials/data are excluded from this public repository.