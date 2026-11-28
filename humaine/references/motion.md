# Motion

Motion explains a change. If it answers no question (where did this come from, did that register, what caused this), cut it.

1. **Scale buttons to 0.97 on press.** 0.96–0.98 reads as tactile. Below 0.95 looks broken.
2. **Never animate from scale 0.** Start at 0.9–0.95 with an opacity fade; real objects always have a shape.
3. **Skip the delay on the next tooltip.** The first tooltip waits. Once one is open, siblings appear instantly.
4. **Origin-aware popovers.** Expand from the trigger: set `transform-origin` at the trigger's edge, with a small offset.
5. **Keep durations short.** 100–150ms hover and press, 150–250ms popover, 200–300ms modal. Exits run 20–30% faster.
6. **Don't animate key presses.** Typing and shortcuts stay instant. No motion on repeated keyboard actions.
7. **Don't animate frequent UI.** Anything triggered many times a day, or changing constantly, stays static.
8. **Hover the parent, move the child.** The container takes the hover; the child (arrow, icon, row) animates.
9. **Enlarge small tap areas.** Pad to 44×44 around small icons with a pseudo-element, and keep targets from overlapping.
10. **Ease-out to enter and exit.** Arrive briskly, settle smoothly. Never ease-in for an entrance; the slow start reads as lag.
11. **Ease-in-out for moves.** When something travels between two visible positions, ease both ends.
12. **No hover on touch.** Gate hover with `(hover: hover)`. Touch gets its own visible state.
13. **Tune custom easing.** A chosen cubic-bezier or spring beats the default `ease`; keep one family and reuse it.
14. **Blur between icons.** A brief blur (under 20px) on an icon crossfade or morph stops the swap from twitching.
15. **Chain with a stagger.** 20–40ms offsets across grouped items. Don't make the last item wait.
16. **Swap in place.** Change state where the element already sits; don't reflow the page around it.
17. **Move along arcs.** Curved paths for travel that would look mechanical in a straight line.
18. **Scale and shadow mid-air.** Lifted or dragged items rise: slightly larger, deeper shadow, then settle.
19. **Roll numbers, don't swap.** Counters roll and only the changing digits animate.
20. **Fix shaky frames.** No layout thrashing, no conflicting transitions. Animate `transform` and `opacity` only, and check the frames.
