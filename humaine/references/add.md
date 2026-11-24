# Add: 20 laws, as UI moves

A law is only worth adding when it changes something a person can see or do. Each entry gives the principle, the move, and the way it usually gets misused.

### 1. Aesthetic-usability effect
People judge a good-looking interface as easier to use, so perceived effort drops.
**Move:** spend the polish on the critical path (the form, the list, the button people press), not on the hero. Ugly on the way to the goal costs more than ugly at the door.
**Misuse:** decorating the landing page while the checkout stays default.

### 2. Law of proximity
Nearby things read as one group.
**Move:** gaps inside a group smaller than gaps between groups. This is how you group without boxes or dividers.
**Misuse:** equal gaps everywhere, which makes every item look equally related to every other.

### 3. Von Restorff effect
The one that stands out is the one remembered.
**Move:** exactly one emphasized element per view: one primary action, one accent row, one number that matters. Make the rest quiet on purpose.
**Misuse:** five highlighted cards, so nothing is highlighted.

### 4. Zeigarnik effect
Unfinished things stay in memory.
**Move:** show work where it can be resumed: "draft saved", "3 of 5 steps", a resume card on return. Make the unfinished state visible instead of hiding it.
**Misuse:** fake urgency or a progress bar that never moves. That's a dark pattern, not a memory trick.

### 5. Tesler's law
Complexity is conserved. It can only be moved, not deleted.
**Move:** absorb it into a good default and put the rest behind disclosure. The simple path is the common case; the advanced path still exists.
**Misuse:** hiding a setting someone needs with no way to reach it.

### 6. Law of Prägnanz
People reduce ambiguous shapes to the simplest form they can.
**Move:** icons and illustrations must read as a silhouette at 20px. Fewer details, one idea per mark.
**Misuse:** a detailed illustration that becomes noise at the size it's actually shown.

### 7. Serial position effect
First and last items are remembered best.
**Move:** put the two things that matter most at the start and end of a nav, list or flow. Don't bury the important action in the middle.
**Misuse:** treating position as a place to hide the things you don't want to defend.

### 8. Progressive disclosure
Essentials first, details on demand.
**Move:** one decision per step, advanced options behind a disclosure. A settings page starts with the three settings people change.
**Misuse:** hiding so much that the default path can't finish the job.

### 9. Law of common region
A shared boundary groups things.
**Move:** use one boundary where the group is real and independently actionable. A card is a promise that the thing inside is a unit.
**Misuse:** a card around everything, which turns grouping into wallpaper.

### 10. Goal-gradient effect
Motivation rises as the finish gets closer.
**Move:** make the end visible: steps left, "2 items to go", a progress display that shows distance rather than a bare bar. The last step should feel near.
**Misuse:** a progress indicator with no end, or one that resets.

### 11. Law of similarity
Things that look alike are assumed to behave alike.
**Move:** one look per function. If it isn't a button, don't style it like one. If two things do different jobs, they must not look identical.
**Misuse:** a decorative chip that looks clickable, or a link that looks like body text.

### 12. Recognition over recall
Recognizing is easier than remembering.
**Move:** show the options, recent items, saved values and the current state. Never make someone carry a code, path or number from a previous screen.
**Misuse:** a command palette with no recent list, or a confirmation screen that hides what's being confirmed.

### 13. Pareto principle
Roughly 80% of use comes from 20% of the features.
**Move:** find the few actions people actually repeat and make them the shortest path. The rest stays reachable but not in the way.
**Misuse:** optimizing the demo path and leaving the daily path long.

### 14. Occam's razor
The solution with the fewest assumptions is usually right.
**Move:** remove the extra step, option or dialog. If two screens do one job, merge them. The obvious path should be the only path most people need.
**Misuse:** cutting so much that the screen stops answering the question it was opened for.

### 15. Parkinson's law
Work expands to fill the time available.
**Move:** don't pad flows with steps, animations or confirmation screens. A short form feels fast; respect the time.
**Misuse:** making a task look faster than the thinking it actually requires.

### 16. Uniform connectedness
A visible connection beats similarity.
**Move:** when two things truly relate, connect them: one line, one shared container, one continuous alignment. Stronger than matching colors.
**Misuse:** connectors drawn between things that only look related.

### 17. Paradox of the active user
People start using the tool instead of reading the instructions.
**Move:** make the start self-evident. Inline hints, a useful empty state, sensible defaults, and nothing essential behind a tutorial.
**Misuse:** an onboarding tour that explains what the interface should have shown.

### 18. Cognitive load
Every choice, decoration and memory task costs attention.
**Move:** count the decisions per screen and cut. Chunk long forms, externalize memory (show the values), and remove decoration that competes with the content.
**Misuse:** treating "clean" as "empty", then hiding the information people came for.

### 19. Default effect
People keep the pre-selected option.
**Move:** choose the default that serves most people and is safe and reversible. Defaults are decisions, so make them deliberately.
**Misuse:** pre-checking marketing consent or the expensive plan. That's a dark pattern.

### 20. Peak-end rule
People judge an experience by its most intense moment and its end.
**Move:** design the peak (the moment the product does its job) and the ending (confirmation, success, the receipt) with the most care. Error endings stay calm and say what happens next.
**Misuse:** a beautiful first screen and a default "Success!" toast at the end.
