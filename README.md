# paracell-docs
This is the compiled documentation inside the `docs/_build/html` folder of Paracell.

The existence of this repository is to keep the main Paracell repo clean and not contain compiled files.

The `.nojekyll` file is so that the css and js files inside _static are served properly by GitHub pages.

## Deployment

Every push to `main` deploys the site to Cloudflare Pages (project `paracell-docs`) at https://docs.paracell.org, through `.github/workflows/deploy.yml`. Pull requests from branches in this repository get a preview at `https://<branch>.paracell-docs.pages.dev`.

The workflow needs two repository secrets: `CLOUDFLARE_API_TOKEN` (an API token with Cloudflare Pages: Edit) and `CLOUDFLARE_ACCOUNT_ID`.
