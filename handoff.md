# Chapter 4 Metabolism handoff · December 14, 2026

**Student URL** — [https://dr-garcia-chapter-4.netlify.app/](https://dr-garcia-chapter-4.netlify.app/)

[Production](https://dr-garcia-chapter-4.netlify.app/) · [Verified deployment](https://6b2022616582f01d1089406b--dr-garcia-chapter-4.netlify.app/) · [GitHub](https://github.com/victogarcia4/dr-garcia-chapter-4-metabolism)

The landing page includes the original three lessons and the new DNA versus RNA lesson. Students can open any lesson directly or follow Chapter 4 home to return. The four independent apps keep their own URLs, videos and study activities. Links open in the same tab.

| Lesson | Desktop folder | Release notes |
| --- | --- | --- |
| [Cellular Respiration](https://dr-garcia-cellular-respiration.netlify.app/) | Metabolism | [handoff.md](https://github.com/victogarcia4/dr-garcia-cellular-respiration/blob/main/handoff.md) |
| [Fermentation](https://dr-garcia-fermentation.netlify.app/) | Fermentation | [handoff.md](https://github.com/victogarcia4/dr-garcia-fermentation/blob/main/handoff.md) |
| [DNA versus RNA](https://dr-garcia-dna-versus-rna.netlify.app/) | DNA versus RNA | [handoff.md](https://github.com/victogarcia4/dr-garcia-dna-versus-rna/blob/main/handoff.md) |
| [Protein Synthesis](https://dr-garcia-protein-synthesis.netlify.app/) | Protein Synthesis | [handoff.md](https://github.com/victogarcia4/dr-garcia-protein-synthesis/blob/main/handoff.md) |

## Maintenance

The Desktop folder is `Chapter 4 Metabolism`. Netlify serves `app` with no build step. This site was deployed directly with the Netlify CLI. Automatic deployment on push is not configured. A verified local upload archive is saved as `chapter-4-metabolism-netlify.zip` with files at the ZIP root and a generated _headers file. Keep the archive outside Git.

Edit the four lesson links in `app/index.html`. They work without JavaScript. If an address changes, update the links across all four apps as well. The lesson previews are locally rendered stills without titles, using each project's existing 3D scene. To regenerate them run `python previews.py` with all four Desktop folders and their render caches present. This is optional for hosting. All four previews, the original campus logo, instructor portrait, styles and preference controls are in the repository.

## Checks

Chrome via Playwright opened all four lessons from the page, all four return links, and all twelve lesson-to-lesson links by keyboard. Default and enlarged layouts were checked at 320, 390, 768 and 1366 CSS pixels, including 200% text with extra spacing and high contrast. Reviewed rendered desktop and mobile views. The checks do not establish accessibility conformance. Human assistive-technology and physical-device checks remain open.
