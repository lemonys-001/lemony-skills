# Implementation details

Small things that decide whether the screen feels built or generated. Each is cheap and easy to skip.

1. **Disable on submit.** Disable the button and set `aria-busy` while a form or request is in flight, so a double click can't send twice. Keep the label readable ("Saving…", not a bare spinner), and re-enable on error so the person can retry.
2. **Bigger hit areas.** Pad the target or use a pseudo-element so buttons, links and icons reach 44×44. Never shrink the visible element to hit the size; grow the target around it, and keep targets from overlapping.
3. **No theme flash.** Resolve the theme before first paint: an inline script in `<head>` that reads the stored preference, plus a `prefers-color-scheme` fallback. Never render light, then swap to dark.
4. **Image aspect ratios.** Set `aspect-ratio` or width and height attributes so space is reserved. No layout shift, no stretched photos.
5. **Enter to submit.** Use a real `<form>` so Enter works inside inputs. Don't swallow the key, and leave Enter alone in a `<textarea>`.
6. **Scroll margin.** Give anchors `scroll-margin-top` equal to the fixed header's height, or the heading lands underneath it.
7. **Validate on blur.** Check a field when the person leaves it, not on every keystroke. Keep the message until the field is valid, and don't re-scold while they're fixing it.
8. **Error states.** Say what failed, why, and how to fix it, next to the field. Use `aria-live` for messages, an icon plus text (never color alone), and keep what was typed.
9. **Pause toasts on hover.** Toasts stop their timer on hover and on focus, so they can be read and clicked. Anything time-limited also needs a way to dismiss or extend it.
10. **Open Graph images.** Set `og:image` (1200×630), `og:title` and `og:description` with absolute URLs, and a `twitter:card`. Check the preview renders, or shared links show a blank box.
