# TCRGD-BC — Total-Core Recursive Graph Decomposition with Branch-Level Convergence

**Document ID:** THH-TCRGD-BC-001  
**Version:** 1.0.0  
**Date:** 2026-12-04  
**Status:** Technical architecture proposal — research-grounded, not a published standard  
**Language:** Vietnamese with English technical terminology

---

## 0. Executive definition

**TCRGD-BC** is a proposed graph-based method for discovering, representing, recursively decomposing, verifying, and reconstructing the internal structure of a target entity.

Its governing principle is:

> Every identified node is treated as an analyzable whole. Its internal components, functions, mechanisms, processes, interfaces, resources, constraints, and dependencies are investigated. Every eligible internal component can itself become a node for further decomposition. Cross-branch relationships are preserved. Each branch terminates only when its objective-specific decomposition and verification conditions are satisfied.

This is not merely a deep tree traversal. It is a **recursive, evidence-aware, typed graph decomposition process** with branch-level stopping criteria.

### Terminology

| Term | Meaning |
|---|---|
| **TCRGD-BC** | Proposed overall method |
| **Total-Core Expansion** | Investigate the internal structure of each node, not just its visible child labels |
| **Recursive Decomposition** | Reapply decomposition to eligible components |
| **Graph-Preserving** | Preserve cross-links, dependencies, shared entities, and cycles |
| **Branch-Level Convergence** | Evaluate stopping conditions independently for each branch |
| **Verified Core Graph** | Output graph with explicit provenance, verification state, and unresolved items |

The name TCRGD-BC is a project-defined label, not an established academic standard.

---

## 1. Research basis and scope

The design combines established methods that solve different parts of the problem. No single cited method provides the entire TCRGD-BC architecture.

### 1.1 Systems engineering — logical decomposition

NASA's Systems Engineering Handbook describes logical decomposition as deriving lower-level functional requirements and logical models from higher-level requirements. It emphasizes relationships among requirements and recursive, iterative system architecture development.

Use it for:
- decomposing parent requirements into lower-level requirements;
- defining system functions, behavior, data flow, states, and interfaces;
- validating derived requirements;
- maintaining consistency and traceability.

**Important boundary:** NASA logical decomposition is requirements- and engineering-oriented. It does not, by itself, guarantee exhaustive discovery of every real-world internal fact.

### 1.2 Modular decomposition in graph theory

Habib and Paul's 2010 survey describes modular decomposition as a graph-theoretic technique. A module is a vertex subset whose members share the same neighborhood outside the subset; the module family can be represented by a modular decomposition tree.

Use it for:
- identifying graph modules with a formal definition;
- deriving a modular decomposition tree;
- preprocessing certain combinatorial graph problems.

**Important boundary:** Modular decomposition is not a generic synonym for recursively opening every node. It applies when the graph and module definition meet its mathematical assumptions. Do not apply it indiscriminately to arbitrary organizational or knowledge graphs.

### 1.3 Design Structure Matrix (DSM)

A DSM is a square matrix representing relationships among system elements. It is useful for analyzing dependencies, clustering, sequencing, and feedback/iteration structures.

Use it for:
- component-to-component dependency analysis;
- detecting tightly coupled groups;
- identifying sequencing and iteration loops;
- presenting a compact matrix view of a system.

**Important boundary:** A DSM is one representation of selected relationships. It does not replace the full attributed graph, evidence store, or semantic model.

### 1.4 Strongly Connected Components (SCC)

Tarjan's depth-first-search algorithm finds strongly connected components in a directed graph in linear time, \(O(V+E)\), where \(V\) is the number of vertices and \(E\) the number of edges.

Use SCC for:
- detecting mutually reachable groups;
- isolating dependency cycles;
- condensing strongly connected regions into a DAG for subsequent ordering.

**Important boundary:** A cycle is not necessarily an error. It can represent feedback, mutual dependence, or a real operational loop.

### 1.5 Provenance — W3C PROV

W3C PROV models provenance using:
- **Entity:** something whose provenance is described;
- **Activity:** an action that uses or generates entities;
- **Agent:** something responsible for an activity or entity;
- relations such as `used`, `wasGeneratedBy`, `wasDerivedFrom`, and `wasAttributedTo`.

Use it for:
- recording where each claim or node came from;
- tracking which activity produced a derived result;
- recording responsible sources, systems, or agents;
- reconstructing the derivation history.

**Important boundary:** Provenance records origin and derivation; it does not automatically prove that a source is true or reliable. Reliability assessment is a separate verification process.

### 1.6 Graph implementation references

NetworkX documents strongly connected components and topological sorting. Topological sorting is defined for a directed acyclic graph; it is not valid as a global ordering operation on a graph that still contains directed cycles. Neo4j Graph Data Science provides graph algorithm workflows including projection, algorithm execution, and writing results.

---

## 2. System requirements

### 2.1 Functional requirements

| ID | Requirement |
|---|---|
| FR-001 | Accept a target entity and explicit research scope |
| FR-002 | Identify candidate nodes and typed relationships |
| FR-003 | Record each node's internal components and attributes |
| FR-004 | Recursively decompose eligible internal components |
| FR-005 | Preserve cross-branch relationships |
| FR-006 | Detect duplicate or equivalent entity candidates |
| FR-007 | Detect cycles and strongly connected components |
| FR-008 | Attach evidence and provenance to claims and relationships |
| FR-009 | Record unknown, unverified, conflicting, and absent states distinctly |
| FR-010 | Evaluate convergence independently for each branch |
| FR-011 | Reopen a converged branch when relevant new evidence arrives |
| FR-012 | Support versioned graph snapshots and reproducible runs |
| FR-013 | Export graph, matrix, evidence, and audit views |
| FR-014 | Record resource limits and explain blocked branches |

### 2.2 Non-functional requirements

- **Traceability:** every material claim should link to evidence or be explicitly marked as inference.
- **Reproducibility:** store input versions, algorithm versions, configuration, and timestamps.
- **Scalability:** support sparse graph storage and incremental updates.
- **Correctness:** preserve edge direction and relationship type.
- **Auditability:** retain change history and conflict decisions.
- **Interoperability:** support JSON plus graph exchange formats such as GraphML where appropriate.
- **Safety:** enforce access control and avoid collecting data outside the authorized scope.

---

## 3. Conceptual architecture

### Layer 00 — Target and scope
Define the target, objective, boundary, time range, geographic or organizational scope, permitted sources, exclusions, and expected resolution.

### Layer 01 — Structural discovery
Identify candidate entities, functions, components, processes, and relationships from authorized sources.

### Layer 02 — Entity and node identification
Assign stable identifiers; distinguish entity identity from labels, aliases, and versions.

### Layer 03 — Internal core extraction
For each node, inspect all relevant internal dimensions:
- components and subcomponents;
- functions and responsibilities;
- mechanisms and operational processes;
- inputs and outputs;
- interfaces;
- resources and constraints;
- ownership/control, when relevant and supported;
- dependencies and external relationships.

### Layer 04 — Recursive decomposition
Promote each eligible internal component into a child node and repeat the extraction process.

### Layer 05 — Classification and ontology
Normalize node types and edge types using a controlled vocabulary.

### Layer 06 — Relationship extraction
Record typed, directed or undirected, qualified relationships with evidence.

### Layer 07 — Graph construction
Construct the global graph and local internal subgraphs.

### Layer 08 — Matrix computation
Generate adjacency, dependency, incidence, reachability, and DSM views as needed.

### Layer 09 — Dependency and cycle analysis
Run SCC detection; create a condensation DAG where useful; topologically order only acyclic dependency structures.

### Layer 10 — Module and cluster analysis
Use modular decomposition only when its formal assumptions apply. Use other clustering or partitioning methods only when the objective and quality metric are defined.

### Layer 11 — Evidence and provenance
Store sources, extraction activities, agents, derivations, timestamps, and verification decisions.

### Layer 12 — Completeness and conflict verification
Check coverage against the declared scope and ontology; resolve or preserve conflicting claims.

### Layer 13 — Branch-level convergence
Determine whether each branch needs more expansion, more evidence, verification, conflict resolution, or can be closed for the current objective.

### Layer 14 — Reconstruction and outputs
Generate a navigable graph, tree projection, matrix views, evidence register, unresolved-items register, and versioned report.

**Execution is iterative, not strictly linear.** New evidence can return the process to discovery, identity resolution, graph construction, or verification.

---

## 4. Data model

### 4.1 Node model

```json
{
  "node_id": "NODE-0001",
  "canonical_name": "Target entity",
  "aliases": [],
  "node_type": "system",
  "description": null,
  "parent_relations": [],
  "scope_status": "in_scope",
  "internal_core": {
    "components": [],
    "functions": [],
    "mechanisms": [],
    "processes": [],
    "inputs": [],
    "outputs": [],
    "interfaces": [],
    "resources": [],
    "constraints": []
  },
  "decomposition": {
    "depth": 0,
    "status": "pending",
    "child_node_ids": [],
    "decomposition_method": null
  },
  "verification": {
    "structural": "unverified",
    "functional": "unverified",
    "evidence": "unverified",
    "conflict": "not_assessed"
  },
  "convergence": {
    "status": "not_evaluated",
    "criteria": [],
    "unresolved_item_ids": []
  },
  "provenance_ids": [],
  "created_at": null,
  "updated_at": null,
  "version": 1
}
```

### 4.2 Relationship model

```json
{
  "edge_id": "EDGE-0001",
  "source_node_id": "NODE-0001",
  "target_node_id": "NODE-0002",
  "relation_type": "contains",
  "direction": "directed",
  "valid_time": {
    "from": null,
    "to": null
  },
  "confidence": null,
  "evidence_ids": [],
  "provenance_ids": [],
  "status": "unverified"
}
```

Use a controlled relation vocabulary, for example:
- `contains`
- `part_of`
- `performs`
- `implements`
- `depends_on`
- `interfaces_with`
- `communicates_with`
- `controls`
- `owned_by`
- `derived_from`
- `located_in`
- `replaces`
- `contradicts`

Do not assume all relations are transitive. For example, `communicates_with` and `owned_by` should not be transitively inferred without a domain rule.

### 4.3 Evidence model

```json
{
  "evidence_id": "EV-0001",
  "source_uri": "https://example.org/source",
  "source_title": "Source title",
  "publisher": "Publisher",
  "published_at": null,
  "retrieved_at": null,
  "source_type": "official_document",
  "supports_claim_ids": [],
  "extraction_method": "manual_or_automated",
  "verification_status": "pending",
  "limitations": []
}
```

### 4.4 Status semantics

Do not collapse these states:

| State | Meaning |
|---|---|
| `unknown` | Not currently known |
| `not_found` | Not found in the sources searched |
| `verified_absent` | Evidence supports absence within a defined scope |
| `not_applicable` | The field does not apply |
| `unverified` | A claim exists but has not been checked |
| `conflicting` | Sources or claims disagree |
| `verified` | Passed the declared verification procedure |

---

## 5. Graph and matrix mathematics

Let the global graph be:

\[
G=(V,E)
\]

where:
- \(V\) is the set of uniquely identified nodes;
- \(E\) is the set of typed relationships.

A node can have a local internal graph \(G_v\). The local graph captures the node's internal components and their relationships. The global graph also preserves relationships across local graphs.

### 5.1 Adjacency matrix

For a simple directed graph:

\[
A_{ij} =
\begin{cases}
1 & \text{if edge } i\rightarrow j \text{ exists}\\
0 & \text{otherwise}
\end{cases}
\]

For weighted edges, \(A_{ij}\) may contain a weight. For multi-relational graphs, use one matrix per relation type or a tensor:

\[
A^{(r)}_{ij}
\]

where \(r\) denotes the relation type.

### 5.2 Dependency matrix / DSM

\[
D_{ij} =
\begin{cases}
1 & \text{if element } i \text{ depends on } j\\
0 & \text{otherwise}
\end{cases}
\]

Document the row/column convention. Some DSM implementations use the opposite direction. Never infer direction from a matrix position without recording the convention.

DSM can support:
- sequencing;
- clustering;
- identifying feedback loops;
- locating tightly coupled components.

### 5.3 Incidence matrix

For graph \(G=(V,E)\), an incidence matrix records which vertices participate in each edge. For directed graphs, use a documented sign convention, such as \(-1\) at the source and \(+1\) at the target.

### 5.4 Reachability

For Boolean adjacency matrix \(A\), reachability can be derived through Boolean matrix operations or graph traversal. Do not use ordinary arithmetic matrix powers as a substitute without accounting for path counts, overflow, and graph semantics.

### 5.5 Internal structure matrix

For components \(c_1,\ldots,c_k\) within node \(v\):

\[
M^{(v)}_{ij} = \operatorname{relation}(c_i,c_j)
\]

This is a local view, not a replacement for the global graph.

### 5.6 Evidence coverage matrix

Let \(Q_i\) be a required claim or component and \(S_j\) an evidence item:

\[
E_{ij}=1
\]

when evidence \(S_j\) supports claim \(Q_i\), otherwise \(0\). In real implementations, store support type, scope, date, and verification status rather than relying only on a binary value.

### 5.7 Coverage

A simple coverage ratio is:

\[
C=\frac{\text{verified in-scope required items}}
{\text{all defined in-scope required items}}
\]

This is meaningful only when the denominator is defined. If the complete universe of required items is unknown, do not claim 100% completeness. Report coverage against the declared checklist or scope, plus unresolved discovery risk.

---

## 6. Algorithm catalogue

| Algorithm | Purpose | Typical complexity / qualification |
|---|---|---|
| BFS | Layer-wise graph traversal | \(O(V+E)\) |
| DFS | Depth-first traversal | \(O(V+E)\) |
| Priority queue | Schedule candidate branches | \(O(\log n)\) per push/pop |
| Hash-based deduplication | Candidate identity matching | Expected \(O(n)\) for simple key-based deduplication; semantic resolution is harder |
| Tarjan SCC | Find strongly connected components | \(O(V+E)\) |
| Kosaraju SCC | Alternative SCC algorithm | \(O(V+E)\) |
| Topological sort | Order a DAG | \(O(V+E)\); only valid for DAGs |
| Modular decomposition | Find formal graph modules | Depends on graph class and implementation; specialized algorithm |
| Graph partitioning | Split graph under an objective | Depends on algorithm and optimization criterion |
| Fixed-point iteration | Repeatedly update state until stable | Requires explicit operator and convergence conditions |
| Change detection | Identify graph differences | Depends on graph representation and update scope |
| Incremental recomputation | Recompute affected region | Depends on dependency structure and change propagation |
| Set cover | Select evidence items covering requirements | General optimization problem; exact solution can be expensive |
| Centrality | Measure structural prominence | Not a completeness measure |
| A* / best-first search | Prioritize exploration | Requires a meaningful cost/heuristic model |

### Important distinctions

1. **BFS/DFS are traversal algorithms**, not completeness guarantees.
2. **Priority scheduling changes order**, not the set of required branches.
3. **SCC identifies cycles**, it does not resolve their domain meaning.
4. **Topological sort requires a DAG**.
5. **Modular decomposition is mathematically specific**, not a generic branch-expansion operation.
6. **Centrality is not evidence of importance or completeness** unless the domain defines that interpretation.
7. **Fixed-point stability is not proof of factual completeness**.

---

## 7. Recursive engine design

### 7.1 Processing stages per node

1. Load node and its scope.
2. Resolve identity and aliases.
3. Extract known internal structure.
4. Create candidate components and relationships.
5. Attach evidence and provenance.
6. Validate and classify claims.
7. Determine which components require further decomposition.
8. Schedule eligible components.
9. Update global and local graph views.
10. Evaluate branch status.
11. Reopen affected branches when relevant new evidence arrives.

### 7.2 Pseudocode

```python
def run_decomposition(root, extractor, verifier, graph, policy):
    queue = PriorityQueue()
    queue.push(root, priority=policy.initial_priority(root))

    while not queue.empty():
        node = queue.pop()

        # Identity is not the same as traversal state.
        node = graph.resolve_identity(node)

        result = extractor.inspect_internal_core(
            node=node,
            scope=policy.scope_for(node)
        )

        graph.upsert_node(node)
        graph.upsert_components(result.components)
        graph.upsert_relationships(result.relationships)

        verifier.attach_evidence(
            claims=result.claims,
            evidence=result.evidence
        )

        verification = verifier.evaluate(result)

        for component in result.components:
            decision = policy.decomposition_decision(
                node=node,
                component=component,
                verification=verification
            )

            if decision.should_expand:
                child = graph.promote_component_to_node(component)
                queue.push(
                    child,
                    priority=decision.priority
                )

        graph.record_node_state(
            node=node,
            verification=verification
        )

    graph.detect_duplicate_candidates()
    graph.compute_sccs()
    graph.build_condensation_graph()
    graph.validate_relationships()
    graph.validate_provenance()

    return verifier.evaluate_branch_convergence(graph)
```

This is architectural pseudocode, not production-ready code. The extractor, identity resolver, policy, graph store, and verifier require domain-specific implementations.

### 7.3 Avoiding a common implementation error

Do not use a single `visited` set as the only mechanism for deciding whether a node needs work. A node may already have been processed but later receive:
- a new relationship;
- new evidence;
- a changed scope;
- a new version;
- a conflict requiring re-verification.

Use separate concepts:
- identity registry;
- processing state;
- graph version;
- evidence version;
- dirty/recompute state.

---

## 8. Branch-level convergence

Convergence must be defined relative to the research objective and the declared scope.

### 8.1 Suggested branch state vector

\[
X_i =
\begin{bmatrix}
S_i\\
F_i\\
M_i\\
D_i\\
E_i\\
V_i\\
U_i
\end{bmatrix}
\]

where:
- \(S_i\): structural coverage;
- \(F_i\): functional coverage;
- \(M_i\): mechanism coverage;
- \(D_i\): dependency coverage;
- \(E_i\): evidence coverage;
- \(V_i\): verification consistency;
- \(U_i\): unresolved uncertainty.

Do not combine these into one score unless the weights, thresholds, and consequences are explicitly justified.

### 8.2 Branch statuses

| Status | Meaning |
|---|---|
| `EXPAND` | More internal decomposition is required |
| `INVESTIGATE` | Information is missing |
| `VERIFY` | Evidence or claims require checking |
| `CONFLICT` | Material claims disagree |
| `CONVERGED` | Objective-specific stopping criteria are met |
| `BLOCKED` | Cannot proceed with current access or resources |
| `REOPENED` | New evidence invalidated a previous closure |

### 8.3 Fixed-point interpretation

A state update can be written:

\[
G_{t+1}=F(G_t, I_t, P)
\]

where:
- \(G_t\) is the graph state at iteration \(t\);
- \(I_t\) is newly available input/evidence;
- \(P\) is the decomposition policy.

A stable graph state \(G_{t+1}=G_t\) only means the update produced no change under the current inputs and policy. It does **not** prove that the real-world target has been fully discovered.

For formal fixed-point guarantees, define the state space, ordering, update operator, and assumptions. For example, monotone iteration over a finite lattice can stabilize; other settings need different convergence arguments. Do not claim a mathematical convergence guarantee without proving the applicable assumptions.

### 8.4 Stop conditions

A branch can be marked `CONVERGED` for a specified objective when:
- its in-scope decomposition obligations are satisfied;
- required component categories have been checked;
- material relationships and dependencies have been investigated;
- claims have evidence or are explicitly marked as inference/unknown;
- no unresolved conflict blocks the objective;
- further decomposition is not expected to materially improve the declared result;
- resource and scope limits are recorded.

A branch can be converged for one objective and not for another. For example, an organizational overview may be complete while low-level technical implementation remains outside scope.

---

## 9. Identity, uncertainty, time, and conflict management

### 9.1 Entity resolution

Use a staged identity process:
1. exact stable identifier match;
2. authoritative identifier match;
3. normalized name and alias comparison;
4. contextual attributes and relationship comparison;
5. human review for ambiguous candidates.

Do not merge two entities solely because their names are similar.

### 9.2 Uncertainty

Represent separately:
- confidence in entity identity;
- confidence in a claim;
- source reliability;
- evidence freshness;
- scope coverage;
- unresolved ambiguity.

A numeric confidence value must have a defined interpretation and calibration method. Avoid invented precision.

### 9.3 Temporal validity

Real systems change. Store:
- source publication date;
- retrieval date;
- claim valid-from and valid-to where known;
- graph snapshot time;
- superseded status.

Do not combine historical and current structures without temporal labels.

### 9.4 Conflicting evidence

For each conflict:
- preserve both claims;
- identify the source and date of each;
- determine whether they refer to different periods, definitions, or scopes;
- record resolution rationale;
- leave unresolved if evidence is insufficient.

Do not silently overwrite a conflicting claim.

---

## 10. Storage and implementation stack

### Recommended staged stack

| Layer | Initial choice | Scale-up option |
|---|---|---|
| Core engine | Python | Distributed workers if justified |
| Graph algorithms | NetworkX | igraph / specialized backends |
| Matrix operations | NumPy / SciPy | Sparse matrix libraries |
| Schema validation | Pydantic / JSON Schema | Schema registry |
| Relational and evidence store | PostgreSQL | Partitioning / managed service |
| Graph database | Optional initially | Neo4j when graph query needs justify it |
| API | FastAPI | Service decomposition when needed |
| Queue | In-process priority queue | Redis/Celery or durable queue |
| Testing | pytest | Property-based and integration suites |
| Visualization | Cytoscape.js | Specialized graph visualization |
| Provenance | W3C PROV-compatible model | PROV serialization and lineage tooling |

Do not add a graph database, distributed queue, or machine-learning component before a measured requirement justifies it.

### Suggested repository structure

```text
tcrgd-bc/
├── README.md
├── pyproject.toml
├── docs/
│   ├── architecture.md
│   ├── ontology.md
│   ├── convergence-policy.md
│   └── research-references.md
├── src/
│   └── tcrgd/
│       ├── core/
│       │   ├── engine.py
│       │   ├── scheduler.py
│       │   └── policy.py
│       ├── model/
│       │   ├── node.py
│       │   ├── edge.py
│       │   ├── evidence.py
│       │   └── provenance.py
│       ├── extraction/
│       ├── identity/
│       ├── graph/
│       │   ├── traversal.py
│       │   ├── scc.py
│       │   ├── dsm.py
│       │   └── modular.py
│       ├── verification/
│       │   ├── evidence.py
│       │   ├── completeness.py
│       │   └── convergence.py
│       ├── storage/
│       └── export/
├── tests/
│   ├── unit/
│   ├── integration/
│   ├── property/
│   └── fixtures/
└── examples/
```

---

## 11. Testing and validation plan

### Required test cases

| Test | Input condition | Expected result |
|---|---|---|
| Nested core | A node has multiple internal levels | All eligible levels are scheduled |
| Unequal depth | Different branches require different depths | Branches close independently |
| Cross-branch edge | Two branches share a dependency | Edge is preserved |
| Cycle | Directed cycle exists | SCC is detected |
| DAG ordering | Acyclic dependency graph | Topological ordering succeeds |
| Cyclic ordering | Graph contains a cycle | Topological sort is rejected or run on condensation DAG |
| Duplicate candidate | Two labels may refer to same entity | Candidate is flagged, not blindly merged |
| Unknown preservation | Source does not mention a component | State remains unknown/not_found, not absent |
| Conflicting evidence | Two sources disagree | Conflict is retained and surfaced |
| Provenance | A claim is derived from a source | Source and derivation are traceable |
| Incremental update | New evidence changes a node | Affected branches are reopened |
| Reproducibility | Same inputs and configuration | Same deterministic outputs where algorithm permits |
| Scope boundary | A component is explicitly out of scope | Exclusion is recorded |
| Resource limit | Budget is exhausted | Branch is BLOCKED, not CONVERGED |

### Property-based invariants

- Every edge endpoint must reference an existing node.
- Every child relationship must have a declared relation type.
- No node identity is duplicated in the canonical identity registry.
- No material claim lacks a provenance state.
- Graph updates must not silently delete unrelated edges.
- A converged branch must have no unresolved mandatory criterion.
- Reopening a branch must preserve its previous version and closure history.
- Topological sorting must only be applied to a DAG.

---

## 12. Resource management and failure modes

A complete decomposition can grow exponentially with branching factor and depth. If each node generates an average of \(b\) children for depth \(d\), a full tree can contain approximately:

\[
N = 1+b+b^2+\cdots+b^d
\]

For \(b\neq 1\):

\[
N=\frac{b^{d+1}-1}{b-1}
\]

This is why "maximum branching" must not mean unbounded expansion.

Record:
- maximum wall-clock budget;
- maximum API/source requests;
- maximum memory;
- maximum node and edge count;
- maximum retries;
- per-source rate limits;
- branch priority and blocking reason.

Resource limits are operational constraints, not proof of convergence. A branch stopped due to budget must be `BLOCKED` or `PARTIAL`, not `CONVERGED`.

---

## 13. Implementation roadmap

### Phase 1 — Minimal verified graph
- Define scope and ontology.
- Implement node, edge, evidence, and provenance models.
- Build graph storage and JSON export.
- Implement BFS/DFS and cross-link preservation.
- Add unit tests.

**Exit condition:** graph invariants pass and every node/edge can be traced to its source or explicit inference.

### Phase 2 — Recursive internal extraction
- Implement node-level core inspection.
- Add recursive scheduler.
- Add identity resolution and duplicate candidate handling.
- Add branch states.

**Exit condition:** nested structures and unequal branch depths are processed correctly.

### Phase 3 — Structural analysis
- Add DSM generation.
- Add SCC detection and condensation graph.
- Add DAG validation and topological sorting.
- Add applicable modular decomposition.

**Exit condition:** cycles and dependencies are represented without loss.

### Phase 4 — Evidence and convergence
- Add evidence verification workflow.
- Add conflict and uncertainty handling.
- Add branch-specific convergence policy.
- Add reopening on new evidence.

**Exit condition:** the system can explain why each branch is converged, blocked, unresolved, or reopened.

### Phase 5 — Production hardening
- Add versioning and incremental recomputation.
- Add access control, observability, and audit logs.
- Add resource budgets and failure recovery.
- Add graph visualization and report export.

**Exit condition:** reproducible, auditable runs under defined workloads.

---

## 14. Completeness audit

### Already represented in this architecture
- recursive decomposition;
- internal node inspection;
- typed graph relationships;
- adjacency and dependency matrices;
- DSM;
- SCC and cycle handling;
- modular decomposition where applicable;
- evidence and provenance;
- branch-specific convergence;
- graph reconstruction;
- testing and implementation roadmap.

### Critical additions beyond the earlier concept
1. **Scope and ontology:** define what counts as a component and what is in/out of scope.
2. **Entity resolution:** prevent duplicate or false-merged nodes.
3. **Uncertainty semantics:** distinguish unknown, not found, absent, and not applicable.
4. **Temporal versioning:** preserve historical versus current structure.
5. **Conflict resolution:** do not overwrite disagreement.
6. **Incremental recomputation:** reopen only affected branches when possible.
7. **Resource governance:** avoid uncontrolled expansion.
8. **Formal convergence assumptions:** stability is not the same as factual completeness.
9. **Auditability and reproducibility:** preserve algorithm and evidence versions.
10. **Security and access control:** restrict data collection and access to authorized sources.

### Final technical judgment

The design is sufficiently specified to begin a controlled prototype, but it is **not yet a validated production system**. The main unresolved engineering problem is reliable internal-core extraction: algorithms can traverse and analyze the graph after it exists, but they cannot guarantee that the extraction process discovered every real-world component.

Therefore the prototype must measure two separate things:
- **Graph-processing correctness:** whether the engine correctly processes the structure it was given.
- **Discovery quality:** whether the extraction process found the relevant structure in the first place.

Do not report one as proof of the other.

---

## 15. Research references

1. **NASA — Systems Engineering Handbook**, section 4.3, Logical Decomposition.  
   https://science.nasa.gov/wp-content/uploads/2023/04/nasa_systems_engineering_handbook_0.pdf  
   Supports logical decomposition, derived requirements, system architecture, and recursive/iterative development.

2. **NASA — NPR 7123.1, Systems Engineering Procedural Requirements**, Appendix C, Logical Decomposition Process.  
   https://nodis3.gsfc.nasa.gov/displayAll.cfm?Internal_ID=N_PR_7123_0001_&page_name=all  
   Supports inputs, outputs, validation, conflict resolution, and bidirectional traceability.

3. **Habib, M. & Paul, C. (2010). A survey of the algorithmic aspects of modular decomposition. Computer Science Review, 4(1), 41–59.**  
   https://doi.org/10.1016/j.cosrev.2010.01.001  
   Supports formal graph modular decomposition and algorithmic background.

4. **Eppinger, S. D. & Browning, T. R. — Design Structure Matrix: Methods and Applications. MIT Press.**  
   https://mitpress.mit.edu/9780262528887/design-structure-matrix-methods-and-applications/  
   Supports DSM as a system interaction and dependency modeling method.

5. **DSM Web — Introduction to DSM.**  
   https://dsmweb.org/introduction-to-dsm/  
   Supports square-matrix representation, clustering, and sequencing.

6. **Tarjan, R. (1972). Depth-First Search and Linear Graph Algorithms. SIAM Journal on Computing, 1(2), 146–160.**  
   https://doi.org/10.1137/0201010  
   Supports linear-time SCC and related graph algorithms.

7. **W3C — PROV-DM: The PROV Data Model.**  
   https://www.w3.org/TR/prov-dm/  
   Supports entities, activities, agents, derivation, usage, and attribution.

8. **NetworkX — Strongly Connected Components.**  
   https://networkx.org/documentation/stable/reference/algorithms/generated/networkx.algorithms.components.strongly_connected_components.html  
   Implementation reference for SCC computation.

9. **NetworkX — Topological Sort.**  
   https://networkx.org/documentation/stable/reference/algorithms/generated/networkx.algorithms.dag.topological_sort.html  
   Documents DAG-only preconditions and failure on cyclic directed graphs.

10. **Neo4j — Graph Data Science Getting Started.**  
    https://neo4j.com/docs/getting-started/gds/  
    Supports graph projection, algorithm execution, and result write-back workflows.

---

## 16. Final specification

**Method:** TCRGD-BC  
**System objective:** Total Core Structure Intelligence  
**Primary representation:** Typed, attributed, evidence-aware graph  
**Local representation:** Per-node internal subgraph  
**Matrix layer:** Adjacency + DSM/dependency + incidence + evidence coverage  
**Traversal:** BFS/DFS plus priority scheduling  
**Cycle analysis:** Tarjan/Kosaraju SCC  
**Ordering:** Topological sort only after DAG validation or condensation  
**Decomposition:** Recursive core extraction; modular decomposition only where formally applicable  
**Verification:** Evidence, traceability, identity, uncertainty, and conflict checks  
**Stopping:** Objective-specific branch-level convergence  
**Output:** Versioned, reconstructable, provenance-linked graph and audit report

**Core principle:** Expand every in-scope node's internal structure; preserve all meaningful relationships; verify every material claim; stop each branch only against explicit criteria; and keep unknowns visible.
