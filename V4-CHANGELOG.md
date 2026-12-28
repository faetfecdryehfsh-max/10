# vitRemote v4 — package-picker and illustrated accessibility guide

## Baseline and scope

This archive is based on the working `vitRemote-performance-v3.zip`, not the original project. It preserves the v3 remote-control and Feature 1 changes. The new v4 work addresses the issue shown in the 2026-12-21 18:27 recording: the installed-app selector closes/restarts at the top while the user is trying to choose a package. The recording shows the package-selection UI; it does not show a WebRTC video stream. Therefore this v4 change fixes the package-picker UX, not a cloud-video transport fault.

## v4 source changes

### 1. `app/src/main/java/com/vvtool/vitremote/AppPilotSettingsActivity.kt`

Replaced the long Android `Spinner` dropdowns with searchable app-picker dialogs:

- Search by app display name or package ID.
- Retains the search query and last visible list position separately for Feature 1, Feature 2, Feature 3, Feature 4, Feature 5 and Kiosk while this settings Activity remains open.
- Selecting an app updates only that feature's selected value; it does not overwrite other feature selections.
- The selected app name and package ID remain visible on the corresponding selector button.
- Existing Save validation and calls to `AppPilotPrefs`, `RemoteService.syncAppPilotTargetsToFirebase()`, `refreshPhysicalBlock()` and `applyKioskMode()` remain.

Why: the old `Spinner` dropdown is transient. Android dismisses it after a selection, and reopening a long list commonly starts at the first row. The new picker gives the user search and per-selector state, so they do not need to repeatedly scroll from the top.

### 2. `app/src/main/java/com/vvtool/vitremote/AccessibilityGuideActivity.kt`

Replaced the old text-only guide with a full-screen image-based guide using the exact supplied 1024×1536 Kita artwork. Transparent, accessible hit targets sit over the two illustrated gold action bars:

- Battery button opens Android's battery-optimization exemption request/settings.
- Accessibility button first displays the existing permission disclosure, then opens Android Accessibility settings only after the user confirms.
- Dynamic status labels are placed over the artwork's Pending badges and report actual battery exemption and Accessibility service state.
- A small More menu preserves automatic launcher-icon hiding controls and Exit.
- Existing notification permission request and icon restoration behavior are retained.

### 3. `app/src/main/res/drawable-nodpi/kita_accessibility_guide.png`

The exact user-supplied image is copied without redrawing or modifying it. `drawable-nodpi` avoids density-specific resampling of the artwork.

## Preserved v3 behavior

No v4 changes were made to the v3 command bridge, gesture dispatch, Feature 1 detection/WebView launch, Feature 7 scan throttling, Feature 8/9 privacy restrictions, WebRTC signaling or local video transport. The v3 `PERFORMANCE-CHANGES.md` remains in the project.

## Build and test status

This archive is ZIP-integrity checked. Android Gradle compilation and physical-device testing have not been completed in this environment. Treat it as source-ready for build/test, not as a verified APK.

Suggested tests:
1. Open AppPilot settings and search for an app by name.
2. Select it; verify the selector button shows the chosen app and package ID.
3. Open another feature's picker; verify its independent search and selection state.
4. Search by package ID, choose an app, save, reopen settings and verify saved selections.
5. Open the Accessibility Guide and verify the two illustrated buttons launch the correct Android settings pages.
6. Return from Android settings and verify the dynamic status labels update.
7. Re-test v3 controls: REMOTE_TAP, HOME, RECENTS, BACK, SWIPE and Feature 1 selected-app WebView.

## Security and permission notes

The app picker only lists installed application labels and package IDs for local selection. The guide does not silently enable Accessibility or bypass Android permission screens. The user must review the disclosure and enable the service in Android Settings.
