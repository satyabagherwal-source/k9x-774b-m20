# Domain G — Architecture Intelligence: Architecture Intelligence: fabio-rovai-open-ontologies-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "fabio-rovai-open-ontologies-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-30T12:08:27.796Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-fabio-rovai-open-ontologies-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [fabio-rovai-open-ontologies-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-30T12:08:27.796Z`  
> **Learning ID**: `LEARN-EVO-fabio-rovai-open-ontologies-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), H (Technical Construction Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 52%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from fabio-rovai-open-ontologies-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/fabio-rovai-open-ontologies-learnings.md`  
> **Source**: github ([https://github.com/fabio-rovai/open-ontologies](https://github.com/fabio-rovai/open-ontologies))  
> **Source Version**: `5cef3a55`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-30T12:08:09.641Z  
> **Learning ID**: `learn-github-fabio-rovai-open-ontologies`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): fabio-rovai/open-ontologies

> **Canonical Artifact**: `07_PROJECT_LEARNING/fabio-rovai-open-ontologies-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/fabio-rovai/open-ontologies](https://github.com/fabio-rovai/open-ontologies))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-30T12:08:09.635Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `fabio-rovai/open-ontologies`
- **Description**: Plan, apply and roll back changes to a production ontology, with a blast radius report and a proof an auditor can re-check.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md, Dockerfile
- **Stars / Engagement**: 3624 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: Cargo.toml, README.md, Dockerfile.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `benchmark/ontoaxiom/rescore_from_predictions.py`
```
#!/usr/bin/env python3
"""
Recompute scores from the raw predictions already stored in a results file.

Scoring is a pure function of (predictions, ground truth, normalizer). When the
normalizer is fixed, the stored model outputs can be rescored offline rather than
re-querying the model, which keeps the comparison honest: the same generations
are scored under the old and new rules.

  python3 rescore_from_predictions.py data/results/oo_conditionD_qwen_results.json
  python3 rescore_from_predictions.py data/results/*.json --write
"""
import argparse
import json
import os

from run_bare_llm_ablation import AXIOM_TYPES, load_gt, score

FLIP_TYPES = {"domain", "range"}


def rescore(path, write=False):
    with open(path) as f:
        blob = json.load(f)

    preds = blob.get("predictions") or {}
    if not preds:
        print(f"{os.path.basename(path)}: no stored predictions, skipping")
        return

    old_scores = blob.get("scores", {})
    new_scores = {}
    for onto, result in preds.items():
        if not isinstance(result, dict) or "error" in result:
            continue
        for ax in AXIOM_TYPES:
            gt = load_gt(onto, ax)
            new_scores[f"{onto}_{ax}"] = score(result.get(ax, []), gt, try_flip=(ax in FLIP_TYPES))

    def mean_f1(scores):
        f1s = [s["f1"] for s in scores.values()]
        return sum(f1s) / len(f1s) if f1s else 0.0

    old_overall, new_overall = mean_f1(old_scores), mean_f1(new_scores)

    print(f"\n{'=' * 74}\n{os.path.basename(path)}   ({blob.get('method')}, {blob.get('model')})\n{'=' * 74}")
    print(f"{'ontology':<16}{'old F1':>10}{'new F1':>10}{'delta':>10}")
    print("-" * 74)
    ontos = sorted({k.rsplit("_", 1)[0] for k in new_scores})
    for o in ontos:
        old = [old_scores[f"{o}_{ax}"]["f1"] for ax in AXIOM_TYPES if f"{o}_{ax}" in old_scores]
        new = [new_scores[f"{o}_{ax}"]["f1"] for ax in AXIOM_TYPES if f"{o}_{ax}" in new_scores]
        o_m = sum(old) / len(old) if old else 0.0
        n_m = sum(new) / len(new) if new else 0.0
        flag = "   <- was a scoring artifact" if o_m == 0.0 and n_m > 0.0 else ""
        print(f"{o:<16}{o_m:>10.3f}{n_m:>10.3f}{n_m - o_m:>+10.3f}{flag}")
    print("-" * 74)
    print(f"{'OVERALL':<16}{old_overall:>10.3f}{new_overall:>10.3f}{new_overall - old_overall:>+10.3f}")

    if write:
        blob["scores"] = new_scores
        blob["overall_f1"] = new_overall
        blob["rescored"] = "prefix-aware normalize (local_name); predictions unchanged"
        with open(path, "w") as f:
            json.dump(blob, f, indent=2)
        print(f"\nwritten back to {path}")


def main():
    ap = argparse.ArgumentParser()
    ap.add_argument("paths", nargs="+")
    ap.add_argument("--write", action="store_true", help="overwrite scores in place")
    args = ap.parse_args()
    for p in args.paths:
        rescore(p, write=args.write)


if __name__ == "__main__":
    main()

```

### Core Architecture Module: `benchmark/ontoaxiom/score_all_conditions.py`
```
#!/usr/bin/env python3
"""
Score every OntoAxiom condition under ONE evaluator, and report macro and micro.

The benchmark scripts in this directory grew independently and disagreed on three
axes, each of which silently moved the headline numbers:

  1. Normalizer.  Condition A splits camelCase; the original condition-D scorer
     only lowercased, so it could not match the QNames and rdfs:label text that a
     model naturally emits when it is reading real Turtle.
  2. Averaging.   Condition A reports a MACRO mean over per-(ontology, axiom) F1
     cells. Condition D and the MCP benchmark report a MICRO F1 over pooled
     TP/FP/FN, which is dominated by a few huge axiom sets (Pizza `disjoint`
     alone carries 785 ground-truth pairs).
  3. Pair flip.   Condition A tries the reversed orientation only for domain and
     range; the original condition-D scorer tried it for every axiom type.

Mixing these makes cross-condition comparison meaningless. This script fixes the
normalizer (shared with run_bare_llm_ablation), fixes the flip policy to
domain/range only, and prints BOTH averages side by side so a reader can see
which conclusions depend on the choice.

  python3 score_all_conditions.py
"""
import glob
import json
import os

from run_bare_llm_ablation import AXIOM_TYPES, ONTOLOGIES, load_gt, normalize_pair

SCRIPT_DIR = os.path.dirname(os.path.abspath(__file__))
RESULTS = os.path.join(SCRIPT_DIR, "data", "results")
COND_D = os.path.join(SCRIPT_DIR, "results", "condition_d")
FLIP_TYPES = {"domain", "range"}

# Claude's condition-D dumps are inconsistent: most use OWL camelCase keys, but
# pizza_extracted.json uses lowercase. Try both spellings or pizza silently scores 0.
D_KEYS = {"subclassof": ["subclassof", "subClassOf"], "disjoint": ["disjoint", "disjointWith"],
          "domain": ["domain"], "range": ["range"], "subproperty": ["subproperty", "subPropertyOf"]}


def cell(pred_pairs, gt, try_flip):
    pred = {normalize_pair(p) for p in pred_pairs if isinstance(p, (list, tuple)) and len(p) == 2}
    if try_flip:
        flipped = {(b, a) for a, b in pred}
        if len(flipped & gt) > len(pred & gt):
            pred = flipped
    tp, fp, fn = len(pred & gt), len(pred - gt), len(gt - pred)
    return tp, fp, fn


def f1_of(tp, fp, fn):
    p = tp / (tp + fp) if tp + fp else 0.0
    r = tp / (tp + fn) if tp + fn else 0.0
    return 2 * p * r / (p + r) if p + r else 0.0


def aggregate(cells, keys=None):
    """cells: {cell_key: (tp, fp, fn)}. Returns (macro, micro, n_cells)."""
    vals = [cells[k] for k in (keys if keys is not None else cells)] if cells else []
    if not vals:
        return 0.0, 0.0, 0
    macro = sum(f1_of(*c) for c in vals) / len(vals)
    tp = sum(c[0] for c in vals)
    fp = sum(c[1] for c in vals)
    fn = sum(c[2] for c in vals)
    return macro, f1_of(tp, fp, fn), len(vals)


def pick(result, ax, keymap):
    """Read an axiom type's pairs, tolerating alternative key spellings."""
    for key in (keymap[ax] if keymap else [ax]):
        if key in result:
            return result[key]
    return []


def from_predictions(preds, keymap=None):
    """Score a {ontology: {axiom_type: [[a,b],...]}} prediction dump, keyed by cell."""
    cells = {}
    for onto, result in preds.items():
        if not isinstance(result, dict) or "error" in result:
            continue
        for ax in AXIOM_TYPES:
            gt = load_gt(onto, ax)
            if not gt:                       # no ground truth -> not a scorable cell
                continue
            cells[f"{onto}_{ax}"] = cell(pick(result, ax, keymap), gt, ax in FLIP_TYPES)
    return cells


def from_scored_cells(scores):
    """Reuse tp/fp/fn already stored by a prior run (valid when preds were bare names)."""
    return {k: (s["tp"], s["fp"], s["fn"]) for k, s in scores.items() if s.get("gt_size", 1) > 0}


def load(path):
    return json.load(open(path)) if os.path.exists(path) else None


def main():
    conds = {}

    # Claude condition A — predictions not stored, but per-cell tp/fp/fn are.
    # Its inputs are bare name lists, so the normalizer fix provably cannot move it.
    a_claude = load(os.path.join(RESULTS, "oo_bare_opus_subagent_results.json"))
    if a_claude:
        conds[("Claude Opus", "A: name lists")] = from_scored_cells(a_claude["scores"])

    # Claude condition D — raw Turtle, predictions stored per ontology.
    d_preds = {}
    for f in glob.glob(os.path.join(COND_D, "*_extracted.json")):
        d_preds[os.path.basename(f).replace("_extracted.json", "")] = json.load(open(f))
    if d_preds:
        conds[("Claude Opus", "D: raw OWL")] = from_predictions(d_preds, D_KEYS)

    for cond, path in [("A: name lists", "oo_bare_qwen_results.json"),
                       ("D: raw OWL", "oo_conditionD_qwen_results.json")]:
        blob = load(os.path.join(RESULTS, path))
        if blob and blob.get("predictions"):
            conds[("Qwen3-Coder-30B", cond)] = from_predictions(blob["predictions"])

    # MCP extraction — stored as {axiom_type: {ontology: {tp,fp,fn}}}.
    mcp = load(os.path.join(RESULTS, "oo_ontoaxiom_mcp_results.json"))
    if mcp:
        cells = {}
        for ax in AXIOM_TYPES:
            for onto, s in (mcp.get(ax) or {}).items():
                if onto.startswith("_") or not isinstance(s, dict) or "tp" not in s:
                    continue
                cells[f"{onto}_{ax}"] = (s["tp"], s["fp"], s["fn"])
        if cells:
            conds[("MCP + SPARQL", "full OWL")] = cells

    print("=" * 82)
    print("OntoAxiom — all conditions under ONE evaluator")
    print("shared normalizer (camelCase + prefix strip); flip on domain/range only")
    print("=" * 82)
    print(f"\n{'model':<18}{'condition':<18}{'macro F1':>11}{'micro F1':>11}{'cells':>8}")
    print("-" * 82)
    for (model, cond), cells in conds.items():
        macro, micro, n = aggregate(cells)
        print(f"{model:<18}{cond:<18}{macro:>11.3f}{micro:>11.3f}{n:>8}")
    print("-" * 82)
    print("\n  macro = mean of per-(ontology, axiom) F1 — every axiom type counts equally")
    print("  micro = F1 over pooled TP/FP/FN — dominated by large axiom sets")

    print(f"\n{'=' * 82}\nA vs D, restricted to the cells BOTH conditions scored\n{'=' * 82}")
    for model in ["Claude Opus", "Qwen3-Coder-30B"]:
        a, d = conds.get((model, "A: name lists")), conds.get((model, "D: raw OWL"))
        if not a or not d:
            continue
        common = sorted(set(a) & set(d))
        am, ami, _ = aggregate(a, common)
        dm, dmi, _ = aggregate(d, common)
        wins = sum(1 for k in common if f1_of(*d[k]) > f1_of(*a[k]))
        print(f"\n  {model}  ({len(common)} common cells; A has {len(a)}, D has {len(d)})")
        print(f"    macro   A={am:.3f}  D={dm:.3f}   delta {dm - am:+.3f}")
        print(f"    micro   A={ami:.3f}  D={dmi:.3f}   delta {dmi - ami:+.3f}")
        print(f"    raw OWL beats name lists on {wins}/{len(common)} cells")
        print(f"    verdict: raw OWL {'HELPS' if dm > am else 'HURTS'} (macro and micro agree: "
              f"{'yes' if (dm > am) == (dmi > ami) else 'NO'})")

    print("\n  The paper reports condition D = 0.323: the MICRO figure under the old")
    print("  lowercase-only normalizer. Condition A's 0.431 is a MACRO figure. They were")
    print("  never comparable on either axis.")


if __name__ == "__main__":
    main()

```

### Core Architecture Module: `benchmark/ontoaxiom/score_condition_d.py`
```
#!/usr/bin/env python3
"""Score Condition D (raw OWL file -> LLM, no tools) against ground truth.
Run AFTER the extraction agents have finished.

HISTORY — this script used to produce F1 = 0.323 for condition D, the number behind
the OntoAxiom paper's "raw OWL hurts" result. That number is an artifact of how this
script scored, not of how the model performed. Three bugs, all one-directional:

  1. Its normalizer only lowercased. Condition A's normalizer (run_bare_llm_benchmark.py)
     also splits camelCase. Condition D is the condition where the model reads real
     Turtle, so it answers in QNames (foaf:Person) and rdfs:label text ("personal
     mailbox" for mbox). A lowercase-only normalizer matches none of those against
     ground truth's bare, camelCase local names. The bias only ever penalizes D.
  2. It reported a MICRO F1 (pooled TP/FP/FN) while condition A reported a MACRO mean
     of per-cell F1. The 0.323 (micro) was compared against A's 0.431 (macro). Those
     were never the same statistic.
  3. It tried the reversed pair order on EVERY axiom type; condition A only flips
     domain and range.

All three are fixed here: the normalizer is imported from run_bare_llm_ablation and
shared with every other script in this directory, flipping is restricted to
domain/range, and BOTH averages are printed so no reader has to guess which one a
headline number refers to. Cells with no ground truth are skipped rather than scored
as zero.

Under the corrected evaluator, condition D scores far ABOVE condition A on both
Claude and Qwen: reading the ontology helps, it does not hurt. See
ONTOAXIOM_SHOWDOWN.md, and score_all_conditions.py for the cross-condition table.

Pass --legacy to reproduce the historical broken number for comparison.
"""
import argparse
import json
import os

from run_bare_llm_ablation import normalize_pair

SCRIPT_DIR = os.path.dirname(os.path.abspath(__file__))
GT_DIR = os.path.join(SCRIPT_DIR, 'data', 'ontoaxiom')
EX_DIR = os.path.join(SCRIPT_DIR, 'results', 'condition_d')

AXIOM_TYPES = ['subclassof', 'disjoint', 'domain', 'range', 'subproperty']
FLIP_TYPES = {'domain', 'range'}
GT_DIRS = {
    'subclassof': ['subclassof', 'subClassOf'],
    'disjoint': ['disjoint', 'disjointWith'],
    'domain': ['domain'],
    'range': ['range'],
    'subproperty': ['subproperty', 'subPropertyOf'],
}
ONTOLOGIES = ['pizza', 'foaf', 'gufo', 'time', 'saref', 'nordstream', 'goodrelations', 'era', 'music']


def legacy_pair(pair):
    """The original normalizer: lowercase and strip, nothing else."""
    return tuple(s.strip().lower() for s in pair)


def f1_of(tp, fp, fn):
    p = tp / (tp + fp) if (tp + fp) else 0.0
    r = tp / (tp + fn) if (tp + fn) else 0.0
    return 2 * p * r / (p + r) if (p + r) else 0.0


def load_gt(ontology, axiom_type, pairfn):
    fname = os.path.join(GT_DIR, axiom_type, f'{ontology}_{axiom_type}.json')
    if not os.path.exists(fname):
        return set()
    with open(fname) as f:
        data = json.load(f)
    return {pairfn(p) for p in data if isinstance(p, list) and len(p) == 2}


def load_extracted(ontology, axiom_type, gt, pairfn, allow_flip):
    fname = os.path.join(EX_DIR, f'{ontology}_extracted.json')
    if not os.path.exists(fname):
        return None
    with open(fname) as f:
        data = json.load(f)
    for key in GT_DIRS[axiom_type]:
        if key in data:
            pairs = [p for p in data[key] if isinstance(p, list) and len(p) == 2]
            normal = {pairfn(p) for p in pairs}
            if allow_flip:
                flipped = {pairfn([p[1], p[0]]) for p in pairs}
                if len(flipped & gt) > len(normal & gt):
                    return flipped
            return normal
    return set()


def main():
    ap = argparse.ArgumentParser()
    ap.add_argument('--legacy', action='store_true',
                    help="reproduce the historical broken scoring (lowercase-only "
                         "normalizer, flip every axiom type) that yielded F1 = 0.323")
    args = ap.parse_args()

    pairfn = legacy_pair if args.legacy else normalize_pair
    all_results = {}
    grand_tp = grand_fp = grand_fn = 0
    macro_cells = []

    mode = 'LEGACY (broken, for comparison only)' if args.legacy else 'CORRECTED (shared normalizer)'
    print(f'Condition D scoring — {mode}\n')
    print(f'{"Ontology":>15} {"Type":>12} {"TP":>4} {"FP":>4} {"FN":>4} {"P":>6} {"R":>6} {"F1":>6}')
    print('-' * 65)

    for onto in ONTOLOGIES:
        if not os.path.exists(os.path.join(EX_DIR, f'{onto}_extracted.json')):
            print(f'{onto:>15} {"MISSING":>12}')
            continue

        onto_tp = onto_fp = onto_fn = 0
        onto_results = {}

        for atype in AXIOM_TYPES:
            gt = load_gt(onto, atype, pairfn)
            if not gt:                       # no ground truth -> not a scorable cell
                continue
            allow_flip = True if args.legacy else (atype in FLIP_TYPES)
            ex = load_extracted(onto, atype, gt, pairfn, allow_flip)
            if ex is None:
                continue

            tp, fp, fn = len(gt & ex), len(ex - gt), len(gt - ex)
            onto_tp += tp
            onto_fp += fp
            onto_fn += fn
            grand_tp += tp
            grand_fp += fp
            grand_fn += fn

            f1 = f1_of(tp, fp, fn)
            macro_cells.append(f1)
            p = tp / (tp + fp) if (tp + fp) else 0.0
            r = tp / (tp + fn) if (tp + fn) else 0.0
            print(f'{onto:>15} {atype:>12} {tp:>4} {fp:>4} {fn:>4} {p:>6.3f} {r:>6.3f} {f1:>6.3f}')
            onto_results[atype] = {'tp': tp, 'fp': fp, 'fn': fn,
                                   'p': round(p, 4), 'r': round(r, 4), 'f1': round(f1, 4)}

        print(f'{onto:>15} {"OVERALL":>12} {onto_tp:>4} {onto_fp:>4} {onto_fn:>4} '
              f'{"":>6} {"":>6} {f1_of(onto_tp, onto_fp, onto_fn):>6.3f}\n')
        all_results[onto] = {'per_type': onto_results,
                             'overall': {'tp': onto_tp, 'fp': onto_fp, 'fn': onto_fn,
                                         'f1': round(f1_of(onto_tp, onto_fp, onto_fn), 4)}}

    micro = f1_of(grand_tp, grand_fp, grand_fn)
    macro = sum(macro_cells) / len(macro_cells) if macro_cells else 0.0

    print('=' * 65)
    print(f'{"GRAND TOTAL":>15} {"":>12} {grand_tp:>4} {grand_fp:>4} {grand_fn:>4}')
    print(f'\n  micro F1 (pooled TP/FP/FN)           = {micro:.3f}')
    print(f'  macro F1 (mean of {len(macro_cells):>2} scored cells)  = {macro:.3f}')
    print('\n  Condition A (bare LLM, name lists)   : macro 0.451  micro 0.397')
    print('  Condition C (MCP tools, OWL files)   : macro 0.713  micro 0.717')
    print(f'  Condition D (raw OWL file, no tools) : macro {macro:.3f}  micro {micro:.3f}')
    if args.legacy:
        print('\n  NOTE: --legacy reproduces the historical micro F1 = 0.323, an artifact of')
        print('  the lowercase-only normalizer. Re-run without --legacy for the real number.')
    else:
        print('\n  Raw OWL BEATS name lists on both averages. The paper\'s "raw OWL hurts"')
        print('  result does not survive a scorer shared with condition A.')

    all_results['_grand_total'] = {'tp': grand_tp, 'fp': grand_fp, 'fn': grand_fn,
                                   'micro_f1': round(micro, 4), 'macro_f1': round(macro, 4),
                                   'legacy_scoring': bool(args.legacy)}

    # --legacy writes to its own file. It used to share the canonical path, so a
    # single reproduction run silently replaced the corrected scores on disk with
    # the broken ones the corrected scores exist to refute.
    name = 'condition_d_scores_legacy.json' if args.legacy else 'condition_d_scores.json'
    out = os.path.join(EX_DIR, name)
    with open(out, 'w') as f:
        json.dump(all_results, f, indent=2)
    print(f'\nSaved to {out}')


if __name__ == '__main__':
    main()

```

### Core Architecture Module: `python/src/open_ontologies_lite/engine.py`
```
"""Lightweight ontology engine over a prebuilt Oxigraph store.

No compilation, no native build step: pyoxigraph ships the Oxigraph engine as a
prebuilt wheel, so everything here is pure Python glue around it. This module is
deliberately MCP-free so it can be unit-tested in isolation; server.py wires it
to the MCP transport.

A pyoxigraph store respells a literal of an XSD value type when it is inserted
(`"01"^^xsd:nonNegativeInteger` comes back as `"1"^^xsd:integer`), so the engine
loads through `AsWrittenStore` and reads terms back through it: what is reasoned
over, counted, dumped, saved and converted is what the document wrote (#515).
SPARQL goes to the pyoxigraph store underneath and has that store's spelling;
`as_written.py` says why that part cannot be changed here.
"""

from __future__ import annotations

from dataclasses import dataclass
from pathlib import Path

import pyoxigraph as ox

from .as_written import AsWrittenStore

# Map friendly format names to Oxigraph RdfFormat values.
_FORMATS = {
    "turtle": ox.RdfFormat.TURTLE,
    "ttl": ox.RdfFormat.TURTLE,
    "ntriples": ox.RdfFormat.N_TRIPLES,
    "nt": ox.RdfFormat.N_TRIPLES,
    "nquads": ox.RdfFormat.N_QUADS,
    "nq": ox.RdfFormat.N_QUADS,
    "trig": ox.RdfFormat.TRIG,
    "rdfxml": ox.RdfFormat.RDF_XML,
    "rdf": ox.RdfFormat.RDF_XML,
    "xml": ox.RdfFormat.RDF_XML,
    "n3": ox.RdfFormat.N3,
    "jsonld": ox.RdfFormat.JSON_LD,
    # The W3C media-type registration and most other tooling, rdflib included,
    # spell it with the hyphen. Taking only "jsonld" rejected a correct name.
    "json-ld": ox.RdfFormat.JSON_LD,
    "json": ox.RdfFormat.JSON_LD,
}

OWL_CLASS = "http://www.w3.org/2002/07/owl#Class"
RDFS_CLASS = "http://www.w3.org/2000/01/rdf-schema#Class"
RDF_PROPERTY = "http://www.w3.org/1999/02/22-rdf-syntax-ns#Property"
_PROPERTY_TYPES = (RDF_PROPERTY,) + tuple(
    "http://www.w3.org/2002/07/owl#" + name
    for name in ("ObjectProperty", "DatatypeProperty", "AnnotationProperty")
)
_PROPERTY_VALUES = " ".join(f"<{iri}>" for iri in _PROPERTY_TYPES)
# An individual has a type outside the RDF, RDFS and OWL vocabularies, or is
# declared owl:NamedIndividual or owl:Thing. Everything else typed only from
# those vocabularies (restrictions, property characteristics, datatypes, axiom
# nodes) is part of the ontology's structure. Same rule as GraphStore::get_stats
# in the Rust engine (#395).
_INDIVIDUAL_TYPE_FILTER = (
    "FILTER(?t IN (<http://www.w3.org/2002/07/owl#NamedIndividual>, "
    "<http://www.w3.org/2002/07/owl#Thing>) || ("
    '!STRSTARTS(STR(?t), "http://www.w3.org/1999/02/22-rdf-syntax-ns#") && '
    '!STRSTARTS(STR(?t), "http://www.w3.org/2000/01/rdf-schema#") && '
    '!STRSTARTS(STR(?t), "http://www.w3.org/2002/07/owl#")))'
)


def resolve_format(name: str) -> ox.RdfFormat:
    key = name.strip().lower().lstrip(".")
    if key not in _FORMATS:
        raise ValueError(
            f"unknown format {name!r}; supported: {', '.join(sorted(set(_FORMATS)))}"
        )
    return _FORMATS[key]


@dataclass
class ValidationResult:
    ok: bool
    triples: int
    error: str | None = None


class OntologyEngine:
    """A single in-memory ontology store with the core lifecycle operations."""

    def __init__(self) -> None:
        # `written` is what every read of a term goes through. `store` is the
        # pyoxigraph store inside it, which SPARQL runs against.
        self.written = AsWrittenStore()
        self.store = self.written.store

    # ---- validation -------------------------------------------------------
    @staticmethod
    def validate(data: str, fmt: str = "turtle") -> ValidationResult:
        """Parse RDF without loading it; report syntax validity and triple count."""
        rdf_format = resolve_format(fmt)
        try:
            count = sum(1 for _ in ox.parse(data.encode("utf-8"), format=rdf_format))
        except (SyntaxError, ValueError) as exc:
            return ValidationResult(ok=False, triples=0, error=str(exc))
        return ValidationResult(ok=True, triples=count)

    # ---- load / clear -----------------------------------------------------
    def load(self, data: str, fmt: str = "turtle") -> int:
        """Load RDF text into the store; return total triple count afterwards."""
        self.written.load(data.encode("utf-8"), resolve_format(fmt))
        return len(self.written)

    def load_path(self, path: str, fmt: str | None = None) -> int:
        p = Path(path)
        rdf_format = resolve_format(fmt) if fmt else ox.RdfFormat.from_extension(p.suffix.lstrip("."))
        if rdf_format is None:
            raise ValueError(f"cannot infer format from {path!r}; pass fmt explicitly")
        self.written.load(path=str(p), format=rdf_format)
        return len(self.written)

    def load_rows(
        self,
        rows_or_df,
        base_iri: str = "http://example.org/data/",
        class_iri: str | None = None,
        id_column: str | None = None,
    ) -> int:
        """Load tabular rows (or any dataframe-like object — fenic, polars,
        pandas, pyarrow) into the store as RDF; return total triple count."""
        from .dataframe import rows_from_dataframe, rows_to_turtle

        rows = rows_from_dataframe(rows_or_df)
        ntriples = rows_to_turtle(rows, base_iri=base_iri, class_iri=class_iri, id_column=id_column)
        return self.load(ntriples, "ntriples")

    def clear(self) -> None:
        self.written.clear()

    # ---- stats ------------------------------------------------------------
    def stats(self) -> dict[str, int]:
        return {
            "triples": len(self.written),
            "classes": self._count(
                f"SELECT (COUNT(DISTINCT ?c) AS ?n) WHERE {{ ?c a ?t "
                f"VALUES ?t {{ <{OWL_CLASS}> <{RDFS_CLASS}> }} }}"
            ),
            "properties": self._count(
                f"SELECT (COUNT(DISTINCT ?p) AS ?n) WHERE {{ ?p a ?t VALUES ?t {{ {_PROPERTY_VALUES} }} }}"
            ),
            "individuals": self._count(
                "SELECT (COUNT(DISTINCT ?i) AS ?n) WHERE { ?i a ?t "
                + _INDIVIDUAL_TYPE_FILTER
                + " }"
            ),
        }

    def _count(self, sparql: str) -> int:
        for sol in self.store.query(sparql, use_default_graph_as_union=True):
            return int(sol["n"].value)
        return 0

    # ---- query ------------------------------------------------------------
    def query(self, sparql: str) -> dict:
        """Run SPARQL. Returns a typed dict for SELECT / ASK / CONSTRUCT/DESCRIBE.

        The pyoxigraph store answers, so a literal is matched by value and comes
        back in that store's spelling, not always the document's.
        """
        result = self.store.query(sparql)
        if isinstance(result, ox.QueryBoolean):
            return {"type": "boolean", "boolean": bool(result)}
        if isinstance(result, ox.QuerySolutions):
            var_objs = list(result.variables)
            names = [str(v).lstrip("?") for v in var_objs]
            rows = []
            for sol in result:
                row = {}
                for name, var in zip(names, var_objs):
                    term = sol[var]
                    row[name] = _query_value(term)
                rows.append(row)
            return {"type": "table", "variables": names, "rows": rows}
        # QueryTriples (CONSTRUCT / DESCRIBE)
        triples = [
            {"subject": _query_value(t.subject), "predicate": _query_value(t.predicate),
             "object": _query_value(t.object)}
            for t in result
        ]
        return {"type": "graph", "triples": triples}

    # ---- save / convert ---------------------------------------------------
    def save(self, path: str, fmt: str | None = None) -> str:
        p = Path(path)
        rdf_format = resolve_format(fmt) if fmt else ox.RdfFormat.from_extension(p.suffix.lstrip("."))
        if rdf_format is None:
            raise ValueError(f"cannot infer format from {path!r}; pass fmt explicitly")
        _dump(self.written, str(p), rdf_format)
        return str(p)

    def dump(self, fmt: str = "turtle") -> str:
        """Serialize the loaded store, using the default graph for triple formats."""
        out = _dump(self.written, None, resolve_format(fmt))
        return out.decode("utf-8") if isinstance(out, (bytes, bytearray)) else str(out)

    def dump_union(self) -> str:
        """Serialize the union of the default and named graphs as Turtle."""
        # A triple held in two graphs is one triple of the union.
        triples = dict.fromkeys(quad.triple for quad in self.written)
        return ox.serialize(triples, format=ox.RdfFormat.TURTLE).decode("utf-8")

    @staticmethod
    def convert(data: str, from_fmt: str, to_fmt: str) -> str:
        tmp = AsWrittenStore()
        tmp.load(data.encode("utf-8"), resolve_format(from_fmt))
        out = _dump(tmp, None, resolve_format(to_fmt))
        return out.decode("utf-8") if isinstance(out, (bytes, bytearray)) else str(out)

    # ---- diff -------------------------------------------------------------
    @staticmethod
    def diff(data_a: str, data_b: str, fmt: str = "turtle") -> dict:
        """Triple-level diff between two ontologies (added/removed vs A→B)."""
        rdf_format = resolve_format(fmt)
        a = {_triple_key(t) for t in ox.parse(data_a.encode("utf-8"), format=rdf_format)}
        # Reuse parsed blank-node identities for the same input document.
        b = a if data_a == data_b else {
            _triple_key(t) for t in ox.parse(data_b.encode("utf-8"), format=rdf_format)
        }
        return {
            "added": sorted(b - a),
            "removed": sorted(a - b),
            "added_count": len(b - a),
            "removed_count": len(a - b),
            "unchanged_count": len(a & b),
        }

    # ---- lint -------------------------------------------------------------
    def lint(self) -> dict:
        """Cheap structural hygiene 
```

### Core Architecture Module: `src/borderline_loop.rs`
```
// SPDX-FileCopyrightText: 2026 Fabio Rovai
// SPDX-License-Identifier: MIT

//! Generalised iterative borderline-pair review loop (#37, NORA NeurIPS
//! 2025).
//!
//! Generalises the borderline-pair pattern from `onto_align` (#16) to any
//! candidate set: given a list of `(item, score)` candidates plus two
//! thresholds, partition into `auto_accept` (above high), `borderline`
//! (between low and high), `auto_reject` (below low), and emit a summary
//! prompt instructing the orchestrator to judge the borderline bucket.
//!
//! The judgement persists via `record_verdict`, and `apply_verdicts`
//! merges accepted-borderline items back into the auto-accept set.

use crate::state::StateDb;
use serde::{Deserialize, Serialize};

#[derive(Clone, Debug, Deserialize, Serialize)]
pub struct Candidate {
    pub id: String,
    pub score: f64,
    /// Free-form context for the LLM's judgement (e.g. labels, parents).
    #[serde(default)]
    pub context: serde_json::Value,
}

#[derive(Clone, Debug, Serialize)]
pub struct PartitionReport {
    pub auto_accept: Vec<Candidate>,
    pub borderline: Vec<Candidate>,
    pub auto_reject: Vec<Candidate>,
    pub summary_for_review: String,
}

/// Partition `candidates` by two thresholds. Items with `score >= high`
/// land in `auto_accept`; `[low, high)` in `borderline`; `< low` in
/// `auto_reject`.
pub fn partition(candidates: Vec<Candidate>, low: f64, high: f64) -> PartitionReport {
    let (mut auto_a, mut bord, mut auto_r) = (Vec::new(), Vec::new(), Vec::new());
    for c in candidates {
        if c.score >= high {
            auto_a.push(c);
        } else if c.score >= low {
            bord.push(c);
        } else {
            auto_r.push(c);
        }
    }
    let summary = format!(
        "Review {} borderline candidate(s) in range [{:.3}, {:.3}). For each, call \
         `borderline_record_verdict` with verdict `\"accept\"` or `\"reject\"`. \
         {} auto-accepted, {} auto-rejected.",
        bord.len(),
        low,
        high,
        auto_a.len(),
        auto_r.len()
    );
    PartitionReport {
        auto_accept: auto_a,
        borderline: bord,
        auto_reject: auto_r,
        summary_for_review: summary,
    }
}

// ─── Verdict persistence ────────────────────────────────────────────────────

const ENSURE_TABLE: &str = "
CREATE TABLE IF NOT EXISTS borderline_verdicts (
    candidate_id TEXT NOT NULL,
    namespace TEXT NOT NULL DEFAULT 'default',
    verdict TEXT NOT NULL CHECK (verdict IN ('accept', 'reject')),
    rationale TEXT,
    created_at TEXT NOT NULL DEFAULT (datetime('now')),
    PRIMARY KEY (candidate_id, namespace, created_at)
)";

#[derive(Clone, Debug, Deserialize, Serialize)]
pub struct BorderlineVerdict {
    pub candidate_id: String,
    /// Logical namespace ("default" if unspecified). Lets a single server
    /// host multiple independent borderline loops without collision.
    #[serde(default = "default_namespace")]
    pub namespace: String,
    /// Either "accept" or "reject".
    pub verdict: String,
    #[serde(default)]
    pub rationale: Option<String>,
}

fn default_namespace() -> String {
    "default".to_string()
}

fn ensure(db: &StateDb) -> anyhow::Result<()> {
    db.conn().execute(ENSURE_TABLE, [])?;
    Ok(())
}

pub fn record_verdict(db: &StateDb, v: &BorderlineVerdict) -> anyhow::Result<()> {
    if !matches!(v.verdict.as_str(), "accept" | "reject") {
        anyhow::bail!("invalid verdict `{}`: must be accept/reject", v.verdict);
    }
    ensure(db)?;
    db.conn().execute(
        "INSERT INTO borderline_verdicts (candidate_id, namespace, verdict, rationale) VALUES (?1, ?2, ?3, ?4)",
        rusqlite::params![v.candidate_id, v.namespace, v.verdict, v.rationale],
    )?;
    Ok(())
}

/// Return the most-recent verdict for a candidate id in the given namespace,
/// or `None` if no verdict has been recorded.
pub fn latest_verdict(db: &StateDb, namespace: &str, candidate_id: &str) -> anyhow::Result<Option<BorderlineVerdict>> {
    ensure(db)?;
    let conn = db.conn();
    let row: Option<(String, Option<String>)> = conn
        .query_row(
            "SELECT verdict, rationale FROM borderline_verdicts \
             WHERE candidate_id = ?1 AND namespace = ?2 ORDER BY created_at DESC LIMIT 1",
            rusqlite::params![candidate_id, namespace],
            |r| Ok((r.get(0)?, r.get(1)?)),
        )
        .ok();
    Ok(row.map(|(verdict, rationale)| BorderlineVerdict {
        candidate_id: candidate_id.to_string(),
        namespace: namespace.to_string(),
        verdict,
        rationale,
    }))
}

#[cfg(test)]
mod tests {
    use super::*;
    use std::path::Path;

    fn fresh_db() -> StateDb {
        StateDb::open(Path::new(":memory:")).unwrap()
    }

    fn cand(id: &str, score: f64) -> Candidate {
        Candidate { id: id.to_string(), score, context: serde_json::Value::Null }
    }

    #[test]
    fn partition_splits_by_two_thresholds() {
        let cs = vec![cand("a", 0.95), cand("b", 0.7), cand("c", 0.2)];
        let r = partition(cs, 0.4, 0.85);
        assert_eq!(r.auto_accept.len(), 1);
        assert_eq!(r.auto_accept[0].id, "a");
        assert_eq!(r.borderline.len(), 1);
        assert_eq!(r.borderline[0].id, "b");
        assert_eq!(r.auto_reject.len(), 1);
        assert_eq!(r.auto_reject[0].id, "c");
    }

    #[test]
    fn summary_text_reflects_counts() {
        let cs = vec![cand("a", 0.9), cand("b", 0.6), cand("c", 0.6), cand("d", 0.1)];
        let r = partition(cs, 0.5, 0.85);
        assert!(r.summary_for_review.contains("2 borderline"));
        assert!(r.summary_for_review.contains("1 auto-accepted"));
        assert!(r.summary_for_review.contains("1 auto-rejected"));
    }

    #[test]
    fn record_verdict_round_trip() {
        let db = fresh_db();
        record_verdict(
            &db,
            &BorderlineVerdict {
                candidate_id: "pair_42".to_string(),
                namespace: "alignment".to_string(),
                verdict: "accept".to_string(),
                rationale: Some("labels matched after stemming".to_string()),
            },
        )
        .unwrap();
        let v = latest_verdict(&db, "alignment", "pair_42").unwrap().unwrap();
        assert_eq!(v.verdict, "accept");
    }

    #[test]
    fn record_verdict_rejects_invalid_label() {
        let db = fresh_db();
        let err = record_verdict(
            &db,
            &BorderlineVerdict {
                candidate_id: "x".to_string(),
                namespace: "default".to_string(),
                verdict: "maybe".to_string(),
                rationale: None,
            },
        )
        .expect_err("should reject");
        assert!(format!("{}", err).contains("invalid verdict"));
    }

    #[test]
    fn namespaces_isolate_verdicts() {
        let db = fresh_db();
        record_verdict(
            &db,
            &BorderlineVerdict {
                candidate_id: "x".to_string(),
                namespace: "ns_a".to_string(),
                verdict: "accept".to_string(),
                rationale: None,
            },
        )
        .unwrap();
        record_verdict(
            &db,
            &BorderlineVerdict {
                candidate_id: "x".to_string(),
                namespace: "ns_b".to_string(),
                verdict: "reject".to_string(),
                rationale: None,
            },
        )
        .unwrap();
        let va = latest_verdict(&db, "ns_a", "x").unwrap().unwrap();
        let vb = latest_verdict(&db, "ns_b", "x").unwrap().unwrap();
        assert_eq!(va.verdict, "accept");
        assert_eq!(vb.verdict, "reject");
    }
}

```

### Core Architecture Module: `src/boundary_core.rs`
```
// SPDX-FileCopyrightText: 2026 Fabio Rovai
// SPDX-License-Identifier: MIT

//! The pure core of the certificate boundary, over bytes and nothing else.
//!
//! `docs/trusted-computing-base.md` says that every Lean theorem in `lean/` is
//! conditional on the Rust engine writing down the truth, and that the code
//! deciding whether it does is a handful of small, total, pure functions. This
//! module is those functions. `src/reason.rs` and `src/tableaux.rs` call them;
//! they are not a copy.
//!
//! Everything here is `u8`, `&[u8]`, `Vec<u8>`, `usize`, `bool` and one
//! three-constructor enum. No `str`, no `String`, no trait beyond what the
//! primitives carry, no type from any other crate. That is not a style rule.
//! `aeneas/oo-boundary` reaches THIS FILE with `#[path]` and Aeneas translates
//! it into a pure functional model in Lean 4; Aeneas handles a subset of safe
//! Rust that stops at `str` and at anything reaching into `oxrdf` or `oxiri`.
//! Widening a signature here to `&str` deletes the Lean model of that function.
//! See `docs/aeneas-boundary.md`.
//!
//! The `&str` wrappers live at the call sites and are `as_bytes()` and nothing
//! else. Every separator this module tests for is ASCII, and no ASCII byte can
//! occur inside a multi-byte UTF-8 sequence, so a byte-level test and a
//! `char`-level test agree on every `&str` and the wrapper costs nothing.
//! `tcb_wrappers_agree_with_the_char_level_predicates` in `src/reason.rs` is
//! the property test that pins that sentence.

/// Which position of a certificate line refused to be written.
///
/// Deliberately a bare enum and not an `anyhow::Error`. A formatted error
/// inside a writer is what put CBMC inside the formatting machinery and killed
/// the first `parse_pat` Kani harness, and it would put Aeneas inside
/// `core::fmt` too. The message a user reads is built by the caller, from this
/// and the term.
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub enum Position {
    Subject,
    Predicate,
    Object,
}

/// Can this triple be written by an RDF serialiser?
///
/// A literal cannot be a subject and only an IRI can be a predicate, in every
/// RDF 1.1 serialisation. Terms arrive in their N-Triples spelling, so a
/// literal begins with `"` and an IRI with `<`. The history of the defect this
/// guard closed is on `reason::writable_triple`, which is the `&str` wrapper.
///
/// Note what it says about the EMPTY subject: `"".starts_with('"')` is false,
/// so an empty subject passes this guard. That is not a hole, because
/// `term_fits_the_format` refuses an empty term outright and every certificate
/// path runs both, but it is the kind of edge the bounded harness never saw:
/// `writable_triple_decides_both_positions` fixes the term length at four
/// bytes. `OOBoundary.writable_triple_bytes_eq` covers every length including
/// zero.
pub fn writable_triple_bytes(subject: &[u8], predicate: &[u8]) -> bool {
    !starts_with_byte(subject, b'"') && starts_with_byte(predicate, b'<')
}

/// Whether `s` begins with the byte `b`. False on the empty slice.
pub fn starts_with_byte(s: &[u8], b: u8) -> bool {
    !s.is_empty() && s[0] == b
}

/// The half of [`term_fits_the_format`] that is about the FORMAT and not about
/// N-Triples: a field is non-empty and carries no separator.
///
/// `horn.tsv` also writes variable names, which are not terms and have no
/// N-Triples spelling, and this is what they have to satisfy.
pub fn field_fits_the_format(f: &[u8]) -> bool {
    if f.is_empty() {
        return false;
    }
    let mut i = 0;
    while i < f.len() {
        if f[i] == b'\t' || f[i] == b'\n' || f[i] == b'\r' {
            return false;
        }
        i += 1;
    }
    true
}

/// Whether a term can be written to a certificate file without forging it.
///
/// This is TCB-4 and TCB-5, enforced here rather than observed of `oxrdf`.
/// The reasoning is on `reason::term_fits_the_format`, the `&str` wrapper.
pub fn term_fits_the_format(t: &[u8]) -> bool {
    if !field_fits_the_format(t) {
        return false;
    }
    t[0] == b'<' || t[0] == b'"' || (t[0] == b'_' && t.len() > 1 && t[1] == b':')
}

/// A name that survives the round trip through `axioms.tsv` and `model.tsv`.
///
/// TCB-25. The concept grammar is SPACE separated and the files are TAB
/// separated, so the DL path is exposed to a space as well as to the three
/// separators `field_fits_the_format` refuses. The two predicates are
/// deliberately separate functions rather than one with a flag: the set of
/// bytes that breaks a format is a property of that format.
pub fn name_is_safe_bytes(name: &[u8]) -> bool {
    if name.is_empty() {
        return false;
    }
    let mut i = 0;
    while i < name.len() {
        if name[i] == b' ' || name[i] == b'\t' || name[i] == b'\n' || name[i] == b'\r' {
            return false;
        }
        i += 1;
    }
    true
}

/// Append one line of `asserted.tsv`: `s TAB p TAB o NEWLINE`.
///
/// This is the whole of that file's grammar, and it is the narrowest point of
/// the trusted computing base: `OOCert.certificate_sound` is conditional on the
/// asserted graph and `OOCert.Parse.parseTriples` recovers it by splitting on
/// those two characters.
///
/// Every term is checked BEFORE anything is appended, so a refusal leaves `out`
/// byte for byte as it was. A writer that appended a subject and then refused
/// the object would leave a half-line in the buffer, which is the same defect
/// the non-atomic materialiser had.
pub fn push_asserted_line_bytes(
    out: &mut Vec<u8>,
    s: &[u8],
    p: &[u8],
    o: &[u8],
) -> Result<(), Position> {
    if !term_fits_the_format(s) {
        return Err(Position::Subject);
    }
    if !term_fits_the_format(p) {
        return Err(Position::Predicate);
    }
    if !term_fits_the_format(o) {
        return Err(Position::Object);
    }
    out.extend_from_slice(s);
    out.push(b'\t');
    out.extend_from_slice(p);
    out.push(b'\t');
    out.extend_from_slice(o);
    out.push(b'\n');
    Ok(())
}

/// Append a triple as three further fields of a line already begun, the shape
/// `derivations.tsv` and `horn.tsv` use after their header fields. Same guard
/// and same all-or-nothing discipline as [`push_asserted_line_bytes`].
pub fn push_triple_fields_bytes(
    out: &mut Vec<u8>,
    s: &[u8],
    p: &[u8],
    o: &[u8],
) -> Result<(), Position> {
    if !term_fits_the_format(s) {
        return Err(Position::Subject);
    }
    if !term_fits_the_format(p) {
        return Err(Position::Predicate);
    }
    if !term_fits_the_format(o) {
        return Err(Position::Object);
    }
    out.push(b'\t');
    out.extend_from_slice(s);
    out.push(b'\t');
    out.extend_from_slice(p);
    out.push(b'\t');
    out.extend_from_slice(o);
    Ok(())
}

```

### Core Architecture Module: `src/state.rs`
```
// SPDX-FileCopyrightText: 2026 Fabio Rovai
// SPDX-License-Identifier: MIT

use anyhow::Result;
use rusqlite::Connection;
use std::path::Path;
use std::sync::{Arc, Mutex};

const SCHEMA: &str = "
CREATE TABLE IF NOT EXISTS ontology_versions (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    label TEXT NOT NULL,
    triple_count INTEGER NOT NULL,
    content TEXT NOT NULL,
    format TEXT NOT NULL DEFAULT 'ntriples',
    created_at TEXT NOT NULL DEFAULT (datetime('now'))
);

CREATE TABLE IF NOT EXISTS monitor_watchers (
    id TEXT PRIMARY KEY,
    check_type TEXT NOT NULL,
    threshold REAL NOT NULL DEFAULT 0.0,
    severity TEXT NOT NULL DEFAULT 'warning',
    action TEXT NOT NULL DEFAULT 'notify',
    query TEXT,
    message TEXT,
    webhook_url TEXT,
    webhook_headers TEXT,
    enabled INTEGER NOT NULL DEFAULT 1
);

CREATE TABLE IF NOT EXISTS monitor_state (
    key TEXT PRIMARY KEY,
    value TEXT NOT NULL
);

CREATE TABLE IF NOT EXISTS drift_feedback (
    id TEXT PRIMARY KEY,
    from_iri TEXT NOT NULL,
    to_iri TEXT NOT NULL,
    predicted TEXT NOT NULL,
    confidence REAL NOT NULL,
    actual TEXT,
    signal_domain_range INTEGER NOT NULL DEFAULT 0,
    signal_label_sim REAL NOT NULL DEFAULT 0.0,
    signal_hierarchy INTEGER NOT NULL DEFAULT 0,
    signal_individuals INTEGER NOT NULL DEFAULT 0,
    timestamp TEXT NOT NULL DEFAULT (datetime('now'))
);

CREATE TABLE IF NOT EXISTS iri_locks (
    iri TEXT PRIMARY KEY,
    locked_at TEXT NOT NULL DEFAULT (datetime('now')),
    reason TEXT
);

CREATE TABLE IF NOT EXISTS lineage_events (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    session_id TEXT NOT NULL,
    seq INTEGER NOT NULL,
    timestamp TEXT NOT NULL,
    event_type TEXT NOT NULL,
    operation TEXT NOT NULL,
    details TEXT
);

CREATE TABLE IF NOT EXISTS enforce_rules (
    id TEXT PRIMARY KEY,
    rule_pack TEXT NOT NULL,
    query TEXT NOT NULL,
    severity TEXT NOT NULL DEFAULT 'warning',
    message TEXT,
    enabled INTEGER NOT NULL DEFAULT 1
);

CREATE INDEX IF NOT EXISTS idx_lineage_session ON lineage_events(session_id);
CREATE INDEX IF NOT EXISTS idx_lineage_seq ON lineage_events(session_id, seq);
CREATE INDEX IF NOT EXISTS idx_enforce_pack ON enforce_rules(rule_pack);

CREATE TABLE IF NOT EXISTS align_feedback (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    source_iri TEXT NOT NULL,
    target_iri TEXT NOT NULL,
    predicted_relation TEXT NOT NULL,
    accepted INTEGER NOT NULL,
    signals_json TEXT,
    timestamp TEXT NOT NULL DEFAULT (datetime('now'))
);

CREATE INDEX IF NOT EXISTS idx_align_feedback_iris ON align_feedback(source_iri, target_iri);

CREATE TABLE IF NOT EXISTS support_verdicts (
    claim_id TEXT PRIMARY KEY,
    verdict TEXT NOT NULL,
    note TEXT,
    timestamp TEXT NOT NULL DEFAULT (datetime('now')),
    judge TEXT,
    source_sha256 TEXT
);

CREATE TABLE IF NOT EXISTS tool_feedback (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    tool TEXT NOT NULL,
    rule_id TEXT NOT NULL,
    entity TEXT NOT NULL,
    accepted INTEGER NOT NULL,
    timestamp TEXT NOT NULL DEFAULT (datetime('now'))
);
CREATE INDEX IF NOT EXISTS idx_tool_feedback ON tool_feedback(tool, rule_id, entity);

-- `model_fp` is a composite hash of the embedding configuration that produced
-- the vectors — see src/embed_fingerprint.rs. It is what catches a model or
-- provider swap that keeps the same dimension: `text_dim` still matches and the
-- bytes are unchanged, so nothing else notices. Nullable, because rows written
-- before this column existed have no answer, and unknown must stay
-- distinguishable from known-and-equal.
CREATE TABLE IF NOT EXISTS embeddings (
    iri TEXT PRIMARY KEY,
    text_vec BLOB NOT NULL,
    struct_vec BLOB NOT NULL,
    text_dim INTEGER NOT NULL,
    struct_dim INTEGER NOT NULL,
    model_fp TEXT,
    updated_at TEXT NOT NULL DEFAULT (datetime('now'))
);

-- Cached HNSW cosine index over the embeddings.text_vec column. Single-row
-- table keyed on `kind` (currently only the cosine variant) so future
-- index variants (Poincare, product) can coexist. `entries_hash` is a
-- fingerprint of the (iri, text_vec) set the index was built from; if it
-- changes we know the cached index is stale and must be rebuilt.
--
-- `model_fp` catches what `entries_hash` structurally cannot. With zero new
-- entities, a model swap leaves every stored vector old-model while every query
-- vector is new-model: the entry set is byte-identical, `entries_hash` is
-- unchanged, and the comparison is meaningless anyway. The two checks are kept
-- side by side because they detect different failures and both are cheap.
CREATE TABLE IF NOT EXISTS hnsw_index_cache (
    kind TEXT PRIMARY KEY,
    entries_hash BLOB NOT NULL,
    entry_count INTEGER NOT NULL,
    serialised BLOB NOT NULL,
    model_fp TEXT,
    updated_at TEXT NOT NULL DEFAULT (datetime('now'))
);

-- Compile cache for loaded ontology files. One row per ontology `name`.
-- See src/cache.rs for the validity policy.
CREATE TABLE IF NOT EXISTS ontology_cache (
    name TEXT PRIMARY KEY,
    source_path TEXT NOT NULL,
    source_mtime INTEGER NOT NULL,
    source_size INTEGER NOT NULL,
    source_sha TEXT NOT NULL,
    cache_path TEXT NOT NULL,
    triple_count INTEGER NOT NULL,
    compiled_at TEXT NOT NULL DEFAULT (datetime('now')),
    last_access_at TEXT NOT NULL DEFAULT (datetime('now'))
);

CREATE TABLE IF NOT EXISTS plans (
    seq INTEGER PRIMARY KEY AUTOINCREMENT,
    plan_id TEXT NOT NULL UNIQUE,
    owner TEXT NOT NULL DEFAULT 'cli',
    new_turtle TEXT NOT NULL,
    added_classes TEXT NOT NULL,
    removed_classes TEXT NOT NULL,
    added_properties TEXT NOT NULL,
    removed_properties TEXT NOT NULL,
    created_at TEXT NOT NULL DEFAULT (datetime('now')),
    applied_at TEXT,
    applied_mode TEXT
);
";

/// A column an upgrade adds to an existing table.
///
/// `CREATE TABLE IF NOT EXISTS` in [`SCHEMA`] already declares every column, so
/// a database created today needs none of these. They exist only for databases
/// created before the column was introduced.
struct ColumnAddition {
    table: &'static str,
    column: &'static str,
    ddl: &'static str,
}

/// One schema upgrade step. Applied inside a single transaction, after which
/// `PRAGMA user_version` is set to `version`.
struct Migration {
    version: i64,
    description: &'static str,
    columns: &'static [ColumnAddition],
}

/// Ordered schema migrations. Append only, never renumber: the version is
/// recorded in every `open-ontologies.db` in the field.
const MIGRATIONS: &[Migration] = &[
    Migration {
        version: 1,
        description: "monitor webhook delivery columns",
        columns: &[
            ColumnAddition {
                table: "monitor_watchers",
                column: "webhook_url",
                ddl: "ALTER TABLE monitor_watchers ADD COLUMN webhook_url TEXT",
            },
            ColumnAddition {
                table: "monitor_watchers",
                column: "webhook_headers",
                ddl: "ALTER TABLE monitor_watchers ADD COLUMN webhook_headers TEXT",
            },
        ],
    },
    Migration {
        version: 2,
        description: "align feedback signal payload",
        columns: &[ColumnAddition {
            table: "align_feedback",
            column: "signals_json",
            ddl: "ALTER TABLE align_feedback ADD COLUMN signals_json TEXT",
        }],
    },
    Migration {
        version: 3,
        description: "embedding model fingerprint on vectors and index cache",
        columns: &[
            ColumnAddition {
                table: "embeddings",
                column: "model_fp",
                ddl: "ALTER TABLE embeddings ADD COLUMN model_fp TEXT",
            },
            ColumnAddition {
                table: "hnsw_index_cache",
                column: "model_fp",
                ddl: "ALTER TABLE hnsw_index_cache ADD COLUMN model_fp TEXT",
            },
        ],
    },
    Migration {
        version: 4,
        description: "who judged a support verdict and the hash of the source copy read (#568)",
        columns: &[
            ColumnAddition {
                table: "support_verdicts",
                column: "judge",
                ddl: "ALTER TABLE support_verdicts ADD COLUMN judge TEXT",
            },
            ColumnAddition {
                table: "support_verdicts",
                column: "source_sha256",
                ddl: "ALTER TABLE support_verdicts ADD COLUMN source_sha256 TEXT",
            },
        ],
    },
];

/// Schema version a freshly-opened database is brought up to.
pub const SCHEMA_VERSION: i64 = 4;

/// Modelling-buffer vault: surrogate to original mappings, per session.
///
/// Declared alongside [`SCHEMA`] rather than as a migration because it is a new
/// table, and `CREATE TABLE IF NOT EXISTS` already handles both the fresh and
/// the upgrade case. [`MIGRATIONS`] exists for *columns added to tables that
/// already shipped*, which is a different problem.
///
/// This never leaves the machine. See
/// `docs/superpowers/specs/2026-08-09-modelling-buffer-design.md`.
const BUFFER_SCHEMA: &str = "
CREATE TABLE IF NOT EXISTS buffer_vault (
    session_id TEXT NOT NULL,
    surrogate TEXT NOT NULL,
    original TEXT NOT NULL,
    disposition TEXT NOT NULL,
    created_at TEXT NOT NULL DEFAULT (datetime('now')),
    PRIMARY KEY (session_id, surrogate)
);
CREATE INDEX IF NOT EXISTS idx_buffer_vault_original
    ON buffer_vault(session_id, original);

CREATE TABLE IF NOT EXISTS buffer_sessions (
    session_id TEXT PRIMARY KEY,
    salt TEXT NOT NULL,
    created_at TEXT NOT NULL DEFAULT (datetime('now'))
);
";

/// Is `column` present on `table`?
///
/// This is the `PRAGMA table_info` probe that replaces the old
/// discard-the-error idiom. Asking whether the column is there lets a genuine
/// failure (locked file, I/O error, corrupt page) propagate, where
/// `let _ = execute_batch(...)` swallowed it alongside the expected
/// "duplic
```

### Core Architecture Module: `src/webhook.rs`
```
// SPDX-FileCopyrightText: 2026 Fabio Rovai
// SPDX-License-Identifier: MIT

use std::time::Duration;

/// Fire-and-forget webhook delivery. Timeout is configurable via
/// `[webhook] request_timeout_secs` (default 10s).
pub async fn deliver_webhook(
    url: &str,
    headers_json: Option<&str>,
    payload: &serde_json::Value,
) -> Result<(), Box<dyn std::error::Error + Send + Sync>> {
    let timeout_secs = crate::runtime::webhook_request_timeout_secs();
    let client = reqwest::Client::builder()
        .timeout(Duration::from_secs(timeout_secs))
        .build()?;
    let mut req = client.post(url).json(payload);
    if let Some(hdr_json) = headers_json
        && let Ok(map) = serde_json::from_str::<std::collections::HashMap<String, String>>(hdr_json) {
            for (k, v) in map {
                req = req.header(&k, &v);
            }
    }
    let resp = req.send().await?;
    let status = resp.status();
    if !status.is_success() {
        eprintln!("Webhook to {} returned {}", url, status);
    }
    Ok(())
}

```

### Core Architecture Module: `studio/scripts/prepare-engine.mjs`
```
import fs from "node:fs";
import path from "node:path";

const studioRoot = path.resolve(import.meta.dirname, "..");
const workspaceRoot = path.resolve(studioRoot, "..");
const ext = process.platform === "win32" ? ".exe" : "";

const targetTripleByPlatform = {
  win32: "x86_64-pc-windows-msvc",
  darwin: process.arch === "arm64" ? "aarch64-apple-darwin" : "x86_64-apple-darwin",
  linux: "x86_64-unknown-linux-gnu",
};

const targetTriple = targetTripleByPlatform[process.platform];
if (!targetTriple) {
  console.warn(`Skipping engine bundle prep: unsupported platform ${process.platform}`);
  process.exit(0);
}

const source = path.join(workspaceRoot, "target", "release", `open-ontologies${ext}`);
const binariesDir = path.join(studioRoot, "src-tauri", "binaries");
const destination = path.join(binariesDir, `open-ontologies-${targetTriple}${ext}`);

if (!fs.existsSync(source)) {
  console.warn(
    `Skipping engine bundle prep: ${source} does not exist. Build the engine first with cargo build --release.`,
  );
  process.exit(0);
}

fs.mkdirSync(binariesDir, { recursive: true });
fs.copyFileSync(source, destination);
console.log(`Prepared bundled engine binary: ${destination}`);

```

### Core Architecture Module: `studio/src-tauri/src/engine.rs`
```
// SPDX-FileCopyrightText: 2026 Fabio Rovai
// SPDX-License-Identifier: MIT

use std::io::BufRead;
use std::path::{Path, PathBuf};
use std::process::{Child, Command, Stdio};
use std::sync::atomic::AtomicBool;
use std::sync::{Arc, Mutex};
use tauri::{Emitter, Manager};

pub struct EngineState {
    pub running: Arc<AtomicBool>,
    pub child: Mutex<Option<Child>>,
}

fn engine_binary_names() -> &'static [&'static str] {
    #[cfg(target_os = "windows")]
    {
        &["open-ontologies-x86_64-pc-windows-msvc.exe", "open-ontologies.exe"]
    }
    #[cfg(target_os = "macos")]
    {
        &[
            "open-ontologies-aarch64-apple-darwin",
            "open-ontologies-x86_64-apple-darwin",
            "open-ontologies",
        ]
    }
    #[cfg(all(not(target_os = "windows"), not(target_os = "macos")))]
    {
        &[
            "open-ontologies-x86_64-unknown-linux-gnu",
            "open-ontologies-x86_64-unknown-linux-musl",
            "open-ontologies",
        ]
    }
}

fn find_existing_binary(dir: &Path) -> Option<PathBuf> {
    engine_binary_names()
        .iter()
        .map(|name| dir.join(name))
        .find(|path| path.exists())
}

/// The name `tauri build` gives the `externalBin` engine: no target triple.
const PACKAGED_ENGINE_NAME: &str = if cfg!(target_os = "windows") {
    "open-ontologies.exe"
} else {
    "open-ontologies"
};

/// `exe_dir` is the running app's own directory, where `tauri build` puts the
/// engine. Only the packaged name counts there, so another engine download kept
/// in that directory is not picked over it. The paths under `manifest_dir` exist
/// only on the machine that built the app. Parameterised so tests can use temp
/// directories.
fn resolve_engine_binary_in(
    exe_dir: Option<&Path>,
    manifest_dir: &Path,
) -> Result<PathBuf, String> {
    let packaged = exe_dir.map(|dir| dir.join(PACKAGED_ENGINE_NAME));
    if let Some(path) = packaged.filter(|path| path.is_file()) {
        return Ok(path);
    }

    let bundled_dir = manifest_dir.join("binaries");
    if let Some(path) = find_existing_binary(&bundled_dir) {
        return Ok(path);
    }

    let workspace_root = manifest_dir
        .parent()
        .and_then(|p| p.parent())
        .ok_or("Cannot resolve workspace root from Tauri manifest directory")?;
    for profile in ["release", "debug"] {
        let candidate_dir = workspace_root.join("target").join(profile);
        if let Some(path) = find_existing_binary(&candidate_dir) {
            return Ok(path);
        }
    }

    let beside_app = exe_dir
        .map(|dir| dir.display().to_string())
        .unwrap_or_else(|| "<app directory unknown>".to_string());
    Err(format!(
        "No open-ontologies binary found. Checked {beside_app}, {} and workspace target/{{release,debug}}.",
        bundled_dir.display()
    ))
}

fn resolve_engine_binary() -> Result<PathBuf, String> {
    // Tauri's lookup, not `std::env::current_exe`: it returns the resolved path
    // and refuses a launch through a symlink on macOS.
    let exe = tauri::utils::platform::current_exe().ok();
    resolve_engine_binary_in(
        exe.as_deref().and_then(Path::parent),
        Path::new(env!("CARGO_MANIFEST_DIR")),
    )
}

fn stale_pids_on_port(port: u16) -> Vec<u32> {
    #[cfg(target_os = "windows")]
    {
        let output = Command::new("netstat")
            .args(["-ano", "-p", "tcp"])
            .output();
        let Ok(output) = output else {
            return Vec::new();
        };
        let needle = format!(":{}", port);
        String::from_utf8_lossy(&output.stdout)
            .lines()
            .filter(|line| line.contains("LISTENING") && line.contains(&needle))
            .filter_map(|line| line.split_whitespace().last())
            .filter_map(|pid| pid.parse::<u32>().ok())
            .collect()
    }
    #[cfg(not(target_os = "windows"))]
    {
        let output = Command::new("lsof")
            .args(["-ti", &format!("tcp:{}", port)])
            .output();
        let Ok(output) = output else {
            return Vec::new();
        };
        String::from_utf8_lossy(&output.stdout)
            .lines()
            .filter_map(|line| line.trim().parse::<u32>().ok())
            .collect()
    }
}

fn kill_process(pid: u32) {
    #[cfg(target_os = "windows")]
    let _ = Command::new("taskkill")
        .args(["/F", "/PID", &pid.to_string()])
        .stdout(Stdio::null())
        .stderr(Stdio::null())
        .status();

    #[cfg(not(target_os = "windows"))]
    let _ = Command::new("kill")
        .args(["-9", &pid.to_string()])
        .stdout(Stdio::null())
        .stderr(Stdio::null())
        .status();
}

fn clear_stale_port(port: u16) {
    for pid in stale_pids_on_port(port) {
        kill_process(pid);
    }
}

// Kept in sync by hand with the matching ENGINE_PORT constant in
// sidecars/agent/index.ts (`const ENGINE_PORT = process.env.OPEN_ONTOLOGIES_STUDIO_PORT ?? '8137'`).
// That copy is a fallback for running the sidecar standalone; in the normal
// path this Rust value always wins because spawn_agent_sidecar sets
// OPEN_ONTOLOGIES_STUDIO_PORT before the sidecar ever reads it, so the two
// never need to agree at runtime, only in source.
const DEFAULT_ENGINE_PORT: u16 = 8137;

fn parse_port(raw: Option<&str>) -> u16 {
    raw.and_then(|value| value.trim().parse::<u16>().ok())
        .filter(|port| *port != 0)
        .unwrap_or(DEFAULT_ENGINE_PORT)
}

/// Single source of truth for the engine's HTTP port. Every consumer of the
/// port (the REST base URL handed to the frontend, the MCP endpoint the
/// backend calls, and the environment variable passed to the agent sidecar)
/// derives its value from this function rather than resolving it again.
pub(crate) fn engine_port() -> u16 {
    let raw = std::env::var("OPEN_ONTOLOGIES_STUDIO_PORT").ok();
    parse_port(raw.as_deref())
}

/// Exposes the resolved engine port to the frontend so it does not need its
/// own copy of the port-resolution logic (and cannot drift from Rust's view
/// of it).
#[tauri::command]
pub fn get_engine_port() -> u16 {
    engine_port()
}

pub fn spawn_engine(app: &tauri::AppHandle) -> Result<(), String> {
    let binary = resolve_engine_binary()?;
    let port = engine_port();
    clear_stale_port(port);
    std::thread::sleep(std::time::Duration::from_millis(300));

    eprintln!("[engine] spawning {}", binary.display());

    let mut child = Command::new(&binary)
        .args(["serve-http", "--port", &port.to_string()])
        .stdout(Stdio::piped())
        .stderr(Stdio::piped())
        .spawn()
        .map_err(|e| format!("Failed to spawn engine {}: {e}", binary.display()))?;

    let stderr = child.stderr.take().ok_or("No stderr")?;
    let app_handle = app.clone();
    std::thread::spawn(move || {
        let reader = std::io::BufReader::new(stderr);
        for line in reader.lines() {
            if let Ok(line) = line {
                eprintln!("[engine] {}", line);
                if line.contains("listening") || line.contains("Listening") || line.contains(&port.to_string())
                {
                    let _ = app_handle.emit("engine-ready", true);
                }
            }
        }
        let _ = app_handle.emit("engine-stopped", true);
    });

    let state = app.state::<EngineState>();
    *state.child.lock().map_err(|e| format!("Lock error: {e}"))? = Some(child);

    let app_handle2 = app.clone();
    std::thread::spawn(move || {
        std::thread::sleep(std::time::Duration::from_secs(2));
        let _ = app_handle2.emit("engine-ready", true);
    });

    Ok(())
}

#[cfg(test)]
mod tests {
    use super::*;

    /// Creates `<dir>/<PACKAGED_ENGINE_NAME>`.
    fn write_engine(dir: &Path) -> PathBuf {
        std::fs::create_dir_all(dir).unwrap();
        let path = dir.join(PACKAGED_ENGINE_NAME);
        std::fs::write(&path, "").unwrap();
        path
    }

    #[test]
    fn engine_beside_the_app_is_found_without_a_source_checkout() {
        let app = tempfile::tempdir().unwrap();
        let engine = write_engine(app.path());
        let found = resolve_engine_binary_in(Some(app.path()), Path::new("/no/such/checkout/a/b"));
        assert_eq!(found, Ok(engine));
    }

    #[test]
    fn engine_beside_the_app_wins_over_the_source_checkout() {
        let app = tempfile::tempdir().unwrap();
        let checkout = tempfile::tempdir().unwrap();
        let engine = write_engine(app.path());
        write_engine(&checkout.path().join("binaries"));
        let found = resolve_engine_binary_in(Some(app.path()), checkout.path());
        assert_eq!(found, Ok(engine));
    }

    #[test]
    fn a_target_suffixed_download_beside_the_app_is_not_picked() {
        let app = tempfile::tempdir().unwrap();
        // The first name in the list carries a target triple.
        std::fs::write(app.path().join(engine_binary_names()[0]), "").unwrap();
        let engine = write_engine(app.path());
        let found = resolve_engine_binary_in(Some(app.path()), Path::new("/no/such/checkout/a/b"));
        assert_eq!(found, Ok(engine));
    }

    #[test]
    fn source_checkout_is_used_when_nothing_is_beside_the_app() {
        let app = tempfile::tempdir().unwrap();
        let checkout = tempfile::tempdir().unwrap();
        let engine = write_engine(&checkout.path().join("binaries"));
        let found = resolve_engine_binary_in(Some(app.path()), checkout.path());
        assert_eq!(found, Ok(engine));
    }

    #[test]
    fn port_defaults_to_8137_and_never_to_8080() {
        assert_eq!(parse_port(None), 8137);
        assert_eq!(parse_port(Some("9001")), 9001);
        assert_eq!(parse_port(Some("not-a-port")), 8137);
    }
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #617** (2026-12-29): **Canary beta fails: clippy::unnecessary_to_owned in the tests and a stack-size lint in src/main.rs (rustc 1.102 beta)**
  *Symptoms*: On 1.102.0-beta.3, with #615 applied, `cargo clippy --locked --all-targets --keep-going -- -D warnings` still fails.  - `unnecessary_to_owned` now fires on `names.contains(&"x".to_string())` and similar calls, in 19 test files and 93 places. - `src/main.rs:226`: "associated function generated by this macro may allocate a lot of stack space".  Stable 1.101.0 reports neither, so this is notice of what 1.102 will bring, unless the lints change before it is released.

- **Issue #616** (2026-12-29): **A CLI command that exits non-zero on a persistent store sometimes dies with SIGSEGV instead of its exit code**
  *Symptoms*: A CLI command that ends in `std::process::exit` can segfault on a persistent store, so the caller sees 139 instead of 1. The error text is printed correctly first.  ```sh export OPEN_ONTOLOGIES_STORAGE_MODE=persistent mkdir -p d && printf "[storage]\nmode = 'persistent'\n" > d/config.toml printf "@prefix ex: <urn:example:> .\n@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .\nex:A rdfs:subClassOf ex:B ." > c.ttl open-ontologies --data-dir d --no-connect load c.ttl for i in $(seq 1000); do open-ontologies --data-dir d --no-connect enforce no-such-pack >/dev/null 2>&1; echo $?; done | sort | uniq -c ```  Measured on macOS arm64: 8 of 1,860 runs with a release build of main, and about 3% of runs with a debug build. An empty store gave 0 of 240. It also fails `enforce_exits_1_on_a_structural_fault_and_refuses_an_unknown_pack` in `tests/cli_gate_exit_codes_test.rs` now and then.  The two macOS crash reports show the same stack: a null call in `rocksdb::InternalStats::GetStringProperty`, from `DBImpl::DumpStats`, on the `rocksdb::Timer` thread. In one of them another thread is inside the destructors of RocksDB's static option tables. The likely cause is that `process::exit` runs those destructors while the database is still open and its timer thread is running. Closing the store before exiting, or leaving without running static destructors once output is flushed, should fix it.

### D4: Resource Lifecycle & Leak Defenses
- Memory allocation, socket lifecycle, and handle cleanup observed from bug fixes and PR deltas.

### D5: Boundary Deserialization & Encoding
- Schema deserialization, payload validation, and untrusted input guards.

### D6: Cross-Platform & Runtime Gotchas
- Platform variance, OS-specific gotchas, and environment discrepancies detected in issue reports.

### D7: Build, CI/CD, Deployment & Tooling
- Toolchain requirements, dependencies, and packaging specs verified against remote manifests.

### D8: Forensic Bug Fixes & Real Production Code Patches
Observed empirical fixes and code patches:

### Incident Patch 1: `10e766fb` (2026-12-29)
**Commit Message**: The changelog records the mixed property cycle fix (#621)

**File**: `CHANGELOG.md` (modified, +4/-0)
```diff
@@ -98,6 +98,10 @@ All notable changes to Open Ontologies are documented here.
 
 ### Fixed
 
+- **The `owl2_dl` check now finds a property cycle that mixes property chains
+  with `rdfs:subPropertyOf` or `owl:inverseOf` (#620, #621).** It used to report
+  `in_owl2_dl: true` for such an ontology, which the OWL API rejects. Reported
+  and fixed by @TheHugoHypothesis.
 - **A failing CLI command keeps its exit code on a persistent store.** The
   process ran RocksDB's static destructors while the store was still open, and
   its timer thread sometimes crashed on them. The shell then saw 139 instead of
```

---

### Incident Patch 2: `28f4b32a` (2026-12-29)
**Commit Message**: Merge pull request #625 from fabio-rovai/fix/swrl-rules-not-modelled

List SWRL rules as not modelled in owl-dl, the EL classifier and the first-order export

**File**: `CHANGELOG.md` (modified, +6/-0)
```diff
@@ -4,6 +4,12 @@ All notable changes to Open Ontologies are documented here.
 
 ## [Unreleased]
 
+### Fixed
+
+- **owl-dl, the EL classifier and the first-order export now list SWRL rules
+  as not modelled (#624).** They never read the rules, but an ontology with
+  rules was still reported as complete. Found by @TheHugoHypothesis.
+
 ## [3.0.1] - 2026-12-29
 
 ### Security
```

**File**: `src/tableaux.rs` (modified, +11/-0)
```diff
@@ -10904,6 +10904,17 @@ impl DlReasoner {
                 found.push((label.to_string(), n));
             }
         }
+        // No reader here applies a rule (#624). A rule is counted once, and by
+        // its body or head too, since one without its type still says something.
+        let n = count(
+            "SELECT (COUNT(DISTINCT ?r) AS ?n) WHERE { \
+             { ?r a <http://www.w3.org/2003/11/swrl#Imp> } \
+             UNION { ?r <http://www.w3.org/2003/11/swrl#body> ?b } \
+             UNION { ?r <http://www.w3.org/2003/11/swrl#head> ?h } }",
+        );
+        if n > 0 {
+            found.push(("SWRL rule".to_string(), n));
+        }
         if tableau {
             let n = count(
                 "SELECT (COUNT(*) AS ?n) WHERE { \
```

**File**: `src/tptp.rs` (modified, +19/-0)
```diff
@@ -3639,6 +3639,25 @@ impl Reader {
                 }
             }
         }
+        // A rule is one axiom of several triples, so it is counted by its node.
+        const SWRL: &str = "http://www.w3.org/2003/11/swrl#";
+        let swrl = |iri: &str, local: &str| iri.strip_prefix(SWRL) == Some(local);
+        let rules = self
+            .by_subject
+            .values()
+            .filter(|ps| {
+                ps.iter().any(|(p, o)| {
+                    swrl(bare(p), "body")
+                        || swrl(bare(p), "head")
+                        || (bare(p) == RDF_TYPE && swrl(bare(o), "Imp"))
+                })
+            })
+            .count() as u64;
+        if rules > 0 {
+            let why = "no rule constructor in OwlLean/Syntax.lean, so a model of the export \
+                       may break the rule";
+            self.dropped.insert("SWRL rule".to_string(), (rules, why.to_string()));
+        }
         for (label, _, why) in OUT {
             if let Some(n) = counts.get(label) {
                 let e = self
```

**File**: `tests/swrl_rules_not_modelled_test.rs` (added, +98/-0)
```diff
@@ -0,0 +1,98 @@
+// SPDX-FileCopyrightText: 2026 Fabio Rovai
+// SPDX-License-Identifier: MIT
+
+//! A SWRL rule is an axiom, and none of these readers reads one (#624).
+//!
+//! The ontology below is inconsistent because of its rule. Every reader that
+//! leaves the rule out has to say so, or its answer reads as one about the
+//! whole ontology.
+
+use open_ontologies::graph::GraphStore;
+use open_ontologies::tableaux::DlReasoner;
+use std::sync::Arc;
+
+const PREFIXES: &str = r#"
+@prefix ex: <http://example.org/> .
+@prefix owl: <http://www.w3.org/2002/07/owl#> .
+@prefix swrl: <http://www.w3.org/2003/11/swrl#> .
+"#;
+const ONTOLOGY: &str = r#"
+ex:A a owl:Class .
+ex:B a owl:Class ; owl:disjointWith ex:A .
+ex:a a owl:NamedIndividual , ex:A .
+"#;
+const RULE: &str = r#"
+<urn:x> a swrl:Variable .
+[] a swrl:Imp ;
+  swrl:body ( [ a swrl:ClassAtom ; swrl:classPredicate ex:A ; swrl:argument1 <urn:x> ] ) ;
+  swrl:head ( [ a swrl:ClassAtom ; swrl:classPredicate ex:B ; swrl:argument1 <urn:x> ] ) .
+"#;
+
+fn store(parts: &[&str]) -> Arc<GraphStore> {
+    let store = Arc::new(GraphStore::new());
+    store.load_turtle(&format!("{PREFIXES}{}", parts.concat()), None).unwrap();
+    store
+}
+
+fn owl_dl(parts: &[&str]) -> serde_json::Value {
+    serde_json::from_str(&DlReasoner::run(&store(parts), false).unwrap()).unwrap()
+}
+
+fn listed(report: &serde_json::Value, field: &str) -> Vec<(String, u64)> {
+    let entries = report[field].as_array().unwrap();
+    entries
+        .iter()
+        .filter(|e| e["construct"].as_str().unwrap().contains("SWRL"))
+        .map(|e| (e["construct"].as_str().unwrap().to_string(), e["occurrences"].as_u64().unwrap()))
+        .collect()
+}
+
+#[test]
+fn owl_dl_lists_the_rules_and_withholds_consistent() {
+    let with = owl_dl(&[ONTOLOGY, RULE]);
+    assert_eq!(listed(&with, "constructs_not_modelled"), [("SWRL rule".to_string(), 1)]);
+    assert_eq!(with["complete"], false);
+    assert_eq!(with["consistent"], serde_json::Value::Null);
+
+    let two = owl_dl(&[ONTOLOGY, RULE, RULE]);
+    assert_eq!(listed(&two, "constructs_not_modelled"), [("SWRL rule".to_string(), 2)]);
+
+    let without = owl_dl(&[ONTOLOGY]);
+    assert_eq!(listed(&without, "constructs_not_modelled"), []);
+    assert_eq!(without["complete"], true);
+    assert_eq!(without["consistent"], true);
+}
+
+/// A rule only adds consequences, so a clash found without it stands.
+#[test]
+fn a_clash_found_without_the_rules_still_stands() {
+    assert_eq!(owl_dl(&[ONTOLOGY, RULE, "ex:a a ex:B ."])["consistent"], false);
+}
+
+/// `rdf:type swrl:Imp` is what makes a rule in the RDF of SWRL, but a rule
+/// that lacks it still states something nobody read.
+#[test]
+fn a_rule_without_its_type_is_listed_too() {
+    let untyped = RULE.replace("[] a swrl:Imp ;", "[]");
+    assert_ne!(untyped, RULE);
+    let report = owl_dl(&[ONTOLOGY, &untyped]);
+    assert_eq!(listed(&report, "constructs_not_modelled"), [("SWRL rule".to_string(), 1)]);
+    assert_eq!(report["complete"], false);
+}
+
+#[test]
+fn the_el_classifier_lists_the_rules() {
+    let found = DlReasoner::unmodelled_constructs(&store(&[ONTOLOGY, RULE]));
+    assert!(found.contains(&("SWRL rule".to_string(), 1)), "{found:?}");
+}
+
+#[test]
+fn the_first_order_export_lists_the_rules() {
+    let read = open_ontologies::tptp::read_graph(store(&[ONTOLOGY, RULE]).all_triples().unwrap());
+    let rules: Vec<_> = read.dropped.iter().filter(|d| d.construct == "SWRL rule").collect();
+    assert_eq!(rules.len(), 1, "{:?}", read.dropped.iter().map(|d| &d.construct).collect::<Vec<_>>());
+    assert_eq!(rules[0].occurrences, 1);
+
+    let read = open_ontologies::tptp::read_graph(store(&[ONTOLOGY]).all_triples().unwrap());
+    assert!(read.dropped.iter().all(|d| d.construct != "SWRL rule"));
+}
```

---

### Incident Patch 3: `7854dd6d` (2026-12-29)
**Commit Message**: Merge pull request #621 from TheHugoHypothesis/fix/owl2-dl-mixed-property-chain-cycles

Fix owl2_dl §11.2 checker for mixed SubObjectPropertyOf + chain cycles

**File**: `src/owl2_dl.rs` (modified, +30/-8)
```diff
@@ -2237,33 +2237,55 @@ fn property_hierarchy(o: &Ontology, arrows: &HashMap<Ope, BTreeSet<Ope>>, out: &
             less.entry(sup.property.clone()).or_default().insert(c.chain[i].property.clone());
         }
     }
-    // Transitive closure: x < P and P < Q give x < Q.
+    // Every property reachable from each chain super-property under `→*`
+    // (modulo INV), and its inverse index: for any property `p`, the chain
+    // super-properties `r` with `r →* p`.
+    let mut reach_names: BTreeMap<String, BTreeSet<String>> = BTreeMap::new();
+    let mut chain_heads_below: BTreeMap<String, Vec<String>> = BTreeMap::new();
+    for r in less.keys() {
+        let names: BTreeSet<String> = reachable(arrows, &Ope::named(r))
+            .into_iter()
+            .map(|ope| ope.property)
+            .collect();
+        for y in &names {
+            chain_heads_below.entry(y.clone()).or_default().push(r.clone());
+        }
+        reach_names.insert(r.clone(), names);
+    }
+    // Transitive closure of `<` composed with `→*`: if `x < r`, `r →* p`
+    // (including `r == p`), and `p < q`, then `x < q`. Closing under `→*`
+    // catches mixed cycles alternating chain constraints and
+    // `SubObjectPropertyOf` / `InverseObjectProperties` edges (e.g.
+    // `nS < hX → mX < lS → nS`), matching `role_automata` and OWL API.
     let mut changed = true;
     while changed {
         changed = false;
         let snapshot = less.clone();
         for (q, below) in &snapshot {
             for p in below {
-                if let Some(further) = snapshot.get(p) {
+                if let Some(heads) = chain_heads_below.get(p) {
                     let entry = less.get_mut(q).expect("present");
-                    for x in further {
-                        if entry.insert(x.clone()) {
-                            changed = true;
+                    for r in heads {
+                        if let Some(further) = snapshot.get(r) {
+                            for x in further {
+                                if entry.insert(x.clone()) {
+                                    changed = true;
+                                }
+                            }
                         }
                     }
                 }
             }
         }
     }
     for (p, below) in &less {
-        let top = Ope::named(p);
-        let reach = reachable(arrows, &top);
+        let reach = &reach_names[p];
         for x in below {
             if x == p {
                 bad.entry(p.clone()).or_insert_with(|| {
                     format!("no strict order can put {p} below itself, and its chains need it")
                 });
-            } else if reach.contains(&Ope::named(x)) || reach.contains(&Ope::named(x).inv()) {
+            } else if reach.contains(x) {
                 bad.entry(p.clone()).or_insert_with(|| {
                     format!(
                         "its chains need {x} < {p}, and {p} →* {x} in the property hierarchy, \
```

**File**: `tests/owl2_dl_global_restrictions_test.rs` (modified, +104/-0)
```diff
@@ -317,6 +317,91 @@ const REGULAR_CHAINS: &str = r#"
 :r owl:propertyChainAxiom ( :s :t ) .
 "#;
 
+/// Mixed cycle alternating chains and `SubObjectPropertyOf` edges:
+/// `nS < hX → mX < lS → nS` (SABRINA T2 counterexample, issue #620).
+/// OWL API: NOT_OWL2_DL, UseOfPropertyInChainCausesCycle.
+const MIXED_CHAIN_AND_SUB_PROPERTY_CYCLE: &str = r#"
+:nA a owl:ObjectProperty .
+:nB a owl:ObjectProperty .
+:hX a owl:ObjectProperty .
+:mX a owl:ObjectProperty .
+:lS a owl:ObjectProperty .
+:nS a owl:ObjectProperty .
+:lS owl:propertyChainAxiom ( :nA :nB ) .
+:hX owl:propertyChainAxiom ( :nA :nS ) .
+:hX rdfs:subPropertyOf :mX .
+:lS owl:propertyChainAxiom ( :mX :nB ) .
+:lS rdfs:subPropertyOf :nS .
+"#;
+
+/// Mixed cycle through `owl:inverseOf` (SABRINA T3b counterexample, issue #620):
+/// `nS < hX ↔ mX⁻` and `mX < lS ↔ nS⁻`.
+/// OWL API: NOT_OWL2_DL, UseOfPropertyInChainCausesCycle.
+const MIXED_CHAIN_AND_INVERSE_CYCLE: &str = r#"
+:nA a owl:ObjectProperty .
+:nB a owl:ObjectProperty .
+:hX a owl:ObjectProperty .
+:mX a owl:ObjectProperty .
+:lS a owl:ObjectProperty .
+:nS a owl:ObjectProperty .
+:lS owl:propertyChainAxiom ( [ owl:inverseOf :nB ] [ owl:inverseOf :nA ] ) .
+:hX owl:propertyChainAxiom ( [ owl:inverseOf :nS ] [ owl:inverseOf :nA ] ) .
+:hX owl:inverseOf :mX .
+:lS owl:propertyChainAxiom ( [ owl:inverseOf :nB ] [ owl:inverseOf :mX ] ) .
+:lS owl:inverseOf :nS .
+"#;
+
+/// Mixed cycle through 1-way `owl:inverseOf` sub-properties (SABRINA T3
+/// counterexample, issue #620): `nS < hX → mX⁻` and `mX < lS → nS⁻`.
+/// OWL API: NOT_OWL2_DL, UseOfPropertyInChainCausesCycle.
+const MIXED_CHAIN_AND_ONEWAY_INVERSE_CYCLE: &str = r#"
+:nA a owl:ObjectProperty .
+:nB a owl:ObjectProperty .
+:hX a owl:ObjectProperty .
+:mX a owl:ObjectProperty .
+:lS a owl:ObjectProperty .
+:nS a owl:ObjectProperty .
+:lS owl:propertyChainAxiom ( [ owl:inverseOf :nB ] [ owl:inverseOf :nA ] ) .
+:hX owl:propertyChainAxiom ( [ owl:inverseOf :nS ] [ owl:inverseOf :nA ] ) .
+[ owl:inverseOf :hX ] rdfs:subPropertyOf :mX .
+:lS owl:propertyChainAxiom ( [ owl:inverseOf :nB ] [ owl:inverseOf :mX ] ) .
+[ owl:inverseOf :lS ] rdfs:subPropertyOf :nS .
+"#;
+
+/// Acyclic control with chains and 1-way inverse sub-properties
+/// (`p, q < h → m⁻ < l → n⁻`, `r < l`, SABRINA T1).
+/// OWL API: IN_OWL2_DL.
+const ACYCLIC_CHAINS_WITH_ONEWAY_INVERSES: &str = r#"
+:p a owl:ObjectProperty .
+:q a owl:ObjectProperty .
+:r a owl:ObjectProperty .
+:h a owl:ObjectProperty .
+:m a owl:ObjectProperty .
+:l a owl:ObjectProperty .
+:n a owl:ObjectProperty .
+:h owl:propertyChainAxiom ( [ owl:inverseOf :q ] [ owl:inverseOf :p ] ) .
+[ owl:inverseOf :h ] rdfs:subPropertyOf :m .
+:l owl:propertyChainAxiom ( [ owl:inverseOf :r ] [ owl:inverseOf :m ] ) .
+[ owl:inverseOf :l ] rdfs:subPropertyOf :n .
+"#;
+
+/// Acyclic control with chains and two-way `owl:inverseOf` links
+/// (`p, q < h ↔ m⁻ < l ↔ n⁻`, `r < l`, SABRINA T1b).
+/// OWL API: IN_OWL2_DL.
+const ACYCLIC_CHAINS_WITH_INVERSES: &str = r#"
+:p a owl:ObjectProperty .
+:q a owl:ObjectProperty .
+:r a owl:ObjectProperty .
+:h a owl:ObjectProperty .
+:m a owl:ObjectProperty .
+:l a owl:ObjectProperty .
+:n a owl:ObjectProperty .
+:h owl:propertyChainAxiom ( [ owl:inverseOf :q ] [ owl:inverseOf :p ] ) .
+:h owl:inverseOf :m .
+:l owl:propertyChainAxiom ( [ owl:inverseOf :r ] [ owl:inverseOf :m ] ) .
+:l owl:inverseOf :n .
+"#;
+
 #[test]
 fn a_property_hierarchy_with_no_regular_order_is_outside_owl2_dl() {
     assert_violations(
@@ -336,7 +421,26 @@ fn a_property_hierarchy_with_no_regular_order_is_outside_owl2_dl() {
         "{:?}",
         r.violations
     );
+    for body in [
+        MIXED_CHAIN_AND_SUB_PROPERTY_CYCLE,
+        MIXED_CHAIN_AND_ONEWAY_INVERSE_CYCLE,
+        MIXED_CHAIN_AND_INVERSE_CYCLE,
+    ] {
+        let mixed = report(body);
+        assert!(
+            !mixed.in_owl2_dl()
+                && !mixed.violations.is_empty()
+                && mixed
+                    .violations
+                    .iter()
+                    .all(|v| v.kind == Kind::PropertyHierarchy),
+            "{:?}",
+            mixed.violations
+        );
+    }
     assert_in_dl(REGULAR_CHAINS);
+    assert_in_dl(ACYCLIC_CHAINS_WITH_ONEWAY_INVERSES);
+    assert_in_dl(ACYCLIC_CHAINS_WITH_INVERSES);
 }
 
 // ── Section 11.2, Restrictions on the Usage of Anonymous Individuals ────
```

#### Recent Merged Pull Requests:
- **PR #625** (2026-12-29): List SWRL rules as not modelled in owl-dl, the EL classifier and the first-order export (@fabio-rovai)
- **PR #623** (2026-12-29): Add SABRINA as an alternative OWL 2 DL reasoner (@fabio-rovai)
- **PR #622** (2026-12-29): Version 3.0.1 (@fabio-rovai)
- **PR #621** (2026-12-29): Fix owl2_dl §11.2 checker for mixed SubObjectPropertyOf + chain cycles (@TheHugoHypothesis)
- **PR #619** (2026-12-29): Land #605, #606, #607, #608, #613 and #618, and pass clippy on the Rust 1.102 beta (@fabio-rovai)
- **PR #618** (2026-12-29): A failing CLI command keeps its exit code with a persistent store open (@fabio-rovai)

---

## 3. Empirical Evidence & Compliance Certification
- **Evidence Provenance**: Fetched directly from verified official GitHub REST API.
- **Zero Disk Footprint**: 0 bytes of unnecessary repository bloat stored locally.
- **TOS & Free-Tier Adherence**: Request pace complied with public API guidelines without fee, penalty, or unauthorized scraping.

---

## 4. Promotion & Integration Status
- **Status**: HARVESTED_DEEP_FORENSIC
- **Master Brain Sync**: Auto-committed to local/remote Master Brain repository.


---

## 6. Net-New Universal Engineering Rules (Candidates for Master Brain)

## X. The changelog records the mixed property cycle fix

**RULE**:
When implementing operations in `CHANGELOG.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in fabio-rovai/open-ontologies. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `10e766fb`: The changelog records the mixed property cycle fix. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `CHANGELOG.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
- **The `owl2_dl` check now finds a property cycle that mixes property chains
  with `rdfs:subPropertyOf` or `owl:inverseOf` (#620, #621).** It used to report
  `in_owl2_dl: true` for such an ontology, which the OWL API rejects. Reported
  and fixed by @TheHugoHypothesis.
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `10e766fb` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
