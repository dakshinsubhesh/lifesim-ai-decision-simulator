# LIFESIM --- AI-Powered What-If Scenario Simulator

**Live demo:**
https://apps.mongodb-build-lab.com/ae/apps/c4684141-2a01-4b27-accb-cab058ac3913/lifesim/

LIFESIM is an AI-powered decision-support prototype built with **MongoDB
Build Lab** and **MongoDB Atlas Agent Engine**. It explores hypothetical
decisions by comparing available observations, surfacing trade-offs, and
identifying the additional inputs required before a decision can be
evaluated responsibly.

> **Important:** LIFESIM's demonstration observations are synthetic. Its
> outputs are exploratory decision support, not verified real-world
> predictions, causal findings, financial estimates, or performance
> guarantees.

## What it explores

The project is designed around three demonstration domains:

-   **Smart Agriculture** --- irrigation choices, water use, yield,
    efficiency, cost observations, impact and risk indices.
-   **Water Crisis** --- water availability, demand and conservation
    trade-offs.
-   **Smart Campus** --- learning and resource-allocation scenarios.

The exported analysis included with this project documents a Smart
Agriculture comparison of drip, sprinkler, furrow and deficit
irrigation.

## Demonstration findings: Smart Agriculture

The completed analysis covered **2026-02-02 inclusive to 2026-02-16
exclusive** and returned 280 synthetic observations for each of four
irrigation options.

  ------------------------------------------------------------------------
  Irrigation   Mean water use     Mean yield           Mean      Mean risk
  option                 (kL)         (t/ha)     efficiency          index
  ------------ -------------- -------------- -------------- --------------
  Drip               3,140.99           8.71         92.51%          22.16

  Sprinkler          4,322.86           7.95         78.57%          31.33

  Furrow             5,460.39           7.14         58.70%          44.81

  Deficit            2,633.25           6.47         85.57%          52.35
  ------------------------------------------------------------------------

These are descriptive averages from synthetic observations. They do not
establish that irrigation method caused the observed differences.

### Interpretation

-   Drip had the highest mean yield and efficiency among the four
    queried options.
-   Deficit irrigation had the lowest mean water use, alongside the
    lowest mean yield and highest mean risk index.
-   Furrow had the highest mean water use.
-   The analysis provisionally identified different options for
    different priorities, but did **not** establish a final
    recommendation or seasonal feasibility.

### Important measurement limitations

-   Water use, yield, efficiency, impact and risk are observation means.
-   Cost is the **sum across observations**, not a seasonal
    implementation quote. The report explicitly warns against comparing
    these totals directly with the supplied baseline cost.
-   The supplied baseline is a user-stated assumption, not a recorded
    baseline calculation.
-   Optimistic and pessimistic outcomes, seasonal feasibility and an
    optimal allocation were unavailable because matching scenario inputs
    were not found.
-   Impact and risk are illustrative indices; risk is not a probability,
    and a higher impact score does not prove environmental benefit.
-   No causal improvement, profit estimate or performance guarantee was
    established.

## Intended workflow

LIFESIM's intended decision workflow is to:

1.  Define a decision question and its domain.
2.  Identify objectives, variables, constraints and assumptions.
3.  Compare available observations and show their measurement scope.
4.  Highlight missing inputs instead of fabricating scenario results.
5.  Explain trade-offs and challenge assumptions.
6.  Preserve findings and reports for later review.

Some advanced workflows, including scenario generation and resource
optimization, require additional validated inputs and execution checks.
They should not be treated as verified unless the app returns completed
calculations and evidence.

## Technology

-   MongoDB Build Lab
-   MongoDB Atlas Agent Engine
-   Synthetic demonstration data
-   Agent-assisted analysis and query-backed aggregation

## Repository contents

This repository is intended to document the LIFESIM project and its
exported analysis. It does **not** claim to contain the complete
runnable application source code.

Suggested structure:

``` text
lifesim/
├── README.md
├── reports/
│   └── irrigation-trade-offs-under-a-seasonal-water-constraint.md
└── screenshots/

```

## Further inputs needed for a stronger agriculture analysis

The exported report identifies these unanswered questions:

-   What is the binding seasonal water budget, and does it apply per
    hectare, per farm or across all planted land?
-   Which crop, planted area, season and minimum acceptable yield should
    be used?
-   What costs are included, and what is the comparable cost period?
-   Which rainfall, supply, water-price and input-cost assumptions
    define alternative cases?
-   What crop price and water--yield response should be used, and are
    mixed irrigation allocations allowed?

## Demo and report

-   **Open the app:**
    https://apps.mongodb-build-lab.com/ae/apps/c4684141-2a01-4b27-accb-cab058ac3913/lifesim/
-   **Detailed analysis:**
    `reports/irrigation-trade-offs-under-a-seasonal-water-constraint.md`

------------------------------------------------------------------------

Built as a decision-intelligence prototype with MongoDB Build Lab.

## 📸 Application Screenshots

### 1. Scenario Studio
![LIFESIM Scenario Studio](screenshots/studio.png)

### 2. Analytics & Comparisons
![LIFESIM Analytics](screenshots/analytics.png)

### 3. History & Reports
![LIFESIM History](screenshots/history.png)

### 4. Smart Agriculture Analysis
![LIFESIM Agriculture Analysis](screenshots/agriculture-results.png)

## 🚀 Live Demo

[Explore LIFESIM](https://apps.mongodb-build-lab.com/ae/apps/c4684141-2a01-4b27-accb-cab058ac3913/lifesim/)

