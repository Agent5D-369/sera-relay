# Sera Relay 2.3.0-beta.8 for Windows and Mac

Read WhatsApp voice notes as text inside WhatsApp, transcribed on your own computer. Optionally publish a reviewed voice note, or a set of written messages, to your Sera workspace with its follow-up tasks in one step.

## Install

- **Windows 10/11 (64-bit):** download `SeraRelay-Windows-Setup.exe` and open it. If Windows shows "Windows protected your PC", select More info, then Run anyway. Or in PowerShell: `irm https://raw.githubusercontent.com/Agent5D-369/sera-relay/main/install.ps1 | iex`
- **Mac (Apple Silicon or Intel):** in Terminal: `curl -fsSL https://raw.githubusercontent.com/Agent5D-369/sera-relay/main/install.sh | bash`. Or open `SeraRelay-macOS.dmg` (Apple Silicon) or `SeraRelay-macOS-Intel.dmg` (Intel), drag to Applications, and approve it once in System Settings > Privacy & Security > Open Anyway.

Chrome or Edge is required. Nothing else: FFmpeg is no longer needed. Updating keeps your transcripts, WhatsApp link, and Sera connection.

## New in this release

- **Links open where you're signed in.** Click any link in a chat or a Sera panel and it opens in the Chrome or Edge window you used last (Windows) or your default browser (Mac), not a signed-out window. WhatsApp's own links still open inside WhatsApp.
- Sera links on app.notion.com now show and open like notion.so links.

## From 2.3.0-beta.7

- **Clear message when Chrome is missing.** The window says to install Google Chrome and select Reconnect, instead of "Receiver stopped".

## From 2.3.0-beta.6

- **Intel Macs work.** The one-line installer picks the right version on its own. On Intel, transcribing can be slower.

## From 2.3.0-beta.5

- **Mac: Connect Sera works.** The Mac app could not verify Sera's security certificate, so **Save and check connection** always said "Sera did not confirm the request. Check the connection.", even with the right URL and token. The app now carries its own list of trusted certificates. To fix it, install this version over the old one. Your WhatsApp link and transcripts are kept. Windows was not affected.
- **Mac: no more blank start.** Sera Relay shows its window, with the QR code and status, until WhatsApp is connected. Before, it could open with only a menu bar and no window. Clicking the Dock icon now always brings a window back.
- Clearer Sera connection errors: a certificate problem and an unreachable server now each say what went wrong.

## From 2.3.0-beta.4

- **New installs can link WhatsApp again.** Since WhatsApp's mid-November update, a computer that is not linked yet opens a new login page. Sera Relay closed about 7 seconds after showing the QR code there, so phones said "Can't link new devices right now" or "Check your connection". It now stays open, refreshes the QR code when it expires, and finishes setup after the scan. Computers that were already linked were not affected.
- The QR code is hidden whenever WhatsApp stops, so a code that no longer works is never shown.
- Security: Pillow 13.0.0, which clears all open Pillow advisories. Sera Relay only gives Pillow its own QR image, so earlier versions were not exposed in practice.

## From 2.3.0-beta.3

- **Recovers from a damaged WhatsApp link.** If WhatsApp shows "A database error occurred" for the saved link, Sera Relay now says the link is damaged and shows **Reset link**. It moves the old link aside, shows a new QR code, and keeps your transcripts and Sera connection. Before, the app said "Check your connection", which Reconnect could not fix.
- The setup step after linking retries once on its own, so a slow first sync no longer needs Reconnect.

## From 2.3.0-beta.2

- **Send written messages to Sera.** Under an open chat, select **Select messages for Sera**, click the messages you want (Shift-click picks a range), then **Review with Sera**. They go through the same review as a voice note and are saved as copied text with each sender and time. Photo, video and file captions count as text.
- **Labels on sent messages.** Messages already sent to Sera show a small label that reopens their review.
- **Sera inbox chat.** Choose one chat that people forward messages into. New messages there are counted in the panel, and one click opens the chat with them selected. **Mark as handled** clears messages without sending them. Sera Relay only reads that chat and never posts.
- The **Select messages for Sera** button sits between the contact's name and WhatsApp's icons and never covers the photo or name. In a narrow window it shortens to **Sera**.
- No more warning bars at the top of the WhatsApp window: Chrome's "controlled by automated test software" and "unsupported command-line flag" notices are both gone.
- A forwarded message shows who forwarded it, because WhatsApp does not show the original author.
- **Choose the install drive on Windows.** First install asks for a folder, so the app can go on another drive. The one-line installer accepts `$env:SERA_RELAY_DIR = 'D:\SeraRelay'`. Updates reuse the chosen folder.
- Publishing written messages needs a current Sera workspace. Older Sera servers are refused before anything is sent.

Everything from 2.2 is included: Mac support, the one-file Windows installer, no FFmpeg, note colors, Mark reviewed, the voice-note rail, and one-step publish with tasks.

## Checks

Python and receiver test suites run on Windows and macOS in CI. Each installer was installed on a clean GitHub runner and transcribed a synthetic voice note with FFmpeg removed from `PATH`; the Windows installer was also uninstalled. Results are in `BUILD-INFO.json`. Linking a new device was tested by hand on Windows with a fresh profile, from scan to Connected; on Mac it is covered by the same receiver code but was not tested by hand. The damaged-link message was checked on Windows against a real damaged link; moving the link aside is covered by unit tests. Not code-signed.

Unofficial companion, not affiliated with WhatsApp or Meta. Upstream changes can affect compatibility.
