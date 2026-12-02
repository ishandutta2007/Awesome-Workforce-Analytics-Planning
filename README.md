# Awesome-Workforce-Analytics-Planning

# Top Workforce Analytics & Planning Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Strategic Workforce Planning, People Analytics & Organizational Design*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Workforce Analytics & Planning**. These tools connect HR, finance, and business data to model headcount scenarios, forecast talent needs, analyze attrition drivers, and design organizational structures—moving workforce strategy from static spreadsheets to continuous, evidence-based planning.

**Examples** include SAP SuccessFactors Workforce Analytics, Visier, ChartHop, One Model, Crunchr, Anaplan, Pigment, Orgvue, Workday Prism Analytics, Nakisa, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This section is expanded with active projects for self-hosting HRMS data foundations, constraint-based scheduling, org-chart visualization, and headcount modeling—ideal for HR analysts, people-ops teams, and developers building vendor-neutral workforce planning infrastructure without per-employee SaaS pricing or data lock-in.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[SAP SuccessFactors Workforce Analytics](https://www.sap.com/)**  
  Pre-built metrics packs for HR trend analysis and strategic workforce insights; no longer available for new purchases, with SAP steering customers toward People Intelligence in SAP Business Data Cloud as the successor offering .

- **[Visier](https://www.visier.com/)**  
  People analytics platform with AI-enhanced insights into attrition risk, hiring funnel effectiveness, and hybrid work impact; customers report an average 293% ROI, and Snap Inc. doubled women in tech leadership roles using Visier . Launched Vee Diagnostics in 2026 for statistical explanation of workforce changes with full audit trails .

- **[ChartHop](https://www.charthop.com/)**  
  AI-powered people operations platform connecting workforce, business, and financial data; 2026 releases added an Impact Dashboard for finance-ready headcount cost scenarios with waterfall charts, AI-drafted headcount plans via Ask ChartHop, and a built-in Nine Box talent matrix in Data Explorer .

- **[One Model](https://www.onemodel.co/)**  
  People Data Cloud platform with automated HR data ingestion, pre-built metrics and storyboards, role-based permissions at scale, and One AI for predictive model building (attrition risk, time-to-fill, pay equity) with transparency controls .

- **[Crunchr](https://www.crunchr.com/)**  
  European data-protection-focused people analytics with 400+ pre-built metric definitions, field-level access control, traceable provenance for every number, and unlimited users at every tier; implementation typically takes a few weeks with a dedicated data engineer from week one .

- **[Anaplan](https://www.anaplan.com/)**  
  Connected planning platform with workforce planning spanning headcount expense planning, operational workforce planning, and strategic skills planning; integrates budget submission workflows and position budgeting with HR/talent acquisition systems .

- **[Pigment](https://www.pigment.com/)**  
  Multidimensional planning platform with AI Agents for workforce planning model generation; claims fully functional models (headcount rosters, compensation, attrition forecasting, merit scenarios) can be built in two working days with native integrations to 30+ business applications .

- **[Orgvue](https://www.orgvue.com/)**  
  Enterprise digital twin platform for workforce transformation; named a Luminary in Everest Group's 2026 Work Intelligence & Workforce Redesign Innovation Watch for modeling people, roles, work, and skills as an interconnected system, supporting restructuring, org design, and M&A integration .

- **[Workday Prism Analytics](https://www.workday.com/)**  
  Data hub within Workday for blending people data with external sources; 2026 updates added derived dataset (live) types, transformation canvas enhancements, and app source connections for extended analytics workflows .

- **[Nakisa](https://www.nakisa.com/)**  
  End-to-end workforce planning portfolio with Org Chart, Org Design, and Workforce Planning suites; features AI agent-generated dashboards from text prompts, no dataset upload limits, and per-user (not per-employee) licensing .

## Open-Source GitHub Projects

- **[Frappe HRMS](https://github.com/frappe/hrms)**  
  Leading open-source HRMS covering full employee lifecycle, attendance, leaves, shifts, recruitment, and organizational hierarchy; serves as the employee data foundation for building custom workforce planning algorithms and headcount models .

- **[Ever Gauzy](https://github.com/ever-co/ever-gauzy)**  
  Enterprise business management and HRM suite with employee time tracking, shift scheduling, project capacity planning, department budgeting, and workforce cost analytics .

- **[Timefold Solver](https://github.com/TimefoldAI/timefold-solver)**  
  Open-source AI constraint solver (active evolution of OptaPlanner) specialized in employee shift rostering, nurse scheduling, capacity planning, and labor law compliance optimization .

- **[PyWorkforce](https://github.com/rodrigo-arenas/pyworkforce)**  
  Python library for workforce management implementing Erlang C queuing simulation, capacity planning, and multi-skill shift scheduling using Mixed Integer Linear Programming (MILP) .

- **[Staffjoy v2](https://github.com/Staffjoy/v2)**  
  Production-grade microservices application for small-to-midsize workforce management, with shift scheduling, time tracking, and automated schedule notifications .

- **[Horilla HR](https://github.com/horilla/horilla-hr)**  
  Modern open-source HR software with employee directory, shift assignment, leave tracking, performance appraisals, and onboarding workflows; Docker deployment available .

- **[OrangeHRM](https://github.com/orangehrm/orangehrm)**  
  Comprehensive open-source HRM with employee information management, leave management, attendance tracking, recruitment workflows, and organizational structure mapping .

### Additional Strong Open-Source Options

- **dabeng/OrgChart** — JavaScript organization chart plugin for visualizing reporting structures, department headcounts, and organizational hierarchies with interactive node expansion .
- **bumbeishvili/org-chart** — Customizable D3.js org chart component with expand/collapse animations, departmental subtrees, and custom HTML templates .
- **cognis-digital/orgchart** — CLI utility for generating org charts and headcount models from CSV/HRIS exports; validates reporting cycles and calculates span of control .

**Frameworks for building custom systems**: Combine **Frappe HRMS** or **OrangeHRM** as the employee data foundation, **Timefold Solver** or **PyWorkforce** for constraint-based scheduling and capacity optimization, and **dabeng/OrgChart** or **bumbeishvili/org-chart** for organizational visualization. For headcount modeling from HRIS exports, **cognis-digital/orgchart** provides a lightweight CLI starting point.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Workforce planning tools handle sensitive employee data; self-hosted solutions require proper access controls, anonymization thresholds, and compliance with local privacy regulations (GDPR, CCPA, etc.).
- Open-source HRMS platforms provide the data foundation and scheduling optimization, but true strategic workforce planning (long-range headcount modeling, scenario comparison against financial plans) typically requires custom development or integration with BI/planning tools.
- SaaS platforms listed have their own pricing, data residency, and security certifications—verify current terms and compliance attestations before deployment.
- This list does not constitute HR, legal, or financial advice; evaluate tools against your organization's specific regulatory and operational requirements.

---

**Made for HR analysts, people-ops teams, finance partners, and developers building transparent, self-hostable workforce planning systems.**  
Let's make workforce analytics and planning more open, auditable, and accessible.
