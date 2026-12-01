# Images and videos for the presentation

The 3-minute presentation ([`../index.html`](../index.html), live at https://owiwibea.github.io/samba-eurovision-talk/) uses 14 media slots. This list suggests what goes in each one.

## How to add media for everyone

Open `index.html`, find `const IMAGES = {` near the top of the script and add one line per slot. Then commit and push `index.html`.

**Videos: YouTube links.** Pick the seconds you want with `t=` (start) and `end=` (end). That clip then loops, muted until you press **M**.

```js
"duel-r": "https://www.youtube.com/watch?v=VIDEO_ID&t=95&end=105",   // loops 1:35–1:45
opener:   "https://youtu.be/VIDEO_ID?t=1m10s&end=1m20s",               // minutes work too
```

Without `end=`, the whole video loops.

**Images: files in this folder.** Save the file here (`media/`), e.g. `p2a_1971_salgueiro.jpg`, and add:

```js
p2a: "media/p2a_1971_salgueiro.jpg",
```

**Important: YouTube only plays when the presentation is opened as a web page**, not as a file you double-click (`file://…`), because YouTube refuses embeds without a web address. Use one of these:

- the GitHub Pages link https://owiwibea.github.io/samba-eurovision-talk/ (the same one we send to the jury), or
- a local server: in this repo folder run `python -m http.server 8000` and open `http://localhost:8000/`.

Test every video on the presentation laptop before 15:30.

**To try something out first:** open the presentation, press **E** and drag a file onto a slot, or click “🔗 Link” on a slot to paste a YouTube link. This only saves it in your own browser.

## Big backgrounds

Landscape 16:9, at least 1920×1080. Text sits on the left and at the bottom, so the subject should be on the right or at the top.

| Slot ID | Scene | Suggestion | Type |
|---|---|---|---|
| `opener` | Prologue | The Sapucaí at night: wide shot of the parade, feathers, lights, crowd | **YouTube clip** (5–10 s) or photo |
| `question` | Guiding question | A float caricaturing people in power, e.g. Paraíso do Tuiuti 2018 and its "vampire president" | Photo |
| `finale` | Thank you | Confetti finale: the Sapucaí at dawn, or a Eurovision winner's moment | **YouTube clip** |

## Act II: the periods

**At the moment only one period is shown (1969–74).** The links for the other three are already in `IMAGES`, so we can switch: change `const SHOW_PERIODS = [2];` in `index.html` (0 = 1956–63 … 8 = 2019–23). Each extra period adds about 10 seconds to the talk.

One samba image (`a`, large) and one Eurovision image (`b`, small) per period, format 4:3.

| Period | Slot `…a`: Brazil / samba | Slot `…b`: Eurovision |
|---|---|---|
| `p2` 1969–74 Hard line | Salgueiro 1971 "Festa para um rei negro" | Paulo de Carvalho, "E Depois do Adeus" 1974. Tip: a YouTube clip of 5 s **with sound** (press M), the signal for the Carnation Revolution |
| `p4` 1985–91 Redemocratization | Beija-Flor 1989: the covered Christ with "Mesmo proibido, olhai por nós" | Toto Cutugno 1990, or the fall of the Berlin Wall 1989 |
| `p7` 2013–18 Polarization | Paraíso do Tuiuti 2018, or the June 2013 protests | Jamala 2016 "1944", or Conchita Wurst 2014 |
| `p8` 2019–23 Right populism | Mangueira 2019, or the empty Sapucaí in 2021 | Kalush Orchestra 2022, or Måneskin 2021 |

The slot IDs are `p2a`, `p2b`, `p4a`, `p4b`, `p7a`, `p7b`, `p8a`, `p8b`.

Which periods are shown is set in `index.html` by `const SHOW_PERIODS = [2, 4, 7, 8];` (0 = 1956–63 … 8 = 2019–23). If you swap a period, its slots are `p<number>a` and `p<number>b`.

## Act III and the cat

| Slot ID | Suggestion | Type |
|---|---|---|
| `duel-l` | A bateria in close-up: drums, hands, movement | **YouTube clip** |
| `duel-r` | The Eurovision stage with light show and pyrotechnics, or the scoreboard | **YouTube clip** |
| `cat` | Our favourite cat meme. It replaces the drawn cat on the opening slide and flips upside down on click | GIF or image |

## Tips

- **Videos:** YouTube clips of 5–15 seconds (`t=` and `end=`). Choose a stretch without a hard cut, so the loop looks smooth. If the Wi-Fi fails, a local mp4 file in this folder works the same way (`opener: "media/opener.mp4"`).
- **Sources:** Wikimedia Commons and Agência Brasil (CC BY) are good for historical photos of Brazil; credit the author. Eurovision images and videos mostly belong to the EBU. Short clips with a source credit are common in a hackathon talk, but check the terms.
- **Check the facts while searching:** the examples above (years, winners, samba schools) were put together from memory. Finding the actual picture will confirm or correct them.
