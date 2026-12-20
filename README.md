# VKYC Institution Directory

A simple static dashboard suitable for GitHub Pages. It includes institution search, class and status filters, and a filtered CSV download.

## Publish on GitHub Pages

1. Create a GitHub repository. If you want anyone with the link to view it, make the repository public.
2. Upload all four files in this folder: `index.html`, `style.css`, `app.js`, and `data.js`.
3. In the repository, open **Settings → Pages**.
4. Select **Deploy from a branch**, choose the `main` branch and `/ (root)`, then save.
5. Open the Pages URL GitHub provides and share that URL.

## Updating the directory

This is a static snapshot. When institution information changes, replace `data.js` with an updated export generated in the same structure, then commit the change to GitHub. GitHub Pages does not connect to or refresh a private Google Sheet.

## Privacy

The dashboard includes institution names, office locations, reported VKYC values and website addresses from the source workbook. Review the contents before publishing publicly. It does not include contact names or phone numbers. The link to the Google Sheets backend is intended for people who already have access to that private file.
