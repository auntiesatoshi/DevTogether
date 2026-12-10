# DevTogether

A dating site that introduces people to developers, and fixes the "shy guy in a hoodie" stereotype along the way.
In DevTogether language, a like is a **pull request** and a match is a **merge**.

## Features

- **Swipe deck**: browse dev profiles, drag right (or tap the heart) to send a pull request, left to pass
- **Pull request message**: add a short message with each like, with icebreaker suggestions
- **Match quiz**: six questions that tell you your type (Frontend Romantic, Backend Rock, DevOps Adventurer, Full-Stack Partner) and which devs fit
- **My pull requests**: everyone you've liked and what you said
- **Join form**: sign up as someone looking to meet a dev, or as a dev (18+ only)
- Light and dark mode, works on phone and desktop

## Project structure

```
index.html      the whole site (HTML, CSS, JS)
images/         dev profile photos
```

## Edit the dev profiles

Open `index.html` and find the `DEVS` list near the top of the `<script>`:

```js
{id:'dev1', photo:'images/dev1.jpg', name:'Dev 1', age:null, role:'Developer', bio:'', type:null},
```

Fill in `name`, `age`, `role`, `bio` and `type` (`"frontend"`, `"backend"`, `"devops"` or `"fullstack"`).
To add a dev, put a photo in `images/` and add one more line.

## Run it

No build step. Open `index.html` in a browser, or host it with GitHub Pages
(Settings → Pages → Deploy from branch → `main` / root).

## Current limitations (prototype)

Data (likes, messages, sign-ups) is saved in the visitor's own browser (`localStorage`), so devs don't receive the messages yet.
All storage goes through the small `store` object in `index.html`; swap it for a real backend
(e.g. Supabase or Firebase) to add accounts, real two-way matching and chat.

## Privacy

All devs pictured agreed to have their photos on this site. Remove a photo by deleting it from `images/` and its line in `DEVS`.
