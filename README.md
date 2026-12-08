# InTechT Agency Website

A multi-page website for the InTechT digital agency. It introduces the team, services, and portfolio through a static HTML, CSS, and JavaScript frontend.

**Live site:** [Open the InTechT Agency Website](https://m-zaid-777.github.io/InTechT/)

## Pages and features

- Separate pages for web design, web applications, mobile development, UI/UX design, web scraping, and content writing.
- Portfolio pages for browsing work and viewing a project detail page.
- About, team, FAQ, contact, and custom 404 pages.

## Project files

- `index.html` is the homepage. Other HTML files provide the service and information pages.
- `assets/css/` contains the site styles.
- `assets/js/` contains the site scripts.
- `assets/images/` contains the page imagery.
- `assets/vendors/` contains third-party frontend libraries.

## Run it locally

From the repository folder, start a static web server with `python -m http.server 8000`, then open `http://localhost:8000`. Keep the `assets/` folder beside the HTML files.

## Hosting

This is a static site and can be served by GitHub Pages from the `main` branch and repository root. Contact forms need a separate submission service because GitHub Pages does not run server-side code.

## Known limitations

- The contact and FAQ forms point to `assets/inc/sendemail.php`, which is not included in this repository. They cannot send submissions until a handler or external form service is configured.
- Newsletter forms are placeholders and do not have a submission service configured.
- Portfolio cards all open the same `portfolio-detail.html` page. Individual project pages have yet to be added.
- Several pages reference `assets/images/favicons/site.webmanifest`, which is missing from the repository. Add the manifest or remove the unused references before relying on browser installation features.
- Pages include a Google Maps script over HTTP, which browsers can block on the HTTPS deployment. The contact page also includes a separate HTTPS map embed. The script reference needs an HTTPS update or removal if the embed is sufficient.

## License

No license file was included with the project. Review ownership and third-party asset permissions before redistributing it.
