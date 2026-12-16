# Project analysis

## Summary

This capstone models a small public transport network as an RDF knowledge graph and applies a custom forward-chaining reasoner. It demonstrates reachability, step-free accessibility, interchanges, provenance (proof traces), and the effect of changing a connection status.

The design is approachable for a knowledge representation course: facts are separated from rules, rule applications retain their premises, and the notebook pairs example queries with checks. The intended scope is a small demonstration graph rather than a production journey planner.

## What is in the repository

- `KRR_Transport_Capstone.ipynb` contains the data, rules, reasoner, labelled questions, proof traces, a closure scenario, and 15 checks. It is saved with its outputs.
- `kb.ttl` is the stated graph. The notebook's first knowledge-base cell also writes this file, so a run regenerates it.
- `kb_inferred.ttl` is a materialized output from the notebook. Re-running the notebook regenerates it.
- `report/` and `presentation/` contain the written report and presentation; `screenshots/` holds execution illustrations.
- `requirements.txt` pins RDFLib 7.6.0.

## Reasoning design

The base graph describes eight stations, three lines, eight connection resources, their open/closed status, and station facilities. Rules derive two-way direct links from open connections, reachability by chaining links, accessible stations and links, and interchanges from lines serving a station. Recursive rules R4 and R8 are applied until a round adds no new triples. The proof store keeps the first recorded justification for a derived triple.

The notebook's saved run reports 145 stated triples, 116 derived triples, 261 total triples, seven rounds (the final round adds zero), and 15/15 checks passing. These are the notebook's recorded outputs; they are not a fresh execution by this analysis.

The rule inventory has ten rule objects: R1, R2a, R2b, and R3–R9. R2 is split into start-station and end-station cases in code. The README's summary table groups these as a single conceptual rule, so it now calls out both IDs.

## Observations and limits

1. **The closure scenario is a re-derivation workflow.** The notebook changes B–C from Open to Closed in a copy of the input graph and runs the reasoner again. Conclusions change because the input changed. The rule engine itself is a positive, monotonic forward-chaining engine for a fixed input; describing the whole what-if workflow as “non-monotonic” can blur that distinction.
2. **Accessibility is simplified.** A station qualifies when a facility type is directly declared as a subclass of `StepFreeFacility`; the example's `Lift` and `Ramp` classes meet that condition. There is no general transitive subclass closure, lift status, operating-hours, platform-level, or path-quality model.
3. **Links are treated as undirected.** R1 creates both directions for every open connection. Directional services, travel times, transfers, service calendars, and costs are outside the model.
4. **Reachability is not a full itinerary planner.** The reasoner returns yes/no relations and a proof-based station sequence. It does not rank routes or account for schedules or passenger preferences.
5. **Proofs show one justification.** The engine preserves the first proof encountered for each triple. This is useful for teaching but does not enumerate every alternative proof. R4/R8 also explicitly exclude x=z, so cycle-derived self-reachability is not represented.
6. **Notebook environment matters.** The notebook uses Jupyter/Colab cell magics and installs RDFLib in its first setup cell; it is not a plain Python script. Use Jupyter or Colab as described in `DEMO.md`.

## Assessment

As a teaching artefact, the project connects RDF modelling, SPARQL rule matching, fixpoint computation, provenance, and scenario analysis in one reproducible notebook. Its strongest feature is explainability: the A→C proof connects the result back to base connection facts, while the accessibility proof combines link and facility evidence. For an extension, useful next steps would be explicit subclass closure, directed edges, route ranking, and checks for multiple independent proofs.
