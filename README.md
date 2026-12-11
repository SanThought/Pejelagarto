# Pejelagarto

**Open biolab & stuff.** — Boyacá & the Colombian Andes.

A shared, open notebook for low-cost biology: growing plants and fungi in vitro, breeding them, turning what they produce into materials and enzymes, and writing it down well enough that someone else can repeat it.

The front door is the site: **https://santhought.github.io/Pejelagarto/** (source: `index.html` in this repo). This README is the index behind it: what the project is made of, which open tools it points at, and how to turn any of it into a folder on your own machine this weekend.

## The three things on the site

1. **The Open BioLab Armory** — 16 verified, publicly accessible open projects (repos, portals, datasets), filterable by domain (in vitro, breeding, fungi, biomaterials, enzymes, DIY hardware, Colombia bio) and by runtime (laptop, free Colab GPU, Raspberry Pi / 3D print, open data). Each card carries the clone command.
2. **The Colombian Sample-Space Experiment Builder** — pick a local biological starting point and a tinkering mode, get a concrete weekend stack. Four spaces × three modes, twelve recipes in total, listed below.
3. **My Bench** — the basket in the site's toolbar. Toss tools in, copy the whole setup as a script. State lives in your browser's `localStorage`; nothing is sent anywhere.

## Initiatives

| Initiative | What it covers | Site domain |
| --- | --- | --- |
| In vitro culture | Micropropagation, MS media and regulator maths, asepsis protocols, subculture and contamination logs, rooting and acclimatization | `invitro` |
| Plant breeding (fitomejoramiento) | Selection criteria, crossing plans, phenotyping, genomic breeding simulation, native and landrace material | `breeding` |
| Fungal breeding (fungomejoramiento) | Strain isolation, selection and crossing, spawn runs, fruiting trials, yield and contamination records | `fungi` |
| Agro-waste biomaterials | Mycelium composites, bioplastics, cellulose and fibre work, mechanical and degradation tests | `biomaterials` |
| Enzymatic production | Solid-state and submerged fermentation, enzyme assays, extraction and stabilization, enzyme design in silico | `enzymes` |
| Low-cost hardware | Controllers, chambers, bioreactors, printed optics, bench instrumentation | `hardware` |
| Colombian sample-space | SiB Colombia, ColFungi, Reclone LatAm, Materiom: the open data and open reagents the rest of it plugs into | `colombia` |

## The twelve recipes, as the site builds them

Each cell is a real stack: the tools are the ones the site links, and the commands are on the cards there.

| Space | In silico (laptop) | Wet bench (low-cost) | DIY hardware |
| --- | --- | --- | --- |
| **Andean orchids & epiphytes** | Epiphyte occurrence + polyploid breeding simulation: `SIB-Colombia/data-quality-open-refine`, `AlphaSimR`, `HighlanderLab/jbancic_alphasimr_plants` | Kitchen-bench micropropagation & asepsis: `obada159/fertigation-mix`, `ideatrino/asepsys`, `shmaplex/xplant_os` | Ex-vitro hardening chamber: `kizniche/Mycodo`, `xplant_os`, `rwb27/openflexure_microscope` |
| **Colombian funga & saprotrophs** | Funga mining + lignin-enzyme screening: ColFungi, `jwohlwend/boltz`, `opencobra/cobrapy` | Sterile agar isolation & spore microscopy: ColFungi, `asepsys`, OpenFlexure | PID fruiting tent: `Mycodo`, `Pioreactor/pioreactor`, OpenFlexure |
| **Agro-waste biomaterials** | Biopolymer & degradation modelling: Materiom Commons, `Melclic/BioPathOpt`, `cobrapy` | Coffee-husk & mycelium composite prototyping: Materiom, `asepsys`, ColFungi | Mycelium brick incubator & imaging rig: `Mycodo`, OpenFlexure, Materiom |
| **Local open enzyme production** | De novo scaffolding & affinity pipeline: `RosettaCommons/RFdiffusion`, `boltz`, `BioPathOpt` | Royalty-free local enzyme expression: Reclone LatAm, `cobrapy`, `asepsys` | Desktop bioreactor for induction: `Pioreactor`, Reclone, OpenFlexure |

## The armory, by domain

- **In vitro culture** — `shmaplex/xplant_os` (culture logging + ESP32/RPi bridges), `obada159/fertigation-mix` (MS medium and regulator calculators), `ideatrino/asepsys` (offline aseptic protocol engine and barrier optimizer).
- **Plant breeding** — `gaynorr/AlphaSimR` (stochastic breeding simulation down to sequence), `HighlanderLab/jbancic_alphasimr_plants` (line, speed and introgression breeding scripts).
- **Fungi & myco** — ColFungi (Kew × Instituto Humboldt, 7,241 recorded Colombian species), `kizniche/Mycodo` (PID environment control), OpenFlexure (3D-printed sub-micron scope).
- **Biomaterials** — Materiom Commons (open recipes, 25,000+ contributors), `Melclic/BioPathOpt` (enzyme-constrained metabolic modelling).
- **Enzymes & AI** — `jwohlwend/boltz` (Boltz-2 structures and affinities), `RosettaCommons/RFdiffusion` (backbone and motif scaffolding), `opencobra/cobrapy` (FBA/FVA), Reclone LatAm (royalty-free enzyme production across 13 countries).
- **DIY hardware** — `Pioreactor/pioreactor` (RPi bioreactor), `rwb27/openflexure_microscope`, `Mycodo`, `xplant_os`.
- **Colombia bio** — SiB Colombia epiphyte data via `SIB-Colombia/data-quality-open-refine` (5,091 vascular epiphyte species, ~726,000 records), ColFungi, Reclone.

Figures above are the ones published by those portals and on the site; treat them as quoted, not measured by us.

## The workspace: where a recipe becomes a folder

The repo layout mirrors the site's domains, so a recipe lands in a predictable place:

```
protocols/      step-by-step methods, one file per procedure
experiments/    dated runs: what you did, what happened, what you'd change
strains/        plant and fungal lines: provenance, passage, status
materials/      biomaterial recipes, formulations, mechanical and degradation tests
enzymes/        fermentation runs, assays, constructs, expression hosts
hardware/       chamber, controller and instrument builds, wiring, BOM, print files
references/     sources, papers, suppliers, permits, dataset DOIs
bench/          saved stacks and setup scripts exported from the site's My Bench
```

Naming: one Markdown file per experiment or protocol, `YYYY-MM-DD-short-title.md`. Subfolders by space once a folder has more than a handful of files (`experiments/orchids/`, `experiments/funga/`).

## Standards

- **Protocols over prose.** A protocol is a numbered procedure with quantities, timings, equipment and a notes section for what actually happened.
- **Log the failures.** Contamination, dead cultures and batches that did nothing are data. Keep them, with the conditions.
- **Numbers with units, dates with formats.** `2026-12-11`, not "last week". `25 °C`, `1.2 g/L`, `90% RH`, not "warm" and "a spoon".
- **Say how sure you are.** Mark every claim as **measured**, **quoted** (with the source) or **guess**. The site's cards do the same: tool summaries are quoted from their projects, and "2–10 minutes on a free Colab T4" is an estimate, not a benchmark.
- **Record where the recipe came from.** Name the space and mode you started from (`fungi / wetbench`) and every place you deviated. That is the only way the recipe gets better.
- **Pin what you used.** Tool repo plus commit or version, media brand and lot if it matters, strain ID, equipment model. A protocol that ignores its own environment is a rumour.
- **Costs are data.** Note what a run cost in COP and what you had to import. Cheap is the point of the project.

## Starting points

Three ways in, in increasing order of mess. All of them are laptop-only or nearly free.

**1. Read the local data first (zero risk, zero wet lab).**

```bash
git clone https://github.com/SIB-Colombia/data-quality-open-refine.git
# clean and filter epiphyte records for your department in OpenRefine
Rscript -e 'install.packages("AlphaSimR")'
git clone https://github.com/HighlanderLab/jbancic_alphasimr_plants.git
```

**2. Set up asepsis before you buy anything.**

```bash
git clone https://github.com/ideatrino/asepsys.git
# open its single HTML file in a browser, offline; log your barrier stack and every jar
```

**3. Pick one card and one mode, and write the folder before you touch the bench.**

```bash
mkdir -p experiments/orchids && cp templates/experiment.md experiments/orchids/2026-12-11-first-run.md
```

## Templates

`templates/experiment.md`:

```markdown
# <short title>

- Date: YYYY-MM-DD
- Space / mode: <space> / <insilico | wetbench | hardware>
- Tools: <repo> @ <commit or version>
- Conditions: <temperature, RH, media, light cycle, host strain>
- Cost: <COP, and what had to be imported>

## Question

## What I did

## What happened
<!-- measured numbers with units; photos in media/ if useful -->

## Failures and contamination

## What I'd change

## Sources
```

`templates/protocol.md`:

```markdown
# <protocol name>

- Version: 0.1 (YYYY-MM-DD)
- Scope: <what it is for, what it is not for>
- Certainty: measured / quoted (<source>) / guess

## Materials and equipment

## Procedure
1.

## Timing and cost

## Failure modes

## Verification: how you know it worked

## Notes and history
```

## Contributing

This is meant to be collaborative. Open an issue to propose a line of work, ask a question, or report a result that did not reproduce. Pull requests are welcome for protocols, corrections, new data, and new recipes for the site.

Adding a tool to the armory has one rule: you ran it. Say what you ran it on, what it needed, and where it broke. A card is a claim that someone got it to work.

Keep the writing plain, cite your sources, and include the conditions you worked under.

If you want to join as a collaborator, say so in an issue or contact the maintainer.

## The site

`index.html` is the whole site: one self-contained file, no build step. It loads Tailwind and Lucide from CDNs and EB Garamond / Archivo / Inter from Google Fonts, and keeps My Bench in `localStorage`. To work on it locally, open the file in a browser, or serve the folder:

```bash
python3 -m http.server 8000   # then http://localhost:8000
```

Pages serves `main` at the repository root, so a push to `main` is a deploy. If a change to the site also changes a recipe, change this README in the same commit; the two are meant to agree.

## Safety and scope

Nothing here is a certified procedure or professional advice. Cultures, spores, solvents and pressure vessels carry real risks. Work within your local rules and biosafety level, and treat every protocol in this repo as something to review before you run it.

Biodiversity: work with safe, legal local species, culinary fungi and agricultural residues. Respect Colombian access rules and the Nagoya Protocol, which ColFungi and SiB Colombia both flag on their records. A strain you isolate in the field is not automatically yours to move, publish or ship.

Third-party projects: every tool linked here belongs to someone else, with its own licence, maintenance and safety posture. Check the licence on the repo before you build on it; a card in the armory is a pointer, not an endorsement.

## License

Not decided yet. Until the maintainer picks one, all rights are reserved; open an issue if you want to use this material and need terms.
