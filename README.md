# goodnewsweb.com

Static good-news site. `index.html` shows the stories in `stories.json` (loaded straight from GitHub, so story-only commits skip the Netlify rebuild; see netlify.toml). `archive.html` lists every story ever shown, from `archive.json`. A scheduled Claude task adds a new edition every day.
