<div align="center">

<img src="logo.svg" width="96" alt="Ezhudhu logo: a feather pen">

# எழுது · Ezhudhu

**Type Tamil using English letters.**

### [Open the app →](https://ahprasandh.github.io/ezhudhu/)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/typing-dark.jpg">
  <img src="docs/typing-light.jpg" width="820" alt="Typing nanba shows a list of Tamil suggestions, with நண்பா highlighted">
</picture>

</div>

## Type, and it becomes Tamil

Spell a word the way it sounds and press <kbd>Space</kbd>.

| Key | What it does |
|:---:|---|
| <kbd>Space</kbd> | Accept the highlighted word |
| <kbd>↑</kbd> <kbd>↓</kbd> or <kbd>1</kbd>–<kbd>6</kbd> | Choose another word |
| <kbd>Esc</kbd> | Keep the English word |

## Click a word to change it

Wrong spelling, or want it back in English? Click the word and pick another.

<img src="docs/click-word.jpg" width="820" alt="Clicking மீட்டிங் shows other spellings, ending with the original English word, meeting">

## Paste a whole message

Everything converts at once. Links, email addresses and numbers stay as they are.

<img src="docs/paste.svg" width="820" alt="vanakkam nanba, eppadi irukkinga? becomes வணக்கம் நண்பா, எப்படி இருக்கீங்க? and the link is unchanged">

## How it works

<img src="docs/how-it-works.svg" width="820" alt="You type vanakkam, Google suggests Tamil words, you choose one, and the text is swapped. If Google can't be reached, simple letter rules inside the page take over.">

> **Privacy:** the words you type or paste are sent to Google Input Tools for conversion, so avoid confidential text.
> This is not an official public Google API, so it could change or stop working.

## Run it yourself

It's one HTML page with nothing to install. Download this repository and open `index.html`.

| File | Purpose |
|---|---|
| `index.html` | The whole app |
| `logo.svg`, `apple-touch-icon.png` | Logo and icons |
| `docs/` | Pictures for this page |

## Put your own copy online

GitHub Pages can host it for free:

1. Fork this repository.
2. In your fork, open **Settings → Pages**.
3. Under **Source**, choose **Deploy from a branch**.
4. Pick `main` and `/ (root)`, then **Save**.

After a few minutes it's live at `https://YOUR-USERNAME.github.io/ezhudhu/`. Every push to `main` updates it.
