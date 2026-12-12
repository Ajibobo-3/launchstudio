# Publish LaunchPad Studio

This is a static website. It does not need a build step or server code.

## Before publishing

1. Open `index.html` in a text editor.
2. Near the bottom, find `const X_HANDLE = "LaunchPadSqkr";` and confirm it is set to the correct X account before publishing.
3. Check the package prices and scope in the pricing section. Basic is $200 once, Pro Launch is $350 once, Social Management is $100/month, and optional Website Care is $40/month. Confirm the deliverables and payment terms match what you can provide. Set `INSTAGRAM_URL` in `index.html` to your business profile before sharing the general-business calls to action.
4. Review all project details, availability, delivery promises, and contact links before sharing the site.

## Publish

The site is connected to Vercel through GitHub. Push updates to the `main` branch to trigger a Vercel deployment.

1. Keep the full site folder structure together so the pages, assets, and samples load.
2. Review the production URL on desktop and mobile after deployment.
3. Add the final URL to your social profiles.

## Site contents

- `index.html` — LaunchPad Studio main site.
- `work/tidepool/index.html` — fictional sample project, clearly labeled as a concept.
- `assets/` — icon, social preview image, and intro video.

The Tidepool sample is fictional and should remain clearly labeled as such. Its sample product details are illustrative, not claims about a live product.
