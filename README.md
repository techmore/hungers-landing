# The Hungers

An introduction to a proposed Christian ministry in the Protestant tradition with no formal affiliation. The Hungers are a conversation starter. Every gathering in the proposed week is an idea being explored. Nothing has started or been scheduled, so keep the wording prospective until plans are confirmed.

Only `site/` is served. No build step, client scripts, tracking, or remote fonts.

| Page | Purpose |
|---|---|
| `site/index.html` | Reflection, the eight Hungers, the proposed week and a section for leaders |
| `site/cards.html` | Flip cards pairing each Hunger with a health condition. Never call a condition a demon, a sin or a worse Hunger. Have a clinician review changes. |
| `site/hosting.html` | Questions for people starting or hosting a gathering |
| `site/church.html` | Possible steps toward a congregation, with Bucks County resources |
| `site/bucks-county.html` | Counts of religious tax-exempt parcels, from May 2026 county data. Leave out addresses and lists of congregations by faith. |

## Local preview

From the project root run `python3 -m http.server 4173 --bind 127.0.0.1 --directory site` and open [the preview](http://127.0.0.1:4173/). Stop with Ctrl+C. The HTML can also be opened directly.

## Editing

- All pages share `site/style.css`. When it changes, raise the number in `style.css?v=4` on every page so returning visitors don’t get the old styles from their cache. Keep links relative so the site works under a project path. Only the canonical and social sharing tags use the full public address, so update them if the site moves.
- The proposed week starts with Sunday and keeps at least one day free for hosts. When it changes, check that all three pages still agree.
- Recheck the legal, tax and county links in `site/church.html` from time to time. The links were last tested in December 2026, but the legal and tax wording has not had professional review. Future essays can live in their own HTML files under `site/`.
- Each Hunger has one details element. Edit, reorder, duplicate or remove these blocks and keep each `id`, because other pages link to them. The names, appetites, scenes and whispers are provisional. Hollow and Avaritia have new draft whispers. Keep the distinction between private superiority and seeking an audience.
- The invented characters are independent of ancient lists. The fair appears in [Bunyan, The Pilgrim’s Progress, paragraphs 215–216](https://www.gutenberg.org/files/131/131-h/131-h.htm). Waking up there is a contemporary analogy. The thought and hospitality image paraphrases a distinction in [Evagrius, Praktikos 6](https://api.pageplace.de/preview/DT0400.9780197744147_A48135722/preview-9780197744147_A48135722.pdf#page=42).
- The landscape was generated for this page and encoded as WebP, with a smaller AVIF copy for browsers that support it. `share.jpg` is the same art sized for link previews. The sunrise is an original SVG. The Latin fonts from Fontsource include their OFL licenses in `site/assets/`. Preserve the licenses.
- Check narrow and wide windows, text zoom, Tab focus, the skip link, section anchors and each disclosure with Space or Enter. Check with images off and a screen reader. Local review screenshots in `previews/` are ignored by Git.
- Keep briefs and personal notes outside the repository. Even files excluded from the Pages artifact could be visible in a public repository.

## Publication after explicit approval

1. Confirm the repository, owner, visibility and intended Pages audience. Check that Pages is available for the chosen configuration. Do not infer site privacy from repository visibility.
2. For a new repository, initialize Git locally, review and commit only `site/`, `.github/workflows/pages.yml`, `.gitignore` and this README. Connect the approved remote and push to its default branch. For an existing repository, review existing workflows and integrate through its normal branch process.
3. Under Settings → Pages, choose GitHub Actions. The [static Pages workflow](https://github.com/actions/starter-workflows/blob/main/pages/static.yml) here is adapted to accept manual runs only on the default branch and upload only `site/`. Pushes do not trigger it.
4. Under Actions → Publish approved site → Run workflow, select the default branch and run. Inspect the deployment URL, fonts, artwork, anchors and disclosures on desktop and mobile. Repeat the manual run for approved updates. To roll back, revert the change and deploy the reviewed revision again.
