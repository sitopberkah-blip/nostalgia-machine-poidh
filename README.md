# 🕰️ Internet Time Machine

Pick a year and travel back in time to experience the internet as it existed then: the sites, the memes, the games, the look and feel.

**Travel for free (no sign-up):** https://sitopberkah-blip.github.io/nostalgia-machine-poidh/

Built for the POIDH bounty
**[🏆 “Build an internet nostalgia machine” — poidh.xyz/base/bounty/1585](https://poidh.xyz/base/bounty/1585)**

## How it plays

- 8 eras, from 1993 (the web wakes up) to 2020 (the internet moves in).
- Every era restyles the whole page to match its time — 1993 plain text, 1999 GeoCities glitter, 2007 glossy Web 2.0, 2020 dark mode.
- Each era lists the top sites & services, the memes & moments, and the games people were playing — plus one "did you know" fact with sources.
- A counter tracks how many eras you've visited; visit all 8 and you're a certified time traveller.

## Why

The internet changed faster than any medium in history, and most of it is already gone — GeoCities deleted, Flash dead, whole eras of culture surviving only in screenshots. This machine makes people feel genuinely nostalgic while helping younger generations discover what the web was like before their time.

## Tech

- Single static page (`index.html`, no build step, no dependencies, no tracking).
- 8 hand-written eras with sourced historical facts.
- Open Graph image (`og.png`, 1200×630) references the POIDH bounty.

## Sources

Wikipedia, CERN (info.cern.ch), the Internet Archive (archive.org), ITU, Britannica — cited per era in the app's "did you know" facts.

## Run locally

Just open `index.html` in a browser, or serve it:

```bash
python3 -m http.server
```

MIT licensed.
