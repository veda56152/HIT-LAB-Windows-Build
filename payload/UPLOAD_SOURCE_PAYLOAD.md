# Source payload upload

The Windows build workflow is ready. The build input is a single verified ZIP archive.

1. Download `HIT_LAB_v2_14_1_SOURCE_PAYLOAD.zip` from the ChatGPT conversation.
2. In this repository, open `payload/` and upload the ZIP using **Add file → Upload files**.
3. Keep the exact filename `HIT_LAB_v2_14_1_SOURCE_PAYLOAD.zip`.
4. Commit the upload to `main`.

That commit triggers **HIT Windows Build**. The GitHub Actions workflow verifies the SHA-256, installs 64-bit Python 3.12 and Tesseract OCR, runs the complete test suite, builds the Windows onedir EXE, self-tests the frozen EXE, opens all nine workspaces in a UI smoke test, and uploads the finished EXE + `_internal` folder as a downloadable ZIP artifact.

The original production archive and rollback ZIP are deliberately excluded from this public repository. No BMC credentials or customer data are included.