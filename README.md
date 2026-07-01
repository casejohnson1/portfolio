# casemjohnson.com

Personal case study site. Plain HTML/CSS/JS, no build step, deploys straight to GitHub Pages.

## File structure

```
index.html                              Homepage: hero, case studies grid, certs preview, about, contact
certifications.html                     Full certifications page
case-studies/
  ai-market-research-agent.html         Built-out example case study (fill in the [fillnote] spots)
  template.html                         Copy this for every new case study
css/style.css                           All styling, one file
js/main.js                              Mobile nav toggle only
CNAME                                   Tells GitHub Pages to serve this repo at casemjohnson.com
```

## 1. Push this to GitHub

Create a new repo (name doesn't matter, e.g. `portfolio`), then from this folder:

```
git init
git add .
git commit -m "Initial site"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
git push -u origin main
```

## 2. Turn on GitHub Pages

In the repo: Settings -> Pages -> under "Build and deployment", set Source to
"Deploy from a branch", branch = `main`, folder = `/ (root)`. Save.

GitHub will give you a URL like `https://YOUR_USERNAME.github.io/YOUR_REPO/`.
Confirm the site loads there first before pointing the custom domain at it.

## 3. Point casemjohnson.com at it

At your domain registrar (wherever you bought casemjohnson.com), add these DNS records:

For the root domain (casemjohnson.com), add four A records pointing to GitHub's IPs:
```
185.199.108.153
185.199.109.153
185.199.110.153
185.199.111.153
```

For the www subdomain, add a CNAME record:
```
www   CNAME   YOUR_USERNAME.github.io
```

Back in the repo's Settings -> Pages, enter `casemjohnson.com` in the "Custom domain" field
and save. This writes the CNAME file (already included here, but GitHub will confirm it).
Check "Enforce HTTPS" once it becomes available, it can take a few minutes to an hour after
DNS propagates.

DNS changes can take anywhere from a few minutes to 24 hours to fully propagate.

## 4. Fill in the placeholders

Search the codebase for `fillnote` to find every spot that needs real content:
your headshot, LinkedIn URL, email, resume link, certifications, and the specifics
of the market research agent case study (timeframe, stack, actual results, demo video).

## 5. Add a new case study

1. Copy `case-studies/template.html`, rename it something URL-friendly
   (e.g. `case-studies/hustle-app-store-strategy.html`)
2. Replace every `[bracket]` placeholder
3. Add a new card to the `case-grid` in `index.html` linking to it, using the next
   case code number (CF — 003, etc.)

## 6. Add your resume and headshot

Create an `assets/` folder, drop in `resume.pdf` and `headshot.jpg`, then update:
- The `<a href="mailto:...">Resume (PDF)</a>` link in `index.html` to point to `assets/resume.pdf`
- The `.about-photo` div in `index.html` to `<img src="assets/headshot.jpg" alt="Case Johnson">`
