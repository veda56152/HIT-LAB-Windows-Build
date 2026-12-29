# Source payload upload

The Windows build workflow is ready. Upload the single file `HIT_LAB_v2_14_1_SOURCE_PAYLOAD.zip` from the ChatGPT conversation to this `payload/` folder using **Add file → Upload files**. Keep the filename unchanged and commit it to `main`.

The push automatically starts **HIT Windows Build**. It verifies the source ZIP SHA-256, installs CPython 3.12 x64 and Tesseract OCR, generates the five standalone collectors, runs all tests, builds the Windows onedir EXE, self-tests the frozen EXE, renders all nine workspaces, and uploads the actual EXE + complete `_internal` folder as a downloadable ZIP artifact.

The source ZIP is 115 KB. It is build input, not the final executable. No customer credentials or BMC data are included.