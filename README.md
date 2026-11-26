# Nabakka Mary — Portfolio (HTML and CSS)

Open `index.html` in your browser. There is nothing to install. The fonts (Lora and Caveat) load from Google Fonts, so you need to be online the first time you open it.

## Pages

- `index.html` — home page: profile, projects, design categories, certificate, contact
- `project-umpl.html`, `project-portfolio.html` — one page per project
- One gallery page per design category: `flyers.html`, `newsletters.html`, `labels.html`, `business-cards.html`, `greeting-cards.html`, `movie-covers.html`, `pull-up-banners.html`, `mockups.html`, `magazine-covers.html`

## Add a new design to a gallery

1. Put the picture in `images/designs/` (full size) and a smaller copy, about 640 pixels wide, in `images/designs/thumbs/`. Use the same file name in both.
2. In the gallery page, copy one `<figure class="shot">` block and one `<div class="lightbox">` block, then change the file names and the text.
3. Number them in order: `item-1`, `view-1`, `item-2`, `view-2`, and so on. The Previous and Next buttons in the viewer follow those numbers.

## Show a screenshot on a project card

The project cards on the home page show a drawn browser window. To use a real screenshot instead, save it in `images/` and, in `index.html`, replace the `<div class="browser" ...>` block of that project with `<img src="images/your-screenshot.jpg" alt="Screenshot of the website" />`.

## Other things you can change

- Colors and fonts: the top of `style.css` (`--pink` and `--green` are the two main colors)
- Work experience: the commented example in `index.html`
- Project links: the buttons at the top of each project page
- The name at the top writes itself out when the page opens. The small script that does this is at the bottom of `index.html`; delete it and the name simply appears.
