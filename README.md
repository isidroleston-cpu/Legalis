# Legalis

A free accident/injury information directory. **Not a law firm** — every
page makes that explicit. Built with Eleventy (a static site generator) and
Decap CMS for non-technical content editing, meant to be hosted on Netlify.

## What's in here

```
src/
  _includes/
    layouts/       base.njk (site shell), topic.njk, post.njk
    partials/       header.njk, footer.njk (nav, phone CTA, disclaimer)
  _data/
    site.json        phone number, nav, homepage topic list — edit this
                      directly, or via the CMS at /admin
  css/styles.css      the entire design system (colors, type, components)
  js/main.js          just the mobile-nav toggle — no framework
  topics/             one .md file per accident type (car-accidents.md, etc.)
  blog/posts/         resource articles
  index.njk, about.njk, contact.njk, faq.njk,
  disclaimer.njk, privacy.njk, terms.njk
admin/
  index.html, config.yml   Decap CMS — the non-technical editing UI
netlify.toml
```

## Run it locally

```
npm install
npm start        # serves at http://localhost:8080 with live reload
npm run build     # builds the static site into _site/
```

## Deploy to Netlify

1. Push this project to a GitHub repo.
2. In Netlify: **Add new site → Import an existing project**, connect the repo.
3. Build command: `npm run build` — Publish directory: `_site` (already set
   in `netlify.toml`, Netlify should detect it automatically).
4. Deploy.

## Turning on the CMS (so you can edit content without touching code)

The `/admin` panel (Decap CMS) is already wired into the build. To activate it:

1. In your Netlify site dashboard: **Site configuration → Identity → Enable Identity.**
2. Under Identity settings, set registration to **Invite only**, and enable
   the **Git Gateway** service (Identity → Services → Git Gateway).
3. Invite yourself (and anyone else who'll edit content) as a user under
   Identity → Invite users.
4. Visit `yoursite.com/admin`, accept the email invite, set a password, and
   log in. From there you can edit topic pages, blog posts, and the site's
   phone number / nav / homepage topic list — all through a form UI, no
   code required. Changes are committed to GitHub and trigger a new deploy
   automatically.

## Turning on the contact form

The `/contact` page form is already written for **Netlify Forms** — no
backend needed. Once deployed, submissions will show up automatically under
**Site configuration → Forms** in your Netlify dashboard. You can turn on
email notifications for new submissions there too.

## Swapping in your real brand

Every color in the site lives in one place: the `:root` block at the top of
`src/css/styles.css`. Update the hex values there (and drop a real logo file
into `src/images/` and reference it in `src/_includes/partials/header.njk`)
and the whole site updates — no other file needs to change.

## Before you launch

- Have a licensed attorney in your jurisdiction review `disclaimer.njk`,
  `privacy.njk`, and `terms.njk` — these are solid generic templates, not a
  substitute for jurisdiction-specific legal review (attorney advertising
  rules vary by state).
- Update `src/_data/site.json` → `url` and `email`, and the placeholder
  domain in `robots.txt`, to your real domain once you have one.
- Add real analytics if you want traffic data (see the note in `privacy.njk`).

## Adding a new topic page or blog post

Either use the CMS (`/admin`) once it's set up, or add a new `.md` file
directly to `src/topics/` or `src/blog/posts/` — copy the front matter
pattern from an existing file. The page shell, disclaimer, and CTA are
handled automatically by the shared layout.
