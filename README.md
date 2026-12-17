# Ringside

Fight camp physical preparation app for a first boxing fight. Single-file phone web app (`index.html`), offline service worker (`sw.js`), manifest and icons. Data lives in the phone's local storage under `ringside:v1`.

The program comes from the deep-research report in `~/LIFE/Training/reports/Boxing fight camp physical prep.md`, adapted for an advanced lifter who is already lean and wants upper-body muscle while leaning out:
- No intro weeks or test days; maxes come from logged sets.
- Everything counts back from the fight date: Build (heavy strength and upper size), Power, a 2-week taper, then fight week.
- Session 1 Ground Force, Session 2 Hand Speed, Sessions 3 and 4 upper size, Session 5 upper pump (extra), plus Engine, Sprints, Bag Rounds and Roadwork.
- Tracking covers estimated maxes, weekly arm, chest, shoulder and waist measurements, bodyweight trend against fight weight, and upper-body hard sets per week. A Goals tab and coach notes complete it.

Run locally: `python3 -m http.server 8792 --directory ~/Projects/ringside`
After changing index.html, bump `V` in sw.js so installed copies update.
