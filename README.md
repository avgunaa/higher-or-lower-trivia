# Higher or Lower: Absurd Edition

A single-page browser game: you get a real, weirdly specific number (like the 1,665 steps to the top of the Eiffel Tower), and you guess whether the next thing has **more** or **fewer**. Keep the streak alive. Matchups get closer the longer you last.

**Play it:** https://avgunaa.github.io/higher-or-lower-trivia/

## How it works

- 67 hand-picked items, each with a number, a fun fact shown after you answer, and a source.
- Your streak and best score are tracked. Your best score is saved in your browser.
- After a 4-answer streak, challengers are picked closer in size to the current number, and they get even closer after 10.
- Works on phones and desktop. On a keyboard, use ↑ for more and ↓ for fewer.

## Run it locally

It's one HTML file with no build step and no dependencies. Open `index.html` in a browser.

## Adding facts

Items live in the `ITEMS` array near the top of the script in `index.html`:

```js
{l:"Steps to the top of the Eiffel Tower", v:1665,
 f:"Visitors can only climb 674 of them...", s:"Eiffel Tower press kit", u:"https://..."}
```

| Field | Meaning |
|---|---|
| `l` | What's being counted (shown after "Number of…") |
| `v` | The number used for comparison |
| `d` | Optional display text, e.g. `"About 3 million"` or `"43 quintillion"` |
| `f` | Fun fact shown after the guess |
| `s` / `u` | Source name and optional link |

Tips: spread items across tiny, medium and huge numbers, and avoid numbers that change often (follower counts, populations) unless you date them.
