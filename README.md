# The Nook

A cozy little shelf for audiobooks. The Nook keeps the free audiobooks I listen to from YouTube and LibriVox in one place and remembers exactly where I stopped in every book.

**Live:** https://msharpe3.github.io/The-Nook/

## Features

- **One shelf for everything** – YouTube videos, YouTube playlists (each video becomes a chapter), and free LibriVox MP3 audiobooks
- **Picks up where you left off** – saves your place in every book; "Continue listening" sits at the top
- **Real book covers** – looks up the actual cover on Open Library (then Google Books); if none is found, draws a clean typeset cover
- **Automatic chapters** – for a single long YouTube video, reads chapter timestamps from the description or top comments and splits the book into chapters
- **Ribbon bookmarks** – each cover's red ribbon grows as you get further into the book
- **Player controls** – back 15s / forward 30s, chapter skipping, scrubber, and speed from 0.75× to 2×
- **Sleep timer** – 15, 30, 45, or 60 minutes, or stop at the end of the chapter
- **Lock screen controls** – for MP3 books
- **Filters** – All, Listening, Not started, Finished
- **Sync across devices** – add books on your computer and they show up on your phone, with your place in each book (Firebase, the same project as The Archive)
- **Backup** – export and import your shelf as a JSON file

## Adding books

| Tab | What it does | Needs a key? |
|---|---|---|
| YouTube | Search YouTube for audiobooks (videos and playlists) | Yes |
| Free MP3 | Search LibriVox public-domain audiobooks on archive.org | No |
| Paste link | YouTube video or playlist, archive.org page, or direct MP3 links | Only for playlists |

## YouTube API key (one-time setup)

1. Go to [console.cloud.google.com](https://console.cloud.google.com/) and create a project.
2. In **APIs & Services → Library**, enable **YouTube Data API v3**.
3. Go to **Credentials → Create credentials → API key**.
4. Restrict the key to websites matching `https://msharpe3.github.io/*`, and to the YouTube Data API v3 only.
5. Paste it into **Settings** in the app.

The key is stored only on your device. The free quota allows about 100 searches a day.

## Listening with the screen off

- **MP3 books** keep playing in the background and when the phone is locked.
- **YouTube books** are limited by iOS. Use The Nook in a Safari tab, not from a Home Screen icon. If it pauses when you lock the phone, press play on the lock screen. YouTube Premium in the YouTube app is the only fully reliable way to keep YouTube playing in the background.

## Tech

A single `index.html` file in plain HTML, CSS, and JavaScript, with no build step and no dependencies. It's hosted on GitHub Pages. It uses the YouTube IFrame Player API, the YouTube Data API v3, and the archive.org search and metadata APIs. Your library is saved in `localStorage` and synced with Firebase Firestore (`households/thenook-<sync code>`).
