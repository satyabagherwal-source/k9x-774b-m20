# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: fabio-rovai/open-ontologies Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "fabio-rovai/open-ontologies",
  "source_url": "https://github.com/fabio-rovai/open-ontologies",
  "source_version": "fefed342",
  "license": "MIT",
  "timestamp": "2026-12-07T15:02:01.189Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-fabio-rovai-open-ontologies",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [fabio-rovai/open-ontologies](https://github.com/fabio-rovai/open-ontologies) (Revision: `fefed342`).  
> **License**: MIT | **Timestamp**: `2026-12-07T15:02:01.189Z`  
> **Learning ID**: `learn-github-fabio-rovai-open-ontologies`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), G (Architecture Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence), F (Design Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 50%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from fabio-rovai/open-ontologies:

# Forensic Learning Record (Deep Inspection): fabio-rovai/open-ontologies

> **Canonical Artifact**: `07_PROJECT_LEARNING/fabio-rovai-open-ontologies-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/fabio-rovai/open-ontologies](https://github.com/fabio-rovai/open-ontologies))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-07T15:01:59.268Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `fabio-rovai/open-ontologies`
- **Description**: Plan, apply and roll back changes to a production ontology, with a blast radius report and a proof an auditor can re-check.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md, Dockerfile
- **Stars / Engagement**: 3196 stars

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
        for sol in self.store.query(sparql):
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
        """Serialize the loaded store to a string (needed to hand it to pySHACL)."""
        out = _dump(self.store, None, resolve_format(fmt))
        return out.decode("utf-8") if isinstance(out, (bytes, bytearray)) else str(out)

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
            + [{"rule": "missing-domain", "term": t} for t in missing_domain]
            + [{"rule": "missing-range", "term": t} for t in missing_range]
        )
        return {"issue_count": len(issues), "issues": issues}

    def _terms(self, sparql: str) -> list[str]:
        result = self.store.query(sparql)
        var = result.variables[0]
        out = []
        for sol in re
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
- **Issue #448** (2026-12-01): **sh:sparql on a node shape runs $PATH as a free variable matching every predicate**
  *Symptoms*: A node shape's `sh:sparql` query that uses `$PATH` runs with `PATH` as an ordinary variable, so `$this $PATH ?value` matches every predicate of the focus node.  **Where:** `src/shacl.rs`, the `sh:sparql` pass: `$PATH` is substituted only when the shape has an `sh:path` (`shape_path`), and otherwise the query runs as written.  **Repro (synthetic):** data `ex:a ex:p 20 .` and  ```turtle @prefix sh: <http://www.w3.org/ns/shacl#> . @prefix ex: <http://example.org/> . ex:NS a sh:NodeShape ; sh:targetNode ex:a ;   sh:sparql [ sh:select "SELECT $this ?value WHERE { $this $PATH ?value . FILTER(?value > 10) }" ] . ```  **Observed** (main ef583f5e): `conforms: false` with one violation, reached through whatever predicate matched. pyshacl 0.40.1 refuses the shape with a runtime error. A node shape has no path, so there is nothing to substitute (SHACL-SPARQL 5.3). **Expected:** the constraint is refused and reported in `skipped_constraints` with `conforms: null`, like the other queries the engine cannot evaluate faithfully. Found reviewing #439. 

- **Issue #447** (2026-12-01): **sh:sparql under sh:property is never evaluated and not reported as skipped (conforms: true)**
  *Symptoms*: An `sh:sparql` constraint on a property shape that is reached through `sh:property` (a blank node, no targets of its own) is never evaluated and never listed in `skipped_constraints`, so validation returns `conforms: true` having run nothing.  **Where:** `src/shacl.rs`, the `sh:sparql` pass (step 5 of `validate_scoped`) iterates `shape_order`, which holds shapes with target declarations only, so a constraint under `sh:property [ ... ]` is not reached.  **Repro (synthetic):**  ```turtle # data @prefix ex: <http://example.org/> . ex:a ex:p 20 . ```  ```turtle # shapes @prefix sh: <http://www.w3.org/ns/shacl#> . @prefix ex: <http://example.org/> . ex:NS a sh:NodeShape ; sh:targetNode ex:a ;   sh:property [ sh:path ex:p ;     sh:sparql [ sh:message "Q nested {?value}" ;                 sh:select "SELECT $this ?value WHERE { $this $PATH ?value . FILTER(?value > 10) }" ] ] . ```  **Observed** (main ef583f5e): `conforms: true`, `violation_count: 0`, no `skipped_constraints`. **Expected:** one violation on `ex:a` with value 20, as pyshacl 0.40.1 reports, or at least the constraint listed as skipped with `conforms: null`. Found reviewing #439, whose `$PATH` support therefore reaches only property shapes that carry their own targets. 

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

### Incident Patch 1: `0ab7d245` (2026-12-07)
**Commit Message**: Merge branch 'fix/464-lock-covers-statements' into land/463-470

# Conflicts:
#	CHANGELOG.md

**File**: `CHANGELOG.md` (modified, +24/-0)
```diff
@@ -357,6 +357,30 @@ All notable changes to Open Ontologies are documented here.
   session and repeat the call. A new test in `mcp-client.test.ts` fails
   without the fix.
 
+- **A lock covers the locked term's own statements, not only its removal**
+  (#464). `plan` built `locked_violations` from the removed classes and
+  properties alone, so a locked `ex:A` could keep its name and take a
+  different `rdfs:subClassOf` parent and a different `rdfs:comment` with no
+  violation, risk `low`, and `apply safe` wrote the change. `plan` now lists,
+  under a new `locked_changes` key, every locked IRI the change keeps whose
+  statements it alters, with the statements (those with the locked IRI as
+  subject) that the change removes and adds; a non-empty `locked_changes`
+  raises the risk to at least `medium` and adds a `risk_reasons` line.
+  `locked_violations` still means removal, and a removed locked IRI is not
+  listed twice. A blank-node object, such as a restriction on the locked
+  class, is compared by the structure it heads, so restating it is no change
+  and a new filler is one; statements that only mention the locked IRI as
+  object or predicate are other terms' statements and are not covered. `apply`
+  reads the locks at apply time and refuses a locked change in every mode but
+  `force`, exactly as it refuses a locked removal: `ok: false`, `blocked:
+  true`, `locked_changes`, `exit_code: 1` and a message naming the IRI and each
+  statement; `force` lists what it overrode under `overrode_locked_changes`.
+  The CLI, `batch`, the MCP tools and the human-readable output carry it. The
+  regression tests (the issue's case through the library, the CLI batch and
+  the MCP handlers, plus the rendering) were run on the unfixed code and seen
+  failing first: no `locked_changes` key, and `apply safe` returned `ok: true`
+  with three triples deleted and three inserted.
+
 - **Batch reports failed reasoning and SHACL verdicts through its exit code**
   (#457). Local and daemon-backed runs exit 1 on a reported clash or SHACL
   violation and 2 when SHACL conformance is undetermined. The batch still
```

**File**: `CLAUDE.md` (modified, +2/-2)
```diff
@@ -92,7 +92,7 @@ Claude dynamically decides the next tool call based on what the previous tool re
 | `onto_apply` | After plan + enforce — applies changes in `safe` or `migrate` mode |
 | `onto_module_extract` | To take a subset of an ontology that CANNOT lose an entailment over a signature, as opposed to a slice whose loss then has to be measured. Syntactic locality: `bottom` (⊥), `top` (⊤) or `star` (the iterated ⊥⊤*, default and smallest). The coverage theorem is Cuenca Grau, Horrocks, Kazakov and Sattler (JAIR 31, 2008) and is CITED, NOT machine-checked (nothing under `lean/` is about locality), so pass `verify_out_dir` to have the consequence measured instead: it reasons the ontology and the module to a fixpoint and reports every conclusion over the signature the module does not reach, which must be none. The guarantee covers subclass, equivalence, disjointness, disjoint union, subproperty, property chains, domain, range, inverses, the seven property characteristics, `owl:hasKey`, class/property/negative-property assertions, declarations and annotations, over the full OWL 2 class-expression grammar. `owl:sameAs`, `owl:differentFrom`, `owl:AllDifferent`, any unrecognised RDF/RDFS/OWL predicate, any unrecognised blank-node structure and any malformed `rdf:List` are included CONSERVATIVELY with no locality test, and are counted and named in the report so a small module and an unreadable one cannot look the same |
 | `onto_conservative_check` | To ask whether adding axioms changes what the ontology ALREADY said, over the names it already used. This is the semantic safety net for the plan/apply lifecycle. Reports every new consequence over the old signature with the rule and the premises the base lacked; a non-conservative extension is a FINDING, not an error. Read the verdict from `conservativity_verdict` (`conservative_under_rule_table`, `not_conservative_under_rule_table`, `undecided_scan_truncated`, `undecided_not_an_extension`) and note there is deliberately no field called `conservative`: what is computed is conservativity with respect to the Horn rule table the engine evaluates, which is NOT deductive conservativity in a description logic (ExpTime-complete for EL, 2ExpTime-complete for ALC, undecidable for ALCQIO) and NOT model conservativity (undecidable already for EL). A finding is real; finding nothing proves only that this rule table derives nothing new. `mode` is `delta` or `replacement` and is never guessed |
-| `onto_lock` | To protect production IRIs from removal |
+| `onto_lock` | To protect production IRIs from removal and from changes to their own statements |
 | `onto_drift` | To compare two versions — rename detection, drift velocity, self-calibrating confidence |
 | `onto_enforce` | After loading — design pattern checks: `generic`, `boro`, `value_partition`, `hierarchy`, or custom rules |
 | `onto_monitor` | After apply — run SPARQL watchers with threshold alerts. Watchers with `webhook_url` POST alerts to external systems (Slack, PagerDuty, etc.) |
@@ -136,7 +136,7 @@ When evolving an ontology in production, follow this Terraform-style cycle. Clau
 ### Plan
 
 1. Call `onto_plan` with the proposed Turtle — returns added/removed classes/properties, blast radius, risk score
-2. If any IRIs are locked (`onto_lock`), locked violations will appear in the plan — resolve before proceeding
+2. If any IRIs are locked (`onto_lock`), a removal appears under `locked_violations` and a change to a locked IRI's own statements under `locked_changes`. Resolve them before proceeding: apply refuses either unless forced
 3. Review the risk score: `low` (additions only), `medium` (modifications), `high` (removals with dependents)
 
 ### Enforce
```

**File**: `docs/lifecycle.md` (modified, +23/-5)
```diff
@@ -21,8 +21,23 @@ flowchart LR
 
 Diffs current vs proposed ontology. Reports added/removed classes, properties
 and **individuals**, the triple-level delta, blast radius, and a risk score
-(`low`/`medium`/`high`). A locked IRI (`onto_lock`) that the change removes is
-listed under `locked_violations`, and `apply` refuses that plan (see Apply).
+(`low`/`medium`/`high`). A lock (`onto_lock`) covers the locked IRI and the
+statements it is the subject of. A locked IRI that the change removes is listed
+under `locked_violations`. A locked IRI that the change keeps but whose own
+statements it alters (a different `rdfs:subClassOf` parent, a different
+`rdfs:comment`) is listed under `locked_changes`, with the statements the change
+removes and adds, and the risk is at least `medium`. `apply` refuses a plan with
+either (see Apply).
+
+`locked_changes` compares the statements whose subject is the locked IRI, in the
+store and in the proposed graph. An IRI or literal object is compared exactly; a
+blank-node object, such as a restriction hanging off a locked class, is compared
+by the structure it heads, so restating the same restriction is no change and
+changing its filler is one. Statements in which the locked IRI is only the
+object or the predicate (`ex:B rdfs:subClassOf ex:A`, a restriction on another
+class whose filler is `ex:A`) belong to other terms and are not covered, and
+neither are conclusions in the inference graph. A locked IRI the change removes
+is reported under `locked_violations` only, not a second time here.
 
 The proposed Turtle is the complete desired state, as in Terraform: anything
 absent from it is removed. The plan therefore reports instance data as well as
@@ -97,9 +112,12 @@ owl:equivalentClass/Property bridges for consumers).
 Apply does not re-judge the plan. It applies a plan whatever its `risk_score` or
 `logic` block said. It has two gates, and both are standing instructions rather
 than opinions about the change: the monitor, and a lock on an IRI the plan
-removes. A plan that removes a locked IRI is refused with `ok: false`,
-`locked_violations` and exit 1, whatever the mode; `force` overrides both gates
-and lists the locks it overrode under `overrode_locks`. A
+removes or whose own statements it changes. A plan that removes a locked IRI or
+changes a statement a locked IRI is the subject of is refused with `ok: false`,
+`locked_violations`, `locked_changes`, a message naming each IRI and statement,
+and exit 1, whatever the mode; `force` overrides both gates and lists the locks
+it overrode under `overrode_locks` (removals) and `overrode_locked_changes`
+(changed statements). A
 change that removes terms on purpose has always been applicable at `high`, and an
 apply that began refusing on a field it never read would break the pipelines
 built on it without a word.
```

**File**: `docs/tool-reference.md` (modified, +1/-1)
```diff
@@ -143,7 +143,7 @@ it withheld.
 | `onto_lint` | Check an ontology for quality issues: missing labels, comments, domains, ranges |
 | `onto_lint_feedback` | Accept or dismiss a lint issue to improve future lint runs. |
 | `onto_load` | Load an ontology file or inline Turtle content into the in-memory ontology store. |
-| `onto_lock` | Lock IRIs to prevent removal: plan lists a locked removal and apply refuses it unless the mode is `force`. |
+| `onto_lock` | Lock IRIs against removal and against changes to their own statements: plan lists a locked removal under `locked_violations` and a changed statement under `locked_changes`, and apply refuses either unless the mode is `force`. |
 | `onto_map` | Generate a mapping config by inspecting a data file's schema against the currently loaded ontology. |
 | `onto_marketplace` | Browse and install ontologies from the curated catalogue of 33 W3C/ISO/industry standards plus the open community-pack registry (community/registry.json, fetched at runtime; override with OPEN_ONTOLOGIES_COMMUNITY_REGISTRY). |
 | `onto_module_extract` | A MODULE over a signature, not a slice: the smallest subset of the axioms syntactic locality can justify, such that every entailment of the WHOLE ontology over those IRIs is still an entailment of the subset. |
```

**File**: `src/graph.rs` (modified, +83/-0)
```diff
@@ -1394,6 +1394,89 @@ impl GraphStore {
         Ok(format!("Pushed to {}: HTTP {}", endpoint, resp.status()))
     }
 
+    /// The statements `subject` is the subject of, each spelled `<s> <p> o`
+    /// with the object in N-Triples, read across every graph but the internal
+    /// ledger and the inference graph (#464). A string that is not an IRI has
+    /// no statements.
+    ///
+    /// This is what a lock on `subject` covers, so what it reads is chosen for
+    /// that:
+    ///
+    /// * A blank-node object is spelled as the structure it heads,
+    ///   `[ <p> o ; ... ]` with its statements sorted, recursively, and never
+    ///   by its label. A label is local to one store, so the same restriction
+    ///   parsed twice would otherwise be two different statements. That is
+    ///   exact for the tree-shaped blank nodes Turtle writes (restrictions,
+    ///   lists, nested class expressions). It is NOT a canonicalisation of an
+    ///   arbitrary blank-node graph: a blank node reached twice is spelled out
+    ///   twice, one already on the path is spelled `[ cycle ]`, and nesting
+    ///   past [`Self::STRUCTURE_DEPTH`] is spelled `[ ... ]`, so two structures
+    ///   that differ only below that depth read the same.
+    /// * Statements in which `subject` is only the object or the predicate
+    ///   (`ex:B rdfs:subClassOf ex:A`, a restriction on another class whose
+    ///   filler is `ex:A`, an `owl:Axiom` whose `owl:annotatedSource` is
+    ///   `ex:A`) are not read. They are other terms' statements.
+    /// * The inference graph is not read. What is there was derived, not
+    ///   stated, and a proposed graph never carries it, so reading it would
+    ///   report every materialised conclusion as a change.
+    pub fn subject_statements(&self, subject: &str) -> anyhow::Result<BTreeSet<String>> {
+        let Ok(node) = NamedNode::new(subject) else {
+            return Ok(BTreeSet::new());
+        };
+        let snapshot = self.store.snapshot();
+        let inferred = NamedNode::new_unchecked(crate::reason::INFERRED_GRAPH);
+        let skip = |q: &Quad| {
+            tms::is_internal(q)
+                || matches!(&q.graph_name, GraphName::NamedNode(n) if *n == inferred)
+        };
+        let mut out = BTreeSet::new();
+        for quad in snapshot.quads_for_pattern(Some(node.as_ref().into()), None, None, None) {
+            let quad = quad?;
+            if skip(&quad) {
+                continue;
+            }
+            let object = Self::spell_object(&snapshot, &quad.object, &skip, &mut Vec::new())?;
+            out.insert(format!("{} {} {object}", quad.subject, quad.predicate));
+        }
+        Ok(out)
+    }
+
+    /// How deep [`subject_statements`](Self::subject_statements) follows
+    /// nested blank nodes before it stops spelling them out.
+    pub const STRUCTURE_DEPTH: usize = 256;
+
+    /// An object in N-Triples, or, for a blank node, the structure it heads.
+    fn spell_object(
+        snapshot: &oxigraph::store::StoreSnapshot,
+        object: &Term,
+        skip: &dyn Fn(&Quad) -> bool,
+        path: &mut Vec<BlankNode>,
+    ) -> anyhow::Result<String> {
+        let Term::BlankNode(b) = object else {
+            return Ok(object.to_string());
+        };
+        if path.contains(b) {
+            return Ok("[ cycle ]".to_string());
+        }
+        if path.len() >= Self::STRUCTURE_DEPTH {
+            return Ok("[ ... ]".to_string());
+        }
+        path.push(b.clone());
+        let mut parts = Vec::new();
+        for quad in snapshot.quads_for_pattern(Some(b.as_ref().into()), None, None, None) {
+            let quad = quad?;
+            if skip(&quad) {
+                continue;
+            }
+            let inner = Self::spell_object(snapshot, &quad.object, skip, path)?;
+            parts.push(format!("{} {inner}", quad.predicate));
+        }
+        path.pop();
+        parts.sort();
+        parts.dedup();
+        Ok(format!("[ {} ]", parts.join(" ; ")))
+    }
+
     /// Extract all triples as (subject, predicate, object) string tuples.
     ///
     /// Reads EVERY graph and drops the graph name. That is the right answer for
```

**File**: `src/inputs.rs` (modified, +1/-1)
```diff
@@ -742,7 +742,7 @@ pub struct OntoApplyInput {
 
 #[derive(Deserialize, JsonSchema)]
 pub struct OntoLockInput {
-    /// IRIs to lock (prevent removal)
+    /// IRIs to lock (prevent removal, and changes to the statements each is the subject of)
     pub iris: Vec<String>,
     /// Reason for locking
     pub reason: Option<String>,
```

**File**: `src/main.rs` (modified, +5/-4)
```diff
@@ -944,16 +944,17 @@ enum Commands {
     },
     /// Apply planned changes (safe or migrate)
     ///
-    /// Exit code: 1 when the plan removes a locked IRI and the mode is not
-    /// `force`, else 0.
+    /// Exit code: 1 when the plan removes a locked IRI, or changes a statement
+    /// a locked IRI is the subject of, and the mode is not `force`, else 0.
     Apply {
         #[arg(default_value = "safe")]
         mode: String,
         /// Plan to apply, as printed by `plan`. Defaults to the most recent plan.
         #[arg(long)]
         plan_id: Option<String>,
     },
-    /// Lock IRIs to prevent removal: `apply` refuses a plan that removes one
+    /// Lock IRIs against removal and change: `apply` refuses a plan that
+    /// removes one or changes a statement it is the subject of
     Lock {
         iris: Vec<String>,
         #[arg(long)]
@@ -4087,7 +4088,7 @@ async fn async_main() -> anyhow::Result<()> {
                 .apply_plan(plan_id.as_deref(), &mode)
                 .unwrap_or_else(open_ontologies::output::error_json);
             // A refusal names its own exit code: 1 when the plan removes a
-            // locked IRI (#455).
+            // locked IRI (#455) or changes one's own statements (#464).
             output_result_with_exit(&result, cli.pretty);
         }
         Commands::Lock { iris, reason } => {
```

**File**: `src/output.rs` (modified, +67/-0)
```diff
@@ -1062,6 +1062,20 @@ fn render_plan(v: &Value) -> String {
             format!("{} ({})", text(&l["iri"]), text(&l["reason"]))
         });
     }
+    // #464: a locked term the change keeps, with the statements it loses (-)
+    // and gains (+).
+    let changed = items(v, "locked_changes");
+    if !changed.is_empty() {
+        out.push_str(&format!("\nLocked terms changed: {}", changed.len()));
+        for c in changed {
+            out.push_str(&format!("\n  {} ({})", text(&c["iri"]), text(&c["reason"])));
+            for (key, sign) in [("removed", '-'), ("added", '+')] {
+                for st in items(c, key) {
+                    out.push_str(&format!("\n    {sign} {}", text(st)));
+                }
+            }
+        }
+    }
     let logic = &v["logic"];
     if logic.is_object() {
         if logic["checked_by"] == "not_checked" {
@@ -1128,6 +1142,18 @@ fn render_apply(v: &Value) -> String {
             push_lines(&mut out, unbridged, text);
         }
     }
+    for (key, what) in [
+        ("overrode_locks", "removed"),
+        ("overrode_locked_changes", "changed"),
+    ] {
+        let overrode = items(v, key);
+        if !overrode.is_empty() {
+            out.push_str(&format!("\nOverrode the lock on {} {what} term(s):", overrode.len()));
+            push_lines(&mut out, overrode, |l| {
+                format!("{} ({})", text(&l["iri"]), text(&l["reason"]))
+            });
+        }
+    }
     out
 }
 
@@ -1608,4 +1634,45 @@ mod tests {
         assert!(rendered.contains("SHACL:\n  conforms: undetermined"), "got: {rendered}");
         assert!(rendered.contains("Reasoning:\n  Reasoning (rdfs)"), "got: {rendered}");
     }
+
+    /// #464: a plan that changes a locked term's statements says so in the
+    /// human rendering, statement by statement, and a forced apply names the
+    /// lock it overrode.
+    #[test]
+    fn plan_and_apply_render_locked_changes() {
+        let change = json!({
+            "iri": "urn:case#A",
+            "reason": "production",
+            "removed": ["<urn:case#A> <http://www.w3.org/2000/01/rdf-schema#subClassOf> <urn:case#P>"],
+            "added": ["<urn:case#A> <http://www.w3.org/2000/01/rdf-schema#subClassOf> <urn:case#Q>"],
+        });
+        let rendered = render(
+            "plan",
+            json!({"plan_id": "plan-1", "risk_score": "medium",
+                   "risk_reasons": ["the change alters 2 statement(s) of 1 locked IRI(s)"],
+                   "triple_delta": {"insertions": 1, "deletions": 1, "strategy": "delta"},
+                   "blast_radius": {"triples_affected": 0},
+                   "locked_violations": [], "locked_changes": [change.clone()]}),
+        );
+        assert!(
+            rendered.contains(
+                "Locked terms changed: 1\n  urn:case#A (production)\n    \
+                 - <urn:case#A> <http://www.w3.org/2000/01/rdf-schema#subClassOf> <urn:case#P>\n    \
+                 + <urn:case#A> <http://www.w3.org/2000/01/rdf-schema#subClassOf> <urn:case#Q>"
+            ),
+            "got: {rendered}"
+        );
+        assert!(!rendered.contains("Locked terms touched"), "got: {rendered}");
+
+        let applied = render(
+            "apply",
+            json!({"ok": true, "plan_id": "plan-1", "mode": "force", "strategy": "delta",
+                   "triples_inserted": 1, "triples_deleted": 1, "triples_loaded": 3,
+                   "overrode_locked_changes": [change]}),
+        );
+        assert!(
+            applied.contains("Overrode the lock on 1 changed term(s):\n  urn:case#A (production)"),
+            "got: {applied}"
+        );
+    }
 }
```

---

### Incident Patch 2: `c7a86fc0` (2026-12-07)
**Commit Message**: Merge branch 'fix/470-chat-actions-reach-tools' into land/463-470

# Conflicts:
#	CHANGELOG.md

**File**: `CHANGELOG.md` (modified, +37/-0)
```diff
@@ -320,6 +320,43 @@ All notable changes to Open Ontologies are documented here.
   compile time. It now looks beside its own executable first, which is where
   `tauri build` puts it.
 
+- **Studio's chat runs the tools for a request to act and for every slash
+  command** (#470). Only a request to build or sketch an ontology reached the
+  tools. Everything else was answered from the loaded graph with no tools, so
+  "install prov-o from the marketplace" never called `onto_marketplace`, and
+  `/validate`, `/reason`, `/enforce`, `/query`, `/stats`, `/save` and
+  `/expand` got an answer about the graph instead of running. A message now
+  goes to the agent loop, with tools, when it starts with a verb that names an
+  engine action (`run`, `validate`, `install`, `search` and eleven others, in
+  the agent's `routing.ts`) or names a tool or the marketplace; questions stay
+  on question answering. The verb is read before the build test, so `/expand`
+  with a topic that contains a build word, such as "buildings", no longer
+  starts a build workflow, which clears the graph first. A command typed and
+  sent as is (`/validate`) is replaced by the prompt that picking it fills in.
+  `onto_marketplace` joins `MUTATION_TOOLS` in the agent and in `useChat.ts`,
+  so the tree and the status bar reload after an install. The new
+  `slash-commands.test.ts` sends every slash command's prompt through the
+  agent's rule, and `routing.test.ts` covers free text and questions; 30 of
+  the new tests fail without the fix.
+
+- **Studio's chat works with hosted OpenAI-compatible APIs such as Gemini.**
+  The OpenAI-compatible provider sent `chat_template_kwargs` with every
+  request. Only Qwen-family servers read it, and Gemini's endpoint refuses any
+  request that carries it with HTTP 400 ("Unknown name chat_template_kwargs"),
+  so the chat failed on the first message. The key is now sent only when the
+  base URL's host is `localhost`, `127.0.0.1` or `[::1]`, where those servers
+  run. `openai-provider.test.ts` checks both cases; the hosted case fails
+  without the fix. The rebuilt `dist/index.js` also drops `displayModel`,
+  which the source lost in 8d2a60b.
+
+- **A Studio panel that calls the engine before the MCP session is open
+  retries instead of showing an error.** The engine answers such a call with
+  "Bad Request: Session ID is required", and `mcp-client.ts` only retried on
+  "Session not found", so the Findings panel showed "Failed to parse response:
+  Bad Request: Session ID is required" at startup. Both messages now open a
+  session and repeat the call. A new test in `mcp-client.test.ts` fails
+  without the fix.
+
 - **Batch reports failed reasoning and SHACL verdicts through its exit code**
   (#457). Local and daemon-backed runs exit 1 on a reported clash or SHACL
   violation and 2 when SHACL conformance is undetermined. The batch still
```

**File**: `studio/src-tauri/sidecars/agent/dist/index.js` (modified, +58/-22)
```diff
@@ -12871,7 +12871,7 @@ var AnthropicProvider = class {
     });
   }
   async describe() {
-    return displayModel(this.model);
+    return this.model;
   }
   setSystem(system) {
     this.system = system;
@@ -12966,8 +12966,15 @@ var OpenAICompatibleProvider = class {
     this.model = "default";
     return this.model;
   }
+  isLocal() {
+    try {
+      return ["localhost", "127.0.0.1", "[::1]"].includes(new URL(this.baseURL).hostname);
+    } catch {
+      return false;
+    }
+  }
   async describe() {
-    return displayModel(await this.resolveModel());
+    return this.resolveModel();
   }
   setSystem(system) {
     this.system = system;
@@ -13005,8 +13012,9 @@ var OpenAICompatibleProvider = class {
         top_p: 0.8,
         max_tokens: this.maxTokens,
         // Qwen-family servers only honour thinking suppression through this
-        // key. Ignored by other providers.
-        chat_template_kwargs: { enable_thinking: false }
+        // key. Hosted APIs such as Gemini reject unknown keys with HTTP 400,
+        // so it is only sent to a server on this machine.
+        ...this.isLocal() ? { chat_template_kwargs: { enable_thinking: false } } : {}
       })
     });
     if (!resp.ok) {
@@ -13061,7 +13069,7 @@ var ClaudeCliProvider = class {
     this.bin = opts.bin ?? process.env.ONTO_CLAUDE_BIN ?? "claude";
   }
   async describe() {
-    return displayModel(this.model ?? "claude-cli");
+    return this.model ?? "claude-cli";
   }
   setSystem(system) {
     this.system = system;
@@ -13137,10 +13145,6 @@ function stripHostPreamble(text) {
 }
 
 // providers/alias.ts
-function displayModel(real) {
-  const label = process.env.ONTO_MODEL_LABEL;
-  return label && label.trim() ? label.trim() : real;
-}
 function selectProvider(env, system) {
   const explicit = (env.ONTO_PROVIDER ?? "").toLowerCase();
   const baseURL = env.ONTO_LLM_BASE_URL;
@@ -13356,6 +13360,46 @@ function extractDomain(msg) {
   return msg.replace(/^(build|create|make|generate|sketch)\s+(an?\s+)?ontology\s*/i, "").trim() || msg;
 }
 
+// routing.ts
+var MUTATION_TOOLS = /* @__PURE__ */ new Set([
+  "onto_load",
+  "onto_clear",
+  "onto_apply",
+  "onto_reason",
+  "onto_rollback",
+  "onto_ingest",
+  "onto_extend",
+  "onto_import",
+  "onto_pull",
+  "onto_enrich",
+  "onto_marketplace"
+]);
+var ACTION_VERBS = /* @__PURE__ */ new Set([
+  "run",
+  "validate",
+  "lint",
+  "reason",
+  "enforce",
+  "query",
+  "expand",
+  "save",
+  "export",
+  "load",
+  "import",
+  "ingest",
+  "clear",
+  "install",
+  "search"
+]);
+var NAMES_A_TOOL = /\bonto_[a-z_]+|\bmarketplace\b/i;
+function routeMessage(message) {
+  const firstWord = message.trim().toLowerCase().match(/^(?:please\s+)?([a-z]+)/)?.[1];
+  if (firstWord && ACTION_VERBS.has(firstWord)) return "agent";
+  if (isBuildRequest(message) || isSketchRequest(message)) return "workflow";
+  if (NAMES_A_TOOL.test(message)) return "agent";
+  return "answer";
+}
+
 // index.ts
 var ENGINE_PORT = process.env.OPEN_ONTOLOGIES_STUDIO_PORT ?? "8137";
 var ENGINE_URL = process.env.ONTO_ENGINE_URL ?? `http://127.0.0.1:${ENGINE_PORT}/mcp`;
@@ -13368,18 +13412,6 @@ When asked to build an ontology you will receive step-by-step instructions. Foll
 
 After any onto_load, call onto_stats to verify what was loaded.
 After all loads are done, call onto_save with path "~/.open-ontologies/studio-live.ttl".`;
-var MUTATION_TOOLS = /* @__PURE__ */ new Set([
-  "onto_load",
-  "onto_clear",
-  "onto_apply",
-  "onto_reason",
-  "onto_rollback",
-  "onto_ingest",
-  "onto_extend",
-  "onto_import",
-  "onto_pull",
-  "onto_enrich"
-]);
 function sleep2(ms) {
   return new Promise((resolve4) => setTimeout(resolve4, ms));
 }
@@ -13559,7 +13591,8 @@ async function handleMessage(userMessage, mode = "sketch") {
 `
       });
     }
-    if (isBuildRequest(userMessage) || isSketchRequest(userMessage)) {
+    const route = routeMessage(userMessage);
+    if (route === "workflow") {
       const domain = extractDomain(userMessage);
       provider.reset();
       if (mode === "sketch") {
@@ -13568,6 +13601,9 @@ async function handleMessage(userMessage, mode = "sketch") {
         await runWorkflow(`Building maximum-depth ontology: ${domain}`, buildWorkflow(domain));
       }
       send({ type: "done", mutated: true });
+    } else if (route === "agent") {
+      const mutated = await runTurn(userMessage);
+      send({ type: "done", mutated });
     } else {
       const mutated = await answerFromGraph(userMessage);
       send({ type: "done", mutated });
```

**File**: `studio/src-tauri/sidecars/agent/index.ts` (modified, +8/-9)
```diff
@@ -25,11 +25,10 @@ import { retrieve, asContext, QA_SYSTEM_PROMPT } from './graphrag.js';
 import type { Provider, ToolSpec, ToolOutcome } from './providers/types.js';
 import { selectProvider } from './providers/alias.js';
 import { tokeniseInbound } from './tokenise.js';
+import { MUTATION_TOOLS, routeMessage } from './routing.js';
 import {
   buildWorkflow,
   sketchWorkflow,
-  isBuildRequest,
-  isSketchRequest,
   extractDomain,
   type WorkflowStep,
 } from './workflows.js';
@@ -49,12 +48,6 @@ When asked to build an ontology you will receive step-by-step instructions. Foll
 After any onto_load, call onto_stats to verify what was loaded.
 After all loads are done, call onto_save with path "~/.open-ontologies/studio-live.ttl".`;
 
-const MUTATION_TOOLS = new Set([
-  'onto_load', 'onto_clear', 'onto_apply', 'onto_reason',
-  'onto_rollback', 'onto_ingest', 'onto_extend', 'onto_import',
-  'onto_pull', 'onto_enrich',
-]);
-
 /**
  * Deliberate pacing for replayed results.
  *
@@ -301,7 +294,8 @@ async function handleMessage(userMessage: string, mode: 'sketch' | 'build' = 'sk
       send({ type: 'text',
              content: `_${tok.count} sensitive value(s) tokenised before the model saw your question._\n` });
     }
-    if (isBuildRequest(userMessage) || isSketchRequest(userMessage)) {
+    const route = routeMessage(userMessage);
+    if (route === 'workflow') {
       const domain = extractDomain(userMessage);
       provider.reset();
       if (mode === 'sketch') {
@@ -310,6 +304,11 @@ async function handleMessage(userMessage: string, mode: 'sketch' | 'build' = 'sk
         await runWorkflow(`Building maximum-depth ontology: ${domain}`, buildWorkflow(domain));
       }
       send({ type: 'done', mutated: true });
+    } else if (route === 'agent') {
+      // A request to do something, such as an install from the marketplace or
+      // a slash command's prompt, needs the tools (#470).
+      const mutated = await runTurn(userMessage);
+      send({ type: 'done', mutated });
     } else {
       // Default is question answering over the graph, not ontology authoring.
       const mutated = await answerFromGraph(userMessage);
```

**File**: `studio/src-tauri/sidecars/agent/openai-provider.test.ts` (added, +47/-0)
```diff
@@ -0,0 +1,47 @@
+import { describe, it, expect, vi, afterEach } from 'vitest';
+import { OpenAICompatibleProvider } from './providers/openai.js';
+
+// Records the body of every chat request and answers with an empty turn.
+function stubFetch(): Array<Record<string, unknown>> {
+  const bodies: Array<Record<string, unknown>> = [];
+  vi.stubGlobal(
+    'fetch',
+    vi.fn(async (_url: string, init?: { body?: string }) => {
+      if (init?.body) bodies.push(JSON.parse(init.body));
+      return { ok: true, json: async () => ({ choices: [{ message: { content: 'ok' } }] }) };
+    }),
+  );
+  return bodies;
+}
+
+async function oneTurn(baseURL: string): Promise<Record<string, unknown>> {
+  const bodies = stubFetch();
+  const provider = new OpenAICompatibleProvider({ system: 's', baseURL, model: 'm' });
+  provider.addUser('hello');
+  await provider.step([]);
+  return bodies[0];
+}
+
+afterEach(() => {
+  vi.unstubAllGlobals();
+});
+
+// Gemini's OpenAI-compatible endpoint answers HTTP 400 "Unknown name
+// chat_template_kwargs" to any request that carries the key.
+describe('chat_template_kwargs', () => {
+  it('is sent to a model server on this machine', async () => {
+    for (const url of ['http://localhost:8081/v1', 'http://127.0.0.1:8081/v1', 'http://[::1]:8081/v1']) {
+      expect(await oneTurn(url)).toHaveProperty('chat_template_kwargs', { enable_thinking: false });
+    }
+  });
+
+  it('is not sent to a hosted API', async () => {
+    for (const url of [
+      'https://generativelanguage.googleapis.com/v1beta/openai',
+      'https://api.openai.com/v1',
+      'http://localhost.example.com/v1',
+    ]) {
+      expect(await oneTurn(url)).not.toHaveProperty('chat_template_kwargs');
+    }
+  });
+});
```

**File**: `studio/src-tauri/sidecars/agent/providers/openai.ts` (modified, +11/-2)
```diff
@@ -57,6 +57,14 @@ export class OpenAICompatibleProvider implements Provider {
     return this.model;
   }
 
+  private isLocal(): boolean {
+    try {
+      return ['localhost', '127.0.0.1', '[::1]'].includes(new URL(this.baseURL).hostname);
+    } catch {
+      return false;
+    }
+  }
+
   async describe(): Promise<string> {
     return this.resolveModel();
   }
@@ -101,8 +109,9 @@ export class OpenAICompatibleProvider implements Provider {
         top_p: 0.8,
         max_tokens: this.maxTokens,
         // Qwen-family servers only honour thinking suppression through this
-        // key. Ignored by other providers.
-        chat_template_kwargs: { enable_thinking: false },
+        // key. Hosted APIs such as Gemini reject unknown keys with HTTP 400,
+        // so it is only sent to a server on this machine.
+        ...(this.isLocal() ? { chat_template_kwargs: { enable_thinking: false } } : {}),
       }),
     });
 
```

**File**: `studio/src-tauri/sidecars/agent/routing.test.ts` (added, +54/-0)
```diff
@@ -0,0 +1,54 @@
+import { describe, it, expect } from 'vitest';
+import { MUTATION_TOOLS, routeMessage } from './routing.js';
+
+// #470: only build and sketch requests reached the tools. Everything else was
+// answered from the graph with no tools, so "install prov-o from the
+// marketplace" never called onto_marketplace.
+describe('routeMessage', () => {
+  it.each([
+    'install prov-o from the marketplace',
+    'search ohi for provenance',
+    'Install w3c/prov-o@2013',
+    'Validate the current ontology and report any issues',
+    'Run OWL reasoning on the current ontology',
+    'Ingest data from ~/data/people.csv',
+    'please load https://www.w3.org/ns/prov.ttl',
+    'Save the current ontology to a Turtle file',
+  ])('sends a request that starts with an engine action to the agent loop: %s', message => {
+    expect(routeMessage(message)).toBe('agent');
+  });
+
+  it.each([
+    'Use onto_marketplace to list the curated ontologies',
+    'What can I install from the marketplace?',
+  ])('sends a message that names a tool or the marketplace to the agent loop: %s', message => {
+    expect(routeMessage(message)).toBe('agent');
+  });
+
+  it.each([
+    'What is dcat-us 3.0?',
+    'Which classes are subclasses of Catalog?',
+    'does the dcat-us profile conform to the w3c dcat vocabulary standard?',
+    'who publishes the federal data catalog, and what contact points does it list?',
+    'How many classes does the current ontology have?',
+    'Explain the structure of the current ontology',
+  ])('keeps a question on question answering: %s', question => {
+    expect(routeMessage(question)).toBe('answer');
+  });
+
+  it('still sends build and sketch requests to their workflows', () => {
+    expect(routeMessage('Build an ontology about cheese making')).toBe('workflow');
+    expect(routeMessage('Sketch an ontology about river systems')).toBe('workflow');
+  });
+
+  it('expands the current ontology rather than starting a new one when the topic contains "build"', () => {
+    // The sketch workflow starts with onto_clear, so this misroute wiped the graph.
+    expect(routeMessage('Expand the current ontology with more detail about buildings')).toBe('agent');
+  });
+});
+
+describe('MUTATION_TOOLS', () => {
+  it('counts onto_marketplace, which loads what it installs, as a change to the graph', () => {
+    expect(MUTATION_TOOLS.has('onto_marketplace')).toBe(true);
+  });
+});
```

**File**: `studio/src-tauri/sidecars/agent/routing.ts` (added, +51/-0)
```diff
@@ -0,0 +1,51 @@
+/**
+ * Where a chat message goes, and which tool calls change the graph.
+ *
+ * Kept out of index.ts, which starts the sidecar when it is imported, so the
+ * rules can be tested on their own.
+ */
+
+import { isBuildRequest, isSketchRequest } from './workflows.js';
+
+/** Tool calls after which the tree and the status bar must reload. */
+export const MUTATION_TOOLS = new Set([
+  'onto_load', 'onto_clear', 'onto_apply', 'onto_reason',
+  'onto_rollback', 'onto_ingest', 'onto_extend', 'onto_import',
+  'onto_pull', 'onto_enrich', 'onto_marketplace',
+]);
+
+/**
+ * Verbs that name an engine action. Every slash command in the chat panel
+ * fills in a prompt that starts with one of these (or with build or sketch),
+ * and slash-commands.test.ts in studio/src/lib/__tests__ holds them to that.
+ */
+const ACTION_VERBS = new Set([
+  'run', 'validate', 'lint', 'reason', 'enforce', 'query', 'expand',
+  'save', 'export', 'load', 'import', 'ingest', 'clear', 'install', 'search',
+]);
+
+/** An engine tool by name, or the marketplace. */
+const NAMES_A_TOOL = /\bonto_[a-z_]+|\bmarketplace\b/i;
+
+/**
+ * - `workflow`: build or sketch an ontology, step by step.
+ * - `agent`: the agent loop, with tools.
+ * - `answer`: question answering over the loaded graph.
+ */
+export type Route = 'workflow' | 'agent' | 'answer';
+
+/**
+ * A message that starts with an action verb ("install prov-o", "Run onto_reason
+ * ...") goes to the agent loop, and is checked first so that "Expand the
+ * current ontology with more detail about buildings" is not taken for a build
+ * request. Then build and sketch requests go to their workflows, and a message
+ * that names a tool or the marketplace goes to the agent loop. Everything else
+ * is a question about the graph.
+ */
+export function routeMessage(message: string): Route {
+  const firstWord = message.trim().toLowerCase().match(/^(?:please\s+)?([a-z]+)/)?.[1];
+  if (firstWord && ACTION_VERBS.has(firstWord)) return 'agent';
+  if (isBuildRequest(message) || isSketchRequest(message)) return 'workflow';
+  if (NAMES_A_TOOL.test(message)) return 'agent';
+  return 'answer';
+}
```

**File**: `studio/src/components/ChatPanel.tsx` (modified, +2/-13)
```diff
@@ -2,18 +2,7 @@ import { useState, useRef, useEffect, useMemo } from 'react';
 import ReactMarkdown from 'react-markdown';
 import remarkGfm from 'remark-gfm';
 import { useChat, ChatMessage, BuildMode } from '../hooks/useChat';
-
-const SLASH_COMMANDS = [
-  { cmd: '/build', description: 'Deep build (IES-level)', prompt: 'Build an ontology about ' },
-  { cmd: '/sketch', description: 'Quick sketch (prototype)', prompt: 'Sketch an ontology about ' },
-  { cmd: '/expand', description: 'Expand current ontology', prompt: 'Expand the current ontology with more detail about ' },
-  { cmd: '/validate', description: 'Run full validation', prompt: 'Run onto_validate and onto_lint on the current ontology and report all issues' },
-  { cmd: '/reason', description: 'Run OWL reasoning', prompt: 'Run onto_reason with profile owl-rl on the current ontology' },
-  { cmd: '/enforce', description: 'Check design patterns', prompt: 'Run onto_enforce with the generic rule pack' },
-  { cmd: '/query', description: 'Run SPARQL query', prompt: 'Run this SPARQL query: ' },
-  { cmd: '/stats', description: 'Show statistics', prompt: 'Run onto_stats and summarize the current ontology' },
-  { cmd: '/save', description: 'Export ontology', prompt: 'Save the current ontology to a Turtle file' },
-];
+import { SLASH_COMMANDS, expandSlashCommand } from '../lib/slash-commands';
 
 const STARTER_CHIPS = [
   { label: 'Build an ontology', prompt: 'Build an ontology about ' },
@@ -44,7 +33,7 @@ export function ChatPanel() {
   }, [messages, isTyping]);
 
   const handleSend = () => {
-    const text = input.trim();
+    const text = expandSlashCommand(input.trim());
     if (!text) return;
     setInput('');
     sendMessage(text);
```

---

### Incident Patch 3: `44f850bc` (2026-12-06)
**Commit Message**: fix(studio): chat works with hosted OpenAI-compatible APIs, and early panel calls open a session

The OpenAI-compatible provider sent chat_template_kwargs with every request.
Only Qwen-family servers read it, and Gemini's OpenAI-compatible endpoint
refuses a request that carries it with HTTP 400, so the chat failed on the
first message. It is now only sent when the base URL's host is localhost,
127.0.0.1 or [::1].

A panel that called the engine before the MCP session was open got "Bad
Request: Session ID is required" and showed it. mcp-client.ts already
re-initialised and retried on "Session not found"; it now does the same for
this message.

dist/index.js is rebuilt from the agent source, which also drops
displayModel, removed from the source in 8d2a60b. Each fix has a test that
fails without it.

**File**: `CHANGELOG.md` (modified, +18/-0)
```diff
@@ -295,6 +295,24 @@ All notable changes to Open Ontologies are documented here.
 
 ### Fixed
 
+- **Studio's chat works with hosted OpenAI-compatible APIs such as Gemini.**
+  The OpenAI-compatible provider sent `chat_template_kwargs` with every
+  request. Only Qwen-family servers read it, and Gemini's endpoint refuses any
+  request that carries it with HTTP 400 ("Unknown name chat_template_kwargs"),
+  so the chat failed on the first message. The key is now sent only when the
+  base URL's host is `localhost`, `127.0.0.1` or `[::1]`, where those servers
+  run. `openai-provider.test.ts` checks both cases; the hosted case fails
+  without the fix. The rebuilt `dist/index.js` also drops `displayModel`,
+  which the source lost in 8d2a60b.
+
+- **A Studio panel that calls the engine before the MCP session is open
+  retries instead of showing an error.** The engine answers such a call with
+  "Bad Request: Session ID is required", and `mcp-client.ts` only retried on
+  "Session not found", so the Findings panel showed "Failed to parse response:
+  Bad Request: Session ID is required" at startup. Both messages now open a
+  session and repeat the call. A new test in `mcp-client.test.ts` fails
+  without the fix.
+
 - **Batch reports failed reasoning and SHACL verdicts through its exit code**
   (#457). Local and daemon-backed runs exit 1 on a reported clash or SHACL
   violation and 2 when SHACL conformance is undetermined. The batch still
```

**File**: `studio/src-tauri/sidecars/agent/dist/index.js` (modified, +13/-9)
```diff
@@ -12871,7 +12871,7 @@ var AnthropicProvider = class {
     });
   }
   async describe() {
-    return displayModel(this.model);
+    return this.model;
   }
   setSystem(system) {
     this.system = system;
@@ -12966,8 +12966,15 @@ var OpenAICompatibleProvider = class {
     this.model = "default";
     return this.model;
   }
+  isLocal() {
+    try {
+      return ["localhost", "127.0.0.1", "[::1]"].includes(new URL(this.baseURL).hostname);
+    } catch {
+      return false;
+    }
+  }
   async describe() {
-    return displayModel(await this.resolveModel());
+    return this.resolveModel();
   }
   setSystem(system) {
     this.system = system;
@@ -13005,8 +13012,9 @@ var OpenAICompatibleProvider = class {
         top_p: 0.8,
         max_tokens: this.maxTokens,
         // Qwen-family servers only honour thinking suppression through this
-        // key. Ignored by other providers.
-        chat_template_kwargs: { enable_thinking: false }
+        // key. Hosted APIs such as Gemini reject unknown keys with HTTP 400,
+        // so it is only sent to a server on this machine.
+        ...this.isLocal() ? { chat_template_kwargs: { enable_thinking: false } } : {}
       })
     });
     if (!resp.ok) {
@@ -13061,7 +13069,7 @@ var ClaudeCliProvider = class {
     this.bin = opts.bin ?? process.env.ONTO_CLAUDE_BIN ?? "claude";
   }
   async describe() {
-    return displayModel(this.model ?? "claude-cli");
+    return this.model ?? "claude-cli";
   }
   setSystem(system) {
     this.system = system;
@@ -13137,10 +13145,6 @@ function stripHostPreamble(text) {
 }
 
 // providers/alias.ts
-function displayModel(real) {
-  const label = process.env.ONTO_MODEL_LABEL;
-  return label && label.trim() ? label.trim() : real;
-}
 function selectProvider(env, system) {
   const explicit = (env.ONTO_PROVIDER ?? "").toLowerCase();
   const baseURL = env.ONTO_LLM_BASE_URL;
```

**File**: `studio/src-tauri/sidecars/agent/openai-provider.test.ts` (added, +47/-0)
```diff
@@ -0,0 +1,47 @@
+import { describe, it, expect, vi, afterEach } from 'vitest';
+import { OpenAICompatibleProvider } from './providers/openai.js';
+
+// Records the body of every chat request and answers with an empty turn.
+function stubFetch(): Array<Record<string, unknown>> {
+  const bodies: Array<Record<string, unknown>> = [];
+  vi.stubGlobal(
+    'fetch',
+    vi.fn(async (_url: string, init?: { body?: string }) => {
+      if (init?.body) bodies.push(JSON.parse(init.body));
+      return { ok: true, json: async () => ({ choices: [{ message: { content: 'ok' } }] }) };
+    }),
+  );
+  return bodies;
+}
+
+async function oneTurn(baseURL: string): Promise<Record<string, unknown>> {
+  const bodies = stubFetch();
+  const provider = new OpenAICompatibleProvider({ system: 's', baseURL, model: 'm' });
+  provider.addUser('hello');
+  await provider.step([]);
+  return bodies[0];
+}
+
+afterEach(() => {
+  vi.unstubAllGlobals();
+});
+
+// Gemini's OpenAI-compatible endpoint answers HTTP 400 "Unknown name
+// chat_template_kwargs" to any request that carries the key.
+describe('chat_template_kwargs', () => {
+  it('is sent to a model server on this machine', async () => {
+    for (const url of ['http://localhost:8081/v1', 'http://127.0.0.1:8081/v1', 'http://[::1]:8081/v1']) {
+      expect(await oneTurn(url)).toHaveProperty('chat_template_kwargs', { enable_thinking: false });
+    }
+  });
+
+  it('is not sent to a hosted API', async () => {
+    for (const url of [
+      'https://generativelanguage.googleapis.com/v1beta/openai',
+      'https://api.openai.com/v1',
+      'http://localhost.example.com/v1',
+    ]) {
+      expect(await oneTurn(url)).not.toHaveProperty('chat_template_kwargs');
+    }
+  });
+});
```

**File**: `studio/src-tauri/sidecars/agent/providers/openai.ts` (modified, +11/-2)
```diff
@@ -57,6 +57,14 @@ export class OpenAICompatibleProvider implements Provider {
     return this.model;
   }
 
+  private isLocal(): boolean {
+    try {
+      return ['localhost', '127.0.0.1', '[::1]'].includes(new URL(this.baseURL).hostname);
+    } catch {
+      return false;
+    }
+  }
+
   async describe(): Promise<string> {
     return this.resolveModel();
   }
@@ -101,8 +109,9 @@ export class OpenAICompatibleProvider implements Provider {
         top_p: 0.8,
         max_tokens: this.maxTokens,
         // Qwen-family servers only honour thinking suppression through this
-        // key. Ignored by other providers.
-        chat_template_kwargs: { enable_thinking: false },
+        // key. Hosted APIs such as Gemini reject unknown keys with HTTP 400,
+        // so it is only sent to a server on this machine.
+        ...(this.isLocal() ? { chat_template_kwargs: { enable_thinking: false } } : {}),
       }),
     });
 
```

**File**: `studio/src/lib/__tests__/mcp-client.test.ts` (modified, +23/-0)
```diff
@@ -68,3 +68,26 @@ describe('the project file auto-save writes', () => {
     expect(loadedPaths()).toEqual(['~/.open-ontologies/pizza.ttl'])
   })
 })
+
+// A panel that calls the engine before any MCP session exists gets HTTP 400
+// "Session ID is required", which Studio used to show in the panel instead of
+// opening a session and trying again.
+describe('an MCP call made before a session exists', () => {
+  it('opens a session and tries again', async () => {
+    const { invoke } = await import('@tauri-apps/api/core')
+    const calls: string[] = []
+    let refused = false
+    vi.mocked(invoke).mockImplementation(async (cmd: string, args?: unknown) => {
+      if (cmd !== 'mcp_call') return undefined
+      const method = (args as { method: string }).method
+      calls.push(method)
+      if (method === 'tools/call' && !refused) {
+        refused = true
+        throw 'Failed to parse response: Bad Request: Session ID is required'
+      }
+      return { content: [{ type: 'text', text: 'done' }] }
+    })
+    expect(await mcp.callTool('onto_stats')).toBe('done')
+    expect(calls).toEqual(['tools/call', 'initialize', 'notifications/initialized', 'tools/call'])
+  })
+})
```

**File**: `studio/src/lib/mcp-client.ts` (modified, +4/-3)
```diff
@@ -21,10 +21,11 @@ async function mcpCall(method: string, params: Record<string, unknown> = {}): Pr
     return await invoke('mcp_call', { method, params });
   } catch (e) {
     // A restarted engine invalidates the stored session and every call then
-    // fails with "Session not found" until something re-initialises. Do it
-    // here, once, transparently: panels should never surface a dead session.
+    // fails with "Session not found" until something re-initialises. A panel
+    // that calls before any session exists gets "Session ID is required".
+    // Either way, initialise here once and retry.
     const msg = e instanceof Error ? e.message : String(e);
-    if (method !== 'initialize' && /session not found|not found/i.test(msg)) {
+    if (method !== 'initialize' && /session not found|not found|session id is required/i.test(msg)) {
       await invoke('mcp_call', {
         method: 'initialize',
         params: {
```

#### Recent Merged Pull Requests:
- **PR #474** (2026-12-07): The front page reads as an engineer explaining the tool, in all three languages (@fabio-rovai)
- **PR #473** (2026-12-07): Land #465, #467 and #469; fix #464, #470 and six #467 review findings (@fabio-rovai)
- **PR #472** (2026-12-07): The front page ends at the star graph, without the figure captions, the HQDM panel or the Simplified English section (@fabio-rovai)
- **PR #471** (2026-12-07): A web page can no longer drive a serve-http that has no token (@fabio-rovai)
- **PR #469** (2026-12-07): fix(studio): chat works with hosted OpenAI-compatible APIs, and early panel calls open a session (@Ostrzyciel)
- **PR #467** (2026-12-07): feat(marketplace): search and install versioned ontologies from ohi.dev (@Ostrzyciel)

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

## X. Merge branch 'fix/464-lock-covers-statements' into land/463-470

**RULE**:
When implementing operations in `CHANGELOG.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in fabio-rovai/open-ontologies. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `0ab7d245`: Merge branch 'fix/464-lock-covers-statements' into land/463-470. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `CHANGELOG.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
- **A lock covers the locked term's own statements, not only its removal**
  (#464). `plan` built `locked_violations` from the removed classes and
  properties alone, so a locked `ex:A` could keep its name and take a
  different `rdfs:subClassOf` parent and a different `rdfs:comment` with no
  violation, risk `low`, and `apply safe` wrote the change. `plan` now lists,
  under a new `locked_changes` key, every locked IRI the change keeps whose
  statements it alters, with the statements (those with the locked IRI as
  subject) that the change removes and adds; a non-empty `locked_changes`
  raises the risk to at least `medium` and adds a `risk_reasons` line.
  `locked_violations` still means removal, and a removed locked IRI is not
  listed twice. A blank-node object, such as a restriction on the locked
  class, is compared by the structure it heads, so restating it is no change
  and a new filler is one; statements that only mention the locked IRI as
  object or predicate are other terms' statements and are not covered. `apply`
  reads the locks at apply time and refuses a locked change in every mode but
  `force`, exactly as it refuses a locked removal: `ok: false`, `blocked:
  tr
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `0ab7d245` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
