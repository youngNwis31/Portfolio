# James Earl Medrano — Portfolio

**Live:** https://jamesmedrano.netlify.app/

AI Automation portfolio of James Earl Medrano (Summer Crush / MalatePunks, Malate, Manila). It is a pixel-art floating tower with five floors. Tap a floor to zoom in; a hologram guide at the top right opens the info card.

| Floor | Room | What is inside |
|---|---|---|
| F1 | Guild Reception | Info, contacts, resume download, quest board, rough yearly-cost estimator |
| F2 | Tavern of Projects | Tennis Court Booker, Arangkada AI (with walkthrough video), MalatePunks, GitHub board, and the innkeeper's list of n8n builds (Job Hunter HQ & Jarvis, Whop Ad ROAS & Net Cash Reconciliation demo, EarLsu Agency case studies) |
| F3 | Guild Hall | Five automation demos that run step by step on sample data, plus four small games |
| F4 | Potion Shop | Work experience |
| F5 | Weapon Shop | Skills, certificates, education |

There is no framework and no build step. The whole site is one self-contained `index.html` (script, styles and images are inlined, and the resume PDF is embedded as well).

## Files

| File | What it is |
|---|---|
| `index.html` | The whole portfolio |
| `Medrano, James Earl - Resume (AI Automation Engineer).pdf` | The current resume (AI Automation Engineer) |
| `James-Earl-Medrano-Resume.pdf` | Same resume under the old, link-friendly name, so existing links keep working |
| `og-spire.jpg` | Link preview image (1200x630) used by the Open Graph and Twitter tags |
| `arangkada-walkthrough.mp4` | Arangkada AI screen recording shown on Floor 2 |
| `arangkada-poster.jpg` | Cover image of that video |
| `netlify.toml` | Netlify settings: publish folder, resume download headers and the short `/resume` and `/resume.pdf` links |

Keep the file names exactly as written: `index.html` refers to them by name, and all of them must sit next to `index.html`.

## Updating the resume

The resume lives in three places, and all three must carry the same PDF: the two files above (direct links) and the copy embedded in `index.html` (what the Download button saves, as `Medrano, James Earl - Resume (AI Automation Engineer).pdf`). Replace the two files with the new PDF and refresh the embedded copy in `index.html` in the same pull request. `/resume` and `/resume.pdf` always point to the current file.

## Deep links

`#f1` to `#f5` open a floor, `#f2-arangkada` opens the Arangkada card, and items use names like `#f5-security`. The browser Back button closes the top layer first (card, demo, room) and only leaves the site from the plain tower view.

## Deploy

Netlify is connected to this repository.

- Production branch: `main`. A commit on `main` goes live in about 20 seconds.
- Publish folder: the repository root. There is no build command.
- Every pull request gets its own Deploy Preview link, so changes can be tested before they are merged.

Update flow: make a branch, open a pull request, check the Deploy Preview, merge.

If a change breaks something, open Netlify > Deploys and publish the previous deploy, or revert the merge commit on GitHub. The previous portfolio (modular css/js version with the AI proxy function) is kept on the branch `backup/old-portfolio-2026-12-02`.

## Notes

- Sound is off by default, and there is a reduced-motion mode. All content is real HTML text, and the floors can be used with the keyboard (arrow keys, 1 to 5).
- If the site moves to another domain, change `og:url`, `og:image` and `twitter:image` in the head of `index.html`, then re-scrape the link in the LinkedIn Post Inspector and the Facebook Sharing Debugger.
- Contact: [LinkedIn](https://www.linkedin.com/in/james-earl-medrano-49b303394/)
