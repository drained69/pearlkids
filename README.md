# PP 🌍

A gentle two-player game for **Aariel (4)** and her big brother **Keith (5)**, with a touch of
**South Africa** and **St Helena** in its animals, flags and facts.

The game runs from [one HTML file](little-explorer/index.html). It needs no
installation or account and makes no network requests during gameplay.

---

## How to play it

**On a laptop or desktop:** double-click `index.html` (or drag it into a browser).

**On a tablet or phone:** the easiest way is a link (see *Deploy to Vercel*).
On an iPad or iPhone, tapping the file in the Files app only shows a *preview*,
and the game will not run there. Open it from a link in Safari, then use
*Share → Add to Home Screen* for a proper "app" feel.

The game reads every question aloud in English, and announces whose turn it is, so both children can follow along.
**Shelly the tortoise** asks the questions and reacts to every answer: a happy
hop for a right one, a little "oh!" wobble for a wrong one. Tap Shelly (or 🔊)
to hear a question again.

---

## The eight worlds

| World | What it practises |
|---|---|
| 🔢 **Count with me** | Counting 1–10, matching a number to a group, number order, missing numbers |
| 🔤 **Letter safari** | Letter names and sounds, first sounds, capital letters, alphabet order |
| 🎨 **Colours & shapes** | Naming colours, circles, squares, triangles, rectangles, stars, hearts |
| 🦁 **Animal friends** | Vocabulary and reasoning ("which has a trunk?"), African and St Helena animals |
| ➕ **Add & take** | Adding and taking away with objects, sums to 10, "more" |
| 🧩 **Brain puzzles** | Patterns, odd-one-out, shadow matching, picture pairs, size and shape, arrow trails |
| 🌍 **My world** | Flags, island life, days of the week, body parts, feelings, safety, healthy habits |
| 🃏 **Memory match** | Working memory and turn-taking on two boards, first four pairs and then six |

Each quiz level has **12 questions, six per child**, with a halfway break.
Aariel gets more picture matching, recognition and small-number counting. Keith
gets more sequences, clues and larger sums. They alternate who starts each
level. In Memory Match, they flip two cards and pass the turn.

### Shared rewards

- ⭐ One star for every correct answer or matching pair, including after a retry.
- 🔥 One bonus star for every three first-try answers or consecutive matches.
  A wrong answer or missed pair starts a fresh streak. The halfway break
  carries the current streak into the second part.
- 🏅 One sticker for finishing both parts of a world. Their shared sticker book
  shows their best streak as well.
- 🏆 Confetti and a song when they collect all eight stickers.

---

## Local flavour

- **South Africa:** the flag, lions, elephants, giraffes, zebras, rhinos, cheetahs,
  African penguins, and *Sawubona · Molo · Hallo · Dumela* on the home screen.
- **St Helena:** Jonathan the tortoise (over 190 years old), the wirebird,
  humpback whales, whale sharks, Jamestown and island life.
- Little facts appear after many answers ("A rhino's horn is made of the same stuff
  as your fingernails") — great for playing together and asking *why?*

---

## For grown-ups

**Press and hold** the **👩🏽‍🏫 Grown-ups** button on the home screen for a second
(a quick tap won't open it, so little fingers can't wander in and reset things):

- Read what each world teaches.
- **Reset shared progress** to clear stars, stickers and their best streak.

Other details:

- Wrong answers are gentle and still teach: "That is a zebra. Try again!" The
  wrong choice fades away so the child narrows it down, and the right answer gently glows after one wrong choice in
  a two-choice question or two wrong choices otherwise.
- Every right answer sends a star flying up to the star counter; the progress bar
  shows how far they’ve come.
- Right answers are reinforced out loud: "B is for ball", "3 and 2 make 5",
  "There are 7 lions". Facts are read to the end before the game moves on, and
  a **Next** button lets them move on when ready.
- On devices without flag emoji (Windows), the flag questions are swapped for
  other questions automatically.
- 🔊 / 🔇 on the home screen turns sound and speech on or off.
- Stars, stickers and the best streak are saved **on that device only** (browser storage).

---

## Deploy to Vercel

1. Push this folder to a Git repository supported by Vercel.
2. In [Vercel](https://vercel.com/new), import the repository. Keep **Root
   Directory** at the repository root so Vercel can read `vercel.json`.
3. Deploy. The configuration serves `little-explorer/index.html` at `/`.
   It skips installation and compilation and needs no environment variables.
   [Vercel static build settings](https://vercel.com/docs/builds/configure-a-build#skip-build-step)

For a local HTTP preview, run this command from the repository root and open
[localhost:8000](http://localhost:8000).

```sh
python3 -m http.server 8000 --bind 127.0.0.1 --directory little-explorer
```

On a tablet, open the deployment URL in the browser, add it to the home screen
and start any world to check the voice. Browser progress is saved separately
for each site address, so the Vercel URL starts with a fresh sticker book.

---

## Technical notes

- Single self-contained HTML file, no libraries, no network requests.
- Uses the device's built-in speech voice (English, prefers en-GB / en-ZA).
- Responsive from small phones to desktops; big touch targets; reduced-motion respected.
- Progress is stored under the browser key `littleExplorer.v1`.
