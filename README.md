# Margin Notes

[Read the blog](https://aporiasblog.github.io/aporias/) · [Subscribe to the feed](https://aporiasblog.github.io/aporias/feed.xml)

GitHub Pages builds the site with Jekyll whenever you push to `gh-pages`. Each Markdown file in [`_posts/`](_posts/) becomes a post. Jekyll updates the homepage and feed automatically.

## Write and publish a post

Create a file named `_posts/YYYY-MM-DD-short-title.md` using the publication date. For example, save the following as `_posts/2026-12-27-first-note.md`.

```markdown
---
title: "First note"
---

I’m starting this notebook with a question I want to come back to.
```

From the blog folder, run these commands with your post’s filename.

```sh
git add _posts/2026-12-27-first-note.md
git commit -m "Publish First note"
git push
```

You can also [create a file on GitHub](https://github.com/aporiasblog/aporias/new/gh-pages/_posts). Commit to `gh-pages`, then run `git pull --ff-only` before your next local edit.

Check the [deployment status](https://github.com/aporiasblog/aporias/actions) if the live site still shows the previous version. The [Pages settings](https://github.com/aporiasblog/aporias/settings/pages) use **Deploy from a branch** with `gh-pages` and `/(root)`.

## Customize the blog

- Edit the title and description in [`_config.yml`](_config.yml). The `baseurl` setting keeps links under `/aporias/`.
- Introduce yourself in [`about.md`](about.md).
- Adjust colors, type, and spacing in [`assets/style.css`](assets/style.css).
- Edit or remove the three sample posts in [`_posts/`](_posts/).

Stage the files you changed with `git add`, then commit and push as above.

## Preview locally on Ubuntu

For a local preview, install Ruby, Bundler, and the build dependencies once.

```sh
sudo apt update
sudo apt install ruby-full bundler build-essential zlib1g-dev libssl-dev
bundle config set --local path vendor/bundle
bundle install
```

Start the preview from the blog folder.

```sh
bundle exec jekyll serve
```

Open [the local preview](http://localhost:4000/aporias/). Refresh after editing a post. Restart the server after changing `_config.yml`. Press Ctrl+C to stop the server.

To build the static files in `_site/` without running the server, use `bundle exec jekyll build`.
