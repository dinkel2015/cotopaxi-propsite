# Uphill — cotopaxipodcast.com

Pitch site for **Cotopaxi**, built by Launch Pod Media. Single static page, no
build step, no dependencies. Packaged 2026-08-13.

## Deploy

Drop the folder on Vercel as a static project (no framework preset, no build
command, output = the folder itself). `vercel.json` only sets `cleanUrls` and
`trailingSlash`. Then point `cotopaxipodcast.com` at it.

```bash
vercel --prod
```

## What's in here

```
index.html                 the whole page — CSS, JS and every image inline
assets/trailer.mp3         "07282026_v1_Cotopaxi Trailer Sample.mp3", 2:40
                           — the only file index.html still loads from disk
assets/cover.jpg           880×880 source for the embedded cover art
assets/cover-thumb.jpg     240×240 source for the embedded episode thumbnail
assets/cover-master.png    1254×1254 supplied cover, kept for re-exports
assets/lpm-logo-white.png  Launch Pod Media mark, source for the embedded copy
assets/favicon.svg         sunrise-and-ridge mark, square corners
robots.txt                 Disallow: / — DELETE THIS AT PUBLIC LAUNCH
vercel.json
```

**The images are embedded in the HTML as data URIs**, not linked. Open
`index.html` any way you like — double-click it, mail it to yourself, drop it in
a viewer that copies the file somewhere else — and the art still shows. Only the
MP3 is loaded from `assets/`, because a 6.4 MB file has no business inside an
HTML document. The files under `assets/` are still the masters: re-export from
them and re-embed if the art changes. `assets/cover.jpg` also has to stay put
because the Open Graph tags point at `https://cotopaxipodcast.com/assets/cover.jpg`
for link previews.

The artwork is embedded once each and reused: the cover sits in a `--cover`
custom property used by both the hero card and the trailer card, and the episode
thumbnail is one CSS background shared by all six rows.

## Things to check before it goes to Cotopaxi

1. **The trailer and the Content Brief describe two different shows — read the
   page with that in mind.** The researched brief proposes a narrative-interview
   series (Davis Smith, the Del Día line, the Ecuador partners). The audio John
   actually produced is a short, practical, host-led episode: *How to Be a
   Better Guest When You Travel*. Rather than quietly rewrite the slate, the page
   carries both: the five brief episodes are the season, and the recorded episode
   sits above them as a **sample episode in a field-guide format** that shows how
   the show sounds between interviews. If you'd rather pitch one format only,
   the sample-episode row and the last row of the integration table come out
   cleanly, and nothing else has to move.

2. **The show open in the script has two alternate takes.** The document opens
   with "Welcome to Gear for Good, a podcast from Cotopaxi…" and then
   immediately with "Welcome to Uphill, a podcast from Cotopaxi about adventure,
   responsible travel…". The page quotes the **Uphill** version, in the hero and
   in Leg 01, on the assumption that's the take in the mix. Give the first
   fifteen seconds of the file a listen — if the mix kept the "Gear for Good"
   line instead, the hero quote and Leg 01 need to change to match, and the show
   may need renaming.

3. **The CEO copy is quoted, not summarised.** Unlike the Domo build, we had the
   script this time, so every quotation in the trailer band is verbatim from
   `COTOPAXI PODCAST SAMPLE.docx` — the "more than an outdoor gear company" pull
   quote, the four things he asks for, the "here's a taste" line. Nothing about
   his message is invented. What the page deliberately does **not** state is
   *when* he speaks or for how long: without transcription tooling here, the only
   verified fact is the order (open → John → sample episode), and that's all the
   copy claims.

4. **Calendly.** Both CTAs — "Just get the DNS" and "This is awesome, let's
   meet" — appear directly under the hero and again in the Subscribe band, and
   all four point at `https://calendly.com/dinkel`. Swap if that's not the right
   booking link.

5. **Runtime is 2:40**, counted from the MP3's own frame headers (6,705 MPEG
   frames at 48 kHz, 320 kbps CBR) and confirmed against the browser's reported
   `audio.duration` of 160.92s. It appears in the hero CTA, the trailer stamp,
   the player and the track line.

6. **Episode dates and durations** are `TBD` placeholders. The Content Brief has
   no schedule.

7. **Subscribe links** are dashed "pending" chips, not links. The show isn't on
   any platform yet.

8. **robots.txt blocks all indexing.** Delete it when Cotopaxi is happy for the
   page to be public.

## Design provenance

Every color, the font stack, the button spec, the nav order and the footer
groups come verbatim from the Structural Spec in `Cotopaxi_Style_Brief.txt` /
`Cotopaxi_values.txt` (computed on cotopaxi.com, 2026-08-06): white canvas,
rgb(242,242,242) bands, rgb(37,40,42) footer and body type, the rust
rgb(208,106,67) announcement bar, the functional blue rgb(56,92,173) primary
button, and **border-radius 0px on every button on the page**. Headlines use the
spec's own 800 weight and 2.4px letter-spacing.

Anything the style research could not observe — hover states, the focus ring,
the trailer band's contour drift and sunrise glow, the episode thumbnail crop —
is tagged `/* Inferred */` in the source.

Two sections are anchored to artwork rather than to cotopaxi.com:

- **The hero** is a sunrise over layered ridges, drawn as inline SVG in the
  cover art's palette — sand sky, gold sun, teal / crimson / burnt-orange /
  gold ranges, a dotted trail and a climber on it. It keeps the Style Brief's
  hero pattern (full-bleed image, bottom-left text block, one outline CTA) but
  runs bright rather than dark, and being vector it stays sharp at any width and
  costs nothing to load. A light scrim washes the ridges back toward the sand
  canvas under the text block so the ink type holds contrast at every breakpoint.
  If you'd rather drop in the bright key art you sent in chat, save the file into
  `assets/` and it can replace the SVG — the SVG is a stand-in for artwork we
  didn't have on disk, not a preference.
- **The trailer band** is built from colors sampled off the cover art: sand
  rgb(245,218,165), teal rgb(29,119,120), gold rgb(234,142,14), crimson
  rgb(221,37,69) and burnt orange rgb(221,101,40). That last one lands within a
  few points of the brand rust already in the Structural Spec, which is why the
  two systems sit together rather than fighting.

Montserrat is pulled from Google Fonts so the page renders with a geometric sans
of the right weight off a clean machine; the declared stacks still name Mont and
Gotham first, so on Cotopaxi's own infrastructure the licensed faces win.

## The player

Custom UI over a native `<audio>` element, progressively enhanced — if JS fails,
the browser's own controls stay visible and the file still plays.

The scrubber is not a waveform. For a show called *Uphill* it's an **elevation
profile**: a ridge that climbs from left to right, drawn once from a
deterministic function into an SVG with `preserveAspectRatio="none"`, so it
stretches to any card width with no resize handler and nothing that can
overflow. As the file plays, the climbed portion fills through the cover art's
own palette — teal at the trailhead, crimson and burnt orange up the middle,
gold at the summit — and a climber walks the ridge with a drop line to the
valley floor. A flag marks the end of the file. Keyboard: space/enter to play,
arrows to scrub, home/end to jump. While audio is playing the sunrise behind the
band brightens and the climber takes a step; both stop under
`prefers-reduced-motion`.

Episode-row play buttons have no audio of their own — they scroll to the trailer
and start it. That's honest for the sample-episode row, which really is in that
file.

One local-preview note: `python -m http.server` doesn't serve HTTP range
requests, so seeking looks broken when you preview from it. Vercel serves ranges
and the scrubber works normally there.
