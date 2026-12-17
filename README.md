# Oncotreatment Education

[![Deploy to GitHub Pages](https://github.com/Shawlab-Moffitt/oncotreatment-education/actions/workflows/pages.yml/badge.svg)](https://github.com/Shawlab-Moffitt/oncotreatment-education/actions/workflows/pages.yml)

Interactive, game-based teaching modules on how cancer is treated, built for trainees, students and anyone learning clinical oncology. Each module opens with a short primer and is followed by quick games that give feedback on every answer.

**Live site:** https://shawlab-moffitt.github.io/oncotreatment-education/

![Radiation therapy module](assets/radiation.png)

## Modules

| Module | Games | What it teaches |
|---|---|---|
| **1 · Radiation therapy** | Beam lab · Modality match · Fraction frenzy · Quickfire | What radiotherapy is; depth–dose behaviour of photons, electrons and protons (build-up, bolus, Bragg peak, SOBP, parallel-opposed fields); external beam, brachytherapy and radiopharmaceutical modalities; BED/EQD2 and the 4 Rs |
| **2 · Chemotherapy** | Class sorter · Toxicity detective · Cell-cycle target | Cytotoxic drug classes and mechanisms, signature toxicities and their prevention or antidotes, cell-cycle phase specificity |
| **3 · NCCN Guidelines** | Category call · Preference tiers · Guideline navigator | How the NCCN Guidelines are produced and read: categories of evidence and consensus, categories of preference, algorithms and footnotes, the Compendium, Evidence Blocks and versioning |

![Beam lab](assets/beam-lab.png)

| Chemotherapy | NCCN Guidelines |
|---|---|
| ![Chemotherapy module](assets/chemotherapy.png) | ![NCCN module](assets/nccn.png) |

## Quick start

The whole app is one self-contained file, `index.html`, with no build step and no dependencies. Fonts load from Google Fonts and fall back to system fonts when offline.

```bash
git clone https://github.com/Shawlab-Moffitt/oncotreatment-education.git
cd oncotreatment-education
open index.html          # macOS; or double-click the file, or:
python3 -m http.server   # then visit http://localhost:8000
```

## Deploying with GitHub Pages

The workflow in `.github/workflows/pages.yml` publishes the site on every push to `main`.

1. Push this repository to `github.com/Shawlab-Moffitt/oncotreatment-education`.
2. In the repository, go to **Settings → Pages** and set **Source** to **GitHub Actions**.
3. Push to `main`, or run the workflow by hand from the **Actions** tab. The site appears at the URL above.

## Linking and embedding

Every module and game has its own address, so you can link straight to it:

| Module | Game links |
|---|---|
| `#radiation` | `#beam-lab`, `#modality-match`, `#fraction-frenzy`, `#quickfire` |
| `#chemotherapy` | `#class-sort`, `#tox-detective`, `#cell-cycle` |
| `#nccn` | `#nccn-categories`, `#nccn-preference`, `#nccn-navigator` |

Example: `https://shawlab-moffitt.github.io/oncotreatment-education/#tox-detective`

To embed the page in another site (a course page, an LMS or a lab website), use an iframe. The page posts its height to the parent, so the frame can resize itself:

```html
<iframe id="onco" src="https://shawlab-moffitt.github.io/oncotreatment-education/#chemotherapy"
        title="Oncotreatment Education" style="width:100%;height:1600px;border:0"></iframe>
<script>
addEventListener('message', e => {
  if (e.data && e.data.type === 'oncotreatment-height')
    document.getElementById('onco').style.height = e.data.height + 'px';
});
</script>
```

A working example is in [`examples/embed.html`](examples/embed.html).

## Repository layout

```
index.html                  the app: all HTML, CSS, JS and content
assets/                     screenshots used in this README
examples/embed.html         iframe embedding example
.github/workflows/pages.yml GitHub Pages deployment
LICENSE                     MIT
```

## Adding or editing content

All content lives in plain JavaScript arrays near the end of `index.html`, so editing questions needs no tooling:

| Array | Used by | Format |
|---|---|---|
| `QZ` | Quickfire | `[question, [correct, distractor, …], explanation]` |
| `MOD` | Modality match | `[modality, clinical clue, teaching note]` |
| `SCH` | Fraction frenzy | `[fractions, dose per fraction (Gy), label]` |
| `LV` | Beam lab levels | depths in cm for body, tumour and organ at risk, plus dose limit and lesson |
| `DR` | Class sorter, Cell-cycle target | `[drug, class, phase, note, extra accepted classes]` |
| `TX` | Toxicity detective | `[vignette, culprit drug, explanation]` |
| `NC`, `NP` | Category call, Preference tiers | `{t: scenario, ok: [answers], why: explanation}` |
| `NQ` | Guideline navigator | same format as `QZ` |

The correct answer is always listed first; the games shuffle the options.

To add a game, reuse one of the two built-in engines:

```js
// Pick-a-category game
bucket('my-game-id', {n: 10, choices: ['A', 'B', 'C'], items: [{t: 'Prompt', ok: ['A'], why: 'Explanation'}]});

// Timed multiple choice
mcq('my-quiz-id', {n: 10, time: 15, build: () => [['Question?', ['Right', 'Wrong 1', 'Wrong 2'], 'Explanation']]});
```

Then add a `<section class="game" id="my-game-id">` with a heading, a card in the module's game menu, and the id to the `MODS` map that drives navigation.

## Content notes

- Dose–depth curves are simplified analytic teaching models of a single beam in water, not measured beam data or planning output.
- Radiobiology uses the linear-quadratic model, which is less reliable at the very high doses per fraction used in SBRT and SRS. The game says so when it applies.
- NCCN scenarios in the games are **invented for practice** and do not reproduce NCCN guideline content. Definitions of the categories of evidence, consensus and preference follow NCCN's published descriptions.
- Clinical content should be reviewed by the lab before each release. Corrections are welcome as issues or pull requests.

## Disclaimer

For education only. Nothing here is medical advice or a substitute for current guidelines, institutional protocols or clinical judgement. This project is not affiliated with or endorsed by the National Comprehensive Cancer Network (NCCN). NCCN, NCCN Guidelines and related names are trademarks of NCCN. Always consult the current guidelines at [nccn.org/guidelines](https://www.nccn.org/guidelines).

## Privacy

No analytics, cookies or accounts. High scores are kept in the visitor's own browser (`localStorage`) and are never sent anywhere.

## License

[MIT](LICENSE) © 2026 Shaw Lab, Moffitt Cancer Center
