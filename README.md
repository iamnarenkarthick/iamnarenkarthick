# Naren Karthick P — Engineering Portfolio

A responsive, dependency-free portfolio website for GitHub Pages. The website uses plain HTML, CSS, JavaScript and inline SVG diagrams. No build step or framework is required.

## Preview locally

Open `index.html` in a browser. Alternatively, in this directory run `python -m http.server 8000` and visit `http://localhost:8000`.

## Publish to GitHub Pages

1. Sign into GitHub as `iamnarenkarthick`.
2. Create a **public** repository named `iamnarenkarthick.github.io`. If it already exists, update that repository instead of creating another.
3. Upload `index.html`, `favicon.svg` and this `README.md` directly into the root of the repository (not inside an extra folder). Commit to `main`.
4. Go to **Settings → Pages**. Under Build and deployment, choose **Deploy from a branch**, select `main` and `/(root)`, then save.
5. Once the deployment completes, your expected public address is `https://iamnarenkarthick.github.io/`.
6. Add the address to your GitHub profile, LinkedIn, Naukri, Wellfound and your resume. You can also pin the portfolio repository.

If using a different repository name, the Pages address normally includes the repository name. No live hosting or GitHub account changes have been made by this package.

## Review before publishing

- Confirm the email address, GitHub and LinkedIn profile links. The links were constructed from the resume's listed handles and have not been independently verified.
- The project links deliberately open your GitHub repositories list. Replace them with confirmed repository URLs if those projects are public.
- Verify your employment dates and replace `PRESENT` with your actual ending month after leaving Eagle Eye SafDrive.
- Confirm the SOLEIL academic test methodology and reported metrics (98.5% accuracy and 87 ms response). Add a public-safe test report or photos if you have permission.
- The scope/stage of the Smart India Hackathon top-six shortlist was not specified. Clarify the stage if you want to distinguish a college-level shortlist from a later round.
- Your personal RISC-V MCU development project is intentionally omitted. RISC-V architecture and toolchain knowledge remain in the skills section.
- No photo, employer logos, actual PCB files, confidential project material, original CV, street address or personal phone number is included. The diagrams are conceptual illustrations based on the resume, not actual schematics or board layouts. Your email will be public if you publish this site.
- VLSI, microelectronics and semiconductor technology are labeled as currently learning, not completed expertise.
- If you want to provide a resume download, first create a public-safe PDF without private phone/address information. Put it in the root as `resume.pdf` and add a link in the hero actions: `<a class="btn" href="resume.pdf" download>Download résumé</a>`.

## Editing

All website content and styles are contained in `index.html`. Search for the relevant section ID (`about`, `projects`, `experience`, `skills`, `education`, or `contact`) to edit it. The favicon is a separate small SVG file. The page can be printed from the browser, and supports small screens, keyboard navigation and reduced-motion preferences.
