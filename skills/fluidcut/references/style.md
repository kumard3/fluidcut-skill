# Your own style

A style file sits on top of any look and changes only what you name. Use it with `--style brand.json` on `board`, `trial` and every look.

```json
{
  "about": "Acme brand",
  "accent": "#ff7a1a",
  "ink": "#101418",
  "background": ["#f3efe6", "#ffd9b8"],
  "font": "fonts/Acme-Bold.woff2",
  "textFont": "fonts/Acme-Text.woff2",
  "case": "upper"
}
```

| field | does |
|---|---|
| `accent` | colour of key words in captions, lines and marked boxes |
| `ink` | colour of the big words. Must stand out from `background` |
| `captionColor` | colour of the captions and of the small line next to the big word |
| `background` | one or more colours or picture files, one for each idea in turn |
| `font`, `textFont` | a font file next to the style file, or the name of a font in the pack: big words, small text. Used in every place of the video |
| `case` | `upper`, `lower` or `normal` for the big words |
| `weight` | how heavy the big words are, 100 to 900. A reel with fat letters needs 800 or 900 |
| `enter` | how the big word comes in: `rise`, `cut` or left out |
| `change` | how one idea turns into the next: `cut`, `blur`, `dissolve` or `whip` |
| `push` | slow move toward the speaker, 0 to 0.06 |
| `punch` | how much closer the picture jumps on every other idea, 0 (off) to 0.25. Normal is 0.13 |
| `grain` | film grain, 0 to 0.1 |
| `dim` | how faint a caption word is before it is said, 0 to 1. Normal is 0.3, 1 shows the whole group at once |
| `titleWidth` | widest the big word may be, in pixels of 1080 |
| `captions` | `false` turns the captions off |

## From a reel the user likes

1. `npx -y fluidcut study reel.mp4` measures the size, how often the picture changes, the colours and the background. It makes two pictures: the whole reel, and every frame around its first changes.
2. Look at both pictures. Name what makes it: where the words sit, the kind of font, one word or a sentence, what moves and how fast, how often a card comes.
3. Take the closest look from [looks.md](looks.md), write the style file for the colours, font and change, and match the pace in the plan.
4. Draw the board next to the first picture and compare them. Tell the user what is the same and what is not.

Learn from the reel. Its footage, sound, logo and graphics stay out of the user's video.
