# My Salary

Offline personal finance manager (income, expenses, savings, loans) — works in any modern browser and installs like an app. Creator: **RISAT**.
Contact: its.risat.digital@gmail.com

## GitHub Pages e publish korar niyom
1. github.com e notun repository banao (jemon `my-salary`), **Public** rakho.
2. **Add file → Upload files** diye ei folder er shob file upload koro (`index.html`, `sw.js`, `manifest.webmanifest`, 4 ta `.png`, `.nojekyll`) ar **Commit** koro.
3. **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main` / `(root)` → Save.**
4. 1-2 minute por link pabe: `https://<tomar-username>.github.io/my-salary/`

## Phone / PC te install
- **Android (Chrome):** link khule ⋮ → *Install app* / *Add to Home screen*.
- **iPhone (Safari):** link khule Share → *Add to Home Screen*.
- **Windows (Chrome/Edge):** address bar er install icon → *Install*.
Prothom bar internet e khulle app nijei offline copy save kore. Tarpor internet charao cholbe.

## Update dewar niyom
Notun `index.html` upload korar somoy `sw.js` er prothom e `const VERSION='v10'` ta bariye dao (`v11`, `v12`…), na hole purono phone e notun version deri te ashbe.

## Data kothay thake
Shob hishab shudhu je phone/browser e likha hoy sekhanei thake (localStorage). GitHub e kono personal data jay na. Phone change ba browser data clear korle hishab chole jay, tai Settings theke nijmito **Backup** nao.
