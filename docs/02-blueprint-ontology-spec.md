# Metazense: Blueprint Ontology Specification

| Field | Value |
|---|---|
| Document ID | MZ-SPEC-002 |
| Version | 0.3 (draft) |
| Date | 2026-12-02 |
| Status | Draft for review |
| Requirements | FR-BP-01 to FR-BP-07, FR-PRV-01 to FR-PRV-06, FR-LNK-11, FR-EXP-01 to FR-EXP-03, FR-DUP-01 to FR-DUP-13, FR-DPC-01 to FR-DPC-04, FR-COL-21 to FR-COL-23, FR-DIAG-01 to FR-DIAG-12, NFR-12, CQ-01 to CQ-23 |
| Writing standard | ASD-STE100, approximately 80%. Deviations: product names, technical names, RDF and ArchiMate terms. |

### Change history

| Version | Change |
|---|---|
| 0.1 | First draft. |
| 0.2 | Data estate and duplication (scenario SC-A): new classes `mz:Metric`, `mz:SemanticModel`, `mz:DataFile`, `mz:DataProduct`, `mz:AccessPolicy`, `mz:DuplicationFinding`, `mz:DataProductContract`. New relation types `copyOf`, `sameDefinitionAs`, `conflictingDefinition`, `defines`, `uses`, `grantsAccessTo`, `grantedTo`. Usage, cost and timing properties (Section 5.7). Human-only decisions (Section 7.4). CQ-16 to CQ-21. |
| 0.3 | Operating model (Section 5.9) and general diagnosis model (Section 5.10): `mz:Team`, `mz:Request`, `mz:Responsibility`, `mz:DiagnosticPack`, `mz:Symptom`, `mz:Mechanism`, `mz:CauseHypothesis`, `mz:Recommendation`. `mz:DuplicationFinding` is now a subclass of `mz:Symptom`. New relations `memberOf`, `requestedBy`, `decidedBy`, `requests`, `hasResponsibility`, `explainedBy`, `addresses`, `detectedBy`. CQ-22, CQ-23. |

---

## 1. About this document

This document specifies the ontology of the Digital Blueprint. The ontology defines:

- The element types (for example: process step, application, table, container).
- The relation types (for example: "realizes", "reads", "runs on").
- The properties of elements and relations (for example: name, confidence, status).
- The provenance model (evidence, scans, AI decisions).
- The mapping to ArchiMate 3.2.

All other Metazense components use this ontology:

| Component | Use of the ontology |
|---|---|
| Connectors | Convert the assets of a metadata platform to ontology elements (FR-CON-03). |
| Collectors | Write evidence and candidate elements with ontology types. |
| Consolidation | Merges elements of the same type. |
| Linker | Selects relation types from the permitted list (Section 7). The AI model can only choose these types. |
| Store | Keeps the elements, relations and evidence. |
| Export | Converts the ontology to ArchiMate (Section 10). |

The examples in this document use a neutral "order" domain. See the separation rule in `01-requirements.md`, Section 1.1.

---

## 2. Design principles

| No. | Principle | Reason |
|---|---|---|
| P-01 | Align with ArchiMate 3.2. Each element type and each relation type has an ArchiMate mapping, or a clear "not exported" rule. | Enterprise Architects know ArchiMate. The export must open in Archi (FR-EXP-02). |
| P-02 | Use RDF and OWL for the ontology, and SHACL for the validation rules. | Open standards. Recommended store type is an RDF triple store (decision MZ-D-03). |
| P-03 | Use PROV-O (W3C) for provenance. | Standard model for "who said what, from which source, when". |
| P-04 | Add more detail than ArchiMate where Metazense needs it (code, columns, evidence). Mark these types as "Metazense extension". | ArchiMate has no types for functions, columns or evidence. |
| P-05 | Keep the core small. Add a type only if a competency question or a requirement needs it. | A small ontology is easier for the linker and for the AI model. |
| P-06 | Each relation is a first-class object with its own confidence, status and evidence. | FR-PRV-01, FR-PRV-03, FR-LNK-05. |
| P-07 | The ontology does not depend on one metadata platform. | BR-09, FR-BP-04. |

---

## 3. Namespaces

| Prefix | Namespace | Use |
|---|---|---|
| `mz` | `https://metazense.com/ontology/blueprint#` | Metazense ontology (classes and properties). To be confirmed (open issue O-01). |
| `mzd` | `urn:mz:` | Metazense element, relation and evidence identifiers (data, not ontology). |
| `prov` | `http://www.w3.org/ns/prov#` | Provenance (PROV-O). |
| `rdfs`, `owl`, `xsd` | W3C standard | Ontology language. |
| `sh` | `http://www.w3.org/ns/shacl#` | Validation rules. |
| `dcterms` | `http://purl.org/dc/terms/` | Titles, descriptions, dates. |

---

## 4. Layers

| Layer | Content | ArchiMate layer |
|---|---|---|
| Business | Capabilities, processes, process steps, events, actors, business objects | Strategy and Business |
| Application | Applications, modules, code units, API endpoints, application events, pipelines, ML models | Application |
| Data | Data stores, tables, columns, data entities, topics, data files, semantic models, metrics, reports, data products, access policies | Application (passive structure) |
| Technology | Hosts, containers, images, system software, networks | Technology |
| Knowledge (cross-cutting) | Source repositories, files, documents, document statements | Not exported. Metazense extension. |
| Operating model (cross-cutting) | Teams, responsibilities, decision rights, requests (tickets) | Business (active structure). Requests are not exported. |
| Diagnosis (analysis) | Diagnostic packs, symptoms, mechanisms, cause hypotheses, recommendations | Not exported. Metazense extension. |

Note: ArchiMate has no separate data layer. The Metazense data layer maps to the ArchiMate application layer (passive structure). Metazense keeps the data layer separate because the EA asks data questions (CQ-04, CQ-08, CQ-09).

---

## 5. Element types

### 5.1 Common rules for all elements

All element types are subclasses of `mz:Element`. Each element has these properties:

| Property | Type | Required | Description |
|---|---|---|---|
| `mz:id` | IRI | Yes | Stable identifier. See Section 9. |
| `mz:name` | string | Yes | Display name. |
| `mz:canonicalKey` | string | Yes | The normalized key that gives the identifier. See Section 9. |
| `mz:layer` | `mz:Layer` | Yes | Business, Application, Data, Technology or Knowledge. |
| `dcterms:description` | string | No | Description, if a source gives one. |
| `mz:confidence` | decimal 0.0–1.0 | Yes | See Section 8.3. |
| `mz:status` | `mz:Status` | Yes | `proposed`, `accepted` or `rejected`. See Section 8.4. |
| `mz:externalRef` | `mz:ExternalRef` | No (0..n) | Identifier and URL of the same asset in a source platform (FR-CON-04). |
| `mz:tag` | `mz:Tag` | No (0..n) | Classification. Example: `mz:PersonalData`. |
| `mz:firstSeenIn` | `mz:Scan` | Yes | The first scan that found the element. |
| `mz:lastSeenIn` | `mz:Scan` | Yes | The last scan that found the element. |
| `prov:wasDerivedFrom` | `mz:Evidence` | Yes (1..n) | The evidence for the element (FR-PRV-01). |

### 5.2 Business layer

| Class | Description | Key properties | Typical sources | ArchiMate |
|---|---|---|---|---|
| `mz:Capability` | A business ability, independent of how it is done. Example: "Order Management". | `mz:level` (1, 2, 3) | Documents, glossary, AI inference | Capability |
| `mz:BusinessProcess` | A sequence of steps that gives a business result. Example: "Order to Delivery". | — | Event logs, BPMN, documents | Business Process |
| `mz:ProcessStep` | One step of a business process. Example: "Order Approval". | `mz:activityName` (name in event logs) | Event logs, BPMN, state machines in code | Business Process (child of the process) |
| `mz:BusinessEvent` | Something that occurs and starts or ends a step. Example: "Order Received". | — | Event logs, BPMN | Business Event |
| `mz:BusinessActor` | A person, team or organization unit. Example: "Sales Team". | — | Metadata platforms (owners), documents | Business Actor |
| `mz:BusinessRole` | A responsibility. Example: "Order Approver". | — | BPMN lanes, documents, access rules | Business Role |
| `mz:BusinessObject` | A business concept. Example: "Order", "Customer". | — | Glossary terms, documents | Business Object |

### 5.3 Application layer

| Class | Description | Key properties | Typical sources | ArchiMate |
|---|---|---|---|---|
| `mz:Application` | A deployable software system with one business purpose. Example: "Order Service". | `mz:technology` (for example `dotnet`, `java-spring`) | Repositories, Compose files, metadata platforms | Application Component |
| `mz:CodeModule` | A part of an application: a project, package or namespace. | `mz:language` | Source code | Application Component (nested). Optional export. |
| `mz:CodeUnit` | A class or a function. Example: `OrderService.ApproveOrder()`. | `mz:qualifiedName`, `mz:kind` (`class`, `function`, `method`) | Source code | Metazense extension. Not exported (see Section 10.3). |
| `mz:ApiEndpoint` | One operation of an API. Example: `POST /orders/{id}/approve`. | `mz:httpMethod`, `mz:path` | OpenAPI files, route definitions in code, metadata platforms | Application Interface |
| `mz:ApplicationService` | A group of endpoints or functions that gives one service to others. Example: "Order Validation Service". | — | OpenAPI tags, AI inference | Application Service |
| `mz:ApplicationEvent` | A message type that an application publishes. Example: `OrderApproved`. | `mz:schemaRef` | Code, schema registry | Application Event |
| `mz:Pipeline` | A data pipeline, a transformation model (for example a dbt model), a batch job, a copy job or a script that moves or transforms data. | `mz:schedule`, `mz:pipelineKind` (`transformation`, `copy`, `export`, `load`) | Metadata platforms, OpenLineage, orchestration files, transformation code, query history | Application Process |
| `mz:MlModel` | A machine learning model. | — | Metadata platforms | Application Component (specialization "ML model") |

### 5.4 Data layer

| Class | Description | Key properties | Typical sources | ArchiMate |
|---|---|---|---|---|
| `mz:DataStore` | A database or a storage area. Example: database `sales`. | `mz:engine` (for example `sqlserver`, `postgresql`) | Metadata platforms, Compose files, connection strings | Artifact |
| `mz:Table` | A table or a view. Example: `sales.dbo.order`. | `mz:schemaName`, `mz:isView` | Metadata platforms, database schemas, ORM mappings in code | Data Object |
| `mz:Column` | A column of a table. | `mz:dataType`, `mz:isKey` | Metadata platforms, database schemas | Metazense extension. Not exported. |
| `mz:DataEntity` | A logical data concept that one or more tables implement. Example: "Order". | — | Glossary, AI inference | Data Object |
| `mz:Topic` | A topic or a queue on an event broker. Example: `orders.approved`. | `mz:brokerType` | Metadata platforms, broker configuration, code | Technology Interface (of the broker). See open issue O-03. |
| `mz:Report` | A report or a dashboard. | — | Metadata platforms, BI tools | Representation |
| `mz:DataFile` | A data file on a file share or in object storage. Example: an Excel extract. | `mz:path`, `mz:format` (`csv`, `xlsx`, `parquet`), `mz:storageBytes` | File share and object storage collectors | Artifact |
| `mz:SemanticModel` | A model in a BI tool that defines tables, relations and metrics. Example: a Power BI semantic model or a BI dataset. | `mz:biTool` | BI tools, metadata platforms | Application Component (specialization "Semantic model") |
| `mz:Metric` | A business measure with a formula. Example: "order lead time". | `mz:formula`, `mz:formulaLanguage` (`sql`, `dax`, `dbt`), `mz:normalizedDefinition` (see Section 5.7) | BI tools, transformation code, glossary | Not exported as an element. Exported as a property of the Report or the Semantic Model. See open issue O-07. |
| `mz:DataProduct` | A set of data with a business purpose, an owner and consumers. Example: "Order Fulfilment Performance". | — | Metadata platforms, documents, data contracts | Grouping |
| `mz:AccessPolicy` | A rule that gives access to data. Example: a database grant, or a policy file in a repository. | `mz:privilege` (`read`, `write`, `admin`), `mz:policySource` (`grant`, `policy-as-code`, `bi-role`) | Database grants, policy files, BI roles | Not exported. Metazense extension. |

### 5.5 Technology layer

| Class | Description | Key properties | Typical sources | ArchiMate |
|---|---|---|---|---|
| `mz:Host` | A physical or virtual machine. | — | Infrastructure files, cloud inventory | Node |
| `mz:Container` | A running container or a service in a Compose file. Example: `order-api`. | `mz:image`, `mz:ports` | Compose files, Kubernetes manifests | System Software |
| `mz:Image` | A container image or a build artifact. | `mz:tag` | Compose files, Dockerfiles | Artifact |
| `mz:SystemSoftware` | A database server, an event broker, a web server. Example: PostgreSQL 16. | `mz:product`, `mz:version` | Compose files, metadata platforms | System Software |
| `mz:Network` | A network or a Docker network. | — | Compose files | Communication Network |

### 5.6 Knowledge layer (Metazense extension)

These elements are not part of the architecture. They contain the material that evidence comes from. CQ-12 and CQ-13 need them.

| Class | Description | Key properties |
|---|---|---|
| `mz:SourceRepository` | A code repository. | `mz:url`, `mz:commit` |
| `mz:SourceFile` | A file in a repository. | `mz:path`, `mz:contentHash` |
| `mz:Document` | A document of the enterprise (Markdown, PDF, wiki page). | `mz:path`, `mz:contentHash` |
| `mz:DocumentStatement` | One statement in a document about the architecture. Example: "The Order Service sends invoices to the Billing Service every night." | `mz:text`, `mz:location` (page, line) |

### 5.7 Usage, cost and timing properties

These properties carry the usage, cost and timing evidence (FR-COL-15 to FR-COL-20, FR-DUP-08).

| Property | On | Type | Description | Source |
|---|---|---|---|---|
| `mz:readCount` | `mz:reads` relation; Table; DataFile | integer | Number of reads in the analysis period. | Query history, BI usage logs |
| `mz:lastRead` | `mz:reads` relation; Table; DataFile | dateTime | Time of the last read. | Query history, BI usage logs |
| `mz:lastWrite` | Table; DataFile | dateTime | Time of the last write. | Query history, catalog snapshots |
| `mz:storageBytes` | Table; DataFile; DataStore | integer | Storage size. | Warehouse metadata, object storage |
| `mz:monthlyCost` | Table; DataFile; Pipeline; Report | decimal | Storage and compute cost each month, in the currency of `mz:currency`. | Cost export (FOCUS) |
| `mz:refreshSchedule` | Table; Pipeline; SemanticModel; DataFile | string | Planned refresh (for example a cron expression). | Orchestration, BI refresh settings |
| `mz:lastRefresh` | Table; SemanticModel; DataFile | dateTime | Time of the last refresh. | Refresh history |
| `mz:normalizedDefinition` | Metric | string | A plain description of the formula that the AI model writes, so that formulas in different languages can be compared. | Linker (AI) |
| `mz:meanDuration` | ProcessStep | duration | Mean duration of the step. | Event logs (FR-COL-20) |
| `mz:meanWaitingTime` | ProcessStep | duration | Mean time between the end of the previous step and the start of this step. | Event logs (FR-COL-20) |

### 5.8 Analysis objects

These objects are results of the Metazense analysis. They are not part of the enterprise architecture.

| Class | Description | Key properties | Requirement |
|---|---|---|---|
| `mz:DuplicationFinding` | One finding of the duplication register. Subclass of `mz:Symptom` (Section 5.10), for pack DP-01. Its causes are cause hypotheses (`mz:explainedBy`). | `mz:findingType` (`physical-copy`, `virtual-copy`, `repeated-transformation`, `conflicting-metric`, `repeated-access-path`), `mz:subject` (2..n elements), `mz:proposedAction` (`retain`, `certify`, `consolidate`, `virtualize`, `rebuild`, `retire`), `mz:decidedAction`, `mz:decidedBy`, `mz:inCatalog` (boolean: the metadata platform knew the copy), `mz:monthlyCost` | FR-DUP-07 to FR-DUP-12 |
| `mz:DataProductContract` | A draft data product contract in ODCS format. | `mz:forProduct`, `mz:odcsDocument` (the ODCS YAML), `mz:openFields` (fields that need a person) | FR-DPC-01 to FR-DPC-04 |

### 5.9 Operating model

| Class | Description | Key properties | Typical sources | ArchiMate |
|---|---|---|---|---|
| `mz:Team` | A team or an organization unit. Subclass of `mz:BusinessActor`. Example: "Sales Analytics Team". | `mz:groupRef` (identifier in the directory) | Directory groups (for example Entra ID), metadata platform owners, documents | Business Actor |
| `mz:Responsibility` | A responsibility of a team or a role for an element. Example: "Sales Analytics Team approves access to the order data". | `mz:responsibilityKind` (`owns`, `approves`, `operates`, `consulted`, `informed`) | RACI documents, metadata platform owners, policy files | Assignment (exported as a relation) |
| `mz:Request` | One request in a ticket system: access, data, change or purchase. | `mz:requestKind`, `mz:createdAt`, `mz:decidedAt`, `mz:outcome` (`approved`, `rejected`, `open`, `withdrawn`), `mz:waitingTime` | Ticket systems (FR-COL-21) | Not exported |

Process steps of request processes (for example "Approve access request") use `mz:BusinessProcess` and `mz:ProcessStep`, with `mz:processKind` = `operating-model`. Core business processes have `mz:processKind` = `core`.

Privacy (NFR-12): by default, Metazense keeps teams and roles, not persons. The `mz:requestedBy` relation points to a Team or a Role. Person-level data is kept only if the customer permits it.

### 5.10 Diagnosis objects

| Class | PROV-O base | Description | Key properties | Requirement |
|---|---|---|---|---|
| `mz:DiagnosticPack` | `prov:Plan` | A diagnostic pack and its version. | `mz:packId` (for example `DP-01`), `mz:packVersion`, `mz:causeCategories` | FR-DIAG-01 |
| `mz:Symptom` | `prov:Entity` | A visible problem that a pack detector found. Subclasses: `mz:DuplicationFinding` (DP-01), `mz:ProcessDelay` (DP-02). | `mz:symptomType`, `mz:subject` (1..n elements), `mz:severity`, `mz:confidence`, `mz:status` | FR-DIAG-02 |
| `mz:Mechanism` | `prov:Entity` | How the symptom occurs. | `mz:text`, `mz:confidence` | FR-DIAG-03 |
| `mz:CauseHypothesis` | `prov:Entity` | A probable cause of a symptom or a mechanism. | `mz:causeCategory` (Section 5.11), `mz:rank`, `mz:confidence`, `mz:interviewQuestion` (1..n), `mz:status` (`proposed`, `confirmed`, `rejected`) | FR-DIAG-04 to FR-DIAG-08 |
| `mz:Recommendation` | `prov:Entity` | A proposed fix for a confirmed cause. | `mz:fixType` (`process`, `ownership`, `governance`, `technology`, `no-change`), `mz:text`, `mz:expectedEffect` | FR-DIAG-09 |

The decision of a person on a cause hypothesis or a recommendation is a `mz:ReviewDecision` (Section 8.1).

### 5.11 Cause categories

The first list of cause categories. Document 09 gives the full definitions and the typical evidence for each category.

| Category | Group | Example |
|---|---|---|
| `access-friction` | Operating model | Access requests wait long or are rejected, and a copy follows. |
| `ownership-gap` | Operating model | No owner, or several teams act as owner. |
| `no-definition-authority` | Operating model | Nobody owns the definition of a metric or a term. |
| `team-boundary` | Operating model | The team that owns a step does not own the system that it needs. |
| `discovery-gap` | Operating model | Teams build the same thing without knowledge of each other. |
| `capacity` | Operating model | A central team has a long queue, so other teams build their own solution. |
| `funding-incentive` | Operating model | The funding model rewards local solutions. |
| `missing-process-step` | Operating model | A necessary step is missing in a process (for example no privacy review, or no check of the result against the design). |
| `missing-shared-capability` | Architecture | No shared service exists (for example no event integration). |
| `data-quality` | Architecture | People correct data by hand. |
| `tooling-limit` | Technology | A tool cannot do what the team needs. |
| `justified-regulation` | Justified need | Audit or legal retention. |
| `justified-performance` | Justified need | A copy is necessary for performance. |
| `justified-resilience` | Justified need | A copy is necessary for availability or recovery. |

---

## 6. Relations as objects

### 6.1 Why

Each relation needs its own confidence, status and evidence (P-06). A simple RDF triple cannot carry these properties. Thus, Metazense stores each relation in two forms:

1. **A relation object** of class `mz:Relation`. It carries all properties.
2. **A shortcut triple** (`source mz:<relationType> target`). It makes queries simple and fast.

The relation object is the master. Metazense makes the shortcut triple from it. Metazense makes the shortcut triple only for relations with status `proposed` or `accepted` (not `rejected`).

### 6.2 Relation properties

| Property | Type | Required | Description |
|---|---|---|---|
| `mz:id` | IRI | Yes | Stable identifier. See Section 9. |
| `mz:source` | `mz:Element` | Yes | The "from" element. |
| `mz:target` | `mz:Element` | Yes | The "to" element. |
| `mz:relationType` | `mz:RelationType` | Yes | One type from Section 7. |
| `mz:confidence` | decimal 0.0–1.0 | Yes | See Section 8.3. |
| `mz:status` | `mz:Status` | Yes | `proposed`, `accepted` or `rejected`. |
| `mz:method` | `mz:LinkMethod` | Yes | `direct-fact`, `runtime-evidence`, `chain-rule`, `similarity`, `ai-judgment`, `platform-import`. |
| `mz:derivedVia` | `mz:Relation` | No (0..n) | For a chain rule: the relations that give this relation. |
| `mz:frequency` | integer | No | For process sequence: the number of cases that follow this path. |
| `prov:wasDerivedFrom` | `mz:Evidence` | Yes (1..n) | The evidence (FR-LNK-06). |
| `prov:wasGeneratedBy` | `mz:LinkerDecision` | No | The AI decision, if an AI model made or confirmed the relation. |
| `mz:firstSeenIn`, `mz:lastSeenIn` | `mz:Scan` | Yes | As for elements. |

### 6.3 Example (Turtle)

```turtle
mzd:rel-7f3a a mz:Relation ;
    mz:source        mzd:step-9c21 ;          # ProcessStep "Order Approval"
    mz:target        mzd:code-4b8e ;              # CodeUnit OrderService.ApproveOrder()
    mz:relationType  mz:realizedBy ;
    mz:method        mz:ai-judgment ;
    mz:confidence    0.93 ;
    mz:status        mz:proposed ;
    prov:wasDerivedFrom mzd:ev-001 , mzd:ev-002 ;
    prov:wasGeneratedBy mzd:dec-55d0 .

# Shortcut triple for queries
mzd:step-9c21 mz:realizedBy mzd:code-4b8e .
```

---

## 7. Relation types

### 7.1 List

The linker and the AI model MUST only use these relation types (FR-LNK-11). The "Domain" and "Range" columns give the permitted element types. SHACL rules check them (Section 11).

| Relation type | Meaning | Domain (from) | Range (to) | ArchiMate relation | Used by CQ |
|---|---|---|---|---|---|
| `mz:partOf` | A is a part of B. | ProcessStep; CodeModule; CodeUnit; Column; Table; ApiEndpoint; DataFile; Report; Metric; SemanticModel | BusinessProcess; Application; CodeModule; Table; DataStore; ApplicationService; DataProduct; SemanticModel | Composition (B composes A); Aggregation for DataProduct | CQ-01, CQ-11, CQ-20 |
| `mz:precedes` | Step A comes before step B. | ProcessStep; BusinessEvent | ProcessStep; BusinessEvent | Triggering | CQ-01 |
| `mz:realizedBy` | Business element A is done by technical element B. | ProcessStep; BusinessProcess | Application; ApplicationService; CodeUnit; Pipeline | Realization (B realizes A) | CQ-02, CQ-07 |
| `mz:supports` | A gives (part of) capability B. | Application; BusinessProcess | Capability | Realization | CQ-05 |
| `mz:serves` | A gives a service to B. | Application; ApplicationService; ApiEndpoint | ProcessStep; Application; BusinessActor | Serving | CQ-02, CQ-06 |
| `mz:calls` | A uses endpoint B at runtime. | Application; CodeUnit | ApiEndpoint | Serving (B serves A), plus Flow between the two applications | CQ-03, CQ-06, CQ-07, CQ-12 |
| `mz:exposes` | A offers endpoint B. | Application; ApplicationService | ApiEndpoint | Composition | CQ-03, CQ-06 |
| `mz:handledBy` | Endpoint A is implemented by code unit B. | ApiEndpoint | CodeUnit | Not exported (code level) | CQ-03, CQ-08 |
| `mz:reads` | A reads data from B. Can carry `mz:readCount` and `mz:lastRead`. | Application; CodeUnit; Pipeline; Report; SemanticModel; ProcessStep; BusinessActor; BusinessRole | Table; Column; DataEntity; Topic; DataFile | Access (read) | CQ-04, CQ-08, CQ-09, CQ-18, CQ-19 |
| `mz:writes` | A writes data to B. | Application; CodeUnit; Pipeline; ProcessStep; BusinessActor | Table; Column; DataEntity; Topic; DataFile | Access (write) | CQ-04, CQ-08, CQ-09, CQ-16 |
| `mz:publishes` | A sends event B. | Application; CodeUnit | ApplicationEvent; Topic | Triggering (to event) / Flow | CQ-10 |
| `mz:consumes` | A receives event B. | Application; CodeUnit | ApplicationEvent; Topic | Triggering (from event) / Flow | CQ-10 |
| `mz:carriedBy` | Event A goes through topic B. | ApplicationEvent | Topic | Association | CQ-10 |
| `mz:lineageTo` | Data in A goes to B (data lineage). | Table; Column; Topic | Table; Column; Report; Topic | Flow, exported between the applications or pipelines that access A and B (see Section 10.4) | CQ-08, CQ-09 |
| `mz:implements` | Physical element A implements logical element B. | Table | DataEntity; BusinessObject | Realization | CQ-09 |
| `mz:storedIn` | A is stored in B. | Table; DataStore | DataStore; SystemSoftware | Realization / Assignment | CQ-11 |
| `mz:builtFrom` | A is built from B. | Image | SourceRepository; CodeModule | Not exported (knowledge level) | CQ-11 |
| `mz:runs` | Container or image A runs application B. | Container; Image | Application | Realization (Artifact realizes Application Component) | CQ-07, CQ-11 |
| `mz:deployedOn` | A runs on B. | Container; SystemSoftware | Host; SystemSoftware | Assignment | CQ-11 |
| `mz:connectedTo` | A is in network B. | Container; Host | Network | Association | CQ-11 |
| `mz:ownedBy` | A is the responsibility of B. | Any architecture element | BusinessActor; BusinessRole | Assignment / Association | — |
| `mz:describes` | A document statement says something about B. | DocumentStatement | Any element; Relation | Not exported | CQ-12, CQ-13 |
| `mz:contradicts` | A document statement does not agree with B. | DocumentStatement | Any element; Relation | Not exported | CQ-13 |
| `mz:copyOf` | A is a copy of B. Properties: `mz:copyKind` (`physical`, `virtual`), `mz:createdBy` (Pipeline or BusinessActor), `mz:renamedColumns`, `mz:removedColumns`, `mz:rowFilter`, `mz:refreshDelay`, `mz:similarity` (0.0–1.0). | Table; DataFile | Table; DataFile | Not exported (shown in the duplication register). Flow between the writers if exported. | CQ-16, CQ-18, CQ-20 |
| `mz:defines` | A defines metric B. | SemanticModel; Pipeline; CodeUnit; Document | Metric | Not exported | CQ-17 |
| `mz:uses` | Report or semantic model A uses metric B. | Report; SemanticModel | Metric | Not exported (metric is a property) | CQ-08, CQ-17 |
| `mz:sameDefinitionAs` | Metric A and metric B calculate the same result. The names can be different. | Metric; Pipeline | Metric; Pipeline | Not exported | CQ-17 |
| `mz:conflictingDefinition` | Metric A and metric B have the same name or the same purpose, but different formulas. | Metric | Metric | Not exported | CQ-17 |
| `mz:grantsAccessTo` | Policy A gives access to B. | AccessPolicy | Table; DataFile; DataProduct; DataStore; Report | Not exported | CQ-19 |
| `mz:grantedTo` | Policy A gives access to the actor or role B. | AccessPolicy | BusinessActor; BusinessRole | Not exported | CQ-19 |
| `mz:memberOf` | Actor or role A is part of team B. | BusinessActor; BusinessRole | Team | Composition | CQ-22 |
| `mz:hasResponsibility` | Team or role A has responsibility B. | Team; BusinessRole | Responsibility | Assignment | CQ-19, CQ-22 |
| `mz:responsibleFor` | Responsibility A applies to element B. | Responsibility | Any architecture element | Assignment | CQ-19, CQ-22 |
| `mz:requestedBy` | Request A comes from team or role B. | Request | Team; BusinessRole | Not exported | CQ-22 |
| `mz:decidedBy` | Request A was decided by team or role B. | Request | Team; BusinessRole | Not exported | CQ-22 |
| `mz:requests` | Request A asks for access to, or a change of, element B. | Request | Any architecture element | Not exported | CQ-22 |
| `mz:detectedBy` | Symptom A was found by pack B. | Symptom | DiagnosticPack | Not exported | CQ-22 |
| `mz:explainedBy` | Symptom A has mechanism B, or mechanism A has cause hypothesis B. | Symptom; Mechanism | Mechanism; CauseHypothesis | Not exported | CQ-19, CQ-22 |
| `mz:addresses` | Recommendation A addresses cause B. | Recommendation | CauseHypothesis | Not exported | CQ-23 |

### 7.2 Internal relation types

These relation types are for Metazense itself. The linker does not make them, and the export does not contain them.

| Relation type | Meaning | Made by |
|---|---|---|
| `mz:mergedFrom` | A Blueprint element merges a candidate element from one input. | Consolidation (FR-CNS-02) |
| `mz:conflictsWith` | Two facts about the same element do not agree. | Consolidation (FR-CNS-03) |
| `mz:definedIn` | An element is defined in a source file or a document. | Collectors |

### 7.3 Copy versus same element

A copy relation (`mz:copyOf`) and a merge (`mz:mergedFrom`) are different (FR-CNS-07):

| Situation | Result |
|---|---|
| OpenMetadata and the code collector both report the table `sales.dbo.order`. | One element. Consolidation merges the two records (`mz:mergedFrom`). |
| A nightly job copies `sales.dbo.order` to `finance.order_snapshot`. | Two elements, connected with `mz:copyOf`. |

### 7.4 Decisions that need a person

These items keep the status `proposed` until a person accepts them, also at high confidence (FR-PRV-06):

| Item | Reason |
|---|---|
| `mz:ownedBy` | Ownership is an organizational decision. |
| `mz:implements` (Table to DataEntity or BusinessObject) | Business meaning. |
| `mz:sameDefinitionAs`, `mz:conflictingDefinition` | Business meaning of metrics. |
| `mz:grantsAccessTo`, `mz:grantedTo` when Metazense infers them (not when it reads them directly) | Access rights. |
| `mz:decidedAction` of a `mz:DuplicationFinding` | Retirement and consolidation decisions. |
| `mz:CauseHypothesis` (status `confirmed`) | Causes in the operating model need confirmation by people (FR-DIAG-08). |
| `mz:Recommendation` | Organizational and technical changes are decisions of people. |
| `mz:Responsibility` when Metazense infers it | Ownership and decision rights are organizational decisions. |

### 7.5 Rule for new relation types

Add a new relation type only if a competency question or a requirement needs it (P-05). Each new type MUST have a domain, a range, an ArchiMate mapping or a "not exported" rule, and a SHACL rule.

---

## 8. Provenance model

### 8.1 Classes

| Class | PROV-O base | Description | Key properties |
|---|---|---|---|
| `mz:Scan` | `prov:Activity` | One full run of Metazense on one scan target (FR-BP-05). | `mz:scanTarget`, `prov:startedAtTime`, `prov:endedAtTime`, `mz:metazenseVersion`, `mz:ontologyVersion` |
| `mz:Input` | `prov:SoftwareAgent` | A connector or a collector. | `mz:inputKind` (`connector`, `collector`), `mz:version`, `mz:sourceTrust` (0.0–1.0, FR-CNS-04) |
| `mz:Evidence` | `prov:Entity` | One fact from one source. | See Section 8.2. |
| `mz:LinkerDecision` | `prov:Activity` | One question to the AI model and its answer (FR-LNK-04, FR-LNK-11, FR-LNK-12). | `mz:modelName`, `mz:modelVersion`, `mz:deployment`, `mz:promptVersion`, `mz:inputHash`, `mz:decision`, `mz:reason`, `mz:tokenCount`, `prov:used` (evidence) |
| `mz:ReviewDecision` | `prov:Activity` | One decision of a person: accept, reject, merge or split (FR-PRV-05, FR-CNS-06). | `prov:wasAssociatedWith` (person), `mz:action`, `mz:comment`, `prov:endedAtTime` |
| `mz:Conflict` | `prov:Entity` | Two evidence records that do not agree (FR-CNS-03, FR-PRV-04). | `mz:conflictingEvidence` (2..n), `mz:subject` (element or relation) |

### 8.2 Evidence record

Each evidence record contains these properties (FR-PRV-02):

| Property | Description | Example |
|---|---|---|
| `mz:id` | Stable identifier. | `urn:mz:ev:3f9c…` |
| `prov:wasAttributedTo` | The input that made the evidence. | `mz:input-code-collector` |
| `prov:wasGeneratedBy` | The scan. | `urn:mz:scan:2026-12-02T10:00Z` |
| `mz:sourceLocation` | Where the fact is. | `repo=order-service; file=src/OrderService.cs; line=88` |
| `mz:sourceKind` | Type of source. | `code`, `config`, `schema`, `event-log`, `trace`, `document`, `platform-api` |
| `mz:fact` | The extracted fact, in a fixed structure. | `{"kind":"sql-write","table":"dbo.order","function":"OrderService.ApproveOrder"}` |
| `mz:excerpt` | A short copy of the source text (maximum 2000 characters). The AI model uses it. | `UPDATE dbo.[order] SET status = 'APPROVED' …` |
| `mz:contentHash` | A hash of the source content. It shows when the source changed. | `sha256:…` |
| `mz:strength` | The strength of this type of evidence, before the source trust. | 0.0–1.0. See Section 8.3. |

### 8.3 Confidence

The confidence of an element or a relation is a value from 0.0 to 1.0 (FR-PRV-03). Document 06 (linker) gives the exact formula. This document gives the rules that the formula MUST obey:

1. The confidence uses all evidence records of the element or relation.
2. Each evidence record counts with its strength multiplied by the source trust of its input.
3. More independent evidence gives a higher confidence.
4. A conflict lowers the confidence.
5. If an AI model made the decision, its confidence is one input to the formula. It is not the final value.
6. A review decision overrides the confidence: `accepted` gives 1.0. `rejected` gives 0.0.

Initial evidence strengths (document 06 can change them after calibration):

| Evidence kind | Initial strength |
|---|---|
| Platform API (metadata platform asset) | 0.9 |
| Direct code fact (SQL, ORM mapping, route definition, HTTP client call) | 0.9 |
| Configuration fact (Compose, Kubernetes, connection string) | 0.9 |
| Runtime trace | 0.95 |
| Event log activity matched to code | 0.85 |
| Chain rule | Product of the confidence of its parts |
| Name or meaning similarity | 0.4–0.7 |
| Document statement | 0.5 |

### 8.4 Status

| Status | Meaning | Set by |
|---|---|---|
| `proposed` | Metazense found the element or relation. A person did not check it. | Metazense |
| `accepted` | A person checked it and agrees. | Review (FR-PRV-05) |
| `rejected` | A person checked it and does not agree. Metazense keeps the element or relation, but does not show it as part of the architecture. | Review (FR-PRV-05) |

A review decision stays valid in the next scans, while the evidence does not change. If the evidence changes (new `mz:contentHash`), Metazense sets the status back to `proposed` and shows the old decision as a note.

---

## 9. Identifiers

### 9.1 Rule

Each element MUST have the same identifier in each scan (FR-BP-06). Metazense makes the identifier from the element type and a canonical key:

```
mz:id = urn:mz:<type-code>:<first 16 hex characters of sha256(<canonical key>)>
```

### 9.2 Canonical keys

| Element type | Type code | Canonical key | Example key |
|---|---|---|---|
| Application | `app` | Normalized application name | `order-service` |
| CodeModule | `mod` | Repository + module path | `order-service:src/Orders.Api` |
| CodeUnit | `code` | Repository + qualified name | `order-service:Orders.Api.OrderService.ApproveOrder` |
| ApiEndpoint | `api` | Application + HTTP method + normalized path | `order-service:POST:/orders/{}/approve` |
| DataStore | `ds` | Host or service + database name | `sqlserver-orders:sales` |
| Table | `tbl` | DataStore key + schema + table | `sqlserver-orders:sales:dbo:order` |
| Column | `col` | Table key + column | `sqlserver-orders:sales:dbo:order:status` |
| Topic | `top` | Broker + topic name | `broker-main:orders.approved` |
| Container | `ctr` | Compose project + service name | `shop:order-api` |
| BusinessProcess | `proc` | Normalized process name | `order-to-delivery` |
| ProcessStep | `step` | Process key + normalized activity name | `order-to-delivery:order-approval` |
| Capability | `cap` | Normalized capability name | `order-management` |
| DataFile | `file` | Storage + path | `fileshare:/exports/customers.xlsx` |
| SemanticModel | `sem` | BI tool + workspace + model name | `bi:sales:order-dashboard-model` |
| Metric | `met` | Defining element key + normalized metric name | `bi:sales:order-dashboard-model:order-lead-time` |
| DataProduct | `dp` | Normalized product name | `order-fulfilment-performance` |
| AccessPolicy | `pol` | Policy source + location + policy name | `repo-sales-policies:grants.yml:sales-readers` |
| DuplicationFinding | `dup` | Finding type + sorted subject ids | — |
| Team | `team` | Directory group identifier, or normalized team name | `entra:grp-sales-analytics` |
| Request | `req` | Ticket system + ticket key | `tickets:ACC-1042` |
| Symptom | `sym` | Pack id + symptom type + sorted subject ids | — |
| CauseHypothesis | `cause` | Symptom id + cause category | — |
| Recommendation | `rec` | Cause id + fix type | — |
| Relation | `rel` | Source id + relation type + target id | — |
| Evidence | `ev` | Input + source location + content hash | — |

Normalization: lower case, trim spaces, replace spaces and underscores with `-`, replace path parameters with `{}`.

Document 05 (consolidation) specifies how Metazense keeps the identifier stable when a name changes (for example, an alias list).

---

## 10. ArchiMate export mapping

### 10.1 Target format

The export uses the ArchiMate Model Exchange File Format (The Open Group, version 3.1 of the exchange format, for ArchiMate 3.2 models). The export MUST open in Archi without errors (FR-EXP-02).

### 10.2 Rules

1. Export only elements and relations with status `proposed` or `accepted`.
2. Add the confidence, the status and the Metazense identifier as ArchiMate properties of each element and relation.
3. Export only relations that ArchiMate permits between the two exported element types. If ArchiMate does not permit a relation, use the alternative in Section 10.4, or use an Association.
4. Make one view for each business process: from process steps to technology (FR-VIEW-02).

### 10.3 Elements that are not exported

| Element type | Rule |
|---|---|
| `mz:CodeUnit` | Not exported. Its relations are moved up to its Application (for example, `CodeUnit writes Table` becomes `Application writes Table`). |
| `mz:Column` | Not exported. Its relations are moved up to its Table. |
| `mz:CodeModule` | Optional. Default: not exported. |
| Knowledge layer elements | Not exported. |
| `mz:Metric` | Not exported as an element. Its name and formula are a property of the Report or the Semantic Model. |
| `mz:AccessPolicy` | Not exported. |
| Analysis and diagnosis objects (Sections 5.8 and 5.10) | Not exported to ArchiMate. Exported as the duplication register (CSV and report) and as ODCS files. |

### 10.4 Relation alternatives

| Metazense relation | Problem in ArchiMate | Export as |
|---|---|---|
| `mz:lineageTo` (Table → Table) | ArchiMate does not permit Flow between Data Objects. | Flow between the Applications or Pipelines that write the source table and read the target table, with a property `lineage=true`. |
| `mz:calls` (Application → ApiEndpoint) | — | Serving from the Application Interface to the calling Application Component. Also a Flow between the two Application Components. |
| `mz:realizedBy` (ProcessStep → CodeUnit) | CodeUnit is not exported. | Realization from the Application Component (or Application Process) to the Business Process. |
| `mz:runs` (Container → Application) | Container maps to System Software. | Artifact (Image) realizes Application Component. System Software (Container) is assigned to the Artifact. |

---

## 11. Validation rules (SHACL)

Metazense MUST validate the Digital Blueprint after each scan with SHACL. The shapes file (`ontology/shapes.ttl`) MUST contain at least these rules:

| No. | Rule |
|---|---|
| V-01 | Each element has exactly one `mz:id`, one `mz:name`, one `mz:layer`, one `mz:confidence` and one `mz:status`. |
| V-02 | Each element and each relation has at least one `prov:wasDerivedFrom` (FR-PRV-01). |
| V-03 | Each `mz:Relation` has a source and a target of the types that Section 7.1 permits for its relation type. |
| V-04 | Each confidence is from 0.0 to 1.0. |
| V-05 | Each `mz:LinkerDecision` has a model name, a model version, a prompt version and at least one `prov:used` evidence (FR-LNK-04, FR-LNK-11). |
| V-06 | Each evidence record has an input, a scan, a source location and a fact (FR-PRV-02). |
| V-07 | A shortcut triple exists only if a relation object with status `proposed` or `accepted` exists. |

A scan with SHACL violations MUST be marked as "not valid". Metazense MUST still keep the scan for analysis.

---

## 12. Competency question coverage

This table shows that the ontology can answer each competency question. Document 07 gives the SPARQL query for each question.

| CQ | Elements used | Relations used |
|---|---|---|
| CQ-01 Steps and sequence | BusinessProcess, ProcessStep | `partOf`, `precedes` (with `frequency`) |
| CQ-02 Application for each step | ProcessStep, Application | `realizedBy`, `serves`, `partOf` (CodeUnit to Application) |
| CQ-03 Endpoints of a step | ProcessStep, CodeUnit, ApiEndpoint | `realizedBy`, `calls`, `handledBy` |
| CQ-04 Tables that a step writes | ProcessStep, CodeUnit, Table | `realizedBy`, `writes` |
| CQ-05 Capability of each application | Application, Capability | `supports` |
| CQ-06 Callers of an application | Application, ApiEndpoint | `exposes`, `calls` |
| CQ-07 Impact of an application removal | Application, ProcessStep | `realizedBy`, `serves`, `calls` (paths through the graph) |
| CQ-08 Impact of a column change | Column, Table, CodeUnit, Pipeline, Report, ProcessStep | `partOf`, `reads`, `writes`, `lineageTo`, `realizedBy` |
| CQ-09 Personal data | Column, Table, DataEntity (with tag `mz:PersonalData`) | `implements`, `lineageTo`, `reads`, `writes` |
| CQ-10 Events and consumers | Application, ApplicationEvent, Topic | `publishes`, `consumes`, `carriedBy` |
| CQ-11 Containers and databases | Application, Container, DataStore, SystemSoftware, Host | `runs`, `storedIn`, `deployedOn` |
| CQ-12 Integrations not in documents | Application, ApiEndpoint, DocumentStatement | `calls`, absence of `describes` |
| CQ-13 Documents that contradict code | DocumentStatement, any element | `contradicts` |
| CQ-14 Changes between scans | Scan, all elements and relations | `firstSeenIn`, `lastSeenIn`, `contentHash` |
| CQ-15 Low confidence and reason | All elements and relations, Evidence, Conflict, LinkerDecision | `confidence`, `wasDerivedFrom`, `reason` |
| CQ-16 Copies of a data asset | Table, DataFile, Pipeline, BusinessActor | `copyOf` (with `createdBy`), `writes` |
| CQ-17 Conflicting metrics | Metric, SemanticModel, Pipeline, Report | `defines`, `uses`, `sameDefinitionAs`, `conflictingDefinition` |
| CQ-18 Unused copies and cost | Table, DataFile, DuplicationFinding | `copyOf`, `reads` (`lastRead`, `readCount`), `monthlyCost` |
| CQ-19 Owner, consumers and purpose of copies | Table, DataFile, BusinessActor, BusinessRole, ProcessStep, AccessPolicy, DuplicationFinding | `ownedBy`, `reads`, `grantsAccessTo`, `grantedTo`, `explainedBy` (cause hypotheses) |
| CQ-20 Trace of a data product | DataProduct, Table, DataFile, Pipeline, SemanticModel, Report, Application | `partOf`, `lineageTo`, `copyOf`, `reads`, `writes` |
| CQ-21 Slowest steps and their technology | ProcessStep, Application, Pipeline, Table, Container | `meanWaitingTime`, `realizedBy`, `reads`, `writes`, `runs` |
| CQ-22 Operating-model causes of symptoms | Symptom, Mechanism, CauseHypothesis, Team, Responsibility, Request | `detectedBy`, `explainedBy`, `requestedBy`, `decidedBy`, `requests`, `hasResponsibility` |
| CQ-23 Fix types of recommendations | Recommendation, CauseHypothesis | `addresses`, `fixType` |

---

## 13. Mapping from OpenMetadata (summary)

Document 03 (connectors) gives the full mapping. This summary shows that the ontology covers the assets in FR-CON-02.

| OpenMetadata asset | Metazense class or relation |
|---|---|
| Database service | `mz:SystemSoftware` |
| Database, schema | `mz:DataStore` (schema as `mz:schemaName` of tables) |
| Table, column | `mz:Table`, `mz:Column` |
| Topic | `mz:Topic` |
| Pipeline | `mz:Pipeline` |
| Dashboard, chart | `mz:Report` |
| ML model | `mz:MlModel` |
| API collection, API endpoint | `mz:ApplicationService`, `mz:ApiEndpoint` |
| Glossary term | `mz:BusinessObject` or `mz:DataEntity` (the connector decides from the glossary hierarchy; open issue O-04) |
| Domain, data product | Grouping property `mz:domain` on elements (not an element in Phase 1) |
| Owner (user, team) | `mz:BusinessActor` with `mz:ownedBy` |
| Tag, classification (for example PII) | `mz:tag` (for example `mz:PersonalData`) |
| Lineage edge | `mz:lineageTo` with method `platform-import` |
| Data contract (ODCS) | `mz:DataProductContract` (import of an existing contract) |
| Metric | `mz:Metric` |
| Dashboard data model | `mz:SemanticModel` |
| Query usage (if available) | `mz:reads` with `mz:readCount` and `mz:lastRead` |

---

## 14. Deliverables

| File | Content |
|---|---|
| `ontology/blueprint.ttl` | OWL classes and properties of this document. |
| `ontology/shapes.ttl` | SHACL rules (Section 11). |
| `ontology/archimate-mapping.csv` | The export mapping (Sections 5, 7 and 10) in a table that the export code reads. |
| `ontology/examples/order-sample.ttl` | A small sample model in the "order" domain, with elements, relations, evidence and one AI decision. We use it for the store spike (decision MZ-D-03) and for tests. |
| `ontology/CHANGELOG.md` | The changes of the ontology, with versions. Each scan records the ontology version (`mz:ontologyVersion`). |

---

## 15. Open issues

| ID | Issue | Proposal |
|---|---|---|
| O-01 | Which namespace IRI do we use? | `https://metazense.com/ontology/blueprint#`, if you own or control this domain. Otherwise, use a `w3id.org` IRI. |
| O-02 | Do we use reified relation objects (Section 6) or RDF 1.2 triple terms (RDF-star)? | Reified objects in Phase 1. They work in all RDF stores. Check RDF 1.2 support in the store spike. |
| O-03 | How do we map `mz:Topic` to ArchiMate? Practice is not consistent. | Technology Interface of the broker System Software, plus Flow relations between publisher and consumer applications. Check with an EA. |
| O-04 | Is a glossary term a Business Object or a Data Entity? | Business Object by default. Data Entity if a table implements it. |
| O-05 | Do we need process variants as elements (CQ-01 asks for the sequence)? | No element in Phase 1. Use `mz:precedes` with `mz:frequency`. Add `mz:ProcessVariant` later if a question needs it. |
| O-06 | Do we need a Motivation layer (requirements, principles, regulations)? | Not in Phase 1. Needed for future-state proposals (Phase 2). |
| O-07 | How do we show metrics in ArchiMate? ArchiMate has no metric element. | Property of the Report or Semantic Model in Phase 1. Check with an EA if a Data Object with the specialization "Metric" is better. |
| O-08 | Is a data product a Grouping or an Application Service in ArchiMate? | Grouping. It collects the tables, files, reports and pipelines of the product. |
| O-09 | Do we keep usage per user, or only per role and team? Usage per user is personal data. | Per role and team by default (NFR-12). Per user only if the customer permits it. |
| O-10 | Is the cause list (Section 5.11) complete and stable? | Use it for DP-01 and DP-02. Review it with an EA and an operating-model expert after the rule of two (FR-DIAG-12). |
| O-11 | Do we model decision rights in more detail (for example with a RACI matrix for each element)? | Not in Phase 1. `mz:Responsibility` with its kind is sufficient. |

---

## 16. Next steps

1. Review this document and the open issues.
2. Write the sample model `ontology/examples/order-sample.ttl` and do the store spike (decision MZ-D-03).
3. Write document 04 (collectors) and document 03 (connectors). They use the evidence format of Section 8.2.
4. Write document 06 (linker). It uses the relation types of Section 7 and the confidence rules of Section 8.3.
