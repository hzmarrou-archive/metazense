# Metazense: Requirements (Phase 1)

| Field | Value |
|---|---|
| Document ID | MZ-REQ-001 |
| Version | 0.7 (draft) |
| Date | 2026-12-02 |
| Status | Draft for review |
| Writing standard | ASD-STE100, approximately 80%. Deviations: product names, technical names, requirement keywords. |

### Change history

| Version | Change |
|---|---|
| 0.1 | First draft. One document for Metazense, AutoSure and the evaluation. |
| 0.2 | Metazense is a new platform. OpenMetadata is an input only. |
| 0.3 | Separation into three projects: Metazense, AutoSure, Metazense evaluation. This document contains the Metazense requirements only. The AutoSure requirements (old FR-AS) are in `autosure/docs/01-requirements.md`. The evaluation requirements (old FR-EVAL) are in `metazense-eval/docs/01-requirements.md`. |
| 0.4 | Decisions closed: MZ-D-01 (AI model: Azure OpenAI in our own Azure subscription) and MZ-D-02 (primary output: ArchiMate export). BR-07 and NFR-01 changed. New requirements FR-LNK-07, FR-LNK-08, NFR-11. |
| 0.5 | The linker uses AI as its main method (FR-LNK-09 to FR-LNK-13). Model: "GPT 5 ASTRA" through Azure OpenAI (FR-LNK-07). |
| 0.6 | Concrete scenarios added (Section 9.1). Main Phase 1 scenario: data duplication and data product discovery. Second scenario: cause of a slow process step. New: CQ-16 to CQ-21, FR-COL-15 to FR-COL-20, FR-CNS-07, FR-PRV-06, FR-DUP, FR-DPC, MZ-D-04. |
| 0.7 | Position (Section 3.1). General diagnosis model: symptom, mechanism, cause hypothesis, recommendation, decision. Operating model as a fifth area of the Digital Blueprint. Diagnostic packs with the rule of two (Section 9.2). New: BR-11, BR-12, CQ-22, CQ-23, FR-COL-21 to FR-COL-23, FR-DIAG-01 to FR-DIAG-12, NFR-12. |

---

## 1. About this document

This document gives the requirements for Metazense. It tells what the system must do. It does not tell how the system does it.

The specifications tell how the system does it. We write the specifications after the requirements are approved. We start to write code after the specifications are approved.

### 1.1 Separation rule

Metazense is one of three separate projects:

| Project | Purpose |
|---|---|
| `metazense` | The platform (this project). |
| `autosure` | A test enterprise. Metazense scans it as if it is a customer. |
| `metazense-eval` | The evaluation harness. It compares the Metazense output with the ground truth of the test enterprise. |

This project MUST NOT contain knowledge of the test enterprise. Do not read the `autosure` or the `metazense-eval` projects when you work on Metazense. The examples in this document use a neutral "order" domain for this reason.

### 1.2 Document set

| No. | Document | Content | Status |
|---|---|---|---|
| 01 | `01-requirements.md` | What Metazense must do (this document) | Draft |
| 02 | `02-blueprint-ontology-spec.md` | Element types, relation types, ArchiMate mapping | To do |
| 03 | `03-connector-spec.md` | How Metazense reads metadata platforms | To do |
| 04 | `04-collector-spec.md` | How Metazense reads raw sources | To do |
| 05 | `05-consolidation-spec.md` | How Metazense merges elements from different inputs | To do |
| 06 | `06-linker-spec.md` | How the linker connects the layers | To do |
| 07 | `07-views-export-mcp-spec.md` | Views, queries, ArchiMate export, MCP | To do |
| 08 | `08-deployment-spec.md` | Azure virtual machine, laptop, Docker Compose, security | To do |
| 09 | `09-diagnosis-and-packs-spec.md` | The general diagnosis model, the cause categories and the pack structure (FR-DIAG) | To do |
| 10 | `10-pack-dp01-duplication-spec.md` | Diagnostic pack DP-01: data duplication (FR-DUP, FR-DPC) | To do |
| 11 | `11-pack-dp02-process-delay-spec.md` | Diagnostic pack DP-02: process delay | To do |

### 1.3 Requirement keywords

| Keyword | Meaning |
|---|---|
| MUST | The requirement is mandatory. |
| SHOULD | The requirement is recommended. If you do not obey it, write the reason. |
| MAY | The requirement is optional. |

Each requirement has an identifier (for example, `FR-COL-01`). Use this identifier in the specifications, the tests and the commits.

---

## 2. The problem

An Enterprise Architect (EA) must know the current architecture of the enterprise. The EA uses this knowledge to find problems and to plan a future architecture.

Today, this knowledge is not reliable:

- People enter the data in EA repositories manually. The data quickly becomes old.
- Interviews take much time. The answers are not complete and are not always correct.
- Each tool shows only one layer. Data catalogs show data. Code tools show code. Process mining tools show processes.
- No tool connects the layers. Thus, the EA cannot follow a business process down to the code, the data and the infrastructure.

Example: the EA cannot answer this question with confidence: "Which applications, APIs and tables support the order approval step?"

A second example: the data team cannot say how many copies of the same data exist, who uses each copy, what each copy costs and which KPI definition is correct. Each team prepares the same data again for its reports and AI use cases. Nobody can decide which copies to keep, because nobody has the evidence.

---

## 3. The solution

### 3.1 Position

| Layer | Text | Use |
|---|---|---|
| Category | **Evidence-based diagnosis for enterprise architecture** | Under the name, in the product category |
| Headline | **See how your enterprise really works, before you change it.** | Title of the website, first slide |
| Explanation | Metazense shows how your enterprise really works. It connects visible symptoms to their causes across processes, applications, data, technology and the operating model, with evidence, before you choose a solution. | First paragraph |
| Example (pack DP-01) | Duplication is a symptom. Metazense shows the cause in your operating model. | Presentation of the duplication pack |

### 3.2 Description

Metazense is a new platform. It has its own model, its own store and its own interfaces.

Metazense collects evidence from the systems of an enterprise. Evidence is source code, configuration, database schemas, event logs, traces, infrastructure definitions and documents.

Metazense makes one connected model from this evidence. This model is the **Digital Blueprint**. The Digital Blueprint connects four layers (business, application, data and technology) and the **operating model**: teams, ownership, decision rights, request processes, funding and capacity.

Each element and each relation in the Digital Blueprint has a link to its evidence. Each element and each relation also has a confidence value.

The EA uses the Digital Blueprint for these tasks:

1. To see the current architecture.
2. To analyze the impact of a change.
3. To find architecture problems.
4. To plan a future architecture.

Metazense gets evidence from two types of input:

1. **Metadata platforms.** These are tools that already collect metadata. Examples: OpenMetadata, DataHub, Microsoft Purview, Collibra, LeanIX, ServiceNow CMDB. Metazense reads them through their APIs. Metazense does not repeat the work that these tools already do.
2. **Raw sources.** These are the systems of the enterprise. Examples: source code, configuration, event logs, traces, process definitions, documents, infrastructure definitions. Metazense reads them with its own collectors. These collectors give the code layer (Metacode) and the process layer (Metaprocess). Metadata platforms do not give these layers.

Different inputs often give different facts about the same element. Metazense finds the elements that are the same, keeps the evidence of each input and shows the conflicts. This is **consolidation**.

Then the **linker** finds the relations between elements in different layers. No single input gives these relations. The linker is the main value of Metazense.

In Phase 1, OpenMetadata is the only metadata platform.

### 3.3 Diagnosis

Teams often see a symptom and go directly to a technical solution. Metazense follows the full chain before a decision:

```
 Symptom ──► Mechanism ──► Cause (often in the operating model) ──► Recommendation ──► Decision
 (visible)    (how it occurs)   (why it occurs)                       (what to change)      (by a person)
```

Example: a team copies a table each night (symptom). A scheduled job makes the copy (mechanism). The team made the job two days after its access request was rejected (cause: access friction). Recommendation: a shorter access process with a clear owner (process fix, not technology).

Metazense gives each cause as a **hypothesis** with evidence and a confidence value. A person confirms it. Metazense also writes interview questions to test each hypothesis.

### 3.4 Diagnostic packs

The Metazense engine is general: collect, consolidate, link, build the Digital Blueprint. Each use case is a **diagnostic pack** that uses the engine. A pack contains its questions, its symptom detectors, its cause categories, the evidence it needs and its report. A new use case is a new pack. The engine does not change.

---

## 4. Definitions

Use these terms with these meanings only.

| Term | Definition |
|---|---|
| Collector | A component that reads one type of raw source and writes evidence. |
| Competency question | A question that the EA must be able to answer with the Digital Blueprint. |
| Confidence | A number from 0.0 to 1.0. It shows how sure Metazense is that an element or a relation is correct. |
| Connector | A component that reads one metadata platform through its API and writes evidence. |
| Consolidation | The process that finds the same element in different inputs, merges it, keeps the evidence of each input and marks the conflicts. |
| Digital Blueprint | The connected model of the enterprise. It contains elements and relations from the four layers and the operating model. |
| Diagnostic pack | A package for one use case: questions, symptom detectors, cause categories, required evidence and a report. It uses the Metazense engine. |
| Data product | A set of data with a business purpose, an owner and consumers. Example: "Order Fulfilment Performance". |
| Data product contract | A document that defines a data product: purpose, sources, owner, meaning, quality, refresh, security, consumers, cost, lineage, change rules and lifecycle. Metazense uses the Open Data Contract Standard (ODCS). |
| Duplication | One of these types: a physical copy, a repeated transformation, a conflicting metric definition, or a repeated access-control process. A duplication is not always bad. |
| Duplication finding | One duplication that Metazense found, with its evidence, its consumers, its cost, a probable reason and a proposed action. |
| Duplication register | The list of all duplication findings of one scope (for example one data product). |
| EA | Enterprise Architect. The primary user of Metazense. |
| Element | One item in the Digital Blueprint. Examples: a business process, an application, a table, a container. |
| Evidence | A fact from an input, with its location. Example: "File `OrderController.cs`, line 42, calls `POST /customers/validate`." |
| FOCUS | FinOps Open Cost and Usage Specification. A standard format for cost data. |
| Input | A connector or a collector. |
| Layer | One of four levels of the architecture: business, application, data, technology. The operating model is a fifth area across the layers. |
| Linker | The component that finds relations between elements in different layers. |
| Metacode | Elements and relations that come from code and configuration. |
| Metadata | Elements and relations that come from data assets. Examples: schemas, tables, columns, lineage. |
| Metadata platform | An existing tool that collects metadata. Examples: OpenMetadata, DataHub, Purview, LeanIX. |
| Metaprocess | Elements and relations that come from business processes. Examples: process steps, sequence, actors. |
| Metric | A business measure with a formula. Example: "order lead time". Also called KPI. |
| Mechanism | How a symptom occurs, with evidence. Example: "a nightly job copies the table". |
| Operating model | How the enterprise organizes its work: teams, ownership, decision rights, request processes (access, change, purchase), funding and capacity. |
| OpenMetadata | An open-source metadata platform (Apache-2.0). In Phase 1, it is the only metadata platform that Metazense reads. |
| Physical copy | A table or a file that contains the same or similar data as another table or file, and uses its own storage. A view is not a physical copy. |
| Provenance | The record of the evidence for an element or a relation. |
| Raw source | A system of the enterprise that Metazense reads directly. Examples: a code repository, an event log, a document. |
| Relation | A connection between two elements. Example: "Process step *Order Approval* uses API endpoint `POST /orders/{id}/approve`." |
| Scan | One full run of all inputs, consolidation and the linker. The result is one version of the Digital Blueprint. |
| Scan target | The configuration that tells Metazense which sources of one enterprise to read, and how to get access. |
| Semantic model | A layer in a BI tool that defines tables, relations and metrics for reports. Example: a Power BI semantic model. |
| Symptom | A visible problem that a pack detector finds. Example: a copy, a slow step, two applications for one capability. |
| Cause hypothesis | A probable cause of a symptom, with a category, evidence, a confidence value and interview questions. A person confirms or rejects it. |
| Recommendation | A proposed fix for a cause, with a fix type: process, ownership, governance, technology, or no change. |
| Rule of two | Build two packs concretely before we make the general pack interface. |
| Source trust | A value that shows how much Metazense trusts one input compared to other inputs. |

---

## 5. Users

| User | Need | Priority |
|---|---|---|
| Enterprise Architect | See the current architecture across all layers. Analyze impact. Plan a future architecture. | Primary |
| Solution Architect | Know the dependencies of one application before a change. | Secondary |
| Data Architect | Know where data comes from, where it goes and which process uses it. | Secondary |
| Chief Data Officer, data platform owner | Know the copies, the cost and the owners of the data. Decide which copies to keep. | Primary for scenario SC-A |
| FinOps team | Know the cost of each copy and each workload. | Secondary |
| Data Protection Officer | Know where personal data occurs and where it goes. | Secondary |
| AI agent | Ask questions about the architecture through MCP. Example: the AI assistant of a developer. | Secondary |

---

## 6. System context

```
   ┌──────────────────────── Enterprise (customer or test enterprise) ───────────────┐
   │  Source code · configuration · databases · event broker · event logs · traces   │
   │  · documents · infrastructure definitions                                       │
   └──────────────┬──────────────────────────────────────────────┬───────────────────┘
                  │ scanned by                                   │ read only
   ┌──────────────▼───────────────┐                              │ (scan target)
   │ Metadata platforms           │                              │
   │ Phase 1: OpenMetadata        │                              │
   │ Later: DataHub, Purview,     │                              │
   │ LeanIX, CMDB, ...            │                              │
   └──────────────┬───────────────┘                              │
                  │ API, read only                               │
   ┌──────────────▼──────────────────────────────────────────────▼───────────────────┐
   │ Metazense                                                                        │
   │   Connectors (metadata platforms)  │  Collectors (raw sources)                   │
   │                  │                                  │                            │
   │                  ▼                                  ▼                            │
   │        Evidence store ──► Consolidation ──► Linker ──► Digital Blueprint         │
   │                                                       (own store, versions)      │
   │                                                            │                     │
   │                                                            ▼                     │
   │                     EA views · queries · ArchiMate export · MCP                  │
   └──────────────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Scope

### 7.1 In scope for Phase 1

- One connector for a metadata platform: OpenMetadata.
- Collectors for raw sources: code, API definitions, event broker configuration, infrastructure definitions, event logs, traces, process definitions, documents.
- Consolidation of the evidence from all inputs.
- The linker for the four layers.
- The Metazense store for the Digital Blueprint.
- Provenance and confidence for each element and each relation.
- Queries for the competency questions (Section 10).
- Export to ArchiMate.
- Change detection between two scans.
- A review function for the EA (accept or reject elements and relations).
- Duplication analysis and the duplication register for one data product (scenario SC-A).
- A draft data product contract in ODCS format.
- Collectors for warehouse query and access history, BI semantic models, cost exports, access policies and file shares.

### 7.2 Out of scope for Phase 1

- Automatic proposals for a future architecture. This is Phase 2. Phase 1 must only give the data that these proposals need.
- Connectors for metadata platforms other than OpenMetadata.
- A full graphical user interface. Phase 1 can use Archi, a query console and simple pages.
- Kubernetes deployment.
- Connectors for Snowflake and Power BI. The connector design MUST permit them (FR-CON-06). We add them before the first customer pilot (decision MZ-D-04).
- Automatic actions on the enterprise (for example: delete a copy). Metazense only proposes. People decide and act.

---

## 8. Business requirements

| ID | Requirement |
|---|---|
| BR-01 | Metazense MUST make a Digital Blueprint of an enterprise from evidence only. It MUST NOT use manual input to make the model. |
| BR-02 | The Digital Blueprint MUST connect the business, application, data and technology layers, and the operating model. |
| BR-03 | The EA MUST be able to see the evidence for each element and each relation. |
| BR-04 | The EA MUST be able to find the impact of a change before the change occurs. |
| BR-05 | Metazense MUST show what changed between two scans. |
| BR-06 | Metazense MUST give an output that an external harness can measure. See FR-EXP-03. |
| BR-07 | All components MUST run on infrastructure that we control. Metazense MUST NOT send enterprise data to a service outside this infrastructure. The AI model service (Azure OpenAI) MUST be in an Azure subscription that we control. For a customer, it MUST be in an Azure subscription that the customer controls. |
| BR-08 | Metazense MUST consolidate the metadata from many inputs into one Digital Blueprint. It MUST use existing metadata platforms as inputs and MUST NOT repeat their collection work. |
| BR-09 | Metazense MUST NOT depend on one metadata platform. We MUST be able to add or remove a metadata platform without a change to the Digital Blueprint model. |
| BR-10 | Metazense MUST NOT contain rules or names that are specific to one enterprise. All knowledge of an enterprise MUST come from its scan. |
| BR-11 | Metazense MUST connect symptoms to their probable causes, with evidence, before it recommends a solution. It MUST consider causes in the operating model, not only technical causes. |
| BR-12 | Metazense MUST grow through diagnostic packs. A new pack MUST NOT need a change to the engine. |

---

## 9. Use cases

| ID | Use case | Actor | Phase |
|---|---|---|---|
| UC-01 | See the current architecture of one business process, from process steps to infrastructure. | EA | 1 |
| UC-02 | Trace one process step to its applications, API endpoints, tables and containers. | EA, Solution Architect | 1 |
| UC-03 | Analyze the impact of a change. Examples: remove an application, change a table, change an API. | EA, Solution Architect | 1 |
| UC-04 | Find architecture problems. Examples: duplicate functions, tight coupling, integrations without documentation, documents that do not agree with the code. | EA | 1 |
| UC-05 | See the changes between two scans (architecture drift). | EA | 1 |
| UC-06 | Export the Digital Blueprint to an EA tool in ArchiMate format. | EA | 1 |
| UC-07 | Ask a question about the architecture through MCP. | AI agent | 1 |
| UC-08 | Get a proposal for a future architecture, with reasons and evidence. | EA | 2 |
| UC-09 | Review the elements and relations that Metazense proposes. Accept, reject, merge or split them. | EA | 1 |
| UC-10 | Trace one data product from its source systems, through the warehouse and the BI tools, to its consumers. | Data architect, CDO | 1 |
| UC-11 | Find and classify the duplication of one data product. Get a duplication register with a proposed action for each finding. | Data architect, CDO | 1 |
| UC-12 | Get a draft data product contract from the evidence. | Data architect, data product owner | 1 |
| UC-13 | Find the slowest steps of a process and the technical elements that cause the delay. | EA, process owner | 1 |

### 9.1 Scenarios

The scenarios make the use cases concrete. Each scenario has a person, a problem, a question and a result. The concrete demo versions of these scenarios are in the test enterprise project. This document gives the general form only.

| ID | Scenario | Person | Question | Result | Use cases | Priority |
|---|---|---|---|---|---|---|
| SC-A | **Data duplication as a symptom of the operating model** | CDO, data architect, EA | "How many copies of this data product exist, who uses them, what do they cost, which metric definition is correct, and why do the copies exist?" | Duplication register with evidence, usage, cost, business context, probable operating-model causes and a proposed action for each finding. Draft data product contract. | UC-10, UC-11, UC-12 | **1 (main)** |
| SC-B | **Cause of a slow process step** | Process owner, EA | "Which step is slow, and which system causes it?" | Process view with waiting times, linked to the applications, jobs and tables of each step, with probable operating-model causes. | UC-01, UC-02, UC-13 | 2 |
| SC-C | **Replace an application** | EA | "What depends on this application?" | Impact view: process steps, callers (including callers that are not documented), tables, reports. | UC-03, UC-06 | 3 |
| SC-D | **Personal data map** | Data Protection Officer | "Where does personal data occur, and where does it go?" | Personal data in tables, copies, event payloads and files, with lineage. | UC-03 | 3 |
| SC-E | **Architecture drift** | EA | "Is the architecture still what we designed?" | Change report between two scans. Differences between the documents and the evidence. | UC-04, UC-05 | 4 |
| SC-F | **Change impact for a developer** | Developer, through an AI assistant | "What breaks if I change this column?" | Code, pipelines, reports, metrics and process steps that use the column. | UC-03, UC-07 | 3 |
| SC-G | **Current architecture baseline** | New EA, consultant | "What does this enterprise have?" | ArchiMate model with process, application, data and technology views. | UC-01, UC-06 | Base for all |

### 9.2 Diagnostic packs

| Pack | Name | Scenario | Phase |
|---|---|---|---|
| DP-01 | Data duplication | SC-A | 1 |
| DP-02 | Process delay | SC-B | 1 |
| DP-03 | Personal data exposure | SC-D | 2 |
| DP-04 | Architecture governance drift | SC-E | 2 |
| DP-05 | Application overlap (several applications for one capability) | — | 2 |
| DP-06 | Hidden integration dependencies | — | 2 |
| DP-07 | Technology cost and waste | — | 2 |

Scenarios SC-C (replace an application), SC-F (change impact) and SC-G (current architecture) are engine functions (queries, impact views, export), not packs.

Rule of two (FR-DIAG-12): we build DP-01 and DP-02 concretely. Then we make the general pack interface from the parts that they share.

### 9.3 Differentiators for scenario SC-A

A data catalog or a warehouse alone can find unused tables and most lineage inside the warehouse. SC-A MUST show more than this. Metazense MUST:

1. Find copies outside the catalog: copies that jobs, scripts or people make, and files on file shares.
2. Find metrics with the same name and different formulas, and metrics with different names and the same formula, across BI tools and transformation code.
3. Connect each copy to its business context: owner, team, consumers, process and probable purpose.
4. Give a register that a skeptical CIO can defend: each line has its evidence, and a person makes each decision.
5. Explain why the copies exist: probable causes in the operating model, with evidence and interview questions.

---

## 10. Competency questions

The EA must be able to answer these questions with the Digital Blueprint. The questions are generic. They apply to each enterprise. The evaluation project makes concrete versions of these questions for its test enterprise.

| ID | Question | Layers | Use case |
|---|---|---|---|
| CQ-01 | Which steps does a selected business process have, and in which sequence? | Business | UC-01 |
| CQ-02 | Which application supports each step of a selected process? | Business, Application | UC-01, UC-02 |
| CQ-03 | Which API endpoints does a selected process step call? | Business, Application | UC-02 |
| CQ-04 | Which tables does a selected process step write to? | Business, Data | UC-02 |
| CQ-05 | Which business capability does each application support? | Business, Application | UC-01 |
| CQ-06 | Which applications call a selected application, and through which interface? | Application | UC-03 |
| CQ-07 | If we remove a selected application, which process steps stop? | All | UC-03 |
| CQ-08 | If we change a selected column, which code, pipelines, reports and process steps must change? | Data, Application, Business | UC-03 |
| CQ-09 | Where does personal data occur, and where does it go? | Data, Application | UC-03 |
| CQ-10 | Which events does a selected application publish, and which components consume them? | Application, Technology | UC-02 |
| CQ-11 | On which containers and databases does each application run? | Application, Technology | UC-01 |
| CQ-12 | Which integrations exist in the code but not in the documents? | Application | UC-04 |
| CQ-13 | Which statements in the documents do not agree with the code? | All | UC-04 |
| CQ-14 | What changed in the architecture between scan N and scan N+1? | All | UC-05 |
| CQ-15 | Which elements have a low confidence, and why? | All | UC-01, UC-09 |
| CQ-16 | Which physical copies of a selected data asset exist, where are they, and how are they made? | Data, Application | UC-11 |
| CQ-17 | Which metrics have the same name but different formulas, or different names but the same formula? | Data, Business | UC-11 |
| CQ-18 | Which copies have no reads since a selected date, and what do they cost each month? | Data, Technology | UC-11 |
| CQ-19 | Who owns each copy, which teams and processes use it, and what is its probable purpose? | Business, Data | UC-11 |
| CQ-20 | What are the sources, transformations, copies and consumers of a selected data product? | All | UC-10 |
| CQ-21 | Which steps of a selected process have the longest waiting time, and which technical elements realize these steps? | Business, Application, Technology | UC-13 |
| CQ-22 | Which operating-model causes explain the symptoms that a pack found, and with which evidence? | Operating model, all layers | UC-11, UC-13 |
| CQ-23 | Which recommendations are process, ownership or governance fixes, and which are technology fixes? | Operating model | UC-11, UC-13 |

---

## 11. Functional requirements

### 11.1 Scan target

| ID | Requirement |
|---|---|
| FR-SCN-01 | Metazense MUST read a scan target configuration. It tells which sources to read and how to get access. |
| FR-SCN-02 | The scan target MUST only give the access that a real customer gives: read access to code repositories, read-only database accounts, an export of event logs and traces, access to documents, and API keys for metadata platforms. |
| FR-SCN-03 | Metazense MUST NOT read a source that is not in the scan target. |

### 11.2 Connectors for metadata platforms

| ID | Requirement |
|---|---|
| FR-CON-01 | A connector MUST read an existing metadata platform through its public API. It MUST NOT read the internal database of the platform. |
| FR-CON-02 | The OpenMetadata connector MUST read these assets: databases, schemas, tables, columns, topics, pipelines, dashboards, ML models, API collections, API endpoints, glossary terms, domains, data products, owners, tags and lineage. |
| FR-CON-03 | A connector MUST convert the assets of the platform to the Metazense ontology (document 02). |
| FR-CON-04 | A connector MUST keep the identifier of each asset in the platform. The EA MUST be able to open the asset in the source platform. |
| FR-CON-05 | A connector MUST only read. It MUST NOT change the metadata platform. |
| FR-CON-06 | We MUST be able to add a new connector without a change to the other connectors or to the ontology. |

### 11.3 Collectors for raw sources

| ID | Requirement |
|---|---|
| FR-COL-01 | A Metadata collector MAY read database schemas directly. Use it only when no metadata platform gives the data. |
| FR-COL-02 | A Metadata collector MAY read OpenLineage events directly. Use it only when no metadata platform gives the data. |
| FR-COL-03 | A Metacode collector MUST read source code in C#, Java, TypeScript and Python. It MUST find modules, classes, functions and calls. |
| FR-COL-04 | A Metacode collector MUST read API definitions (OpenAPI) and find API calls between applications. |
| FR-COL-05 | A Metacode collector MUST find the database access in the code (which code reads or writes which table). |
| FR-COL-06 | A Metacode collector MUST read the event broker configuration and the code that publishes or consumes events. |
| FR-COL-07 | A Metacode collector MUST read infrastructure definitions (Docker Compose files and, later, Kubernetes manifests). |
| FR-COL-08 | A Metaprocess collector MUST read event logs and find the process steps, the sequence and the variants. |
| FR-COL-09 | A Metaprocess collector SHOULD read process definitions (BPMN, workflow configuration, state machines in code). |
| FR-COL-10 | A Metaprocess collector SHOULD read documents (Markdown, PDF) and find statements about processes, applications and data. |
| FR-COL-11 | Each collector MUST write evidence with its source location (repository, file, line, table, log, document). |
| FR-COL-12 | A collector MUST only read the sources. It MUST NOT change them. |
| FR-COL-13 | We MUST be able to add a new collector without a change to the other collectors. |
| FR-COL-14 | A collector SHOULD read runtime traces (OpenTelemetry) and find the calls between applications. |
| FR-COL-15 | A collector MUST read the query history and the access history of a data warehouse: query text, user, role, objects read, objects written, time and duration. |
| FR-COL-16 | A collector MUST read the semantic models, datasets, metrics, dashboards and usage logs of a BI tool. It MUST extract the formula of each metric. |
| FR-COL-17 | A collector MUST read cost exports in the FOCUS format. |
| FR-COL-18 | A collector MUST read access policies: database grants, and policy files in code repositories (policy as code). |
| FR-COL-19 | A collector MUST read file shares and object storage, and find data files (CSV, Excel, Parquet) with their size, schema and change history. |
| FR-COL-20 | The event log collector MUST calculate the duration and the waiting time of each process step, for each variant. |
| FR-COL-21 | A collector MUST read ticket systems (access, data, change and purchase requests): request type, requesting team, deciding team, requested resource, creation time, decision time and outcome. |
| FR-COL-22 | A collector MUST read the organization structure: teams, groups and their membership (for example from Microsoft Entra ID groups). |
| FR-COL-23 | A collector MUST read ownership records: owners in metadata platforms, owner fields in policy files, and RACI documents. |

### 11.4 Consolidation

| ID | Requirement |
|---|---|
| FR-CNS-01 | Metazense MUST find the elements from different inputs that are the same element. Example: the table `sales.order` from OpenMetadata and the table that the order code writes to. |
| FR-CNS-02 | Metazense MUST merge these elements into one element of the Digital Blueprint. It MUST keep the evidence of each input. |
| FR-CNS-03 | If two inputs give different facts, Metazense MUST keep both facts and MUST mark the conflict. |
| FR-CNS-04 | Each input MUST have a source trust value. The EA MUST be able to change it. |
| FR-CNS-05 | Metazense MUST find elements that occur in one input only. Example: a table in OpenMetadata that no code uses. |
| FR-CNS-06 | The merge of two elements MUST be reversible. The EA MUST be able to split elements that Metazense merged incorrectly. |
| FR-CNS-07 | Consolidation MUST NOT merge two physical copies. Two copies are two elements. Metazense MUST connect them with a copy relation (FR-DUP-02). Merge applies only to records of the same element from different inputs. |

### 11.5 Digital Blueprint

| ID | Requirement |
|---|---|
| FR-BP-01 | The Digital Blueprint MUST use one ontology for all element types and relation types. Document 02 defines this ontology. |
| FR-BP-02 | The ontology MUST map to ArchiMate 3.2 elements and relations. |
| FR-BP-03 | Metazense MUST store the Digital Blueprint in its own store. The store type is decision MZ-D-03. |
| FR-BP-04 | The Digital Blueprint MUST NOT depend on the data model of one metadata platform. |
| FR-BP-05 | Each scan MUST make a new version of the Digital Blueprint. Old versions MUST stay available. |
| FR-BP-06 | Each element MUST have a stable identifier. The same element MUST have the same identifier in two scans. |
| FR-BP-07 | Metazense MUST keep the evidence of all inputs in an evidence store. The Digital Blueprint MUST refer to this evidence. |

### 11.6 Linker

| ID | Requirement |
|---|---|
| FR-LNK-01 | The linker MUST connect elements across layers. Example: process step → API endpoint → code function → table → container. |
| FR-LNK-02 | The linker MUST connect technical elements to business elements. Example: the function `ApproveOrder()` realizes the process step *Order Approval*. |
| FR-LNK-03 | The linker MUST use the consolidated elements (Section 11.4) as its input. |
| FR-LNK-04 | The linker MAY use an AI model. If it uses an AI model, it MUST record the model name, the model version and the prompt version for each result. |
| FR-LNK-05 | The linker MUST give a confidence value to each relation that it makes. Direct evidence (code, configuration, traces) MUST give a higher confidence than a name match or an AI proposal. |
| FR-LNK-06 | The linker MUST NOT make a relation without evidence. |
| FR-LNK-07 | The linker MUST use a strong reasoning model (user choice: "GPT 5 ASTRA") through Azure OpenAI in our own Azure subscription in Phase 1. |
| FR-LNK-08 | The linker MUST get access to the AI model through one model interface in the code. A change of the endpoint, the deployment or the model provider MUST be a configuration change only. Example: a customer uses its own Azure OpenAI deployment, or a local model later. |
| FR-LNK-09 | The linker MUST use the AI model as its main method to decide connections. The deterministic methods (direct facts, runtime evidence, chain rules) MUST give their results to the AI model as evidence. |
| FR-LNK-10 | The linker MUST select candidate pairs before it asks the AI model. It MUST NOT send all possible pairs to the model. |
| FR-LNK-11 | The AI model MUST only use the evidence that the linker gives. Each answer MUST contain the decision, the connection type, the confidence, the reason and the identifiers of the evidence that it used. |
| FR-LNK-12 | The linker MUST store each AI question and answer. A new scan of the same sources MUST reuse the stored answers, so that the result is the same (NFR-06). |
| FR-LNK-13 | The linker MUST record the cost (tokens) of each scan. |

### 11.7 Provenance, confidence and review

| ID | Requirement |
|---|---|
| FR-PRV-01 | Each element and each relation MUST have at least one evidence record. |
| FR-PRV-02 | An evidence record MUST contain the input, the source location, the time of the scan and the extracted fact. |
| FR-PRV-03 | Each element and each relation MUST have a confidence value from 0.0 to 1.0. The confidence MUST use the evidence and the source trust. |
| FR-PRV-04 | If two inputs do not agree, Metazense MUST keep both evidence records and MUST mark the conflict (see FR-CNS-03). |
| FR-PRV-05 | The EA MUST be able to accept or reject an element or a relation. Metazense MUST keep this decision in the next scans. |
| FR-PRV-06 | Metazense MUST NOT accept these items automatically, also at high confidence: ownership, business meaning of a metric or a term, access rights, and the action on a duplication finding (for example: retire). A person MUST accept them. The AI model is an aid for these items, not the authority. |

### 11.8 Change detection

| ID | Requirement |
|---|---|
| FR-CHG-01 | Metazense MUST compare two scans and show the added, removed and changed elements and relations. |
| FR-CHG-02 | Metazense MUST show the business processes that a change affects. |
| FR-CHG-03 | Metazense MUST find metadata that is old (an element that is in a document or a catalog but not in the code or the runtime). |
| FR-CHG-04 | Metazense MUST find broken lineage (a lineage relation that points to an element that does not exist). |

### 11.9 Queries and views

| ID | Requirement |
|---|---|
| FR-VIEW-01 | The EA MUST be able to get an answer to each competency question in Section 10. |
| FR-VIEW-02 | Metazense MUST show a view from a process to the infrastructure for one business process. |
| FR-VIEW-03 | Metazense MUST show an impact view for one selected element. |
| FR-VIEW-04 | Each answer and each view MUST show the evidence and the confidence. |
| FR-VIEW-05 | Metazense MUST give access to the Digital Blueprint through MCP. |
| FR-VIEW-06 | Metazense SHOULD give access through SPARQL or a graph query language. See decision MZ-D-03. |

### 11.10 Export

| ID | Requirement |
|---|---|
| FR-EXP-01 | Metazense MUST export the Digital Blueprint in the ArchiMate Model Exchange File Format. |
| FR-EXP-02 | The export MUST open in Archi without errors. |
| FR-EXP-03 | Metazense MUST export the full Digital Blueprint, with evidence and confidence, in a documented machine-readable format (RDF Turtle or JSON-LD). External tools use this export for evaluation. |

### 11.11 Duplication analysis

| ID | Requirement |
|---|---|
| FR-DUP-01 | Metazense MUST find candidate copies of a data asset. It MUST use lineage, query history (for example `CREATE TABLE AS SELECT`), code of jobs and scripts, schema similarity and data profile similarity. |
| FR-DUP-02 | Metazense MUST connect a copy to its origin with a copy relation. The relation MUST record the differences: renamed columns, removed columns, filtered rows, refresh delay. |
| FR-DUP-03 | Metazense MUST find copies with imperfect similarity (other names, fewer columns, filtered rows, manual changes). |
| FR-DUP-04 | Metazense MUST compare metric formulas across BI tools and transformation code. It MUST find metrics with the same name and different formulas, and metrics with different names and the same formula. |
| FR-DUP-05 | Metazense MUST find repeated transformations: two or more transformations that calculate the same result. |
| FR-DUP-06 | Metazense MUST find repeated access paths: two or more access policies that give access to the same data. |
| FR-DUP-07 | Metazense MUST classify each finding with one type: physical copy, virtual copy (view), repeated transformation, conflicting metric, repeated access path. |
| FR-DUP-08 | For each finding, Metazense MUST show the usage (readers, read count, last read), the cost (storage and compute each month), the owner and the consumers. |
| FR-DUP-09 | For each finding, Metazense MUST give one or more cause hypotheses (FR-DIAG-04), for example: access friction, ownership gap, justified audit need. |
| FR-DUP-10 | For each finding, Metazense MUST propose one action: retain, certify, consolidate, virtualize, rebuild or retire. A person MUST decide the action (FR-PRV-06). |
| FR-DUP-11 | Metazense MUST make a duplication register for a selected scope (for example one data product). It MUST export the register as CSV and as a report. |
| FR-DUP-12 | Metazense MUST show which findings the metadata platform did not know (copies outside the catalog). |
| FR-DUP-13 | Metazense MUST measure the register again after a change, so that the customer can see the result of its decisions (for example: cost before and after). |

### 11.12 Data product contract

| ID | Requirement |
|---|---|
| FR-DPC-01 | Metazense MUST write a draft data product contract for a selected data product, in the Open Data Contract Standard (ODCS). |
| FR-DPC-02 | The draft MUST contain the facts that the evidence gives: sources, schema, lineage, consumers, refresh, cost, quality checks that exist, and access policies. |
| FR-DPC-03 | The draft MUST mark the fields that need a person: purpose, owner, business meaning, quality targets, lifecycle. |
| FR-DPC-04 | Each fact in the draft MUST refer to its evidence. |

### 11.13 Diagnosis and diagnostic packs

| ID | Requirement |
|---|---|
| FR-DIAG-01 | Each diagnostic pack MUST define its questions, its symptom detectors, its cause categories, its required evidence and its report. |
| FR-DIAG-02 | A symptom detector MUST record each symptom with its evidence and its confidence. |
| FR-DIAG-03 | For each symptom, Metazense MUST describe the mechanism (how the symptom occurs), with evidence. |
| FR-DIAG-04 | For each symptom, Metazense MUST give one or more cause hypotheses. Each hypothesis MUST have a category from the cause list (document 09), evidence, a confidence value and a rank. |
| FR-DIAG-05 | The cause list MUST include operating-model causes (for example: ownership gap, access friction, no definition authority, team boundary, capacity, discovery gap, funding) and justified needs (for example: regulation, performance, resilience). |
| FR-DIAG-06 | Metazense MUST recognize justified needs. It MUST NOT present a justified copy or design as a problem. |
| FR-DIAG-07 | For each cause hypothesis, Metazense MUST write interview questions that a person can use to confirm or reject it. |
| FR-DIAG-08 | A person MUST confirm or reject each cause hypothesis (FR-PRV-06). |
| FR-DIAG-09 | For each confirmed cause, Metazense MUST propose a recommendation with a fix type: process, ownership, governance, technology or no change. |
| FR-DIAG-10 | Metazense MUST show a summary of the causes over all symptoms of a pack. Example: "5 of 7 findings have access friction as a probable cause." |
| FR-DIAG-11 | The diagnosis MUST describe causes in the system (processes, ownership, decision rights), not mistakes of persons. |
| FR-DIAG-12 | Rule of two: we MUST build packs DP-01 and DP-02 concretely before we make the general pack interface. A new pack after DP-02 MUST use this interface and MUST NOT need a change to the engine (BR-12). |

---

## 12. Non-functional requirements

| ID | Category | Requirement |
|---|---|---|
| NFR-01 | Hosting | All components MUST run on infrastructure that we control: an Azure Linux virtual machine, the developer laptop and an Azure OpenAI resource in our own Azure subscription. |
| NFR-02 | Portability | The same Docker Compose configuration MUST run on the Azure virtual machine (Ubuntu 24.04) and on the developer laptop. |
| NFR-03 | Security | Components MUST NOT have a port that is open to the public internet. Access MUST be through a private network (for example Tailscale) or SSH. |
| NFR-04 | Security | Secrets MUST NOT be in the repository. |
| NFR-05 | Isolation | Metazense MUST run in its own Docker network. It MUST reach the enterprise only through the access in the scan target. |
| NFR-06 | Reproducibility | Two scans of the same sources MUST give the same deterministic results. AI results MUST be recorded so that we can audit them. |
| NFR-07 | Performance | A full scan of a small enterprise (approximately 3 applications, 2 databases) SHOULD take less than 30 minutes on the Azure virtual machine. |
| NFR-08 | Licenses | Components MUST have a license that permits commercial use (for example Apache-2.0, MIT, BSD). Do not use GPL or AGPL components in the Metazense core. |
| NFR-09 | Independence | Metazense MUST NOT fork or change a metadata platform. Metazense MUST only use the public API of the platform. |
| NFR-10 | Traceability | Each specification item, test and commit MUST refer to a requirement identifier. |
| NFR-11 | Data residency | The Azure OpenAI deployment SHOULD keep the data in the EU. Use a regional deployment or a Data Zone (EU) deployment. Do not use a Global deployment, because it can process data in any Azure region. Metazense SHOULD connect with Microsoft Entra ID (managed identity), not with an API key. |
| NFR-12 | Privacy of people | Operating-model evidence (tickets, groups, usage) MUST show teams and roles by default, not persons. Metazense MAY show persons only if the customer permits it. |

---

## 13. Constraints and assumptions

### 13.1 Constraints

- C-01: The runtime is an Azure Linux virtual machine. The development machine is a ThinkPad P14s Gen 7 (AMD, 64 GB RAM).
- C-02: In Phase 1, OpenMetadata (version 2.1 or later) is the only metadata platform input.
- C-03: Phase 1 uses Docker Compose. Kubernetes is not in Phase 1.

### 13.2 Assumptions

- A-01: The public API of OpenMetadata gives all the assets in FR-CON-02, with lineage. We must verify this before we write document 03.
- A-03: The model "GPT 5 ASTRA" is available as an Azure OpenAI deployment in an EU region (NFR-11). We must verify the exact model name, the deployment type and the region before we write document 06.
- A-02: Real enterprises often do not have good event logs. Thus, Metazense must also find processes from code and documents (FR-COL-09, FR-COL-10).

---

## 14. Open decisions

| ID | Was | Decision | Options | Recommendation | How to decide |
|---|---|---|---|---|---|
| MZ-D-04 | — | Which warehouse and BI connectors do we build first for a customer pilot? | (A) Snowflake and Power BI. (B) Databricks and Power BI. (C) The choice of the first pilot customer. | C. Build them after the SC-A demo works on the test enterprise. | First customer pilot. |
| MZ-D-03 | D-05 | Which store does Metazense use for the Digital Blueprint? | (A) An RDF triple store (for example Oxigraph or Apache Jena Fuseki), with SPARQL. (B) A property graph (for example Kùzu, or PostgreSQL with Apache AGE). Neo4j Community is not permitted (GPLv3, see NFR-08). | A. It fits the ontology (document 02) and the ArchiMate mapping. | Small spike: load a sample model and run the 15 competency questions. |

### 14.1 Closed decisions

| ID | Decision | Result | Date |
|---|---|---|---|
| old D-01 | How do code and process elements go into OpenMetadata? | Not applicable. Metazense has its own store. OpenMetadata is an input only. | 2026-12-02 |
| MZ-D-01 | Which AI model does the linker use? | Azure OpenAI in our own Azure subscription (FR-LNK-07). Access through one model interface (FR-LNK-08). | 2026-12-02 |
| MZ-D-02 | What is the primary output for the EA? | ArchiMate export to Archi in Phase 1. A Metazense user interface in Phase 2. | 2026-12-02 |

---

## 15. Acceptance criteria for Phase 1

Phase 1 is complete when all these conditions are true:

1. Metazense runs on the Azure virtual machine with one command.
2. One scan of a scan target makes a Digital Blueprint with all four layers.
3. Each element and each relation has evidence and a confidence value.
4. Metazense gives an answer to each of the 15 competency questions.
5. The ArchiMate export opens in Archi without errors.
6. After a change in the sources, a new scan shows the change (FR-CHG-01).
7. The full export (FR-EXP-03) is available for the evaluation project.
8. The demo of scenario SC-A runs from start to end on the test enterprise. It shows the four differentiators of Section 9.2.
9. The demo of scenario SC-B runs from start to end on the test enterprise.
10. The duplication register and the draft data product contract are available as files.
11. For each symptom of DP-01 and DP-02, Metazense gives cause hypotheses with evidence and interview questions.

The evaluation project measures the quality of these results. This project does not set minimum scores.

---

## 16. Next steps

1. Review this document.
2. Document 02 (Blueprint ontology) version 0.2 covers metrics, semantic models, copies, usage and cost.
3. Write documents 09 (diagnosis and packs), 10 (DP-01) and 11 (DP-02). The Metazense Claude Code session writes them (separation option A).
4. Do the MZ-D-03 spike (Blueprint store) with the sample model of document 02.
5. Write documents 03 (connectors) and 04 (collectors).
6. Verify assumption A-01 (OpenMetadata API) after the Azure virtual machine is available.
