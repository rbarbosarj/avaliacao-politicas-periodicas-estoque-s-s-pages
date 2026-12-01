[Português](README.md) · **English**

# Evaluation of periodic (s, S) inventory policies under uncertain demand: simulation and grid-search optimization

A bilingual companion to Renan Habib Yassin Barbosa's undergraduate monograph (Computer Engineering, Centro Universitário Ibmec, 2026). It brings together a study overview, an interactive panel, an animated simulator and an executive summary.

The website complements the monograph; the full document is not included in this repository.

**Open online:** https://rbarbosarj.github.io/avaliacao-politicas-periodicas-estoque-s-s-pages/#en

| Interactive panel | Animated simulator |
|---|---|
| [![Screenshot of the interactive panel](site/assets/preview-painel.png)](https://rbarbosarj.github.io/avaliacao-politicas-periodicas-estoque-s-s-pages/painel.html) | [![Screenshot of the animated simulator](site/assets/preview-cockpit.png)](https://rbarbosarj.github.io/avaliacao-politicas-periodicas-estoque-s-s-pages/cockpit.html) |

## Main result

In the main experiment (k = 10; 30 test scenarios), the calibrated policy (10, 30) had a mean cost of 43,606.53, compared with 45,515.23 for the reference policy (15, 40). Paired savings were 1,908.70 m.u. (4.19%; 95% CI: 1,829.64 to 1,987.76), alongside a decrease in mean service level from 99.70% to 98.14%.

| Policy | Mean cost (m.u.) | Paired savings (95% CI) | Mean service level | Mean lost sales (units) |
|---|---:|---:|---:|---:|
| Reference (15, 40) | 45,515.23 | n/a | 99.70% | 10.93 |
| Calibrated, original grid (10, 30) | 43,606.53 | 1,908.70 (4.19%) [1,829.64; 1,987.76] | 98.14% | 68.23 |
| Calibrated with service ≥ 98% (15, 30) | 44,261.67 | 1,253.57 (2.75%) [1,206.87; 1,300.27] | 99.57% | 15.83 |
| Calibrated, fine grid (10, 23) | 43,145.33 | 2,369.90 (5.21%) [2,280.22; 2,459.58] | 97.32% | 98.57 |

Main experiment: k = 10, 30 test scenarios independent of the calibration. Savings = reference cost − policy cost, in paired comparison, with 95% t confidence interval. Costs are in monetary units (m.u.).

## What is in this repository

| Path | Content |
|---|---|
| `site/index.html` | Bilingual page with research question, objective, method, results, conclusion and scope |
| `site/painel.html` | Interactive panel: reference × calibrated, Pareto frontier, cost decomposition and a 365-period simulator using the official demand |
| `site/cockpit.html` | Animated period-by-period simulator (t = 1 to 365) |
| `site/resumo-executivo.pdf` | Two-page executive summary |
| `site/assets/` | Study figures and app screenshots |

The app interfaces are available in Portuguese.

## How to use

- **Online:** open the address above.
- **Offline:** select *Code > Download ZIP*, extract the archive and open `site/index.html` in a browser. The apps make no external network requests.

## Scope

The study is a computational experimental investigation with synthetic demand. The economic parameters are model assumptions, not company data. The grid search identifies the best alternative within the examined grid; it does not demonstrate a global optimum or universal superiority.

## How to cite

Use GitHub's *Cite this repository* button or the [`CITATION.cff`](CITATION.cff) file.

## License

The apps (`site/painel.html` and `site/cockpit.html`) are distributed under the MIT license. Texts, tables, figures and the PDF: all rights reserved. See [`LICENSE`](LICENSE) and [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
