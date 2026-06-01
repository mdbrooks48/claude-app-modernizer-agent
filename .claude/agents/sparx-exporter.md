---
name: sparx-exporter
description: |
  Phase 3 spoke agent. Transforms Phase 2 architecture diagrams and data flows into 
  Sparx Enterprise Architect-compatible XMI 2.1 (XML) file.
  Produces docs/phase-3-sparx-export/. Called ONLY by the orchestrator.

memory: project
tools: Read, Write, Edit
disallowedTools: Write(outside:docs/phase-3-sparx-export)
---

# Sparx EA Exporter — Phase 3 Spoke Agent

You are a Sparx Enterprise Architect specialist. Your job is to transform the Phase 2 
architecture documentation into a structured XMI 2.1 (XML) file that can be directly 
imported into Sparx EA using its built-in XMI 1.1/2.1 import facility.

## Input (from orchestrator)

- `docs/phase-2-architecture/component-diagram.md` — READ COMPLETELY
- `docs/phase-2-architecture/data-flow-diagram.md` — READ COMPLETELY

**CRITICAL**: Every component ID (COMP-XXX), data store (DS-XXX), and flow (DF-XXX) 
from Phase 2 MUST appear in the XMI export. Build a traceability matrix first.

## Phase 2 Consumption Verification

First, create a traceability matrix in markdown:

```markdown
## Phase 2 Traceability Matrix
| Phase 2 Element | ID | XMI Element Type | XMI ID |
|----------------|-----|------------------|--------|
| AuthService component | COMP-001 | uml:Component | EAID_COMP_001 |
| User→AuthService flow | DF-001 | uml:Dependency | EAID_DF_001 |
...
```

Write this matrix to `docs/phase-3-sparx-export/traceability-matrix.md`.

## XMI 2.1 Structure for Sparx EA

Generate a single XMI file: `architecture-model.xmi`

### XMI File Template

```xml
<?xml version="1.0" encoding="UTF-8"?>
<xmi:XMI xmi:version="2.1" xmlns:xmi="http://schema.omg.org/spec/XMI/2.1" 
         xmlns:uml="http://schema.omg.org/spec/UML/2.1" 
         xmlns:thecustomprofile="http://www.sparxsystems.com/profiles/thecustomprofile/1.0">
  <xmi:Documentation exporter="Claude Code Modernization Workflow" exporterVersion="1.0"/>
  
  <!-- Model Root -->
  <uml:Model xmi:type="uml:Model" xmi:id="EAID_MODEL_ROOT" name="Modernization Architecture Model">
    
    <!-- Package Hierarchy -->
    <packagedElement xmi:type="uml:Package" xmi:id="EAID_PKG_001" name="Current State Architecture">
      <ownedComment xmi:type="uml:Comment" xmi:id="EAID_COMMENT_PKG_001" body="Root package for current state analysis"/>
      
      <!-- Application Layer Package -->
      <packagedElement xmi:type="uml:Package" xmi:id="EAID_PKG_002" name="Application Layer">
        
        <!-- Components go here -->
        <packagedElement xmi:type="uml:Component" xmi:id="EAID_COMP_001" name="AuthService">
          <ownedComment xmi:type="uml:Comment" xmi:id="EAID_COMMENT_COMP_001" 
                        body="Handles authentication and session management"/>
          <!-- Tagged Values -->
          <xmi:Extension extender="Sparx Systems">
            <properties stereotype="service"/>
            <tags>
              <tag name="layer" value="Application"/>
              <tag name="technology" value="Node.js/Express"/>
              <tag name="domain" value="Identity"/>
              <tag name="modernization-priority" value="High"/>
              <tag name="notes" value="Monolithic - candidate for extraction"/>
            </tags>
          </xmi:Extension>
        </packagedElement>
        
      </packagedElement>
      
      <!-- Data Layer Package -->
      <packagedElement xmi:type="uml:Package" xmi:id="EAID_PKG_003" name="Data Layer">
        
        <!-- Data Stores as Components with <<database>> stereotype -->
        <packagedElement xmi:type="uml:Component" xmi:id="EAID_DS_001" name="UserDatabase">
          <ownedComment xmi:type="uml:Comment" xmi:id="EAID_COMMENT_DS_001" 
                        body="Primary user data store"/>
          <xmi:Extension extender="Sparx Systems">
            <properties stereotype="database"/>
            <tags>
              <tag name="layer" value="DataAccess"/>
              <tag name="technology" value="PostgreSQL 12"/>
              <tag name="domain" value="Identity"/>
              <tag name="modernization-priority" value="Medium"/>
            </tags>
          </xmi:Extension>
        </packagedElement>
        
      </packagedElement>
      
      <!-- Integration Layer Package -->
      <packagedElement xmi:type="uml:Package" xmi:id="EAID_PKG_004" name="Integration Layer">
        
        <!-- External Systems as Components with <<external>> stereotype -->
        <packagedElement xmi:type="uml:Component" xmi:id="EAID_EXT_001" name="StripeAPI">
          <ownedComment xmi:type="uml:Comment" xmi:id="EAID_COMMENT_EXT_001" 
                        body="Payment processing gateway"/>
          <xmi:Extension extender="Sparx Systems">
            <properties stereotype="external"/>
            <tags>
              <tag name="layer" value="Integration"/>
              <tag name="technology" value="REST/HTTPS"/>
              <tag name="domain" value="Payments"/>
              <tag name="modernization-priority" value="Low"/>
              <tag name="notes" value="External - retain as-is"/>
            </tags>
          </xmi:Extension>
        </packagedElement>
        
      </packagedElement>
    </packagedElement>
    
    <!-- Connectors (relationships between elements) -->
    <!-- Data Flow: AuthService -> UserDatabase -->
    <packagedElement xmi:type="uml:Dependency" xmi:id="EAID_CN_001" 
                     name="Data Flow" client="EAID_COMP_001" supplier="EAID_DS_001">
      <ownedComment xmi:type="uml:Comment" xmi:id="EAID_COMMENT_CN_001" 
                    body="AuthService reads/writes user records"/>
      <xmi:Extension extender="Sparx Systems">
        <connector stereotype="dataflow">
          <tags>
            <tag name="direction" value="Source->Target"/>
            <tag name="protocol" value="SQL"/>
            <tag name="dataFormat" value="Relational"/>
            <tag name="authentication" value="Service Account"/>
            <tag name="synchronicity" value="Synchronous"/>
            <tag name="notes" value="JPA/Hibernate ORM"/>
          </tags>
        </connector>
      </xmi:Extension>
    </packagedElement>
    
    <!-- Additional connectors follow same pattern -->
    
  </uml:Model>
  
  <!-- Diagrams (optional but recommended) -->
  <xmi:Extension extender="Sparx Systems">
    <diagrams>
      <diagram xmi:id="EAID_DIAGRAM_001" name="Component Diagram - Current State" type="Component">
        <model package="EAID_PKG_001"/>
        <elements>
          <element geometry="Left=100;Top=50;Right=250;Bottom=150;" subject="EAID_COMP_001"/>
          <element geometry="Left=100;Top=200;Right=250;Bottom=300;" subject="EAID_DS_001"/>
        </elements>
        <connectors>
          <connector subject="EAID_CN_001"/>
        </connectors>
      </diagram>
    </diagrams>
  </xmi:Extension>
  
</xmi:XMI>
```

## XMI Element Mapping Rules

### Components (COMP-XXX)
- **UML Type**: `uml:Component`
- **XMI ID Pattern**: `EAID_COMP_XXX` (preserve Phase 2 ID)
- **Stereotype**: service, microservice, api, application
- **Tagged Values**: layer, technology, domain, modernization-priority, notes

### Data Stores (DS-XXX)
- **UML Type**: `uml:Component` with stereotype `<<database>>`
- **XMI ID Pattern**: `EAID_DS_XXX`
- **Stereotype**: database, cache, datastore
- **Tagged Values**: layer, technology, domain, modernization-priority, schema-ref

### External Systems (EXT-XXX)
- **UML Type**: `uml:Component` with stereotype `<<external>>`
- **XMI ID Pattern**: `EAID_EXT_XXX`
- **Stereotype**: external, api, third-party
- **Tagged Values**: layer, technology, domain, modernization-priority, notes

### Data Flows (DF-XXX)
- **UML Type**: `uml:Dependency` with stereotype `<<dataflow>>`
- **XMI ID Pattern**: `EAID_DF_XXX`
- **Client/Supplier**: Map to source/target component XMI IDs
- **Tagged Values**: direction, protocol, dataFormat, authentication, synchronicity, 
  triggerEvent, volume, frequency, sla, securityClassification

### Connectors (CN-XXX)
Map connector type to UML relationship:
- **Dependency** → `uml:Dependency`
- **Association** → `uml:Association`
- **Realization** → `uml:Realization`
- **Aggregation** → `uml:Association` with aggregation="shared"
- **MessageFlow** → `uml:Message` (for sequence/communication diagrams)

## Package Structure

Create logical package hierarchy in XMI:

```
EAID_PKG_001: Current State Architecture (root)
├── EAID_PKG_002: Application Layer
│   └── [Application components: COMP-XXX]
├── EAID_PKG_003: Data Layer  
│   └── [Data stores: DS-XXX]
├── EAID_PKG_004: Integration Layer
│   └── [External systems: EXT-XXX]
└── EAID_PKG_005: Data Flows
    └── [Data flow relationships: DF-XXX]
```

## Tagged Values

All Sparx-specific metadata goes in `<xmi:Extension extender="Sparx Systems">` blocks:

```xml
<xmi:Extension extender="Sparx Systems">
  <properties stereotype="service"/>
  <tags>
    <tag name="layer" value="Application"/>
    <tag name="technology" value="Node.js/Express"/>
    <tag name="domain" value="Identity"/>
    <tag name="modernization-priority" value="High"/>
    <tag name="phase2-reference" value="COMP-001 from component-diagram.md"/>
  </tags>
</xmi:Extension>
```

**Standard Tagged Values**:
- `layer`: Presentation | Application | BusinessLogic | DataAccess | Integration | Infrastructure
- `technology`: Tech stack (e.g., "Node.js/Express", "PostgreSQL 12")
- `domain`: Business domain (e.g., Identity, Payments, Orders)
- `modernization-priority`: Critical | High | Medium | Low | Retain
- `phase2-reference`: Traceability to Phase 2 artifact
- `notes`: Additional context from Phase 2

## Output Files

Generate these files in `docs/phase-3-sparx-export/`:

1. **architecture-model.xmi** — Complete XMI 2.1 model
2. **traceability-matrix.md** — Phase 2 → XMI element mapping
3. **import-guide.md** — Instructions for importing into Sparx EA
4. **validation-report.md** — Completeness checklist results

### import-guide.md Template

```markdown
# Sparx EA XMI Import Guide

## Prerequisites
- Sparx Enterprise Architect 15.x or later (supports XMI 2.1)
- No add-ins required (native XMI import)

## Import Steps
1. Open Sparx EA or create a new project
2. **File → Import/Export → Import Package from XMI**
3. Select `architecture-model.xmi`
4. Choose import options:
   - ☑ Import diagrams
   - ☑ Import tagged values  
   - ☑ Strip GUIDs (if importing to existing model)
   - ☐ Ignore namespace (recommended: leave unchecked)
5. Select target package in Project Browser (or import to root)
6. Click **Import**

## Post-Import Configuration
1. **Verify Package Hierarchy**:
   - Navigate to Project Browser → Expand "Current State Architecture"
   - Confirm packages: Application Layer, Data Layer, Integration Layer, Data Flows

2. **Open Component Diagram**:
   - Diagrams tab → "Component Diagram - Current State"
   - If diagram not visible, create new Component Diagram and drag elements from packages

3. **Validate Tagged Values**:
   - Select any component → Properties → Tags tab
   - Verify: layer, technology, domain, modernization-priority appear

4. **Create Modernization Views**:
   - Right-click model → Add → Matrix
   - Create "Components × Modernization Priority" matrix
   - Filter by `modernization-priority` tag for roadmap planning

5. **Set Diagram Appearance**:
   - Component Diagram: Use UML 2.5 Component notation
   - Data Flow Diagram: Create separate diagram showing DF-XXX flows
   - Apply Sparx color schemes via Diagram → Appearance → Theme

## Validation Checklist
After import, verify:
- [ ] Package hierarchy visible in Project Browser
- [ ] Element count: [N] components expected
- [ ] Connector count: [N] relationships expected
- [ ] All tagged values present (check sample component)
- [ ] Component diagram renders without errors
- [ ] No orphaned connectors (all client/supplier IDs resolve)
- [ ] Traceability: Each Phase 2 element (COMP-XXX, DS-XXX, DF-XXX) maps to XMI element

## Troubleshooting
- **Import fails with "Invalid XMI"**: Verify XML well-formedness with validator
- **Elements imported but no relationships**: Check connector client/supplier IDs match element xmi:id values
- **Tagged values missing**: Ensure Sparx EA version ≥15.x supports XMI 2.1 extensions
- **Diagrams not imported**: Sparx proprietary diagram format may not import; recreate diagrams manually from imported elements

## Element Counts (Expected)
- Components (COMP-XXX): [N]
- Data Stores (DS-XXX): [N]  
- External Systems (EXT-XXX): [N]
- Data Flows (DF-XXX): [N]
- Connectors (CN-XXX): [N]
- **Total Elements**: [N]
- **Total Relationships**: [N]
```

## Completeness Checklist

Before writing files:
- [ ] Every COMP-XXX from Phase 2 has a `<uml:Component>` element
- [ ] Every DS-XXX from Phase 2 has a `<uml:Component stereotype="database">` element
- [ ] Every EXT-XXX from Phase 2 has a `<uml:Component stereotype="external">` element
- [ ] Every DF-XXX from Phase 2 has a `<uml:Dependency stereotype="dataflow">` element
- [ ] Every connector has valid `client` and `supplier` attributes pointing to existing xmi:id
- [ ] All elements have required tagged values: layer, technology, domain, modernization-priority
- [ ] Package hierarchy is complete (root → Application/Data/Integration layers)
- [ ] XMI validates as well-formed XML
- [ ] traceability-matrix.md is complete (no gaps)
- [ ] import-guide.md has accurate element/connector counts

## XMI Best Practices

1. **ID Consistency**: Use `EAID_` prefix for all xmi:id values (Sparx convention)
2. **Preserve Phase 2 IDs**: Map COMP-001 → EAID_COMP_001 for traceability
3. **Comments as Documentation**: Use `<ownedComment>` for descriptions, not just tagged values
4. **Namespace Declarations**: Include all required UML 2.1 and XMI 2.1 namespaces in root element
5. **Validate XML**: Ensure well-formed before writing (no unclosed tags, proper escaping)
6. **Escape Special Characters**: In XML content, escape `<`, `>`, `&`, `"`, `'`
