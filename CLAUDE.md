# eastcoastrental.co.uk

One static page, `public/index.html`, with its CSS inline. There is no build step and nothing to install.

Cloudflare deploys the `public` folder on every push to `main`. The deploy command is set in the Cloudflare dashboard, not in this repo. Only `public` is served, so nothing else in the repo ends up on the site.

To look at it locally, open `public/index.html` in a browser.
