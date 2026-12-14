# App legal site

Home page, privacy policy and terms for Google OAuth (and Meta) apps.
GitHub Pages builds it with Jekyll, so there is nothing to install.

## Change the app name or email
Edit `_config.yml` (on GitHub: open the file, click the pencil, then "Commit changes").
The live site updates in a minute or two.

- `app_name`: must match the app name on the Google OAuth consent screen
- `contact_email`: must match the support email there
- `owner`: how the pages describe you (it follows "run by ")
- `last_updated`: change it whenever the policy or terms change

## Reuse for another project
Copy the folder, edit `_config.yml`, and rewrite the "what it does" and data
sections in `index.html`, `privacy.html` and `terms.html`. The privacy policy
must match what the new app really accesses.

## Preview
Opening the HTML files directly shows the raw `{{ ... }}` placeholders.
Check the published site instead.

## Files
`_layouts/default.html` (shared header and footer), `style.css` (shared style).
