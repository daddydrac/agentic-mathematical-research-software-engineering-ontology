# Ontological Mathematics Researcher + Software Engineering Graph

**A BFO/CCO-aligned OWL-DL ontology for mathematical discovery, software engineering planning, DevOps awareness, risk reasoning, simplicity pressure, and control-flow correctness.**

Invariant Forge is designed for an expert research-and-engineering agent that needs to plan like an architect, reason like a mathematical researcher, engineer like a senior software developer, and back-check like an SRE/correctness reviewer.

The ontology is not a catalog of Python, C++, CUDA, library, or tool versions. Those are project facts. Invariant Forge models the abstract concepts that let an agent decide what matters: objectives, plans, assumptions, representations, transformations, invariants, risks, mitigations, components, deployments, observable signals, validation checks, and malformed control-flow findings.

## Files

```text
invariant-forge.owl   # RDF/XML OWL ontology
README.md             # this guide
```

## Catchy idea

> **Forge invariants, not just plans.**

The ontology treats equations, code, dashboards, tests, and deployment steps as downstream artifacts of deeper structure:

```text
surface complexity
→ representation search
→ latent structure
→ transformation family
→ invariant
→ compression fidelity
→ recursive closure
→ generative necessity
→ symbolic shadow / code / proof / deployment
→ transfer and validation
```

## Design center

Invariant Forge follows this modeling discipline:

```text
Plans are information artifacts.
Executions are processes.
Components are information or artifact specifications, not running processes.
Capabilities are realizable entities.
Risks are descriptive planning artifacts about possible adverse outcomes.
Mitigations are prescriptive artifacts or planned acts.
Validation checks are specifications or processes that produce evidence.
Control-flow graphs are information artifacts.
Actual runtime behavior is a process.
Mathematics is modeled through transformations, constraints, invariants,
compression, recursion, necessity, proof, and transfer.
```

## Imported alignment spine

The ontology imports BFO and selected CCO modules:

```text
BFO core
CCO Information Entity Ontology
CCO Event Ontology
CCO Agent Ontology
CCO Artifact Ontology
CCO Quality Ontology
CCO Extended Relation Ontology
CCO Time Ontology
CCO Units of Measure Ontology
```

Key CCO anchors used by this draft:

| CCO pattern | How Invariant Forge uses it |
|---|---|
| Information Content Entity | plans, source code artifacts, specs, proofs, logs, traces, findings |
| Prescriptive Information Content Entity | plans, task specs, runbooks, constraints, validation checks, control-flow specs |
| Descriptive Information Content Entity | assumptions, decisions, risks, findings, observations, claims |
| Measurement Information Content Entity | confidence, priority, impact, likelihood, complexity measurements |
| Algorithm | proof search, representation search, deployment, validation, back-checking |
| Planned Act | implementation, validation, deployment, risk assessment, back-checking |
| Information Processing Artifact | execution systems, runtimes, planners, reasoners, retrieval systems |

## Main modules

### 1. Core

Shared BFO/CCO-aligned categories:

```text
InformationArtifact
PrescriptiveArtifact
DescriptiveArtifact
RepresentationalArtifact
MeasurementArtifact
Capability
EngineeringProcess
PlannedEngineeringAct
InformationProcessingSystem
DesignQuality
```

### 2. Planning

For technical project management and architecture planning:

```text
Objective
Plan
EngineeringPlan
ResearchPlan
TaskSpecification
MilestoneSpecification
Assumption
VerifiedAssumption
ConstraintSpecification
EngineeringDecision
TradeoffAssessment
AcceptanceCriterion
ExecutablePlan
```

Useful questions:

```sparql
Which tasks depend on unverified assumptions?
Which plans have validation checks and acceptance criteria?
Which decisions introduced constraints?
Which objectives are threatened by risks?
```

### 3. Mathematical research

For representation-first discovery:

```text
SurfacePhenomenonDescription
RepresentationHypothesis
RepresentationMap
LatentStructureDescription
TransformationFamily
TransformationSpecification
Invariant
WellGroundedInvariant
CompressionPrinciple
CompressionFidelityAssessment
RecursiveClosureBehavior
GenerativeNecessityClaim
EvidenceBackedGenerativeNecessityClaim
SymbolicShadow
ProofArtifact
CounterexampleArtifact
TransferTestSpecification
InterpretabilityCertificate
```

Useful questions:

```sparql
Which invariants do not specify a transformation family?
Which claims lack evidence or proof status?
Which representation maps state preserved invariants?
Which symbolic shadows trace back to a generative necessity claim?
```

### 4. Software engineering

For code structure, contracts, behavior, and tests:

```text
SoftwareSystemSpecification
SoftwareComponent
ServiceSpecification
ModuleSpecification
Repository
SourceCodeArtifact
BuildArtifact
InterfaceSpecification
ContractSpecification
BehaviorSpecification
TestSpecification
DependencySpecification
DataStoreSpecification
```

Useful questions:

```sparql
Which components expose which interfaces?
Which contracts are implemented by which components?
Which components introduce dependencies without adding capability?
Which code artifacts build into which deployment artifacts?
```

### 5. DevOps / SRE

For deployability, runtime, observability, and incidents:

```text
DeploymentUnitSpecification
RuntimeEnvironmentSpecification
PipelineSpecification
PipelineExecutionProcess
ReleaseProcess
IncidentProcess
IncidentReport
ObservableSignal
Metric
LogArtifact
TraceArtifact
AlertSpecification
Runbook
ServiceLevelObjective
OperationalBurdenMeasurement
```

Useful questions:

```sparql
Which deployment units lack observable signals?
Which alerts lack runbooks?
Which incidents violate SLOs?
Which systems have high operational burden?
```

### 6. Risk and mitigation

For risk identification and project governance:

```text
Risk
ArchitecturalRisk
MathematicalRisk
TechnicalRisk
OperationalRisk
ScheduleRisk
ComplexityRisk
ControlFlowRisk
DependencyRisk
DataRisk
ObservabilityRisk
SecurityRisk
FailureMode
RiskAssessment
ImpactEstimate
LikelihoodEstimate
MitigationSpecification
MitigationProcess
RiskAcceptanceDecision
DetectionMechanism
MitigatedRisk
EvidenceBackedRisk
```

Useful questions:

```sparql
Which risks affect this objective?
Which risks have mitigation specifications?
Which risks are supported by evidence?
Which complexity risks arise from unnecessary dependencies?
```

### 7. Control-flow correctness

For malformed planning logic, branch checking, loop termination, and back-checking:

```text
ControlFlowSpecification
StateSpecification
TransitionSpecification
BranchSpecification
LoopSpecification
WellFormedLoopSpecification
GuardCondition
Precondition
Postcondition
InvariantCondition
TerminationCondition
RecoveryPath
ConformanceCheckSpecification
BackCheckSpecification
BackCheckProcess
MalformedControlFlowFinding
UnreachableStateFinding
MissingPreconditionFinding
MissingPostconditionFinding
InvariantViolationFinding
```

Useful questions:

```sparql
Which transitions lack preconditions?
Which loops have termination conditions?
Which states have recovery paths?
Which findings identify invariant violations?
```

### 8. Evidence and validation

For auditability and epistemic grounding:

```text
EvidenceArtifact
SourceDocument
Observation
Finding
Justification
RetrievalResult
VerificationResult
ValidationCheckSpecification
ValidationCheckProcess
ContradictionFinding
UnverifiedAssumptionFinding
CoverageGapFinding
ConfidenceMeasurement
```

Useful questions:

```sparql
Which claims are supported by evidence?
Which assumptions have verification results?
Which findings contradict a decision?
Which retrieval results support a plan step?
```

### 9. Simplicity and design quality

For engineering with simplicity and finesse:

```text
SimplicityQuality
ComplexityQuality
CouplingQuality
CohesionQuality
ConceptualSurfaceAreaQuality
OperationalBurdenQuality
CapabilityToComplexityRatio
FailureModeCount
AbstractionLeakFinding
UnnecessaryDependencyFinding
SimplerAlternativeAssessment
DesignComparison
```

Useful questions:

```sparql
Which plan is simpler than another while achieving equivalent objectives?
Which components add dependencies without adding capability?
Which design has high failure-mode count?
Which abstraction leaks create complexity risk?
```

## OWL-DL compliance discipline

This draft is intended to stay inside OWL-DL by design:

```text
1. Classes are classes only.
2. Object properties are object properties only.
3. Datatype properties are datatype properties only.
4. Annotation properties are annotation properties only.
5. The same IRI is not reused as both a class and an individual.
6. The ontology does not use unrestricted metamodeling.
7. The ontology does not use class-as-instance modeling.
8. Broad governance checks are modeled as SHACL/rule-layer obligations, not as closed-world OWL axioms.
```

The OWL file includes a few safe OWL class definitions using existential restrictions, for example:

```text
VerifiedAssumption
  ≡ Assumption and verifiedBy some VerificationResult

ExecutablePlan
  ≡ EngineeringPlan
     and hasAcceptanceCriterion some AcceptanceCriterion
     and validatedBy some ValidationCheckSpecification

WellGroundedInvariant
  ≡ Invariant and hasTransformationFamily some TransformationFamily

MitigatedRisk
  ≡ Risk and mitigatedBy some MitigationSpecification

WellFormedLoopSpecification
  ≡ LoopSpecification and hasTerminationCondition some TerminationCondition
```

These definitions classify positive evidence. They do not attempt to infer missing data under a closed-world assumption.

## What belongs in SHACL or rules, not OWL

OWL uses open-world semantics. Absence of a triple does not mean the value is missing. Use SHACL, SPARQL checks, or agent-side rule logic for governance questions like:

```text
Every high-impact risk must have a mitigation or acceptance decision.
Every critical task must have an acceptance criterion.
Every executable plan must have validation checks.
Every loop must have a termination or bounded retry condition.
Every production deployment unit must emit at least one observable signal.
Every invariant must specify its transformation family.
Every representation map must state preserved and discarded information.
Every generative necessity claim must state proof status.
```

## Minimal example data pattern

Keep concrete project facts as individuals outside the core ontology:

```turtle
@prefix iforge: <https://agentic.researcher/ontology/invariant-forge#> .
@prefix ex: <https://example.org/project/> .

ex:HybridRetrievalPlan_001
    a iforge:EngineeringPlan ;
    iforge:achievesObjective ex:BuildResearchAgentMemory_001 ;
    iforge:hasTaskSpecification ex:IndexCodebaseTask_001 ;
    iforge:hasAssumption ex:LocalHardwareCanHostIndexes_001 ;
    iforge:exposesRisk ex:GraphSchemaOvergrowthRisk_001 ;
    iforge:validatedBy ex:EndToEndPlanningCheck_001 .

ex:GraphSchemaOvergrowthRisk_001
    a iforge:ComplexityRisk ;
    iforge:mitigatedBy ex:KeepCoreOntologySmall_001 ;
    iforge:supportedByEvidence ex:OntologyDesignNote_001 .

ex:AgentPlanningLoop_001
    a iforge:ControlFlowSpecification ;
    iforge:hasTransition ex:RetrieveContextToDraftPlan_001 ;
    iforge:requiresInvariantCondition ex:EveryActionHasEvidence_001 .
```

## Intended use with an agent

Use Invariant Forge as the semantic control plane:

```text
1. User gives a research or engineering goal.
2. Agent creates Objective, Plan, TaskSpecification, Assumption, and Risk individuals.
3. Agent links mathematical work to RepresentationMap, TransformationFamily, Invariant, and CompressionFidelityAssessment.
4. Agent links software work to SoftwareComponent, InterfaceSpecification, ContractSpecification, and TestSpecification.
5. Agent links operations work to DeploymentUnitSpecification, ObservableSignal, AlertSpecification, and Runbook.
6. Agent runs SPARQL/SHACL/rule checks for missing validations, unmitigated risks, malformed control flow, and observability gaps.
7. Agent retrieves evidence and links it through EvidenceArtifact, RetrievalResult, Finding, and VerificationResult.
```

## Non-goals

Invariant Forge intentionally avoids:

```text
- encoding specific Python, C++, CUDA, library, or compiler versions in the core ontology;
- replacing OpenSearch, FAISS, Neo4j/Memgraph, Jena, or execution traces;
- treating logs, code, proofs, plans, services, risks, and executions as the same kind of thing;
- using OWL as a closed-world project-management validation language;
- using metamodeling that would push the ontology out of OWL-DL.
```

## Version

```text
Ontology IRI: https://agentic.researcher/ontology/invariant-forge
Version IRI:  https://agentic.researcher/ontology/invariant-forge/0.1.0
Namespace:    https://agentic.researcher/ontology/invariant-forge#
Prefix:       iforge
Status:       draft
Date:         2026-06-09
```

## Working motto

```text
Surface complexity is not final.
A good representation reveals latent structure.
A valid compression preserves invariants.
A safe plan validates its assumptions.
A clean design adds capability without unnecessary complexity.
A correct control flow has guards, invariants, exits, and recovery paths.
```
