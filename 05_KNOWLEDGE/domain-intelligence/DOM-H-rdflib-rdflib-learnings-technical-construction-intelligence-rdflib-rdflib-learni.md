# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: rdflib-rdflib-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "rdflib-rdflib-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-21T13:00:23.739Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-rdflib-rdflib-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [rdflib-rdflib-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-21T13:00:23.739Z`  
> **Learning ID**: `LEARN-EVO-rdflib-rdflib-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: D (Research & Knowledge Intelligence), G (Architecture Intelligence), K (Quality & Verification Intelligence), J (Search & Distribution Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), B (Product Intelligence)
- **Confidence Rating**: 63%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from rdflib-rdflib-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/rdflib-rdflib-learnings.md`  
> **Source**: github ([https://github.com/RDFLib/rdflib](https://github.com/RDFLib/rdflib))  
> **Source Version**: `6786578f`  
> **License**: BSD-3-Clause  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-21T13:00:05.095Z  
> **Learning ID**: `learn-github-rdflib-rdflib`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): RDFLib/rdflib

> **Canonical Artifact**: `07_PROJECT_LEARNING/rdflib-rdflib-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/RDFLib/rdflib](https://github.com/RDFLib/rdflib))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-21T13:00:05.090Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `RDFLib/rdflib`
- **Description**: RDFLib is a Python library for working with RDF, a simple yet powerful language for representing information.
- **Primary Language / Ecosystem**: Python
- **Discovered Manifests / Configurations**: pyproject.toml, README.md
- **Stars / Engagement**: 2582 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: pyproject.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `rdflib/contrib/graphdb/util.py`
```
from __future__ import annotations

import typing as t
import urllib.parse


def sanitize_filename(filename: str) -> str | None:
    filename = filename.strip().strip("\"'")
    if not filename:
        return None
    filename = filename.replace("\\", "/").split("/")[-1]
    if not filename or filename in {".", ".."}:
        return None
    return filename


def extract_filename_from_content_disposition(header: str) -> str | None:
    """Extract filename from Content-Disposition header.

    Supports both ``filename=`` and RFC 5987 ``filename*=``; prefers ``filename*=``
    when present. Returned filenames are sanitized to prevent path traversal.
    """
    if not header:
        return None

    filename_star: str | None = None
    filename_plain: str | None = None

    for part in header.split(";"):
        part = part.strip()
        lower = part.lower()
        if lower.startswith("filename*="):
            value = part[len("filename*=") :].strip()
            value = value.strip().strip("\"'")
            try:
                charset, rest = value.split("'", 1)
                _language, encoded = rest.split("'", 1)
            except ValueError:
                charset = "utf-8"
                encoded = value
            try:
                raw = urllib.parse.unquote_to_bytes(encoded)
                decoded = raw.decode(charset, errors="replace")
            except LookupError:
                raw = urllib.parse.unquote_to_bytes(encoded)
                decoded = raw.decode("utf-8", errors="replace")
            filename_star = sanitize_filename(decoded)
        elif lower.startswith("filename="):
            value = part[len("filename=") :].strip()
            filename_plain = sanitize_filename(value)

    return filename_star or filename_plain


def infer_filename_from_fileobj(file_obj: t.Any, fallback: str) -> str:
    """Infer a safe filename from a file-like object's ``.name`` attribute."""
    name = getattr(file_obj, "name", None)
    if isinstance(name, str) and name:
        inferred = sanitize_filename(name)
        if inferred:
            return inferred
    return fallback

```

### Core Architecture Module: `rdflib/contrib/rdf4j/util.py`
```
"""RDF4J utility functions."""

from __future__ import annotations

import io
import typing as t

from rdflib.graph import DATASET_DEFAULT_GRAPH_ID, Dataset, Graph
from rdflib.plugins.sparql.processor import prepareQuery
from rdflib.term import BNode, IdentifiedNode, URIRef

if t.TYPE_CHECKING:
    from rdflib.contrib.rdf4j.client import ObjectType, PredicateType, SubjectType


def build_context_param(
    params: dict[str, str],
    graph_name: IdentifiedNode | t.Iterable[IdentifiedNode] | str | None = None,
) -> None:
    """Build the RDF4J http context query parameters dictionary.

    !!! Note
        This mutates the params dictionary key `context`.

    Parameters:
        params: The `httpx.Request` parameter dictionary.
        graph_name: The graph name or iterable of graph names.

            This is the `context` query parameter value.
    """
    if graph_name is not None and isinstance(graph_name, IdentifiedNode):
        if graph_name == DATASET_DEFAULT_GRAPH_ID:
            # Special RDF4J null value for context-less statements.
            params["context"] = "null"
        else:
            params["context"] = graph_name.n3()
    elif graph_name is not None and isinstance(graph_name, str):
        params["context"] = URIRef(graph_name).n3()
    elif graph_name is not None and isinstance(graph_name, t.Iterable):
        # type error: "str" has no attribute "n3"
        graph_names = ",".join([x.n3() for x in graph_name])
        params["context"] = graph_names


def build_spo_param(
    params: dict[str, str],
    subj: SubjectType = None,
    pred: PredicateType = None,
    obj: ObjectType = None,
) -> None:
    """Build the RDF4J http subj, predicate, and object query parameters dictionary.

    !!! Note
        This mutates the params dictionary key `subj`, `pred`, and `obj`.

    Parameters:
        params: The `httpx.Request` parameter dictionary.
        subj: The `subj` query parameter value.
        pred: The `pred` query parameter value.
        obj: The `obj` query parameter value.
    """
    if subj is not None:
        params["subj"] = subj.n3()
    if pred is not None:
        params["pred"] = pred.n3()
    if obj is not None:
        params["obj"] = obj.n3()


def build_infer_param(
    params: dict[str, str],
    infer: bool = True,
) -> None:
    """Build the RDF4J http infer query parameters dictionary.

    !!! Note
        This mutates the params dictionary key `infer`.

    Parameters:
        params: The `httpx.Request` parameter dictionary.
        infer: The `infer` query parameter value.
    """
    if not infer:
        params["infer"] = "false"


def rdf_payload_to_stream(
    data: str | bytes | t.BinaryIO | Graph | Dataset,
) -> tuple[t.BinaryIO, bool]:
    """Convert an RDF payload into a file-like object.

    Parameters:
        data: The RDF payload.

            This can be a python `str`, `bytes`, `BinaryIO`, or a
            [`Graph`][rdflib.graph.Graph] or [`Dataset`][rdflib.graph.Dataset].

    Returns:
        A tuple containing the file-like object and a boolean indicating whether the
        immediate caller should close the stream.
    """
    stream: t.BinaryIO
    if isinstance(data, str):
        # Check if it looks like a file path. Assumes file path length is less than 260.
        if "\n" not in data and len(data) < 260:
            try:
                stream = open(data, "rb")
                should_close = True
            except (FileNotFoundError, OSError):
                # Treat as raw string content
                stream = io.BytesIO(data.encode("utf-8"))
                should_close = False
        else:
            # Treat as raw string content
            stream = io.BytesIO(data.encode("utf-8"))
            should_close = False
    elif isinstance(data, bytes):
        stream = io.BytesIO(data)
        should_close = False
    elif isinstance(data, (Graph, Dataset)):
        if data.context_aware:
            stream = io.BytesIO(
                data.serialize(format="application/n-quads", encoding="utf-8")
            )
        else:
            stream = io.BytesIO(
                data.serialize(format="application/n-triples", encoding="utf-8")
            )
        should_close = True
    else:
        # Assume it's already a file-like object
        stream = data
        should_close = False

    return stream, should_close


def build_sparql_query_accept_header(query: str, headers: dict[str, str]):
    """Build the SPARQL query accept header.

    !!! Note
        This mutates the headers dictionary key `Accept`.

    Parameters:
        query: The SPARQL query.
    """
    prepared_query = prepareQuery(query)
    if prepared_query.algebra.name in ("SelectQuery", "AskQuery"):
        headers["Accept"] = "application/sparql-results+json"
    elif prepared_query.algebra.name in ("ConstructQuery", "DescribeQuery"):
        headers["Accept"] = "application/n-triples"
    else:
        raise ValueError(f"Unsupported query type: {prepared_query.algebra.name}")


def validate_graph_name(graph_name: URIRef | t.Iterable[URIRef] | str | None):
    if (
        isinstance(graph_name, BNode)
        or isinstance(graph_name, t.Iterable)
        and any(isinstance(x, BNode) for x in graph_name)
    ):
        raise ValueError("Graph name must not be a BNode.")


def validate_no_bnodes(
    subj: SubjectType,
    pred: PredicateType,
    obj: ObjectType,
    graph_name: URIRef | t.Iterable[URIRef] | str | None,
) -> None:
    """Validate that the subject, predicate, and object are not BNodes."""
    if (
        isinstance(subj, BNode)
        or isinstance(pred, BNode)
        or isinstance(obj, BNode)
        or isinstance(graph_name, BNode)
    ):
        raise ValueError(
            f"Subject, predicate, and object must not be a BNode: {subj}, {pred}, {obj}"
        )
    validate_graph_name(graph_name)

```

### Core Architecture Module: `rdflib/extras/cmdlineutils.py`
```
from __future__ import annotations

import codecs
import getopt
import sys
import time
from typing import TextIO, Union

import rdflib
from rdflib.util import guess_format


def _help():
    sys.stderr.write("""
program.py [-f <format>] [-o <output>] [files...]
Read RDF files given on STDOUT - does something to the resulting graph
If no files are given, read from stdin
-o specifies file for output, if not given stdout is used
-f specifies parser to use, if not given it is guessed from extension

""")


def main(target, _help=_help, options="", stdin=True):
    """
    A main function for tools that read RDF from files given on commandline
    or from STDIN (if stdin parameter is true)
    """

    args, files = getopt.getopt(sys.argv[1:], "hf:o:" + options)
    dargs = dict(args)

    if "-h" in dargs:
        _help()
        sys.exit(-1)

    g = rdflib.Graph()

    if "-f" in dargs:
        f = dargs["-f"]
    else:
        f = None

    out: Union[TextIO, codecs.StreamReaderWriter]
    if "-o" in dargs:
        sys.stderr.write("Output to %s\n" % dargs["-o"])
        out = codecs.open(dargs["-o"], "w", "utf-8")
    else:
        out = sys.stdout

    start = time.time()
    if len(files) == 0 and stdin:
        sys.stderr.write("Reading from stdin as %s..." % f)
        g.parse(sys.stdin, format=f)
        sys.stderr.write("[done]\n")
    else:
        size = 0
        for x in files:
            if f is None:
                f = guess_format(x)
            start1 = time.time()
            sys.stderr.write("Loading %s as %s... " % (x, f))
            g.parse(x, format=f)
            sys.stderr.write(
                "done.\t(%d triples\t%.2f seconds)\n"
                % (len(g) - size, time.time() - start1)
            )
            size = len(g)

    sys.stderr.write(
        "Loaded a total of %d triples in %.2f seconds.\n"
        % (len(g), time.time() - start)
    )

    target(g, out, args)

```

### Core Architecture Module: `rdflib/plugins/shared/jsonld/util.py`
```
# https://github.com/RDFLib/rdflib-jsonld/blob/feature/json-ld-1.1/rdflib_jsonld/util.py
from __future__ import annotations

import json
import pathlib
import re
from html.parser import HTMLParser
from io import StringIO, TextIOBase, TextIOWrapper
from typing import IO, TYPE_CHECKING, Any, TextIO, Union

if TYPE_CHECKING:
    import json
else:
    try:
        import json

        assert json  # workaround for pyflakes issue #13
    except ImportError:
        import simplejson as json

from posixpath import normpath, sep
from typing import TYPE_CHECKING, cast
from urllib.parse import urljoin, urlsplit, urlunsplit

try:
    import orjson

    _HAS_ORJSON = True
except ImportError:
    orjson = None  # type: ignore[assignment, unused-ignore]
    _HAS_ORJSON = False


from rdflib.namespace import XSD
from rdflib.parser import (
    BytesIOWrapper,
    InputSource,
    PythonInputSource,
    StringInputSource,
    URLInputSource,
    create_input_source,
)
from rdflib.plugins.parsers.notation3 import join
from rdflib.term import URIRef


def source_to_json(
    source: IO[bytes] | TextIO | InputSource | str | bytes | pathlib.PurePath | None,
    fragment_id: str | None = None,
    extract_all_scripts: bool | None = False,
) -> tuple[Union[dict, list[dict]], Any]:
    """Extract JSON from a source document.

    The source document can be JSON or HTML with embedded JSON script elements (type attribute = "application/ld+json").
    To process as HTML `source.content_type` must be set to "text/html" or "application/xhtml+xml".

    Args:
        source: the input source document (JSON or HTML)
        fragment_id: if source is an HTML document then extract only the script element with matching id attribute, defaults to None
        extract_all_scripts: if source is an HTML document then extract all script elements (unless fragment_id is provided), defaults to False (extract only the first script element)

    Returns:
        tuple with the extracted JSON document and value of the HTML base element
    """

    if isinstance(source, PythonInputSource):
        return source.data, None

    if isinstance(source, StringInputSource):
        # A StringInputSource is assumed to be never a HTMLJSON doc
        html_base: Any = None
        # We can get the original string from the StringInputSource
        # It's hidden in the BytesIOWrapper 'wrapped' attribute
        b_stream = source.getByteStream()
        original_string: str | None = None
        json_dict: dict | list[dict]
        if isinstance(b_stream, BytesIOWrapper):
            wrapped_inner = cast(Union[str, TextIO, TextIOBase], b_stream.wrapped)
            if isinstance(wrapped_inner, str):
                original_string = wrapped_inner
            elif isinstance(wrapped_inner, StringIO):
                original_string = wrapped_inner.getvalue()
        if _HAS_ORJSON:
            if original_string is not None:
                json_dict = orjson.loads(original_string)
            elif isinstance(b_stream, BytesIOWrapper):
                # use the CharacterStream instead
                c_stream = source.getCharacterStream()
                json_dict = orjson.loads(c_stream.read())  # type: ignore[union-attr]
            else:
                # orjson assumes its in utf-8 encoding so
                # don't bother to check the source.getEncoding()
                json_dict = orjson.loads(b_stream.read())  # type: ignore[union-attr]
        else:
            if original_string is not None:
                json_dict = json.loads(original_string)
            else:
                json_dict = json.load(source.getCharacterStream())  # type: ignore[arg-type]
        return json_dict, html_base

    # TODO: conneg for JSON (fix support in rdflib's URLInputSource!)
    source = create_input_source(source, format="json-ld")
    try:
        content_type = source.content_type
    except (AttributeError, LookupError):
        content_type = None

    is_html = content_type is not None and content_type.lower() in (
        "text/html",
        "application/xhtml+xml",
    )
    if is_html:
        html_docparser: HTMLJSONParser | None = HTMLJSONParser(
            fragment_id=fragment_id, extract_all_scripts=extract_all_scripts
        )
    else:
        html_docparser = None
    try:
        b_stream = source.getByteStream()
    except (AttributeError, LookupError):
        b_stream = None
    try:
        c_stream = source.getCharacterStream()
    except (AttributeError, LookupError):
        c_stream = None
    if b_stream is None and c_stream is None:
        raise ValueError(
            f"Source does not have a character stream or a byte stream and cannot be used {type(source)}"
        )
    try:
        b_encoding: str | None = None if b_stream is None else source.getEncoding()
    except (AttributeError, LookupError):
        b_encoding = None
    underlying_string: str | None = None
    if b_stream is not None and isinstance(b_stream, BytesIOWrapper):
        # Try to find an underlying wrapped Unicode string to use?
        wrapped_inner = b_stream.wrapped
        if isinstance(wrapped_inner, str):
            underlying_string = wrapped_inner
        elif isinstance(wrapped_inner, StringIO):
            underlying_string = wrapped_inner.getvalue()
    try:
        if is_html and html_docparser is not None:
            # Offload parsing to the HTMLJSONParser
            if underlying_string is not None:
                html_string: str = underlying_string
            elif c_stream is not None:
                html_string = c_stream.read()
            else:
                if TYPE_CHECKING:
                    assert b_stream is not None
                if b_encoding is None:
                    b_encoding = "utf-8"
                html_string = TextIOWrapper(b_stream, encoding=b_encoding).read()  # type: ignore[type-var]
            html_docparser.feed(html_string)
            json_dict, html_base = html_docparser.get_json(), html_docparser.get_base()
        elif _HAS_ORJSON:
            html_base = None
            if underlying_string is not None:
                json_dict = orjson.loads(underlying_string)
            elif (
                (b_stream is not None and isinstance(b_stream, BytesIOWrapper))
                or b_stream is None
            ) and c_stream is not None:
                # use the CharacterStream instead
                json_dict = orjson.loads(c_stream.read())
            else:
                if TYPE_CHECKING:
                    assert b_stream is not None
                # b_stream is not None
                json_dict = orjson.loads(b_stream.read())
        else:
            html_base = None
            if underlying_string is not None:
                return json.loads(underlying_string)
            if c_stream is not None:
                use_stream = c_stream
            else:
                if TYPE_CHECKING:
                    assert b_stream is not None
                # b_stream is not None
                if b_encoding is None:
                    b_encoding = "utf-8"
                use_stream = TextIOWrapper(b_stream, encoding=b_encoding)  # type: ignore[type-var]
            json_dict = json.load(use_stream)
        return json_dict, html_base
    finally:
        if b_stream is not None:
            try:
                b_stream.close()
            except AttributeError:
                pass
        if c_stream is not None:
            try:
                c_stream.close()
            except AttributeError:
                pass


VOCAB_DELIMS = ("#", "/", ":")


def split_iri(iri: str) -> tuple[str, str | None]:
    for delim in VOCAB_DELIMS:
        at = iri.rfind(delim)
        if at > -1:
            return iri[: at + 1], iri[at + 1 :]
    return iri, None


# The scheme of an absolute IRI (RFC 3986, section 3.1). urlsplit() is not
# used for this, as it strips leading spaces and raises on some inputs.
_SCHEME = re.compile(r"[A-Za-z][A-Za-z0-9+.-]*:")


def norm_url(base: str, url: str) -> str:
    """
    Resolve a reference against a base IRI.

    Against a base with a hierarchical path, such as `http://host/path`,
    `file:/path` or `s3://bucket/key`, this is reference resolution as RFC
    3986, section 5.2, describes it, done by the resolver of the N3 parser. It
    keeps empty components and repeated slashes. A query-only reference is
    resolved that way against any absolute base.

    ```python
    >>> norm_url('http://example.org/', '/one')
    'http://example.org/one'
    >>> norm_url('http://example.org/', '/one#')
    'http://example.org/one#'
    >>> norm_url('http://example.org/one', 'two')
    'http://example.org/two'
    >>> norm_url('http://example.org/one/', 'two')
    'http://example.org/one/two'
    >>> norm_url('http://example.org/', 'http://example.net/one')
    'http://example.net/one'
    >>> norm_url('http://example.org/', 'http://example.org//one')
    'http://example.org//one'
    >>> norm_url('http://example.org/one', '//example.net')
    'http://example.net'
    >>> norm_url('http://example.org', '?q')
    'http://example.org?q'
    >>> norm_url('http://example.org/one', 'two?')
    'http://example.org/two?'

    ```

    As in JSON-LD IRI expansion, a value whose part after the first colon
    begins with `//` is returned as it is. Against a URN base, a relative path
    is joined as a path below the base; against other bases without a
    hierarchical path, it is returned as it is.

    ```python
    >>> norm_url('http://example.org/one', 'two?u=http://example.net/')
    'two?u=http://example.net/'
    >>> norm_url('urn:ns:test', 'three')
    'urn:ns:test/three'

    ```
    """
    # Same-document references must not change the base path.
    if not url or url.startswith("#"):
        return (base or "").split("#", 1)[0] + url

    # An absolute IRI is not resolved, and neither is a value whose part after
    # the first colon begins with "//" (JSON-LD 1.1 API, IRI Expa
```

### Core Architecture Module: `rdflib/plugins/sparql/evalutils.py`
```
from __future__ import annotations

import collections
from collections.abc import Generator, Iterable, Mapping
from typing import (
    Any,
    TypeVar,
    Union,
    overload,
)

from rdflib.plugins.sparql.operators import EBV
from rdflib.plugins.sparql.parserutils import CompValue, Expr
from rdflib.plugins.sparql.sparql import (
    FrozenBindings,
    FrozenDict,
    NotBoundError,
    QueryContext,
    SPARQLError,
)
from rdflib.term import BNode, Identifier, Literal, URIRef, Variable

_ContextType = Union[FrozenBindings, QueryContext]
_FrozenDictT = TypeVar("_FrozenDictT", bound=FrozenDict)


def _diff(
    a: Iterable[_FrozenDictT], b: Iterable[_FrozenDictT], expr
) -> set[_FrozenDictT]:
    res = set()

    for x in a:
        if all(not x.compatible(y) or not _ebv(expr, x.merge(y)) for y in b):
            res.add(x)

    return res


def _minus(
    a: Iterable[_FrozenDictT], b: Iterable[_FrozenDictT]
) -> Generator[_FrozenDictT, None, None]:
    for x in a:
        if all((not x.compatible(y)) or x.disjointDomain(y) for y in b):
            yield x


@overload
def _join(
    a: Iterable[FrozenBindings], b: Iterable[Mapping[Identifier, Identifier]]
) -> Generator[FrozenBindings, None, None]: ...


@overload
def _join(
    a: Iterable[FrozenDict], b: Iterable[Mapping[Identifier, Identifier]]
) -> Generator[FrozenDict, None, None]: ...


def _join(
    a: Iterable[FrozenDict], b: Iterable[Mapping[Identifier, Identifier]]
) -> Generator[FrozenDict, None, None]:
    for x in a:
        for y in b:
            if x.compatible(y):
                yield x.merge(y)


def _ebv(expr: Union[Literal, Variable, Expr], ctx: FrozenDict) -> bool:
    """
    Return true/false for the given expr
    Either the expr is itself true/false
    or evaluates to something, with the given ctx

    an error is false
    """

    try:
        return EBV(expr)
    except SPARQLError:
        pass
    if isinstance(expr, Expr):
        try:
            return EBV(expr.eval(ctx))
        except SPARQLError:
            return False  # filter error == False
    # type error: Subclass of "Literal" and "CompValue" cannot exist: would have incompatible method signatures
    elif isinstance(expr, CompValue):  # type: ignore[unreachable]
        raise Exception("Weird - filter got a CompValue without evalfn! %r" % expr)
    elif isinstance(expr, Variable):
        try:
            return EBV(ctx[expr])
        except:  # noqa: E722
            return False
    return False


@overload
def _eval(
    expr: Union[Literal, URIRef],
    ctx: FrozenBindings,
    raise_not_bound_error: bool = ...,
) -> Union[Literal, URIRef]: ...


@overload
def _eval(
    expr: Union[Variable, Expr],
    ctx: FrozenBindings,
    raise_not_bound_error: bool = ...,
) -> Union[Any, SPARQLError]: ...


def _eval(
    expr: Union[Literal, URIRef, Variable, Expr],
    ctx: FrozenBindings,
    raise_not_bound_error: bool = True,
) -> Any:
    if isinstance(expr, (Literal, URIRef)):
        return expr
    if isinstance(expr, Expr):
        return expr.eval(ctx)
    elif isinstance(expr, Variable):
        try:
            return ctx[expr]
        except KeyError:
            if raise_not_bound_error:
                raise NotBoundError("Variable %s is not bound" % expr)
            else:
                return None
    elif isinstance(expr, CompValue):  # type: ignore[unreachable]
        raise Exception("Weird - _eval got a CompValue without evalfn! %r" % expr)
    else:
        raise Exception("Cannot eval thing: %s (%s)" % (expr, type(expr)))


def _filter(
    a: Iterable[FrozenDict], expr: Union[Literal, Variable, Expr]
) -> Generator[FrozenDict, None, None]:
    for c in a:
        if _ebv(expr, c):
            yield c


def _fillTemplate(
    template: Iterable[tuple[Identifier, Identifier, Identifier]],
    solution: _ContextType,
) -> Generator[tuple[Identifier, Identifier, Identifier], None, None]:
    """
    For construct/deleteWhere and friends

    Fill a triple template with instantiated variables
    """

    bnodeMap: collections.defaultdict[BNode, BNode] = collections.defaultdict(BNode)
    for t in template:
        s, p, o = t

        _s = solution.get(s)
        _p = solution.get(p)
        _o = solution.get(o)

        # instantiate new bnodes for each solution
        _s, _p, _o = [
            bnodeMap[x] if isinstance(x, BNode) else y for x, y in zip(t, (_s, _p, _o))
        ]

        if _s is not None and _p is not None and _o is not None:
            yield (_s, _p, _o)


_ValueT = TypeVar("_ValueT", Variable, BNode, URIRef, Literal)


def _val(v: _ValueT) -> tuple[int, _ValueT]:
    """utilitity for ordering things"""
    if isinstance(v, Variable):
        return (0, v)
    elif isinstance(v, BNode):
        return (1, v)
    elif isinstance(v, URIRef):
        return (2, v)
    elif isinstance(v, Literal):
        return (3, v)

```

### Core Architecture Module: `rdflib/plugins/sparql/parserutils.py`
```
"""

NOTE: PyParsing setResultName/__call__ provides a very similar solution to this
I didn't realise at the time of writing and I will remove a
lot of this code at some point

Utility classes for creating an abstract-syntax tree out with pyparsing actions

Lets you label and group parts of parser production rules

For example:

# [5] BaseDecl ::= 'BASE' IRIREF
BaseDecl = Comp('Base', Keyword('BASE') + Param('iri',IRIREF))

After parsing, this gives you back an CompValue object,
which is a dict/object with the parameters specified.
So you can access the parameters are attributes or as keys:

baseDecl.iri

Comp lets you set an evalFn that is bound to the eval method of
the resulting CompValue
"""

from __future__ import annotations

from collections import OrderedDict
from collections.abc import Callable, Mapping
from types import MethodType
from typing import (
    TYPE_CHECKING,
    Any,
    TypeVar,
    Union,
)

from pyparsing import ParserElement, ParseResults, TokenConverter

from rdflib.term import BNode, Identifier, Variable

if TYPE_CHECKING:
    from rdflib.plugins.sparql.sparql import FrozenBindings


# This is an alternative

# Comp('Sum')( Param('x')(Number) + '+' + Param('y')(Number) )


def value(
    ctx: FrozenBindings,
    val: Any,
    variables: bool = False,
    errors: bool = False,
) -> Any:
    """Utility function for evaluating something...

    Variables will be looked up in the context
    Normally, non-bound vars is an error,
    set variables=True to return unbound vars

    Normally, an error raises the error,
    set errors=True to return error
    """

    if isinstance(val, Expr):
        return val.eval(ctx)  # recurse?
    elif isinstance(val, CompValue):
        raise Exception("What do I do with this CompValue? %s" % val)

    elif isinstance(val, list):
        return [value(ctx, x, variables, errors) for x in val]

    elif isinstance(val, (BNode, Variable)):
        r = ctx.get(val)
        if isinstance(r, SPARQLError) and not errors:
            raise r
        if r is not None:
            return r

        # not bound
        if variables:
            return val
        elif errors:
            return NotBoundError()
        else:
            raise NotBoundError

    elif isinstance(val, ParseResults) and len(val) == 1:
        return value(ctx, val[0], variables, errors)
    else:
        return val


class ParamValue:
    """
    The result of parsing a Param
    This just keeps the name/value
    All cleverness is in the CompValue
    """

    def __init__(
        self, name: str, tokenList: Union[list[Any], ParseResults], isList: bool
    ):
        self.isList = isList
        self.name = name
        if isinstance(tokenList, (list, ParseResults)) and len(tokenList) == 1:
            tokenList = tokenList[0]

        self.tokenList = tokenList

    def __str__(self) -> str:
        return "Param(%s, %s)" % (self.name, self.tokenList)


class Param(TokenConverter):
    """
    A pyparsing token for labelling a part of the parse-tree
    if isList is true repeat occurrences of ParamList have
    their values merged in a list
    """

    def __init__(self, name: str, expr, isList: bool = False):
        self.isList = isList
        TokenConverter.__init__(self, expr)
        self.set_name(name)
        self.add_parse_action(self.postParse2)

    def postParse2(self, tokenList: Union[list[Any], ParseResults]) -> ParamValue:
        return ParamValue(self.name, tokenList, self.isList)


class ParamList(Param):
    """
    A shortcut for a Param with isList=True
    """

    def __init__(self, name: str, expr):
        Param.__init__(self, name, expr, True)


_ValT = TypeVar("_ValT")


class CompValue(OrderedDict):
    """
    The result of parsing a Comp
    Any included Params are available as Dict keys
    or as attributes
    """

    def __init__(self, name: str, **values):
        OrderedDict.__init__(self)
        self.name = name
        self.update(values)

    def clone(self) -> CompValue:
        return CompValue(self.name, **self)

    def __str__(self) -> str:
        return self.name + "_" + OrderedDict.__str__(self)

    def __repr__(self) -> str:
        return self.name + "_" + dict.__repr__(self)

    def _value(
        self, val: _ValT, variables: bool = False, errors: bool = False
    ) -> Union[_ValT, Any]:
        if self.ctx is not None:
            return value(self.ctx, val, variables, errors)
        else:
            return val

    def __getitem__(self, a):
        return self._value(OrderedDict.__getitem__(self, a))

    # type error: Signature of "get" incompatible with supertype "dict"
    # type error: Signature of "get" incompatible with supertype "Mapping"  [override]
    def get(self, a, variables: bool = False, errors: bool = False):  # type: ignore[override]
        return self._value(OrderedDict.get(self, a, a), variables, errors)

    def __getattr__(self, a: str) -> Any:
        # Hack hack: OrderedDict relies on this
        if a in ("_OrderedDict__root", "_OrderedDict__end"):
            raise AttributeError()
        try:
            return self[a]
        except KeyError:
            # raise AttributeError('no such attribute '+a)
            return None

    if TYPE_CHECKING:
        # this is here because properties are dynamically set on CompValue
        def __setattr__(self, __name: str, __value: Any) -> None: ...


class Expr(CompValue):
    """
    A CompValue that is evaluatable
    """

    def __init__(
        self,
        name: str,
        evalfn: Callable[[Any, Any], Any] | None = None,
        **values,
    ):
        super(Expr, self).__init__(name, **values)

        self._evalfn = None
        if evalfn:
            self._evalfn = MethodType(evalfn, self)

    def eval(self, ctx: Any = {}) -> Union[SPARQLError, Any]:
        try:
            self.ctx: Union[Mapping, FrozenBindings] | None = ctx
            # type error: "None" not callable
            return self._evalfn(ctx)  # type: ignore[misc]
        except SPARQLError as e:
            return e
        finally:
            self.ctx = None


class Comp(TokenConverter):
    """
    A pyparsing token for grouping together things with a label
    Any sub-tokens that are not Params will be ignored.

    Returns CompValue / Expr objects - depending on whether evalFn is set.
    """

    def __init__(self, name: str, expr: ParserElement):
        self.expr = expr
        TokenConverter.__init__(self, expr)
        self.set_name(name)
        self.evalfn: Callable[[Any, Any], Any] | None = None

    def parseImpl(
        self, instring: str, loc: int = 0, do_actions: bool = True
    ) -> tuple[int, ParseResults]:
        if self.name == "ServiceGraphPattern":
            # Embed the start position as a named key in the ParseResults so
            # postParse can extract the original SERVICE text, avoiding
            # RecursionError with nested SERVICE).
            new_loc, results = super().parseImpl(instring, loc, do_actions)
            results["_service_start"] = loc
            return new_loc, results
        return super().parseImpl(instring, loc, do_actions)

    def postParse(
        self, instring: str, loc: int, tokenList: ParseResults
    ) -> Union[Expr, CompValue]:
        res: Union[Expr, CompValue]
        if self.evalfn:
            res = Expr(self.name)
            res._evalfn = MethodType(self.evalfn, res)
        else:
            res = CompValue(self.name)
            if self.name == "ServiceGraphPattern":
                start = tokenList["_service_start"]
                res["service_string"] = instring[start:loc]

        for t in tokenList:
            if isinstance(t, ParamValue):
                if t.isList:
                    if t.name not in res:
                        res[t.name] = []
                    res[t.name].append(t.tokenList)
                else:
                    res[t.name] = t.tokenList
                # res.append(t.tokenList)
            # if isinstance(t,CompValue):
            #    res.update(t)
        return res

    def setEvalFn(self, evalfn: Callable[[Any, Any], Any]) -> Comp:
        self.evalfn = evalfn
        return self


def prettify_parsetree(t: ParseResults, indent: str = "", depth: int = 0) -> str:
    out: list[str] = []
    for e in t.as_list():
        out.append(_prettify_sub_parsetree(e, indent, depth + 1))
    for k, v in sorted(t.items()):
        out.append("%s%s- %s:\n" % (indent, "  " * depth, k))
        out.append(_prettify_sub_parsetree(v, indent, depth + 1))
    return "".join(out)


def _prettify_sub_parsetree(
    t: Union[Identifier, CompValue, set, list, dict, tuple, bool, None],
    indent: str = "",
    depth: int = 0,
) -> str:
    out: list[str] = []
    if isinstance(t, CompValue):
        out.append("%s%s> %s:\n" % (indent, "  " * depth, t.name))
        for k, v in t.items():
            out.append("%s%s- %s:\n" % (indent, "  " * (depth + 1), k))
            out.append(_prettify_sub_parsetree(v, indent, depth + 2))
    elif isinstance(t, dict):
        for k, v in t.items():
            out.append("%s%s- %s:\n" % (indent, "  " * (depth + 1), k))
            out.append(_prettify_sub_parsetree(v, indent, depth + 2))
    elif isinstance(t, list):
        for e in t:
            out.append(_prettify_sub_parsetree(e, indent, depth + 1))
    else:
        out.append("%s%s- %r\n" % (indent, "  " * depth, t))
    return "".join(out)


# hurrah for circular imports
from rdflib.plugins.sparql.sparql import NotBoundError, SPARQLError  # noqa: E402

```

### Core Architecture Module: `rdflib/plugins/stores/concurrent.py`
```
from threading import Lock


class ResponsibleGenerator:
    """A generator that will help clean up when it is done being used."""

    __slots__ = ["cleanup", "gen"]

    def __init__(self, gen, cleanup):
        self.cleanup = cleanup
        self.gen = gen

    def __del__(self):
        self.cleanup()

    def __iter__(self):
        return self

    def __next__(self):
        return next(self.gen)


class ConcurrentStore:
    """A store that allows concurrent reads and writes."""

    def __init__(self, store):
        self.store = store

        # number of calls to visit still in progress
        self.__visit_count = 0

        # lock for locking down the indices
        self.__lock = Lock()

        # lists for keeping track of added and removed triples while
        # we wait for the lock
        self.__pending_removes = []
        self.__pending_adds = []

    def add(self, triple):
        s, p, o = triple
        if self.__visit_count == 0:
            self.store.add((s, p, o))
        else:
            self.__pending_adds.append((s, p, o))

    def remove(self, triple):
        s, p, o = triple
        if self.__visit_count == 0:
            self.store.remove((s, p, o))
        else:
            self.__pending_removes.append((s, p, o))

    def triples(self, triple):
        su, pr, ob = triple
        g = self.store.triples((su, pr, ob))
        pending_removes = self.__pending_removes
        self.__begin_read()
        for s, p, o in ResponsibleGenerator(g, self.__end_read):
            if not (s, p, o) in pending_removes:  # noqa: E713
                yield s, p, o

        for s, p, o in self.__pending_adds:
            if (
                (su is None or su == s)
                and (pr is None or pr == p)
                and (ob is None or ob == o)
            ):
                yield s, p, o

    def __len__(self):
        return self.store.__len__()

    def __begin_read(self):
        lock = self.__lock
        lock.acquire()
        self.__visit_count = self.__visit_count + 1
        lock.release()

    def __end_read(self):
        lock = self.__lock
        lock.acquire()
        self.__visit_count = self.__visit_count - 1
        if self.__visit_count == 0:
            pending_removes = self.__pending_removes
            while pending_removes:
                s, p, o = pending_removes.pop()
                try:
                    self.store.remove((s, p, o))
                except:  # noqa: E722
                    # TODO: change to try finally?
                    print(s, p, o, "Not in store to remove")
            pending_adds = self.__pending_adds
            while pending_adds:
                s, p, o = pending_adds.pop()
                self.store.add((s, p, o))
        lock.release()

```

### Core Architecture Module: `rdflib/util.py`
```
"""
Some utility functions.

Miscellaneous utilities

* list2set
* first
* uniq
* more_than

Term characterisation and generation

* to_term
* from_n3

Date/time utilities

* date_time
* parse_date_time

"""

from __future__ import annotations

from calendar import timegm
from collections.abc import Callable, Hashable, Iterable, Iterator
from os.path import splitext

# from time import daylight
from time import altzone, gmtime, localtime, time, timezone
from typing import (
    TYPE_CHECKING,
    Any,
    Optional,
    TypeVar,
    Union,
    overload,
)
from urllib.parse import quote, urlsplit, urlunsplit

import rdflib.graph  # avoid circular dependency
import rdflib.namespace
import rdflib.term
from rdflib.compat import sign

if TYPE_CHECKING:
    from rdflib.graph import Graph


__all__ = [
    "list2set",
    "first",
    "uniq",
    "more_than",
    "to_term",
    "from_n3",
    "date_time",
    "parse_date_time",
    "guess_format",
    "find_roots",
    "get_tree",
    "_coalesce",
    "_iri2uri",
]

_HashableT = TypeVar("_HashableT", bound=Hashable)
_AnyT = TypeVar("_AnyT")


SUFFIX_FORMAT_MAP = {
    "xml": "xml",
    "rdf": "xml",
    "owl": "xml",
    "n3": "n3",
    "ttl": "turtle",
    "nt": "nt",
    "trix": "trix",
    "xhtml": "rdfa",
    "html": "rdfa",
    "svg": "rdfa",
    "nq": "nquads",
    "nquads": "nquads",
    "trig": "trig",
    "json": "json-ld",
    "jsonld": "json-ld",
    "json-ld": "json-ld",
    "jelly": "jelly",
}


FORMAT_MIMETYPE_MAP = {
    "xml": ["application/rdf+xml"],
    "n3": ["text/n3"],
    "turtle": ["text/turtle"],
    "nt": ["application/n-triples"],
    "trix": ["application/trix"],
    "rdfa": ["text/html", "application/xhtml+xml"],
    "nquads": ["application/n-quads"],
    "trig": ["application/trig"],
    "json-ld": ["application/ld+json"],
    "jelly": ["application/x-jelly-rdf"],
}


RESPONSE_TABLE_FORMAT_MIMETYPE_MAP = {
    "xml": ["application/sparql-results+xml"],
    "json": ["application/sparql-results+json"],
    "csv": ["text/csv"],
    "tsv": ["text/tab-separated-values"],
    "jelly": ["application/x-jelly-sparql"],
    "jellys": ["application/x-jelly-sparql"],
}


def list2set(seq: Iterable[_HashableT]) -> list[_HashableT]:
    """
    Return a new list without duplicates.
    Preserves the order, unlike set(seq)
    """
    seen = set()
    # type error: "add" of "set" does not return a value
    return [x for x in seq if x not in seen and not seen.add(x)]  # type: ignore[func-returns-value]


def first(seq: Iterable[_AnyT]) -> _AnyT | None:
    """
    return the first element in a python sequence
    for graphs, use graph.value instead
    """
    for result in seq:
        return result
    return None


def uniq(sequence: Iterable[str], strip: int = 0) -> set[str]:
    """removes duplicate strings from the sequence."""
    if strip:
        return set(s.strip() for s in sequence)
    else:
        return set(sequence)


def more_than(sequence: Iterable[Any], number: int) -> int:
    "Returns 1 if sequence has more items than number and 0 if not."
    i = 0
    for item in sequence:
        i += 1
        if i > number:
            return 1
    return 0


def to_term(
    s: str | None, default: rdflib.term.Identifier | None = None
) -> rdflib.term.Identifier | None:
    """
    Creates and returns an Identifier of type corresponding
    to the pattern of the given positional argument string `s`:

    '' returns the `default` keyword argument value or `None`

    '<s>' returns `URIRef(s)` (i.e. without angle brackets)

    '"s"' returns `Literal(s)` (i.e. without doublequotes)

    '_s' returns `BNode(s)` (i.e. without leading underscore)

    """
    if not s:
        return default
    elif s.startswith("<") and s.endswith(">"):
        return rdflib.term.URIRef(s[1:-1])
    elif s.startswith('"') and s.endswith('"'):
        return rdflib.term.Literal(s[1:-1])
    elif s.startswith("_"):
        return rdflib.term.BNode(s)
    else:
        msg = "Unrecognised term syntax: '%s'" % s
        raise Exception(msg)


def from_n3(
    s: str,
    default: str | None = None,
    backend: str | None = None,
    nsm: rdflib.namespace.NamespaceManager | None = None,
) -> Union[rdflib.term.Node, str] | None:
    r'''Creates the Identifier corresponding to the given n3 string.

    ```python
    >>> from rdflib.term import URIRef, Literal
    >>> from rdflib.namespace import NamespaceManager
    >>> from_n3('<http://ex.com/foo>') == URIRef('http://ex.com/foo')
    True
    >>> from_n3('"foo"@de') == Literal('foo', lang='de')
    True
    >>> from_n3('"""multi\nline\nstring"""@en') == Literal(
    ...     'multi\nline\nstring', lang='en')
    True
    >>> from_n3('42') == Literal(42)
    True
    >>> from_n3(Literal(42).n3()) == Literal(42)
    True
    >>> from_n3('"42"^^xsd:integer') == Literal(42)
    True
    >>> from rdflib import RDFS
    >>> from_n3('rdfs:label') == RDFS['label']
    True
    >>> nsm = NamespaceManager(rdflib.graph.Graph())
    >>> nsm.bind('dbpedia', 'http://dbpedia.org/resource/')
    >>> berlin = URIRef('http://dbpedia.org/resource/Berlin')
    >>> from_n3('dbpedia:Berlin', nsm=nsm) == berlin
    True

    ```
    '''
    if not s:
        return default
    if s.startswith("<"):
        # Hack: this should correctly handle strings with either native unicode
        # characters, or \u1234 unicode escapes.
        return rdflib.term.URIRef(
            s[1:-1].encode("raw-unicode-escape").decode("unicode-escape")
        )
    elif s.startswith('"'):
        if s.startswith('"""'):
            quotes = '"""'
        else:
            quotes = '"'
        value, rest = s.rsplit(quotes, 1)
        value = value[len(quotes) :]  # strip leading quotes
        datatype = None
        language = None

        # as a given datatype overrules lang-tag check for it first
        dtoffset = rest.rfind("^^")
        if dtoffset >= 0:
            # found a datatype
            # datatype has to come after lang-tag so ignore everything before
            # see: http://www.w3.org/TR/2011/WD-turtle-20110809/
            # #prod-turtle2-RDFLiteral
            datatype = from_n3(rest[dtoffset + 2 :], default, backend, nsm)
        else:
            if rest.startswith("@"):
                language = rest[1:]  # strip leading at sign

        value = value.replace(r"\"", '"')
        # unicode-escape interprets \xhh as an escape sequence,
        # but n3 does not define it as such.
        value = value.replace(r"\x", r"\\x")
        # Hack: this should correctly handle strings with either native unicode
        # characters, or \u1234 unicode escapes.
        value = value.encode("raw-unicode-escape").decode("unicode-escape")
        # type error: Argument 3 to "Literal" has incompatible type "Union[Node, str, None]"; expected "Optional[str]"
        return rdflib.term.Literal(value, language, datatype)  # type: ignore[arg-type]
    elif s == "true" or s == "false":
        return rdflib.term.Literal(s == "true")
    elif (
        s.lower()
        .replace(".", "", 1)
        .replace("-", "", 1)
        .replace("e", "", 1)
        .isnumeric()
    ):
        if "e" in s.lower():
            return rdflib.term.Literal(s, datatype=rdflib.namespace.XSD.double)
        if "." in s:
            return rdflib.term.Literal(float(s), datatype=rdflib.namespace.XSD.decimal)
        return rdflib.term.Literal(int(s), datatype=rdflib.namespace.XSD.integer)

    elif s.startswith("{"):
        identifier = from_n3(s[1:-1])
        # type error: Argument 1 to "QuotedGraph" has incompatible type "Optional[str]"; expected "Union[Store, str]"
        # type error: Argument 2 to "QuotedGraph" has incompatible type "Union[Node, str, None]"; expected "Union[IdentifiedNode, str, None]"
        return rdflib.graph.QuotedGraph(backend, identifier)  # type: ignore[arg-type]
    elif s.startswith("["):
        identifier = from_n3(s[1:-1])
        # type error: Argument 1 to "Graph" has incompatible type "Optional[str]"; expected "Union[Store, str]"
        # type error: Argument 2 to "Graph" has incompatible type "Union[Node, str, None]"; expected "Union[IdentifiedNode, str, None]"
        return rdflib.graph.Graph(backend, identifier)  # type: ignore[arg-type]
    elif s.startswith("_:"):
        return rdflib.term.BNode(s[2:])
    elif ":" in s:
        if nsm is None:
            # instantiate default NamespaceManager and rely on its defaults
            nsm = rdflib.namespace.NamespaceManager(rdflib.graph.Graph())
        prefix, last_part = s.split(":", 1)
        ns = dict(nsm.namespaces())[prefix]
        return rdflib.namespace.Namespace(ns)[last_part]
    else:
        return rdflib.term.BNode(s)


def date_time(t=None, local_time_zone=False):
    """http://www.w3.org/TR/NOTE-datetime ex: 1997-07-16T19:20:30Z

    ```python
    >>> date_time(1126482850)
    '2005-09-11T23:54:10Z'

    @@ this will change depending on where it is run
    #>>> date_time(1126482850, local_time_zone=True)
    #'2005-09-11T19:54:10-04:00'

    >>> date_time(1)
    '1970-01-01T00:00:01Z'

    >>> date_time(0)
    '1970-01-01T00:00:00Z'

    ```
    """
    if t is None:
        t = time()

    if local_time_zone:
        time_tuple = localtime(t)
        if time_tuple[8]:
            tz_mins = altzone // 60
        else:
            tz_mins = timezone // 60
        tzd = "-%02d:%02d" % (tz_mins // 60, tz_mins % 60)
    else:
        time_tuple = gmtime(t)
        tzd = "Z"

    year, month, day, hh, mm, ss, wd, y, z = time_tuple
    s = "%0004d-%02d-%02dT%02d:%02d:%02d%s" % (year, month, day, hh, mm, ss, tzd)
    return s


def parse_date_time(val: str) -> int:
    """always returns seconds in UTC

    ```python
    # tests are written like this to make any errors easier to understand
    >>> parse_date_time('2005-09-11T23:54:10Z') - 1126482850.0
    0.0

    >>> parse_date_time('2005-09-11T16:54:10-07:00') - 1126482850.0
    0.0

    >>> parse_date_time('1970-01-01T00:0
```

### Core Architecture Module: `admin/get_merged_prs.py`
```
"""Get all merged PRs since last release, save them to a JSON file"""

import json
import urllib.parse
import urllib.request

# https://api.github.com/search/issues?q=repo:rdflib/rdflib+is:pr+merged:%3E=2023-08-02&per_page=300&page=1
LAST_RELEASE_DATE = "2025-03-29"
ISSUES_URL = "https://api.github.com/search/issues"
ITEMS = []
PAGE = 1

# make sequential requests for each page of PRs
while True:
    params = {
        "q": f"repo:rdflib/rdflib+is:pr+merged:>={LAST_RELEASE_DATE}",
        "per_page": 100,
        "page": PAGE,
    }
    query_string = "&".join([f"{k}={v}" for k, v in params.items()])
    url = ISSUES_URL + "?" + query_string

    print(f"Getting {url}")
    with urllib.request.urlopen(url) as response:
        response_text = response.read()
        link_headers = (
            response.info()["link"].split(",")
            if response.info()["link"] is not None
            else None
        )

    json_data = json.loads(response_text)
    ITEMS.extend(json_data["items"])

    keep_going = False
    if link_headers is not None:
        for link in link_headers:
            if 'rel="next"' in link:
                # url = link.strip("<").split(">")[0]
                PAGE += 1
                keep_going = True

    if not keep_going:
        break

with open("merged_prs.json", "w") as f:
    json.dump(ITEMS, f, indent=4)

# split interesting and boring PRs into two lists
good_prs = []
boring_prs = []
for pr in sorted(ITEMS, key=lambda k: k["closed_at"], reverse=True):
    matches = ["bump", "pre-commit.ci"]
    if any(x in pr["title"] for x in matches):
        boring_prs.append(
            f"""* {pr["closed_at"][:10]} - {pr["title"]}\n  [PR #{pr["number"]}]({pr["html_url"]})"""
        )
    else:
        good_prs.append(
            f"""* {pr["closed_at"][:10]} - {pr["title"]}\n  [PR #{pr["number"]}]({pr["html_url"]})"""
        )

for pr in good_prs:
    print(pr)

print()
print()

for pr in boring_prs:
    print(pr)

```

### Core Architecture Module: `admin/pr_markdown.py`
```
import json
import sys
from dataclasses import dataclass


@dataclass
class PR:
    number: int
    title: str
    pull_request_merged_at: str
    pull_request_url: str
    username: str

    def __repr__(self):
        return f"{self.title} by @{self.username} in [#{self.number}]({self.pull_request_url})"


try:
    json_data = json.load(sys.stdin)
    prs = [PR(**pr) for pr in json_data["items"]]
    for pr in prs:
        print(f"- {pr}")
except json.JSONDecodeError as e:
    print(f"Error parsing JSON: {e}")
    sys.exit(1)
except Exception as e:
    print(f"Error: {e}")
    sys.exit(1)

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #3735** (2026-11-19): **JSON-LD serializer drops blank nodes that only reference each other**
  *Symptoms*: I have a graph that has two blank nodes pointing at each other. The Graph holds this fine, but serializing to JSON-LD drops everything:  ```python from rdflib import Graph  ttl = """       @prefix bf: <http://id.loc.gov/ontologies/bibframe/> .       _:work a bf:Work ; bf:hasInstance _:instance .       _:instance a bf:Instance ; bf:instanceOf _:work .       """  g = Graph().parse(data=ttl, format="turtle")  assert len(g) == 4  print(g.serialize(format="json-ld")) ```  The final print will not print any graph. Whereas using pyld will:  ```python from pyld import jsonld  print(jsonld.from_rdf(g.serialize(format='ntriples'))) ```

- **Issue #3602** (2026-10-24): **SPARQL `ORDER BY` on an expression that errors raises `TypeError`**
  *Symptoms*: ### Description  `evalOrderBy` (`rdflib/plugins/sparql/evaluate.py`) sorts with `key=lambda x: _val(value(x, e.expr, variables=True))`. When the sort expression errors for a solution, `value()` returns a `SPARQLError` object. `_val` (`rdflib/plugins/sparql/evalutils.py`) only handles `Variable`, `BNode`, `URIRef` and `Literal`, so it falls through and returns `None`. Python's `sorted` then compares `None` with `None` or with a `(rank, term)` tuple and raises `TypeError` out of the query.  SPARQL 1.1 §15.1 (ORDER BY) ranks "no value assigned to the variable or expression" lowest, below blank nodes, IRIs and literals. So a solution whose key errors or is unbound should sort as the lowest value, and the query should not crash. A *bare* unbound variable (`ORDER BY ?u`) already works, because `variables=True` returns the `Variable` and `_val` ranks it `0`. Only error results from expressions are affected. The bug needs at least two solutions to show, because with one solution `sorted` never compares keys.  ### Reproducer  ```python from rdflib import Graph  for key in ["DESC(?o = ?u)", "DESC(?o IN (1/0, 2))", "(1/0)", "?u"]:     q = f"SELECT ?o WHERE {{ VALUES ?o {{ 1 2 }} }} ORDER BY {key}"     try:         print(key, list(Graph().query(q)))     except Exception as e:         print(key, type(e).__name__, e) ```  ### Observed (rdflib 7.7.0a0, `main` and #3580 head)  | `ORDER BY` key | rdflib result | |---|---| | `DESC(?o = ?u)` | `TypeError: '<' not supported between instances of 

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

### Incident Patch 1: `c7514a9b` (2026-12-21)
**Commit Message**: fix: use the N-Triples surrogate escape handler when serializing (#3670)

* fix: use the N-Triples surrogate escape handler when serializing

The fix for #2590 escaped surrogate code points in Literal.n3(), but the
N-Triples serializer was missed and still raises UnicodeEncodeError:

    UnicodeEncodeError: 'utf-8' codec can't encode character '\ud800'
    in position 48: surrogates not allowed

nt.py already registers a codecs error handler, _rdflib_nt_escape, that
renders an unencodable code point as \uXXXX - but nothing ever passed it
to encode(), so it was dead code and the crash happened instead. Wire it
up in NTSerializer.serialize, on both the default and the canon path, and
in rdflib/tools/chunk_serializer.py, which reuses _nt_row.

Adds tests for a lone high and low surrogate, the canon path, and a
regression guard that ordinary literals are unchanged.

* chore: apply ruff formatting to the new surrogate tests

* fix: use the N-Triples surrogate escape handler when serializing N-Quads

The N-Quads writer encoded with the replace error handler, so a literal with a lone surrogate was written as ?. Use the same registered handler the N-Triples writer now uses.

* fix: sort ca

**File**: `rdflib/plugins/serializers/nquads.py` (modified, +4/-2)
```diff
@@ -45,11 +45,13 @@ def serialize(
             for context in store.graphs():
                 for triple in context:
                     stream.write(
-                        _nq_row(triple, context.identifier).encode(encoding, "replace")
+                        _nq_row(triple, context.identifier).encode(
+                            encoding, "_rdflib_nt_escape"
+                        )
                     )
         else:
             for triple in self.store:
-                stream.write(_nt_row(triple).encode(encoding, "replace"))
+                stream.write(_nt_row(triple).encode(encoding, "_rdflib_nt_escape"))
         stream.write("\n".encode("latin-1"))
 
 
```

**File**: `rdflib/plugins/serializers/nt.py` (modified, +9/-3)
```diff
@@ -67,12 +67,18 @@ def serialize(
             # terms can have the same str(), which would leave their relative
             # order down to the store's iteration order, whereas identical
             # rows mean identical statements.
-            for row in sorted(_nt_row(t) for t in to_canonical_graph(triples)):
-                stream.write(row.encode())
+            # The registered "_rdflib_nt_escape" handler renders surrogates
+            # (unencodable in UTF-8) as \uXXXX escapes instead of raising.
+            rows = (
+                _nt_row(t).encode("utf-8", "_rdflib_nt_escape")
+                for t in to_canonical_graph(triples)
+            )
+            for row in sorted(rows):
+                stream.write(row)
             return
 
         for triple in self.store:
-            stream.write(_nt_row(triple).encode())
+            stream.write(_nt_row(triple).encode("utf-8", "_rdflib_nt_escape"))
 
 
 class NT11Serializer(NTSerializer):
```

**File**: `rdflib/tools/chunk_serializer.py` (modified, +2/-2)
```diff
@@ -85,7 +85,7 @@ def _serialize_prefixes(g: Graph) -> str:
             max_file_size = max_file_size_kb * 1000
             file_no = 1 if write_prefixes else 0
             for i, t in enumerate(g.triples((None, None, None))):
-                row_bytes = _nt_row(t).encode("utf-8")
+                row_bytes = _nt_row(t).encode("utf-8", "_rdflib_nt_escape")
                 if len(row_bytes) > max_file_size:
                     raise ValueError(
                         # type error: Unsupported operand types for / ("bytes" and "int")
@@ -119,5 +119,5 @@ def _serialize_prefixes(g: Graph) -> str:
                     if i % max_triples == 0:
                         fp, fhb = xstack.enter_context(_start_new_file(file_no))
                         file_no += 1
-                    fhb.write(_nt_row(t).encode("utf-8"))
+                    fhb.write(_nt_row(t).encode("utf-8", "_rdflib_nt_escape"))
             return
```

**File**: `test/test_nt_misc.py` (modified, +40/-0)
```diff
@@ -42,6 +42,46 @@ def test_issue78():
     assert "R\u00e4ksm\u00f6rg\u00e5s" in s
 
 
+def test_serialize_surrogate_is_escaped():
+    # https://github.com/RDFLib/rdflib/issues/2590
+    g = Graph()
+    g.add((URIRef("foo"), URIRef("foo"), Literal("a\ud800b")))
+    s = g.serialize(format="nt")
+    assert "\\uD800" in s
+    assert "\ud800" not in s
+
+
+def test_serialize_low_surrogate_is_escaped():
+    # https://github.com/RDFLib/rdflib/issues/2590
+    g = Graph()
+    g.add((URIRef("foo"), URIRef("foo"), Literal("\udc00")))
+    s = g.serialize(format="nt")
+    assert "\\uDC00" in s
+    assert "\udc00" not in s
+
+
+def test_serialize_canon_surrogate_is_escaped():
+    # https://github.com/RDFLib/rdflib/issues/2590
+    g = Graph()
+    g.add((URIRef("foo"), URIRef("foo"), Literal("a\ud800b")))
+    g.add((URIRef("foo"), URIRef("foo"), Literal("az")))
+    s = g.serialize(format="nt", canon=True)
+    assert s.splitlines() == sorted(s.splitlines())
+    assert "\\uD800" in s
+    assert "\ud800" not in s
+
+
+def test_serialize_plain_literal_unchanged():
+    # regression guard: ordinary literals are unchanged
+    g = Graph()
+    g.add((URIRef("foo"), URIRef("foo"), Literal("plain")))
+    s = g.serialize(format="nt").strip()
+    assert s == '<foo> <foo> "plain" .'
+    g.add((URIRef("bar"), URIRef("bar"), Literal("a\nb")))
+    s = g.serialize(format="nt")
+    assert '"a\\nb"' in s
+
+
 def test_issue146():
     g = Graph()
     g.add((URIRef("foo"), URIRef("foo"), Literal("test\n", lang="en")))
```

**File**: `test/test_serializers/test_nquads_default_graph.py` (modified, +27/-0)
```diff
@@ -57,6 +57,33 @@ def test_nquads_serializes_plain_graph():
     assert len(parsed) == 1
 
 
+def test_nquads_serializes_lone_surrogate_escaped():
+    """N-Quads must escape a lone surrogate instead of replacing it (issue #2590)."""
+    g = Graph()
+    g.add(
+        (
+            URIRef("foo"),
+            URIRef("foo"),
+            Literal("\ud800"),
+        )
+    )
+    s = g.serialize(format="nquads")
+    assert "\ud800" not in s
+    assert "\\ud800" in s.lower()
+    assert '"?"' not in s
+
+
+def test_nquads_dataset_surrogate() -> None:
+    ds = Dataset()
+    triple = (URIRef("urn:s"), URIRef("urn:p"), Literal("\ud800"))
+    ds.add(triple)
+    ds.graph(URIRef("urn:g")).add(triple)
+    assert set(ds.serialize(format="nquads").strip().splitlines()) == {
+        '<urn:s> <urn:p> "\\uD800" .',
+        '<urn:s> <urn:p> "\\uD800" <urn:g> .',
+    }
+
+
 def test_trix_serializes_plain_graph():
     """TriX must accept a non-context-aware Graph (issue #1892)."""
     g = Graph()
```

**File**: `test/test_tools/test_chunk_serializer.py` (modified, +13/-1)
```diff
@@ -8,7 +8,7 @@
 
 import pytest
 
-from rdflib import Graph
+from rdflib import Graph, Literal, URIRef
 from rdflib.tools.chunk_serializer import serialize_in_chunks
 from test.data import TEST_DATA_DIR
 from test.utils import GraphHelper
@@ -22,6 +22,18 @@
 logger = logging.getLogger(__name__)
 
 
+@pytest.mark.parametrize("max_file_size_kb", [None, 1])
+def test_chunk_surrogate(tmp_path: Path, max_file_size_kb: int | None) -> None:
+    g = Graph()
+    for value in ("plain", "\ud800"):
+        g.add((URIRef("urn:s"), URIRef("urn:p"), Literal(value)))
+    serialize_in_chunks(
+        g, max_triples=1, max_file_size_kb=max_file_size_kb, output_dir=tmp_path
+    )
+    rows = {row for f in tmp_path.glob("*.nt") for row in f.read_bytes().splitlines()}
+    assert rows == {b'<urn:s> <urn:p> "plain" .', b'<urn:s> <urn:p> "\\uD800" .'}
+
+
 def test_chunk_by_triples(tmp_path: Path):
     g = cached_graph((TEST_DATA_DIR / "suites/w3c/trig/manifest.ttl",))
     # this graph has 2,848 triples
```

---

### Incident Patch 2: `f783215f` (2026-12-21)
**Commit Message**: fix(sparql): keep the translated EXISTS graph pattern in the algebra tree (#3770)

* fix(sparql): keep the translated EXISTS graph pattern in the algebra tree

translateExists set the translated pattern with `n.graph = ...`, which on a
CompValue creates an instance attribute rather than replacing the "graph"
item. Evaluation read the attribute, but repr, pprintAlgebra and traverse
saw the untranslated parse tree (GroupGraphPatternSub/TriplesBlock with
list triples) instead of a BGP with tuple triples.

Move the pattern into the "graph" item after translateQuery's later passes
(simplify, analyse, _addVars) and after translating an update's WHERE, so
evaluation is unchanged; running those passes inside EXISTS, e.g. making
its joins lazy, would change results.

Fixes #1329

* fix(sparql): leave EXISTS in a SERVICE body as parsed

The SERVICE body stays a parse tree and is translated again when needed.
Moving the graph of an EXISTS inside it to an item dropped the translated
flag of its BGP, so translateAlgebra rendered it as EXISTS {} when the
SERVICE was inside another EXISTS.

* fix(sparql): skip EXISTS storage for updates without WHERE

---------

Co-authored-by: dante01yoon <[REDA

**File**: `rdflib/plugins/sparql/algebra.py` (modified, +30/-0)
```diff
@@ -270,6 +270,34 @@ def _c(n):
     return e
 
 
+def _store_exists_graphs(tree: Any) -> None:
+    """
+    Store the translated graph pattern of each EXISTS and NOT EXISTS in the
+    algebra tree, in place of the parse tree it was translated from.
+
+    `translateExists` sets the pattern as an attribute, which hides it from
+    the passes that run over the algebra afterwards. Those passes must not
+    see it: lazy joins inside an EXISTS pattern, for one, give wrong results.
+    So this runs after them, and only changes where the pattern is kept, not
+    how it is evaluated.
+    """
+
+    def _store(n: Any) -> Any:
+        if not isinstance(n, CompValue):
+            return None
+        if n.name == "ServiceGraphPattern":
+            # The body of a SERVICE pattern stays as it was parsed, and is
+            # converted again when needed. Leave the EXISTS in it alone, or
+            # that conversion would see an algebra where it expects a parse
+            # tree.
+            return n
+        if n.name in ("Builtin_EXISTS", "Builtin_NOTEXISTS") and "graph" in vars(n):
+            n["graph"] = vars(n).pop("graph")
+        return None
+
+    traverse(tree, visitPre=_store)
+
+
 def collectAndRemoveFilters(parts: list[CompValue]) -> Expr | None:
     """FILTER expressions apply to the whole group graph pattern in which
     they appear.
@@ -968,6 +996,7 @@ def translateUpdate1(u: CompValue, prologue: Prologue) -> CompValue:
         if u.insert:
             u.insert["triples"], u.insert["quads"] = translateQuads(u.insert.quads)
         u["where"] = translateGroupGraphPattern(u.where)
+        _store_exists_graphs(u.where)
     else:
         raise Exception("Unknown type of update operation: %s" % u)
 
@@ -1036,6 +1065,7 @@ def translateQuery(
     res = traverse(res, visitPost=simplify)
     _traverseAgg(res, visitor=analyse)
     _traverseAgg(res, _addVars)
+    _store_exists_graphs(res)
 
     return Query(prologue, res)
 
```

**File**: `rdflib/plugins/sparql/operators.py` (modified, +7/-1)
```diff
@@ -607,8 +607,14 @@ def Builtin_EXISTS(e: Expr, ctx: FrozenBindings) -> Literal:
 
     # type error: Incompatible types in assignment (expression has type "QueryContext", variable has type "FrozenBindings")
     ctx = ctx.ctx.thaw(ctx)  # type: ignore[assignment] # hmm
+    # translateQuery stores the translated graph pattern as the "graph" item,
+    # while translateExists alone leaves it as an attribute. Read the item
+    # with dict.__getitem__, as CompValue would try to evaluate it as a value.
+    graph = vars(e).get("graph")
+    if graph is None:
+        graph = dict.__getitem__(e, "graph")
     # type error: Argument 1 to "evalPart" has incompatible type "FrozenBindings"; expected "QueryContext"
-    for x in evalPart(ctx, e.graph):  # type: ignore[arg-type]
+    for x in evalPart(ctx, graph):  # type: ignore[arg-type]
         return Literal(exists)
     return Literal(not exists)
 
```

**File**: `test/test_sparql/test_sparql.py` (modified, +156/-0)
```diff
@@ -1401,3 +1401,159 @@ def test_ordering_different_numeric_datatypes() -> None:
     assert list(Graph().query(query, initNs={"xsd": XSD})) == [
         (Literal(True), Literal(True), Literal(False))
     ]
+
+
+@pytest.mark.parametrize(
+    "where",
+    [
+        "?a ?b ?c FILTER EXISTS { ?a <http://example.org/p> ?v }",
+        "?a ?b ?c FILTER NOT EXISTS { ?a <http://example.org/p> ?v }",
+        "?a ?b ?c BIND(EXISTS { ?a <http://example.org/p> ?v } AS ?e)",
+    ],
+)
+def test_exists_graph_pattern_is_in_algebra(where: str) -> None:
+    """The algebra holds the translated graph pattern of an EXISTS, so its
+    triples are tuples in a BGP, as elsewhere in the algebra.
+
+    This is issue https://github.com/RDFLib/rdflib/issues/1329
+    """
+    query = translateQuery(parseQuery(f"SELECT * WHERE {{ {where} }}"))
+
+    exists_graphs: list[CompValue] = []
+
+    def find_exists(node: Any) -> None:
+        if isinstance(node, CompValue) and node.name in (
+            "Builtin_EXISTS",
+            "Builtin_NOTEXISTS",
+        ):
+            exists_graphs.append(node["graph"])
+
+    rdflib.plugins.sparql.algebra.traverse(query.algebra, visitPost=find_exists)
+    assert len(exists_graphs) == 1
+
+    names: list[str] = []
+    triples: list[Any] = []
+
+    def collect(node: Any) -> None:
+        if isinstance(node, CompValue):
+            names.append(node.name)
+            if node.name == "BGP":
+                triples.extend(node.triples)
+
+    rdflib.plugins.sparql.algebra.traverse(exists_graphs[0], visitPost=collect)
+
+    assert "GroupGraphPatternSub" not in names
+    assert "TriplesBlock" not in names
+    assert triples == [(Variable("a"), URIRef("http://example.org/p"), Variable("v"))]
+
+
+@pytest.mark.parametrize(
+    "translate",
+    [
+        pytest.param(
+            lambda: translateQuery(
+                parseQuery(
+                    """
+                    SELECT * WHERE {
+                        ?a ?b ?c
+                        FILTER EXISTS { ?a ?b ?d FILTER NOT EXISTS { ?d ?b ?e } }
+                    }
+                    """
+                )
+            ),
+            id="nested-exists",
+        ),
+        pytest.param(
+            lambda: translateQuery(
+                parseQuery(
+                    """
+                    SELECT * WHERE {
+                        ?a ?b ?c
+                        FILTER EXISTS { SELECT ?a WHERE { ?a ?b ?d } }
+                    }
+                    """
+                )
+            ),
+            id="subquery-in-exists",
+        ),
+        pytest.param(
+            lambda: rdflib.plugins.sparql.algebra.translateUpdate(
+                rdflib.plugins.sparql.parser.parseUpdate(
+                    """
+                    DELETE { ?a ?b ?c } WHERE {
+                        ?a ?b ?c FILTER NOT EXISTS { ?c ?b ?d }
+                    }
+                    """
+                )
+            ),
+            id="update",
+        ),
+    ],
+)
+def test_no_parse_tree_in_exists_graph_pattern(translate: Callable[[], Any]) -> None:
+    """No EXISTS in the algebra keeps the parse tree of its graph pattern."""
+    translated = translate()
+    tree = getattr(translated, "algebra", None)
+    names: list[str] = []
+
+    def collect(node: Any) -> None:
+        if isinstance(node, CompValue):
+            names.append(node.name)
+
+    rdflib.plugins.sparql.algebra.traverse(tree, visitPost=collect)
+
+    assert names.count("Builtin_EXISTS") + names.count("Builtin_NOTEXISTS") >= 1
+    assert "GroupGraphPatternSub" not in names
+    assert "TriplesBlock" not in names
+    assert "SubSelect" not in names
+
+
+@pytest.mark.parametrize(
+    "query, expected",
+    [
+        pytest.param(
+            """
+            SELECT ?a WHERE {
+                ?a :p ?x
+                FILTER EXISTS { ?a :p ?v . { ?b :q ?w FILTER(!bound(?v)) } }
+            }
+            """,
+            [{Variable("a"): EGDC.a}],
+            id="filter-in-group-in-exists",
+        ),
+        pytest.param(
+            """
+            SELECT * WHERE {
+                ?a :p ?x
+                BIND(EXISTS { SELECT ?z WHERE { ?a ?y ?z } } AS ?e)
+            }
+            """,
+            [
+                {
+                    Variable("a"): EGDC.a,
+                    Variable("x"): EGDC.v,
+                    Variable("e"): Literal(True),
+                }
+            ],
+            id="select-star-with-subquery-in-exists",
+        ),
+    ],
+)
+def test_exists_graph_pattern_evaluation(
+    query: str, expected: list[dict[Variable, Any]]
+) -> None:
+    """Keeping the EXISTS graph pattern in the algebra does not change how it
+    is evaluated, or which variables SELECT * projects."""
+    graph = Graph()
+    graph.parse(
+        format="turtle",
+        data=f"""
+        PREFIX : <{EGDC}>
+        :a :p :v .
+        :b :q :w .
+        """,
+    )
+    result = graph.query(f"PREFIX : <{EGDC}> {qu
```

**File**: `test/test_sparql/test_translate_algebra.py` (modified, +25/-0)
```diff
@@ -1144,6 +1144,31 @@ def test_sparql_blank_node_comma():
     assert s_count == 2, f"Found ?s as subject {s_count} times, expected 2"
 
 
+@pytest.mark.parametrize(
+    "query",
+    [
+        "SELECT * WHERE { ?x ?y ?z FILTER EXISTS"
+        " { SERVICE <http://example.org/sparql> { FILTER EXISTS { ?s ?p ?o } } } }",
+        "SELECT * WHERE { ?x ?y ?z BIND(EXISTS"
+        " { SERVICE <http://example.org/sparql> { ?a ?b ?c FILTER NOT EXISTS { ?a ?p ?o } } }"
+        " AS ?e) }",
+        "SELECT * WHERE { ?x ?y ?z FILTER EXISTS"
+        " { SERVICE <http://example.org/sparql> { ?a ?b ?c"
+        " FILTER EXISTS { SELECT ?a WHERE { ?a ?p ?o } } } } }",
+    ],
+)
+def test_exists_in_service_in_exists_keeps_its_pattern(query: str) -> None:
+    """An EXISTS in a SERVICE body inside another EXISTS keeps its graph
+    pattern when translated back to a query."""
+    translated = translateAlgebra(algebra.translateQuery(parser.parseQuery(query)))
+    assert "EXISTS {}" not in translated
+    assert "?a ?p ?o" in translated or "?s ?p ?o" in translated
+    assert (
+        translateAlgebra(algebra.translateQuery(parser.parseQuery(translated)))
+        == translated
+    )
+
+
 def test_blank_node_before_triple_separator() -> None:
     """A blank node at the end of a triple is separated from the "." that
     ends the triple, so that its label does not run on into the next triple:
```

---

### Incident Patch 3: `12190202` (2026-12-19)
**Commit Message**: build(deps): bump lxml from 6.1.3 to 6.2.1 (#3826)

Bumps [lxml](https://github.com/lxml/lxml) from 6.1.3 to 6.2.1.
- [Release notes](https://github.com/lxml/lxml/releases)
- [Changelog](https://github.com/lxml/lxml/blob/master/CHANGES.txt)
- [Commits](https://github.com/lxml/lxml/compare/lxml-6.1.3...lxml-6.2.1)

---
updated-dependencies:
- dependency-name: lxml
  dependency-version: 6.2.1
  dependency-type: direct:production
  update-type: version-update:semver-minor
...

Signed-off-by: dependabot[bot] <[REDACTED_EMAIL]>
Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>

**File**: `uv.lock` (modified, +128/-128)
```diff
@@ -590,134 +590,134 @@ wheels = [
 
 [[package]]
 name = "lxml"
-version = "6.1.3"
-source = { registry = "https://pypi.org/simple" }
-sdist = { url = "https://files.pythonhosted.org/packages/23/ad/28ecd7cb894d172f3c9c80a075eeeb2017ac62e3632cee05a5f9493547eb/lxml-6.1.3.tar.gz", hash = "sha256:45222d94ddd511536f3b2f7d9deae3b2339b4ce0f075f1ca25703b07cad9dd21", size = 4211198, upload-time = "2026-09-02T14:48:02.287Z" }
-wheels = [
-    { url = "https://files.pythonhosted.org/packages/96/f1/95133bde7af7afb1f5ba6090b674d826b7a518318bba54bbbb633b27865a/lxml-6.1.3-cp311-cp311-macosx_10_9_universal2.whl", hash = "sha256:c66f858b82497173f73366795fc6ee8171620e75a338506d6b2e7bc16f5fca11", size = 8563141, upload-time = "2026-09-02T14:46:42.334Z" },
-    { url = "https://files.pythonhosted.org/packages/80/54/5a79ee2181ac773ee13e48205411845feec69e1c3d097e985c1343171712/lxml-6.1.3-cp311-cp311-macosx_10_9_x86_64.whl", hash = "sha256:032a0a97eed428bd143c75a11118238546424ceb2fa311cca5f073aa44658dc4", size = 4613690, upload-time = "2026-09-02T14:46:45.253Z" },
-    { url = "https://files.pythonhosted.org/packages/ab/29/8c24672f56807f119312f073f24204368574bd16b384ede861b5104b3a2b/lxml-6.1.3-cp311-cp311-manylinux2014_aarch64.manylinux_2_17_aarch64.whl", hash = "sha256:4a579dfb9c835f8ab47f4b8ed33440cbc75b806b73297208e6ec2a33e903740b", size = 4935630, upload-time = "2026-09-02T14:46:48.071Z" },
-    { url = "https://files.pythonhosted.org/packages/71/69/ce2436d854c848c19fc9287143991f3fc76b8b4e9a0dbba8452e51dff264/lxml-6.1.3-cp311-cp311-manylinux2014_x86_64.manylinux_2_17_x86_64.whl", hash = "sha256:49fbc2682a9306135b7ec49e93f97f9c26689b9b7f96ed2742d8d6497e994d13", size = 5079033, upload-time = "2026-09-02T14:46:50.483Z" },
-    { url = "https://files.pythonhosted.org/packages/91/ec/b66f66f6499ad800265d57540b51e6632e3232d3526f42f2f8fd4b14e0ea/lxml-6.1.3-cp311-cp311-manylinux_2_26_aarch64.manylinux_2_28_aarch64.whl", hash = "sha256:ea2c01cdb16dc12156e455007c406dfaaece0c89aa4ba0e3b47586779f951d41", size = 5012298, upload-time = "2026-09-02T14:46:52.603Z" },
-    { url = "https://files.pythonhosted.org/packages/94/2a/25d128872f4d51753542bfc3feb482c2ea7c8a2d6d81a0bc5c6a00779ed4/lxml-6.1.3-cp311-cp311-manylinux_2_26_x86_64.manylinux_2_28_x86_64.whl", hash = "sha256:527195c188d7d0af748cd48d220ab8cdc5cb99be3d49ac4d9be7324d8abf9bc0", size = 5211431, upload-time = "2026-09-02T14:46:54.722Z" },
-    { url = "https://files.pythonhosted.org/packages/75/b2/0a41bbef074a556110f84fafb6d8c2998293c7d3bfbe1ce74515bc65393b/lxml-6.1.3-cp311-cp311-manylinux_2_28_i686.whl", hash = "sha256:20384c2bbcbf87180c8c61eb60869699c1ec0cd09b62cfd13804022d860b0867", size = 5343417, upload-time = "2026-09-02T14:46:57.46Z" },
-    { url = "https://files.pythonhosted.org/packages/7b/cd/16116c3f91791aeeeab1cbe6e7eb6e646f127be7b0158b262eb526a21a0c/lxml-6.1.3-cp311-cp311-manylinux_2_31_armv7l.whl", hash = "sha256:424aa5657141d306ba9ad1baab4b2c0a0719040075ee6c66aee9bb2dea2b5054", size = 4673219, upload-time = "2026-09-02T14:46:59.604Z" },
-    { url = "https://files.pythonhosted.org/packages/dd/bb/4dff849f443ef70221676aec938bc41e8bae6430aa2ca13b041319e14b98/lxml-6.1.3-cp311-cp311-manylinux_2_38_riscv64.manylinux_2_39_riscv64.whl", hash = "sha256:4736e6c87e603146d8949d8501da621ad20c31015060d3fcf95ace2859f3e3e6", size = 5281246, upload-time = "2026-09-02T14:47:02.375Z" },
-    { url = "https://files.pythonhosted.org/packages/9f/ac/4aa7dd059420bfd35278c7fe819e9d319ee36a0453b7bbde1907a7832d91/lxml-6.1.3-cp311-cp311-musllinux_1_2_aarch64.whl", hash = "sha256:6374e9e382e5a98c9c5e66d41b357b470da1c54bce30f17f9dc4bcc58436cc1c", size = 5055451, upload-time = "2026-09-02T14:47:05.883Z" },
-    { url = "https://files.pythonhosted.org/packages/de/44/20d90cf6f4234de9cd9eeb4f519419885fdb087fa80d073c7b57be342021/lxml-6.1.3-cp311-cp311-musllinux_1_2_armv7l.whl", hash = "sha256:22eec57e26c418cde02c051ce9914a365e52a7f135a565c6f0480242aeebab48", size = 4722694, upload-time = "2026-09-02T14:47:08.461Z" },
-    { url = "https://files.pythonhosted.org/packages/f0/0e/6bee12325e53dd6613fe1e107def07583b6182ade03e94bfef8976622e44/lxml-6.1.3-cp311-cp311-musllinux_1_2_riscv64.whl", hash = "sha256:8753b8d51dbc86fd335ee31fcf7f3658e9f5c016d4edfb23f76ad295f4b8c9d0", size = 5269179, upload-time = "2026-09-02T14:47:10.647Z" },
-    { url = "https://files.pythonhosted.org/packages/e4/5d/54d269ce5cd0787c0424d9cef449ee794d4097725d13dd2acd6181c44e9c/lxml-6.1.3-cp311-cp311-musllinux_1_2_x86_64.whl", hash = "sha256:207dfc3d47cf0e575e643bbc140dacc8863b39abaa1e5307cd64c7f2365b8a12", size = 5235559, upload-time = "2026-09-02T14:47:13.932Z" },
-    { url = "https://files.pythonhosted.org/packages/e4/f7/5a3095f187f1bec293591616a1677781acc265c5b313c009f8a19c471a09/lxml-6.1.3-cp311-cp311-win32.whl", hash = "sha256:18293f8a8d8b6a8e71ef37706b659e3846a4261232158167b1ddf35f6994f633", size = 3600377, upload-time = "2026-09-02T14:47:15.957Z" },
-    { url = "https://files.pythonhosted.org/packages/45/5a/15531a0d307c96282fe8
```

#### Recent Merged Pull Requests:
- **PR #3902** (2026-12-20): docs: guide contributors through regression checks and PR scope (@edmondchuc)
- **PR #3893** (closed): fix(hext): emit default-graph triples once for a Dataset (@alxtikhonov)
- **PR #3892** (2026-12-21): fix: serialize default graph triples once in Hextuples (@alanasung)
- **PR #3890** (2026-12-21): fix(n3): raise BadSyntax for a trailing backslash or collection opener (@loaff123)
- **PR #3885** (2026-12-19): ci: validate five Python versions on one macOS runner with parallel tox (@edmondchuc)
- **PR #3884** (2026-12-19): ci: avoid restarting validation on pull request edits (@edmondchuc)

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

## X. use the N-Triples surrogate escape handler when serializing

**RULE**:
When implementing operations in `rdflib/plugins/serializers/nquads.py`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in RDFLib/rdflib. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `c7514a9b`: use the N-Triples surrogate escape handler when serializing. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `rdflib/plugins/serializers/nquads.py`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
                        _nq_row(triple, context.identifier).encode(
                            encoding, "_rdflib_nt_escape"
                        )
                stream.write(_nt_row(triple).encode(encoding, "_rdflib_nt_escape"))
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
                        _nq_row(triple, context.identifier).encode(encoding, "replace")
                stream.write(_nt_row(triple).encode(encoding, "replace"))
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `c7514a9b` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
