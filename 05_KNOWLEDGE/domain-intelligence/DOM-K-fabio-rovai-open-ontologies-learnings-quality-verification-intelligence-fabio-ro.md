# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: fabio-rovai-open-ontologies-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "fabio-rovai-open-ontologies-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-15T07:37:16.096Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-fabio-rovai-open-ontologies-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [fabio-rovai-open-ontologies-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-15T07:37:16.096Z`  
> **Learning ID**: `LEARN-EVO-fabio-rovai-open-ontologies-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), D (Research & Knowledge Intelligence), H (Technical Construction Intelligence), I (Content & Information Intelligence), B (Product Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 57%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from fabio-rovai-open-ontologies-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/fabio-rovai-open-ontologies-learnings.md`  
> **Source**: github ([https://github.com/fabio-rovai/open-ontologies](https://github.com/fabio-rovai/open-ontologies))  
> **Source Version**: `520c7ec9`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-15T07:37:03.104Z  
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
> **Harvest Timestamp**: 2026-12-15T07:37:03.099Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `fabio-rovai/open-ontologies`
- **Description**: Plan, apply and roll back changes to a production ontology, with a blast radius report and a proof an auditor can re-check.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md, Dockerfile
- **Stars / Engagement**: 3245 stars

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
"""

from __future__ import annotations

from dataclasses import dataclass
from pathlib import Path

import pyoxigraph as ox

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
        self.store = ox.Store()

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
        self.store.load(data.encode("utf-8"), format=resolve_format(fmt))
        return len(self.store)

    def load_path(self, path: str, fmt: str | None = None) -> int:
        p = Path(path)
        rdf_format = resolve_format(fmt) if fmt else ox.RdfFormat.from_extension(p.suffix.lstrip("."))
        if rdf_format is None:
            raise ValueError(f"cannot infer format from {path!r}; pass fmt explicitly")
        self.store.load(path=str(p), format=rdf_format)
        return len(self.store)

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
        self.store.clear()

    # ---- stats ------------------------------------------------------------
    def stats(self) -> dict[str, int]:
        return {
            "triples": len(self.store),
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
        """Run SPARQL. Returns a typed dict for SELECT / ASK / CONSTRUCT/DESCRIBE."""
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
        _dump(self.store, str(p), rdf_format)
        return str(p)

    def dump(self, fmt: str = "turtle") -> str:
        """Serialize the loaded store, using the default graph for triple formats."""
        out = _dump(self.store, None, resolve_format(fmt))
        return out.decode("utf-8") if isinstance(out, (bytes, bytearray)) else str(out)

    def dump_union(self) -> str:
        """Serialize the union of the default and named graphs as Turtle."""
        triples = self.store.query(
            "CONSTRUCT WHERE { ?s ?p ?o }", use_default_graph_as_union=True
        )
        return triples.serialize(format=ox.RdfFormat.TURTLE).decode("utf-8")

    @staticmethod
    def convert(data: str, from_fmt: str, to_fmt: str) -> str:
        tmp = ox.Store()
        tmp.load(data.encode("utf-8"), format=resolve_format(from_fmt))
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
        """Cheap structural hygiene checks: missing labels, domains, ranges."""
        missing_labels = self._terms(
            f"SELECT DISTINCT ?c WHERE {{ ?c a ?t VALUES ?t {{ <{OWL_CLASS}> <{RDFS_CLASS}> }} "
            "FILTER NOT EXISTS {{ ?c <http://www.w3.org/2000/01/rdf-schema#label> ?l }} }"
        )
        missing_domain = self._terms(
            f"SELECT DISTINCT ?p WHERE {{ ?p a ?t VALUES ?t {{ {_PROPERTY_VALUES} }} "
            "FILTER NOT EXISTS {{ ?p <http://www.w3.org/2000/01/rdf-schema#domain> ?d }} }"
        )
        missing_range = self._terms(
            f"SELECT DISTINCT ?p WHERE {{ ?p a ?t VALUES ?t {{ {_PROPERTY_VALUES} }} "
            "FILTER NOT EXISTS {{ ?p <http://www.w3.org/2000/01/rdf-schema#range> ?r }} }"
        )
        issues = (
            [{"rule": "missing-label", "term": t} for t in missing_labels]
            + [{"rule": "missing-domain", "te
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
    timestamp TEXT NOT NULL DEFAULT (datetime('now'))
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
];

/// Schema version a freshly-opened database is brought up to.
pub const SCHEMA_VERSION: i64 = 3;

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
/// "duplicate column name".
fn column_exists(conn: &Connection, table: &str, column: &str) -> Result<bool> {
    let mut stmt = conn.prepare(&format!("PRAGMA table_info({table})"))?;
    let mut rows = stmt.query([])?;
    while let Some(row) = rows.next()? {
        let name: String = row.get(1)?;
        if name == column {
            return Ok(true);
        }
    }
    Ok(false)
}

/// Add `plans.owner` to a database created before the column existed.
///
/// Not a [`MIGRATIONS`] entry, by that list's own rule: it exists for *columns
/// added to tables that already shipped*, and `plans` has never appeared in a
///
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
- **Issue #497** (2026-12-14): **SHACL-SPARQL: a comment before a sub-SELECT, or $currentShape on a blank shape, is skipped with an unexplained parse error**
  *Symptoms*: ### Steps to reproduce  `data.ttl`:  ```turtle @prefix ex: <http://ex.org/> . ex:a a ex:Person ; ex:name "A" . ex:b a ex:Person . ```  **1. A comment between a group's opening brace and a sub-SELECT.**  ```turtle @prefix sh: <http://www.w3.org/ns/shacl#> . @prefix ex: <http://ex.org/> . ex:Named a sh:NodeShape ; sh:targetClass ex:Person ;   sh:sparql [ sh:message "no name" ; sh:select """SELECT $this WHERE {      { # people        SELECT $this WHERE { $this a <http://ex.org/Person> }      }      FILTER NOT EXISTS { $this <http://ex.org/name> ?n }    }""" ] . ```  **2. `$currentShape` in a constraint on a blank property shape.**  ```turtle @prefix sh: <http://www.w3.org/ns/shacl#> . @prefix ex: <http://ex.org/> . ex:S a sh:NodeShape ; sh:targetClass ex:Person ;   sh:property [ sh:path ex:name ;     sh:sparql [ sh:message "flag" ; sh:select """SELECT $this WHERE { $this <http://ex.org/name> ?n . FILTER(bound($currentShape)) }""" ] ] . ```  ```bash printf "load data.ttl\nshacl shapes.ttl\n" | open-ontologies batch - --no-connect ```  ### Expected behavior  Both evaluate. Case 1 reports `ex:b`; case 2 reports `ex:a`.  ### Actual behavior  Both are `conforms: null` with one entry in `skipped_constraints` that gives a bare parse error: `error at 3:16: expected OPTIONAL` for case 1 and `error at 1:49: expected UNDEF` for case 2. Not a false clean, but the reason gives the author nothing to act on.  Without the comment, case 1 evaluates and reports `ex:b`. With the property shape nam

- **Issue #495** (2026-12-14): **SHACL-SPARQL: a blank focus node is not pre-bound inside a nested group, and the constraint passes**
  *Symptoms*: ### Steps to reproduce  `data.ttl`:  ```turtle @prefix ex: <http://ex.org/> . ex:iri a ex:Person ; ex:age 17 . [] a ex:Person ; ex:age 17 . ```  `shapes.ttl`:  ```turtle @prefix sh: <http://www.w3.org/ns/shacl#> . @prefix ex: <http://ex.org/> . ex:Adult a sh:NodeShape ;   sh:targetClass ex:Person ;   sh:sparql [     sh:message "under 18" ;     sh:select """       SELECT $this WHERE {         $this <http://ex.org/age> ?a .         { FILTER(bound($this)) }         FILTER(?a < 18)       }""" ] . ```  ```bash printf "load data.ttl\nshacl shapes.ttl\n" | open-ontologies batch - --no-connect ```  ### Expected behavior  Two violations, one per person. SHACL-SPARQL 5.6 pre-binds `$this` everywhere in the query, nested groups included.  ### Actual behavior  One violation, for `ex:iri`, and `skipped_constraints` is empty. With only the blank node in the data the run answers `conforms: true`.  An IRI focus node is pre-bound by injecting `VALUES ?this { <focus> }` into every group that mentions it, which reaches nested groups. A blank focus node cannot appear in `VALUES`, so it goes through `PreparedQuery::substitute_variable`, which binds the outer solution only. A nested group evaluated on its own never sees `$this`. Before the pre-binding work in #493 every focus node took the substitution path, so this is the part of that fix blank nodes do not get yet.  Related, not a false clean: a SPARQL-based custom constraint component (#492) with a blank focus node or a blank parameter value wr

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

### Incident Patch 1: `520c7ec9` (2026-12-14)
**Commit Message**: Merge pull request #499 from fabio-rovai/fix/dec14

Fix #494-#497: one digest minor, SHACL-SPARQL pre-binding by substitution, parse once

**File**: `CHANGELOG.md` (modified, +32/-22)
```diff
@@ -366,29 +366,39 @@ All notable changes to Open Ontologies are documented here.
 
 ### Fixed
 
-- **SHACL-SPARQL pre-binding is visible inside nested groups.**
-  `PreparedQuery::substitute_variable` only placed `$this` in the outer
-  solution, and a single `VALUES` at the outer group did not reach a nested
-  group's `FILTER bound($this)`. The `sh:sparql` path now adds a `VALUES`
-  clause to every group that mentions the pre-bound variable, for `$this` and
-  for `$shapesGraph`/`$currentShape`; `$shapesGraph` names a temporary graph
-  that carries the shapes triples next to the scoped data graph. The decision
-  is per focus node: an IRI focus node is pre-bound with `VALUES`, and a blank
-  focus node keeps the substitution path because a blank node cannot appear in
-  a `VALUES` clause.
-  `pre-binding-003`, `pre-binding-004`, `pre-binding-005` and
+- **SHACL-SPARQL pre-binding is visible inside nested groups, for blank
+  nodes as for IRIs.** Pre-binding is substitution into the parsed query
+  (`PreparedQuery::substitute_variable`), for `$this`, `$shapesGraph`,
+  `$currentShape` and a custom component's parameters. Upstream Oxigraph
+  planned a substituted query as if nothing were bound, so
+  `{ FILTER(bound($this)) }` folded to an empty group, and it refused a
+  variable the query did not project, such as `$currentShape` or a parameter
+  an ASK reads only in a `FILTER`. The pinned fork plans from the substituted
+  variables and projects such a variable for the evaluation. `$shapesGraph`
+  names a graph of a temporary store that carries the shapes triples beside
+  the scoped data. `pre-binding-003`, `pre-binding-004`, `pre-binding-005` and
   `shapesGraph-001` now PASS: the W3C suite moves from 80 PASS / 5 FAIL to
-  84 PASS / 1 FAIL.
-
-  Limits of `sh:sparql` pre-binding after this change: a blank-node focus node
-  is pre-bound by substitution, not by `VALUES`, so a nested group evaluated
-  on its own sees `$this` unbound and such a constraint can pass a blank focus
-  node (#495); `$currentShape` with a blank-node *shape* is not handled (the
-  shape node is only pre-bound as an IRI, and the suite does not exercise it;
-  #497); and `unsupported-sparql-002` — a
-  forbidden `VALUES ?any { true }` that should report `sht:Failure` instead of
-  being evaluated — remains the suite's one FAIL, in the unsupported-SPARQL
-  group this change does not address.
+  84 PASS / 1 FAIL. The one FAIL, `unsupported-sparql-002`, is a forbidden
+  `VALUES ?any { true }` that should report `sht:Failure` instead of being
+  evaluated, in the unsupported-SPARQL group this change does not address.
+
+- **Blank nodes and three more defects in the pre-binding above, before
+  release** (#495, #496, #497). For a while the validator wrote IRI terms into
+  the query text as `VALUES` clauses and substituted blank focus nodes only.
+  A blank focus node then passed a constraint that tests `$this` in a nested
+  group (#495). A blank `$currentShape`, a blank focus node or parameter value
+  in a custom component, and a comment between a group's brace and a
+  sub-SELECT each made the query unparseable, and the constraint was skipped
+  with a bare parse error (#497). Every focus node paid its own parse, and
+  every constraint that read `$shapesGraph` copied the whole in-scope store
+  (#496). Every term is now substituted, so a constraint is parsed once, and
+  the shapes-graph store is built once per run, in one transaction.
+
+- **A routine `cargo update` no longer breaks the build** (#494). The
+  Oxigraph fork declared md-5, sha1 and sha2 each as `">=0.10,<0.12"`, so
+  updating an unrelated crate moved sha2 to 0.11 while md-5 stayed on 0.10,
+  and spareval failed with E0277. The fork now puts all three on 0.11, which
+  its own lock already used, and which is the sha2 `rmcp` already pulls in.
 
 - **Five defects in the SHACL work above, found in review before release.**
   A custom component's parameters were bound at the query's first brace only,
```

**File**: `Cargo.lock` (modified, +30/-20)
```diff
@@ -2489,6 +2489,16 @@ dependencies = [
  "digest 0.10.7",
 ]
 
+[[package]]
+name = "md-5"
+version = "0.11.0"
+source = "registry+https://github.com/rust-lang/crates.io-index"
+checksum = "69b6441f590336821bb897fb28fc622898ccceb1d6cea3fde5ea86b090c4de98"
+dependencies = [
+ "cfg-if",
+ "digest 0.11.3",
+]
+
 [[package]]
 name = "memchr"
 version = "2.8.2"
@@ -2904,7 +2914,7 @@ dependencies = [
 [[package]]
 name = "oxigraph"
 version = "0.5.13"
-source = "git+https://github.com/fabio-rovai/oxigraph.git?rev=37db8e1522585ed2f9aa994be6c5c716859af5c8#37db8e1522585ed2f9aa994be6c5c716859af5c8"
+source = "git+https://github.com/fabio-rovai/oxigraph.git?rev=0a5c00d21c239f9d5e4d4df767d120f458a11630#0a5c00d21c239f9d5e4d4df767d120f458a11630"
 dependencies = [
  "dashmap",
  "getrandom 0.3.4",
@@ -2941,7 +2951,7 @@ checksum = "54b4ed3a7192fa19f5f48f99871f2755047fabefd7f222f12a1df1773796a102"
 [[package]]
 name = "oxjsonld"
 version = "0.2.7"
-source = "git+https://github.com/fabio-rovai/oxigraph.git?rev=37db8e1522585ed2f9aa994be6c5c716859af5c8#37db8e1522585ed2f9aa994be6c5c716859af5c8"
+source = "git+https://github.com/fabio-rovai/oxigraph.git?rev=0a5c00d21c239f9d5e4d4df767d120f458a11630#0a5c00d21c239f9d5e4d4df767d120f458a11630"
 dependencies = [
  "json-event-parser",
  "oxiri",
@@ -2953,21 +2963,21 @@ dependencies = [
 [[package]]
 name = "oxrdf"
 version = "0.3.5"
-source = "git+https://github.com/fabio-rovai/oxigraph.git?rev=37db8e1522585ed2f9aa994be6c5c716859af5c8#37db8e1522585ed2f9aa994be6c5c716859af5c8"
+source = "git+https://github.com/fabio-rovai/oxigraph.git?rev=0a5c00d21c239f9d5e4d4df767d120f458a11630#0a5c00d21c239f9d5e4d4df767d120f458a11630"
 dependencies = [
  "hex",
  "oxilangtag",
  "oxiri",
  "oxsdatatypes",
  "rand 0.9.4",
- "sha2 0.10.9",
+ "sha2 0.11.1",
  "thiserror",
 ]
 
 [[package]]
 name = "oxrdfio"
 version = "0.2.7"
-source = "git+https://github.com/fabio-rovai/oxigraph.git?rev=37db8e1522585ed2f9aa994be6c5c716859af5c8#37db8e1522585ed2f9aa994be6c5c716859af5c8"
+source = "git+https://github.com/fabio-rovai/oxigraph.git?rev=0a5c00d21c239f9d5e4d4df767d120f458a11630#0a5c00d21c239f9d5e4d4df767d120f458a11630"
 dependencies = [
  "oxjsonld",
  "oxrdf",
@@ -2979,7 +2989,7 @@ dependencies = [
 [[package]]
 name = "oxrdfxml"
 version = "0.2.5"
-source = "git+https://github.com/fabio-rovai/oxigraph.git?rev=37db8e1522585ed2f9aa994be6c5c716859af5c8#37db8e1522585ed2f9aa994be6c5c716859af5c8"
+source = "git+https://github.com/fabio-rovai/oxigraph.git?rev=0a5c00d21c239f9d5e4d4df767d120f458a11630#0a5c00d21c239f9d5e4d4df767d120f458a11630"
 dependencies = [
  "oxilangtag",
  "oxiri",
@@ -2991,7 +3001,7 @@ dependencies = [
 [[package]]
 name = "oxrocksdb-sys"
 version = "0.5.13"
-source = "git+https://github.com/fabio-rovai/oxigraph.git?rev=37db8e1522585ed2f9aa994be6c5c716859af5c8#37db8e1522585ed2f9aa994be6c5c716859af5c8"
+source = "git+https://github.com/fabio-rovai/oxigraph.git?rev=0a5c00d21c239f9d5e4d4df767d120f458a11630#0a5c00d21c239f9d5e4d4df767d120f458a11630"
 dependencies = [
  "bindgen",
  "cc",
@@ -3000,15 +3010,15 @@ dependencies = [
 [[package]]
 name = "oxsdatatypes"
 version = "0.2.4"
-source = "git+https://github.com/fabio-rovai/oxigraph.git?rev=37db8e1522585ed2f9aa994be6c5c716859af5c8#37db8e1522585ed2f9aa994be6c5c716859af5c8"
+source = "git+https://github.com/fabio-rovai/oxigraph.git?rev=0a5c00d21c239f9d5e4d4df767d120f458a11630#0a5c00d21c239f9d5e4d4df767d120f458a11630"
 dependencies = [
  "thiserror",
 ]
 
 [[package]]
 name = "oxttl"
 version = "0.2.5"
-source = "git+https://github.com/fabio-rovai/oxigraph.git?rev=37db8e1522585ed2f9aa994be6c5c716859af5c8#37db8e1522585ed2f9aa994be6c5c716859af5c8"
+source = "git+https://github.com/fabio-rovai/oxigraph.git?rev=0a5c00d21c239f9d5e4d4df767d120f458a11630#0a5c00d21c239f9d5e4d4df767d120f458a11630"
 dependencies = [
  "memchr",
  "oxilangtag",
@@ -4017,13 +4027,13 @@ dependencies = [
 
 [[package]]
 name = "sha1"
-version = "0.10.6"
+version = "0.11.0"
 source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "e3bf829a2d51ab4a5ddf1352d8470c140cadc8301b2ae1789db023f01cedd6ba"
+checksum = "aacc4cc499359472b4abe1bf11d0b12e688af9a805fa5e3016f9a386dc2d0214"
 dependencies = [
  "cfg-if",
- "cpufeatures 0.2.17",
- "digest 0.10.7",
+ "cpufeatures 0.3.0",
+ "digest 0.11.3",
 ]
 
 [[package]]
@@ -4138,7 +4148,7 @@ dependencies = [
 [[package]]
 name = "sparesults"
 version = "0.3.5"
-source = "git+https://github.com/fabio-rovai/oxigraph.git?rev=37db8e1522585ed2f9aa994be6c5c716859af5c8#37db8e1522585ed2f9aa994be6c5c716859af5c8"
+source = "git+https://github.com/fabio-rovai/oxigraph.git?rev=0a5c00d21c239f9d5e4d4df767d120f458a11630#0a5c00d21c239f9d5e4d4df767d120f458a11630"
 dependencies = [
  "json-event-parser",
  "memchr",
@@ -4150,19 +4160,19 @@ dependencies = [
 [[package]]
 name = "spareval"
 version = "0.2.9"
-source = "git+https://github.com/fabio-rovai/oxigraph.git?rev=37db8e1522585ed2f9aa994be6c5c716859af5c8#37db8e1522585ed2f9aa994be6c5c716859
```

**File**: `Cargo.toml` (modified, +20/-8)
```diff
@@ -49,7 +49,7 @@ tokio-util = "0.7"
 tokio = { version = "1", features = ["full"] }
 oxigraph = "0.5"
 # Reuse the parser already locked by Oxigraph to journal affected update quads.
-spargebra = { git = "https://github.com/fabio-rovai/oxigraph.git", rev = "37db8e1522585ed2f9aa994be6c5c716859af5c8" }
+spargebra = { git = "https://github.com/fabio-rovai/oxigraph.git", rev = "0a5c00d21c239f9d5e4d4df767d120f458a11630" }
 rusqlite = { version = "0.41", features = ["bundled"] }
 reqwest = { version = "0.12", features = ["json"] }
 # Default features off: we use `reqwest` to make HTTP requests.
@@ -131,7 +131,7 @@ toml = "0.8"
 # not grow by a single crate.
 proptest = "1"
 
-# A patched Oxigraph, pinned by revision: release 0.5.13 plus four changes, on
+# A patched Oxigraph, pinned by revision: release 0.5.13 plus six changes, on
 # branch `oo/lexical-forms-0.5.13` of the fork.
 #
 # 1. `Store::snapshot`, not in Oxigraph 0.5. It is a read view pinned to one
@@ -158,16 +158,28 @@ proptest = "1"
 # 4. The fork's W3C testsuite compares result literals by value through
 #    spareval, since with change 2 a round trip through a store no longer
 #    normalises them. Test code only; nothing OO links changes.
+# 5. md-5, sha1 and sha2 resolve to one minor (here #494). spareval hashes
+#    through one `Digest` trait, and with each crate on ">=0.10,<0.12" a
+#    routine `cargo update` here moved sha2 to 0.11 and left md-5 on 0.10,
+#    which does not compile. Upstream has the same ranges.
+# 6. `substitute_variable` does what SHACL-SPARQL pre-binding needs (here #495,
+#    #496, #497). The optimizer plans from the substituted variables, where it
+#    planned from none and folded `{ FILTER(bound(?x)) }` to an empty group;
+#    and a variable the query does not project (a SELECT that leaves it out,
+#    or an ASK whose FILTER alone reads it) is projected for the evaluation,
+#    where it was refused. The SHACL validator pre-binds every term this way,
+#    blank nodes included, and parses each constraint once. Not proposed
+#    upstream yet.
 #
 # Release 0.5.13 is the base, rather than 0.5.9, for oxigraph/oxigraph#1974,
 # released in 0.5.12: 0.5.9 parses an arithmetic chain to the right, so
 # `8-3-2` was 7 and `7/20*1000` was 0.00035 (here #349).
 #
 # Pinned by REVISION and not by branch, so that what CI builds is what was
-# reviewed. The stanza can go when an upstream release carries all three
-# library changes, which means Oxigraph 0.6 with #2010 merged: `Store::snapshot`
-# (oxigraph/oxigraph#1957, there named `Snapshot`) and the STR fix are on main,
-# and #2010 is open. The `oxigraph` bound in `[dependencies]` then moves to
-# that release.
+# reviewed. The stanza can go when an upstream release carries the library
+# changes, which means Oxigraph 0.6 with #2010 merged and changes 5 and 6
+# upstream: `Store::snapshot` (oxigraph/oxigraph#1957, there named `Snapshot`)
+# and the STR fix are on main, and #2010 is open. The `oxigraph` bound in
+# `[dependencies]` then moves to that release.
 [patch.crates-io]
-oxigraph = { git = "https://github.com/fabio-rovai/oxigraph.git", rev = "37db8e1522585ed2f9aa994be6c5c716859af5c8" }
+oxigraph = { git = "https://github.com/fabio-rovai/oxigraph.git", rev = "0a5c00d21c239f9d5e4d4df767d120f458a11630" }
```

**File**: `src/graph.rs` (modified, +87/-11)
```diff
@@ -511,26 +511,36 @@ impl GraphStore {
         })
     }
 
-    /// Every quad a scope admits, the truth-maintenance ledger excluded.
+    /// Insert every quad a scope admits into `target`, the truth-maintenance
+    /// ledger excluded, in one transaction and without collecting them first.
     ///
     /// This is the material a caller copies into a temporary store when it
-    /// needs a second graph beside the data — SHACL `$shapesGraph`, which adds
+    /// needs a second graph beside the data: SHACL `$shapesGraph`, which adds
     /// the shapes as a named graph. The quads alone do not carry the scope's
     /// meaning: a temporary store has no query dataset, so an unguarded
     /// pattern in it reads only its default graph and every named-graph triple
     /// becomes invisible. The caller must run its queries through
-    /// [`sparql_select_scoped_on`](Self::sparql_select_scoped_on), which gives
-    /// the temporary store the same dataset the scope gives this one.
-    pub(crate) fn scoped_quads(&self, scope: &ReadScope) -> anyhow::Result<Vec<Quad>> {
-        let mut quads = Vec::new();
+    /// [`sparql_select_scoped_on`](Self::sparql_select_scoped_on) or
+    /// [`sparql_select_scoped_each_bound`](Self::sparql_select_scoped_each_bound),
+    /// which give the temporary store the same dataset the scope gives this one.
+    ///
+    /// The quads used to be gathered into a `Vec` and inserted one transaction
+    /// each, about 0.12 s for a 93,000-triple store, once for every SHACL-SPARQL
+    /// constraint that read the shapes graph (#496).
+    pub(crate) fn copy_scoped_quads_into(
+        &self,
+        scope: &ReadScope,
+        target: &Store,
+    ) -> anyhow::Result<()> {
+        let mut transaction = target.start_transaction()?;
         for quad in self.store.iter() {
             let quad = quad?;
-            if !scope.admits(&quad.graph_name) || is_ledger_graph(&quad.graph_name) {
-                continue;
+            if scope.admits(&quad.graph_name) && !is_ledger_graph(&quad.graph_name) {
+                transaction.insert(&quad);
             }
-            quads.push(quad);
         }
-        Ok(quads)
+        transaction.commit()?;
+        Ok(())
     }
 
     pub fn triple_count(&self) -> usize {
@@ -1794,6 +1804,70 @@ impl GraphStore {
         Ok(rows)
     }
 
+    /// Run one SELECT once for each of `terms`, with `var` substituted by that
+    /// term and every pair in `constants` substituted as well, over the dataset
+    /// a scope describes: on `store` when one is given, with
+    /// `extra_named_graphs` as on
+    /// [`sparql_select_scoped_on`](Self::sparql_select_scoped_on), and on this
+    /// store otherwise.
+    ///
+    /// The query is parsed and given its dataset once, and each run starts
+    /// from a copy of that prepared query, so a SHACL-SPARQL constraint costs
+    /// one parse however many focus nodes it checks (#496), and the rows come
+    /// from the solutions directly rather than through JSON.
+    ///
+    /// Every term is carried by substitution, not written into the query
+    /// text, so a blank node is bound like any other (#495, #497). The pinned
+    /// Oxigraph fork plans the query from the variables it substitutes, so a
+    /// nested group sees them, and binds a variable the SELECT does not
+    /// project.
+    #[allow(clippy::too_many_arguments)]
+    pub fn sparql_select_scoped_each_bound(
+        &self,
+        store: Option<&Store>,
+        query: &str,
+        constants: &[(String, Term)],
+        var: &str,
+        terms: &[Term],
+        scope: &ReadScope,
+        extra_named_graphs: &[&str],
+    ) -> anyhow::Result<Vec<Vec<std::collections::HashMap<String, String>>>> {
+        let mut prepared = SparqlEvaluator::new().parse_query(query)?;
+        self.apply_scope_to_dataset(prepared.dataset_mut(), scope, extra_named_graphs)?;
+        for (name, term) in constants {
+            prepared = prepared.substitute_variable(Variable::new(name)?, term.clone());
+        }
+        let variable = Variable::new(var)?;
+        let store = store.unwrap_or(&self.store);
+        let mut out = Vec::with_capacity(terms.len());
+        for term in terms {
+            let bound = prepared
+                .clone()
+                .substitute_variable(variable.clone(), term.clone());
+            let QueryResults::Solutions(solutions) = bound.on_store(store).execute()? else {
+                anyhow::bail!("pre-bound evaluation needs a SELECT query");
+            };
+            let vars: Vec<String> = solutions
+                .variables()
+                .iter()
+                .map(|v| v.as_str().to_string())
+                .collect();
+            let mut rows = Vec::new();
+            for solution in solutions {
+                let solution = solution?;
+                let mut row = std::collections::HashMap::new();
+                for v in &vars {
+                    if let Some(t) = s
```

**File**: `src/shacl.rs` (modified, +94/-242)
```diff
@@ -2195,6 +2195,10 @@ impl ShaclValidator {
                 sparql_runs.push((nested, shape_term));
             }
         }
+        // The store a constraint that reads `$shapesGraph` runs on: the
+        // in-scope data plus the shapes graph, built by the first constraint
+        // that needs it and shared by the rest (#496).
+        let mut shapes_temp: Option<Store> = None;
         for (owner_term, shape_term) in &sparql_runs {
             let shape_targets: &[(String, String)] = targets_by_shape
                 .get(*shape_term)
@@ -2425,33 +2429,40 @@ impl ShaclValidator {
                     .unwrap_or_else(|| "Violation".to_string());
 
                 // SHACL-SPARQL 5.3.1: `$this` is pre-bound to the focus node,
-                // one evaluation per node, inside every group that a
-                // `FILTER (NOT) EXISTS` reaches. An IRI focus node is
-                // pre-bound with `VALUES ?this { <focus> }` at the start of
-                // each group, which reaches nested groups and `BIND`;
-                // `prebinding_violation` below refuses the constructs that a
-                // VALUES join cannot reach (a sub-SELECT that uses `$this`,
-                // MINUS, SERVICE, `VALUES` over `$this`, `AS ?this`) rather
-                // than evaluating them with a different meaning — that refusal
-                // is what keeps a subquery from turning "this node lacks" into
-                // "every node lacks" (#132).
+                // one evaluation per node, and pre-binding reaches every group,
+                // `FILTER (NOT) EXISTS`, `BIND`, and a subquery that projects
+                // the variable. Every pre-bound term is substituted into the
+                // parsed query (`PreparedQuery::substitute_variable`), which
+                // the evaluator carries into each of those places. The pinned
+                // Oxigraph fork plans the query knowing which variables are
+                // substituted; upstream plans from no bindings and folds
+                // `{ FILTER(bound($this)) }` to an empty group, which is how a
+                // blank focus node used to pass such a constraint (#495). The
+                // fork also binds a variable the SELECT does not project, as
+                // `$currentShape` usually is not.
                 //
-                // A blank focus node cannot be written into a VALUES clause, so
-                // it is substituted into the query instead
-                // (`PreparedQuery::substitute_variable`). Both mechanisms run
-                // on the same store and under the same query dataset, but they
-                // do not reach the same places: substitution binds the outer
-                // solution only, so a nested group that is evaluated on its own
-                // (`{ FILTER(bound($this)) }`) sees `$this` unbound for a blank
-                // focus and bound for an IRI one. That is #495, and until it is
-                // fixed a blank focus can pass such a constraint.
+                // Substitution replaced a second mechanism that wrote
+                // `VALUES ?this { <focus> }` into every group of the query
+                // text. A VALUES clause cannot name a blank node, so a blank
+                // `$currentShape` made the query unparseable (#497), and the
+                // text scanner it needed missed a comment before a sub-SELECT
+                // and put VALUES in front of the SELECT (#497 again). It also
+                // made the query text differ per focus node, so every node
+                // paid a parse (#496); the query is now parsed once per
+                // constraint. `prebinding_violation` below still refuses the
+                // constructs SHACL Appendix A forbids in a pre-bound query (a
+                // sub-SELECT that does not project `$this`, MINUS, SERVICE,
+                // `VALUES` over `$this`, `AS ?this`) rather than evaluating
+                // them with a different meaning: that refusal is what keeps a
+                // subquery from turning "this node lacks" into "every node
+                // lacks" (#132).
                 //
-                // `$shapesGraph` and `$currentShape` are pre-bound in the same
-                // groups, and the shapes triples are loaded into one named
-                // graph of a temporary store beside the in-scope data, so a
-                // `GRAPH $shapesGraph` block sees them. The temporary store is
-                // built once per constraint and given the scope's dataset when
-                // the query runs (see `GraphStore::sparql_select_scoped_on`).
+                // `$shapesGraph` and `$currentShape` are pre-bound the same
+                // way, and the shapes triples are loaded into one named graph
+                // of a temporary store beside the in-scope data, so a
+                // `GRAPH $shapesGraph` block sees them. That store is built
+                // once
```

**File**: `tests/shacl_custom_component_test.rs` (modified, +59/-0)
```diff
@@ -447,3 +447,62 @@ ex:ItemShape a sh:NodeShape ; sh:targetClass ex:Item ; ex:hi 10 .
     assert_eq!(r["conforms"], false, "{r}");
     assert_eq!(focus_nodes(&r), vec!["http://ex.org/b".to_string()], "{r}");
 }
+
+/// A blank focus node, and a parameter the ASK reads only in a FILTER. Each
+/// was written into the query as `VALUES`, and a blank focus made the query
+/// unparseable, so the run was `conforms: null` with one skip per blank
+/// person (#495). Upstream Oxigraph could not substitute `$minAge` either: it
+/// projects an ASK on the variables in scope, and a FILTER-only variable is
+/// not one, so the pinned fork projects it.
+#[test]
+fn a_blank_focus_and_a_filter_only_parameter_are_prebound() {
+    let data = r#"
+@prefix ex: <http://ex.org/> .
+ex:p17 a ex:Person ; ex:age 17 .
+ex:p30 a ex:Person ; ex:age 30 .
+[] a ex:Person ; ex:age 16 .
+[] a ex:Person ; ex:age 31 .
+"#;
+    let shapes = r#"
+@prefix sh: <http://www.w3.org/ns/shacl#> .
+@prefix ex: <http://ex.org/> .
+ex:MinAge a sh:ConstraintComponent ;
+  sh:parameter [ sh:path ex:minAge ] ;
+  sh:validator [ a sh:SPARQLAskValidator ; sh:message "too young" ;
+    sh:ask """ASK { $this <http://ex.org/age> ?a . { FILTER(bound($this)) } FILTER(?a >= $minAge) }""" ] .
+ex:Adult a sh:NodeShape ; sh:targetClass ex:Person ; ex:minAge 18 .
+"#;
+    let report = validate("blank-focus-filter-param", data, shapes);
+    assert_eq!(report["conforms"], false, "{report}");
+    assert!(
+        report["skipped_constraints"]
+            .as_array()
+            .is_none_or(|s| s.is_empty()),
+        "nothing may be skipped: {report}"
+    );
+    let focus = focus_nodes(&report);
+    assert_eq!(focus.len(), 2, "the two under-18s, IRI and blank: {report}");
+    assert!(focus.contains(&"http://ex.org/p17".to_string()), "{report}");
+    assert!(focus.iter().any(|f| f.starts_with("_:")), "{report}");
+}
+
+/// A parameter whose value is a blank node is pre-bound like any other term.
+#[test]
+fn a_blank_parameter_value_is_prebound() {
+    let data = r#"
+@prefix ex: <http://ex.org/> .
+ex:x ex:knows ex:y .
+"#;
+    let shapes = r#"
+@prefix sh: <http://www.w3.org/ns/shacl#> .
+@prefix ex: <http://ex.org/> .
+ex:Knows a sh:ConstraintComponent ;
+  sh:parameter [ sh:path ex:mustKnow ] ;
+  sh:validator [ a sh:SPARQLAskValidator ; sh:message "does not know" ;
+    sh:ask """ASK { $this <http://ex.org/knows> $mustKnow }""" ] .
+ex:S a sh:NodeShape ; sh:targetNode ex:x ; ex:mustKnow [ ex:label "anon" ] .
+"#;
+    let report = validate("blank-param", data, shapes);
+    assert_eq!(report["conforms"], false, "{report}");
+    assert_eq!(focus_nodes(&report), vec!["http://ex.org/x".to_string()]);
+}
```

**File**: `tests/shacl_prebinding_test.rs` (modified, +140/-3)
```diff
@@ -4,9 +4,12 @@
 //! `sh:sparql` pre-binding is visible in nested groups, `BIND` and triple
 //! patterns, and `$shapesGraph`/`$currentShape` resolve to the shapes graph.
 //!
-//! The old implementation used spareval's `substitute_variable`, which only
-//! reaches the projection, so `pre-binding-003/004/005` answered `conforms:
-//! true` and `shapesGraph-001` could not see `$shapesGraph` at all.
+//! Pre-binding is substitution into the parsed query. Upstream Oxigraph's
+//! substitution reached only the variables a SELECT projects and was planned
+//! as if nothing were bound, so `pre-binding-003/004/005` answered `conforms:
+//! true` and `shapesGraph-001` could not see `$shapesGraph` at all. The pinned
+//! fork closes both; between the two, the validator wrote `VALUES` clauses
+//! into the query text, which could not name a blank node (#495, #497).
 
 use std::sync::Arc;
 
@@ -519,3 +522,137 @@ ex:OwnerShape a sh:NodeShape ;
     assert_eq!(report["conforms"], false, "{report}");
     assert_eq!(focus_nodes(&report), vec!["http://ex.org/x".to_string()]);
 }
+
+/// #495: a blank focus node is pre-bound inside a nested group, as an IRI one
+/// is. The blank node went through substitution, and the planner folded
+/// `{ FILTER(bound($this)) }` to an empty group because nothing in it binds
+/// `$this`, so the blank person under 18 passed and the run reported only the
+/// IRI one. With only the blank node in the data it answered `conforms: true`.
+#[test]
+fn a_blank_focus_is_prebound_inside_a_nested_group() {
+    let data = r#"
+@prefix ex: <http://ex.org/> .
+ex:iri a ex:Person ; ex:age 17 .
+[] a ex:Person ; ex:age 17 .
+"#;
+    let shapes = r#"
+@prefix sh: <http://www.w3.org/ns/shacl#> .
+@prefix ex: <http://ex.org/> .
+ex:Adult a sh:NodeShape ;
+  sh:targetClass ex:Person ;
+  sh:sparql [
+    sh:message "under 18" ;
+    sh:select """
+      SELECT $this WHERE {
+        $this <http://ex.org/age> ?a .
+        { FILTER(bound($this)) }
+        FILTER(?a < 18)
+      }""" ] .
+"#;
+    let report = validate("blank-nested", data, shapes);
+    assert_eq!(report["conforms"], false, "{report}");
+    let focus = focus_nodes(&report);
+    assert_eq!(focus.len(), 2, "both persons are under 18: {report}");
+    assert!(focus.contains(&"http://ex.org/iri".to_string()), "{report}");
+    assert!(
+        focus.iter().any(|f| f.starts_with("_:")),
+        "the blank person must be reported: {report}"
+    );
+}
+
+/// #497: a comment between a group's brace and a sub-SELECT. The text
+/// injector read the first characters after the brace to tell a subquery from
+/// a group, missed the SELECT behind the comment, and wrote `VALUES` in front
+/// of it, so the query did not parse and the run was skipped with a bare
+/// "expected OPTIONAL".
+#[test]
+fn a_comment_before_a_sub_select_does_not_break_the_query() {
+    let data = r#"
+@prefix ex: <http://ex.org/> .
+ex:a a ex:Person ; ex:name "A" .
+ex:b a ex:Person .
+"#;
+    let shapes = r#"
+@prefix sh: <http://www.w3.org/ns/shacl#> .
+@prefix ex: <http://ex.org/> .
+ex:Named a sh:NodeShape ; sh:targetClass ex:Person ;
+  sh:sparql [ sh:message "no name" ; sh:select """SELECT $this WHERE {
+     { # people
+       SELECT $this WHERE { $this a <http://ex.org/Person> }
+     }
+     FILTER NOT EXISTS { $this <http://ex.org/name> ?n }
+   }""" ] .
+"#;
+    let report = validate("comment-subselect", data, shapes);
+    assert_eq!(report["conforms"], false, "{report}");
+    assert_eq!(focus_nodes(&report), vec!["http://ex.org/b".to_string()]);
+}
+
+/// #497: `$currentShape` on a blank property shape. A blank node cannot be
+/// written into a `VALUES` clause, so the injected query did not parse and the
+/// run was skipped with a bare "expected UNDEF"; naming the shape with an IRI
+/// was the only way to evaluate it.
+#[test]
+fn current_shape_is_prebound_on_a_blank_property_shape() {
+    let data = r#"
+@prefix ex: <http://ex.org/> .
+ex:a a ex:Person ; ex:name "A" .
+ex:b a ex:Person .
+"#;
+    let shapes = r#"
+@prefix sh: <http://www.w3.org/ns/shacl#> .
+@prefix ex: <http://ex.org/> .
+ex:S a sh:NodeShape ; sh:targetClass ex:Person ;
+  sh:property [ sh:path ex:name ;
+    sh:sparql [ sh:message "flag" ; sh:select """SELECT $this WHERE {
+      $this <http://ex.org/name> ?n .
+      GRAPH $shapesGraph { $currentShape <http://www.w3.org/ns/shacl#path> <http://ex.org/name> }
+    }""" ] ] .
+"#;
+    let report = validate("blank-current-shape", data, shapes);
+    assert_eq!(report["conforms"], false, "{report}");
+    assert_eq!(focus_nodes(&report), vec!["http://ex.org/a".to_string()]);
+}
+
+/// #496: the store a `$shapesGraph` constraint runs on is built once per run
+/// and shared. Each of these two shapes reads its own `sh:message` through
+/// `$currentShape`, so a store or a binding carried over from the first
+/// constraint would report the wrong focus node or the wrong message.
+#[test]
+fn constraints_that_share_the_shapes_graph_sto
```

#### Recent Merged Pull Requests:
- **PR #499** (2026-12-14): Fix #494-#497: one digest minor, SHACL-SPARQL pre-binding by substitution, parse once (@fabio-rovai)
- **PR #498** (2026-12-14): Land #483-#493; fix #475-#482, five review findings in the SHACL stack, and the audit advisories (@fabio-rovai)
- **PR #493** (2026-12-14): shacl: pre-bind $this and the shapes graph inside nested groups (@MatthewYe)
- **PR #492** (2026-12-14): shacl: evaluate SHACL-SPARQL custom constraint components (@MatthewYe)
- **PR #491** (2026-12-14): shacl: evaluate nested sh:property core constraints (@MatthewYe)
- **PR #490** (2026-12-14): fix(cache): honor the server auto-refresh default (@PohpeDJH)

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

## X. Empirical Invariant Guard in CHANGELOG.md

**RULE**:
When implementing operations in `CHANGELOG.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in fabio-rovai/open-ontologies. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `520c7ec9`: . Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `CHANGELOG.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
- **SHACL-SPARQL pre-binding is visible inside nested groups, for blank
  nodes as for IRIs.** Pre-binding is substitution into the parsed query
  (`PreparedQuery::substitute_variable`), for `$this`, `$shapesGraph`,
  `$currentShape` and a custom component's parameters. Upstream Oxigraph
  planned a substituted query as if nothing were bound, so
  `{ FILTER(bound($this)) }` folded to an empty group, and it refused a
  variable the query did not project, such as `$currentShape` or a parameter
  an ASK reads only in a `FILTER`. The pinned fork plans from the substituted
  variables and projects such a variable for the evaluation. `$shapesGraph`
  names a graph of a temporary store that carries the shapes triples beside
  the scoped data. `pre-binding-003`, `pre-binding-004`, `pre-binding-005` and
  84 PASS / 1 FAIL. The one FAIL, `unsupported-sparql-002`, is a forbidden
  `VALUES ?any { true }` that should report `sht:Failure` instead of being
  evaluated, in the unsupported-SPARQL group this change does not address.

- **Blank nodes and three more defects in the pre-binding above, before
  release** (#495, #496, #497). For a while the validator wrote IRI terms into
  the query text 
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
- **SHACL-SPARQL pre-binding is visible inside nested groups.**
  `PreparedQuery::substitute_variable` only placed `$this` in the outer
  solution, and a single `VALUES` at the outer group did not reach a nested
  group's `FILTER bound($this)`. The `sh:sparql` path now adds a `VALUES`
  clause to every group that mentions the pre-bound variable, for `$this` and
  for `$shapesGraph`/`$currentShape`; `$shapesGraph` names a temporary graph
  that carries the shapes triples next to the scoped data graph. The decision
  is per focus node: an IRI focus node is pre-bound with `VALUES`, and a blank
  focus node keeps the substitution path because a blank node cannot appear in
  a `VALUES` clause.
  `pre-binding-003`, `pre-binding-004`, `pre-binding-005` and
  84 PASS / 1 FAIL.

  Limits of `sh:sparql` pre-binding after this change: a blank-node focus node
  is pre-bound by substitution, not by `VALUES`, so a nested group evaluated
  on its own sees `$this` unbound and such a constraint can pass a blank focus
  node (#495); `$currentShape` with a blank-node *shape* is not handled (the
  shape node is only pre-bound as an IRI, and the suite does not exercise it;
  #497); and `unsupported-spa
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `520c7ec9` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
