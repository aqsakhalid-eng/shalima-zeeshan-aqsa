Aqsa & Zeeshan - wedding invitation website (mobile-first)

Files
  index.html   the whole site (layout, fonts, animations, countdown and music are inside)
  assets/      images + wedding-music.mp3

Host it anywhere that serves static files (Netlify drop, GitHub Pages, Vercel, cPanel...):
upload index.html and the assets folder together, keeping the folder structure.

How it works
  - Opens on the closed envelope. Tapping the wax seal or "Click to open" (or the envelope) opens the invitation.
  - The music starts as soon as the envelope is opened, and the record says "click to pause" / "click to play".
    Once the record is scrolled past, a small record button bottom-right plays or pauses the music.
  - The couple's names wait until both are on screen, then animate in together.
  - Sections animate in as you scroll. Visitors who turn on "reduce motion" on their phone get a calm version.

Things you may want to change (all in index.html)
  - Music: assets/wedding-music.mp3 is your Alfaaz x Madhanya mashup, cut to start at 1:40 (soft fade in, fade out at
    the end, then it loops back to 1:40). 128 kbps so it loads fast on phones. Replace it with any MP3 using the same name.
  - Countdown target: the line  const TARGET = new Date('2026-12-24T00:00:00+05:00');
  - Map links: search for maps.app.goo.gl
  - Tip: adding #invite to the link (…/index.html#invite) skips the envelope and opens the invitation directly.

Note: the fonts are the exact subsets Canva embedded in the export, so they only contain the letters used on
the invite. New wording with new letters will fall back to another font.
