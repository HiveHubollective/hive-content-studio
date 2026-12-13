# My Content Studio

Your own content studio for Instagram and Facebook B-roll reels. Claude finds your B-roll, writes hooks from real viral posts, makes your reels in the Edits app in your style, and schedules the ones you approve in Meta.

## What you need

- A Mac with the **Claude desktop app** (use the **Code** tab)
- The **Edits** app (free, from the App Store)
- A free **GitHub** account. Accept the invite email from Hive Hub Collective first.
- A folder of your B-roll clips

## Set it up (about 5 minutes)

1. Open the Claude desktop app and go to the **Code** tab.
2. Copy this whole message, paste it into the chat and press Enter:

```
Make this my own content studio: https://github.com/HiveHubollective/hive-content-studio
Follow the "For Claude" steps in its README.
```

3. Claude walks you through the rest and gives you a link to **your** studio. Bookmark it.
4. Open your studio and start on the **Start here** tab.

## For Claude

Follow these steps for the student. Use plain, friendly words: she may be new to all of this. Keep each message short.

1. Check that `gh` (GitHub CLI) is installed and signed in (`gh auth status`).
   - If `gh` is missing, install it with Homebrew (`brew install gh`). If Homebrew is missing too, tell her and help her install it.
   - If she isn't signed in, run `gh auth login --web` in her Terminal panel. She finishes the sign-in in her browser: tell her what she'll see.
2. Download the studio into `~/Documents/My Content Studio`:
   `gh repo clone HiveHubollective/hive-content-studio "$HOME/Documents/My Content Studio"`
   If it says "not found", she hasn't accepted the GitHub invite yet. Ask her to check her email, then try again.
3. Publish it as her OWN private artifact, using your artifact tools:
   - Call `guide` first.
   - Publish with `publish_files`: give every file in the folder (index.html and everything in looks/), each with its own path.
   - Title: "My Content Studio". Icon: "PlayCircle".
   - Leave out README.md and the .git folder.
4. Give her the link to her new studio and tell her to bookmark it.
5. Tell her the next step: open the **Start here** tab and press the first pink button. Each pink button copies a message she pastes back into this chat.

The studio saves into her own copy (her B-roll list, finished reels, results), so it must be her artifact, never a shared one.

## Updates

When there's a new version, paste this into Claude: `Update my content studio from GitHub, keep all my own files.`

For Claude, on "update my content studio": run `git pull` in `~/Documents/My Content Studio`. Find her "My Content Studio" artifact with `list_artifacts`. Republish only index.html and the looks/ files with `publish_files` (patch mode, the default). That keeps her own broll/, made/ and data/ files.
