# fhir-onotology

## Ontology v0 (draft)

### Root classes

- `ResourceType` — FHIR resource type (`Patient`, `Encounter`, `Observation`, etc.)
- `Resource` — abstract base `ResourceType`
- `DomainResource` — abstract `ResourceType`, subclass of `Resource` (adds narrative/contained/extension)
- `MetadataResource` — common ancestor for conformance and knowledge artifacts
- `CanonicalResource` — abstract resource template for canonical artifacts
- `DataType` — FHIR data types (primitive + complex: `string`, `CodeableConcept`, `Reference`, `Period`, ...)
- `ElementDefinition` — resource element definition (`Patient.name`, `Observation.value[x]`, ...)
- `FHIRRelease` — explicit FHIR version (e.g. `4.0.1`, `5.0.0`, `6.0.0-ballot3`)
- `ImplementationGuide` — implementation context (canonical, version, packageId, profiling rules)
- `IGRelease` — specific `ImplementationGuide` release (e.g. `us.core#6.1.0`)
- `Profile` — set of constraints for `ResourceType` and its `ElementDefinition` (e.g. US Core Patient)
- `Extension` — FHIR extension for additional data (custom structure with canonical URL and context)
- `CodeSystem` — source of codes and hierarchies (`SNOMED CT`, `LOINC`, local systems)
- `ValueSet` — code selection set/rules from one or more `CodeSystem`
- `ResourceCategory` — top-level resource category (`Foundation`, `Base`, `Clinical`, `Financial`, `Specialized`)
- `ResourceSubcategory` — subcategory within a `ResourceCategory`
- `WorkingGroup` — HL7 working group responsible for resource areas
- `Pattern` — abstraction of recurring structure/interface across resources
- `DesignPattern` — model-level design pattern (e.g. `FiveWs`)
- `InterfacePattern` — interface-level pattern (e.g. `Participant`)
- `PatternFacet` — pattern facet (e.g. `Event`/`Request`/`Definition` for `FiveWs`)
- `Interaction` — FHIR REST interactions (`read`, `vread`, `create`, `update`, `patch`, `delete`, `search-type`, ...)
- `Operation` — FHIR operations (`$everything`, `$validate`, `$expand`, `$lookup`, ...)

### Base relations

- `ResourceType --extends--> ResourceType`
- `DomainResource --isA--> Resource`
- `MetadataResource --isA--> DomainResource`
- `CanonicalResource --isA--> DomainResource`
- `FHIRRelease --defines--> ResourceType`
- `FHIRRelease --defines--> DataType`
- `FHIRRelease --defines--> Interaction`
- `FHIRRelease --defines--> Operation`
- `ResourceType --usesDataType--> DataType`
- `ResourceType --consistsOf--> ElementDefinition`
- `ElementDefinition --usesDataType--> DataType`
- `ElementDefinition --boundTo--> ValueSet`
- `ElementDefinition --allowsExtension--> Extension`
- `ResourceType --definedInFHIRRelease--> FHIRRelease`
- `DataType --definedInFHIRRelease--> FHIRRelease`
- `Interaction --definedInFHIRRelease--> FHIRRelease`
- `Operation --definedInFHIRRelease--> FHIRRelease`
- `ImplementationGuide --hasRelease--> IGRelease`
- `IGRelease --versionOf--> ImplementationGuide`
- `IGRelease --targetsFHIRRelease--> FHIRRelease`
- `ImplementationGuide --constrains--> ResourceType`
- `ImplementationGuide --constrains--> ElementDefinition`
- `ImplementationGuide --publishes--> Profile`
- `ImplementationGuide --publishes--> Extension`
- `IGRelease --publishes--> Profile`
- `IGRelease --publishes--> Extension`
- `Profile --constrains--> ResourceType`
- `Profile --constrains--> ElementDefinition`
- `Profile --allowsExtension--> Extension`
- `Extension --usesDataType--> DataType`
- `Extension --boundTo--> ValueSet`
- `ImplementationGuide --publishes--> CodeSystem`
- `ImplementationGuide --publishes--> ValueSet`
- `IGRelease --publishes--> CodeSystem`
- `IGRelease --publishes--> ValueSet`
- `ImplementationGuide --definesInteraction--> Interaction`
- `ImplementationGuide --definesOperation--> Operation`
- `ValueSet --drawsFrom--> CodeSystem`
- `ResourceCategory --hasSubcategory--> ResourceSubcategory`
- `ResourceType --categorizedAs--> ResourceSubcategory`
- `WorkingGroup --owns--> ResourceType`
- `ResourceType --ownedBy--> WorkingGroup`
- `DesignPattern --isA--> Pattern`
- `InterfacePattern --isA--> Pattern`
- `Pattern --hasFacet--> PatternFacet`
- `ResourceType --implementsPattern--> Pattern`
- `ResourceType --implementsFacet--> PatternFacet`
- `Pattern --mappedAt--> ElementDefinition`
- `ResourceType --supportsInteraction--> Interaction`
- `ResourceType --supportsOperation--> Operation`

### FHIR hierarchy notes

- Target baseline: `FHIR R4 (4.0.1)`.
- In `R4`: `Resource` and `DomainResource` are base resource types; `MetadataResource` exists as a **logical** specialization (pattern for conformance/knowledge artifacts).
- In `R5`: `MetadataResource` is an abstract **resource** specialization of `DomainResource` (not only logical pattern).
- In `R5`: `CanonicalResource` is available as abstract **resource** specialization of `DomainResource`.
- In `R4`, a few resources specialize `Resource` directly (not `DomainResource`): `Binary`, `Bundle`, `Parameters`.

### Versioning notes

- Keep version as first-class data:
  - `FHIRRelease` identifies the core model version.
  - `IGRelease` identifies a concrete IG release (`canonical + version`).
- A single ontology instance may include multiple releases simultaneously (e.g. R4 core + R6 CI taxonomy) with explicit release links.
- Recommended canonical identifiers:
  - `FHIRRelease.id`: `hl7.fhir.r4.core#4.0.1`
  - `IGRelease.id`: `<ig-package>#<version>` (e.g. `hl7.fhir.us.core#6.1.0`)

### Resource type categories

Source (navigational taxonomy): `https://build.fhir.org/resourcelist.html` (CI build, `FHIR v6.0.0-ballot3`).

- `Foundation`
  - `Conformance`
  - `Terminology`
  - `Security`
  - `Documents`
  - `Other`
- `Base`
  - `Individuals`
  - `Entities #1`
  - `Entities #2`
  - `Workflow`
  - `Management`
- `Clinical`
  - `Summary`
  - `Diagnostics`
  - `Medications`
  - `Care Provision`
  - `Request & Response`
- `Financial`
  - `Support`
  - `Billing`
  - `Payment`
  - `General`
- `Specialized`
  - `Public Health & Research`
  - `Definitional Artifacts`
  - `Evidence-Based Medicine`
  - `Quality Reporting & Testing`
  - `Medication Definition`

### Working groups

Source: `By Work Group` tab on `https://build.fhir.org/resourcelist.html`.

- `Biomedical Research and Regulation`
- `Community Based Collaborative Care`
- `Clinical Decision Support`
- `Clinical Quality Information`
- `Health Care Devices`
- `FHIR Infrastructure`
- `Financial Management`
- `Imaging Integration`
- `Infrastructure And Messaging`
- `Orders and Observations`
- `Patient Administration`
- `Patient Care`
- `Public Health`
- `Pharmacy`
- `Structured Documents`
- `Security`
- `Terminology Infrastructure`

### Patterns

Source: `https://build.fhir.org/patterns.html` (CI build, `FHIR v6.0.0-ballot3`).

- Design patterns:
  - `FiveWs (Attribution)`
  - `FiveWs.Event`
  - `FiveWs.Request`
  - `FiveWs.Definition`
- Interface patterns:
  - `Participant`
  - `Participant-Contactable`
  - `Participant-Living`

Notes:
- `ResourceType --implementsPattern--> Pattern` captures that a resource follows a pattern.
- `Pattern --mappedAt--> ElementDefinition` captures where pattern semantics are realized in specific elements.

### Common attributes (recommended)

- `id`
- `canonicalUrl`
- `version`
- `name`
- `status`

## Bun commands

Install dependencies:

```bash
bun install
```

Run:

```bash
bun run index.ts
```

This project was created using `bun init` in Bun v1.3.9.
