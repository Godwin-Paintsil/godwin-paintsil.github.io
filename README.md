# Godwin Paintsil: Teaching, Research & Open Resources: site editing guide

This folder is a complete website. Every page is a plain text file written in **Markdown** (the `.qmd` files). You edit text, save, and the site rebuilds itself.

The site is built with **[Quarto](https://quarto.org)**, a free, open-source publishing tool widely used by teachers and researchers. It was chosen because:

- Pages are simple Markdown, so you never touch HTML or code.
- It has a blog with categories, search, and a YouTube video embed built in.
- It handles academic writing well (tables, callouts, citations).
- It publishes free to GitHub Pages, and anyone can fork and remix the materials.

---

## 1. What's where

| File / folder | What it is |
|---|---|
| `index.qmd` | Home page |
| `modules/` | The four teaching modules, plus `_module-template.qmd` for new ones |
| `blog/posts/` | Blog and video posts. **Each post is its own folder** containing `index.qmd` |
| `courses.qmd` | Courses you can teach |
| `portfolio.qmd` | Your bio, philosophy, CV, publications |
| `images/` | Photos and pictures used across the site |
| `files/` | Downloadable files (CV, syllabi, handouts) |
| `_quarto.yml` | Site settings: title, menu, colours, social links |
| `theme.scss` | Main colour (`$primary`) and font |
| `.github/workflows/publish.yml` | Robot that republishes the site whenever you save changes on GitHub. Don't edit. |

Anything in `[square brackets]` is a placeholder for you to replace. Lines like `<!-- EDITOR NOTE ... -->` are hidden notes that never appear on the site.

---

## 2. Publish the site for free (one-time setup, about 10 minutes)

1. Create a free account at <https://github.com> if you don't have one.
2. Click **+ → New repository**. Name it (for example `open-music-education`), make it **Public**, and click **Create repository**.
3. On the new repo page, click **uploading an existing file**. Drag in **everything inside this folder** (including the hidden `.github` folder; on a Mac press `Cmd+Shift+.` in Finder to show hidden files). Click **Commit changes**.
   *If the `.github` folder won't upload by dragging, create it by hand: **Add file → Create new file**, type the name `.github/workflows/publish.yml`, and paste in the contents of that file.*
4. Go to **Settings → Pages**. Under **Build and deployment → Source**, choose **GitHub Actions**.
5. Go to the **Actions** tab. You'll see "Publish site" running. After 2–3 minutes it turns green.
6. Your site is live at `https://YOUR-USERNAME.github.io/open-music-education/`.
7. Open `_quarto.yml`, paste that address after `site-url:`, and save. (This lets the site share nicely on social media and enables an RSS feed: add `feed: true` under `listing:` in `blog/index.qmd`.)

From now on, **every time you save (commit) a change on GitHub, the site updates itself within a few minutes.**

---

## 3. Editing a page (right in your browser)

1. On GitHub, open the file (for example `portfolio.qmd`).
2. Click the **pencil icon** (Edit).
3. Change the text. Click **Commit changes**.
4. Wait 2–3 minutes and refresh your site.

### Markdown cheat sheet

```markdown
## A section heading
### A smaller heading

Normal paragraph text. **Bold**, *italic*.

- A bullet point
1. A numbered item

[Link text](https://example.com)
![Description of image for screen readers](images/my-photo.jpg)

::: {.callout-tip}
## A highlighted box
Useful for tips or notes.
:::

::: {.activity}
### Activity: a purple activity box like those in the modules
Steps go here.
:::
```

---

## 4. Adding a blog post

1. On GitHub, go into `blog/posts/`.
2. Click **Add file → Create new file**.
3. In the name box type a folder name and file name together, for example:
   `2027-01-15-my-first-reflection/index.qmd`
   (Typing the `/` creates the folder.)
4. Paste this at the top and fill it in:

```markdown
---
title: "My post title"
description: "One-line summary shown on the blog page."
author: "Your Name"
date: "2027-01-15"
categories: [reflection, curriculum]
---

Your post text here.
```

5. Commit. The post appears on the Blog page and the home page automatically, newest first.

**Adding a picture to a post:** upload the image into the same post folder and add `image: my-picture.jpg` to the top section. It becomes the post's thumbnail.

---

## 5. Adding a YouTube video

Anywhere in any page or post, put one line:

```markdown
{{< video https://www.youtube.com/watch?v=VIDEO_ID >}}
```

Copy the link from YouTube's **Share** button. Both `youtube.com/watch?v=...` and `youtu.be/...` links work.

For video posts, add `video` to the post's categories (`categories: [video, disability]`) so visitors can filter to see all videos. There's a ready-made template at `blog/posts/2026-11-28-video-template/`: copy its text into a new post, and delete the `draft: true` line to publish.

---

## 6. Adding a new module

1. Open `modules/_module-template.qmd`, copy all the text.
2. Create a new file such as `modules/05-assessment.qmd` and paste.
3. Fill it in.
4. Open `_quarto.yml` and add a menu line under the other modules:
   ```yaml
             - text: "5. Assessment"
               href: modules/05-assessment.qmd
   ```
   Keep the spacing identical to the lines above it (YAML is fussy about indentation).
5. Optionally add a card for it on the home page (`index.qmd`) and a row in `modules/index.qmd`.

---

## 7. Changing the look

- **Main colour:** in `theme.scss`, change `$primary: #6a3d9a;` to any colour code (try <https://htmlcolorcodes.com>).
- **Site name, menu, YouTube and email links:** in `_quarto.yml`.
- **Your photo:** upload `images/me.jpg`, then in `portfolio.qmd` change `images/profile-placeholder.svg` to `images/me.jpg`.

---

## 8. Optional: preview on your own computer

You don't need this to publish, but it's handy for bigger edits.

1. Install Quarto from <https://quarto.org/docs/get-started/> (free, Mac/Windows/Linux).
2. Install [GitHub Desktop](https://desktop.github.com) and "clone" your repository.
3. Open the folder in a terminal and run `quarto preview`. A live preview opens in your browser and updates as you save.
4. Commit and push with GitHub Desktop to publish.

VS Code and RStudio both have Quarto extensions with a "Preview" button if you prefer.

---

## 9. Other free hosting options

- **Netlify:** run `quarto render` on your computer and drag the `_site` folder onto <https://app.netlify.com/drop>.
- **Quarto Pub:** run `quarto publish quarto-pub` for a free `quartopub.com` address.

---

## 10. If something goes wrong

- **The site didn't update:** check the **Actions** tab on GitHub. A red ✗ means the build failed; click it to read the error. The most common cause is a typo in the `---` section at the top of a page (a missing quote mark or wrong indentation), or in `_quarto.yml`.
- **A page is missing from the menu:** check you added it to `_quarto.yml`.
- **Undo a change:** every change is saved in GitHub's history. Open the file → **History** to see and restore older versions.

---

## A note on references

Theory summaries are written in plain-language paraphrase and list editions widely available at the time of writing. Before quoting directly, check the edition you use and add page numbers. Hidden `EDITOR NOTE` comments mark places where you should add or confirm a reference.

## License

Content: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Code/configuration: MIT. See `LICENSE.md`.
