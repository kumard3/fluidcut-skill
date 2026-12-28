# The plan

`ideas.json` is a list. Each idea starts at `from` and stays until the next one starts.

```json
[
  {"from": 0, "key": "AI"},
  {"from": 3.1, "card": "number", "value": "240", "label": "people"},
  {"from": 6.4, "card": "steps", "key": "How they did it", "items": ["Pick one task", "Ask the AI", "Repeat"]},
  {"from": 11, "card": "screen", "src": "page.mp4"},
  {"from": 14.2, "key": "one evening"}
]
```

## Cards

| card | what it shows | fields |
|---|---|---|
| none | the speaker and one big key word | `key` 1 to 3 words he or she really says there. The small line is made of the other words by itself, as they are said, so leave `lead` out |
| none, with `src` | a page, picture or video in a card above the head. The speaker stays on screen and the captions stay on the chest, like a news reel. The picture moves down by itself to make room | `src`, `skip`. Record a page for it with `demo --phone yes --slide no --mark "exact words"`. `skip` below 0 waits: -1 holds its first picture one second longer, so the marker runs as the words are said |
| `number` | one big number that lands as it is said. The words before it stand on the picture before it, so `from` can be where the sentence starts. Two seconds after it lands the speaker is back, with the number behind them. If the next idea starts less than about 4 seconds after the number is said, the number stays up until then. Keep it for the number the video is about: make the others the `key` word ("40 people"), so the speaker stays in the picture | `value` like "240" or "3 hours", `label` is what was counted ("people"), never filler like "like this" and never words that are only said later. Money needs no label: leave it out. `lead` is a small line above the number, for words that are not in the captions just before it |
| `steps` | a list that fills in as it is said. It takes the whole picture. Only with 2 or 3 lines under 23 letters and enough room under the chin does the speaker stay above it, the board shows which one you get | `key` the heading, `items` 2 to 6, best under 22 letters each |
| `road` | a path with stops | `items` 2 to 6, `key` |
| `nodes` | boxes joined by lines, how things connect | `items` 2 to 6, `key` |
| `compare` | two boxes, the second one in colour | `items`: two of `{"title": "48 seconds", "text": "the first video"}`. `title` is big, `text` is the small line. `key` is a heading, only if it helps |
| `page` | the sentence written big, word by word | `key` the words in colour. `text` if it should differ from what is said |
| `quote` | somebody's words | `text` exactly as they said it, up to about 90 letters, `by` who said it, `key` the words in colour |
| `split` | speaker below, picture or video above. The lower part of the picture fades into the speaker, so a marked sentence belongs in `screen` | `src`, `key`, `lead` |
| `clip` | picture or video on the whole screen | `src`, `key`, `lead` |
| `screen` | a website or screen recording in a frame | `src`. `skip` starts the recording that many seconds later: leave it out for a page made with `demo --mark`, the words come off the page after about a second. Give a page 3 to 5 seconds, then come back to the speaker |
| `chapter` | wide only: a title over the whole screen | `key`, `lead` |
| `name` | wide only: name and role in the corner | `key`, `lead` |

An idea without a card changes its shot by itself: the word behind the head, the word in front with the face higher up, then the other colour. They go in turn, so adding or removing one idea moves the shots after it. Set it with `shot`: `behind`, `front` or `flip`.

The letters follow the picture, in every look. It looks at the background of each place: a bright, colourful room gets heavy letters, a dark street gets tall ones, a calm wall gets a soft serif. Each look has its own three sets of fonts for this. A look that keeps your room changes the letters when you change places; a look with its own studio keeps one set for the whole video. If a place got the wrong one, set `type` on its first idea: `loud`, `night` or `calm`. A font in the style file always wins.

Any idea can also have `at`, the second the key word lands. Left out, it lands when the word is said. The same goes for the lines of a list or a comparison: write each line with a word that is really said there and in no other line, and it appears on that word. `src` is a file next to the plan.

## Rules of a good plan

1. Take the times from the words file. Start an idea on the first word of the thought, about 0.1 s early, never later than that word: a word that comes before its picture is left behind on the old one.
2. Change the picture every 2 to 4 seconds in a reel, and on a new thought in a wide video. Never in the middle of a word. A key word needs about a second on screen before the next idea starts, so when it is said right at the end, start the next idea later.
3. The first idea is the strongest thing said in the first 3 seconds. The key word is what a stranger would stop for: a number, a known name, a result.
4. The key word is said out loud in that idea. Keep who said it in the same idea: "the report says it leaked" is a claim by the report, "it leaked" alone is a claim by the speaker.
5. Read only the big words of the whole plan in a row. Somebody with the sound off should get the story from them. "BOTH" or "THIS" says nothing alone: pick another word.
6. What you ask the viewer to do ("comment CHANNEL") is the last idea and holds at least 2 seconds. If the speaker goes on after it, keep going: give each later sentence its own idea, and end on the last word they say. Offer to cut what comes after it, never cut it without asking.
7. Go back to the speaker between cards. No more than two cards in a row, and at least half of a reel shows the face.
8. A card needs a reason: a number gets `number`, a list gets `steps`, two sides get `compare`, a claim about a page gets `screen` with that page.
9. Use a supplied recording of the website, app or post. Only access online sources requested by the user.

The plan is checked before anything is drawn. A wrong field stops the run and names the idea. A line that starts with `look at this` is a warning: read it and decide.
