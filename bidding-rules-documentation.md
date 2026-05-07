# Bidding Rules – Scales Insight (VF01 USA ZR4)

## Logic Overview

Each rule is an **if/else-if** condition evaluated top-down by **Priority** (higher number = evaluated first).
The first matching rule sets the Target ACOS for that keyword/campaign.

### Common parameters across all rules
| Parameter | Value |
|---|---|
| Target ACOS Type | Rule |
| Max % decrease | 5% (except zero-order rules) |
| Max % increase | 3% (except zero-order rules) |
| Days to observe | 30 (high-volume) / 60 (low-volume zero-order) |
| Days to analyze | 2 |
| Days to ignore | 90 (zero-order) / 30 (conversion rules) |

---

## Priority Tiers

| Priority range | Series | Volume threshold |
|---|---|---|
| 106 – 97 | **X** (NEW) | >= 200 Orders |
| 95 – 86 | **ZZ** (NEW) | >= 150 Orders |
| 85 – 76 | E | >= 100 Orders |
| 73 – 64 | F | >= 75 Orders |
| 61 – 52 | G | >= 50 Orders |
| 49 – 40 | H | >= 25 Orders |
| 38 – 10 | I–V | 1–24 Orders |
| 90 – 75 | A–D | 0 Orders (special) |

---

## Rule Series

### A–D: Zero-Order / Low-Click Protection

| Rule | Conditions | Action | Priority |
|---|---|---|---|
| A | >= 26 Clicks, 0 Orders, >= $80 Spend | **Pause Campaign** (new state) | 90 |
| B | <= 5 Clicks, 0 Orders | INC BID $0.05 | 85 |
| C | >= 6 Clicks <= 15 Clicks, 0 Orders | INC BID $0.03 | 80 |
| D | >= 16 Clicks <= 25 Clicks, 0 Orders | INC BID $0.02 | 75 |

---

### Series X (NEW): >= 200 Orders – Ultra-High-Volume Protection
> **Why needed:** Keywords with 200+ orders but CVR < 20% currently fall through to Rule S (44% ACOS),
> which would over-reduce bids on high-revenue, high-ranking keywords.

| Rule | CVR Condition | Target ACOS | Priority |
|---|---|---|---|
| X01 | >= 65% | 83% | 106 |
| X02 | >= 60% | 81% | 105 |
| X03 | >= 55% | 78% | 104 |
| X04 | >= 50% | 75% | 103 |
| X05 | >= 45% | 72% | 102 |
| X06 | >= 40% | 69% | 101 |
| X07 | >= 35% | 67% | 100 |
| X08 | >= 30% | 64% | 99 |
| X09 | >= 25% | 61% | 98 |
| X10 | >= 20% | 59% | 97 |
| **X11** | **>= 15%** | **57%** | **96** |
| **X12** | **>= 10%** | **55%** | **95.5** |
| **X13** | **< 10% CVR** | **53%** | **95** |

> **Key protection:** X10 (200+ orders, 20% CVR) → 59% ACOS vs E10 (100+ orders, 20% CVR) → 53% ACOS.
> X11–X13 are entirely new: they prevent 200+ order keywords from receiving the punitive 44% ACOS of Rule S.

---

### Series ZZ (NEW): >= 150 Orders – High-Volume Protection
> Fills the gap between E (100+) and X (200+) series.

| Rule | CVR Condition | Target ACOS | Priority |
|---|---|---|---|
| ZZ01 | >= 65% | 81% | 95 |
| ZZ02 | >= 60% | 79% | 94 |
| ZZ03 | >= 55% | 77% | 93 |
| ZZ04 | >= 50% | 74% | 92 |
| ZZ05 | >= 45% | 71% | 91 |
| ZZ06 | >= 40% | 68% | 90 |
| ZZ07 | >= 35% | 65% | 89 |
| ZZ08 | >= 30% | 62% | 88 |
| ZZ09 | >= 25% | 59% | 87 |
| ZZ10 | >= 20% | 56% | 86 |
| **ZZ11** | **>= 15%** | **54%** | **85.5** |
| **ZZ12** | **< 15% CVR** | **52%** | **85** |

---

### Series E (EXISTING + EXTENDED): >= 100 Orders

| Rule | CVR Condition | Target ACOS | Priority |
|---|---|---|---|
| E01 | >= 65% | 80% | 85 |
| E02 | >= 60% | 78% | 84 |
| E03 | >= 55% | 75% | 83 |
| E04 | >= 50% | 72% | 82 |
| E05 | >= 45% | 69% | 81 |
| E06 | >= 40% | 66% | 80 |
| E07 | >= 35% | 63% | 79 |
| E08 | >= 30% | 59% | 78 |
| E09 | >= 25% | 56% | 77 |
| E10 | >= 20% | 53% | 76 |
| **E11** | **>= 15%** | **51%** | **75** |
| **E12** | **>= 10%** | **49%** | **74** |
| **E13** | **< 10% CVR** | **47%** | **73** |

---

### Series F (EXISTING + EXTENDED): >= 75 Orders

| Rule | CVR Condition | Target ACOS | Priority |
|---|---|---|---|
| F01 | >= 65% | 79% | 73 |
| F02 | >= 60% | 76% | 72 |
| F03 | >= 55% | 73% | 71 |
| F04 | >= 50% | 70% | 70 |
| F05 | >= 45% | 67% | 69 |
| F06 | >= 40% | 64% | 68 |
| F07 | >= 35% | 61% | 67 |
| F08 | >= 30% | 57% | 66 |
| F09 | >= 25% | 54% | 65 |
| F10 | >= 20% | 51% | 64 |
| **F11** | **>= 15%** | **49%** | **63** |
| **F12** | **< 15% CVR** | **47%** | **62** |

---

### Series G (EXISTING + EXTENDED): >= 50 Orders

| Rule | CVR Condition | Target ACOS | Priority |
|---|---|---|---|
| G01 | >= 65% | 77% | 61 |
| G02 | >= 60% | 74% | 60 |
| G03 | >= 55% | 71% | 59 |
| G04 | >= 50% | 68% | 58 |
| G05 | >= 45% | 65% | 57 |
| G06 | >= 40% | 62% | 56 |
| G07 | >= 35% | 59% | 55 |
| G08 | >= 30% | 55% | 54 |
| G09 | >= 25% | 52% | 53 |
| G10 | >= 20% | 49% | 52 |
| **G11** | **>= 15%** | **47%** | **51** |
| **G12** | **< 15% CVR** | **45%** | **50** |

---

### Series H (EXISTING + EXTENDED): >= 25 Orders

| Rule | CVR Condition | Target ACOS | Priority |
|---|---|---|---|
| H01 | >= 65% | 75% | 49 |
| H02 | >= 60% | 72% | 48 |
| H03 | >= 55% | 69% | 47 |
| H04 | >= 50% | 66% | 46 |
| H05 | >= 45% | 63% | 45 |
| H06 | >= 40% | 60% | 44 |
| H07 | >= 35% | 57% | 43 |
| H08 | >= 30% | 53% | 42 |
| H09 | >= 25% | 50% | 41 |
| H10 | >= 20% | 47% | 40 |
| **H11** | **>= 15%** | **45%** | **39** |
| **H12** | **< 15% CVR** | **43%** | **38** |

---

### Series I–V (EXISTING): 1–24 Orders

| Rule | Conditions | Target ACOS | Priority |
|---|---|---|---|
| I | >= 10 Orders & >= 65% CVR | 80% | 38 |
| J | >= 9 Orders & >= 60% CVR | 75% | 36 |
| K | >= 8 Orders & >= 55% CVR | 72% | 34 |
| L | >= 7 Orders & >= 50% CVR | 69% | 32 |
| M | >= 6 Orders & >= 45% CVR | 66% | 30 |
| N | >= 5 Orders & >= 40% CVR | 63% | 28 |
| O | >= 5 Orders & >= 35% CVR | 60% | 26 |
| P | >= 5 Orders & >= 30% CVR | 57% | 24 |
| Q | >= 5 Orders & >= 25% CVR | 53% | 22 |
| R | >= 5 Orders & >= 20% CVR | 50% | 20 |
| S | >= 3 Orders & >= 15% CVR | 44% | 18 |
| T | >= 2 Orders & >= 12% CVR | 39% | 15 |
| U | >= 2 Orders & <= 11.99% CVR | 35% | 12 |
| V | >= 1 Orders & <= 15 Clicks | 55% | 10 |

---

## Gap Analysis: Before vs After

### Problem Case: 200 orders, 18% CVR
| Scenario | Rule matched | Target ACOS |
|---|---|---|
| **Before** (no X/ZZ series) | Rule S (3 orders, 15% CVR) | **44%** ← too aggressive |
| **After** (with X11) | Rule X11 (200+ orders, >= 15% CVR) | **57%** ← appropriate |

### Problem Case: 150 orders, 16% CVR
| Scenario | Rule matched | Target ACOS |
|---|---|---|
| **Before** | Rule S | **44%** |
| **After** (with ZZ11) | Rule ZZ11 (150+ orders, >= 15% CVR) | **54%** |

### Problem Case: 100 orders, 12% CVR
| Scenario | Rule matched | Target ACOS |
|---|---|---|
| **Before** | Rule S | **44%** |
| **After** (with E12) | Rule E12 (100+ orders, >= 10% CVR) | **49%** |

---

## ACOS Philosophy for High-Volume / Low-CVR Keywords

When a keyword has **high order volume but low CVR**, it means:
- High click volume → strong relevance signal for Amazon algorithm
- Low CVR → likely broad match, top-of-funnel, or price-sensitive niche
- **Risk of reducing ACOS aggressively:** losing ranking, sales velocity, and BSR position

**Recommended approach:** Scale the ACOS target protection proportionally to order volume.
- 200+ orders: floor ACOS at 53% (even with very low CVR)
- 150+ orders: floor ACOS at 52%
- 100+ orders: floor ACOS at 47%
- 75+ orders: floor ACOS at 47%
- 50+ orders: floor ACOS at 45%
- 25+ orders: floor ACOS at 43%

These floors prevent the automation from punishing proven high-revenue keywords.
