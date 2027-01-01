# Yu Kuei the Analyst

My portfolio website, served by GitHub Pages at https://yukueiw.github.io. It is plain HTML and CSS with no build step.

- `index.html`: homepage
- `projects/`: one page per project
- `newsletter/`: Said & Done, one page per issue plus the list of all issues
- `images/`: covers and charts
- `images/logo.svg`: header logo, Barlow Condensed SemiBold in the same box as the Said & Done logo
- `styles.css`: fonts, colors and phone layout shared by every page
- When `styles.css` changes, change the `?v=` value in its link on every page, so browsers don't pair a new page with the old saved stylesheet
- `craps.html`: dice game simulator from the earlier version of this site
- `sitemap.xml`: list of the site's pages for Google Search Console
- `.nojekyll`: tells GitHub Pages to serve the files as they are

Every page except `craps.html` carries the Google Analytics tag. Copy it from the top of an existing page when adding a new one.

## Page addresses

Each page has one main address, so Google and Google Analytics don't count it twice.

- Link to folders, not their `index.html`: use `./`, `../`, `../#work` or `newsletter/`.
- Every page except `craps.html` has a canonical tag after its description, with its full address. The homepage uses `https://yukueiw.github.io/` and the newsletter list uses `https://yukueiw.github.io/newsletter/`. Every other page keeps its `.html`.
- When a page is added, add its canonical address to `sitemap.xml`. `craps.html` is left out on purpose.

## Homepage Writing section

It has one row per type of writing, and each row shows only the latest piece. To publish a newsletter issue, update the link, headline and date between the `latest-issue` comments in `index.html`, and add the issue to `newsletter/index.html` and `sitemap.xml`. Don't add a separate newsletter section to the homepage.
