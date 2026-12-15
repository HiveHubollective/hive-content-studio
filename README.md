# My Content Studio

Your own content studio for Instagram and Facebook B-roll reels. Claude finds your B-roll, writes hooks from real viral posts, makes your reels in the Edits app in your style, and schedules the ones you approve in Meta.

## Before you start: what you need

Tick these off first. Setup takes about 20 minutes the first time.

**1. A Mac**
Edits for desktop and the Claude Code tab both run on a Mac.

**2. The Claude desktop app, on a paid plan**
- Download it from claude.ai/download and sign in.
- You need a **Pro** or **Max** plan: the **Code** tab doesn't work on the free plan.
- You'll use the **Code** tab for everything in your studio.

**3. The Edits app for Mac, connected to Claude**
- Install **Edits** (Instagram's free video editor) from the Mac App Store and sign in with your Instagram account.
- Connect it to Claude: in Edits, open **Settings** and find **Connect an AI client**. Choose **Claude Code**. That copies a command.
- In the Claude Code tab, paste it into the chat and say "Run this to connect Edits". Then quit and reopen Claude.
- Keep Edits open whenever Claude is making your reels.

**4. Instagram and Facebook set up for scheduling**
- Your Instagram needs to be a **Professional** account (Creator or Business). Switch in the Instagram app under Settings, then Account type and tools.
- Link your Instagram to a **Facebook Page**. That's what lets **Meta Business Suite** schedule to both.
- The first time Claude schedules for you, it opens Meta Business Suite in Claude's **built-in browser** (inside the Code tab). You sign in there once yourself, and Claude never types your password.
- You do **not** need Claude in Chrome. The built-in browser does it all.
- Trial reels are different: you post those yourself from the **Instagram app on your phone**.

**5. A free GitHub account**
- Sign up at github.com and send us your GitHub username.
- Then **accept the invite email** from Hive Hub Collective. The setup won't work until you do.

**6. Your B-roll**
- One folder on your Mac with your B-roll clips (pouring, stirring, walking, getting ready, product shots).
- The more clips, the more reels. Claude only ever reads this folder: it never moves or deletes anything.

## Set it up

1. Open the Claude desktop app and go to the **Code** tab.
2. Copy this whole message, paste it into the chat and press Enter:

```
Make this my own content studio: https://github.com/HiveHubollective/hive-content-studio
Follow the "For Claude" steps in its README.
```

3. Claude walks you through the rest and gives you a link to **your** studio. Bookmark it.
4. Open your studio and start on the **Start here** tab. Every pink button copies a message: paste it back into the Code tab chat.

## For Claude

Follow these steps for the student. Use plain, friendly words: she may be new to all of this. Keep each message short.

0. Check the Edits tools are connected (they start with `mcp__edits__`). If they're missing, walk her through step 3 of "Before you start" above, then carry on; she can finish setup without them, but she can't make reels until Edits is connected.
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
