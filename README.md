<div align="center">

<img src="assets/banner.svg" alt="Tim Maguire: Virtual Pharma, LaunchKit and QC Toolbox" width="100%"/>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-timmaguire-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/timmaguire/)
[![X](https://img.shields.io/badge/X-@TimMaguire25-000000?logo=x&logoColor=white)](https://x.com/TimMaguire25)

</div>

Biopharma operations and BD leader (CDMO commercial operations, corporate development, medtech founder) building practical software in three suites: a virtual pharma, a US commercial drug launch, and a commercial construction company.

Every tool keeps decisions with people: agents and scripts prepare the work, and a named person signs. All examples run on fictional sample data.

🔒 = private repo for now. Public repos are linked.

---

## 🧬 Virtual Pharma

Software to run a lean drug developer. One permanent Asset ID follows each program from target to deal, an event bus carries every record between tools, and an MCP agent layer runs them together from one question.

**Platform and agents**
- [**AssetProgramRegistry**](https://github.com/timjm25/AssetProgramRegistry): the spine, one Asset ID linking target, studies, batches, filings, deals and IP
- [**PharmaEventBus**](https://github.com/timjm25/PharmaEventBus): shared message contracts so every tool publishes and subscribes in one place
- [**PharmaPlatformShell**](https://github.com/timjm25/PharmaPlatformShell): one login and roles, an API gateway, e-signature and an audit trail
- [**ProgramDirectorAgent**](https://github.com/timjm25/ProgramDirectorAgent): carries an asset through stage gates and drafts the go/no-go; a person signs
- **VirtualPharmaAgents** 🔒: MCP server and bots that run the whole platform from one question
- **DigitalThreadFeed** 🔒: one traced thread per asset, target to filing, with gaps and dead letters
- **Part11SignOff** 🔒: Part 11 style signatures bound to the record, broken if the content changes

**Discovery to IND**
- **AssayResultsHub** 🔒: assay results keyed to the Asset ID, with variants ranked by endpoint
- **CROStudyTracker** 🔒: outsourced nonclinical studies and the study that sets the IND-ready date
- **PartnerDataIntake** 🔒: brings CRO and CDMO deliverables back against the right asset
- **SubmissionAssembler** 🔒: an IND laid out by CTD section with the evidence each one needs
- **CleanroomProcessFit** 🔒: fits a process to a cleanroom suite against EU GMP Annex 1 and ISO 14644
- **CDMOScorecard** 🔒: quarterly CDMO scorecard from lots, deviations, CAPAs and audits

**Clinical, quality and safety**
- **ClinicalOpsCore** 🔒: protocols, site activation, enrollment and visit windows
- **ClinicalSupplyForecast** 🔒: clinical drug supply forecast from enrollment, with stockout and order-by dates
- **SponsorQMS** 🔒: the sponsor's own QMS, with controlled documents, training and quality agreements
- **RegTimelineFeed** 🔒: agency letters to confirmed facts, designations and slips against baseline
- **SafetySignalHub** 🔒: adverse event cases, disproportionality signals and expedited report clocks

**Value, money and deals**
- [**AssetValuationDataRoom**](https://github.com/timjm25/AssetValuationDataRoom): rNPV valuation, scenarios and a diligence data room from the asset record
- **PatientPopulationModel** 🔒: sourced low, base and high patient funnels per asset and market
- **PortfolioAllocator** 🔒: ranks work packages by risk-adjusted value per dollar against a runway policy
- **ProgramFinance** 🔒: budget vs actual, burn, runway and deal milestones per asset
- **IPPatentTracker** 🔒: invention disclosures, filings, deadlines and FTO notes per asset
- **MilestoneRoyaltyTracker** 🔒: turns signed deal terms into milestones and royalty lines

---

## 🚀 LaunchKit

A toolkit for a US commercial drug launch: launch planning, pricing and gross-to-net, payer access, government pricing and rebates, supply and trade, patient services, field force, and medical and compliance. Each tool is a small, tested program with its own event contract, and an MCP server and workflow layer tie them together. All repos are private for now.

**A few to start with**
- **LaunchReadinessTracker** 🔒: every launch task with an owner and a date counted back from launch, gate status and a drafted go/no-go
- **GrossToNetModel** 🔒: list price to net price after every government and commercial deduction, by channel and scenario
- **AccessCoverageMonitor** 🔒: plan-by-plan formulary position each week, what moved and a lives-weighted access score
- **GovPriceCalculator** 🔒: AMP, Best Price, ASP and Non-FAMP from one sales ledger, on the filing calendar
- **SpecialtyPharmacyHub** 🔒: every referral from specialty pharmacy intake to first dose, on one set of stages
- **LaunchKitMCP** 🔒: MCP server exposing the suite to agents, with every decision held for a named person

<details>
<summary><b>All LaunchKit tools by area</b></summary>

- **Launch planning and insight:** LaunchReadinessTracker, LaunchKPIScorecard, WeeklyLaunchBrief, LaunchAnalogForecaster, CompetitorLaunchWatch, ATUSurveyTracker, SourceOfBusinessTracker, TimeToFirstInjection, BrandBudgetTracker, DigitalCampaignMetrics, DataVendorRegistry
- **Pricing and market access:** GrossToNetModel, LaunchPriceCorridor, PayerDossierBuilder, AccessCoverageMonitor, PayerAccountPlanner, PayerContractManager, FormularyDecisionLog, MedicaidPDLTracker, BudgetImpactModel, CostEffectivenessModel, SiteOfCareEconomics, PullThroughPlanner, MedicareIRAPlanner, InflationRebateEstimator
- **Government pricing, rebates and trade:** GovPriceCalculator, StatePriceReporting, MedicaidRebateValidator, DuplicateDiscountGuard, ContractPharmacyPolicy, RebateAccrualTrueUp, GPOContractDesk, ChargebackReconciler, DSAFeeCalculator, PartBReimbursementTracker, ReturnsCreditDesk, OrderToCashMonitor, CustomerMasterCheck, StateLicenseTracker
- **Supply and distribution:** DemandSupplyForecast, ChannelInventoryMonitor, DSCSATraceCheck, ImportEntryTracker, BridgeSupplyTracker, ColdChainExcursionLog, VendorSLAScorecard
- **Patient services:** SpecialtyPharmacyHub, InjectionAdherenceWatch, CopayProgramMonitor, AppealLetterDrafter, PatientAssistanceDesk, PatientConsentRegistry, FieldReimbursementDesk, InjectionSiteActivator
- **Field force and marketing:** HCPTargetingScore, FieldCallPlanner, FieldForceSizer, IncentiveCompCalculator, HCPEngagementSequencer, SpeakerProgramManager, FieldTrainingCompliance, KOLEngagementMap
- **Medical, compliance and safety:** MLRReviewDesk, MedInfoResponseDesk, MSLInsightCapture, CongressPlanner, PublicationPlanner, AdBoardManager, FMVRateCard, OpenPaymentsReporter, CommercialAEIntake, MarketResearchAEReconciler, REMSCertTracker, LabelChangeRollout
- **Platform:** LaunchKitMCP, LaunchKitWorkflows

</details>

---

## 🏗️ QC Toolbox

Practical tools for Quality Contractors, a commercial construction company working across NJ, NY and PA. They cover the job from finding the right bid to closeout, and one Job ID carries each bid through estimate, proposal, field log and billing. Sample rates only; no client data. All repos are private for now.

| Stage | Tool | What it does |
|---|---|---|
| Find and win work | **BidGoNoGo** 🔒 | Reads public bid notices, merges duplicates and scores each one go, review or no-go |
| | **PublicBidCompliance** 🔒 | Pre-bid gate on registrations, bonding, prequal and forms, for us and every listed sub |
| | **VendorListTracker** 🔒 | Bid-portal and vendor registrations, renewals and the documents each one needs |
| | **PrimeQuoteTracker** 🔒 | One public job quoted to several primes: versions, scope differences and follow-ups |
| | **BidResultsTracker** 🔒 | Public bid results: how our number ran against the low bid and the field, by trade, agency and competitor |
| Estimate and propose | **TakeoffEstimator** 🔒 | Takeoff quantities and a cost library to a trade-by-trade estimate with crew days |
| | **PrevailingWageRates** 🔒 | Public wage rates by county and trade, applied to estimates and certified payroll |
| | **ProposalPack** 🔒 | A scored bid and its estimate bundled into a proposal pack with a forms checklist |
| | **WarehouseRepairEstimator** 🔒 | Fast pricing for common warehouse repairs from simple field measurements |
| | **CapexPlanner** 🔒 | A building condition walk to a priced five-year repair and capital plan |
| | **WorkRequestDesk** 🔒 | Repair requests from property managers: triage, quick quote, schedule and recurring visits |
| Run the job | **JobReadinessCheck** 🔒 | Pre-mobilization checklist and readiness score so a job starts without the boss on site |
| | **DailySiteLog** 🔒 | Phone-friendly daily log: crew hours, delays, deliveries and lean-waste tags |
| | **CrewBoard** 🔒 | Crews and leads across active sites, with overtime flags and sites without a lead |
| | **SubComplianceTracker** 🔒 | Each sub's insurance, registrations, subcontract and lien waivers, gating pay and site access |
| | **SubmittalRFILog** 🔒 | Submittals and RFIs with ball-in-court, due dates and what each one holds up |
| | **ChangeOrderTracker** 🔒 | Field changes priced, approved and rolled into revised contract value |
| Bill and close | **PayAppBuilder** 🔒 | Schedule of values and monthly progress billing with retainage |
| | **JobCostReport** 🔒 | Budget vs actual by cost code, cost to complete and over/under billing |
| | **PunchList** 🔒 | Punch items by room, trade and crew, with owner sign-off |
| | **CloseoutPackager** 🔒 | Closeout package index: warranties, O&M manuals, as-builts, lien waivers and what is missing |

---

## 🔬 Research and earlier projects

**AI research**
- [QuantumAgent](https://github.com/timjm25/QuantumAgent): multi-agent AI scientist platform for quantum computing and chemistry research
- [Automated Theorem Proving (ATP + ITP)](https://github.com/timjm25/Automated-Theorem-Proving-ATP-and-ITP): agent platform proving theorems with Lean, Isabelle, Rocq, Z3, Vampire and LLMs
- [Neuro-Symbolic Mathematics](https://github.com/timjm25/Algorithmic-AI-Discovery-Neuro-Symbolic-Mathematics-): neural-guided proof search and symbolic regression prototypes
- [Mathematical Discovery Navigator](https://github.com/timjm25/Mathematical-Philosophy-Computational-Appraisals-): ranks promising conjectures over a concept knowledge graph
- [Deep Learning for Quantum Entanglement](https://github.com/timjm25/DeepLearning-Quantum-Entaglement): neural net plus exact maths to detect and quantify entanglement
- [LSTM Robotics](https://github.com/timjm25/LSTM_Robotics): video-conditioned ConvLSTM policy for robot pick-and-place
- [elenchus](https://github.com/timjm25/elenchus): browser app for mapping philosophical arguments as premise and objection trees

**Life science**
- [Hepatic Steatosis Imaging](https://github.com/timjm25/hepatic-steatosis-imaging): quantifies fat droplets in liver histology images
- [Metabolic Engineering](https://github.com/timjm25/Metabolic-Engineering): stoichiometric metabolic modelling (FBA, MFA, MCA) with a hepatocyte example
- [Neurodynamics and Cognitive Modeling](https://github.com/timjm25/Neurodynamics-and-Cognitive-Modeling): simulates neurons, brain networks and cognitive models

**Finance and learning**
- [LSTM Financial Models](https://github.com/timjm25/LSTM_BL): LSTM options pricing and Black-Litterman portfolio views
- [Dynamic Tax-Loss Harvesting Engine](https://github.com/timjm25/Dynamic-Tax-Loss-Harvesting-Engine): finds and ranks tax-loss harvesting trades with wash-sale checks
- [Stock Portfolio Rebalancer](https://github.com/timjm25/stock-portfolio-rebalancer): CLI that tells you which shares to buy or sell to rebalance
- [Machine Learning Models Guide](https://github.com/timjm25/machine-learning-models-guide): runnable example scripts, one per model family

Also private: an earlier set of CDMO manufacturing, quality and commercial tools.
