# Starch Linux website maintenance

## Preview and check the site

Use the Node.js version in [`.node-version`](../.node-version). From a trusted checkout, run these commands in the repository root.

```sh
npm ci
npm test
npm run build
python3 -m http.server 8000 --bind 127.0.0.1 --directory dist
```

Open [the preview](http://127.0.0.1:8000/) and [the wiki](http://127.0.0.1:8000/wiki/). Stop the server with Ctrl+C. This preview only listens on your machine. The live-reloading `npm run dev` server may also accept connections from your network.

Rebuild after edits. The build replaces and validates `dist/`. Serve and deploy only `dist/`. Serving the repository root can expose Git history and local files.

- [Wiki editing](../WIKI-EDITING.md) covers Pages CMS, articles, and images.
- [Cloudflare setup](../CLOUDFLARE-WIKI-SETUP.md) covers deployment of the website and wiki together.

## Update a release

1. Confirm the release version and uploaded filename in Cloudflare. Keep ISOs and AppImages outside this repository.
2. In [the download page](../download/index.html), find the product by name. Match the download link to the hosted file exactly, including capitalization and extension. Use HTTPS and verify that the link and any redirects lead to approved download hosts.
3. Update the version label, visible description, and page metadata together. Check [the homepage](../index.html) for references to the previous release.
4. Download each ISO or AppImage through its public link. Compare its SHA-256 digest with the digest of the trusted original build or a verified signed checksum list. A checksum from the download host alone cannot establish authenticity. Stop publication if the reference is missing or the values differ.
5. For each ISO, update the checksum heading, instructions, and value. Test the copy button and compare the copied text with the verified digest.

## Review shared changes

- The static HTML pages repeat the header and footer. Check each copy and the [wiki site template](../src/_includes/site.njk) when changing navigation.
- Check desktop and mobile layouts. Use the keyboard to test the skip link, focus indicators, menu, and Escape key. Give informative images useful alt text and decorative images empty alt text.
- Keep assets local where practical. Verify external links and avoid tracking scripts.
- Treat repository documentation as public even when excluded from the website. Review the staged diff for credentials, private contact details, local paths, and signed URLs before committing. Revoke or rotate any exposed credential immediately.

## Project names and licenses

The Starch Linux Project maintains two distributions, Starch Linux and Starch Lite, and a separate application, Linux Update Utility. Keep the notices in [Extras](../extras/index.html) consistent with the relevant source files.

- [Starch Linux name policy](../starch-license.txt) and [Starch Lite branding policy](../starch-lite-branding.txt) describe permitted uses of each name.
- Linux Update Utility uses [GPLv3](../LUU-license/LICENSE) with a separate [project notice](../LUU-license/NOTICE).
- The [project logo notice](../starch-logo-license) gives the attribution and CC BY 4.0 license for the project logo.
