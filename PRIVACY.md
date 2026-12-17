# Snaplog Privacy

Last updated: December 8, 2026

Snaplog processes screenshots and recognized text on the Mac where it runs. It
does not upload screenshots, OCR text, window titles, browser URLs, preferences,
or diagnostics to Snaplog or any third party.

When you add an arrow, Snaplog reads the text in the finished image.
It discards the temporary original. An arrow points something out and
doesn’t reliably hide sensitive information.

Snaplog stores the following data locally:

- PNG screenshots and their sibling HTML artifacts in the directory the user
  selects.
- A local search index under `~/Library/Application Support/dev.snaplog.Snaplog/SearchIndex/`
  (excluded from backups) storing recognized text, metadata, and word boxes so
  search opens instantly without re-reading every page.
- App preferences in the current macOS user's preferences store.
- Trial and license activation state in the current macOS user's login Keychain
  using device-only items, with the signed trial record also mirrored in local
  preferences. After deactivation, preferences keep the released activation
  ID until the Mac removes the saved key.
- A diagnostic event log at `~/Library/Logs/Snaplog/diagnostics.jsonl` containing
  timestamps, event and error codes, and, where relevant, capture identifiers,
  timings, image dimensions, outcomes and readiness. The log excludes screenshot
  contents, recognized text, URLs and license keys.

Snaplog uses Apple's local Vision framework for OCR. It asks for Screen
Recording access to capture selected regions, Accessibility access to read a
focused window title, and Automation access to read the active tab URL from
Safari, Google Chrome, Arc, Brave, Microsoft Edge, or Vivaldi. Accessibility and
browser metadata are optional and do not block the core screenshot path.

Agent screenshots are off by default. Choosing Copy Configuration or Install in
Settings → Agents turns them on. When on, programs running as your Mac
user can request a rectangle through Snaplog’s CLI or local MCP server without an
interactive selection. Snaplog returns the paths to the PNG and searchable
HTML and the text recognition status. Whether or not agent screenshots are on, the same programs can search the
screenshots in Snaplog’s output folder and read their recognized text and
metadata, copy one to the clipboard, or move one to the Trash. An agent with
file access can read those files according to its own permissions and privacy
settings. Agent captures skip frontmost app, window title and browser URL
collection and leave the clipboard alone. You can turn off new captures at any
time in Settings under **Agents**.

## Purchases and Licensing

Snaplog includes a free trial (14 days or 10 screenshots, whichever comes
first). Starting or restoring a free trial makes a one-time request to
`kostas.net/snaplog/api/trial` sending a local SHA-256 hash of this Mac's
hardware UUID (`IOPlatformUUID`, salted before hashing so the raw hardware ID
never leaves the Mac), the trial protocol version, and the Snaplog version and
build number. The service records the first trial start timestamp for that hash
and returns a signed trial grant. After that check succeeds, the free trial
works offline for its remaining days and screenshots. Macs with an active Polar
license never contact the trial service.

Purchases are processed by Polar (`polar.sh`) as Merchant of Record. When you
activate, revalidate, or deactivate a license key, Snaplog contacts Polar's
license-key API (`api.polar.sh`) with your key and the Snaplog organization ID.
Activation also sends the Mac’s local name. Validation sends the activation
and benefit IDs. Deactivation sends the activation ID. Background validation
becomes due one day after the last successful verification and can retry on
later readiness checks. If Polar is unreachable, an activated Mac can keep
capturing for up to 14 days after its last successful verification.

## Automatic Updates

Snaplog includes the Sparkle updater. Automatic update checks are off until
the user turns them on. The second time Snaplog opens, it asks once whether to
check for updates automatically, and the answer can be changed in Settings.
When the user chooses Check for Updates, or has turned on automatic checks,
Snaplog contacts the public Snaplog update feed and may download
an update from GitHub. Update requests disclose ordinary network request data,
such as the user's IP address, plus a user agent containing the Snaplog and
Sparkle versions. Snaplog disables Sparkle system profiling and does not append
a hardware or operating-system profile to update checks.

Snaplog does not prompt for macOS permissions on launch. macOS presents a
permission request after the user starts the related action or uses a labeled
setup control. The user can revoke access in System Settings at any time.

Opening a URL saved in an HTML artifact may contact that URL's operator through
the user's browser. Snaplog itself does not fetch the saved URL.

Report privacy questions through the support channel in [SUPPORT.md](SUPPORT.md).
