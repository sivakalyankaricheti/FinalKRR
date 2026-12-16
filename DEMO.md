# Run and demo guide

## Start the notebook

### Google Colab

1. Open [Google Colab](https://colab.research.google.com/).
2. Select **File → Upload notebook** and choose `KRR_Transport_Capstone.ipynb` from this repository.
3. Select **Runtime → Run all** and wait for the final summary. The setup cell installs RDFLib; the knowledge-base cell writes `kb.ttl`; the last section writes `kb_inferred.ttl`.

### Run locally

Install Python 3 and then run these commands from the repository folder:

```bash
python -m venv .venv
# Windows PowerShell:
.venv\Scripts\Activate.ps1
# macOS/Linux: source .venv/bin/activate
python -m pip install -r requirements.txt
python -m pip install notebook
jupyter notebook KRR_Transport_Capstone.ipynb
```

In Jupyter, choose **Kernel → Restart & Run All**. The notebook uses IPython/Colab magics (`%pip` and `%%writefile`), so run it in a notebook kernel rather than with `python KRR_Transport_Capstone.ipynb`.

## Live demo (about 5 minutes)

1. **Introduce the graph (30 seconds).** Show Section 2 and point out the eight stations, three lines, and the closed D–F connection. Explain that `kb.ttl` contains stated facts; inferred results are added later.
2. **Show the rules (45 seconds).** In Section 4, highlight R1 (only open connections produce direct links), R4 (reachability chains), R5–R8 (step-free reachability), and R9 (interchanges). Mention that R2a and R2b cover the two ends of a connection.
3. **Run reasoning (45 seconds).** Show Section 6. Explain that the engine applies each rule repeatedly until a round adds no facts. The saved notebook output shows the 145 → 261 triple expansion and the final zero-new-facts round.
4. **Ask a route question (45 seconds).** Show Q1 and Q2: A reaches C, and A reaches all seven other stations in this graph. Clarify that these are logical reachability answers, not schedule-aware itineraries.
5. **Compare step-free results (60 seconds).** Show Q3: A→E is step-free; A→H and A→F are reachable but not step-free. The route to H crosses G, which has only an escalator; F has no qualifying facility.
6. **Explain the answer (60 seconds).** Show the A→C proof trace in Section 8. Follow R4 back to the A→B and B→C links, then to the connection facts and their Open statuses. Optionally show the A→E accessible proof to connect facility facts to the outcome.
7. **Change one fact (45 seconds).** Show Section 9, where B–C is closed in a copy of the input graph and the reasoner runs again. A can still reach B, G, and H, but no longer C, D, E, or F. Stress that the base graph is preserved and the scenario recomputes conclusions from modified input.
8. **Close on checks (20 seconds).** Show Section 10's recorded 15/15 result and Section 11's summary. If presenting live, run all cells first so the proof traces, charts/text outputs, and generated Turtle file are current.

## Demo talking points

- **Input:** explicit RDF triples for stations, facilities, lines, and connection status.
- **Inference:** forward-chaining SPARQL rules derive new triples until a fixpoint.
- **Explanation:** each derived fact records a rule and its premises, which the notebook prints as a proof tree.
- **Scenario:** changing a status fact changes the graph's conclusions after re-running the engine.
- **Boundary:** this model answers graph reachability and a simplified step-free condition; it does not calculate real-world timetables or optimal journeys.
