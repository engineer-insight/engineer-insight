# Time-of-Use Tariffs, Demand Flexibility and Distribution Networks in Brazil

**Felipe Figueiró** · Electrical engineering · Independent applied research  
**Research pursued since 2018** · First institutional publication: PUCRS, 2020

[Português](./README.pt-BR.md) · [Profile](../../README.md) · [Methodology](./methodology.md) · [Sources](./sources.md) · [Regulatory record (PT)](./regulatory-record.pt-BR.md)

## Research question

How do tariff structures and electricity-use timing affect a consumer's bill? Under what conditions can rescheduling demand also lower — or increase — peak power on distribution networks?

The work progressed from commercial-unit tariff assessments to representative residential, rural and commercial load profiles, network types, demand-response scenarios and storage. **The studies have distinct populations, methods and assumptions**; their samples must not be treated as one comparable statistical series.

## Research record

| Year | Study | Evidence and scope |
| --- | --- | --- |
| **2018** | Systematic tariff-optimization studies | Research-history milestone reported by the author; the first institutionally archived work found dates from 2020. |
| **2020** | [Electrical Engineering final project — PUCRS](https://hdl.handle.net/10923/27902) | 12 commercial units across six business categories and at least six distribution utilities. Four units showed favorable outcomes under the time-of-use tariff in the study's conditions. |
| **Nov 2026** | Technical Note I · *Hora Certa e flexibilidade na baixa tensão* | 12 B3 commercial load profiles for Energisa Minas Rio, 2026–27 tariffs, load shifting, storage and an illustrative distribution circuit. |
| **Dec 2026** | Technical Note II · *Hora Certa e participação da baixa tensão* (revision 3) | 499 representative consumer profiles across 12 distribution concessions and 99 representative network curves. |

The 2020 final project is archived by PUCRS. The 2026 notes are **independent technical reports**, not publications by ANEEL or peer-reviewed journal articles. This repository provides curated summaries; the full 2026 report PDFs are not hosted here.

## Selected result · Technical Note II

For the principal billing experiment, each profile was re-billed under **Conventional and White (Branca) tariffs**. Then 5–20% of weekday peak-period energy was hypothetically shifted to off-peak hours while total energy remained fixed.

![Representative profiles with annual energy and distribution charges at or below Conventional tariff. Technical Note II, 9 Dec 2026, revision 3.](../../tarifa-en.svg)

| Weekday peak energy shifted | Profiles ≤ Conventional | Profiles above Conventional |
| :-- | --: | --: |
| 0% | 291 | 208 |
| 5% | 321 | 178 |
| 10% | 359 | 140 |
| 15% | 387 | 112 |
| 20% | 419 | 80 |

**Interpretation:** these are counts among **499 equally weighted profiles**, not percentages of Brazilian consumers. The main comparison covers **TE + TUSD** (energy and distribution network charges), before taxes, tariff flags and public-lighting charges; it excludes distributed generation. Demand response was simulated, not observed.

### Bill savings are not synonymous with grid relief

Of **99 representative network curves**, with 20% of peak energy uniformly replenished over two hours, **37** exceeded their original maxima for the 12:00–14:00 window, compared with **67** at the beginning of nighttime off-peak. When the same energy was concentrated in **30 minutes**, the respective counts rose to **93** and **91**. These scenarios are **not measurements of actual feeder overload**.

In the illustrative circuit from Note I, rescheduling a 10-kWh pump produces the same tariff saving, but differs in local peak power: **33 kW at midday** versus **38 kW at night**, compared with **35 kW** under the original routine.

## Implications for practice

| Decision context | Contribution | Boundary |
| --- | --- | --- |
| **Consumers and businesses** | Compare tariffs and feasible consumption schedules. | No universal savings or assumption that all loads are shiftable. |
| **Distribution utilities** | Screen timing, duration and concentration effects in representative network profiles. | No feeder-specific power-flow or thermal-overload conclusion. |
| **Regulators and planners** | Evaluate heterogeneity and the case for individual information and measured response. | No estimate of national adoption or policy causality. |
| **Consulting and service development** | Frame segment economics, alternatives and sensitivity tests. | No proof of contracted revenue or bankable storage returns. |

## Research documentation

- [Methodology, scenarios and interpretation limits](./methodology.md)
- [Primary sources, dates, versions and bibliographic records](./sources.md)
- [Regulatory record (Portuguese)](./regulatory-record.pt-BR.md)
- [Citation guide](./CITATION.md)
- [Previous technical-note summary](../tariff-design.md)

## Disclosure and status

Technical Note II's principal billing experiment uses **103 B1, 100 B2 and 296 B3 profiles**. Network-curve and GD/storage experiments are separate analytical scopes. The analytical code and intermediate matrices are not published, so **complete computational reproducibility is not claimed**.

**Timing matters:** ANEEL approved the Tarifa Hora Certa changes on **11 December 2026**, after the two independent notes. Their calculations use the tariff prices and regulatory scenarios specified at the respective analysis dates, **not a retrospective simulation of the final approved rules**.

**Author:** Felipe Figueiró, independent applied research; professional association with [AXIONN](https://axionnenergia.com/sobre). PUCRS is associated with the 2020 final project. ANEEL and ONS are data and regulatory sources, not sponsors or endorsers of these independent reports.
