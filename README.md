# 👋 hi.naswih.com

A small chat-style page that introduces **Naswih**, an IT Support Engineer focused on networking, based in Oman.

Live at [hi.naswih.com](https://hi.naswih.com) · Portfolio at [naswih.com](https://naswih.com)

## Features

- Messages arrive one at a time with a typing indicator
- Tap, click or press a key to show everything at once
- Light and dark mode that follow your device
- Greeting that changes with your local time
- Respects reduced-motion settings, with a fallback when JavaScript is off

## Stack

- HTML, CSS and vanilla JavaScript, with no build step
- [Anime.js](https://animejs.com/) for the animations
- Hosted on [Vercel](https://vercel.com/) with Web Analytics

## Structure

| File | Purpose |
|---|---|
| `index.html` | Page, link-preview details and no-JavaScript fallback |
| `css/styles.css` | Themes and chat bubbles |
| `js/scripts.js` | The messages and their animation. Edit the `messages` list to change the text |
| `vercel.json` | Deployment settings |

## Run it locally

```bash
python3 -m http.server
```

Then open `http://localhost:8000`.

## Credits

Original design and animation concept by [Julian Garnier](https://github.com/juliangarnier) ([CC BY-NC 4.0](http://creativecommons.org/licenses/by-nc/4.0/)).
