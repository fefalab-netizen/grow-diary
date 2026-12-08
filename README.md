# Grow Log

A phone-friendly grow diary. Open [the live site](https://fefalab-netizen.github.io/grow-diary/) on a phone, or open `index.html` in a browser.

Everything you enter is saved only in that browser on that device. Nothing is uploaded here.

## Plant problems reference

The **Reference** screen (Home → Reference) describes common pests, diseases, nutrient problems and environment stress: how each one looks, what causes it, how to prevent it, and how to treat it starting with the gentlest steps (growing conditions, then hand/mechanical, then biological, then a targeted product last). It is general guidance, not professional advice. Avoid spraying flowers late in bloom, and always follow product labels and your local laws.

The text is kept in one replaceable block inside `index.html`, between `/*REF*/` and `/*ENDREF*/` (`var REF = [...]`). Each entry has `k` (id used by the issue tags), `cat`, `name`, `aka`, `look`, `cause`, `prevent`, `treat` (list of `[tier, text]`) and `src` (list of `[label, url]`, shown as "Sources"). You can edit or replace the block without touching the rest of the app. The Spanish app has its own translated copy. The small pixel-art bug pictures live in their own block between `/*SPRITES*/` and `/*ENDSPRITES*/`.

The content was summarized from these sources (each entry links its own 1-3 sources):

- University of California IPM Pest Notes (spider mites, fungus gnats, thrips, aphids, whiteflies) and the UC IPM page on tarsonemid (broad) mites
- Royal Horticultural Society (RHS) advice pages: glasshouse red spider mite, fungus gnats, thrips, aphids, glasshouse whitefly, powdery mildews, grey mould, damping-off
- British Columbia Government: Integrated Pest Management for Cannabis manual and Diseases of Cannabis in BC
- Extension services: Purdue (E-275 and Hemp Project diseases), Virginia Tech (ENTO-349, SPES-749), Oregon State (EM 9626), Utah State (hemp corn earworm, hemp nutrient deficiencies), UF/IFAS (PP379), Rutgers (E374), NC State (Pythium on hemp, e-GRO cannabis nutrient diagnostics), Kentucky (PPFS-AG-H-03), Maryland (fungus gnats), Iowa State (watering containers), Michigan State (light intensity), Ontario OMAFRA (hemp nutrient guide)
- Research paper: Applied Sciences 9(20):4432 (MDPI), on cannabis nutrient deficiency symptoms
- Grower guide: Sensi Seeds (heat stress)
