# Oops! We're Late!

> Sneak your kid into the story circle without the teacher or the other kids noticing!

**Play:** https://jwildfire.github.io/oops-were-late/

Made by NotClay. Part of the [GameOn arcade](https://jwildfire.github.io/gameon/).

![Oops! We're Late!](share.png)

## How to play

- You're a grown-up who's late, with your kid on your hip, and story time has already started. Tiptoe from the door to the one **empty cushion** in the circle.
- The **teacher** reads the story. Every so often she stops, looks up and **scans the room**: a "…" bubble pops up and a dashed red arc shows where she's about to look. **Freeze**, or get behind something.
- **Kids** in the circle wriggle (a "~" bubble) and then **turn round** for a look. Kids facing the middle can see across the rug, so don't cut through the circle.
- Everyone who can see you has a **view cone**. It turns red when they're looking right at you, and a "noticing" ring fills round their head: fast if you walk, slower if you tiptoe, very slowly if you freeze. Hide and it drains away.
- If the teacher notices you, or **three** kids (or grown-up helpers) do, you're spotted and you try the room again.
- **Creaky boards** (the dark planks) creak if you walk on them, and **squeaky toys** squeak if you kick them. Heads turn toward the noise!
- A **napping toddler** wakes up if you walk too close without tiptoeing, and her "WAAAH!" makes everybody look.
- There are 8 rooms: Classroom Circle, Library Story Time, Music Class, Birthday Party, Nap-Time Nook, Art Class, Gym Circle and The Big Puppet Show. **3 stars** if nobody noticed you at all, 2 if one did, 1 if two did. Your best stars are saved on this device.

## Controls

- **Touch:** hold your finger where you want to go and you tiptoe toward it. Keep your finger close to you (inside the dashed ring) for extra-quiet tiptoeing. Let go to freeze.
- **Keyboard:** **arrows** or **WASD** to move, hold **Shift** to tiptoe (quieter but slower), hold **Space** to freeze, **P** or **Esc** to pause, **R** to restart the room.

## Notes for builders

- No build step and nothing to install: open `index.html`, or serve the folder with any static server. It makes no network requests.
- `engine.js` is the whole room: the parent, the teacher and helpers, the kids, view cones, noticing meters, noises, toys and the toddler, stepped 60 times a second. It has no drawing, sound or clock, so the same code runs in the game and in the room checker.
- `bot.js` is a robot sneaker that plays a room the way a careful player would: it plans a route that stays behind things and freezes when someone's about to look. `node tools/check.mjs 12 0.45` lets it play every room with 12 different kid moods, reacting about half a second late like a person, and fails if any run doesn't make it to the seat. The title screen uses the same robot to sneak behind the menu.
- `art.js` draws everything with canvas shapes. `game.js` handles the screens, the touch and keyboard controls, the sound (WebAudio) and saves.
- Saves live under `gameon.oops-were-late.` in the browser: `stars` (best stars per room) and `sound`. Keep those names so nobody loses their stars.
- `window.__owl` is a small window for tests.
