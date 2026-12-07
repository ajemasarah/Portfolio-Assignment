# The Hero's Group Portfolio

A responsive three-page portfolio for The Hero's, a group of eight Information Technology students. It introduces the team, lists all group members, describes shared learning goals, and includes a contact form.

## Files

- `index.html` — Home page and group introduction.
- `about.html` — Group story, member registration numbers, skills, and shared goals.
- `contact.html` — Group contact form and information.
- `css/style.css` — Shared styling and mobile layouts.
- `assets/friendly-student.png` — Student illustration used on the Home and About pages.

## Open the website

Open `index.html` in a web browser. Keep the HTML files, `css` folder, and `assets` folder together.

## Deploy to Vercel

This is a static HTML/CSS site, so it does not need a build command, dependencies, or a Vercel configuration file.

1. Push this repository to GitHub.
2. In Vercel, choose **Add New → Project** and import the `Portfolio-Assignment` GitHub repository.
3. Use the repository root (`./`) as the project root and select **Other** as the framework preset.
4. Leave the install and build commands blank. Set the output directory to `.`.
5. Choose **Deploy**. Vercel will publish `index.html` and the linked pages, stylesheet, and image assets.

## Customize

Update the group details and member information in `about.html` if anything changes. The contact form uses a `mailto:` action; add the group's email address to the action in `contact.html` before publishing. The form opens the visitor's email app and does not store messages on a server.

Replace `assets/friendly-student.png` to use a different group image, and update its `alt` text to describe the image.
