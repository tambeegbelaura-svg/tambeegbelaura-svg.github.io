# PrimeIt Solutions website

Plain HTML, CSS and Bootstrap 5. No build step and no Node.js needed.

- Open `index.html` to view the home page. Bootstrap and icons are included in `assets/vendor/`, so it works without a CDN.
- Pages: `index`, `about`, `services`, `software`, `hardware`, `networking`, `academy`, `course-*` (8 courses), `blog`, `post-*` (4 posts), `contact`, `404`.
- Styling: `assets/css/style.css` (colours are at the top, in `:root`). Behaviour: `assets/js/main.js`.
- Company details (phone, email, address, WhatsApp number) appear in the header, footer and `contact.html`. Search and replace them across the `.html` files to change them.
- The contact form checks the fields and then opens WhatsApp or the visitor's email app with the message ready to send, because a static site has no server.

## Publishing on GitHub Pages
1. Put these files in the **root** of the repository, branch `main`.
2. Repo **Settings → Pages → Source: Deploy from a branch → Branch `main` → folder `/ (root)` → Save**.
3. Wait 1 to 3 minutes. A repository named `<username>.github.io` is served at `https://<username>.github.io/`. Any other name is served at `https://<username>.github.io/<repo-name>/`. All links are relative, so both work.
