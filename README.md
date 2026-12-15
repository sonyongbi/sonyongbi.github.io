# Yongbi Son: academic homepage

A one-page Jekyll site based on [Researcher](https://github.com/ankitsultana/researcher) by Ankit Sultana.

## Edit the content

| What | File |
| --- | --- |
| Name, position, affiliation, email | `_config.yml` (restart the preview after editing) |
| About Me | `index.md` |
| Education | `_data/education.yml` |
| Publications | `_data/publications.yml` |
| Awards | `_data/awards.yml` |
| Fonts, colors, widths, spacing | `_sass/vars.scss` |

Font files are loaded by the stylesheet links in `_layouts/default.html`.

## Preview locally (WSL Ubuntu)

One-time setup:

```bash
sudo apt update
sudo apt install ruby-full bundler build-essential
cd /path/to/this/folder
bundle config set --local path ~/.local/share/homepage-gems
bundle install
```

Each time:

```bash
cd /path/to/this/folder
bundle exec jekyll serve --force_polling
```

Open <http://localhost:4000/>. Press Ctrl+C to stop.

## Publish on GitHub Pages

1. Set `url` and `baseurl` in `_config.yml`; the comments there show both cases.
2. Push the contents of this folder to the root of the repository.
3. In the repository, open Settings > Pages and choose "Deploy from a branch".

## License and changes

Researcher is licensed under the GNU GPL v3, and so is this modified version. See `LICENSE`.

Modified in December 2026 from Researcher commit `6e8d54c`: new content, layout and styles; content moved to `_data`; navigation, analytics, sample pages and sample files removed.
