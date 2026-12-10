# Higher or Lower: Absurd Edition

A single-page browser game: you get a real, weirdly specific number (like the 1,665 steps to the top of the Eiffel Tower), and you guess whether the next thing has **more** or **fewer**. Keep the streak alive. Matchups get closer the longer you last.

**Play it:** https://avgunaa.github.io/higher-or-lower-trivia/

## How it works

- 505 hand-picked items across food, sports, music, language, the body, oceans, animals, geography, space, tech, history, games and more, each with a number, a fun fact shown after you answer, and a source.
- **Trick questions** (🃏), such as the number of bones in a shark (zero) or how long the Hundred Years' War lasted (116 years).
- **Flipped and look-alike traps** (👀): after "Earths that could fit inside Jupiter", you might get "Jupiters that could fit inside Earth". Read carefully.
- **Difficulty ramp:** matchups get closer in size as your streak grows, with occasional **wild cards** (🎲) so the game never settles into one range.
- **Share score:** copies (or opens the share sheet with) your streak plus a link to the game.
- Your streak and best score are tracked. Your best score is saved in your browser.
- Works on phones and desktop. On a keyboard, use ↑ for more and ↓ for fewer.

## Run it locally

Two static files (`index.html` and `facts.js`), no build step and no dependencies. Open `index.html` in a browser.

## Adding facts

Items live in the `ITEMS` array in `facts.js`:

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
| `t` | Optional `1` to mark a trick question |
| `g` | Optional group name. Items in the same group get paired as "read carefully" traps |
| `flip` | Optional `1` for a flipped version. Flipped items only appear right after an item from the same group |

Tips: spread items across tiny, medium and huge numbers, and avoid numbers that change often (follower counts, populations) unless you date them.
