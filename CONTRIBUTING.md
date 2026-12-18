# Contributing to `gemlib-packs`

Thank you for helping grow the open `.gbpack` ecosystem!

## Licensing Rules (Strict)

Every file inside a submitted `.gbpack` MUST come from a verified permissive open license:

- **Allowed:** `MIT`, `Apache-2.0`, `CC0-1.0`, `ISC`, `BSD-2-Clause`, `BSD-3-Clause`, `SIL OFL 1.1`, `CC-BY-4.0` (with required attribution recorded).
- **Not allowed:** NC (Non-Commercial), ND (No-Derivatives), proprietary/paid marketplace rips (Envato, Adobe Stock, Shutterstock, etc.), or assets with unclear copyright provenance.
- **No executables:** `.gbpack` bundles are data-only resource packs. Do not include binaries or executable installers.

## Submission Checklist

1. Create a folder under `packs/<pack-slug>/` with:
   - `README.md` describing the contents, resource count, and intended use case.
   - `NOTICE.md` listing every upstream source URL and exact license text/SPDX identifier.
2. Verify the `.gbpack` imports cleanly into a fresh Gemlib Library (`gemlib gbpack-import`).
3. Open a Pull Request describing your pack and its upstream license verification.
