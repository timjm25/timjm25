<div align="center">

<img src="assets/banner.svg" alt="Tim Maguire: Virtual Pharma and QC Toolbox" width="100%"/>

</div>

Biopharma operations and BD leader (CDMO commercial operations, corporate development, medtech founder) building practical software for two businesses: a virtual pharma and a commercial construction company.

---

## 🧬 Virtual Pharma

Software to run a lean drug developer. One permanent Asset ID follows each program from target to deal, an event bus carries every record between tools, and agents do the legwork while a named person signs every gate.

| Tool | What it does | Repo |
|---|---|---|
| **AssetProgramRegistry** | The spine: one Asset ID linking target, studies, batches, filings, deals and IP | [public](https://github.com/timjm25/AssetProgramRegistry) |
| **PharmaEventBus** | Shared message contracts so every tool publishes and subscribes in one place | [public](https://github.com/timjm25/PharmaEventBus) |
| **PharmaPlatformShell** | One login and roles, an API gateway, Part 11 style e-signature and an audit trail | [public](https://github.com/timjm25/PharmaPlatformShell) |
| **ProgramDirectorAgent** | Carries an asset through cross-functional stage gates; drafts the go/no-go, a person signs | [public](https://github.com/timjm25/ProgramDirectorAgent) |
| **AssetValuationDataRoom** | rNPV valuation, scenarios and a diligence data room built straight from the asset record | [public](https://github.com/timjm25/AssetValuationDataRoom) |
| **VirtualPharmaAgents** | MCP server and bots that run the platform tools together from one question | currently private |
| **AssayResultsHub** | DMTA results keyed to the Asset ID, with variants ranked by endpoint | currently private |
| **CROStudyTracker** | Outsourced nonclinical studies, the IND-ready date and the study that sets it | currently private |
| **SubmissionAssembler** | An IND laid out by CTD section with the evidence each one needs; drafts no regulatory text | currently private |
| **PartnerDataIntake** | Brings CRO and CDMO deliverables, starting with the CoA, back against the right asset | currently private |
| **IPPatentTracker** | Invention disclosures, filings, deadlines and FTO notes per asset | currently private |
| **ProgramFinance** | Budget vs actual, burn, runway and deal milestones per asset | currently private |
| **MilestoneRoyaltyTracker** | Turns signed deal terms into milestones and royalty lines | currently private |
| **ClinicalOpsCore** | CTMS-lite: protocols, site activation, enrollment and visit windows | currently private |

**Next up:** CleanroomProcessFit · CDMOScorecard · SponsorQMS · Part11SignOff · DigitalThreadFeed · RegTimelineFeed

---

## 🏗️ QC Toolbox

Practical tools for Quality Contractors, a commercial construction company working across NJ, NY and PA. They cover the job from finding the right bid to closeout, and one Job ID carries each bid through estimate, proposal, field log and billing. Sample rates only; no client data.

| # | Tool | What it does | Repo |
|---|---|---|---|
| 1 | **BidGoNoGo** | Reads public bid notices, merges duplicates and scores each one go, review or no-go | currently private |
| 2 | **TakeoffEstimator** | Turns takeoff quantities and a cost library into a trade-by-trade estimate with crew days | currently private |
| 3 | **PrevailingWageRates** | Public wage rates by county and trade, applied to estimates and certified payroll checks | currently private |
| 4 | **ProposalPack** | Bundles a scored bid and its estimate into a proposal pack with a forms checklist | currently private |

**Next up:** DailySiteLog · JobReadinessCheck · CrewBoard · VendorListTracker · ChangeOrderTracker · PayAppBuilder

---

<details>
<summary><b>Earlier work</b></summary>

- [Neurodynamics and Cognitive Modeling](https://github.com/timjm25/Neurodynamics-and-Cognitive-Modeling)
- [Automated Theorem Proving (ATP + ITP)](https://github.com/timjm25/Automated-Theorem-Proving-ATP-and-ITP)
- [Hepatic Steatosis Imaging](https://github.com/timjm25/hepatic-steatosis-imaging)
- [Deep Learning for Quantum Entanglement](https://github.com/timjm25/DeepLearning-Quantum-Entaglement)
- [Dynamic Tax-Loss Harvesting Engine](https://github.com/timjm25/Dynamic-Tax-Loss-Harvesting-Engine)

</details>

<sub>Every tool here keeps decisions with people: the software prepares the work, and a named person signs.</sub>
