# Opu's Blog

> **Redirect:** This blog has been merged into [Mosiur's Blog](https://mosiuropu.github.io/Mosiur-s-Blog/). For the latest content, visit that site.

A personal linked-notes site (digital garden) built with Jekyll and made for
Obsidian notes. Wikilinks, backlinks, tags, search and a table of contents
work out of the box.

The site is based on [notenote.link](https://github.com/Maxence-L/notenote.link)
by Maxence-L, which is based on
[Simply Jekyll](https://github.com/raghuveerdotnet/simply-jekyll) by
raghuveerdotnet. Both are MIT licensed. The licence text is in
[LICENSE](LICENSE).

## Live site

The site is built and deployed by GitHub Actions to GitHub Pages:
<https://mosiuropu.github.io/Opu-s-Blog/>

## Run the site on your machine

You need Ruby 3.1 or newer and Bundler.

```bash
bundle install
bundle exec jekyll serve
```

Then open <http://127.0.0.1:4000/Opu-s-Blog/> in your browser.

To build the files only:

```bash
bundle exec jekyll build
```

The output is in `_site/`.

## Write a note

1. Add a Markdown file in `_notes/`.
2. Start it with this front matter:

   ```yaml
   ---
   layout: post
   title: My note
   content-type: notes
   tags: [tag1, tag2]
   ---
   ```

3. Link to other notes with `[[Note title]]`.
4. Link to a web page with `[[Text::https://example.com]]`.
5. Add `[[Note title|Shown text]]` to set your own link text.
6. Add `[[Note title#Header]]` to link to a header.

Tags, backlinks and the table of contents are generated for each note.

## Change the site settings

Edit `_config.yml`. The main keys are:

| Key | Meaning |
| --- | --- |
| `title` | Site title in the header |
| `name` | Your name |
| `user_description` | One line under your name |
| `url` | Host name, for example `https://mosiuropu.github.io` |
| `baseurl` | Path part, for example `/Opu-s-Blog` |
| `profile_pic`, `favicon` | Image paths |

To test on `http://127.0.0.1:4000/` without a path part, run:

```bash
bundle exec jekyll serve --baseurl ""
```

## Project structure

| Path | Content |
| --- | --- |
| `_config.yml` | Site settings |
| `_layouts/` | Page templates |
| `_includes/` | Header, footer, search, backlinks and other parts |
| `_notes/` | Your notes and site help notes |
| `assets/` | CSS, JavaScript and images |
| `index.md`, `about.md`, `tags.md`, `notes.md` | Top-level pages |
| `.github/workflows/pages.yml` | Build and deploy job |

## Licence

MIT. See [LICENSE](LICENSE).
