# Stack Updates Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Apply the source-backed security and maintenance recommendations in the 2026-11-29 stack audit, validate the resulting Linux artifact, and prepare a new signed release.

**Architecture:** Keep an exact, synchronized Node/npm build environment and locked Electron toolchain. Update the shipped Electron runtime within its supported major first; separately test the optional static AppImage runtime and next-major migrations. Preserve the fail-closed sandbox, signed manifest, and manual update model.

**Tech Stack:** Node.js, npm, Electron, electron-builder, AppImage, Minisign, GitHub Actions, Fedora KDE.

**Spec:** `STACK-AUDIT-2026-11-29.md`

**Status (2026-11-29):** Stable pins, weekly audit, v2.0.1 candidate build, Fedora KDE signed-out and sandbox checks, and disposable test-key installer checks are complete. AppImage toolset 1.0.3 was evaluated and deferred. Unrestricted FUSE mounting and RHEL runtime checks were unavailable on this host. Branch review and pull request #11 are complete; the protected signed release remains.

## Global Constraints

- Stable candidate pins: Electron 44.11.6, electron-builder 26.18.1, @electron/fuses 2.1.3, build Node 24.22.3, npm 11.19.1.
- Keep `package.json`, `package-lock.json`, `.node-version`, both workflows, and `templates/app-release.yml` synchronized.
- Preserve user namespace sandboxing, no renderer Node/IPC bridge, exact HTTPS policy, signed release verification, and per-user install behavior.
- Preserve the signed-out-only QA scope: no real credentials, keys, seeds, transactions, or funds.
- No `npm audit fix --force`, unsupported `minimatch` override, or automatic downgrade of electron-builder.
- Treat v27 builder as prerelease; test v26 static AppImage toolset 1.0.3 in isolation before adoption.

## Review Focus

- A locked install under the exact Node/npm pair must resolve the intended patched versions and pass the high audit gate.
- The generated app release template must use the same Node pin as this app's release workflow.
- Direct and installed AppImage entry points must refuse sandbox-disabling flags and work with user namespaces.
- Signed build metadata must name and hash the actual AppImage toolset and bundled runtime.
- Manual upgrade and uninstall must preserve profile and signature/receipt checks.

---

### Task 1: Stable security pins and lockfile

**Files:** `package.json`, `package-lock.json`, `.node-version`, `.github/workflows/ci.yml`, `.github/workflows/release.yml`, `templates/app-release.yml`.

- [x] Confirm the exact versions against live upstream release and advisory sources.
- [x] Apply the stable candidate pins in every declared location and regenerate the lockfile with the specified npm version.
- [x] Run `npm ci`, `npm run check`, `npm test`, and `npm audit --audit-level=high`; verify Electron, Undici, and fast-uri resolutions and record remaining moderate findings.
- [x] Review the diff for lockfile consistency and unrequested version churn.

### Task 2: AppImage toolset and Fedora runtime

**Files:** `package.json`, `scripts/build-info.js`, `test/build-info.test.js` only if needed for accurate provenance.

- [x] Build the stable candidate with the current toolset and inspect `BUILDINFO.json`, fuses, and extract-and-run AppImage startup.
- [x] Test explicit `toolsets.appimage: "1.0.3"` with stable builder 26 in an isolated candidate; compare extract-and-run and installed behavior on Fedora KDE, including namespace and sandbox refusal checks.
- [x] Retain 0.0.0 and record the beta metadata symlink and unavailable mounted-path validation blockers.

### Task 3: Ongoing audit automation and future-version evaluation

**Files:** `.github/workflows/ci.yml`, `templates/app-release.yml` if relevant; notes in `VALIDATION.md`.

- [x] Add a scheduled high-severity dependency audit without changing release publication permissions.
- [x] In a disposable copy, test Electron 45.5.0, Node 26.13.1, and npm 12.2.3 for installation, tests, packaging, and sandbox compatibility.
- [x] Record major-upgrade test results for a later release; retain the supported stable candidate for this security release because signed-in wallet and profile compatibility are outside the approved QA scope.

### Task 4: Release documentation and validation

**Files:** `README.md`, `DEPENDENCIES.md`, `VALIDATION.md`, `VERSION-INVENTORY.json`, `CHANGELOG.md`, `package.json`, `package-lock.json`, `STACK-AUDIT-2026-11-29.md` as needed.

- [x] Bump the application version for a new immutable release and refresh all package/version documents from actual build output.
- [x] Run the complete locked build and high audit gate, verify `SHA256SUMS`, inspect native fuses, and run Fedora KDE signed-out/sandbox checks.
- [x] Validate installer, update, and uninstall paths in a disposable home with a test signing key.
- [x] Review changes, prepare a pull request, and merge after CI.
- [ ] Perform the protected signed release only after the merged tag and owner approval required by the release workflow.
