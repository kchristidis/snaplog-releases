# Snaplog Privacy

Last updated: July 22, 2026

Snaplog processes screenshots and recognized text on the Mac where it runs. It
does not upload screenshots, OCR text, window titles, browser URLs, preferences,
or diagnostics to Snaplog or any third party.

Snaplog stores the following data locally:

- PNG screenshots and their sibling HTML artifacts in the directory the user
  selects.
- App preferences in the current macOS user's preferences store.
- A diagnostic event log at `~/Library/Logs/Snaplog/diagnostics.jsonl`.

Snaplog uses Apple's local Vision framework for OCR. It asks for Screen
Recording access to capture selected regions, Accessibility access to read a
focused window title, and Automation access to read the active Safari or Google
Chrome URL. Accessibility and browser metadata are optional and do not block
the core screenshot path.

Snaplog includes the Sparkle updater. Automatic update checks are off by
default. When the user chooses Check for Updates, or enables automatic checks
in Preferences, Snaplog contacts the public Snaplog update feed and may download
an update from GitHub. Update requests disclose ordinary network request data,
such as the user's IP address, plus a user agent containing the Snaplog and
Sparkle versions. Snaplog disables Sparkle system profiling and does not append
a hardware or operating-system profile to update checks.

Snaplog does not prompt for these permissions on launch. macOS presents a
permission request after the user starts the related action or uses a labeled
setup control. The user can revoke access in System Settings at any time.

Opening a URL saved in an HTML artifact may contact that URL's operator through
the user's browser. Snaplog itself does not fetch the saved URL.

Report privacy questions through the support channel in [SUPPORT.md](SUPPORT.md).
