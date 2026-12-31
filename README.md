# Reel Director

Talk to your camera. Answer a few questions. Get a finished reel.

Reel Director is a plugin for Claude that edits talking-head videos: it cuts mistakes and repeated lines, adds captions, graphics, camera moves and sound effects, and shows you every scene before the final video is made.

**You need**
- A Mac with an M1 chip or newer, and about 3 GB of free space
- A Claude plan that includes Claude Code
- No key. Early access is free until 31 January 2027. After that this version stops editing and Reel Director becomes a paid product

## Install
**In the Claude app**
1. In the sidebar, open **Plugins** (or **Customize**, then **Plugins**).
2. Choose **Add**, then **Add marketplace**, and paste: `Smerk21/reel-director-plugin`
3. Find **Reel Director** in the list and add it.
4. Start a new session in the **Code** tab and say **make a reel**.

**In the terminal**, inside Claude Code:

```
/plugin install reel-director --marketplace Smerk21/reel-director-plugin
```

The first time, it asks before it downloads the editing engine, about 700 MB in total.

## Good to know
- It edits videos of one person talking to the camera, up to about a minute when finished.
- It does not write scripts, add music or post for you.
- Early access works on any number of your own Macs.

## Privacy
Your video and sound stay on your Mac. Claude receives the words you said and a few small pictures of the edit. Early access has no licence check.
