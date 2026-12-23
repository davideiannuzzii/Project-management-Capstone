# European AI Datacenter Conversion Program

Capstone project for the *Project Management* course (04IXTPH, a.y. 2026/27) at Politecnico di Torino.

<p align="center">
  <img src="images/cover.png" alt="Cover of the Program Charter: 20 MW, €607.9M investment, €416.7M NPV, final acceptance on 9 July 2029" width="650">
</p>

The case asks each team to plan the conversion of an existing 18,000 m² industrial building into a **20 MW, liquid-cooled AI datacenter** with two data halls, and to find the execution plan with the highest feasible Net Present Value. We built the integrated schedule, the financial model, the risk register and the program charter, which recommends approving the program.

## Results

| Indicator | Value |
|---|---|
| Net Present Value | €416.7M |
| Risk-adjusted NPV | €408.6M |
| Project IRR | 22.3% |
| Payback | 70 months |
| Total investment | €607.9M |
| WACC | 6.54% (94.6% debt) |
| Minimum annual DSCR | 1.65x |
| Hall A in service | 8 Sep 2028 |
| Hall B in service | 26 Jun 2029 |
| Final Program Acceptance | 9 Jul 2029, 64 days before the deadline |

![Milestone timeline from Notice to Proceed in January 2027 to Final Program Acceptance in July 2029](images/timeline.png)

## Program structure

- **P1 – Facility Conversion**: design, facility equipment, construction, installation and commissioning of the building
- **P2 – AI Platform**: procurement, installation and integration of computing, network and storage
- **P3 – Operations Readiness**: organization, recruitment, procedures, training and handover

![Work breakdown structure with the three projects, 16 work packages, program overheads and their costs](images/wbs.png)

## Key decisions

- **Phased release.** Hall A enters service with the shared infrastructure about ten months before Hall B, so it earns revenue while construction continues.
- **Schedule acceleration.** Both transformer lots are expedited and the compute installation is crashed, because they drive the service dates.
- **Owner-led contracting.** Design, commissioning, platform and operations stay in-house. Major equipment is bought directly through 15 purchase orders, site works go to a CM at Risk with one guaranteed maximum price per hall, and IT installation goes to an integrator.
- **Two loans, one per hall.** Each loan starts repaying when its hall earns revenue and ends in December 2037. The debt share is the highest that keeps every annual DSCR at 1.65x or above.

![Annual and cumulative free cash flow, and annual DSCR, from 2027 to 2037](images/cash_flow_dscr.png)

## Risk management

The register covers 22 entries in seven categories, assessed before and after mitigation on a 1–5 scale for probability and consequence. Four entries score 12 before mitigation; only one stays there after it, the transformer lot that both halls depend on. The plan carries a cost contingency of €2.86M and a time contingency of 14 working days.

![Residual risk exposure by category after mitigation, split into cost contingency and lost sales](images/risk_exposure.png)

## Deliverables

| Deliverable | Content | File |
|---|---|---|
| Program Charter | Governance, scope, budget, milestones, risks, business case, contracting strategy, procurement and logistics plan | [PDF](deliverables/PROGRAM_CHARTER.pdf), [Word](deliverables/PROGRAM_CHARTER.docx) |
| Program Master Plan | Integrated schedule of the three projects, with resources and costs | [MS Project](deliverables/PROGRAM_MASTER_PLAN.mpp) |
| Financial Model | Monthly cash flows, debt sizing, loan ledgers, annual DSCR, NPV, acceleration and procurement decisions | [Excel](deliverables/FINANCIAL_MODEL.xlsx) |
| Program Risk Management Plan | Risk breakdown structure, risk register, rating scales, severity matrix | [Excel](deliverables/PROGRAM_RISK_MANAGEMENT_PLAN.xlsx) |

## Authors

- Davide Iannuzzi ([@davideiannuzzii](https://github.com/davideiannuzzii))
- Simone Di Dio
- Giovanni Giros
- Francesco Iacolare
- Roberto Rosati
- Manfredi Buscemi
- Carmen Guerrero
- Layla Almazan

## Disclaimer

Aurelia AI Infrastructure SpA is a fictional company created for the course. The case briefing, the data workbook and the course slides belong to the instructors and are not included in this repository.

## License

Our deliverables are licensed under a [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/) (CC BY 4.0). See [LICENSE](LICENSE) for details.
