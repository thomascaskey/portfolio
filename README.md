# portfolio

A portfolio of my work 📱 — an interactive pixel-art Amsterdam canal at night.

- Six of the 8 canal houses open a project card, most with a shopfront for the app: RNZ record shop, 2degrees phone shop, TVNZ newsagent, Sharesies exchange (after the Beurs van Berlage) and the Goodnotes school past the bridge.
- The houseboat is the professional About Me, the kiwi statue the personal one, and the clock tower has contact details.

- `quick.html` is a plain one-page version for recruiters in a hurry, opened from the "In a hurry? Quick view" plaque in the top-left corner. It reads the same `data/` files, so there is nothing extra to keep up to date.
- The canal has four seasons: autumn rain, winter with snow and Christmas lights, spring with tulips and blossom, and long summer evenings with boats on the water.

## Seasons

Visitors change the season by clicking the moon or pressing `S`, and the browser remembers their choice until the calendar moves on to the next season. Add `?season=winter`, `?season=spring`, `?season=summer` or `?season=autumn` to any address to link to a season, such as `/sharesies?season=winter`.

First-time visitors see the season that matches their date: winter from December, spring from March, summer from June and autumn from September. Each season's colours, sky and weather are in `SEASONS` in the same file.

## Preview locally

Serve this directory with an HTTP server, for example:

```sh
npx --yes http-server . -p 8080 -c-1
```

Open [localhost:8080](http://localhost:8080). Opening `index.html` directly as a file cannot load the JSON because of browser restrictions. The deployed site loads the same files without any build step.

## Edit content

All card content lives in `data/`; edit a JSON file, save it, and refresh the browser. Content is fetched on each page load without using the browser's cached copy.

| File | Content |
| --- | --- |
| `data/projects.json` | Project cards, ordered by canal house from left to right |
| `data/about.json` | Professional biography, facts, skills, experience, and links |
| `data/personal.json` | Personal biography, photos, facts, interests, and links |
| `data/contact.json` | Contact details and closing note |

Use double quotes and no comments or trailing commas. Arrays can contain as many paragraphs, skills, facts, experience entries, photos, or links as you need. Use `[]` to empty a list. The page shows a loading error if a file is missing, invalid JSON, or has an invalid list format.

### Projects

Each project has `title`, `label` (short house label), `slug` (URL), `kind`, `year`, `accent` (CSS color), `tagline`, `summary`, `role`, `platform`, `facts`, `screens`, `stack`, `links`, and `placeholder`. `facts` is an optional list of `["Label", "Value"]` pairs for results, dates and awards, shown under the role and platform. Use an even number to fill both columns. `screens` is an optional list of `["Image path or URL", "Description"]` pairs shown in the card's phone frames, best as three portrait iPhone screenshots. A landscape picture, such as an iPad shown on a background, is cropped to a portrait tile around its middle. Local paths, such as `shots/rnz-1.jpg`, are relative to the page directory. Leave it out or use `[]` to keep the drawn placeholder phones.

There are eight houses and six project entries. The two houses marked `home: true` in the `HOUSES` list in `index.html` are plain neighbours with no card. Replace the first "Coming soon" entry to feature another project, keeping its position in the array. To add another project, remove `home: true` from one of those houses, add its entry at the matching position, and update the count check in `validateContent`. Set `placeholder` to `false` when its content is ready.

Keep slugs unique, using lowercase letters, numbers, and hyphens. `about`, `personal`, `contact` and `quick` are reserved. Keep an existing slug to preserve shared links. Link entries are `["Button label", "URL"]`; the first link is the primary button. A URL of `"#"` creates an inactive placeholder button.

```json
"stack": ["Swift", "SwiftUI", "Accessibility"],
"links": [
  ["App Store", "https://apps.apple.com/example"],
  ["Case study", "https://example.com/project"]
]
```

This is a fragment to copy into a project object, not a complete JSON file.

### About and personal

`about.json` contains `name`, `greeting`, `role`, `tagline`, `bio`, `facts`, `skills`, `experience`, `links`, and `accent`. `personal.json` contains `title`, `tagline`, `bio`, `photos`, `facts`, `interests`, `links`, `accent`, and `placeholder`.

- `bio`: an array of paragraph strings.
- `facts`: `["Label", "Value"]` pairs.
- `skills` / `interests`: arrays of strings.
- `experience`: `["Date range", "Role", "Company", "Details"]` entries, newest first. The details text is optional.
- `photos`: `["Image URL or path", "Caption"]` pairs. An empty image path keeps a placeholder frame. Local paths, such as `photos/amsterdam.jpg`, are relative to the page directory; add the image there too.
- `links`: `["Button label", "URL"]` pairs.
- `placeholder`: set to `false` to hide the editing reminder (optional for professional About Me).

### Contact

`contact.json` contains `title`, `tagline`, `rows`, `note`, and `accent`. Each row is `["Label", "Visible text", "Link"]`:

```json
"rows": [
  ["Email", "you@example.com", "mailto:you@example.com"],
  ["Location", "Amsterdam, Netherlands", ""],
  ["LinkedIn", "Your profile", "https://www.linkedin.com/in/your-profile/"]
]
```

A `mailto:` link adds a Copy button and an Email me button. An empty link is plain text; `"#"` makes a grey placeholder row. Use an empty `note` to hide the closing note.

## Links

Every card has its own address: `/rnz`, `/2degrees`, `/tvnz`, `/sharesies`, `/goodnotes`, `/coming-soon-1`, plus `/about`, `/personal` and `/contact`. Opening a link opens that card, and opening, switching or closing cards updates the address, so the back button works. On GitHub Pages, `404.html` sends a direct visit like `/portfolio/sharesies` back to the page. Include the `data/` directory when deploying. Local servers without the GitHub Pages redirect can open cards using `/?p=sharesies` or `/#sharesies`.

## Sharing picture

`share.png` is the picture chat apps and social sites show when someone shares a link to the site. It is a 1280×672 shot of the canal. The `og:image` tag in `index.html` points to it by its full address, `https://thomascaskey.github.io/portfolio/share.png`, so update that tag if the site moves. Sites keep an old picture for a while; give a new one a new file name to show it right away.
