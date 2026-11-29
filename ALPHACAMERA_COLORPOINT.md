# AlphaCamera Color Point build integration

This branch adds a source-validation and optional APK-packaging workflow to `KernelGhost-gif/udroid-wiki`.

- Workflow: `.github/workflows/build-alphacamera-colorpoint.yml`
- Build kit: `tools/alphacamera-colorpoint-kit.tar.xz` (extracted by the workflow)
- Branch: `feat/alphacamera-colorpoint-ci`

A push to this branch runs the Python regression checks and compiles the Android add-on. To produce the *full* patched AlphaCamera APK, configure the repository Actions secret `ALPHACAMERA_APK_URL` with a private HTTPS download URL for the original `AlphaCamera.apk`. `ALPHACAMERA_APK_SHA256` is optional but recommended. Do not commit the proprietary APK to this public repository.

For repeatable APK signing, also configure `ALPHACAMERA_KEYSTORE_B64`, `ALPHACAMERA_KEYSTORE_PASSWORD`, and optionally `ALPHACAMERA_KEY_ALIAS` / `ALPHACAMERA_KEY_PASSWORD`. Without these, the workflow generates an ephemeral key; that output cannot be updated in-place by a later build using a different key.

If no private APK URL is configured, the workflow still compiles and uploads the add-on-only APK for validation. That artifact is **not** the Vivo camera APK and is not installable as the completed mod.

The build remains experimental. The supplied audit notes unresolved vendor native-library, privileged-permission, preview alignment, and physical-device validation risks. A successful CI build must not be interpreted as proof that the port runs on a Vivo device.
