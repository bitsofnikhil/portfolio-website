# Nikhil Kumawat — Portfolio

A responsive, research- and learning-oriented student portfolio built with plain HTML, CSS and JavaScript. It is a static website: no package installation, build command, or backend is required.

## Files

- `index.html` — page content and sections
- `styles.css` — responsive layout, typography, colours and visual components
- `script.js` — mobile navigation, current year and scroll reveals
- `.nojekyll` — prevents GitHub Pages from applying Jekyll processing

## Run locally

1. Extract this ZIP.
2. Open the extracted `index.html` file in Chrome or Edge.
3. To edit the content, open `index.html` in VS Code or another code editor.

## Confirmed profile details used

- Name: Nikhil Kumawat
- Email: nikhil.jjn2006@gmail.com
- GitHub: https://github.com/bitsofnikhil
- LinkedIn: https://www.linkedin.com/in/nikhil-kumawat-92a684291/
- Education: B.Tech CSE, Gurukul Kangri (Deemed To Be) University
- CGPA: 9.36
- Status: Currently pursuing
- Location: Haridwar, Uttarakhand
- MERN: Completed
- Phone: intentionally omitted

The previous portfolio also contained projects, internships, courses and achievements. Those have been retained in concise form, but should be checked against your certificates and actual project work before using the site as a formal CV. No publication, paper, or completed research output is claimed. The research section describes areas of interest.

## Update the portfolio on GitHub

### Option A — replace files using the GitHub website

1. Sign in to GitHub and open the repository where your current portfolio is hosted. If you do not have one, create a repository named `portfolio`.
2. Extract this ZIP on your computer.
3. Open the extracted `nikhil-kumawat-portfolio` folder. Select **all files inside the folder** (`index.html`, `styles.css`, `script.js`, `README.md`, and `.nojekyll`). Do not upload only the ZIP file.
4. In your GitHub repository, choose **Add file → Upload files**.
5. Drag the selected files into the upload area. Make sure `index.html` is at the repository root, not inside an extra nested folder.
6. In the commit box, enter a message such as `Refresh portfolio website`, then click **Commit changes**.
7. Open **Settings → Pages**.
8. Under **Build and deployment**, choose **Deploy from a branch**. Select branch `main` and folder `/(root)`, then click **Save**. If Pages is already configured this way, you do not need to change it.
9. Wait for the Pages deployment to finish. The published URL appears in **Settings → Pages**. For a repository named `portfolio`, it is usually `https://bitsofnikhil.github.io/portfolio/`. For a user site repository named `bitsofnikhil.github.io`, it is `https://bitsofnikhil.github.io/`.
10. Open the published site and check it on desktop and mobile. A new deployment can take a few minutes.

### Option B — update with Git (VS Code / terminal)

If you already cloned your website repository, copy the five files into its root folder, replacing the old versions. Then run:

```bash
git add index.html styles.css script.js README.md .nojekyll
git commit -m "Refresh student portfolio"
git push origin main
```

GitHub Pages will redeploy automatically if it is already configured for the `main` branch and root folder.

## How to personalise it later

- **Add a research note:** edit the “Learning in public” section in `index.html`. For a paper summary, include the paper title, authors, year, link, problem, method, findings and your own questions.
- **Add a project:** duplicate one `<article class="project-card">` inside `.project-grid`; update its title, description and technology tags. Add real GitHub/demo links only when they exist.
- **Add certificates:** update the credential cards with the exact certificate title, issuer, date and verification link.
- **Add a resume:** place a PDF in the repository (for example `assets/nikhil-kumawat-resume.pdf`) and add a link to it in the hero or contact section.
- **Keep it accurate:** avoid adding research publications, results, performance metrics or skills unless you can substantiate them.

## Notes

- The Google Fonts stylesheet is optional; the site uses sensible fallback fonts if it cannot load.
- No phone number is included, as requested.
- This project has no build step and can be hosted directly with GitHub Pages.
