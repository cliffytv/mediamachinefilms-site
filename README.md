# MediaMachineFilms.com

Static site for Media Machine Films (a Cliffy Media LLC division).

Changes are made through Claude chat, committed to `main`, and deployed to the host via cPanel Git Version Control (`.cpanel.yml`).

## Markdown for Agents

`index.md` is the markdown twin of `index.html`. `.htaccess` serves it (Content-Type `text/markdown`) when a request has `Accept: text/markdown`; browsers still get HTML. When the home page changes, update `index.md` and its `x-markdown-tokens` value in `.htaccess` (characters / 4).
