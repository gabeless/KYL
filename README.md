# Kehal Yetev Lev website (kyllondon.org)

A simple static website (plain HTML + CSS, no build step) for Kehal Yetev Lev, Satmar London, registered charity no. 1199537. It is ready for free hosting on GitHub Pages.

## Files

- `index.html` – the whole site (one page)
- `styles.css` – the gold and brown design
- `assets/logo.png`, `assets/favicon.png` – the logo
- `CNAME` – tells GitHub Pages to use `kyllondon.org`
- `.nojekyll` – serves the files as they are

## Where the text came from

From the Charity Commission register (charity 1199537), checked 16 December 2026:
- "What the charity does", the two charitable objects, CIO status and registration date (4 July 2022)
- Address, phone and email

**Written for the site, please check** (marked `GUESSED` in `index.html`):
- The tagline under the name in the top section
- The "Support our work" paragraph (add bank details or a donation link when you have them)

## Put it on GitHub Pages (free)

1. Create a **public** repository on GitHub, for example `kyl-website`.
2. Upload all of these files to the root of the repository (Add file > Upload files, drag them in, Commit). Keep the `assets` folder.
3. In the repository go to **Settings > Pages**. Under "Build and deployment" choose **Deploy from a branch**, branch `main`, folder `/ (root)`, then Save.
4. Still on that page, under **Custom domain**, enter `kyllondon.org` and Save.
5. Once the DNS below has worked (minutes to a few hours), tick **Enforce HTTPS**.

## DNS settings at your domain registrar

For `kyllondon.org`, add these records (and remove any other A/AAAA records on `@`):

| Type  | Host / Name | Value                    |
|-------|-------------|--------------------------|
| A     | @           | 185.199.108.153          |
| A     | @           | 185.199.109.153          |
| A     | @           | 185.199.110.153          |
| A     | @           | 185.199.111.153          |
| AAAA  | @           | 2606:50c0:8000::153      |
| AAAA  | @           | 2606:50c0:8001::153      |
| AAAA  | @           | 2606:50c0:8002::153      |
| AAAA  | @           | 2606:50c0:8003::153      |
| CNAME | www         | YOUR-GITHUB-USERNAME.github.io |

Replace `YOUR-GITHUB-USERNAME` with your GitHub username. The AAAA records are optional.

Tip: verify the domain in GitHub (your profile Settings > Pages > Add a domain) so nobody else can claim it.

## Editing later

Open `index.html` on GitHub, click the pencil icon, change the text, and commit. The site updates within a minute or two.
