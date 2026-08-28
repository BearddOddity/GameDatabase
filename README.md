# Game Database

Community-contributed game metadata — genre, release year, developer,
publisher — used by [StatusForge](https://github.com/BearddOddity/StatusForge.io)
to fill in details for games it detects, and by the
[Game Database page](https://bearddoddity.github.io/gamedatabase/) on the site.

## This repository is a placeholder

The live database does not live here yet. It currently lives in the website
repo, under
[`gamedatabase/`](https://github.com/BearddOddity/BearddOddity.github.io/tree/main/gamedatabase),
because the page that renders it is served from the same GitHub Pages site and
reads the entries directly out of that folder.

This repo holds the name for a future move, when the data outgrows sitting
inside the website. **Contribute to the website repo, not to this one** — see
below.

## Contributing game data

Submissions go to
[`gamedatabase/submissions/`](https://github.com/BearddOddity/BearddOddity.github.io/tree/main/gamedatabase/submissions)
in the website repo.

1. Add a plain JSON file there — one game per file is easiest to review, though
   an array works too:

   ```json
   {
     "title": "Hollow Knight",
     "genre": "Metroidvania",
     "release_year": "2017",
     "developer": "Team Cherry",
     "publisher": "Team Cherry"
   }
   ```

   Open a pull request, or use GitHub's **Add file** button right in the folder
   if you'd rather not clone anything.

2. It gets reviewed and fact-checked.

3. Once approved, it's signed and the signed output is added to
   [`gamedatabase/entries/`](https://github.com/BearddOddity/BearddOddity.github.io/tree/main/gamedatabase/entries),
   where the page picks it up automatically.

Don't put files directly in `entries/` — the page verifies an Ed25519 signature
on every entry **client-side, in the browser**, before rendering it, and
silently skips anything that doesn't verify. Push access to the folder isn't
enough to get data onto the page, and that's deliberate: it's what keeps
"fact-checked" meaning something.

## Related

- [StatusForge.io](https://github.com/BearddOddity/StatusForge.io) — the game
  detection app this data feeds, and the home of the `metadata-signer` tool
  used to sign approved entries
- [BearddOddity.github.io](https://github.com/BearddOddity/BearddOddity.github.io)
  — the website repo, where the database currently lives
