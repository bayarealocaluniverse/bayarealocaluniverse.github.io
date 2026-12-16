# Bay Area Local Universe Meeting

Open `index.html` in a browser. This site works offline, uses no JavaScript, and requires no build step. The stylized spiral galaxy, satellite galaxies, and orbital arcs in `assets/sky.svg` are schematic.

## Edit the meeting

- Edit the date, venue, RSVP instructions, sessions, invitees, and committees in `index.html`. Update the page `<title>`, `<meta name="description">`, and Open Graph tags in `<head>` as well. All paths are relative, so the site works at a GitHub Pages repository URL or a custom domain.
- Keep the calendar link and `meeting.ics` in sync. This edition uses an all-day hold (its `DTEND` is the following day). If you add exact hours, include the `America/Los_Angeles` time zone and test the file in a calendar app.
- The stylesheet, emblem (`mark.svg`), Golden Gate illustration (`bay.svg`), and celestial illustration (`sky.svg`) live under `assets/`.

## Start a new year

1. Before updating the home page, create a folder named for the outgoing year (e.g., `2027/`) and copy `index.html`, `meeting.ics`, and `assets/` into it so the archived edition remains self-contained.
2. Update the top-level files for the new year (including the year in the header, `<title>`, Open Graph tags, calendar download filename, `<time datetime="...">`, and `meeting.ics` with a fresh `UID` and `DTSTAMP`).
3. Add a link to the previous meeting in the new footer (e.g., `<a href="2027/index.html">2027</a>`). Keep earlier year links on the new home page, and prefix sibling-year links inside archived pages with `../`.
4. Open both pages locally, verify all links and the calendar file, and commit to GitHub.

## GitHub Pages

Keep the top-level `index.html`, `meeting.ics`, `assets/`, and `.nojekyll` in the root of your publishing branch. See [GitHub's publishing source guide](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site) when you are ready to publish. Note that a public GitHub Pages site makes listed names visible to anyone, even though attendance is by invitation.
