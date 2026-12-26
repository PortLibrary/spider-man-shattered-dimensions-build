# Spider-Man: Shattered Dimensions for iPhone and iPad · Build your own IPA

Build **Spider-Man: Shattered Dimensions** (Xbox 360, 2010) as a native iOS app from your own disc. GitHub supplies the Mac, so you can start the build from a phone. No emulator and no JIT.

**[Open the phone build guide](https://ibuhs.github.io/xbox360-ipa/#SpidermanSDiOS)** · [Create a private copy](https://github.com/ibuhs/xbox360-ipa/generate) · [Spider-Man: Shattered Dimensions on PortLibrary](https://portlibrary.com/port/spider-man-shattered-dimensions-ios/)

The port is the work of [ibuhs](https://github.com/ibuhs/SpidermanSDiOS). This repository is the [xbox360-ipa](https://github.com/ibuhs/xbox360-ipa) builder with Spider-Man: Shattered Dimensions already selected. The game files have to come from a disc you own.

## What you need

- A free GitHub account
- Your Xbox 360 disc of Spider-Man: Shattered Dimensions as a full, unpacked ISO image
- An iPhone or iPad on iOS or iPadOS 26 or later, which the Metal renderer needs
- Your own signing or sideloading tool

| Field | Value |
| --- | --- |
| Release | USA, Europe (English, French, German, Spanish, Italian) |
| Media ID | `06AAF6AB` |
| Version | 0.0.0.1 |
| Needed for the build | `default.xex` and `data/gamelogic.dll` |

Other revisions are refused, because the guide checks the SHA-256 of both files.

## Build

1. **Create a private copy.** Make a new repository from the [builder template](https://github.com/ibuhs/xbox360-ipa/generate) and choose **Private**. The build does not run in a public repository.
2. **Prepare the game.** In your copy, open **Actions → 1. Prepare game → Run workflow** and enter `SpidermanSDiOS`. This imports the port and creates a draft release.
3. **Get the two files.** Open the [phone build guide](https://ibuhs.github.io/xbox360-ipa/#SpidermanSDiOS), tap **Choose ISO from Files** and pick your disc image. The page reads the image on your device and does not upload it. You get `default.xex` and `gamelogic.dll`. Keep both file names.
4. **Start the build.** In your copy, open **Releases** and edit the `game-input` draft. Attach `default.xex` and `gamelogic.dll` in the **Attach binaries** box, wait until both are uploaded, then choose **Publish release**. The build starts by itself.
5. **Download your IPA.** Open **Actions → 2. Build unsigned IPA**, select the finished run and download **unsigned-ipa** under **Artifacts** within three days. Unzip it once.

Our own run took under three minutes. macOS runners use up the included Actions allowance faster than Linux ones, so check your [Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions) first.

## Install and play

1. Sign the IPA and install it.
2. Copy your disc image into the app's Documents folder and name it exactly `Spider-Man Shattered Dimensions.iso`, without a colon.
3. Open the app.

Use a gamepad or the touch controls. Tap **Layout** to move the buttons. A connected gamepad hides the touch controls.

## Status

These are the results ibuhs reports for the port. A build made on GitHub may behave differently.

| Area | State |
| --- | --- |
| iPhone Duo | The opening of a new game averaged 29.8 FPS over about five minutes. The game's cap is 30 |
| Levels | On a Mac the first four (Kraven, Hobgoblin, Electro, Vulture) were run from checkpoint to checkpoint, about ten seconds at each. No level has been played through |
| Crash | One crash in the Vulture level on a Mac. The cause is not known |
| Saves | A new game is saved. **Continue** after a relaunch works on a Mac |
| Touch controls | A generic layout that has not been tuned for this game |

A new effect can pause the game for a moment the first time it is drawn. The [port's own README](port/README.md) covers controls, settings, performance and technical details.

## If something goes wrong

| Problem | What to do |
| --- | --- |
| "Missing default.xex" or "Missing gamelogic.dll" | Choose the full ISO of this game, not an extracted folder or another game |
| "Different game revision" | Compare the media ID of your disc with the table above |
| No build after publishing | Check that your copy is private, then run **2. Build unsigned IPA** on `main` |
| The build stops at the file check | Attach both files to the `game-input` release with their original names, then run the build again |

## Keep game files private

`default.xex`, `gamelogic.dll` and the finished IPA contain the game's code. Keep them in your private copy, and never attach them to a public repository, an issue or a chat.

## Credits

- Port and builder: [ibuhs](https://github.com/ibuhs)
- Recompilation: [ReXGlue](https://github.com/rexglue/rexglue-sdk)
- Metal renderer: based on XeniOS and Xenia

The imported files keep their original notices. Spider-Man: Shattered Dimensions and all related names and characters belong to their respective owners. This project is not affiliated with them, Microsoft or Apple.
