# High Plains Aerial Imaging LLC website

This is the static GitHub Pages site for highplainsaerialimagingllc.com. The home page is index.html, shared styling is in styles.css, and CNAME sets the custom domain. Work on a branch and review the diff before merging to main.

- Use the existing HTML, CSS, navigation and quote-link patterns. Check readability on phones.
- Preserve the HubSpot quote form, fallback link and service selection. Real estate is inspection-only. Agricultural spraying is Wyoming-only. Confirm new business claims and pricing with the owner.
- When adding or moving a page, check incoming links, canonical metadata and sitemap.xml.
- Run git diff --check. Preview from the repository root with py -m http.server 8000 or python -m http.server 8000. Open http://localhost:8000/ and check changed pages, images, navigation and quote links at desktop and phone widths. Confirm that the agriculture quote link reaches the form with the expected service. Avoid sending test inquiries to the live form.
