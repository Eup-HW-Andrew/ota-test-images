# ota-test-images

Download test files for a firmware training project (cellular module HTTPS download and resume tests).

- `test-196096.bin`: 196,096 random bytes (no firmware, no secrets). Size equals the training app slot.
- `test-196096.bin.sha256`: its SHA-256.

Direct URL (supports HTTP Range):
`https://raw.githubusercontent.com/Eup-HW-Andrew/ota-test-images/main/test-196096.bin`

## OTA pull test releases (`<release>/app.bin`, `<release>/release.bin`)

Signed with throwaway test keys (not product keys). The firmware's server address is the documentation placeholder `192.0.2.1` (port 0, connection disabled).

| Release | Purpose |
|---|---|
| 8, 12, 13, 14 | Valid image and manifest |
| 9 | Manifest signature corrupted (must be rejected) |
| 10 | `app.bin` truncated by 512 B (length mismatch, must be rejected) |
| 11 | One byte of `app.bin` flipped (digest mismatch, must be rejected) |
