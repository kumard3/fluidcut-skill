# A finished film from a folder

For "make a travel video from this folder", "a product ad from these clips", "a tour of this flat". The user says one sentence, you choose the shots, the effects and the order.

A video of one person talking is a different job: use the steps in SKILL.md. The finished talking video can then be one shot of a film.

## The steps

1. **See everything.** `npx -y fluidcut shots my-folder` puts three moments of every video and every photo on one picture, with names and seconds. Open it and look. Then look closer at every video you want more than one second of: `npx -y fluidcut shots ride.mp4 lake.mp4` shows 36 moments of each, one picture per video. That is where you see a finger, a dropped camera or a window frame before it is in the film.
2. **Ask at most once**, in one message, only for what you cannot see: the names of the places or people, the price, the song. No answer: leave it out. Never guess a place from a picture.
3. **Take the recipe below** that fits, and write `film.json` in the same folder.
4. **Look at the board.** `npx -y fluidcut build film.json --board yes` draws one picture of every part, with its second. Ask these six questions, fix what fails, then show it to the user:
   - Is the first picture the best one in the folder? A dashboard, a floor, a back or a shaking hand is never first.
   - Do two pictures next to each other show the same place? Change one, or put something else between them.
   - Can you read a number plate, an address, a phone screen or a name that is not the user's? Take another moment, move it out with `"crop"`, or leave the shot out. Do not leave it in and mention it.
   - Can you read the title at once? Over a street, trees, signs or people take `"style": "big"`. The thin `wide` title is only for sky, water or a plain wall.
   - Is there an effect about every 6 to 8 seconds, each on a shot it helps? Only cuts and one title is a slideshow. `build` prints a LOOK line when there are too few: go back to the recipe and give the drive, the change of place or the people the effect it names.
   - Does a shot end in a swing or a blur? Look at its last moment too, and cut before it starts.
5. **Build it.** `npx -y fluidcut build film.json --out film.mp4`. Parts that are already drawn are kept, so a small change is quick.
6. **Check it.** `npx -y fluidcut check film.mp4`, open the picture it makes and look at every frame.

## film.json

```json
{
  "wide": true,
  "music": "song.mp3@5.4",
  "parts": [
    { "shot": "clouds.mov@3-6" },
    { "do": "map-flight", "to": "Leh, India", "seconds": 6 },
    { "do": "place-title", "with": "peak.mov@5-8.7", "name": "Ladakh", "at": 0.3, "seconds": 3 },
    { "shot": "road.mov@2-2.9" },
    { "do": "whip-pan", "with": ["valley.mov@5-6.8", "ridge.mov@1-3.3"], "way": "right" },
    { "shot": "peak.mov@8.7-12.4" }
  ]
}
```

- `shot`: a video, and after the @ the seconds of it that are used. A photo works too: `"room.jpg@0-2"` shows it for 2 seconds. `do`: any effect from the second half of [effects.md](effects.md). `with`: its videos or photos, in order. Everything else is a setting of that effect, without the two dashes.
- `music`: the user's own song, and the second it starts at. Cuts move to the nearest beat by themselves, up to half a beat each. `"beat": false` keeps your seconds.
- The board and the build print where the song lifts. Put the first big picture exactly there: move the start of the song (`@5.4`) until the time matches.
- With music the sound of the shots is off. `"sound": true` on a part, or on the whole film, brings it back and the music goes under it.
- `"crop": "30,50"` is the middle of the picture in percent, for a wide shot in an upright film. Look at the board: is the thing that matters still in the picture?
- `LOOK ... times bigger`: that shot will be soft. Use it small, short, or not at all.

## What makes it look professional

- Most of the film is plain shots with plain cuts. (App films and stories with numbers are the exception: there an effect is the picture, so give each one its own thought.) One effect about every 6 to 8 seconds is enough, and never two in a row without a shot between them. One kind of transition in a film, used once or twice.
- Every shot shows something new. Never the same moment twice, never two shots after each other from the same place and distance, and never the place of the title shot again at the end: go from far to near, from still to moving.
- The most seconds go to the best shots. A street, a wall or an empty road is never the longest part.
- Take the steady part of a shot. The first and last half second is often a shaking hand.
- Short shots are 0.8 to 1.2 seconds, a shot with something to read or a wide view 2.5 to 4. Slow, a row of quick ones, slow again.
- Movement goes on over the cut: a shot that moves to the right is followed by one that moves to the right.
- The best shot comes first: people decide in the first second. The second best comes on the lift of the song, or at the end. The last shot stays about 3 seconds.
- One font, one place for the words. At most one title in the first 10 seconds.
- Only facts the user gave you. No invented places, dates, prices, reviews or numbers.
- Keep the real colours. No filter unless the user asks for one.
- Never bend, smear or stop a picture on a face with a bad expression. Look at the frozen frame before you use `freeze-photo`.

## The recipes

Lengths are for a reel. For YouTube make it wide and keep the same order with longer shots.

### Travel, 25 to 40 seconds
1. One calm wide shot, 3 s.
2. `map-flight` to the place, 5 to 6 s, ending on the lift of the song.
3. The biggest view with `place-title`, 3 to 4 s.
4. Four to six quick shots of about 1 s: road, food, hands, sky, a detail.
5. `speed-ramp` on the one shot with movement: a drive, a walk, a boat. With a hard beat and a shot of 5 s or more, `beat-speed` in its place. One of the two, never both.
6. `whip-pan` between two shots that already move the same way.
7. `freeze-photo` on the people, with the user's own few words.
8. The last view, 3 to 4 s, no words.

More than two stops on one way: `route-line` in place of `map-flight`. Places without an order, or shops of one company: `place-pins`. Read the lines it prints: a place with the same name in another country is told there. A wide view from high up, once in a film: `tiny-world`. A flight they told you about: `boarding-pass` in place of the map, with their own dates and seat or none. What it cost, only with their real numbers: `receipt`. Many photos: `photo-stack` or `photo-tunnel` in place of the quick shots.

### A day out, a weekend, a city, 15 to 30 seconds
1. The best picture of the whole day, 1.5 s, also when it was filmed last: the lights at night, the laughing table, the view.
2. `place-title` with `"style": "big"` over the next shot, 2.5 s. The date or the user's own words as `line`, if they gave some.
3. The people, near, 1 to 1.5 s each. A face before a building.
4. `speed-ramp` through the drive or the walk, 2 to 3 s: the way there in one shot, not in three. It slows down at `at`, so put that on something worth seeing: a turn, a gate, a wave. Nothing like that in the shot: take 8 to 10 s of it with `"fast": 5` and `"at"` 0.2 s before its end, and it stays fast almost until the cut.
5. `whip-pan` or `match-cut` into the next place, once. From one shot with lights into another: `focus-cut`.
6. Hands and things on the beat, 0.8 to 1 s each: a door, a cup, a laptop, a plate.
7. `freeze-photo` on the people when somebody looks good in it, or the best of them again from another side.
8. The first place again, another moment of it, 2.5 to 3 s.

### Event or wedding, 30 to 60 seconds
1. A detail before it starts: flowers, a hand, an empty chair. 2 s.
2. The place from outside, with `place-title` or `name-title` if the user gave the names and the date.
3. Three pairs of far and near: the room, a face; the table, a glass.
4. The one moment everybody waits for, whole, with `"sound": true`, 5 to 8 s. No effect on it.
5. Quick shots of dancing or laughing on the beat. `focus-cut` once, from candles or lights into a face.
6. `photo-wall` or `photo-ring` when there are photos.
7. A quiet last shot. `film-35` over single shots only when the user likes the look of film.

### The year, a season or a month, 15 to 40 seconds
1. `year-recap` with one clip for each month, in order. Take the month from the date of the file, never guess it. Say which months have no clip.
2. The one day everybody remembers, three to five shots on the beat, with its own sound once.
3. `film-strip` or `instant-photo` with the photos, 3 to 5 of them. `photo-depth` on the best one.
4. The people, `freeze-photo` or a calm shot of 2 s.
5. `handwriting` with a thank you in the user's own words, or `foil-balloons` with the new year.

### Birthday or a milestone, 15 to 30 seconds
1. The face, the cake or the thing itself, 2 s.
2. `foil-balloons` with the age, the name or the number that was reached. `--foil gold --back dark` for the evening, silver on light for the day. Only a number that is true.
3. Five to eight short shots of how it went, on the beat. For followers or sales: the first post or the first order, then the newest.
4. `photo-wall` or `photo-ring` with the people who were part of it.
5. The one moment with its own sound, whole.

### Product, 15 to 25 seconds
1. The product in use in the first second. No logo first.
2. The problem it solves, one shot, or `before-after` when both states are filmed the same way.
3. Three near shots: the material, the part that moves, the size in a hand. `call-out` on the one detail that matters.
4. `model-3d` when there is a 3D file, `card-3d` for a ticket, a gift card or a business card, or `video-in-letters` with the name.
5. `price-list` or `compare-list`, only with real prices.
6. The product alone, 2 s, then `logo-draw` or `logo-metal`. `flag-3d` for a club, a team or an event.

### App or software, 20 to 35 seconds
1. The result on the screen, 2 s, or `kinetic-words` with the one sentence it is about.
2. `laptop-3d` or `phone-3d` with the screen recording.
3. Two or three things it does, each with `click-zoom` on the real recording, 4 to 6 s. Cut the waiting out. No recording, but a web page anyone can open: `npx -y fluidcut demo example.com --press "Pricing | Yearly" --out page.mp4` presses those buttons and prints the clicks for `click-zoom`. It presses them for real: never one that buys, sends or deletes something. Take `back` from the page: `dark` for a dark one.
4. `code-typing`, `chat-messages` or `search-typing` where that is how people really use it.
5. A sideways film: `screen-float` flies over the recording, 4 to 6 s, before the near shots. `devices-3d` or `phones-3d` when it runs on more than one device. Videos with captions: `whole: yes`, or the phone cuts the words at the sides.
6. What it works with: `icons-3d` with their app first, then the real icons the user gives you. How it is built: `layers-3d`, top layer first.
7. `logo-draw`, with the address in the post text.

### House or flat, 30 to 45 seconds
1. The best room or the view, 3 s. Not the front door.
2. `map-flight` or `place-title` with the area, only the street if the user agrees.
3. The rooms in the order you would walk, 2 to 3 s each, wide lens first, then one detail.
4. `speed-ramp` through the hall.
5. `call-out` on what sells it.
6. `price-list` with size, rooms, price. The view again.

### Food or cafe, 15 to 30 seconds
1. The moment something is poured, cut or pulled apart, very near.
2. How it is made: five to eight shots of 0.8 s with their own sound, `"sound": true`. One long take of the making instead: `stop-motion` with `"fast": 3` or more when the camera stands still and hands or things move, or `step-by-step` with the steps when people should cook it themselves.
3. The plate, whole, 2 to 3 s.
4. `place-title` with the name, then `price-list` for the menu.
5. The first bite or the full table.

### Sport or gym, 15 to 30 seconds
1. The hardest second of it, first.
2. `speed-ramp` with `at` on the moment of contact or the top of the movement.
3. Quick shots on the beat, one movement cut together from three places.
4. `ramp-join` between two exercises. `count-down` before a set. A workout to follow: `step-by-step` over it, one step for each exercise.
5. The face after it, 2 s. `line-chart` or `bar-chart` with real results.

### Story with numbers, 25 to 45 seconds
1. `kinetic-words` with the question, or a shot that shows it.
2. `line-chart` or `bar-race` for how it changed. One chart, one thought.
3. A plain shot of the real thing.
4. `country-map` or `map-arrows` for where, `share-ring` or `people-grid` for how many, `money-flow` for where an amount went.
5. `compare-list` for the answer, `tree-chart` for who owns what or who belongs to whom.
6. A number people do not believe: `drop-count` lets one ball fall for every single one, up to 700. More than that: `--each 1000`.
7. The one number again, on its own: `bar-chart` with the winner marked.

Every number has a source. Give the source with the setting for it, and in the post text.

### History or a person, 30 to 60 seconds
1. The strongest picture, 3 s.
2. `date-line` or `dates-3d` with four to six dates.
3. `evidence-board` or `photo-tunnel` with the pictures.
4. `document-mark` on the page that proves it.
5. `quote-card` with a real quote and the real name.
6. The first picture again, seen differently.

### Talk or podcast, 30 to 60 seconds
Cut the talk first with `cut`, then:
1. The strongest sentence, whole.
2. `podcast-view` when there is a camera for each person.
3. `quote-card` for the line to remember, `l-cut` over a picture of what they talk about.
4. Only sound and no camera: `voice-wave`.
5. An answer to a viewer: `comment-card` with the real comment, word for word, over the first seconds. More than 3 minutes: `chapter-card` where a new subject starts.

### Before and after, 10 to 20 seconds
1. The result, 1.5 s.
2. `before-after` with both filmed from the same place.
3. The work in quick shots, or `speed-ramp` with a high `fast`.
4. The result again, whole, 3 s.

### Gaming, 15 to 40 seconds
1. The moment itself, 2 s before it and 1 s after, with the game's sound: `"sound": true`.
2. What led to it: two or three short shots, or `ramp-join` through the slow part.
3. The same moment again from the other side, or slowed down with `speed-ramp`.
4. The player's face with `picture-in-picture` when there is a camera.
5. `tracked-boxes` or `heat-camera` on one shot, only for a game where it fits.
6. The score or the reaction, 2 s. No freeze in the middle of the action.

### Lesson or how-to, 30 to 60 seconds
1. The finished thing, 2 s.
2. `kinetic-words` with what they will be able to do.
3. One step for each part: the hands or the screen, near. All of it in one take: `step-by-step` puts the number and the words of each step over it. `click-zoom` for a screen, `call-out` for the thing to look at.
4. `code-typing` or `document-mark` for text that has to be read.
5. `compare-list` for the usual mistake and the right way. Or let them guess first: `quiz-time` with the question, then the answer in the next shot.
6. The finished thing again.

### A ranking, 20 to 45 seconds
1. Cut the shots into one film first, the last place first and the winner last, 3 to 6 s each. Build it without a title.
2. Put `rank-list` over that film: `--items "3=Nubra@0 | 2=Khardung La@4 | 1=Pangong@8"`, each with the second its shot starts. The names stay, so people wait for number 1.
3. The winner gets the longest and best shot. Only the user's own order, or a real list with its source.

### Music or lyrics, 15 to 45 seconds
1. Start on the lift of the song: `"music": "song.mp3@..."` with the second the board prints.
2. Shots of one or two beats, all from the same place or the same colour. `beat-speed` on the longest one with movement.
3. `kinetic-words` with one line of the song, only when it is the user's own song or they have the right to it.
4. `video-in-letters` with the name of the song, or `now-playing` with its real name, singer and length.
5. `slow-shutter` or `echo-trail` on one shot without a near face.
6. The last shot runs out with the song.

## When the folder is missing something

- Only photos: `photo-depth` for one to three with something near and something far in them, still shots of 2 s for the rest, `photo-stack` or `photo-wall` once, `photo-tunnel` for the end. `map-flight` or `place-title` for the place.
- A shot you need and they do not have: `npx -y fluidcut broll "market"`, one or two simple words. Look at its picture, take only what shows the very thing, and put the credit line in the post text.
- A website or an app: `npx -y fluidcut demo example.com --out page.mp4` records it.
- No song: the film is cut to your seconds, with the sound of the shots. Say so in your report, do not look for a song yourself.

Nothing fits: open with the best shot, tell it in the order it happened, end on the second best.
