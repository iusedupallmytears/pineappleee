# 🍍 Pineapple

A small memorial website for Pineapple, a mottled grey and cream bird.

**22 Oct – 13 Dec 2026 · Durban, SA**

> A small bird who tilted that little head at the whole world. Pineapple was loved, and is missed.

---

## What's on the page

- **Hero:** Pineapple's name pops in letter by letter, with scattered sticker illustrations that drift as you scroll.
- **Little moments:** two short video clips in taped polaroid frames.
- **Baby photo:** a baby photo with the background removed.
- **What happened:** a short, plain account of how Pineapple died.
- **Light a candle:** each click adds a flickering candle.
- **Leave a note:** notes appear as post-its on a wall.

## Design

- **Colours:** pink and butter yellow. The background fades between them as you scroll.
- **Fonts:** Bagel Fat One (headings), Quicksand (body) and Caveat (post-its), from Google Fonts.
- **Stickers:** transparent cutouts with a white outline. Tap one and it hops and throws out hearts and sparkles.
- **Motion:** scroll-linked parallax, reveal-on-scroll, a progress bar with a tiny Pineapple riding it, and a sliding ribbon. All of it turns off for people who prefer reduced motion.
- **Theme:** works in light and dark mode.

## Files

- `index.html`: the whole site. Images and videos are embedded as base64, so this one file is enough.
- `assets/`: the cutout stickers (`s1`, `s2`, animated `c`, baby photo `p`) and the two video clips, kept separately for reuse.

## Running it

Open `index.html` in any browser.

## Notes wall

On claude.ai the notes use the Artifact runtime's shared database, which only exists there.

- On claude.ai, people with contributor access can post to the shared wall, and the owner can delete notes.
- Anywhere else (a local file or another host), notes are saved in the browser's `localStorage` on that device only. For a shared wall elsewhere you need your own backend (Firebase, Supabase, etc.).
- The candle count is always per device.

## Credits

Illustrations and photos of Pineapple belong to the owner of this page. Please don't reuse them.

*Forever small, forever loved. 💛*
