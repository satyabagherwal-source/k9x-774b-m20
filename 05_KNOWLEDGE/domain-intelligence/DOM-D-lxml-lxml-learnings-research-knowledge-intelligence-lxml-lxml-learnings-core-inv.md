# Domain D — Research & Knowledge Intelligence: Research & Knowledge Intelligence: lxml-lxml-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "lxml-lxml-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-15T11:41:36.977Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-lxml-lxml-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [lxml-lxml-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-15T11:41:36.977Z`  
> **Learning ID**: `LEARN-EVO-lxml-lxml-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain D (Research & Knowledge Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), H (Technical Construction Intelligence), I (Content & Information Intelligence), G (Architecture Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 88%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from lxml-lxml-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/lxml-lxml-learnings.md`  
> **Source**: github ([https://github.com/lxml/lxml](https://github.com/lxml/lxml))  
> **Source Version**: `bedd5205`  
> **License**: BSD-3-Clause  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-15T11:40:53.638Z  
> **Learning ID**: `learn-github-lxml-lxml`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): lxml/lxml

> **Canonical Artifact**: `07_PROJECT_LEARNING/lxml-lxml-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/lxml/lxml](https://github.com/lxml/lxml))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-15T11:40:53.475Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `lxml/lxml`
- **Description**: The lxml XML toolkit for Python
- **Primary Language / Ecosystem**: Python
- **Discovered Manifests / Configurations**: pyproject.toml
- **Stars / Engagement**: 3087 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: pyproject.toml.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `benchmark/bench_etree.py`
```
import copy
from io import BytesIO
from itertools import islice, repeat

import pytest

# lxml.etree, or xml.etree.ElementTree with --lib=et.
from trees import (
    ALL_TREES, SEARCH_TAG, TEXT, UTEXT, attribute_variants, etree, on_trees,
    text_attribute_variants, text_variants, get_tree,
)

# Variant combinations for the benchmarks that run on many trees and variants.
# Dropped from the full matrix, as redundant: tree 1 (same size as tree 2, same
# per-element work), and text/attribute pairs that only add a unicode and
# attribute mix on top of the pairs below.
SERIAL_TREES = on_trees(2, 3, 4)
SERIAL_VARIANTS = text_attribute_variants((1, 0), (2, 0), (1, 1))
COPY_VARIANTS = text_attribute_variants((0, 0), (1, 0), (2, 0), (1, 1))


############################################################
# Reading elements
############################################################

@on_trees(4)
def test_iter_children(benchmark, root):
    def run():
        for child in root:
            pass
    benchmark(run)


@on_trees(4)
def test_iter_children_reversed(benchmark, root):
    def run():
        for child in reversed(root):
            pass
    benchmark(run)


@on_trees(4)
def test_first_child(benchmark, root):
    def run():
        for i in range(1000):
            child = root[0]
    benchmark(run)


@on_trees(4)
def test_last_child(benchmark, root):
    def run():
        for i in range(1000):
            child = root[-1]
    benchmark(run)


@on_trees(2)
def test_middle_child(benchmark, root):
    def run():
        pos = len(root) // 2
        for i in range(1000):
            child = root[pos]
    benchmark(run)


@on_trees(2)
def test_len(benchmark, children):
    def run():
        for child in children:
            for _ in map(len, repeat(child, 20)):
                pass
    benchmark(run)


@on_trees(2)
def test_tag(benchmark, children):
    def run():
        for child in children:
            child.tag
    benchmark(run)


@on_trees(2)
def test_tag_repeat(benchmark, children):
    def run():
        for child in children:
            for i in range(100):
                child.tag
    benchmark(run)


@on_trees(2)
@text_variants(0, 1, 2)
def test_text(benchmark, children):
    def run():
        for child in children:
            child.text
    benchmark(run)


@on_trees(2)
@text_variants(0, 1, 2)
def test_text_repeat(benchmark, children):
    def run():
        for child in children:
            for i in range(100):
                child.text
    benchmark(run)


@on_trees(2)
@attribute_variants(1)
def test_get_attributes(benchmark, children):
    def run():
        for child in children:
            child.get('bla1')
            child.get('{attr}test1')
    benchmark(run)


@pytest.mark.lxml_only
@on_trees(2)
def test_root_getchildren(benchmark, root):
    benchmark(root.getchildren)


@on_trees(2)
def test_root_list_children(benchmark, root):
    benchmark(list, root)


@pytest.mark.lxml_only
@on_trees(1)
def test_getchildren(benchmark, children):
    def run():
        for child in children:
            child.getchildren()
    benchmark(run)


@on_trees(1)
def test_get_children_slice(benchmark, children):
    def run():
        for child in children:
            child[:]
    benchmark(run)


@on_trees(1)
def test_get_children_slice_2x(benchmark, children):
    def run():
        for child in children:
            child[:]
            child[:]
    benchmark(run)


@pytest.mark.lxml_only
@on_trees(2)
def test_index(benchmark, root):
    def run():
        for child in root:
            root.index(child)
    benchmark(run)


@pytest.mark.lxml_only
@on_trees(2)
def test_index_slice(benchmark, root):
    def run():
        for child in root[5:100]:
            root.index(child, 5, 100)
    benchmark(run)


@pytest.mark.lxml_only
@on_trees(2)
def test_index_slice_neg(benchmark, root):
    def run():
        for child in root[-100:-5]:
            root.index(child, start=-100, stop=-5)
    benchmark(run)


############################################################
# Creating elements
############################################################

@on_trees(2)
def test_makeelement(benchmark, children):
    def run():
        empty_attrib = {}
        for child in children:
            child.makeelement('{test}test', empty_attrib)
    benchmark(run)


@on_trees(2)
def test_create_elements(benchmark, children):
    Element = etree.Element

    def run():
        for child in children:
            Element('{test}test')
    benchmark(run)


############################################################
# Modifying the tree
############################################################

def two_fresh_trees():
    "Setup function for `run_mutating()` that provides copies of trees 3 and 4."
    return (copy.deepcopy(get_tree(3)), copy.deepcopy(get_tree(4))), {}


def test_append_from_document(run_mutating):
    # Moves the children of tree 4 into tree 3.
    def run(root1, root2):
        for el in root2:
            root1.append(el)
    run_mutating(run, two_fresh_trees)


def test_insert_from_document(run_mutating):
    def run(root1, root2):
        pos = len(root1) // 2
        for el in root2:
            root1.insert(pos, el)
            pos = pos + 1
    run_mutating(run, two_fresh_trees)


@ALL_TREES
def test_rotate_children(run_mutating, fresh_root):
    def run(root):
        for i in range(50):
            el = root[0]
            del root[0]
            root.append(el)
    run_mutating(run, fresh_root)


@on_trees(2)
def test_reorder(run_mutating, fresh_root):
    def run(root):
        for i in range(1, len(root) // 2, 3):
            el = root[0]
            del root[0]
            root[-i:-i] = [el]
    run_mutating(run, fresh_root)


@on_trees(2)
def test_reorder_slice(run_mutating, fresh_root):
    def run(root):
        for i in range(1, len(root) // 2, 3):
            els = root[0:1]
            del root[0]
            root[-i:-i] = els
    run_mutating(run, fresh_root)


@ALL_TREES
def test_clear(run_mutating, fresh_root):
    def run(root):
        root.clear()
    run_mutating(run, fresh_root)


@on_trees(2)
def test_create_subelements(run_mutating, fresh_children):
    def run(children):
        SubElement = etree.SubElement
        for child in children:
            SubElement(child, '{test}test')
    run_mutating(run, fresh_children)


@on_trees(2)
def test_append_elements(run_mutating, fresh_children):
    def run(children):
        Element = etree.Element
        for child in children:
            el = Element('{test}test')
            child.append(el)
    run_mutating(run, fresh_children)


@on_trees(2)
def test_replace_children_element(run_mutating, fresh_children):
    def run(children):
        Element = etree.Element
        for child in children:
            el = Element('{test}test')
            child[:] = [el]
    run_mutating(run, fresh_children)


@on_trees(2)
def test_replace_children(run_mutating, fresh_children):
    def run(children):
        els = [etree.Element("newchild")]
        for child in children:
            child[:] = els
    run_mutating(run, fresh_children)


@on_trees(2)
def test_remove_children(run_mutating, fresh_root):
    def run(root):
        for child in islice(root, 0, 2**30, 7):
            root.remove(child)
    run_mutating(run, fresh_root)


@on_trees(2)
def test_remove_children_reversed(run_mutating, fresh_root):
    def run(root):
        for child in islice(reversed(root), 0, 2**30, 7):
            root.remove(child)
    run_mutating(run, fresh_root)


@on_trees(2)
def test_set_attributes(run_mutating, fresh_children):
    def run(children):
        for child in children:
            child.set('a', 'bla')
    run_mutating(run, fresh_children)


@on_trees(2)
def test_setget_attributes(run_mutating, fresh_children):
    def run(children):
        for child in children:
            child.set('a', 'bla')
        for child in children:
            child.get('a')
    run_mutating(run, fresh_children)


@on_trees(2)
def test_set_text(run_mutating, fresh_children):
    def run(children):
        text = TEXT
        for child in children:
            child.text = text
    run_mutating(run, fresh_children)


@on_trees(2)
def test_set_utext(run_mutating, fresh_children):
    def run(children):
        text = UTEXT
        for child in children:
            child.text = text
    run_mutating(run, fresh_children)


############################################################
# Copying
############################################################

@ALL_TREES
@COPY_VARIANTS
def test_deepcopy(benchmark, children):
    def run():
        for child in islice(children, 0, 2**30, 7):
            copy.deepcopy(child)
    benchmark(run)


@ALL_TREES
@COPY_VARIANTS
def test_deepcopy_all(benchmark, root):
    benchmark(copy.deepcopy, root)


############################################################
# Serialisation and parsing
############################################################

@SERIAL_TREES
@text_variants(1)
def test_tostring_text_ascii(benchmark, root):
    benchmark(etree.tostring, root, method="text")


@SERIAL_TREES
@text_variants(1, 2)
def test_tostring_text_unicode(benchmark, root):
    benchmark(etree.tostring, root, method="text", encoding='unicode')


@SERIAL_TREES
@text_variants(1, 2)
def test_tostring_text_utf16(benchmark, root):
    benchmark(etree.tostring, root, method="text", encoding='UTF-16')


@pytest.mark.lxml_only
@SERIAL_TREES
@text_variants(1, 2)
def test_tostring_text_utf8_with_tail(benchmark, children):
    def run():
        for child in children:
            etree.tostring(child, method="text", encoding='UTF-8', with_tail=True)
    benchmark(run)


@SERIAL_TREES
@SERIAL_VARIANTS
def test_tostring_utf8(benchmark, root):
    benchmark(etree.tostring, root, encoding='UTF-8')


@SERIAL_TREES
@SERIAL_VARIANTS
def test_tostring_utf16(benchmark, root):
    benchmark(etree.tostring, root, encoding='UTF-16')


@SERIAL_TREES
@SERIAL_VARIANTS

```

### Core Architecture Module: `benchmark/bench_objectify.py`
```
import pytest
from lxml import etree, objectify

import trees
from trees import ALL_TREES, on_trees, text_variants

# The whole module needs lxml, so --lib=et deselects it.
pytestmark = pytest.mark.lxml_only

_objectify_trees = {}


@pytest.fixture
def source_tree(tree_no, text_no, attrs_no):
    "The shared tree, parsed into objectify elements."
    key = (tree_no, text_no, attrs_no)
    if key not in _objectify_trees:
        parser = etree.XMLParser(remove_blank_text=True)
        parser.set_element_class_lookup(objectify.ObjectifyElementClassLookup())
        _objectify_trees[key] = etree.XML(trees.get_xml(*key), parser)
    return _objectify_trees[key]


@pytest.fixture
def children(source_tree):
    # Slicing an objectify element returns its same-tag siblings, not its children.
    return source_tree.getchildren()


# The attribute lookups need a "{abc}zzzzz" child, which tree 3 does not have.
ATTRIBUTE_TREES = on_trees(1, 2, 4)


@ATTRIBUTE_TREES
def test_attribute(benchmark, root):
    def run():
        for i in range(3000):
            root.zzzzz
    benchmark(run)


@ATTRIBUTE_TREES
def test_attribute_assign_int(run_mutating, fresh_root):
    def run(root):
        for i in range(3000):
            root.XYZ = 5
    run_mutating(run, fresh_root)


@ATTRIBUTE_TREES
def test_attribute_assign_string(run_mutating, fresh_root):
    def run(root):
        for i in range(3000):
            root.XYZ = "5"
    run_mutating(run, fresh_root)


@ATTRIBUTE_TREES
def test_attribute_cached(benchmark, root):
    def run():
        cache = root.zzzzz
        for i in range(3000):
            root.zzzzz
    benchmark(run)


@ATTRIBUTE_TREES
def test_attributes_deep(benchmark, root):
    def run():
        for i in range(3000):
            root.zzzzz['{cdefg}a00001']
    benchmark(run)


@ATTRIBUTE_TREES
def test_attributes_deep_cached(benchmark, root):
    def run():
        cache1 = root.zzzzz
        cache2 = cache1['{cdefg}a00001']
        for i in range(3000):
            root.zzzzz['{cdefg}a00001']
    benchmark(run)


@ATTRIBUTE_TREES
def test_objectpath(benchmark, root):
    def run():
        path = objectify.ObjectPath(".zzzzz")
        for i in range(3000):
            path(root)
    benchmark(run)


@ATTRIBUTE_TREES
def test_objectpath_deep(benchmark, root):
    def run():
        path = objectify.ObjectPath(".zzzzz.{cdefg}a00001")
        for i in range(3000):
            path(root)
    benchmark(run)


@ATTRIBUTE_TREES
def test_objectpath_deep_cached(benchmark, root):
    def run():
        cache1 = root.zzzzz
        cache2 = cache1['{cdefg}a00001']
        path = objectify.ObjectPath(".zzzzz.{cdefg}a00001")
        for i in range(3000):
            path(root)
    benchmark(run)


@ALL_TREES
@text_variants(0, 1, 2)
def test_annotate(run_mutating, fresh_root):
    def run(root):
        objectify.annotate(root)
    run_mutating(run, fresh_root)


@ALL_TREES
def test_descendantpaths(benchmark, root):
    benchmark(root.descendantpaths)


@ATTRIBUTE_TREES
@text_variants(1)
def test_type_inference(benchmark, root):
    def run():
        el = root.aaaaa
        for i in range(1000):
            el.getchildren()
    benchmark(run)


@ATTRIBUTE_TREES
@text_variants(1)
def test_type_inference_annotated(run_mutating, fresh_root):
    def run(root):
        el = root.aaaaa
        objectify.annotate(el)
        for i in range(1000):
            el.getchildren()
    run_mutating(run, fresh_root)


@ALL_TREES
def test_elementmaker(benchmark, children):
    def run():
        E = objectify.E
        for child in children:
            root = E.this(
                "test",
                E.will(
                    E.do("nothing"),
                    E.special,
                )
            )
    benchmark(run)

```

### Core Architecture Module: `benchmark/bench_setup.py`
```
"""Tree setup times, the grid in doc/performance.txt.

These benchmarks add 24 benchmarks that regression checks do not need, so they
only run with ``--setup-times``.
"""

import pytest

import trees
from trees import ALL_TREES, attribute_variants, text_variants

pytestmark = pytest.mark.setup_times


@ALL_TREES
@text_variants(0, 1, 2)
@attribute_variants(0, 1)
def test_build_tree(benchmark, tree_no, text_no, attrs_no):
    benchmark(trees.build_tree, tree_no, text_no, attrs_no)

```

### Core Architecture Module: `benchmark/bench_xpath.py`
```
import pytest
from lxml import etree

from trees import ALL_TREES

# The whole module needs lxml, so --lib=et deselects it.
pytestmark = pytest.mark.lxml_only


@ALL_TREES
def test_xpath_class(benchmark, children):
    def run():
        xpath = etree.XPath("./*[1]")
        for child in children:
            xpath(child)
    benchmark(run)


@ALL_TREES
def test_xpath_class_repeat(benchmark, children):
    def run():
        for child in children:
            xpath = etree.XPath("./*[1]")
            xpath(child)
    benchmark(run)


@ALL_TREES
def test_xpath_element(benchmark, root):
    def run():
        xpath = etree.XPathElementEvaluator(root)
        for child in root:
            xpath("./*[1]")
    benchmark(run)


@ALL_TREES
def test_xpath_method(benchmark, children):
    def run():
        for child in children:
            child.xpath("./*[1]")
    benchmark(run)


@ALL_TREES
def test_multiple_xpath_or(benchmark, children):
    def run():
        xpath = etree.XPath(".//p:a00001|.//p:b00001|.//p:c00001", namespaces={'p': 'cdefg'})
        for child in children:
            xpath(child)
    benchmark(run)


@ALL_TREES
def test_multiple_iter_tag(benchmark, children):
    def run():
        for child in children:
            list(child.iter("{cdefg}a00001"))
            list(child.iter("{cdefg}b00001"))
            list(child.iter("{cdefg}c00001"))
    benchmark(run)


def return_child(_, elements):
    if elements:
        return elements[0][0]
    else:
        return ()


@ALL_TREES
def test_xpath_old_extensions(benchmark, children):
    extensions = {("test", "child"): return_child}

    def run():
        xpath = etree.XPath("t:child(.)", namespaces={"t": "test"}, extensions=extensions)
        for child in children:
            xpath(child)
    benchmark(run)


@ALL_TREES
def test_xpath_extensions(benchmark, children):
    def run():
        etree.FunctionNamespace("testns")["t"] = return_child
        try:
            xpath = etree.XPath("test:t(.)", namespaces={"test": "testns"})
            for child in children:
                xpath(child)
        finally:
            del etree.FunctionNamespace("testns")["t"]
    benchmark(run)

```

### Core Architecture Module: `benchmark/bench_xslt.py`
```
import pytest
from lxml import etree

from trees import ALL_TREES

# The whole module needs lxml, so --lib=et deselects it.
pytestmark = pytest.mark.lxml_only

STYLESHEET = """\
<xsl:stylesheet version="1.0"
   xmlns:l="test"
   xmlns:xsl="http://www.w3.org/1999/XSL/Transform">
  <l:data>TEST</l:data>
  <xsl:template match="/">
    <l:result>
      <xsl:for-each select="*/*">
        <l:test><xsl:copy-of select="document('')//l:data/text()"/></l:test>
      </xsl:for-each>
    </l:result>
  </xsl:template>
</xsl:stylesheet>
"""


@ALL_TREES
def test_xslt_document(benchmark, root):
    def run():
        transform = etree.XSLT(etree.XML(STYLESHEET))
        transform(root)
    benchmark(run)

```

### Core Architecture Module: `benchmark/report.py`
```
"""Write pytest-benchmark JSON comparisons as a Markdown table."""

import argparse
import json


def read_benchmarks(filename):
    with open(filename) as report_file:
        report = json.load(report_file)
    return {
        result["fullname"]: result
        for result in report["benchmarks"]
    }


def time_unit(results):
    values = [
        result["stats"][metric]
        for report in results
        for result in report.values()
        for metric in ("min", "median")
    ]
    largest = max(values)
    if largest >= 1:
        return "s", 1
    if largest >= 1e-3:
        return "ms", 1e-3
    if largest >= 1e-6:
        return "µs", 1e-6
    return "ns", 1e-9


def display_name(result):
    name = result["name"]
    return name.removeprefix("test_")


def format_time(result, metric, scale):
    if result is None:
        return ""
    return f"{result['stats'][metric] / scale:.4f}"


def format_change(baseline, current, metric):
    if baseline is None or current is None:
        return ""
    base_time = baseline["stats"][metric]
    if base_time == 0:
        return ""
    change = (current["stats"][metric] / base_time - 1) * 100
    return f"{change:+.1f}%{warn_difference(change, max_margin=5)}"


def warn_difference(difference, max_margin):
    abs_difference = abs(difference)
    is_better = difference < 0

    if abs_difference < max_margin:
        return ''
    elif abs_difference < max_margin * 2:
        return ' \N{BLACK MEDIUM DOWN-POINTING TRIANGLE}' if is_better else ' \N{UP-POINTING RED TRIANGLE}'
    elif abs_difference < max_margin * 3:
        return ' \N{LARGE GREEN CIRCLE}' if is_better else ' \N{LARGE RED CIRCLE}'
    else:
        return ' \N{LARGE GREEN SQUARE}' if is_better else ' \N{LARGE RED SQUARE}'


def generate_markdown(baseline, current):
    unit, scale = time_unit((baseline, current))
    headers = [
        "Benchmark", f"Base min ({unit})", f"HEAD min ({unit})", "Δ min",
        f"Base median ({unit})", f"HEAD median ({unit})", "Δ median",
    ]
    rows = []
    for fullname in sorted(baseline.keys() | current.keys()):
        base_result = baseline.get(fullname)
        current_result = current.get(fullname)
        name = display_name(current_result or base_result).replace("|", "\\|")
        rows.append([
            name,
            format_time(base_result, "min", scale),
            format_time(current_result, "min", scale),
            format_change(base_result, current_result, "min"),
            format_time(base_result, "median", scale),
            format_time(current_result, "median", scale),
            format_change(base_result, current_result, "median"),
        ])

    yield "| " + " | ".join(headers) + " |\n"
    yield "| " + " | ".join("---" for _ in headers) + " |\n"
    for row in rows:
        yield "| " + " | ".join(row) + " |\n"


def main():
    parser = argparse.ArgumentParser(description=__doc__)
    parser.add_argument("baseline", help="pytest-benchmark JSON from the base run")
    parser.add_argument("current", help="pytest-benchmark JSON from the HEAD run")
    args = parser.parse_args()

    baseline = read_benchmarks(args.baseline)
    current = read_benchmarks(args.current)
    print("".join(generate_markdown(baseline, current)), end="")


if __name__ == "__main__":
    main()

```

### Core Architecture Module: `benchmark/trees.py`
```
"""Test trees and parametrization helpers shared by the benchmarks.

Four tree shapes are available, each in three text variants (none, ASCII,
unicode) and two attribute variants (none, some).  Trees are built once per
session and must not be modified by read-only benchmarks.  Benchmarks that
modify a tree work on a deep copy that the "fresh_*" fixtures create outside
of the measured code.
"""

import itertools
import string
import xml.etree.ElementTree as ElementTree

import pytest
from lxml import etree

LIBRARIES = {'lxml': etree, 'et': ElementTree}

ATOZ = string.ascii_lowercase

TEXT = "some ASCII text"
UTEXT = "some klingon: "
ATTRIBUTES = {
    '{attr}test1': TEXT,
    '{attr}test2': TEXT,
    'bla1': TEXT,
    'bla2': TEXT,
    'bla3': TEXT,
}

SEARCH_TAG = "{cdefg}a00001"

TEXTS = (None, TEXT, UTEXT)
ATTRIBUTE_SETS = ({}, ATTRIBUTES)


############################################################
# Tree builders
############################################################

def _tree1(text, attributes):
    "Tree with 26 2nd level and 520 3rd level children."
    SubElement = etree.SubElement
    root = etree.Element('{abc}rootnode')
    for ch1 in ATOZ:
        el = SubElement(root, "{abc}" + ch1 * 5, attributes)
        el.text = text
        for ch2 in ATOZ:
            tag = "{cdefg}%s00001" % ch2
            for _ in range(20):
                SubElement(el, tag).tail = text
    return root


def _tree2(text, attributes):
    "Tree with 520 2nd level and 26 3rd level children."
    SubElement = etree.SubElement
    root = etree.Element('{abc}rootnode')
    for ch1 in ATOZ:
        for _ in range(20):
            el = SubElement(root, "{abc}" + ch1 * 5, attributes)
            el.text = text
            for ch2 in ATOZ:
                SubElement(el, "{cdefg}%s00001" % ch2).tail = text
    return root


def _tree3(text, attributes):
    "Tree of depth 7 with 3 children per node."
    SubElement = etree.SubElement
    root = etree.Element('{abc}rootnode')
    children = [root]
    for _ in range(7):
        children = [SubElement(c, "{cdefg}a%05d" % (i % 8), attributes)
                    for i, c in enumerate(itertools.chain(children, children, children))]
    for child in children:
        child.text = text
        child.tail = text
    return root


def _tree4(text, attributes):
    "Small tree with 26 2nd level and 2 3rd level children."
    SubElement = etree.SubElement
    root = etree.Element('{abc}rootnode')
    for ch1 in ATOZ:
        el = SubElement(root, "{abc}" + ch1 * 5, attributes)
        el.text = text
        SubElement(el, "{cdefg}a00001", attributes).tail = text
        SubElement(el, "{cdefg}z00000", attributes).tail = text
    return root


_BUILDERS = {1: _tree1, 2: _tree2, 3: _tree3, 4: _tree4}

_tree_cache = {}


def use_library(name):
    "Build the trees with the library 'lxml' or 'et' (xml.etree.ElementTree).  The default is 'lxml'."
    global etree
    etree = LIBRARIES[name]
    _tree_cache.clear()


def build_tree(tree_no, text_no=0, attrs_no=0):
    "Build a new tree for the given variants."
    return _BUILDERS[tree_no](TEXTS[text_no], ATTRIBUTE_SETS[attrs_no])


def get_tree(tree_no, text_no=0, attrs_no=0):
    "Return the shared tree for the given variants.  Do not modify it."
    key = (tree_no, text_no, attrs_no)
    try:
        return _tree_cache[key]
    except KeyError:
        tree = _tree_cache[key] = build_tree(*key)
        return tree


def get_xml(tree_no, text_no=0, attrs_no=0):
    "Return the shared tree serialized as UTF-8 bytes."
    return etree.tostring(get_tree(tree_no, text_no, attrs_no), encoding='UTF-8')


############################################################
# Parametrization helpers
############################################################

_TEXT_IDS = {0: 'notext', 1: 'text', 2: 'utext'}
_ATTRS_IDS = {0: 'noattrs', 1: 'attrs'}


def on_trees(*numbers):
    "Run the benchmark on the given trees (1-4)."
    return pytest.mark.parametrize("tree_no", numbers, ids=[f"T{n}" for n in numbers])


def text_variants(*numbers):
    "Run the benchmark with the given text variants (0: none, 1: ASCII, 2: unicode)."
    return pytest.mark.parametrize("text_no", numbers, ids=[_TEXT_IDS[n] for n in numbers])


def attribute_variants(*numbers):
    "Run the benchmark with the given attribute variants (0: none, 1: some)."
    return pytest.mark.parametrize("attrs_no", numbers, ids=[_ATTRS_IDS[n] for n in numbers])


def text_attribute_variants(*pairs):
    "Run the benchmark with the given (text, attributes) variant pairs."
    return pytest.mark.parametrize(
        "text_no, attrs_no", pairs,
        ids=[f"{_TEXT_IDS[t]}-{_ATTRS_IDS[a]}" for t, a in pairs])


ALL_TREES = on_trees(1, 2, 3, 4)

```

### Core Architecture Module: `doc/api/conf.py`
```
import os
import sys
from datetime import date
sys.path.insert(0, os.path.abspath('../../src'))

from lxml import __version__ as lxml_version

# -- Project information -----------------------------------------------------

project = 'lxml'
copyright = f'{date.today().year}, lxml dev team'
author = 'lxml dev team'
version = lxml_version


# -- General configuration ---------------------------------------------------

extensions = [
    'sphinx.ext.autodoc',
    'sphinx.ext.viewcode',
    #'sphinx_rtd_theme',
    'sphinx_book_theme',
]

language = 'en'

exclude_patterns = ['_build']


# -- Options for HTML output -------------------------------------------------

#html_theme = 'sphinx_rtd_theme'
html_theme = 'sphinx_book_theme'

html_logo = '../html/python-xml.png'

# Add any paths that contain custom static files (such as style sheets) here,
# relative to this directory. They are copied after the builtin static files,
# so a file named "default.css" will overwrite the builtin "default.css".
#html_static_path = ['_static']

html_theme_options = {
    'collapse_navigation': False,
    'titles_only': True,
}

# -- Extension configuration -------------------------------------------------

autodoc_default_options = {
    'ignore-module-all': True,
    'private-members': True,
    'inherited-members': True,
}

autodoc_member_order = 'groupwise'

intersphinx_mapping = {
    "lxml": ("https://lxml.de/apidoc/", None),
}

# -- Options for todo extension ----------------------------------------------

# If true, `todo` and `todoList` produce output, else they produce nothing.
#todo_include_todos = True

```

### Core Architecture Module: `doc/mkhtml.py`
```
from __future__ import absolute_import

from docstructure import SITE_STRUCTURE, HREF_MAP, BASENAME_MAP
from lxml.etree import (parse, fromstring, ElementTree,
                        Element, SubElement, XPath, XML)
import glob
import hashlib
import os
import re
import sys
import copy
import shutil
import textwrap
import subprocess

from io import open as open_file

RST2HTML_OPTIONS = " ".join([
    '--no-toc-backlinks',
    '--strip-comments',
    '--language en',
    '--date',
    ])

XHTML_NS = 'http://www.w3.org/1999/xhtml'
htmlnsmap = {"h": XHTML_NS}

find_head = XPath("/h:html/h:head[1]", namespaces=htmlnsmap)
find_body = XPath("/h:html/h:body[1]", namespaces=htmlnsmap)
find_title = XPath("/h:html/h:head/h:title/text()", namespaces=htmlnsmap)
find_title_tag = XPath("/h:html/h:head/h:title", namespaces=htmlnsmap)
find_headings = XPath("//h:h1[not(@class)]//text()", namespaces=htmlnsmap)
find_heading_tag = XPath("//h:h1[@class = 'title'][1]", namespaces=htmlnsmap)
find_menu = XPath("//h:ul[@id=$name]", namespaces=htmlnsmap)
find_page_end = XPath("/h:html/h:body/h:div[last()]", namespaces=htmlnsmap)

find_words = re.compile(r'(\w+)').findall
replace_invalid = re.compile(r'[-_/.\s\\]').sub


def make_menu_section_head(section, menuroot):
    section_id = section + '-section'
    section_head = menuroot.xpath("//ul[@id=$section]/li", section=section_id)
    if not section_head:
        ul = SubElement(menuroot, "ul", id=section_id)
        section_head = SubElement(ul, "li")
        title = SubElement(section_head, "span", {"class":"section title"})
        title.text = section
    else:
        section_head = section_head[0]
    return section_head


def build_menu(tree, basename, section_head):
    page_title = find_title(tree)
    if page_title:
        page_title = page_title[0]
    else:
        page_title = replace_invalid('', basename.capitalize())
    build_menu_entry(page_title, basename+".html", section_head,
                     headings=find_headings(tree))


def build_menu_entry(page_title, url, section_head, headings=None):
    page_id = replace_invalid(' ', os.path.splitext(url)[0]) + '-menu'
    ul = SubElement(section_head, "ul", {"class":"menu foreign", "id":page_id})

    title = SubElement(ul, "li", {"class":"menu title"})
    a = SubElement(title, "a", href=url)
    a.text = page_title

    if headings:
        subul = SubElement(title, "ul", {"class":"submenu"})
        for heading in headings:
            li = SubElement(subul, "li", {"class":"menu item"})
            try:
                ref = heading.getparent().getparent().get('id')
            except AttributeError:
                ref = None
            if ref is None:
                ref = '-'.join(find_words(replace_invalid(' ', heading.lower())))
            a = SubElement(li, "a", href=url+'#'+ref)
            a.text = heading


def merge_menu(tree, menu, name):
    menu_root = copy.deepcopy(menu)
    tree.getroot()[1][0].insert(0, menu_root)  # html->body->div[class=document]
    for el in menu_root.iter():
        tag = el.tag
        if tag[0] != '{':
            el.tag = "{http://www.w3.org/1999/xhtml}" + tag
    current_menu = find_menu(
        menu_root, name=replace_invalid(' ', name) + '-menu')
    if not current_menu:
        current_menu = find_menu(
            menu_root, name=replace_invalid('-', name) + '-menu')
    if current_menu:
        for submenu in current_menu:
            submenu.set("class", submenu.get("class", "").
                        replace("foreign", "current"))
    return tree


def inject_flatter_button(tree):
    head = tree.xpath('h:head[1]', namespaces=htmlnsmap)[0]
    script = SubElement(head, '{%s}script' % XHTML_NS, type='text/javascript')
    script.text = """
    (function() {
        var s = document.createElement('script');
        var t = document.getElementsByTagName('script')[0];
        s.type = 'text/javascript';
        s.async = true;
        s.src = 'http://api.flattr.com/js/0.6/load.js?mode=auto';
        t.parentNode.insertBefore(s, t);
    })();
"""
    script.tail = '\n'
    intro_div = tree.xpath('h:body//h:div[@id = "introduction"][1]', namespaces=htmlnsmap)[0]
    intro_div.insert(-1, XML(
        '<p style="text-align: center;">Like working with lxml? '
        'Happy about the time that it just saved you? <br />'
        'Show your appreciation with <a href="http://flattr.com/thing/268156/lxml-The-Python-XML-Toolkit">Flattr</a>.<br />'
        '<a class="FlattrButton" style="display:none;" rev="flattr;button:compact;" href="https://lxml.de/"></a>'
        '</p>'
        ))


def inject_donate_buttons(lxml_path, rst2html_script, tree):
    command = ([sys.executable, rst2html_script]
               + RST2HTML_OPTIONS.split() + [os.path.join(lxml_path, 'README.rst')])
    rst2html = subprocess.Popen(command, stdout=subprocess.PIPE)
    stdout, _ = rst2html.communicate()
    readme = fromstring(stdout)

    intro_div = tree.xpath('h:body//h:div[@id = "introduction"][1]',
                           namespaces=htmlnsmap)[0]
    support_div = readme.xpath('h:body//h:div[@id = "support-the-project"][1]',
                               namespaces=htmlnsmap)[0]
    intro_div.append(support_div)

    finance_div = readme.xpath('h:body//h:div[@id = "project-income-report"][1]',
                               namespaces=htmlnsmap)[0]
    legal = readme.xpath('h:body//h:div[@id = "legal-notice-for-donations"][1]',
                         namespaces=htmlnsmap)[0]
    last_div = tree.xpath('h:body//h:div//h:div', namespaces=htmlnsmap)[-1]
    last_div.addnext(finance_div)
    finance_div.addnext(legal)


def inject_banner(parent):
    banner = parent.makeelement('div', {'class': 'banner'})
    parent.insert(0, banner)

    banner_image = SubElement(banner, 'div', {'class': "banner_image"})
    SubElement(banner_image, 'img', src="python-xml-title.png")

    banner_text = SubElement(banner, 'div', {'class': "banner_link"})
    banner_link = SubElement(banner_text, 'a', href="index.html#support-the-project")
    banner_link.text = "Like the tool? "
    SubElement(banner_link, 'br', {'class': "first"}).tail = "Help making it better! "
    SubElement(banner_link, 'br', {'class': "second"}).tail = "Your donation helps!"


def rest2html(script, source_path, dest_path, stylesheet_url):
    command = ('%s %s %s --stylesheet=%s --link-stylesheet %s > %s' %
               (sys.executable, script, RST2HTML_OPTIONS,
                stylesheet_url, source_path, dest_path))
    subprocess.call(command, shell=True)


def convert_changelog(lxml_path, changelog_file_path, rst2html_script, stylesheet_url):
    f = open_file(os.path.join(lxml_path, 'CHANGES.txt'), 'r', encoding='utf-8')
    try:
        content = f.read()
    finally:
        f.close()

    links = dict(
        LP='`%s <https://bugs.launchpad.net/lxml/+bug/%s>`_',
        GH='`%s <https://github.com/lxml/lxml/issues/%s>`_',
        GHSA='`%s <https://github.com/lxml/lxml/security/advisories/%s>`_',
    )
    replace_tracker_links = re.compile('(?<= )((LP#|GH#|GHSA-)([0-9a-z-]+))').sub
    def insert_link(match):
        text, ref_type, ref_id = match.groups()
        return links[ref_type[:-1]] % (text, ref_id)
    content = replace_tracker_links(insert_link, content)

    command = [sys.executable, rst2html_script] + RST2HTML_OPTIONS.split() + [
        '--link-stylesheet', '--stylesheet', stylesheet_url ]
    out_file = open(changelog_file_path, 'wb')
    try:
        rst2html = subprocess.Popen(command, stdin=subprocess.PIPE, stdout=out_file)
        rst2html.communicate(content.encode('utf8'))
    finally:
        out_file.close()


def publish(dirname, lxml_path, release, with_donations=True):
    if not os.path.exists(dirname):
        os.mkdir(dirname)

    doc_dir = os.path.join(lxml_path, 'doc')
    script = os.path.join(doc_dir, 'rest2html.py')
    pubkey = os.path.join(doc_dir, 'pubkey.asc')
    stylesheet_file = 'style.css'

    shutil.copy(pubkey, dirname)
    # FIXME: find a way to make hashed filenames work both locally and in the versioned directories.
    stylesheet_url = stylesheet_file
    """
    style_file_pattern = "style_%s.css"
    for old_stylesheet in glob.iglob(os.path.join(dirname, style_file_pattern % "*")):
        os.unlink(old_stylesheet)
    with open(os.path.join(dirname, stylesheet_file), 'rb') as f:
        css = f.read()
        checksum = hashlib.sha256(css).hexdigest()[:32]

        stylesheet_url = style_file_pattern % checksum
        with open(os.path.join(dirname, stylesheet_url), 'wb') as out:
            out.write(css)
    """

    href_map = HREF_MAP.copy()
    changelog_basename = 'changes-%s' % release
    href_map['Release Changelog'] = changelog_basename + '.html'

    menu_js = textwrap.dedent('''
    function trigger_menu(event) {
        var sidemenu = document.getElementById("sidemenu");
        var classes = sidemenu.getAttribute("class");
        classes = (classes.indexOf(" visible") === -1) ? classes + " visible" : classes.replace(" visible", "");
        sidemenu.setAttribute("class", classes);
        event.preventDefault();
        event.stopPropagation();
    }
    function hide_menu() {
        var sidemenu = document.getElementById("sidemenu");
        var classes = sidemenu.getAttribute("class");
        if (classes.indexOf(" visible") !== -1) {
            sidemenu.setAttribute("class", classes.replace(" visible", ""));
        }
    }
    ''')

    trees = {}
    menu = Element("div", {'class': 'sidemenu', 'id': 'sidemenu'})
    SubElement(menu, 'div', {'class': 'menutrigger', 'onclick': 'trigger_menu(event)'}).text = "Menu"
    menu_div = SubElement(menu, 'div', {'class': 'menu'})
    if with_donations:
        inject_banner(menu_div)

    # build HTML pages and parse them back
    for section, text_files in SITE_STRUCTURE:
        section_head = make_menu_section_head(section, menu_div)
        for filename in text_files:
            if filename.startswith('@')
```

### Core Architecture Module: `doc/mklatex.py`
```
# The script builds the LaTeX documentation.
# Testing:
#    python mklatex.py latex .. 1.0

from docstructure import SITE_STRUCTURE, BASENAME_MAP
import os, shutil, re, sys, datetime

TARGET_FILE = "lxmldoc.tex"

RST2LATEX_OPTIONS = " ".join([
#    "--no-toc-backlinks",
    "--strip-comments",
    "--language en",
#    "--date",
#    "--use-latex-footnotes",
    "--use-latex-citations",
    "--use-latex-toc",
    "--font-encoding=T1",
    "--output-encoding=utf-8",
    "--input-encoding=utf-8",
    "--graphicx-option=pdftex",
    ])

htmlnsmap = {"h" : "http://www.w3.org/1999/xhtml"}

replace_invalid = re.compile(r'[-_/.\s\\]').sub
replace_content = re.compile(r"\{[^\}]*\}").sub

replace_epydoc_macros = re.compile(r'(,\s*amssymb|dvips\s*,\s*)').sub
replace_rst_macros = re.compile(r'(\\usepackage\{color}|\\usepackage\[[^]]*]\{hyperref})').sub

BASENAME_MAP = BASENAME_MAP.copy()
BASENAME_MAP.update({'api' : 'lxmlapi'})

# LaTeX snippets

DOCUMENT_CLASS = r"""
\documentclass[10pt,english]{report}
\usepackage[a4paper]{geometry}
\usepackage{tabularx}
\usepackage{ifthen}
\usepackage[pdftex]{graphicx}
\parindent0pt
\parskip1ex

%%% Fallback definitions for Docutils-specific commands

% providelength (provide a length variable and set default, if it is new)
\providecommand*{\DUprovidelength}[2]{
  \ifthenelse{\isundefined{#1}}{\newlength{#1}\setlength{#1}{#2}}{}
}

% docinfo (width of docinfo table)
\DUprovidelength{\DUdocinfowidth}{0.9\textwidth}

% titlereference role
\providecommand*{\DUroletitlereference}[1]{\textsl{#1}}

"""

PYGMENTS_IMPORT = r"""
\usepackage{fancyvrb}
\input{_part_pygments.tex}
"""

EPYDOC_IMPORT = r"""
\input{_part_epydoc.tex}
"""

def write_chapter(master, title, filename):
    filename = os.path.join(os.path.dirname(filename),
                            "_part_%s" % os.path.basename(filename))
    master.write(r"""
\chapter{%s}
\label{%s}
\input{%s}
""" % (title, filename, filename))


# the program ----

def rest2latex(script, source_path, dest_path):
    command = ('%s %s %s  %s > %s' %
               (sys.executable, script, RST2LATEX_OPTIONS,
                source_path, dest_path))
    os.system(command)

def build_pygments_macros(filename):
    from pygments.formatters import LatexFormatter
    text = LatexFormatter().get_style_defs()
    with open(filename, "w") as f:
        f.write(text)
        f.write('\n')

def copy_epydoc_macros(src, dest, existing_header_lines):
    doc = open(src, 'r')
    out = open(dest, "w")
    for line in doc:
        if line.startswith('%% generator') \
                or line.startswith('% generated by ') \
                or '\\begin{document}' in line \
                or '\\makeindex' in line:
            break
        if line.startswith('%') or \
                r'\documentclass' in line or \
                r'\makeindex' in line or \
                r'{inputenc}' in line:
            continue
        if line.startswith(r'\usepackage'):
            if line in existing_header_lines:
                continue
            if '{hyperref}' in line:
                line = line.replace('black', 'blue')
        out.write( replace_epydoc_macros('', line) )
    out.close()
    doc.close()

def noop(input):
    return input

counter_no = 0

def tex_postprocess(src_path, dest_path, want_header=False, process_line=noop):
    """
    Postprocessing of the LaTeX file generated from ReST.

    Reads file src_path and saves to dest_path only the true content
    (without the document header and final) - so it is suitable
    to be used as part of the longer document.

    Returns the title of document

    If want_header is set, returns also the document header (as
    the list of lines).
    """
    header = []
    add_header_line = header.append
    global counter_no
    counter_no = counter_no + 1
    counter_text = "listcnt%d" % counter_no

    search_title = re.compile(r'\\title{([^{}]*(?:{[^}]*})*)}').search
    skipping = re.compile(r'(\\end{document}|\\tableofcontents|^%)').search

    with open(src_path) as src:
        src_text = src.read()

    dest = open(dest_path, "w")

    title = search_title(src_text)
    if title:
        # remove any commands from the title
        title = re.sub(r'\\\w+({[^}]*})?', '', title.group(1))

    iter_lines = iter(src_text.splitlines())
    for l in iter_lines:
        l = process_line(l)
        if not l:
            continue
        if want_header:
            add_header_line(replace_rst_macros('', l))
        if l.startswith("\\maketitle"):
            break

    for l in iter_lines:
        l = process_line(l)
        if skipping(l):
            # To-Do minitoc instead of tableofcontents
            continue
        elif r"\hypertarget{old-versions}" in l:
            break
        elif "listcnt0" in l:
            l = l.replace("listcnt0", counter_text)
        dest.write(l + '\n')

    dest.close()

    if not title:
        raise Exception("Bueee, no title in %s" % src_path)
    return title, header

def publish(dirname, lxml_path, release):
    if not os.path.exists(dirname):
        os.mkdir(dirname)

    book_title = "lxml %s" % release

    doc_dir = os.path.join(lxml_path, 'doc')
    script = os.path.join(doc_dir, 'rest2latex.py')
    pubkey = os.path.join(doc_dir, 'pubkey.asc')

    shutil.copy(pubkey, dirname)

    # build pygments macros
    build_pygments_macros(os.path.join(dirname, '_part_pygments.tex'))

    # Used in postprocessing of generated LaTeX files
    header = []
    titles = {}

    replace_interdoc_hyperrefs = re.compile(
        r'\\href\{([^/}]+)[.]([^./}]+)\}').sub
    replace_docinternal_hyperrefs = re.compile(
        r'\\href\{\\#([^}]+)\}').sub
    replace_image_paths = re.compile(
        r'^(\\includegraphics{)').sub
    def build_hyperref(match):
        basename, extension = match.groups()
        outname = BASENAME_MAP.get(basename, basename)
        if '#' in extension:
            anchor = extension.split('#')[-1]
            return r"\hyperref[%s]" % anchor
        elif extension != 'html':
            return r'\href{https://lxml.de/%s.%s}' % (
                outname, extension)
        else:
            return r"\hyperref[_part_%s.tex]" % outname
    def fix_relative_hyperrefs(line):
        line = replace_image_paths(r'\1../html/', line)
        if r'\href' not in line:
            return line
        line = replace_interdoc_hyperrefs(build_hyperref, line)
        return replace_docinternal_hyperrefs(r'\\hyperref[\1]', line)

    # Building pages
    for section, text_files in SITE_STRUCTURE:
        for filename in text_files:
            if filename.startswith('@'):
                continue
                #page_title = filename[1:]
                #url = href_map[page_title]
                #build_menu_entry(page_title, url, section_head)

            basename = os.path.splitext(os.path.basename(filename))[0]
            basename = BASENAME_MAP.get(basename, basename)
            outname = basename + '.tex'
            outpath = os.path.join(dirname, outname)
            path = os.path.join(doc_dir, filename)

            print("Creating %s" % outname)
            rest2latex(script, path, outpath)

            final_name = os.path.join(dirname, os.path.dirname(outname),
                                      "_part_%s" % os.path.basename(outname))

            title, hd = tex_postprocess(outpath, final_name,
                                        want_header = not header,
                                        process_line=fix_relative_hyperrefs)
            if not header:
                header = hd
            titles[outname] = title

    # integrate generated API docs

    print("Integrating API docs")
    apidocsname = 'lxmlapi.tex'
    apipath = os.path.join(dirname, apidocsname)
    tex_postprocess(apipath, os.path.join(dirname, "_part_%s" % apidocsname),
                    process_line=fix_relative_hyperrefs)
    copy_epydoc_macros(apipath, os.path.join(dirname, '_part_epydoc.tex'),
                       set(header))

    # convert CHANGES.txt

    print("Integrating ChangeLog")
    find_version_title = re.compile(
        r'(.*\\section\{)([0-9][^\} ]*)\s+\(([^)]+)\)(\}.*)').search
    def fix_changelog(line):
        m = find_version_title(line)
        if m:
            line = "%sChanges in version %s, released %s%s" % m.groups()
        else:
            line = line.replace(r'\subsection{', r'\subsection*{')
        return line

    chgname = 'changes-%s.tex' % release
    chgpath = os.path.join(dirname, chgname)
    rest2latex(script,
               os.path.join(lxml_path, 'CHANGES.txt'),
               chgpath)
    tex_postprocess(chgpath, os.path.join(dirname, "_part_%s" % chgname),
                    process_line=fix_changelog)

    # Writing a master file
    print("Building %s\n" % TARGET_FILE)
    master = open( os.path.join(dirname, TARGET_FILE), "w")
    for hln in header:
        if hln.startswith(r"\documentclass"):
            #hln = hln.replace('article', 'book')
            hln = DOCUMENT_CLASS + EPYDOC_IMPORT
        elif hln.startswith(r"\begin{document}"):
            # pygments and epydoc support
            master.write(PYGMENTS_IMPORT)
        elif hln.startswith(r"\title{"):
            hln = replace_content(
                r'{%s\\\\\\vspace{1cm}\\includegraphics[width=2.5cm]{../html/tagpython-big.png}}' % book_title, hln)
        elif hln.startswith(r"\date{"):
            hln = replace_content(
                r'{%s}' % datetime.date.today().isoformat(), hln)
        elif hln.startswith("pdftitle"):
            hln = replace_content(
                r'{%s}' % book_title, hln)
        master.write(hln + '\n')

    master.write("\\setcounter{page}{2}\n")
    master.write("\\tableofcontents\n")

    for section, text_files in SITE_STRUCTURE:
        master.write("\n\n\\part{%s}\n" % section)
        for filename in text_files:
            if filename.startswith('@'):
                continue
                #print "Not yet implemen
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #652** (2026-12-14): **Match the libxml2/libxslt callback signatures exactly**
  *Symptoms*: Calling Cython callbacks through incompatible libxml2 and libxslt function pointers is undefined behavior in C and fails indirect-call sanitizers and CFI. This aligns five callback families with the C headers: xmlGenericErrorFunc (with xslt.pxd setters), xmlOutputWriteCallback, xmlHashScanner (keeping the cast for pre-2.9.8 libxml2), xmlResourceLoader (with pre-2.14 fallback typedefs), and xsltTransformFunction. On Linux x86_64 (Python 3.13, Cython 3.3.2), Clang 19 libxml2/libxslt `-Wcast-function-type-strict` warnings drop from 16 to 0, `-fsanitize=function` library reports drop from 6 to 0, and 2192 tests match baseline on libxml2 2.14.6 and 2.9.2 (without iconv/zlib); non-Linux platforms were not run.  Note: Drafted and locally tested with AI coding assistance.
  **Post-Mortem & Fix Analysis**:
  > Thanks

- **Issue #647** (2026-12-15): **Build: Download libiconv and zlib from mirrors if their sites fail**
  *Symptoms*: Without a cached archive, the `cache_libs` job downloads the library archives from the project sites, which failed three times in Benchmarks runs between 2026-12-05 and 2026-12-07:  - ftp.gnu.org did not accept connections for at least nine minutes, twice: https://github.com/lxml/lxml/actions/runs/47570684883/job/145832549291 (the red `cache_libs (ubuntu-24.04)` check of #595) and https://github.com/lxml/lxml/actions/runs/47730926750/job/146339877590. All four attempts of each reported the error of the IPv6 address that urllib tries last (`[Errno 101] Network is unreachable`, the runners have no IPv6 route). - zlib.net served an HTML page instead of zlib-1.4.tar.gz: https://github.com/lxml/lxml/actions/runs/47651258468/job/146087602710 (`Downloaded incorrect file zlib-1.4.tar.gz: size 12058, first bytes: b'<!DOCTYPE html>\n<htm'`).  If all attempts fail, this downloads libiconv through GNU's mirror redirector ftpmirror.gnu.org and zlib from its GitHub release, but only archives whose checksum is listed in `ARCHIVE_HASHES` and checked (Python 3.11+), so a mirror cannot hand out anything else. Both currently serve the listed files: libiconv-1.19.tar.gz through ftpmirror.gnu.org (which redirected to mirrors.ibiblio.org) and https://github.com/madler/zlib/releases/download/v1.4/zlib-1.4.tar.gz have the SHA-256 in `ARCHIVE_HASHES` (88dd96a8… and 02dd1597…).  Tests in `tools/test_library_downloads.py` (`python -m unittest discover -s tools -p test_library_downloads.py`, 10 tests OK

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

### Incident Patch 1: `fe7d46c2` (2026-12-10)
**Commit Message**: Tests: Run the tests that used to crash PyPy again.

test_parser_reentry_from_target(), test_pypy_proxy_collect() and
test_concurrent_proxies() pass on the PyPy versions that the CI uses,
PyPy 3.11 8.0.1 and PyPy 3.12 8.1.1.

The two thread pipeline tests no longer crash either, but they fail on
PyPy before 8.1.1: extend() raises "SystemError: <cyfunction
_Element.extend> returned NULL without setting an error" when it
iterates over an element or a child iterator, because PyPy did not let
subtypes inherit all type slots (pypy/pypy#5736, first released in
PyPy 8.1.1).  Skip them only there.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>
Claude-Session: https://claude.ai/code/session_01GwUvhmzgfkiZ6vo4uGyesN

**File**: `src/lxml/tests/test_etree.py` (modified, +0/-2)
```diff
@@ -903,7 +903,6 @@ def test_parse_premature_end_with_target(self):
         parser = XMLParser(target=etree.TreeBuilder())
         self.assertRaises(self.etree.XMLSyntaxError, fromstring, xml, parser)
 
-    @unittest.skipIf(IS_PYPY, "currently crashes PyPy")
     def test_parser_reentry_from_target(self):
         fromstring = self.etree.fromstring
         XMLParser = self.etree.XMLParser
@@ -5423,7 +5422,6 @@ def test_tostring_unicode_pretty(self):
         result = tostring(a, encoding='unicode', pretty_print=True)
         self.assertEqual(result, "<a>\n  <b/>\n  <c/>\n</a>\n")
 
-    @unittest.skipIf(IS_PYPY, "currently crashes PyPy")
     def test_pypy_proxy_collect(self):
         root = etree.Element('parent')
         etree.SubElement(root, 'child')
```

**File**: `src/lxml/tests/test_threading.py` (modified, +4/-3)
```diff
@@ -529,7 +529,6 @@ def testrun():
         # then, additionally include the main thread (and its parent dict)
         self._run_threads(10, testrun, main_func=testrun)
 
-    @unittest.skipIf(IS_PYPY, "currently crashes PyPy")
     def test_concurrent_proxies(self):
         XML = self.etree.XML
         root = XML(b'<root><a>A</a><b xmlns="test">B</b><c/></root>')
@@ -716,7 +715,8 @@ def _build_pipeline(self, item_count, *classes, **kwargs):
             last.start()
         return in_queue, start, last
 
-    @unittest.skipIf(IS_PYPY, "currently crashes PyPy")
+    @unittest.skipIf(IS_PYPY and sys.pypy_version_info < (8, 1, 1),
+                     "extend() fails with a SystemError on PyPy before 8.1.1")
     def test_thread_pipeline_thread_parse(self):
         item_count = self.item_count
         xml = self.xml.replace(b'thread', b'THREAD')  # use fresh tag names
@@ -751,7 +751,8 @@ def test_thread_pipeline_thread_parse(self):
         for i, result in enumerate(results[1:]):
             self.assertEqual(comparison, result)
 
-    @unittest.skipIf(IS_PYPY, "currently crashes PyPy")
+    @unittest.skipIf(IS_PYPY and sys.pypy_version_info < (8, 1, 1),
+                     "extend() fails with a SystemError on PyPy before 8.1.1")
     def test_thread_pipeline_global_parse(self):
         item_count = self.item_count
         xml = self.xml.replace(b'thread', b'GLOBAL')  # use fresh tag names
```

---

### Incident Patch 2: `2a3c6aae` (2026-12-10)
**Commit Message**: Add a regression test for the proxy lock deadlock in moveNodeToDocument() (GH-640)

Adds a test for https://github.com/lxml/lxml/pull/572

**File**: `src/lxml/tests/test_etree.py` (modified, +52/-0)
```diff
@@ -20,6 +20,7 @@
 import pathlib
 import platform
 import shutil
+import subprocess
 import tempfile
 import textwrap
 import zlib
@@ -5610,6 +5611,57 @@ def test_proxy_collect_siblings_text(self):
         self.assertEqual('child1', c2.getprevious().tag)
         self.assertEqual('abc', c2.getprevious().tail)
 
+    @unittest.skipIf(IS_PYPY, "relies on CPython reference counting")
+    def test_move_releases_looked_up_proxies_outside_proxy_lock(self):
+        # GH-572: moveNodeToDocument() looks up the proxies of the moved subtree
+        # while it holds the non-reentrant proxy lock.  If it releases the last
+        # reference to one of them under that lock, _Element.__del__ takes the
+        # same lock and deadlocks.
+        #
+        # An element factory of TreeBuilder returns a root element 'x' with a
+        # child 'c' from its own document.  TreeBuilder then moves 'x' into the
+        # tree without holding on to its document, so that the document is only
+        # kept alive by the proxies that moveNodeToDocument() is about to update.
+        # The moved element is still referenced by the builder.  Deallocating the
+        # document inside the locked section drops the last reference to its
+        # parser, whose finalizer clears the only other reference to 'c' there.
+        script = textwrap.dedent("""
+            from lxml import etree
+
+            holder = []
+
+            class Parser(etree.XMLParser):
+                def __del__(self):
+                    holder.clear()
+
+            def factory(tag, attrib):
+                if tag == 'root':
+                    return etree.Element(tag)
+                element = etree.fromstring('<x><c/></x>', Parser())
+                holder.append(element[0])
+                return element
+
+            builder = etree.TreeBuilder(element_factory=factory)
+            builder.start('root', {})
+            builder.start('x', {})
+            builder.end('x')
+            builder.end('root')
+            assert not holder
+        """)
+        env = dict(os.environ)
+        lxml_parent = os.path.dirname(os.path.dirname(os.path.abspath(etree.__file__)))
+        env['PYTHONPATH'] = os.pathsep.join(
+            [lxml_parent] + ([env['PYTHONPATH']] if env.get('PYTHONPATH') else []))
+
+        try:
+            result = subprocess.run(
+                [sys.executable, '-c', script], env=env, timeout=30,
+                stdout=subprocess.PIPE, stderr=subprocess.STDOUT,
+                universal_newlines=True)
+        except subprocess.TimeoutExpired:
+            self.fail("moveNodeToDocument() deadlocked on the proxy lock")
+        self.assertEqual(0, result.returncode, result.stdout)
+
     def test_parse_source_pathlike(self):
         etree = self.etree
         tounicode = self.etree.tounicode
```

---

### Incident Patch 3: `39049108` (2026-12-14)
**Commit Message**: Benchmarks: Port the benchmark suite to pytest-benchmark (GH-633)

This PR replaces the custom benchmark runner with pytest and pytest-benchmark.

- `make bench` runs the benchmarks.
- `make bench-save` and `make bench-compare` compare the current build with a saved baseline.
  If a benchmark is more than 15% slower, `bench-compare` fails.
- `make bench-docs` updates the timings in `doc/performance.txt`.
- The pytest option `--lib=et` runs the etree benchmarks against `xml.etree.ElementTree`.
  It replaces the `-a` option of the old runner.

For each Python version, the `Benchmarks` workflow compares HEAD with
`origin/master` and writes the result to the job summary.

The new suite drops 79 redundant variants of the parse, serialize and
`deepcopy` benchmarks. All benchmarks of the old suite are still in the suite.

The port corrects two errors in the old suite:

1. Some benchmarks changed the original test tree, not a copy.
  This changed the timings of all later benchmarks on that tree.
2. `bench_len` did not call `len()`, because it did not read the result of `map()`.

Total run times have drastically improved:

| Suite | Results | Full run |
|---|---|---|
| Old | 440 | 1038 s |


**File**: `.github/workflows/benchmarks.yml` (modified, +41/-9)
```diff
@@ -5,6 +5,8 @@ on:
     paths:
       - 'src/**'
       - 'benchmark/**'
+      - 'requirements.txt'
+      - 'benchmark-requirements.txt'
       - '.github/workflows/benchmarks.yml'
       - '.github/workflows/cache_libs.yml'
       - setup*.py
@@ -13,6 +15,8 @@ on:
     paths:
       - 'src/**'
       - 'benchmark/**'
+      - 'requirements.txt'
+      - 'benchmark-requirements.txt'
       - '.github/workflows/benchmarks.yml'
       - '.github/workflows/cache_libs.yml'
       - setup*.py
@@ -88,31 +92,59 @@ jobs:
             3.12
 
       - name: Run Benchmarks
+        shell: bash
         run: |
+          HEAD_SHA=$(git rev-parse HEAD)
+
           # Run benchmarks in all Python versions.
           for PYTHON in  python3.15  python3.15t  python3.12  ; do
-              ${PYTHON} -m pip install setuptools -r requirements.txt
-              # Compare against arbitrary 6.0-pre baseline revision (compatible with Cython 3.1) and current master.
-              ${PYTHON} benchmark/run_benchmarks.py  --report benchmark_results_${PYTHON}.csv \
-                  "0eb4f0029497957e58a9f15280b3529bdb18d117"  "origin/master" "HEAD"
-          done | tee benchmarks.log
+              STORAGE=benchmark_results/${PYTHON}
+              ${PYTHON} -m pip install setuptools -r requirements.txt -r benchmark-requirements.txt
+
+              # Save the timings of origin/master.
+              # Build origin/master and run the benchmark directory of HEAD against it,
+              # because master may have older benchmarks and Makefile targets.
+              git checkout -q -f --detach origin/master
+              git rm -rq benchmark
+              git checkout -q "${HEAD_SHA}" -- benchmark
+              make PYTHON=${PYTHON} CYTHON_WITH_COVERAGE= inplace
+              PYTHONPATH=src ${PYTHON} -m pytest benchmark --benchmark-storage=${STORAGE} --benchmark-save=base
+
+              # Compare HEAD against it.
+              git checkout -q -f --detach "${HEAD_SHA}"
+              make PYTHON=${PYTHON} CYTHON_WITH_COVERAGE= inplace
+              BASE=$(ls ${STORAGE}/*/*_base.json | tail -n 1)
+              PYTHONPATH=src ${PYTHON} -m pytest benchmark \
+                  --benchmark-storage=${STORAGE} --benchmark-save=compare --benchmark-compare=${BASE}
+              NEW=$(ls ${STORAGE}/*/*_compare.json | tail -n 1)
+              ${PYTHON} -m pytest_benchmark compare --between=min,median --group-by=group --name=short --sort=name \
+                  ${BASE} ${NEW} | tee benchmark_compare_${PYTHON}.txt
+              ${PYTHON} benchmark/report.py "${BASE}" "${NEW}" > benchmark_compare_${PYTHON}.md
+          done 2>&1 | tee benchmarks.log
 
       - name: Create summary
+        if: ${{ !cancelled() }}
+        shell: bash
         run: |
-          { echo "## Benchmark results:";
-            echo; python benchmark/report.py -t timings benchmark_results_*.csv;
+          shopt -s nullglob
+          { echo "## Benchmark results: origin/master vs. HEAD";
+            for RESULT in benchmark_compare_*.md; do
+                echo; echo "### ${RESULT%.md}"; echo; cat "${RESULT}";
+            done
           } >> $GITHUB_STEP_SUMMARY
 
       - name: Upload Log
+        if: ${{ !cancelled() }}
         uses: actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7.0.2
         with:
           name: benchmark_log.txt
           path: benchmarks.log
           if-no-files-found: ignore
 
       - name: Upload timings
+        if: ${{ !cancelled() }}
         uses: actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7.0.2
         with:
-          name: benchmark_results_csv
-          path: benchmark_results_*.csv
+          name: benchmark_results_json
+          path: benchmark_results/
           if-no-files-found: ignore
```

**File**: `.gitignore` (modified, +1/-0)
```diff
@@ -61,3 +61,4 @@ src/lxml/etree_api.h
 src/lxml/lxml.etree.c
 src/lxml/lxml.etree.h
 src/lxml/lxml.etree_api.h
+.benchmarks/
```

**File**: `MANIFEST.in` (modified, +2/-2)
```diff
@@ -3,7 +3,7 @@ include setup.py setupinfo.py versioninfo.py buildlibxml.py
 include patch_lxml_deplibs.py libxslt-*backport*.patch
 include test.py
 include update-error-constants.py
-include MANIFEST.in Makefile requirements.txt
+include MANIFEST.in Makefile requirements.txt benchmark-requirements.txt
 include CHANGES.txt CREDITS.txt INSTALL.txt LICENSES.txt README.rst TODO.txt
 include tools/*.py tools/manylinux/*.sh
 include src/lxml/*.c src/lxml/html/*.c
@@ -15,7 +15,7 @@ recursive-include src/lxml/isoschematron *.rng *.xsl *.txt
 recursive-include src/lxml/tests *.rng *.rnc *.xslt *.xml *.dtd *.xsd *.sch *.html *.txt
 recursive-include src/lxml/html/tests *.data *.txt
 recursive-include samples *.xml
-recursive-include benchmark *.py
+recursive-include benchmark *.py *.ini *.rst
 recursive-include doc *.py *.txt *.html *.css *.xml *.mgp pubkey.asc Makefile
 recursive-include doc/html/apidoc *.js *.png *.inv
 recursive-include doc/s5/ui *.gif *.htc *.png *.js
```

**File**: `Makefile` (modified, +37/-5)
```diff
@@ -31,7 +31,7 @@ MANYLINUX_IMAGES= \
 	musllinux_1_1_x86_64 \
     musllinux_1_1_aarch64
 
-.PHONY: all inplace rebuild-sdist sdist build require-cython wheel_manylinux wheel
+.PHONY: bench bench_inplace bench-save bench-compare bench-docs all inplace rebuild-sdist sdist build require-cython wheel_manylinux wheel
 
 all: inplace
 
@@ -112,11 +112,43 @@ gdb_test_inplace: inplace
 	@echo "file $(PYTHON)\nrun test.py" > .gdb.command
 	gdb -x .gdb.command -d src -d src/lxml
 
+# The benchmarks need the pytest plugins from benchmark-requirements.txt.
+BENCH_PYTEST=PYTHONPATH=src $(PYTHON) -m pytest benchmark
+BENCHFLAGS=
+# Fail 'bench-compare' if a benchmark gets slower than this, e.g. "mean:5%".
+BENCH_THRESHOLD?=min:15%
+
+# Coverage tracing slows down the compiled modules, so the benchmarks never use a coverage build.
+# Run "make clean" first if the modules in src/ were built with coverage.
+bench_inplace bench-save bench-compare bench-docs: CYTHON_WITH_COVERAGE=
+
 bench_inplace: inplace
-	$(PYTHON) benchmark/bench_etree.py -i
-	$(PYTHON) benchmark/bench_xpath.py -i
-	$(PYTHON) benchmark/bench_xslt.py -i
-	$(PYTHON) benchmark/bench_objectify.py -i
+	$(BENCH_PYTEST) $(BENCHFLAGS)
+
+# Save the timings of the current build as the baseline for 'bench-compare'.
+bench-save: inplace
+	$(BENCH_PYTEST) --benchmark-save=base $(BENCHFLAGS)
+
+# Compare against the latest 'bench-save' run of the current Python and print a one-line-per-benchmark table.
+# The table is printed even if a benchmark exceeds BENCH_THRESHOLD, and the target then still fails.
+bench-compare: inplace
+	@dir=.benchmarks/`$(PYTHON) -c 'from pytest_benchmark.utils import get_machine_id; print(get_machine_id())'`; \
+	base=`ls $$dir/*_base.json | tail -n 1`; \
+	$(BENCH_PYTEST) --benchmark-save=compare --benchmark-compare=$$base \
+		--benchmark-compare-fail=$(BENCH_THRESHOLD) $(BENCHFLAGS); \
+	status=$$?; \
+	new=`ls $$dir/*_compare.json | tail -n 1`; \
+	$(PYTHON) -m pytest_benchmark compare --between=min,median --group-by=group --name=short --sort=name $$base $$new; \
+	exit $$status
+
+# Refresh the timings in doc/performance.txt, for lxml and for xml.etree.ElementTree.
+# This runs every benchmark plus the tree setup times and rewrites the doc file in place.
+# The timings go to .benchmarks/doc/ and not into the saved runs of 'bench-compare'.
+bench-docs: inplace
+	mkdir -p .benchmarks/doc
+	$(BENCH_PYTEST) --setup-times --benchmark-json=.benchmarks/doc/lxml.json $(BENCHFLAGS)
+	$(BENCH_PYTEST) --setup-times --lib=et --benchmark-json=.benchmarks/doc/et.json $(BENCHFLAGS)
+	$(PYTHON) doc/update_performance_results.py .benchmarks/doc/lxml.json .benchmarks/doc/et.json
 
 ftest_build: build
 	$(PYTHON) test.py -f $(TESTFLAGS) $(TESTOPTS)
```

**File**: `benchmark-requirements.txt` (added, +2/-0)
```diff
@@ -0,0 +1,2 @@
+pytest>=8.0
+pytest-benchmark>=5.1
```

**File**: `benchmark/README.rst` (added, +94/-0)
```diff
@@ -0,0 +1,94 @@
+lxml benchmarks
+===============
+
+The benchmarks are pytest tests that use the ``benchmark`` fixture. pytest-benchmark
+runs them.
+
+Setup
+-----
+
+Build lxml in place and install the benchmark dependencies::
+
+    python -m pip install -r requirements.txt -r benchmark-requirements.txt
+    make inplace
+
+``make bench`` builds lxml in place, runs every benchmark with pytest-benchmark
+and prints a table of timings. pytest-benchmark calibrates the number of rounds
+for each benchmark, so a benchmark runs many times. The build never uses coverage
+tracing. ``BENCHFLAGS`` passes extra options to pytest, for example
+``make bench BENCHFLAGS="-k xpath"``.
+
+``python -m pytest benchmark --benchmark-disable`` calls each benchmark once
+without timing it, which checks that the benchmarks work. Run it with
+``PYTHONPATH=src`` for an in-place build.
+
+Compare two versions locally
+----------------------------
+
+1. Save the timings of the baseline, for example on ``master``::
+
+       make bench-save
+
+2. Switch to your change and compare::
+
+       make bench-compare
+
+``bench-compare`` builds lxml in place, runs the benchmarks and compares them with the
+latest saved run. It exits with an error if a benchmark is more than 15% slower
+in its fastest round. Choose another threshold with
+``make bench-compare BENCH_THRESHOLD=mean:5%``. The format is ``STAT:PERCENT``,
+as in the pytest-benchmark option ``--benchmark-compare-fail``.
+
+The saved runs are in ``.benchmarks/``. Timings on a laptop are noisy, so close other
+programs and repeat a run before trusting a small difference.
+
+Refresh the timings in the documentation
+----------------------------------------
+
+``doc/performance.txt`` (published as ``performance.html``) lists timings for lxml
+and for ``xml.etree.ElementTree`` ("cET"), plus the tree setup times::
+
+    make bench-docs
+
+This builds lxml in place, runs the benchmarks for both libraries and rewrites the
+numbers in ``doc/performance.txt``. The raw results are in ``.benchmarks/doc/``.
+Review the diff, because the numbers depend on the machine. It takes a while, as
+pytest-benchmark calibrates each benchmark.
+
+The make target uses these options, which also work directly:
+
+- ``--lib=et`` runs the etree benchmarks against ``xml.etree.ElementTree``. Benchmarks
+  that need lxml (XPath, XSLT, objectify and the lxml-only parts of the etree API) are
+  marked ``lxml_only`` and deselected. The default is ``--lib=lxml``.
+- ``--setup-times`` adds the tree setup benchmarks of ``bench_setup.py``. They fill
+  the setup grid of the page and stay off by default, because regression checks do not
+  need them.
+- ``--benchmark-json=FILE`` saves the results for ``doc/update_performance_results.py``.
+  The make target does not use ``--benchmark-save``, so it leaves the baseline of
+  ``bench-compare`` alone.
+
+The script matches results to the lines of the page by benchmark name, tree and
+configuration. It leaves a line unchanged and prints it if the run has no matching
+benchmark, for example for combinations that the pytest benchmarks no longer run.
+
+The benchmark workflow on pull requests
+---------------------------------------
+
+The ``Benchmarks`` workflow runs on every pull request and every push that changes the
+sources, the benchmarks or the build. For Python 3.15, 3.15t
+and 3.12 it builds ``origin/master`` in place and saves the timings, builds the
+checked out revision and compares it with the saved timings. The comparison table is in
+the job summary, and the raw timings and the log are artifacts of the run. The job does
+not fail if a benchmark gets slower, because timings on shared runners are noisy.
+
+Write a benchmark
+-----------------
+
+- Put benchmarks in ``bench_*.py`` and name the functions ``test_*``.
+- Time only the operation. Build trees with the fixtures in ``conftest.py`` and
+  the helpers in ``trees.py``. The trees are shared between benchmarks, so a
+  benchmark must not change them.
+- Use the ``run_mutating`` fixture for benchmarks that modify a tree. It calls the
+  benchmark with a fresh copy of the tree for each round and keeps the copy out of the timing.
+- Keep the number of parameter combinations small, because pytest-benchmark runs each
+  benchmark many times.
```

**File**: `benchmark/bench_etree.py` (modified, +523/-368)
```diff
@@ -1,495 +1,650 @@
 import copy
 from io import BytesIO
-from itertools import *
+from itertools import islice, repeat
 
-import benchbase
-from benchbase import (with_attributes, with_text, onlylib,
-                       serialized, children, nochange,
-                       anytree, widetree, widesubtree)
+import pytest
+
+# lxml.etree, or xml.etree.ElementTree with --lib=et.
+from trees import (
+    ALL_TREES, SEARCH_TAG, TEXT, UTEXT, attribute_variants, etree, on_trees,
+    text_attribute_variants, text_variants, get_tree,
+)
+
+# Variant combinations for the benchmarks that run on many trees and variants.
+# Dropped from the full matrix, as redundant: tree 1 (same size as tree 2, same
+# per-element work), and text/attribute pairs that only add a unicode and
+# attribute mix on top of the pairs below.
+SERIAL_TREES = on_trees(2, 3, 4)
+SERIAL_VARIANTS = text_attribute_variants((1, 0), (2, 0), (1, 1))
+COPY_VARIANTS = text_attribute_variants((0, 0), (1, 0), (2, 0), (1, 1))
 
-TEXT  = "some ASCII text"
-UTEXT = u"some klingon: \uF8D2"
 
 ############################################################
-# Benchmarks
+# Reading elements
 ############################################################
 
-class BenchMark(benchbase.TreeBenchMark):
-    @anytree
-    @nochange
-    def bench_iter_children(self, root):
+@on_trees(4)
+def test_iter_children(benchmark, root):
+    def run():
         for child in root:
             pass
+    benchmark(run)
 
-    @anytree
-    @nochange
-    def bench_iter_children_reversed(self, root):
+
+@on_trees(4)
+def test_iter_children_reversed(benchmark, root):
+    def run():
         for child in reversed(root):
             pass
+    benchmark(run)
+
 
-    @anytree
-    @nochange
-    def bench_first_child(self, root):
-        for i in self.repeat1000:
+@on_trees(4)
+def test_first_child(benchmark, root):
+    def run():
+        for i in range(1000):
             child = root[0]
+    benchmark(run)
 
-    @anytree
-    @nochange
-    def bench_last_child(self, root):
-        for i in self.repeat1000:
+
+@on_trees(4)
+def test_last_child(benchmark, root):
+    def run():
+        for i in range(1000):
             child = root[-1]
+    benchmark(run)
+
 
-    @widetree
-    @nochange
-    def bench_middle_child(self, root):
+@on_trees(2)
+def test_middle_child(benchmark, root):
+    def run():
         pos = len(root) // 2
-        for i in self.repeat1000:
+        for i in range(1000):
             child = root[pos]
+    benchmark(run)
+
 
-    @nochange
-    @with_attributes(False)
-    @with_text(text=True)
-    def bench_tostring_text_ascii(self, root):
-        self.etree.tostring(root, method="text")
-
-    @nochange
-    @with_attributes(False)
-    @with_text(text=True, utext=True)
-    def bench_tostring_text_unicode(self, root):
-        self.etree.tostring(root, method="text", encoding='unicode')
-
-    @nochange
-    @with_attributes(False)
-    @with_text(text=True, utext=True)
-    def bench_tostring_text_utf16(self, root):
-        self.etree.tostring(root, method="text", encoding='UTF-16')
-
-    @nochange
-    @with_attributes(False)
-    @with_text(text=True, utext=True)
-    @onlylib('lxe')
-    @children
-    def bench_tostring_text_utf8_with_tail(self, children):
+@on_trees(2)
+def test_len(benchmark, children):
+    def run():
         for child in children:
-            self.etree.tostring(child, method="text",
-                                encoding='UTF-8', with_tail=True)
-
-    @nochange
-    @with_attributes(True, False)
-    @with_text(text=True, utext=True)
-    def bench_tostring_utf8(self, root):
-        self.etree.tostring(root, encoding='UTF-8')
-
-    @nochange
-    @with_attributes(True, False)
-    @with_text(text=True, utext=True)
-    def bench_tostring_utf16(self, root):
-        self.etree.tostring(root, encoding='UTF-16')
-
-    @nochange
-    @with_attributes(True, False)
-    @with_text(text=True, utext=True)
-    def bench_tostring_utf8_unicode_XML(self, root):
-        xml = self.etree.tostring(root, encoding='UTF-8').decode('UTF-8')
-        self.etree.XML(xml)
-
-    @nochange
-    @with_attributes(True, False)
-    @with_text(text=True, utext=True)
-    def bench_write_utf8_parse_bytesIO(self, root):
-        f = BytesIO()
-        self.etree.ElementTree(root).write(f, encoding='UTF-8')
-        f.seek(0)
-        self.etree.parse(f)
+            for _ in map(len, repeat(child, 20)):
+                pass
+    benchmark(run)
 
-    @with_attributes(True, False)
-    @with_text(text=True, utext=True)
-    @serialized
-    def bench_parse_bytesIO(self, root_xml):
-        f = BytesIO(root_xml)
-        self.etree.parse(f)
-
-    @with_attributes(True, False)
-    @with_text(text=True, utext=True)
-    @serialized
-    def bench_XML(self, root_xml):
-        self.etree.XML(root_xml)
-
-    @with_attributes(True, False)
-    @with_text(text=True, utext=True)
-    @serialized
-    def bench_iterparse_bytesIO(self, root_
```

**File**: `benchmark/bench_objectify.py` (modified, +117/-79)
```diff
@@ -1,122 +1,160 @@
-from itertools import *
+import pytest
+from lxml import etree, objectify
 
-import benchbase
-from benchbase import (with_text, children, nochange)
+import trees
+from trees import ALL_TREES, on_trees, text_variants
 
-############################################################
-# Benchmarks
-############################################################
+# The whole module needs lxml, so --lib=et deselects it.
+pytestmark = pytest.mark.lxml_only
 
-class BenchMark(benchbase.TreeBenchMark):
-    repeat100  = range(100)
-    repeat1000 = range(1000)
-    repeat3000 = range(3000)
+_objectify_trees = {}
 
-    def __init__(self, lib):
-        from lxml import etree, objectify
-        self.objectify = objectify
+
+@pytest.fixture
+def source_tree(tree_no, text_no, attrs_no):
+    "The shared tree, parsed into objectify elements."
+    key = (tree_no, text_no, attrs_no)
+    if key not in _objectify_trees:
         parser = etree.XMLParser(remove_blank_text=True)
-        lookup = objectify.ObjectifyElementClassLookup()
-        parser.set_element_class_lookup(lookup)
-        super(BenchMark, self).__init__(etree, parser)
-
-    @nochange
-    def bench_attribute(self, root):
-        "1 2 4"
-        for i in self.repeat3000:
+        parser.set_element_class_lookup(objectify.ObjectifyElementClassLookup())
+        _objectify_trees[key] = etree.XML(trees.get_xml(*key), parser)
+    return _objectify_trees[key]
+
+
+@pytest.fixture
+def children(source_tree):
+    # Slicing an objectify element returns its same-tag siblings, not its children.
+    return source_tree.getchildren()
+
+
+# The attribute lookups need a "{abc}zzzzz" child, which tree 3 does not have.
+ATTRIBUTE_TREES = on_trees(1, 2, 4)
+
+
+@ATTRIBUTE_TREES
+def test_attribute(benchmark, root):
+    def run():
+        for i in range(3000):
             root.zzzzz
+    benchmark(run)
+
 
-    def bench_attribute_assign_int(self, root):
-        "1 2 4"
-        for i in self.repeat3000:
+@ATTRIBUTE_TREES
+def test_attribute_assign_int(run_mutating, fresh_root):
+    def run(root):
+        for i in range(3000):
             root.XYZ = 5
+    run_mutating(run, fresh_root)
+
 
-    def bench_attribute_assign_string(self, root):
-        "1 2 4"
-        for i in self.repeat3000:
+@ATTRIBUTE_TREES
+def test_attribute_assign_string(run_mutating, fresh_root):
+    def run(root):
+        for i in range(3000):
             root.XYZ = "5"
+    run_mutating(run, fresh_root)
 
-    @nochange
-    def bench_attribute_cached(self, root):
-        "1 2 4"
+
+@ATTRIBUTE_TREES
+def test_attribute_cached(benchmark, root):
+    def run():
         cache = root.zzzzz
-        for i in self.repeat3000:
+        for i in range(3000):
             root.zzzzz
+    benchmark(run)
+
 
-    @nochange
-    def bench_attributes_deep(self, root):
-        "1 2 4"
-        for i in self.repeat3000:
+@ATTRIBUTE_TREES
+def test_attributes_deep(benchmark, root):
+    def run():
+        for i in range(3000):
             root.zzzzz['{cdefg}a00001']
+    benchmark(run)
 
-    @nochange
-    def bench_attributes_deep_cached(self, root):
-        "1 2 4"
+
+@ATTRIBUTE_TREES
+def test_attributes_deep_cached(benchmark, root):
+    def run():
         cache1 = root.zzzzz
         cache2 = cache1['{cdefg}a00001']
-        for i in self.repeat3000:
+        for i in range(3000):
             root.zzzzz['{cdefg}a00001']
+    benchmark(run)
+
 
-    @nochange
-    def bench_objectpath(self, root):
-        "1 2 4"
-        path = self.objectify.ObjectPath(".zzzzz")
-        for i in self.repeat3000:
+@ATTRIBUTE_TREES
+def test_objectpath(benchmark, root):
+    def run():
+        path = objectify.ObjectPath(".zzzzz")
+        for i in range(3000):
             path(root)
+    benchmark(run)
+
 
-    @nochange
-    def bench_objectpath_deep(self, root):
-        "1 2 4"
-        path = self.objectify.ObjectPath(".zzzzz.{cdefg}a00001")
-        for i in self.repeat3000:
+@ATTRIBUTE_TREES
+def test_objectpath_deep(benchmark, root):
+    def run():
+        path = objectify.ObjectPath(".zzzzz.{cdefg}a00001")
+        for i in range(3000):
             path(root)
+    benchmark(run)
 
-    @nochange
-    def bench_objectpath_deep_cached(self, root):
-        "1 2 4"
+
+@ATTRIBUTE_TREES
+def test_objectpath_deep_cached(benchmark, root):
+    def run():
         cache1 = root.zzzzz
         cache2 = cache1['{cdefg}a00001']
-        path = self.objectify.ObjectPath(".zzzzz.{cdefg}a00001")
-        for i in self.repeat3000:
+        path = objectify.ObjectPath(".zzzzz.{cdefg}a00001")
+        for i in range(3000):
             path(root)
+    benchmark(run)
+
 
-    @with_text(text=True, utext=True, no_text=True)
-    def bench_annotate(self, root):
-        self.objectify.annotate(root)
+@ALL_TREES
+@text_variants(0, 1, 2)
+def test_annotate(run_mutating, fresh_root):
+    def run(root):
+        objectify.annotate(root)
+    run_mutating(run, fresh_root)
 
-    @nochange
-
```

#### Recent Merged Pull Requests:
- **PR #652** (2026-12-14): Match the libxml2/libxslt callback signatures exactly (@mkruskal-google)
- **PR #647** (2026-12-15): Build: Download libiconv and zlib from mirrors if their sites fail (@pylaterreur)
- **PR #645** (2026-12-11): CI: Make the PyPy jobs count, and remove outdated CI workarounds (@pylaterreur)
- **PR #642** (2026-12-14): Create the DTD before calling the doctype() method of a parser target (@marco8154)
- **PR #640** (2026-12-10): Add a regression test for the proxy lock deadlock in moveNodeToDocument() (@PLPeeters)
- **PR #638** (2026-12-11): Do not resolve character references again in the soupparser (@Nayana-Naik73)

---

## 3. Empirical Evidence & Compliance Certification
- **Evidence Provenance**: Fetched directly from verified official GitHub REST API.
- **Zero Disk Footprint**: 0 bytes of unnecessary repository bloat stored locally.
- **TOS & Free-Tier Adherence**: Request pace complied with public API guidelines without fee, penalty, or unauthorized scraping.

---

## 4. Promotion & Integration Status
- **Status**: HARVESTED_DEEP_FORENSIC
- **Master Brain Sync**: Auto-committed to local/remote Master Brain repository.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
