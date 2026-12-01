# PhiBi PDF V1

Install Node.js 22 LTS from https://nodejs.org/ (internet required for dependencies). Extract the ZIP, open the extracted folder in Windows Terminal, and run:

    npm install
    npm run dev

Open the localhost URL printed by Vite. Do not double-click index.html. For production run `npm run build` and `npm run preview`.

## Free deployment
Create a GitHub repository and upload these source files. In Cloudflare Pages connect that repository, choose Vite, set build command `npm run build` and output directory `dist`. Use Node 22. The generated pages.dev address is free subject to provider limits. No environment variables or database needed.

## Tools
Merge: select two or more PDFs and reorder. Split: extract selected pages into one PDF. JPG to PDF: accepts JPEG and PNG. PDF to JPG: ZIP of rendered pages. Rotate: blank range means all pages. Remove: enter pages to delete. Watermark: Latin/WinAnsi text supported. Number: adds sequential page numbers. Page ranges are one-based, e.g. 1,3-5.

Files are processed locally; large files may exhaust browser memory. Password-protected PDFs are not supported by editing tools. Arabic interface is supported but Arabic watermark text is not. Errors from libraries may be in English. No analytics or payments are included. Language and theme are saved locally. SEO is basic homepage metadata and hash navigation, not separate indexed landing pages. No thumbnails in this release. Syntax checked with Node; dependency installation and browser tests were not completed in the build environment. Test each tool with disposable sample documents before publishing.

Final expansion: 26 visible tools. Office imports are text-only approximations (DOCX/XLSX/PPTX); spreadsheet imports expose raw values, not reconstructed tables. PDF to DOCX is text-only. PDF to XLSX/PPTX are not implemented and are not shown. Crop uses numeric margins, not visual handles; crop is reversible and is not redaction. Metadata removal clears common properties only. Compression rasterizes pages. New tool labels/options are English. Text-to-PDF currently replaces non-ASCII characters. No live browser testing completed. Existing npm install/build instructions apply.

## AdSense preparation edition
Added 26 static tool guide pages, four short guides, about/privacy/terms/contact pages, and navigation. These are starter content; expand with original tested examples before review. A public support address is configured in the contact and privacy pages; review all legal text. Before build run `node configure-site.mjs https://YOUR-DOMAIN/` to produce sitemap and canonical URLs, then npm install and npm run build. Upload dist to Pages. Verify Search Console using DNS TXT. In AdSense add your actual site and use its issued verification meta tag in index.html (or issued ads.txt in public/ads.txt). Do not invent a publisher ID. Use Google's certified consent solution where required before serving ads and update the privacy policy for actual ad/analytics usage. No ad scripts are installed. Keep ads away from upload/download controls. Approval is not guaranteed. Existing processing limitations remain. Test all tools before public launch. No live browser testing has been performed.

## Icon edition
All 26 available tools have local SVG icons on the home grid, active workspace and SEO guide pages. No external icon service is needed. Existing conversion limitations remain.

## Deployment hardening
Node 22 is pinned. GitHub Actions checks syntax, page/icon presence and the production build. Run `node scripts/check-site.mjs` before building and `node scripts/check-site.mjs dist` after building. Cloudflare Pages serves the included 404 page and security headers. Tool routes are static pages and the editor uses hash navigation, so no wildcard redirect is necessary. Set the final HTTPS domain using configure-site.mjs before launch. Do not publish placeholder contact or advertising details. These checks are structural, not functional browser tests.

## Domain configuration
The site is domain-independent until a public URL is confirmed. On Cloudflare Pages, optionally set the build environment variable SITE_URL to the confirmed HTTPS origin (including a pages.dev origin if desired), and use the build command `node configure-site.mjs "$SITE_URL" && npm run build`. Otherwise use `npm run build` without canonical URLs or sitemap until the origin is known. Change SITE_URL when moving to a custom domain.
