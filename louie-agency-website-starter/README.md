# Louie Bantawig — Agency Website Starter

A responsive, editorial-brutalist personal agency website built with HTML, CSS and vanilla JavaScript. Designed for GitHub Pages and a custom domain.

## Before publishing
1. Replace `YOUR-EMAIL@example.com` in `index.html` with the email address you want clients to use.
2. Replace the LinkedIn and Behance URLs with your actual profiles.
3. Replace the three illustrative work panels with approved portfolio images, project descriptions and real outcomes. Do not publish client work unless you have permission.
4. Update the title, description and social preview image if desired.

## Local preview
Open `index.html` in a browser. For a better local preview, use a simple local development server such as VS Code Live Server.

## Publish on GitHub Pages
1. Create a public repository named `YOUR-GITHUB-USERNAME.github.io`.
2. Upload all files and folders from this project (the `index.html` must be at repository root).
3. In repository Settings → Pages, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, then Save.
4. Wait for the deployment and test `https://YOUR-GITHUB-USERNAME.github.io`.

## Connect louiebantawig.com
1. In repository Settings → Pages → Custom domain, enter `louiebantawig.com` and save.
2. In Hostinger DNS Zone Editor, add the DNS records shown by GitHub's current Pages documentation for an apex domain. GitHub currently documents four A records and an optional AAAA set; use the exact values from its documentation.
3. Add a `www` CNAME pointing to `YOUR-GITHUB-USERNAME.github.io`.
4. Preserve existing MX, TXT and email-related DNS records. Do not change nameservers unless you understand the impact on email and other services.
5. After DNS propagates and GitHub verifies the domain, enable Enforce HTTPS.

Official guide: https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site

## Notes
- GitHub Pages hosts static files only; no PHP, WordPress or server-side database.
- The contact CTA is a mailto link, not a form backend.
- No external portfolio photos are included. The artwork is created in CSS so you can replace it with your own work.
