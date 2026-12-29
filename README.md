# FluidCut

Give your coding agent a folder with a talking video. FluidCut cuts pauses and repeated lines, then lets you check the captions before you render the MP4.

[Watch the 37-second demo](https://x.com/kumard_3/status/2137613945762636182) · [Ask a question](https://www.reddit.com/r/fluidcut/)

## Try your first edit

On a Mac, install Node.js 20 or newer and FFmpeg. Leave about 1 GB free. The first run downloads speech models and may download a browser.

Install the skill from GitHub in your project folder.

```sh
npx skills add kumard3/fluidcut-skill --skill fluidcut
```

Open Claude Code or Codex in the folder with your recording. Replace `take.mp4` with the filename of your video.

> Edit take.mp4 in Headline. Show me the plan before you render.

Check which lines were cut and where the captions sit. Try a revision like “Keep the pause before the last line” or “Use Quiet instead.” Approve the plan to render locally.

## Plugin installs

Choose one install route. Skip this section if you used the Skills CLI above.

In Claude Code, you can also install the plugin from this repository.

```text
/plugin install fluidcut --marketplace kumard3/fluidcut-skill
```

For the Codex CLI, add the repository as a plugin marketplace and install FluidCut.

```sh
codex plugin marketplace add kumard3/fluidcut-skill
codex plugin add fluidcut@fluidcut-tools
```

## What runs where

This skill uses the [FluidCut npm package](https://www.npmjs.com/package/fluidcut). The cut and render run on your computer. Your coding agent may process transcripts and preview frames according to its own settings. For sensitive footage, check your agent's data settings first.

Cutting, captions, three looks (Headline, Street and Quiet) and 20 effects are free with the skill. The optional $7 one-time pack adds 28 more looks and 155 more effects. Your coding agent may have separate usage limits or fees. The hosted FluidCut editor uses separate credits.

Activate a paid pack yourself in your terminal using the instructions in your purchase email. Keep the key out of agent chats and recordings.

[Compare looks](https://fluidcut.app/skills) · [Claude Code setup](https://fluidcut.app/skills/setup/claude-code) · [Codex setup](https://fluidcut.app/skills/setup/codex)

Kumar
