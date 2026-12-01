# The World Upside Down: samba-enredo and Eurovision, 1956–2023

A 3-minute presentation from Hackathon Graz 2026. It asks whether the words of Bakhtin's carnival change meaning across nine political periods, in Rio's samba-enredo and in the Eurovision Song Contest.

**Open the presentation:** https://owiwibea.github.io/samba-eurovision-talk/

## Controls

| Key | Action |
|---|---|
| → or Space | next |
| ← | back |
| F | fullscreen |
| N | speaker notes and timer |
| M | sound on/off for videos |
| E | show the media slots |
| ? | help |

## What is in this repository

Only the presentation: `index.html` and the guide to its images and videos in [`media/`](media/README.md).

The analysis itself (two notebooks, one per corpus) is in a separate, private repository, because it contains the full samba-enredo lyrics. The presentation shows the results of those notebooks but no lyrics beyond a few words of quotation.

## Data and methods in one paragraph

100 words in 10 families (five after Bakhtin's carnival theory, five about society) are tracked across nine political periods in 900 samba-enredos and 1,716 Eurovision entries (English translations; the Eurovision lyrics are the public dataset [tsterbak/eurovision-lyrics-1956-2023](https://huggingface.co/datasets/tsterbak/eurovision-lyrics-1956-2023)). Method A groups every use of a word into usages with BERT; method B compares word vectors per period (compass Word2Vec). Both use song-level permutation tests with Benjamini-Hochberg correction. The presentation's "Limits" slide says what this check cannot show.
