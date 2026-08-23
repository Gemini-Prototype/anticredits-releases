# Releasing Desktop App Ecosystem

This repository (`anticredits-releases`) acts as the unified asset host and release notes ledger for the `gemini-prototype` desktop application.

## 1. How Releases Are Published

You do **NOT** manually create tags or upload binaries to this repository.
The CI/CD pipeline inside `gemini-prototype` is fully automated:
1. When a tag (e.g., `v1.0.0`) is pushed to `gemini-prototype`, GitHub Actions builds the Windows `.exe` installer.
2. The Action automatically pushes the identical tag to this repository.
3. The Action parses the `CHANGELOG.md` from the `gemini-prototype` commit and uses it to automatically populate the Release Notes here.
4. Finally, it uploads the installer asset (`.exe`) to the Release on this repo.

## 2. Beta vs. Stable Channels

We utilize a dual-track deployment strategy using GitHub's native "Pre-release" checkbox.

- **Stable Releases (e.g., `v1.0.0`)**: 
  These are standard releases. The auto-updater in the desktop app automatically pulls these for all users. The marketing website serves these to new users.
  
- **Beta Releases (e.g., `v1.1.0-beta.1`)**: 
  If a version string contains `-beta`, the CI/CD pipeline forces the GitHub Release to be marked as a **Pre-release**.
  - Users on the Stable channel ignore it completely.
  - Users who toggle the "Beta" channel in their Desktop App settings will automatically download it.
  - The marketing website surfaces this as a secondary "Try Beta" option.

## 3. Hotfixes and Downgrades

- **Downgrades:** The Electron auto-updater is strictly configured to **reject** downgrades. If you accidentally publish an older version as "Latest", user databases will not be corrupted because the app will refuse to install it.
- **Hotfixes:** Always roll forward. If `v1.0.0` has a critical bug, push `v1.0.1` rather than trying to delete or rollback the release here.
