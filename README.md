# CascadeWater Research

[![Documentation](https://github.com/dadiyorto-wendi/cascadewater-research/actions/workflows/docs.yml/badge.svg)](https://github.com/dadiyorto-wendi/cascadewater-research/actions/workflows/docs.yml)

Research on compound heat, drought and wildfire hazards across Europe, with
particular attention to water availability, firefighting, electricity systems,
nuclear cooling and cross-border critical-infrastructure cascades.

## Read online

The documentation site will be available at:

**https://dadiyorto-wendi.github.io/cascadewater-research/**

GitHub Pages must be configured to publish from the **gh-pages** branch after
the first successful documentation workflow.

## Documents

| Document | Purpose |
|---|---|
| [Research summary](docs/europe_compound_climate_infrastructure_summary.md) | Concise findings, infrastructure implications, metrics and priority actions |
| [Deep-research report](docs/europe_compound_climate_infrastructure_deep_research.md) | Full evidence synthesis, equations, tables, diagrams, case studies and modelling framework |

**Evidence cutoff:** 3 August 2026.

The July–August 2026 European emergency was evolving at the cutoff. Operational
claims are time-stamped, and rapid attribution evidence is identified separately
from peer-reviewed research.

## Preview locally

Create an isolated Python environment and install the pinned documentation
dependency:

~~~bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install --requirement requirements.txt
~~~

Start the live preview:

~~~bash
mkdocs serve
~~~

Then open <http://127.0.0.1:8000/>.

Validate the production build:

~~~bash
mkdocs build --strict
~~~

Generated site files are written to **site/** and are intentionally excluded
from version control. Each push to **main** runs the documentation workflow and
publishes the site to the **gh-pages** branch.

## Repository scope

The synthesis links to peer-reviewed journals, European institutions, system
operators, regulators and clearly labelled current-event reporting. It
distinguishes fire weather from fire impacts, water withdrawal from consumption,
and controlled electricity-production shutdowns from nuclear-safety failures.
