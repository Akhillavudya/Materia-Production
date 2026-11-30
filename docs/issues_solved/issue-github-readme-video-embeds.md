# Issue — tutorial videos render as empty players on GitHub

## Symptom

`docs/tutorial/clips/README.md` contained 19 embeds of the form

```html
<video src="clip-06-make-supercell.mp4" controls width="720"></video>
```

They play correctly in the VS Code Markdown preview, which is where they were written and
checked. On github.com the same file renders **19 empty boxes** — no player, no poster
frame, no error. The clips are fine; nothing about the mp4 files is wrong.

## Root cause

Two separate GitHub behaviours stack on top of each other:

1. **Markdown is sanitized.** GitHub runs rendered Markdown through an HTML allowlist.
   `<video>` survives only when its `src` points at GitHub's own attachment host
   (`github.com/user-attachments/assets/…`, historically
   `user-images.githubusercontent.com`). A `src` pointing anywhere else — a relative
   repository path, or a `raw.githubusercontent.com` URL — gets the element stripped.

2. **Relative paths are rewritten for blobs, not media.** A relative link inside a rendered
   README resolves to a `/blob/<branch>/<path>` URL, which serves an HTML page, not the
   video stream. Even without the sanitizer, the browser would have nothing playable to
   load.

The mistake underneath both: **the preview environment was not the publish environment.**
VS Code renders Markdown with a permissive HTML pipeline, so a local preview can never
confirm that something will render on GitHub.

## How we fixed it

Replaced every `<video>` tag with a **poster-frame thumbnail that links to the mp4**:

```markdown
[<img src="../../media/thumbs/thumb-clip-06-make-supercell.jpg" width="640">](clip-06-make-supercell.mp4)
```

This renders everywhere — github.com, the mobile app, VS Code, any Markdown viewer — and
one click lands on GitHub's blob viewer, which *does* play mp4 files. The thumbnails were
generated from the clips themselves (frame at 72 % of each clip's duration, with a play
badge composited on) using the ffmpeg binary bundled with the `imageio_ffmpeg` package, so
no system ffmpeg install was required.

**The one way to get true inline players**, documented in the root README as an optional
follow-up: open the README in the github.com web editor and drag the mp4 into it. GitHub
uploads the file and substitutes a `user-attachments` URL, which *is* on the sanitizer
allowlist. There is no API or CLI equivalent — it must be done by hand in the browser.
Limits are 10 MB per video on a free plan, 100 MB on a paid plan; every clip here is under
3.5 MB, and all are H.264, the most broadly supported codec.

## Files changed

| File | Change |
|---|---|
| `README.md` | New: full project README with screenshots, clip thumbnails, architecture, validation |
| `docs/tutorial/README.md` | New: tutorial hub linking write-ups, gallery and shooting script |
| `docs/tutorial/clips/README.md` | 19 `<video>` tags → thumbnail links; added an explanatory note |
| `docs/media/` | New: 14 screenshots, 19 thumbnails, hero GIF, 4 result plots, 5 figures |

## How to verify

1. Push the branch and open `docs/tutorial/clips/README.md` **on github.com** (not in the
   editor preview). Every entry shows a poster frame with a play badge.
2. Click one. GitHub's blob viewer opens and the clip plays.
3. Confirm no `<video>` tags remain outside the explanatory note:
   ```bash
   grep -rn '<video' docs/ README.md
   ```
4. Confirm no broken image paths:
   ```bash
   grep -oE '\(docs/media/[^)]+\)|src="[^"]*media/[^"]+"' README.md \
     | grep -oE 'docs/media/[^")]+' | sort -u | while read -r f; do
       [ -f "$f" ] || echo "MISSING $f"; done
   ```

## Lesson

**Preview in the environment that will publish it.** A Markdown file is not portable the
way it looks portable — every host runs its own sanitizer, and the strictest one in your
publishing chain is the one that defines what you can write. When a format degrades
silently (an empty box rather than an error), assume it is being stripped, and reach for
the construct with the widest support — here, a linked image, which no sanitizer removes.
