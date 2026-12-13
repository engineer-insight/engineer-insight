# Methodology and interpretation limits

[Research overview](./README.md) · [Português — detailed methodology](./methodology.pt-BR.md) · [Sources](./sources.md)

This document describes the published analytical scope of Technical Notes I (25 November 2026, 14 pages) and II (9 December 2026, revision 3, 15 pages). It is **not an independent re-execution** of the underlying models.

## Different studies, different units of analysis

- **2020 PUCRS final project:** 12 commercial units across six business activities and at least six distributors; evaluates suitability of time-of-use tariffs for multisite operations. Its four favorable cases cannot be compared statistically with the 2026 samples.
- **2026 Technical Note I:** 12 commercial B3 representative curves in Energisa Minas Rio, each normalized to **12,000 kWh/year**. White-tariff prices from 22 June 2026 to 21 June 2027. Includes a hypothetical shift of **15% of weekday peak energy to 12:00–15:00**, battery scenarios and an illustrative network circuit.
- **2026 Technical Note II:** **499 equally weighted representative load profiles**, comprising **103 B1, 100 B2 and 296 B3**, from 12 concessions. B1/B2 profiles were normalized to **600 kWh/month**, B3 to **1,000 kWh/month**. These counts do not indicate population shares.

## Main billing comparison in Note II

The synthetic 2026 year uses **250 working days, 52 Saturdays and 63 Sundays/equivalent days** and 96 fifteen-minute intervals per day type. Tariffs are held constant over the synthetic year.

The relevant billing comparison is based on sums of **energy in each time band × applicable energy tariff (TE) and distribution tariff (TUSD)**. Taxes, tariff flags and street-lighting charges are excluded; the main 499-profile experiment **excludes distributed generation**.

The baseline compares re-billing under Conventional versus existing White tariffs with unchanged consumption timing. Additional scenarios reallocate **5%, 10%, 15% or 20% of weekday peak energy**, holding total energy unchanged. This is a controlled sensitivity analysis, not an observed behavioral outcome.

| Peak energy shifted | White ≤ Conventional | White > Conventional |
| --- | ---: | ---: |
| 0% | 291 | 208 |
| 5% | 321 | 178 |
| 10% | 359 | 140 |
| 15% | 387 | 112 |
| 20% | 419 | 80 |

## Distribution-network sensitivity

Note II examines **99 representative A4-to-B network curves** in 12 concessions, linked to 2022–26 tariff-review datasets. The peak baseline is the original maximum in 15-minute intervals. Peak energy is reduced by 5–20%, then uniformly replenished over windows of two hours, one hour or 30 minutes.

At a 20% shift, **37 of 99** representative curves exceed their baseline peak with two-hour noon replenishment, versus **67 of 99** during the first two nighttime off-peak hours. With a **30-minute** return window these counts rise to **93** and **91**, respectively.

These are **curve-shape stress scenarios**, not measured power-flow results or evidence of overload on a named physical feeder. Network-level conclusions require coincident measurements, electrical topology and equipment limits.

## Supplementary analyses and caveats

The same report separately covers **BDGD commercial records**, historical **ONS residual load** (January–October 2026), hypothetical solar-price bands, and **distributed-generation / battery** examples. The no-DG condition of the main 499-profile billing experiment **does not apply to every exercise** in the note.

Demand shift and storage results depend on feasibility, pricing, efficiency, dispatch constraints, CAPEX and regulatory treatment. Neither national savings rates nor causal policy effects can be inferred from these experiments.

**Reproducibility statement:** public primary data sources are linked, but the original processing code and intermediate data matrices are not published. The report figures have been checked for internal consistency against the source notes, not independently recalculated from raw datasets.
