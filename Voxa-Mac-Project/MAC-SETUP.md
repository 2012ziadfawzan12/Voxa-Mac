# Voxa for Mac: setup

## Get the .dmg (about 5 minutes, nothing to install)
1. Make a free account at github.com and click New repository. Name it voxa-mac, keep it Public, click Create.
2. Unzip this folder. On the new repo page click "uploading an existing file", then drag in EVERYTHING inside the unzipped folder, including the hidden .github folder (press Cmd+Shift+. in Finder to show hidden files). Click Commit changes.
3. Open the Actions tab. If asked, click "I understand my workflows, enable them". Open "Build Mac DMG" and click Run workflow. It takes about 5 to 8 minutes.
4. Open the finished run, scroll to Artifacts, and download Voxa-mac-dmg (a zip).
5. Unzip it. Apple Silicon Mac (Apple menu > About This Mac shows "Chip: Apple M..."): use the file ending in arm64.dmg. Intel Mac: use the x64.dmg. Delete the other one.

## Install
1. Open the .dmg and drag Voxa to Applications.
2. Because the app is unsigned, open Terminal once and run:  xattr -cr /Applications/Voxa.app
   Then open Voxa. (Or right-click Voxa > Open > Open.)
3. Allow Microphone, and Accessibility (System Settings > Privacy & Security > Accessibility > turn Voxa on). Automation for System Events if asked.
4. Paste a free Groq key (console.groq.com/keys) into Settings.
5. Default shortcut: Cmd+Shift+Space. Press once to talk, press again to paste at your cursor.

## Differences from the Windows version
- Mac uses press-to-start / press-again-to-stop instead of hold-to-talk.
- No floating recording pill.
