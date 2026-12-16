# Intelligent Transport Route System Using Knowledge Representation and Reasoning

KRR Capstone Project · MSc Artificial Intelligence, ECE Paris

**Track:** Applied Track

**Team members**

- Siva Kalyan Karicheti
- Likesh Boyanapalli
- Saiteja Alle
- Druvtej Kumar Shaddarsanam

---

## What this project does

We store basic facts about a small public transport network (stations, lines, transport modes, connections and facilities) in an RDF knowledge graph. A rule-based reasoner then derives new facts from them. For example, it works out that Station A can reach Station C even though the knowledge base never says so directly. It also checks whether a journey is step-free (accessible), and it prints a **proof trace** for every conclusion, so you can see exactly which rules and stored facts it came from.

The test network has 8 stations (A–H) on 3 lines:

| Line | Mode | Stations | Note |
|---|---|---|---|
| Metro Line 1 | Metro | A – B – C – D | |
| Bus Line 2 | Bus | C – E – F, D – F | D – F is closed for works |
| Tram Line 3 | Tram | B – G – H | |

Stations A, B, C, E and H have a lift, and D has a ramp. G only has an escalator and F has no facilities, so those two are not step-free.

---

## Installation

The only dependency is RDFLib:

```bash
pip install rdflib
```

Or use the pinned version we tested with:

```bash
pip install -r requirements.txt
```

---

## How to run the notebook

For a guided live walkthrough, see [`DEMO.md`](DEMO.md). For a concise technical review, see [`ANALYSIS.md`](ANALYSIS.md).

**Option A: Google Colab (recommended)**

1. Open [colab.research.google.com](https://colab.research.google.com) and choose **File → Upload notebook**.
2. Upload `KRR_Transport_Capstone.ipynb`.
3. Choose **Runtime → Run all**.

You don't need to upload `kb.ttl` separately. The notebook's Section 2 writes it with `%%writefile kb.ttl`. The first cell installs RDFLib with `!pip install -q rdflib`.

**Option B: Locally with Jupyter**

```bash
git clone https://github.com/sivakalyankaricheti/KRR.git
cd KRR
pip install rdflib notebook
jupyter notebook KRR_Transport_Capstone.ipynb
```

Then choose **Kernel → Restart & Run All**. The whole notebook runs in a few seconds.

---

## Expected output

### Stated and inferred triple counts

| | Triples |
|---|---|
| Stated in `kb.ttl` (base facts + schema) | **145** |
| Derived by the rules | **116** |
| Total in the inferred graph (`kb_inferred.ttl`) | **261** |

The reasoner reaches its fixpoint after **7 rounds** (30, 24, 24, 24, 12, 2, then 0 new facts).

### Proof trace 1: why can Station A reach Station C?

```
canReach(StationA, StationC)   [R4: Reachability is transitive (chain of links)]
├── canReach(StationA, StationB)   [R3: A direct link means you can reach the next station]
│   └── directLink(StationA, StationB)   [R1: Open connection gives a two-way direct link]
│       ├── Connection(conn_AB)   [FACT]
│       ├── fromStation(conn_AB, StationA)   [FACT]
│       ├── toStation(conn_AB, StationB)   [FACT]
│       └── hasStatus(conn_AB, Open)   [FACT]
└── directLink(StationB, StationC)   [R1: Open connection gives a two-way direct link]
    ├── Connection(conn_BC)   [FACT]
    ├── fromStation(conn_BC, StationB)   [FACT]
    ├── toStation(conn_BC, StationC)   [FACT]
    └── hasStatus(conn_BC, Open)   [FACT]

Route: StationA -> StationB -> StationC
```

### Proof trace 2: why is there a step-free journey from A to E?

The full tree is in the notebook (Section 8) and in `screenshots/fig15_proof2.png`. It combines rules R8 → R7 → R6 → R5 → R1, and every leaf is a `[FACT]`. The route it prints is:

```
Step-free route: StationA -> StationB -> StationC -> StationE
```

### Query results

| Query | Question | Result |
|---|---|---|
| Q1 | Can a passenger travel from A to C? | `True` |
| Q2 | Which stations can be reached from A? | `StationB, StationC, StationD, StationE, StationF, StationG, StationH` |
| Q3 | Is there a step-free journey from A? | A→C `True`, A→E `True`, A→H `False` (G has escalator only), A→F `False` |

The notebook also runs Q4 (lines/modes per station; interchanges are B and C), Q5 (accessible stations: A, B, C, D, E, H) and Q6 (closing B–C cuts A off from C, D, E and F).

### Tests

```
15/15 tests passed
```

---

## Files

| File / folder | Description |
|---|---|
| `KRR_Transport_Capstone.ipynb` | Main notebook: knowledge base, rules, reasoner, queries, proof traces, what-if scenario and tests. Saved with all outputs. |
| `kb.ttl` | RDF knowledge base in Turtle. Base facts and schema only, nothing derived. |
| `kb_inferred.ttl` | The graph after reasoning (base + 116 derived facts), exported by the last notebook cell. |
| `requirements.txt` | Python dependency (`rdflib==7.6.0`). |
| `report/KRR_Capstone_Report.pdf` | Project report with the step-by-step process and execution screenshots. |
| `report/KRR_Capstone_Report.docx` | Same report as an editable Word file. |
| `presentation/KRR_Capstone_Presentation.pptx` | Final presentation (12 slides) with the presenter shown on each slide and full speaker notes. |
| `screenshots/` | 19 execution screenshots (code and output for every step), numbered as in the report. |

### Rules at a glance

| ID | Rule |
|---|---|
| R1 | Open connection between x and y → `directLink(x,y)` and `directLink(y,x)` |
| R2a / R2b | Open connection's start / end station → `servedBy(station, line)` |
| R3 | `directLink(x,y)` → `canReach(x,y)` |
| R4 | `canReach(x,y)` ∧ `directLink(y,z)` ∧ x≠z → `canReach(x,z)` (recursive) |
| R5 | Station has a facility whose type is a subclass of `StepFreeFacility` → `AccessibleStation` |
| R6 | Direct link between two accessible stations → `accessibleLink` |
| R7 | `accessibleLink(x,y)` → `canReachAccessibly(x,y)` |
| R8 | `canReachAccessibly(x,y)` ∧ `accessibleLink(y,z)` ∧ x≠z → `canReachAccessibly(x,z)` (recursive) |
| R9 | Station served by two different lines → `InterchangeStation` |

The notebook implements **10 rule objects**: R1, R2a, R2b, and R3–R9. The table groups R2a and R2b as the two directions of one conceptual rule.

---

## Tested versions

| Component | Version |
|---|---|
| Python | 3.13.18 |
| RDFLib | 7.6.0 |
| Environment | Jupyter kernel (ipykernel), notebook designed for Google Colab |

The notebook only uses RDFLib and the Python standard library, so it should also run on Colab's default Python 3 runtime.

---

## AI Usage Log

We used Claude (Anthropic) as an AI assistant during this project. The table lists what it was used for.

| # | Task | What the AI did | How the output was checked |
|---|---|---|---|
| 1 | Knowledge base design | Proposed the 8-station network, the schema (6 concept types, 6 relation types, facility subclass hierarchy) and wrote `kb.ttl` | Parsed with RDFLib; concept and relation counts checked in notebook Section 3 |
| 2 | Rules and reasoner | Wrote the 9 rules as SPARQL patterns and the forward-chaining engine with provenance (`proof_store`) | Tests T13 (every proof's premises exist) and T15 (true fixpoint) |
| 3 | Queries and proof traces | Wrote the Q1–Q6 queries, `explain()` and `route_from_proof()` | Outputs compared against the network by hand (e.g. A→H must not be step-free because of G) |
| 4 | Testing | Wrote the 15 tests, including negative tests | All 15 pass |
| 5 | Debugging | Two issues were caught while running the notebook: (a) the Facility count showed 0 because facilities are typed by subclass, fixed by following `rdfs:subClassOf`; (b) test T9 failed because the closed D–F segment made D an interchange, fixed by requiring `hasStatus Open` in R2 | Re-ran the notebook; 15/15 pass |
| 6 | Report and screenshots | Drafted the report text, rendered the execution screenshots from the executed notebook, and drew the architecture diagram | Every figure comes from the same executed notebook that is in this repo |
| 7 | README | Drafted this README | Commands and counts match the executed notebook |

**Team verification:** before submitting, each member should re-run the notebook, read through the rules, proofs and report, and add here any changes they made by hand, so the log stays accurate.
