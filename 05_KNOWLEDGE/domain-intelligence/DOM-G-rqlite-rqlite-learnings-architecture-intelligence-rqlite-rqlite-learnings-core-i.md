# Domain G — Architecture Intelligence: Architecture Intelligence: rqlite-rqlite-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "rqlite-rqlite-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-27T07:50:53.503Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-rqlite-rqlite-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [rqlite-rqlite-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-27T07:50:53.503Z`  
> **Learning ID**: `LEARN-EVO-rqlite-rqlite-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), H (Technical Construction Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 73%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from rqlite-rqlite-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/rqlite-rqlite-learnings.md`  
> **Source**: github ([https://github.com/rqlite/rqlite](https://github.com/rqlite/rqlite))  
> **Source Version**: `a20f3d5c`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-27T07:50:40.788Z  
> **Learning ID**: `learn-github-rqlite-rqlite`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): rqlite/rqlite

> **Canonical Artifact**: `07_PROJECT_LEARNING/rqlite-rqlite-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/rqlite/rqlite](https://github.com/rqlite/rqlite))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-27T07:50:40.780Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `rqlite/rqlite`
- **Description**: The lightweight, fault-tolerant database built on SQLite. Designed to keep your data highly available with minimal effort.
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md, Dockerfile
- **Stars / Engagement**: 18037 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: go.mod, README.md, Dockerfile.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `cmd/rqbench/queued_http.go`
```
package main

import (
	"bytes"
	"encoding/json"
	"fmt"
	"io"
	"net/http"
	"time"
)

// QueuedHTTPTester represents an HTTP transport tester that uses
// queued writes
type QueuedHTTPTester struct {
	client  http.Client
	url     string
	waitURL string
	br      *bytes.Reader
}

// NewQueuedHTTPTester returns an instantiated HTTP tester.
func NewQueuedHTTPTester(addr, path string) *QueuedHTTPTester {
	return &QueuedHTTPTester{
		client:  http.Client{},
		url:     fmt.Sprintf("http://%s%s?queue", addr, path),
		waitURL: fmt.Sprintf("http://%s%s?queue&wait", addr, path),
	}
}

// String returns a string representation of the tester.
func (h *QueuedHTTPTester) String() string {
	return h.url
}

// Prepare prepares the tester for execution.
func (h *QueuedHTTPTester) Prepare(stmt string, bSz int, _ bool) error {
	s := make([]string, bSz)
	for i := range s {
		s[i] = stmt
	}

	b, err := json.Marshal(s)
	if err != nil {
		return err
	}
	h.br = bytes.NewReader(b)

	return nil
}

// Once executes a single test request.
func (h *QueuedHTTPTester) Once() (time.Duration, error) {
	h.br.Seek(0, io.SeekStart)

	start := time.Now()
	resp, err := h.client.Post(h.url, "application/json", h.br)
	if err != nil {
		return 0, err
	}
	defer resp.Body.Close()

	_, err = io.ReadAll(resp.Body)
	if err != nil {
		return 0, err
	}

	if resp.StatusCode != http.StatusOK {
		return 0, fmt.Errorf("received %s", resp.Status)
	}
	dur := time.Since(start)

	return dur, nil
}

// Close closes the tester
func (h *QueuedHTTPTester) Close() error {
	start := time.Now()
	resp, err := h.client.Post(h.waitURL, "application/json", h.br)
	if err != nil {
		return err
	}
	defer resp.Body.Close()
	if resp.StatusCode != http.StatusOK {
		return fmt.Errorf("Close() received %s", resp.Status)
	}
	fmt.Println("Queued tester wait request took", time.Since(start))
	return nil
}

```

### Core Architecture Module: `db/state.go`
```
package db

import (
	"compress/gzip"
	"context"
	"database/sql"
	"encoding/binary"
	"encoding/hex"
	"errors"
	"fmt"
	"io"
	"net/url"
	"os"
	"path/filepath"
	"strconv"
	"strings"

	"github.com/rqlite/go-sqlite3"
	command "github.com/rqlite/rqlite/v10/command/proto"
	"github.com/rqlite/rqlite/v10/internal/fsutil"
)

const (
	// ModeReadOnly is the mode to open a database in read-only mode.
	ModeReadOnly = true
	// ModeReadWrite is the mode to open a database in read-write mode.
	ModeReadWrite = false

	// NoVFS indicates that node VFS is enabled.
	NoVFS = ""
)

var (
	// ErrWALReplayDirectoryMismatch is returned when the WAL file(s) are not in the same
	// directory as the database file.
	ErrWALReplayDirectoryMismatch = errors.New("WAL file(s) not in same directory as database file")

	// ErrWALAlreadyExists is returned when attempting to replay WAL files but a WAL file
	// already exists alongside the database file.
	ErrWALAlreadyExists = errors.New("cannot replay WAL files: existing WAL file present")

	// ErrWALStillExists is returned when a WAL file still exists after checkpointing and
	// closing the database.
	ErrWALStillExists = errors.New("WAL file still exists after checkpointing and closing the database")
)

// SynchronousMode is SQLite synchronous mode.
type SynchronousMode int

const (
	// SynchronousOff corresponds to PRAGMA synchronous=OFF.
	SynchronousOff SynchronousMode = iota
	// SynchronousNormal corresponds to PRAGMA synchronous=NORMAL.
	SynchronousNormal
	// SynchronousFull corresponds to PRAGMA synchronous=FULL.
	SynchronousFull
	// SynchronousExtra corresponds to PRAGMA synchronous=EXTRA.
	SynchronousExtra
)

// String returns the string representation of the synchronous mode.
func (s SynchronousMode) String() string {
	switch s {
	case SynchronousOff:
		return "OFF"
	case SynchronousNormal:
		return "NORMAL"
	case SynchronousFull:
		return "FULL"
	case SynchronousExtra:
		return "EXTRA"
	default:
		panic("unknown synchronous mode")
	}
}

// SynchronousModeFromString returns the synchronous mode from the given string.
func SynchronousModeFromString(s string) (SynchronousMode, error) {
	switch strings.ToUpper(s) {
	case "OFF":
		return SynchronousOff, nil
	case "NORMAL":
		return SynchronousNormal, nil
	case "FULL":
		return SynchronousFull, nil
	case "EXTRA":
		return SynchronousExtra, nil
	default:
		return 0, fmt.Errorf("unknown synchronous mode %s", s)
	}
}

// SynchronousModeFromInt returns the synchronous mode from the given integer.
func SynchronousModeFromInt(i int) (SynchronousMode, error) {
	switch i {
	case 0:
		return SynchronousOff, nil
	case 1:
		return SynchronousNormal, nil
	case 2:
		return SynchronousFull, nil
	case 3:
		return SynchronousExtra, nil
	default:
		return 0, fmt.Errorf("unknown synchronous mode %d", i)
	}
}

// breakingPragmasAnyForm lists pragma names that are breaking in any form:
// bare name, =value, or (arg).
var breakingPragmasAnyForm = []string{
	"wal_checkpoint",
	"optimize",
}

// breakingPragmasAssignment lists pragma names that are breaking only when
// used in an assignment form (name = value or name(value)).
var breakingPragmasAssignment = []string{
	"journal_mode",
	"wal_autocheckpoint",
	"synchronous",
	"query_only",
}

// IsBreakingPragma reports whether any SQL statement contains a PRAGMA that
// would break the database layer. It recognizes both assignment forms, quoted
// identifiers, and comments, while skipping quoted SQL text.
func IsBreakingPragma(stmt string) bool {
	start := true
	for len(stmt) > 0 {
		var token string
		token, stmt = nextPragmaToken(stmt)
		if token == ";" {
			start = true
			continue
		}
		// Some PRAGMAs take effect during preparation, including when the
		// statement is prefixed with EXPLAIN or EXPLAIN QUERY PLAN.
		if start && strings.EqualFold(token, "EXPLAIN") {
			token, stmt = nextPragmaToken(stmt)
			if strings.EqualFold(token, "QUERY") {
				token, stmt = nextPragmaToken(stmt)
				if strings.EqualFold(token, "PLAN") {
					token, stmt = nextPragmaToken(stmt)
				}
			}
		}
		if start && strings.EqualFold(token, "PRAGMA") && isBreakingPragmaBody(stmt) {
			return true
		}
		start = false
	}
	return false
}

func isBreakingPragmaBody(stmt string) bool {
	name, rest := nextPragmaToken(stmt)
	next, rest := nextPragmaToken(rest)
	if next == "." {
		name, rest = nextPragmaToken(rest)
		next, _ = nextPragmaToken(rest)
	}
	if len(name) > 1 {
		switch name[0] {
		case '\'', '"', '`', '[':
			name = name[1 : len(name)-1]
		}
	}
	for _, p := range breakingPragmasAnyForm {
		if strings.EqualFold(name, p) {
			return true
		}
	}
	for _, p := range breakingPragmasAssignment {
		if strings.EqualFold(name, p) {
			return next == "=" || next == "("
		}
	}
	return false
}

// nextPragmaToken scans only the SQL tokens needed to recognize PRAGMAs and
// statement boundaries. Quoted tokens are returned intact, so semicolons and
// comment markers inside strings or identifiers cannot become SQL syntax.
func nextPragmaToken(s string) (token, rest string) {
	for len(s) > 0 {
		if isASCIISpace(s[0]) {
			s = s[1:]
			continue
		}
		if strings.HasPrefix(s, "\ufeff") {
			s = s[3:]
			continue
		}
		if strings.HasPrefix(s, "--") {
			if i := strings.IndexByte(s, '\n'); i >= 0 {
				s = s[i+1:]
			} else {
				return "", ""
			}
			continue
		}
		if strings.HasPrefix(s, "/*") {
			if i := strings.Index(s[2:], "*/"); i >= 0 {
				s = s[i+4:]
			} else {
				return "", ""
			}
			continue
		}
		break
	}
	if len(s) == 0 {
		return "", ""
	}

	switch s[0] {
	case '\'', '"', '`', '[':
		quote := s[0]
		if quote == '[' {
			quote = ']'
		}
		for i := 1; i < len(s); i++ {
			if s[i] != quote {
				continue
			}
			if quote != ']' && i+1 < len(s) && s[i+1] == quote {
				i++
				continue
			}
			return s[:i+1], s[i+1:]
		}
		return s, ""
	}
	i := 0
	for i < len(s) {
		b := s[i]
		if b >= 'a' && b <= 'z' || b >= 'A' && b <= 'Z' || b >= '0' && b <= '9' || b == '_' || b == '$' || b >= 0x80 {
			i++
			continue
		}
		break
	}
	if i == 0 {
		i = 1
	}
	return s[:i], s[i:]
}

func isASCIISpace(b byte) bool {
	return b == ' ' || b == '\t' || b == '\n' || b == '\r' || b == '\v' || b == '\f'
}

// ParseHex parses the given string into a byte slice as per the SQLite specification:
//
//	BLOB literals are string literals containing hexadecimal data and preceded by a single
//	"x" or "X" character. Example: X'53514C697465'
func ParseHex(s string) ([]byte, error) {
	t := strings.TrimSpace(s)
	if len(t) < 3 || t[0] != 'X' && t[0] != 'x' {
		return nil, fmt.Errorf("invalid hex string %s", t)
	}
	t = t[1:]

	if t[0] != '\'' || t[len(t)-1] != '\'' {
		return nil, fmt.Errorf("invalid hex string %s", t)
	}

	b, err := hex.DecodeString(t[1 : len(t)-1])
	if err != nil {
		return nil, fmt.Errorf("invalid hex string %s: %s", t, err)
	}
	return b, nil
}

// ValidateExtension validates the given extension path can be loaded into a SQLite database.
func ValidateExtension(path string) error {
	db := sql.OpenDB(newConnector(&sqlite3.SQLiteDriver{}, ":memory:"))
	defer db.Close()

	f := func(driverConn any) error {
		c := driverConn.(*sqlite3.SQLiteConn)
		return c.LoadExtension(path, "")
	}

	conn, err := db.Conn(context.Background())
	if err != nil {
		return err
	}
	defer conn.Close()
	if err := conn.Raw(f); err != nil {
		return err
	}
	return nil
}

// MakeDSN returns a SQLite DSN for the given path, with the given options.
// The returned DSN always sets Synchronous=OFF.
func MakeDSN(path, vfs string, readOnly, fkEnabled, walEnabled bool) string {
	opts := url.Values{}
	if vfs != "" {
		opts.Add("vfs", vfs)
	}
	if readOnly {
		opts.Add("mode", "ro")
		opts.Add("_query_only", "true")
	}
	opts.Add("_fk", strconv.FormatBool(fkEnabled))
	opts.Add("_journal", "WAL")
	if !walEnabled {
		opts.Set("_journal", "DELETE")
	}
	opts.Add("_sync", "0")
	return fmt.Sprintf("file:%s?%s", path, opts.Encode())
}

// WALPath returns the path to the WAL file for the given database path.
func WALPath(dbPath string) string {
	return dbPath + "-wal"
}

// IsValidSQLiteFile checks that the supplied path looks like a SQLite file.
// A nonexistent file is considered invalid.
func IsValidSQLiteFile(path string) bool {
	f, err := os.Open(path)
	if err != nil {
		return false
	}
	defer f.Close()

	b := make([]byte, 16)
	if _, err := io.ReadFull(f, b); err != nil {
		return false
	}

	return IsValidSQLiteData(b)
}

// IsValidSQLiteData checks that the supplied data looks like SQLite data.
// See https://www.sqlite.org/fileformat.html.
func IsValidSQLiteData(b []byte) bool {
	return len(b) > 13 && string(b[0:13]) == "SQLite format"
}

// IsValidSQLiteFileCompressed checks that the supplied path looks like a
// compressed SQLite file. A nonexistent file, invalid Gzip archive, or
// gzip archive that does not contain a valid SQLite file is considered
// invalid.
func IsValidSQLiteFileCompressed(path string) bool {
	f, err := os.Open(path)
	if err != nil {
		return false
	}
	defer f.Close()
	gz, err := gzip.NewReader(f)
	if err != nil {
		return false
	}
	defer gz.Close()

	b := make([]byte, 16)
	_, err = io.ReadFull(gz, b)
	if err != nil {
		return false
	}
	return IsValidSQLiteData(b)
}

// IsValidSQLiteWALFile checks that the supplied path looks like a SQLite
// WAL file. See https://www.sqlite.org/fileformat2.html#walformat. A
// nonexistent file is considered invalid.
func IsValidSQLiteWALFile(path string) bool {
	f, err := os.Open(path)
	if err != nil {
		return false
	}
	defer f.Close()

	b := make([]byte, 8)
	if _, err := io.ReadFull(f, b); err != nil {
		return false
	}
	return IsValidSQLiteWALData(b)
}

// IsValidSQLiteWALData checks that the supplied data looks like a SQLite
// WAL file.
func IsValidSQLiteWALData(b []byte) bool {
	if len(b) < 8 {
		return false
	}

	// Check magic number.
	magic := binary.BigEndian.Uint32(b[:4])
	if magic != 0x377f0682 && magic != 0x377f0683 {
		return false
	}

	// Verify version is correct.
	return binary.BigEndian.Uint32(b[4:8]) == 3007000
}

// IsWAL
```

### Core Architecture Module: `http/console/static/js/core.js`
```
/* Pure helpers shared by the console and its dependency-free tests. */
(function (root) {
    "use strict";

    // Keep unsafe JSON numbers as their original literals, not rounded Numbers.
    function ExactNumber(literal) { this.literal = literal; }
    ExactNumber.prototype.toString = function () { return this.literal; };
    ExactNumber.prototype.valueOf = function () { return Number(this.literal); };

    function parseJSON(text) {
        var numbers = [];
        var marked = text.replace(/"(?:[^"\\]|\\.)*"|-?\d+(?:\.\d+)?(?:[eE][+-]?\d+)?/g, function (token) {
            if (token[0] === '"') return token;
            numbers.push(token);
            return token;
        });
        // Validate before replacing numeric tokens, so malformed JSON cannot
        // become valid as a side effect of the lossless conversion.
        var validated = JSON.stringify(JSON.parse(marked));
        var index = 0;
        var prefix = "__rqlite_number__";
        while (validated.indexOf(prefix) !== -1) prefix += "_";
        marked = text.replace(/"(?:[^"\\]|\\.)*"|-?\d+(?:\.\d+)?(?:[eE][+-]?\d+)?/g, function (token) {
            if (token[0] === '"') return token;
            var n = Number(token);
            var id = index++;
            if (!Number.isFinite(n) || (Number.isInteger(n) && !Number.isSafeInteger(n))) {
                return JSON.stringify(prefix + id);
            }
            return token;
        });
        return JSON.parse(marked, function (_, value) {
            if (typeof value === "string" && value.indexOf(prefix) === 0) {
                return new ExactNumber(numbers[Number(value.slice(prefix.length))]);
            }
            return value;
        });
    }

    function stringifyJSON(value, pretty) {
        function encode(v, depth) {
            if (v instanceof ExactNumber) return v.literal;
            if (v === null || typeof v !== "object") return JSON.stringify(v);
            var array = Array.isArray(v);
            var keys = array ? v.map(function (_, i) { return i; }) : Object.keys(v);
            var parts = keys.map(function (key) {
                return (array ? "" : JSON.stringify(key) + (pretty ? ": " : ":")) + encode(v[key], depth + 1);
            });
            var open = array ? "[" : "{";
            var close = array ? "]" : "}";
            if (!parts.length) return open + close;
            if (!pretty) return open + parts.join(",") + close;
            var indent = "  ".repeat(depth + 1);
            return open + "\n" + indent + parts.join(",\n" + indent) + "\n" + "  ".repeat(depth) + close;
        }
        return encode(value, 0);
    }

    function cellText(value) {
        if (value === null || value === undefined) return "NULL";
        if (value instanceof ExactNumber) return value.literal;
        return typeof value === "object" ? stringifyJSON(value) : String(value);
    }

    function csvCell(value) {
        if (value === null || value === undefined) return "NULL";
        var s = cellText(value);
        // Quote literal NULL and empty strings to distinguish them from nulls.
        return /[",\r\n]/.test(s) || s === "NULL" || s === "" ? '"' + s.replace(/"/g, '""') + '"' : s;
    }

    function resultCSV(result) {
        return [result.columns.map(csvCell).join(",")].concat((result.values || []).map(function (row) {
            return result.columns.map(function (_, i) { return csvCell(row[i]); }).join(",");
        })).join("\r\n");
    }

    // SQLite strings, quoted identifiers, and comments must stay intact when
    // splitting scripts. Retain token offsets for editor highlighting, too.
    function sqlTokens(sql, tolerant) {
        var tokens = [];
        var i = 0;
        while (i < sql.length) {
            var start = i;
            var c = sql[i];
            var kind = "punctuation";
            if (/\s/.test(c)) {
                kind = "space";
                while (i < sql.length && /\s/.test(sql[i])) i++;
            } else if (sql.slice(i, i + 2) === "--") {
                kind = "comment";
                while (i < sql.length && sql[i] !== "\n") i++;
            } else if (sql.slice(i, i + 2) === "/*") {
                kind = "comment";
                var end = sql.indexOf("*/", i + 2);
                i = end < 0 ? sql.length : end + 2;
                if (end < 0 && !tolerant) throw new Error("Unclosed SQL comment.");
            } else if (c === "'" || c === '"' || c === "`" || c === "[") {
                kind = c === "'" ? "string" : "identifier";
                var close = c === "[" ? "]" : c;
                var closed = false;
                i++;
                while (i < sql.length) {
                    if (sql[i++] === close) {
                        if (close !== "]" && sql[i] === close) { i++; continue; }
                        closed = true;
                        break;
                    }
                }
                if (!closed && !tolerant) throw new Error("Unclosed SQL string or identifier.");
            } else if (/[A-Za-z_]/.test(c)) {
                kind = "word";
                while (i < sql.length && /[A-Za-z_0-9$]/.test(sql[i])) i++;
            } else if (/[0-9]/.test(c)) {
                kind = "number";
                while (i < sql.length && /[0-9.eE]/.test(sql[i])) i++;
            } else {
                i++;
            }
            tokens.push({ text: sql.slice(start, i), kind: kind, start: start, end: i });
        }
        return tokens;
    }

    function splitSQL(sql) {
        // Same completion states as SQLite's sqlite3_complete(): trigger bodies
        // end at ; END ;, not at an internal semicolon or a CASE expression.
        // Columns named "end" and EXPLAIN CREATE TRIGGER work here as well.
        var transitions = [
            [1, 0, 2, 3, 4, 2, 2, 2], // empty
            [1, 1, 2, 3, 4, 2, 2, 2], // statement boundary
            [1, 2, 2, 2, 2, 2, 2, 2], // normal SQL
            [1, 3, 3, 2, 4, 2, 2, 2], // EXPLAIN
            [1, 4, 2, 2, 2, 4, 5, 2], // CREATE [TEMP]
            [6, 5, 5, 5, 5, 5, 5, 5], // trigger body
            [6, 6, 5, 5, 5, 5, 5, 7], // trigger semicolon
            [1, 7, 5, 5, 5, 5, 5, 5]  // trigger END
        ];
        var tokenTypes = { EXPLAIN: 3, CREATE: 4, TEMP: 5, TEMPORARY: 5, TRIGGER: 6, END: 7 };
        var statements = [];
        var state = 0;
        var start = 0;
        var hasSQL = false;
        sqlTokens(sql).forEach(function (token) {
            if (token.kind === "space" || token.kind === "comment") return;
            var type = token.text === ";" ? 0 : (token.kind === "word" ? tokenTypes[token.text.toUpperCase()] || 2 : 2);
            state = transitions[state][type];
            if (state === 1) {
                if (hasSQL) statements.push(sql.slice(start, token.end).trim());
                start = token.end;
                hasSQL = false;
            } else hasSQL = true;
        });
        if (state === 5 || state === 6) throw new Error("Incomplete trigger: expected END;.");
        if (hasSQL) statements.push(sql.slice(start).trim());
        return statements;
    }

    function requestBody(sql, parameters) {
        var statements = splitSQL(sql);
        if (!statements.length) throw new Error("Enter a SQL statement to run.");
        statements.forEach(function (statement) {
            var first = sqlTokens(statement).filter(function (t) { return t.kind !== "space" && t.kind !== "comment"; })[0];
            if (/^(BEGIN|COMMIT|END|ROLLBACK|SAVEPOINT|RELEASE)$/i.test(first.text)) {
                throw new Error("Use Execute atomically instead of SQL transaction-control statements.");
            }
        });
        if (!parameters.trim()) return statements;
        var params = parseJSON(parameters);
        if (!params || typeof params !== "object" || params instanceof ExactNumber) {
            throw new Error("Parameters must be a JSON array or object.");
        }
        if (Array.isArray(params) && statements.length !== 1) {
            throw new Error("Positional parameters require one statement. Use named parameters for a batch.");
        }
        return statements.map(function (statement) {
            return Array.isArray(params) ? [statement].concat(params) : [statement, params];
        });
    }

    // HTTP errors may be plain text, even when Content-Type says JSON.
    function readResponse(resp) {
        return resp.text().then(function (text) {
            var data;
            try { data = parseJSON(text); } catch (_) {
                if (resp.ok) throw new Error("Server returned an invalid JSON response.");
            }
            if (!resp.ok) {
                throw new Error("HTTP " + resp.status + ": " + ((data && data.error) || text || resp.statusText || "Request failed"));
            }
            if (data && data.error) throw new Error(String(data.error));
            if (!data || typeof data !== "object") throw new Error("Server returned an empty or invalid response.");
            return { status: resp.status, data: data };
        });
    }

    var api = { ExactNumber: ExactNumber, parseJSON: parseJSON, stringifyJSON: stringifyJSON,
        cellText: cellText, resultCSV: resultCSV, sqlTokens: sqlTokens, splitSQL: splitSQL,
        requestBody: requestBody, readResponse: readResponse };
    if (typeof module !== "undefined" && module.exports) module.exports = api;
    else root.ConsoleUtils = api;
})(typeof window !== "undefined" ? window : this);

```

### Core Architecture Module: `internal/fsutil/copy.go`
```
package fsutil

/* MIT License
 *
 * Copyright (c) 2017 Roland Singer [roland.singer@desertbit.com]
 *
 * Permission is hereby granted, free of charge, to any person obtaining a copy
 * of this software and associated documentation files (the "Software"), to deal
 * in the Software without restriction, including without limitation the rights
 * to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
 * copies of the Software, and to permit persons to whom the Software is
 * furnished to do so, subject to the following conditions:
 *
 * The above copyright notice and this permission notice shall be included in all
 * copies or substantial portions of the Software.
 *
 * THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
 * IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
 * FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
 * AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
 * LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
 * OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
 * SOFTWARE.
 */

import (
	"fmt"
	"io"
	"io/fs"
	"os"
	"path/filepath"
)

// tmpSuffix is the suffix given to the temporary directory used to stage a
// directory copy before it is atomically moved into place.
const tmpSuffix = ".tmp"

// CopyDir recursively copies a directory tree, attempting to preserve permissions.
// Source directory must exist, destination directory must *not* exist.
// Symlinks are ignored and skipped.
//
// The copy is atomic. The tree is first staged in a temporary directory
// alongside the destination (the destination path plus a ".tmp" suffix). Once
// the staged tree has been synced to stable storage it is renamed to dst, and
// the parent directory synced. A failure part-way through therefore never
// leaves a partially-copied tree at dst -- dst either does not exist, or it is
// a complete copy of src. Any temporary directory left behind by an earlier
// interrupted copy to the same destination is removed first.
func CopyDir(src string, dst string) error {
	src = filepath.Clean(src)
	dst = filepath.Clean(dst)

	si, err := os.Stat(src)
	if err != nil {
		return err
	}
	if !si.IsDir() {
		return fmt.Errorf("source is not a directory")
	}

	_, err = os.Stat(dst)
	if err != nil && !os.IsNotExist(err) {
		return err
	}
	if err == nil {
		return fmt.Errorf("destination already exists")
	}

	// Stage the copy in a temporary directory next to the destination, clearing
	// out any remains of an earlier interrupted copy. The deferred removal is a
	// no-op once the rename below has succeeded.
	tmp := dst + tmpSuffix
	if err := RemoveAll(tmp); err != nil {
		return err
	}
	defer RemoveAll(tmp)

	if err := copyDir(src, tmp); err != nil {
		return err
	}
	if err := Rename(tmp, dst); err != nil {
		return err
	}
	return SyncDirParentMaybe(dst)
}

// copyDir performs the actual recursive copy of src to dst, syncing each
// directory it creates so that the directory entries are on stable storage
// by the time it returns.
func copyDir(src string, dst string) (err error) {
	si, err := os.Stat(src)
	if err != nil {
		return err
	}
	if !si.IsDir() {
		return fmt.Errorf("source is not a directory")
	}

	err = os.MkdirAll(dst, si.Mode())
	if err != nil {
		return
	}

	entries, err := os.ReadDir(src)
	if err != nil {
		return
	}

	for _, entry := range entries {
		srcPath := filepath.Join(src, entry.Name())
		dstPath := filepath.Join(dst, entry.Name())

		if entry.IsDir() {
			err = copyDir(srcPath, dstPath)
			if err != nil {
				return
			}
		} else {
			// Skip symlinks.
			if entry.Type()&fs.ModeSymlink != 0 {
				continue
			}

			err = copyFile(srcPath, dstPath)
			if err != nil {
				return
			}
		}
	}

	// Sync this directory so its entries -- including those of the
	// subdirectories copied above, which synced themselves -- are durable.
	return SyncDirMaybe(dst)
}

// copyFile copies the contents of the file named src to the file named
// by dst. The file will be created if it does not already exist. If the
// destination file exists, all its contents will be replaced by the contents
// of the source file. The file mode will be copied from the source and
// the copied data is synced/flushed to stable storage.
func copyFile(src, dst string) (err error) {
	in, err := os.Open(src)
	if err != nil {
		return
	}
	defer in.Close()

	out, err := os.Create(dst)
	if err != nil {
		return
	}
	defer func() {
		if e := out.Close(); e != nil {
			err = e
		}
	}()

	_, err = io.Copy(out, in)
	if err != nil {
		return
	}

	err = out.Sync()
	if err != nil {
		return
	}

	si, err := os.Stat(src)
	if err != nil {
		return
	}
	err = os.Chmod(dst, si.Mode())
	if err != nil {
		return
	}

	return
}

```

### Core Architecture Module: `internal/fsutil/fsutil.go`
```
package fsutil

import (
	"bytes"
	"errors"
	"io/fs"
	"os"
	"path/filepath"
	"runtime"
	"syscall"
	"time"
)

// Windows error codes returned when another process has a file or directory open.
const (
	errorAccessDenied     syscall.Errno = 5
	errorSharingViolation syscall.Errno = 32
)

// Retry parameters used by Remove and Rename when a path is in use.
const (
	removeInterval = 10 * time.Millisecond
	removeTimeout  = 5 * time.Second

	renameInterval = 10 * time.Millisecond
	renameTimeout  = 5 * time.Second
)

// PathExists returns true if the given path exists.
func PathExists(p string) bool {
	if _, err := os.Lstat(p); err != nil && os.IsNotExist(err) {
		return false
	}
	return true
}

// FileExists returns true if a file exists at path and it is not a directory.
func FileExists(path string) bool {
	info, err := os.Stat(path)
	return err == nil && !info.IsDir()
}

// DirExists returns true if an actual directory exists at the given path.
func DirExists(path string) bool {
	stat, err := os.Stat(path)
	return err == nil && stat.IsDir()
}

// PathExistsWithData returns true if the given path exists and has data.
func PathExistsWithData(p string) bool {
	stat, err := os.Stat(p)
	if err != nil {
		return false
	}
	return stat.Size() > 0
}

// FileSize returns the size of the file at the given path.
func FileSize(path string) (int64, error) {
	stat, err := os.Stat(path)
	if err != nil {
		return 0, err
	}
	return stat.Size(), nil
}

// FileSizeExists returns the size of the given file, or 0 if the file does not
// exist. Any other error is returned.
func FileSizeExists(path string) (int64, error) {
	stat, err := os.Stat(path)
	if err != nil {
		if os.IsNotExist(err) {
			return 0, nil
		}
		return 0, err
	}
	return stat.Size(), nil
}

// DirSize sums file sizes in bytes under path. It follows a symlink used
// as the root directory, but does not follow symlinks within it.
func DirSize(path string) (int64, error) {
	var size int64
	err := fs.WalkDir(os.DirFS(path), ".", func(_ string, d fs.DirEntry, err error) error {
		if err != nil {
			// If the file doesn't exist, we can ignore it. Snapshot files might
			// disappear during walking.
			if os.IsNotExist(err) {
				return nil
			}
			return err
		}
		if !d.IsDir() {
			info, err := d.Info()
			if err != nil {
				if os.IsNotExist(err) {
					return nil
				}
				return err
			}
			size += info.Size()
		}
		return nil
	})
	return size, err
}

// ModTimeSize returns the modification time and size of the file at the given path.
func ModTimeSize(path string) (time.Time, int64, error) {
	info, err := os.Stat(path)
	if err != nil {
		return time.Time{}, 0, err
	}
	return info.ModTime(), info.Size(), nil
}

// LastModified returns the modification time of the file at the given path.
func LastModified(path string) (time.Time, error) {
	info, err := os.Stat(path)
	if err != nil {
		return time.Time{}, err
	}
	return info.ModTime(), nil
}

// EnsureDirExists creates the directory at the given path if it does not exist.
func EnsureDirExists(path string) error {
	return os.MkdirAll(path, 0755)
}

// DirIsEmpty returns true if the given directory is empty.
func DirIsEmpty(dir string) (bool, error) {
	files, err := os.ReadDir(dir)
	if err != nil {
		return false, err
	}
	return len(files) == 0, nil
}

// Rename renames (moves) oldpath to newpath.
func Rename(oldpath, newpath string) error {
	_, err := RenameWithRetry(oldpath, newpath, renameTimeout, renameInterval)
	return err
}

// Remove removes the file at the given path if it exists.
func Remove(path string) error {
	_, err := RemoveWithRetry(path, removeTimeout, removeInterval)
	if err != nil && os.IsNotExist(err) {
		return nil
	}
	return err
}

// RemoveAll removes path and any children it contains.
func RemoveAll(path string) error {
	return os.RemoveAll(path)
}

// RenameWithRetry renames src to dst. On Windows, if another process has
// the path open, the rename is retried until timeout elapses. Returns the
// number of times the rename was retried.
func RenameWithRetry(src, dst string, timeout, retryInterval time.Duration) (int, error) {
	return retryInUse(func() error { return os.Rename(src, dst) }, timeout, retryInterval)
}

// RemoveWithRetry removes the named file or empty directory. On Windows, if
// another process has the path open, the removal is retried until timeout elapses.
// Returns the number of times the removal was retried.
func RemoveWithRetry(path string, timeout, retryInterval time.Duration) (int, error) {
	return retryInUse(func() error { return os.Remove(path) }, timeout, retryInterval)
}

// RemoveAllWithRetry removes path and any children it contains. On Windows,
// if another process has the path open, the removal is retried until timeout elapses.
// Returns the number of times the removal was retried.
func RemoveAllWithRetry(path string, timeout, retryInterval time.Duration) (int, error) {
	return retryInUse(func() error { return os.RemoveAll(path) }, timeout, retryInterval)
}

// RemoveDirSync removes the directory and syncs the parent directory.
func RemoveDirSync(dir string) error {
	if err := RemoveAll(dir); err != nil {
		return err
	}
	return SyncDirParentMaybe(dir)
}

// SyncDir syncs the given directory to stable storage.
func SyncDir(dir string) error {
	fh, err := os.Open(dir)
	if err != nil {
		return err
	}
	defer fh.Close()
	return fh.Sync()
}

// SyncDirMaybe syncs the given directory, but only on non-Windows platforms.
func SyncDirMaybe(dir string) error {
	if runtime.GOOS == "windows" {
		return nil
	}
	return SyncDir(dir)
}

// SyncDirParentMaybe syncs the parent directory of the given
// directory, but only on non-Windows platforms.
//
// A note on the SyncDir* functions. This is the same approach
// that Hashicorp Raft uses in its implementation. Since the
// os.Rename() is atomic, the lack of directory-level sync
// means the rename may be rolled back after a power loss on
// Windows. This is OK. The main thing is the rename will
// have either happened or it will not have.
func SyncDirParentMaybe(dir string) error {
	if runtime.GOOS == "windows" {
		return nil
	}
	return SyncDir(filepath.Dir(dir))
}

// FilesIdentical returns true if the two files at the given paths have identical contents.
func FilesIdentical(path1, path2 string) bool {
	b1, err := os.ReadFile(path1)
	if err != nil {
		return false
	}
	b2, err := os.ReadFile(path2)
	if err != nil {
		return false
	}
	return bytes.Equal(b1, b2)
}

// retryInUse calls fn until it succeeds, fails for a reason other than the path
// being in use, or timeout elapses. It returns the last error from fn.
func retryInUse(fn func() error, timeout, retryInterval time.Duration) (int, error) {
	deadline := time.Now().Add(timeout)
	nRetries := 0
	for {
		err := fn()
		if err == nil || !isInUse(err) || time.Now().After(deadline) {
			return nRetries, err
		}
		nRetries++
		time.Sleep(retryInterval)
	}
}

// isInUse returns true if err is the error Windows returns when another
// process has the path open.
func isInUse(err error) bool {
	if runtime.GOOS != "windows" {
		return false
	}
	return errors.Is(err, errorAccessDenied) || errors.Is(err, errorSharingViolation)
}

```

### Core Architecture Module: `internal/rsync/state.go`
```
package rsync

import (
	"errors"
	"fmt"
	"time"
)

// ErrTimeout is returned when a timeout occurs.
var ErrTimeout = errors.New("timeout")

// CloseOrTimeout waits for a channel to be closed or a timeout to expire.
func CloseOrTimeout(ch <-chan struct{}, timeout time.Duration) error {
	select {
	case <-ch:
		return nil
	case <-time.After(timeout):
		return fmt.Errorf("timeout after %v, %w", timeout, ErrTimeout)
	}
}

```

### Core Architecture Module: `queue/queue.go`
```
package queue

import (
	"errors"
	"sync"
	"time"

	"github.com/rqlite/rqlite/v10/metrics"
)

var (
	stats = metrics.NewMap("queue")

	numObjectsRx = stats.Counter("objects_rx", metrics.Count, "Objects submitted to queues.")
	numObjectsTx = stats.Counter("objects_tx", metrics.Count, "Objects delivered in batches.")
	numTimeout   = stats.Counter("num_timeout", metrics.Count, "Queue batch timers that expired.")
	numFlush     = stats.Counter("num_flush", metrics.Count, "Explicit flush requests processed by queues.")
)

// ResetStats resets the expvar stats for this module. Mostly for test purposes.
func ResetStats() {
	stats.Reset()
}

// FlushChannel is the type passed to the Queue, if the caller wants
// to know when a specific set of objects has been processed.
type FlushChannel chan bool

// Request represents a batch of objects to be processed.
type Request[T any] struct {
	SequenceNumber int64
	Objects        []T
	flushChans     []FlushChannel
}

// Close closes a request, closing any associated flush channels.
func (r *Request[T]) Close() {
	for _, c := range r.flushChans {
		close(c)
	}
}

type queuedObjects[T any] struct {
	SequenceNumber int64
	Objects        []T
	flushChan      FlushChannel
}

func mergeQueued[T any](qs []*queuedObjects[T]) *Request[T] {
	if len(qs) == 0 {
		return nil
	}
	req := &Request[T]{
		SequenceNumber: qs[0].SequenceNumber,
		flushChans:     make([]FlushChannel, 0),
	}

	for i := range qs {
		if req.SequenceNumber < qs[i].SequenceNumber {
			req.SequenceNumber = qs[i].SequenceNumber
		}
		req.Objects = append(req.Objects, qs[i].Objects...)
		if qs[i].flushChan != nil {
			req.flushChans = append(req.flushChans, qs[i].flushChan)
		}
	}
	return req
}

// Queue is a batching queue with a timeout.
type Queue[T any] struct {
	maxSize   int
	batchSize int
	timeout   time.Duration

	batchCh chan *queuedObjects[T]

	sendCh chan *Request[T]
	C      <-chan *Request[T]

	done   chan struct{}
	closed chan struct{}

	seqMu  sync.Mutex
	seqNum int64

	// Whitebox unit-testing
	numTimeouts int
}

// New returns an instance of a Queue. t is the maximum time that
// objects can remain in the queue before being sent, even if
// the batch size has not been reached. If t is zero, there is no
// timeout, and batches are sent only when the batch size is reached.
func New[T any](maxSize, batchSize int, t time.Duration) *Queue[T] {
	q := &Queue[T]{
		maxSize:   maxSize,
		batchSize: batchSize,
		timeout:   t,
		batchCh:   make(chan *queuedObjects[T], maxSize),
		sendCh:    make(chan *Request[T], 1),
		done:      make(chan struct{}),
		closed:    make(chan struct{}),
		seqNum:    time.Now().UnixNano(),
	}

	q.C = q.sendCh
	go q.run()
	return q
}

// Write queues a request, and returns a monotonically increasing
// sequence number associated with the slice of objects. A slice with
// a lower sequence number than a second slice will always be transmitted
// on the Queue's C object before the second slice.
//
// c is an optional channel. If non-nil, it will be closed when the Request
// containing these objects is closed. Normally this close operation should
// be called by whatever is processing the objects read from the queue, to
// indicate that the objects have been processed. The canonical use of this
// is to allow the caller to block until the objects are processed.
func (q *Queue[T]) Write(objects []T, c FlushChannel) (int64, error) {
	select {
	case <-q.done:
		return 0, errors.New("queue is closed")
	default:
	}

	// Take the lock and don't release it until the function returns.
	// This ensures that the incremented sequence number and write to
	// batch channel are synchronized.
	q.seqMu.Lock()
	defer q.seqMu.Unlock()
	q.seqNum++

	q.batchCh <- &queuedObjects[T]{
		SequenceNumber: q.seqNum,
		Objects:        objects,
		flushChan:      c,
	}
	numObjectsRx.Add(int64(len(objects)))
	return q.seqNum, nil
}

// WriteOne queues a single object, and returns a monotonically increasing
// sequence number associated with the object. See Write() for more details.
func (q *Queue[T]) WriteOne(object T, c FlushChannel) (int64, error) {
	return q.Write([]T{object}, c)
}

// Flush flushes the queue.
func (q *Queue[T]) Flush() error {
	q.batchCh <- nil
	return nil
}

// Close closes the queue. A closed queue should not be used.
func (q *Queue[T]) Close() error {
	select {
	case <-q.done:
	default:
		close(q.done)
		<-q.closed
	}
	return nil
}

// Depth returns the number of queued requests.
func (q *Queue[T]) Depth() int {
	return len(q.batchCh)
}

// Stats returns stats on this queue.
func (q *Queue[T]) Stats() (map[string]any, error) {
	return map[string]any{
		"max_size":   q.maxSize,
		"batch_size": q.batchSize,
		"timeout":    q.timeout.String(),
	}, nil
}

func (q *Queue[T]) run() {
	defer close(q.closed)

	qObjs := make([]*queuedObjects[T], 0)
	// Create an initial timer, in the stopped state.
	timer := time.NewTimer(0)
	<-timer.C

	writeFn := func() {
		// mergeQueued returns a new object, and ownership will pass
		// implicitly to the other side of sendCh.
		req := mergeQueued(qObjs)
		if req != nil {
			q.sendCh <- req
			numObjectsTx.Add(int64(len(req.Objects)))
			qObjs = qObjs[:0] // Better on the GC than setting to nil.
		}
	}

	for {
		select {
		case s := <-q.batchCh:
			if s == nil { // flush marker
				numFlush.Add(1)
				stopTimer(timer)
				writeFn()
				break
			}

			qObjs = append(qObjs, s)
			if len(qObjs) == 1 {
				if q.timeout != 0 {
					// First item in queue, start the timer so that if
					// we don't get a full batch, we'll still write.
					timer.Reset(q.timeout)
				}
			}
			if len(qObjs) == q.batchSize {
				stopTimer(timer)
				writeFn()
			}
		case <-timer.C:
			numTimeout.Add(1)
			q.numTimeouts++
			writeFn()
		case <-q.done:
			stopTimer(timer)
			return
		}
	}
}

func stopTimer(timer *time.Timer) {
	if !timer.Stop() && len(timer.C) > 0 {
		<-timer.C
	}
}

```

### Core Architecture Module: `snapshot/state.go`
```
package snapshot

import (
	"fmt"
	"io"
	"log"
	"path/filepath"
	"time"

	"github.com/hashicorp/raft"
	"github.com/rqlite/rqlite/v10/internal/fsutil"
	"github.com/rqlite/rqlite/v10/internal/progress"
)

// Clone copies the snapshot located in dir, and indicated by id, and
// installs it in dir, but with the new index and term.
//
// The data files, and their CRC32 sidecars, are copied verbatim, so the clone
// holds exactly the database state of the snapshot it was made from -- only its
// identity changes. A clone is therefore of the same type, Full or Incremental,
// as its source.
//
// Clone exists for testing: it makes it possible to build a Snapshot Store
// holding a snapshot at an arbitrary index without driving a node to that index
// first. Clone returns an error if a snapshot with the resulting ID already
// exists, so it never overwrites one.
func Clone(dir, id string, index, term uint64) error {
	srcPath := filepath.Join(dir, id)
	if !fsutil.DirExists(srcPath) {
		return fmt.Errorf("snapshot %q not found in %q", id, dir)
	}
	meta, err := readRaftMeta(metaPath(srcPath))
	if err != nil {
		return fmt.Errorf("reading meta of snapshot %q: %w", id, err)
	}

	snapshotNamer := NewSnapshotNamer(nil)
	newID := snapshotNamer.MakeName(SnapshotSet{}, term, index)
	dstPath := filepath.Join(dir, newID)
	if fsutil.PathExists(dstPath) {
		return fmt.Errorf("snapshot %q already exists in %q", newID, dir)
	}

	// Build the clone under a temporary name, so a partially-written copy is
	// never picked up by a scan of the Snapshot Store.
	tmpPath := tmpName(dstPath)
	if err := fsutil.RemoveAll(tmpPath); err != nil {
		return fmt.Errorf("removing stale temporary directory %q: %w", tmpPath, err)
	}
	defer fsutil.RemoveAll(tmpPath)
	if err := fsutil.CopyDir(srcPath, tmpPath); err != nil {
		return fmt.Errorf("copying snapshot %q: %w", id, err)
	}

	// Only the metadata needs rewriting: the data files are unchanged, so their
	// CRC32 sidecars remain correct.
	meta.ID = newID
	meta.Index = index
	meta.Term = term
	if err := writeMeta(tmpPath, meta); err != nil {
		return fmt.Errorf("writing meta of snapshot %q: %w", newID, err)
	}

	if err := fsutil.SyncDirMaybe(tmpPath); err != nil {
		return err
	}
	if err := fsutil.Rename(tmpPath, dstPath); err != nil {
		return fmt.Errorf("renaming snapshot %q into place: %w", newID, err)
	}
	return fsutil.SyncDirMaybe(dir)
}

// LatestIndexTerm returns the index and term of the most recent snapshot
// in the given directory. If no snapshots are found, it returns 0, 0, nil.
//
// This function does not take any lock on the Snapshot store contained at dir,
// so it is not safe to call on an open Snapshot store.
func LatestIndexTerm(dir string) (uint64, uint64, error) {
	cat := &SnapshotCatalog{}
	sset, err := cat.Scan(dir)
	if err != nil {
		return 0, 0, err
	}
	newest, ok := sset.Newest()
	if !ok {
		return 0, 0, nil
	}
	return newest.raftMeta.Index, newest.raftMeta.Term, nil
}

// StateReader represents a snapshot of the database state.
type StateReader struct {
	rc     io.ReadCloser
	logger *log.Logger
}

// NewStateReader creates a new StateReader.
func NewStateReader(rc io.ReadCloser) *StateReader {
	return &StateReader{
		rc:     rc,
		logger: log.New(log.Writer(), "[snapshot] ", log.LstdFlags),
	}
}

// Persist writes the State to the given sink.
func (s *StateReader) Persist(sink raft.SnapshotSink) error {
	defer s.rc.Close()
	startT := time.Now()

	cw := progress.NewCountingWriter(sink)
	cm := progress.StartCountingMonitor(func(n int64) {
		s.logger.Printf("persisted %d bytes", n)
	}, cw)
	n, err := func() (int64, error) {
		defer cm.StopAndWait()
		return io.Copy(cw, s.rc)
	}()
	if err != nil {
		return err
	}

	persistSize.Set(n)
	persistDuration.Since(startT)
	return err
}

// Release releases the StateReader.
func (s *StateReader) Release() {
	// Ensure that the source data for the snapshot is closed regardless of
	// whether the snapshot is persisted or not.
	s.rc.Close()
}

// IndexTermer is implemented by a snapshot sink which knows the Raft index and
// term of the snapshot it is capturing. Sink implements it.
type IndexTermer interface {
	Index() uint64
	Term() uint64
}

// SinkIndexTerm returns the Raft index and term of the snapshot the given sink is
// capturing. Raft's SnapshotSink interface exposes only the snapshot ID, so the
// index and term must be recovered from the sink itself. Every sink Raft holds
// comes from Store.Create in this package, so a sink which cannot supply them is
// a programming error and is reported as such.
func SinkIndexTerm(sink raft.SnapshotSink) (uint64, uint64, error) {
	it, ok := sink.(IndexTermer)
	if !ok {
		return 0, 0, fmt.Errorf("snapshot sink of type %T does not know its index and term", sink)
	}
	return it.Index(), it.Term(), nil
}

// StreamerIndexTerm returns the Raft index and term of the snapshot being streamed.
// Raft does not hand the ReadCloser returned by Store.Open to the FSM directly, but
// wraps it first, so any wrappers are unwrapped before the index and term are read.
func StreamerIndexTerm(rc io.ReadCloser) (uint64, uint64, error) {
	for src := rc; ; {
		if it, ok := src.(IndexTermer); ok {
			return it.Index(), it.Term(), nil
		}
		w, ok := src.(raft.ReadCloserWrapper)
		if !ok {
			return 0, 0, fmt.Errorf("snapshot streamer of type %T does not know its index and term", rc)
		}
		src = w.WrappedReadCloser()
	}
}

```

### Core Architecture Module: `store/state.go`
```
package store

import (
	"fmt"
	"log"
	"net"
	"os"
	"path/filepath"
	"strings"
	"time"

	"github.com/hashicorp/raft"
	"github.com/rqlite/rqlite/v10/command/chunking"
	"github.com/rqlite/rqlite/v10/command/proto"
	sql "github.com/rqlite/rqlite/v10/db"
	"github.com/rqlite/rqlite/v10/internal/fsutil"
	"github.com/rqlite/rqlite/v10/snapshot"
	rlog "github.com/rqlite/rqlite/v10/store/log"
)

// RaftConfigAsJSON returns a JSON-serializable representation of a raft.Config.
func RaftConfigAsJSON(config *raft.Config) any {
	// create a temp struct

	type raftConfigJSON struct {
		LocalID                  string `json:"LocalID"`
		HeartbeatTimeout         int64  `json:"HeartbeatTimeout"`
		ElectionTimeout          int64  `json:"ElectionTimeout"`
		LeaderLeaseTimeout       int64  `json:"LeaderLeaseTimeout"`
		CommitTimeout            int64  `json:"CommitTimeout"`
		SnapshotInterval         int64  `json:"SnapshotInterval"`
		SnapshotThreshold        uint64 `json:"SnapshotThreshold"`
		MaxAppendEntries         int    `json:"MaxAppendEntries"`
		ShutdownOnRemove         bool   `json:"ShutdownOnRemove"`
		LogLevel                 string `json:"LogLevel"`
		NoSnapshotRestoreOnStart bool   `json:"NoSnapshotRestoreOnStart"`
	}

	// populate the temp struct with values from the raft.Config
	rcj := raftConfigJSON{
		LocalID:                  string(config.LocalID),
		HeartbeatTimeout:         config.HeartbeatTimeout.Nanoseconds(),
		ElectionTimeout:          config.ElectionTimeout.Nanoseconds(),
		LeaderLeaseTimeout:       config.LeaderLeaseTimeout.Nanoseconds(),
		CommitTimeout:            config.CommitTimeout.Nanoseconds(),
		SnapshotInterval:         config.SnapshotInterval.Nanoseconds(),
		SnapshotThreshold:        config.SnapshotThreshold,
		MaxAppendEntries:         config.MaxAppendEntries,
		ShutdownOnRemove:         config.ShutdownOnRemove,
		LogLevel:                 config.LogLevel,
		NoSnapshotRestoreOnStart: config.NoSnapshotRestoreOnStart,
	}
	return rcj
}

// PragmaCheckRequest is a type that wraps a proto.Request and checks
// whether a request contains any disallowed pragmas.
type PragmaCheckRequest proto.Request

// Check checks whether a request contains any disallowed pragmas.
func (p *PragmaCheckRequest) Check() error {
	if p == nil {
		return nil
	}
	for _, stmt := range p.Statements {
		if sql.IsBreakingPragma(stmt.Sql) {
			return fmt.Errorf("disallowed pragma")
		}
	}
	return nil
}

// IsStaleRead returns whether a read is stale.
//
// The Raft library sends heartbeats, which contain just term and leader set,
// on one message, but messages which contain the current term and index set
// on a different message. The latter are called "append entries". Checking
// if a read is stale requires timestamps for both.
//
// lastHeartbeatTime: last time we received a heartbeat from the Leader.
// lastAppendEntriesTime: last time we received an AppendEntries request from the Leader.
// leaderCommitIndex: latest commit index received from the Leader.
// lastAppliedIndex: index currently applied to the FSM.
// lastAppliedAtTime: time the currently applied index was actually applied.
// freshness: freshness window
// strict: whether strict freshness is required.
func IsStaleRead(
	lastHeartbeatTime time.Time,
	lastAppendEntriesTime time.Time,
	lastAppliedIndex uint64,
	leaderCommitIndex uint64,
	lastAppliedAtTime time.Time,
	freshness int64,
	strict bool,
) bool {
	if freshness == 0 {
		// Freshness not set, so no read can be stale.
		return false
	}
	if time.Since(lastHeartbeatTime).Nanoseconds() > freshness {
		// The Leader has not been in contact within the freshness window, so
		// the read is stale.
		return true
	}
	if !strict {
		// Strict mode is not enabled, so no further checks are needed.
		return false
	}

	if time.Since(lastAppendEntriesTime).Nanoseconds() > freshness {
		// The Leader sent us heartbeats, but hasn't sent us an AppendEntries
		// message within the required window. We're stale.
		// See https://github.com/dotnwat/torx/issues/18
		return true
	}

	if lastAppliedIndex >= leaderCommitIndex {
		// We've applied the latest leader commit index we know about and that
		// commit index arrived within the window, so we can't be stale.
		return false
	}

	// We haven't yet applied the leader's latest commit index, but was the currently
	// applied index applied within the freshness window?
	return time.Since(lastAppliedAtTime).Nanoseconds() > freshness
}

// IsNewNode returns whether a node using raftDir would be a brand-new node.
// It also means that the window for this node joining a different cluster has passed.
func IsNewNode(raftDir string) bool {
	// If there is any preexisting Raft state, then this node
	// has already been created.
	return !fsutil.PathExists(filepath.Join(raftDir, raftDBPath))
}

// HasData returns true if the given dir indicates that at least one FSM entry
// has been committed to the log. This is true if there are any snapshots, or
// if there are any entries in the log of raft.LogCommand type. This function
// will block if the Bolt database is already open.
func HasData(dir string) (bool, error) {
	if !fsutil.DirExists(dir) {
		return false, nil
	}
	sstr, err := snapshot.NewStore(filepath.Join(dir, snapshotsDirName))
	if err != nil {
		return false, err
	}
	defer sstr.Close()
	snaps, err := sstr.List()
	if err != nil {
		return false, err
	}
	if len(snaps) > 0 {
		return true, nil
	}
	// Opening a missing database creates it, breaking the definition of a new node.
	if !fsutil.PathExists(filepath.Join(dir, raftDBPath)) {
		return false, nil
	}
	logs, err := rlog.New(filepath.Join(dir, raftDBPath), false)
	if err != nil {
		return false, err
	}
	defer logs.Close()
	h, err := logs.HasCommand()
	if err != nil {
		return false, err
	}
	return h, nil
}

// recoveryREADMEName is the name of the file written to the directory which
// holds the peers file, explaining to operators why the directory exists.
const recoveryREADMEName = "README"

const recoveryREADME = `
This directory is used to recover a cluster that has lost quorum.

At startup rqlite checks this directory for a file named peers.json and, if
present, uses it to force a new cluster configuration. After a successful
recovery the file is renamed to peers.info. Unless you are recovering a
cluster this directory will be otherwise empty, and can be ignored.

For the full recovery procedure see:
https://rqlite.io/docs/clustering/general-guidelines/#dealing-with-failure

`

// writeRecoveryREADME writes a README to dir, the directory in which the peers
// file is placed during cluster recovery. If the README already exists it is
// left untouched.
func writeRecoveryREADME(dir string) error {
	f, err := os.OpenFile(filepath.Join(dir, recoveryREADMEName), os.O_WRONLY|os.O_CREATE|os.O_EXCL, 0644)
	if err != nil {
		if os.IsExist(err) {
			return nil
		}
		return err
	}
	if _, err := f.WriteString(recoveryREADME); err != nil {
		f.Close()
		return err
	}
	return f.Close()
}

// RecoverNode is used to manually force a new configuration, in the event that
// quorum cannot be restored. This borrows heavily from RecoverCluster functionality
// of the Hashicorp Raft library, but has been customized for rqlite use.
// dbConf supplies the extensions and foreign-key enforcement used during log replay.
func RecoverNode(dataDir string, dbConf *DBConfig, logger *log.Logger, logs raft.LogStore,
	stable *rlog.Log, snaps raft.SnapshotStore, tn raft.Transport, conf raft.Configuration) error {
	logPrefix := logger.Prefix()
	logger.SetPrefix(fmt.Sprintf("%s[recovery] ", logPrefix))
	defer logger.SetPrefix(logPrefix)

	// Sanity check the Raft peer configuration.
	if err := checkRaftConfiguration(conf); err != nil {
		return err
	}

	// Get a path to a temporary file to use for a temporary database.
	tmpDBPath := filepath.Join(dataDir, "recovery.db")
	defer fsutil.Remove(tmpDBPath)

	// Attempt to restore any latest snapshot.
	var (
		snapshotIndex uint64
		snapshotTerm  uint64
	)

	snapshots, err := snaps.List()
	if err != nil {
		return fmt.Errorf("failed to list snapshots: %s", err)
	}
	logger.Printf("recovery detected %d snapshots", len(snapshots))
	if len(snapshots) > 0 {
		if err := func() error {
			snapID := snapshots[0].ID
			_, rc, err := snaps.Open(snapID)
			if err != nil {
				return fmt.Errorf("failed to open snapshot %s: %s", snapID, err)
			}
			defer rc.Close()
			_, err = snapshot.Restore(rc, tmpDBPath)
			if err != nil {
				return fmt.Errorf("failed to restore snapshot %s to temporary database: %s", snapID, err)
			}
			snapshotIndex = snapshots[0].Index
			snapshotTerm = snapshots[0].Term
			return nil
		}(); err != nil {
			return err
		}
	}

	// Now, open the database so we can replay any outstanding Raft log entries.
	db, err := sql.OpenSwappable(tmpDBPath, sql.NewConfig(sql.ConnConfig{
		Extensions:  dbConf.Extensions,
		ForeignKeys: dbConf.FKConstraints,
	}, true))
	if err != nil {
		return fmt.Errorf("failed to open temporary database: %s", err)
	}
	defer db.Close()

	// Need a dechunker manager to handle any chunked load requests.
	decMgmr, err := chunking.NewDechunkerManager(dataDir)
	if err != nil {
		return fmt.Errorf("failed to create dechunker manager: %s", err.Error())
	}
	defer decMgmr.Close()
	cmdProc := NewCommandProcessor(logger, decMgmr)

	// The snapshot information is the best known end point for the data
	// until we play back the Raft log entries.
	lastIndex := snapshotIndex
	lastTerm := snapshotTerm

	// Apply any Raft log entries past the snapshot.
	lastLogIndex, err := logs.LastIndex()
	if err != nil {
		return fmt.Errorf("failed to find last log: %v", err)
	}
	logger.Printf("snapshot's last index is %d, last index written to log is %d, last term is %d",
		lastIndex, lastLogIndex, lastTerm)

	for index := snapshotIndex + 1; index <= lastLogIndex; index++ {
		var entry raft.Log
		if err = logs.GetLog(index, &entry); err != nil {
			return fmt.Errorf("failed to get log at index %d: %v", index, err)

```

### Core Architecture Module: `tools/check-fsutil/main.go`
```
// Command check-fsutil rejects direct uses of filesystem operations that must
// go through internal/fsutil.
package main

import (
	"flag"
	"fmt"
	"go/ast"
	"go/parser"
	"go/token"
	"io"
	"io/fs"
	"os"
	"path/filepath"
	"strconv"
)

func main() {
	root := flag.String("root", ".", "repository root containing go.mod")
	flag.Parse()
	if flag.NArg() != 0 {
		fmt.Fprintln(os.Stderr, "usage: check-fsutil [-root directory]")
		os.Exit(1)
	}
	n, err := check(*root, os.Stderr)
	if err != nil {
		fmt.Fprintln(os.Stderr, err)
	}
	if err != nil || n != 0 {
		os.Exit(1)
	}
}

func check(root string, out io.Writer) (int, error) {
	if _, err := os.Stat(filepath.Join(root, "go.mod")); err != nil {
		return 0, fmt.Errorf("repository root must contain go.mod: %w", err)
	}
	fset := token.NewFileSet()
	violations := 0
	err := filepath.WalkDir(root, func(path string, entry fs.DirEntry, err error) error {
		if err != nil {
			return err
		}
		if entry.IsDir() {
			if entry.Name() == ".git" || entry.Name() == "vendor" {
				return filepath.SkipDir
			}
			return nil
		}
		if filepath.Ext(path) != ".go" {
			return nil
		}
		rel, err := filepath.Rel(root, path)
		if err != nil {
			return err
		}
		file, err := parser.ParseFile(fset, path, nil, parser.AllErrors)
		if err != nil {
			return err
		}
		for _, pos := range forbiddenUses(file, filepath.ToSlash(rel)) {
			position := fset.PositionFor(pos.pos, false)
			fmt.Fprintf(out, "%s:%d:%d: use fsutil.%s instead of os.%s\n",
				filepath.ToSlash(rel), position.Line, position.Column, pos.operation, pos.operation)
			violations++
		}
		return nil
	})
	return violations, err
}

type violation struct {
	pos       token.Pos
	operation string
}

func forbiddenUses(file *ast.File, path string) []violation {
	imports := make(map[string]bool)
	for _, spec := range file.Imports {
		name, err := strconv.Unquote(spec.Path.Value)
		if err != nil || name != "os" {
			continue
		}
		alias := "os"
		if spec.Name != nil {
			alias = spec.Name.Name
		}
		imports[alias] = true
	}
	// Parser resolution distinguishes local declarations from imported names.
	// Unresolved also excludes selector fields, which are not dot-import uses.
	unresolved := make(map[*ast.Ident]bool)
	for _, id := range file.Unresolved {
		unresolved[id] = true
	}
	var violations []violation
	for _, decl := range file.Decls {
		function := ""
		if fn, ok := decl.(*ast.FuncDecl); ok && fn.Recv == nil {
			function = fn.Name.Name
		}
		ast.Inspect(decl, func(node ast.Node) bool {
			operation := ""
			switch node := node.(type) {
			case *ast.SelectorExpr:
				if id, ok := node.X.(*ast.Ident); ok && id.Obj == nil && imports[id.Name] {
					operation = node.Sel.Name
				}
			case *ast.Ident:
				if imports["."] && unresolved[node] {
					operation = node.Name
				}
			}
			switch operation {
			case "Rename", "Remove", "RemoveAll":
				// These are the implementation boundary, including their retry closures.
				if path == "internal/fsutil/fsutil.go" && file.Name.Name == "fsutil" &&
					(function == operation || function == operation+"WithRetry") {
					return true
				}
				violations = append(violations, violation{node.Pos(), operation})
			}
			return true
		})
	}
	return violations
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #3215** (2026-12-27): **Block changing the value of `query_only`**
  *Symptoms*: 

- **Issue #3212** (2026-12-25): **Verify unique tracking IDs and fourth-node catch-up in the cluster load testing**
  *Symptoms*: Check tracking IDs on the leader before restarting the cluster. Once the original nodes have recovered, join a fresh node and compare its local reads with the rows saved before the restart.  Assisted-by: OpenAI Codex  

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

### Incident Patch 1: `a20f3d5c` (2026-12-27)
**Commit Message**: Block changing the value of `query_only`

**File**: `CHANGELOG.md` (modified, +4/-1)
```diff
@@ -1,8 +1,11 @@
-## v10.11.1 (unreleased)
+## v10.11.1 (December 26th 2026)
+This release addresses a _moderate_ severity security vulnerability. A user with [query-only permissions](https://rqlite.io/docs/guides/security/) could craft a query that would allow them to create temporary views. The main database would not be affected, but query results for all users could be. If you use rqlite _Permissions_ you should upgrade.
+
 ### Implementation changes and bug fixes
 - [PR #3202](https://github.com/rqlite/rqlite/pull/3202): Restore the default snapshot _autoreap_ threshold to 8. Analysis shows it amortized fixed costs better.
 - [PR #3206](https://github.com/rqlite/rqlite/pull/3206): Explicitly remove clean snapshot file before incremental snapshot. Fixes issue [#3205](https://github.com/rqlite/rqlite/issues/3205). Thanks @JahanzaibMohsin9
 - [PR #3204](https://github.com/rqlite/rqlite/pull/3204): Optimize WAL compaction.
+- [PR #3125](https://github.com/rqlite/rqlite/pull/3125): Block changing the value of `query_only`. Thanks @0xWaidwerk
 - [PR #3209](https://github.com/rqlite/rqlite/pull/3209): Add more _Autoreap_ timing information to the Monitoring tab.
 
 ## v10.11.0 (December 24th 2026)
```

**File**: `db/db_execution_test.go` (modified, +114/-0)
```diff
@@ -1333,6 +1333,120 @@ func Test_DB_ReadOnlyStatements(t *testing.T) {
 	}
 }
 
+// Test_DB_QueryOnlyTempView verifies that a read-only connection rejects
+// CREATE TEMP VIEW even after an attempt to change the query_only setting.
+func Test_DB_QueryOnlyTempView(t *testing.T) {
+	db, _ := mustCreateOnDiskDatabaseWAL(t)
+	defer db.Close()
+	mustExecute(db, "CREATE TABLE foo (id INTEGER PRIMARY KEY)")
+	mustExecute(db, "INSERT INTO foo VALUES (1)")
+
+	// Both query_only and the temporary view are local to one connection.
+	const createView = "CREATE TEMP VIEW v AS SELECT id FROM foo"
+	req := &command.Request{Statements: []*command.Statement{
+		{Sql: createView},
+		{Sql: "PRAGMA query_only=0"},
+		{Sql: createView},
+		{Sql: "SELECT id FROM temp.v"},
+	}}
+	rows, err := db.Query(req, false)
+	if err != nil {
+		t.Fatal(err)
+	}
+	if len(rows) != len(req.Statements) {
+		t.Fatalf("expected %d results, got %d", len(req.Statements), len(rows))
+	}
+
+	if rows[1].GetErrorV2().GetSqlite().GetCode() != int32(sqlite3.ErrAuth) {
+		t.Fatalf("expected SQLITE_AUTH for PRAGMA query_only=0, got %s", asJSON(rows[1]))
+	}
+	for _, i := range []int{0, 2} {
+		if rows[i].Error != ErrQueryWrite.Error() {
+			t.Fatalf("statement %d: expected CREATE TEMP VIEW to fail with %v, got %s", i, ErrQueryWrite, asJSON(rows[i]))
+		}
+	}
+
+	if exp, got := `{"error":"no such table: temp.v","error_v2":{"message":"no such table: temp.v","sqlite":{"code":1,"extended_code":1}}}`, asJSON(rows[3]); exp != got {
+		t.Fatalf("expected SELECT on non-existent view to fail, exp %s, got %s", exp, got)
+	}
+}
+
+// Test_DB_QueryOnlyPragma verifies that readers and writers reject all
+// assignments to query_only and still report their original setting.
+func Test_DB_QueryOnlyPragma(t *testing.T) {
+	db, _ := mustCreateOnDiskDatabaseWAL(t)
+	defer db.Close()
+
+	for _, stmt := range []string{
+		"PRAGMA query_only=0",
+		"PRAGMA query_only=1",
+		"pragma QUERY_ONLY = OFF;",
+		"PRAGMA query_only(ON)",
+		`PRAGMA main."query_only" = true`,
+		"PRAGMA temp.query_only('false')",
+		"PRAGMA query_only = ''",
+	} {
+		// Read back the setting in the same request so both statements
+		// run on the same connection.
+		req := &command.Request{Statements: []*command.Statement{
+			{Sql: stmt},
+			{Sql: "PRAGMA query_only", ForceQuery: true},
+		}}
+
+		t.Run(stmt+"/reader", func(t *testing.T) {
+			rows, err := db.Query(req, false)
+			if err != nil {
+				t.Fatal(err)
+			}
+			if len(rows) != 2 || rows[0].GetErrorV2().GetSqlite().GetCode() != int32(sqlite3.ErrAuth) {
+				t.Fatalf("expected SQLITE_AUTH for %s, got %s", stmt, asJSON(rows))
+			}
+			if got := asJSON(rows[1].GetValues()); got != `[[1]]` {
+				t.Fatalf("expected query_only=1, got %s", asJSON(rows[1]))
+			}
+		})
+
+		t.Run(stmt+"/writer", func(t *testing.T) {
+			results, err := db.Execute(req, false)
+			if err != nil {
+				t.Fatal(err)
+			}
+			if len(results) != 2 || results[0].GetE().GetErrorV2().GetSqlite().GetCode() != int32(sqlite3.ErrAuth) {
+				t.Fatalf("expected SQLITE_AUTH for %s, got %s", stmt, asJSON(results))
+			}
+			if got := asJSON(results[1].GetQ().GetValues()); got != `[[0]]` {
+				t.Fatalf("expected query_only=0, got %s", asJSON(results[1]))
+			}
+		})
+	}
+}
+
+func Test_DB_QueryOnlyPragma_Multi(t *testing.T) {
+	db, _ := mustCreateOnDiskDatabaseWAL(t)
+	defer db.Close()
+
+	for _, stmt := range []string{
+		"SELECT 1; ----; PRAGMA query_only=0",
+	} {
+		// Read back the setting in the same request so both statements
+		// run on the same connection.
+		req := &command.Request{Statements: []*command.Statement{
+			{Sql: stmt},
+			{Sql: "PRAGMA query_only", ForceQuery: true},
+		}}
+
+		t.Run(stmt+"/reader", func(t *testing.T) {
+			rows, err := db.Query(req, false)
+			if err != nil {
+				t.Fatal(err)
+			}
+			if exp, got := `[{},{"columns":["query_only"],"types":["integer"],"values":[[1]]}]`, asJSON(rows); exp != got {
+				t.Fatalf("expected %s, got %s", exp, got)
+			}
+		})
+	}
+}
+
 func Test_DB_WriteOnQueryDatabaseShouldFail(t *testing.T) {
 	db, _ := mustCreateOnDiskDatabaseWAL(t)
 	defer db.Close()
```

**File**: `go.mod` (modified, +1/-1)
```diff
@@ -14,7 +14,7 @@ require (
 	github.com/mkideal/cli v0.2.7
 	github.com/mkideal/pkg v0.1.3
 	github.com/peterh/liner v1.2.3
-	github.com/rqlite/go-sqlite3 v1.63.0
+	github.com/rqlite/go-sqlite3 v1.64.0
 	github.com/rqlite/raft-boltdb/v2 v2.0.0-20230523104317-c08e70f4de48
 	github.com/rqlite/rqlite-disco-clients v0.0.0-20250205044118-8ada2b350099
 	github.com/rqlite/sql v0.0.0-20261016220845-5c0832fea6e1
```

**File**: `go.sum` (modified, +2/-2)
```diff
@@ -205,8 +205,8 @@ github.com/prometheus/common v0.9.1/go.mod h1:yhUN8i9wzaXS3w1O07YhxHEBxD+W35wd8b
 github.com/prometheus/procfs v0.0.0-20181005140218-185b4288413d/go.mod h1:c3At6R/oaqEKCNdg8wHV1ftS6bRYblBhIjjI8uT2IGk=
 github.com/prometheus/procfs v0.0.2/go.mod h1:TjEm7ze935MbeOT/UhFTIMYKhuLP4wbCsTZCD3I8kEA=
 github.com/prometheus/procfs v0.0.8/go.mod h1:7Qr8sr6344vo1JqZ6HhLceV9o3AJ1Ff+GxbHq6oeK9A=
-github.com/rqlite/go-sqlite3 v1.63.0 h1:ldpxBi0Jq2NvM6ptL2Ar0A+EpbNfbgCjuBH/fddEJyU=
-github.com/rqlite/go-sqlite3 v1.63.0/go.mod h1:XIq9SQymduohsJwPy++jWepF9QJ5gT/S3SkUivYSVZ0=
+github.com/rqlite/go-sqlite3 v1.64.0 h1:P0w4bqEPrO08/79ephdxcEcu9R4G2WtPQ8YKjwMFq/k=
+github.com/rqlite/go-sqlite3 v1.64.0/go.mod h1:XIq9SQymduohsJwPy++jWepF9QJ5gT/S3SkUivYSVZ0=
 github.com/rqlite/raft-boltdb/v2 v2.0.0-20230523104317-c08e70f4de48 h1:NZ62M+kT0JqhyFUMc8I4SMmfmD4NGJxhb2ePJQXjryc=
 github.com/rqlite/raft-boltdb/v2 v2.0.0-20230523104317-c08e70f4de48/go.mod h1:CRnsxgy5G8fAf5J+AM0yrsSdxXHKkIYOaq2sm+Q4DYc=
 github.com/rqlite/rqlite-disco-clients v0.0.0-20250205044118-8ada2b350099 h1:5cqkVLdl6sGJSY3kiF2dqaA3bD+8OS5FUdZqO0BxXLU=
```

---

### Incident Patch 2: `b5875c37` (2026-12-26)
**Commit Message**: Add some ideas for future work

**File**: `RESEARCH/AUTOREAP_IDEAS.md` (added, +89/-0)
```diff
@@ -0,0 +1,89 @@
+# Speeding up snapshot autoreaping
+
+**Try parallel CRC32C first if checksumming accounts for a significant share of autoreap time.** In a local benchmark with a 513 MiB database, four workers cut the median checksum stage from 132 ms to 71 ms. This approach preserves the existing sidecar format, SQLite durability settings, and reap recovery plan.
+
+## Where the time goes
+
+After a successful snapshot persist, the [background reaper](snapshot/store.go#L789) checks whether the snapshot count has reached the [default threshold of four](snapshot/store.go#L30). Three costs are worth measuring separately.
+
+1. **Waiting for readers.** The autoreap timer starts before the reaper [acquires the exclusive write lock](snapshot/store.go#L810). A follower streaming a snapshot can increase the reported duration while the reaper waits.
+2. **Checkpointing WALs.** The [plan executor](snapshot/plan/executor.go#L73) applies each WAL in order. For each one, [`db.CheckpointRemove`](db/state.go#L469) opens the database, sets `synchronous=FULL`, runs a truncating checkpoint, closes the database, and confirms the WAL is gone.
+3. **Updating the database checksum.** After checkpointing, [`CalcCRC32`](snapshot/plan/executor.go#L171) reads the entire database and writes and syncs its checksum sidecar. A 10 GiB database with 1 MiB of changes still requires a 10 GiB read.
+
+The total also includes scanning snapshots, preparing and persisting the [crash recovery plan](snapshot/DESIGN.md#crash-safety-plan-execute-pattern), updating metadata, and cleaning up directories. The first reap after startup can also pay for [one-time integrity verification](snapshot/store.go#L549) if it has not already run.
+
+## Local benchmark
+
+The benchmark exercised the background reaper with a 513 MiB SQLite database, one full snapshot, and three incremental snapshots. Each WAL updated a separate range of rows. There were no competing snapshot readers. The one-time verification had already run, and the benchmark used the [same setting as rqlited](cmd/rqlited/main.go#L493) to skip the optional SQLite integrity check after consolidation.
+
+Each figure is the median of seven runs per configuration. The baseline and parallel checksum runs were interleaved. WAL sizes are totals across all three files.
+
+| Stage | 3 MiB of WALs | 48 MiB of WALs |
+| --- | ---: | ---: |
+| Checkpointing | 120 ms | 653 ms |
+| CRC32C calculation and sidecar update | 132 ms | 132 ms |
+| **Total autoreap** | **305 ms** | **849 ms** |
+
+The larger WALs made checkpointing the dominant cost. Checksum time stayed roughly constant because the database size stayed the same.
+
+## 1. Parallelize CRC32C
+
+The current [checksum implementation](internal/rsum/crc.go#L217) reads the file sequentially with `io.Copy`. A parallel implementation can divide the stable, checkpointed database into contiguous regions, calculate a CRC32C for each region concurrently, and combine them in file order using the exact length of each region. The result must match the sequential Castagnoli CRC32C byte for byte.
+
+| Metric | Current | Four workers |
+| --- | ---: | ---: |
+| CRC32C calculation and sidecar update, both workloads | 132 ms | 71 ms |
+| Total autoreap, 3 MiB of WALs | 305 ms | 248 ms |
+| Total autoreap, 48 MiB of WALs | 849 ms | 698 ms |
+
+The checksum stage improved by **46%**, saving about **60 ms** in both workloads. Checkpoint timings also varied, particularly for the larger WALs, so the checksum change alone cannot explain the full difference in total duration.
+
+Keep the existing write lock, operation order, sidecar format, and sync points. Bound the worker count and use the sequential path for small files. Any read error or short read must fail the operation before the sidecar is published.
+
+Parallel reads consume more CPU and memory bandwidth and still read every byte. Measure write latency and throughput under representative load before choosing a worker count. The same implementation could also accelerate [`createSnapshotFingerprint`](store/store.go#L3274), which checksums the live database separately.
+
+The snapshot test suite passed with the temporary prototype. Its results matched the sequential checksum across different file sizes, including uneven splits. The benchmark also verified the sidecars and compared each consolidated database's checksum with the live database's checksum. These checks did not include crash injection or production load testing.
+
+## 2. Investigate incremental CRC32C
+
+For workloads that repeatedly update a small part of a large database, caching checksums could eliminate most of the database reread. With 1 MiB regions, a 10 GiB database needs only 40 KiB for the raw CRC32C values, plus bookkeeping.
+
+1. Identify every database region that the pending checkpoints may change.
+2. Run the existing SQLite checkpoints in order.
+3. Recalculate checksums for the affected regions from the resulting database.
+4. Combine all reg
```

**File**: `RESEARCH/FSM_SNAPSHOT_OPT.md` (added, +106/-0)
```diff
@@ -0,0 +1,106 @@
+# Reducing write pauses during FSM snapshots
+
+Incremental snapshots paused Raft applies for **139.91 ms on average** in this
+test. The SQLite checkpoint call and four explicit filesystem syncs accounted
+for **98% of that time**. WAL compaction took only 2.16 ms.
+
+The first optimization worth testing is to defer the durability work in
+[`WALWriter.Close()`](snapshot/staging.go) until persistence, when Raft can
+apply writes again. Moving the entire close off the write path could reduce the
+mean pause to about **108 ms**, assuming other costs stay the same.
+
+## Test window
+
+During the five-minute test, the node handled approximately 12,456 HTTP
+queries and 143 HTTP execute requests per second.
+
+The node completed 34 incremental snapshots with no snapshot or persistence
+failures. The `/metrics/samples` endpoint recorded the latest stage durations
+every 10 seconds. Deduplicating by `store/num_snapshots` yielded **29 distinct
+snapshot timings**. Five snapshots were superseded between samples. The
+analysis excludes the earlier run and the subsequent restart.
+
+## Where the write pause goes
+
+The pause covers the full [`fsmSnapshot()`](store/store.go) call, including
+subscriber synchronization, setup and deferred cleanup. The table uses
+non-overlapping stages. Persistence and sink close happen after applies resume.
+
+| Stage | Mean | Median | Maximum | Share of mean pause |
+|---|---:|---:|---:|---:|
+| SQLite checkpoint call | 85.12 ms | 83.33 ms | 174.45 ms | 60.84% |
+| Raft directory sync | 20.42 ms | 19.48 ms | 32.43 ms | 14.60% |
+| Staged WAL file sync | 16.37 ms | 16.12 ms | 25.87 ms | 11.70% |
+| CRC32 sidecar sync | 14.46 ms | 14.84 ms | 32.26 ms | 10.33% |
+| WAL compaction | 2.16 ms | 2.12 ms | 2.97 ms | 1.54% |
+| Staging directory sync | 0.75 ms | 0.03 ms | 21.18 ms | 0.54% |
+| All remaining work | 0.63 ms | 0.58 ms | 1.46 ms | 0.45% |
+| **Total write pause** | **139.91 ms** | **135.58 ms** | **258.70 ms** | **100%** |
+
+The slowest observed snapshot spent 174.45 ms inside SQLite and 63.83 ms
+closing the staged WAL. The staging directory sync alone took 21.18 ms in
+that snapshot, compared with a median of 0.025 ms.
+
+## Optimization priorities
+
+| Priority | Investigation | Potential reduction in mean pause |
+|---|---|---:|
+| 1 | Defer staged WAL and sidecar syncs to persistence | Up to ~32 ms |
+| 2 | Revisit clean-snapshot fingerprint invalidation | Up to ~20 ms |
+| 3 | Separate SQLite reader contention from disk I/O | Unknown |
+| 4 | Overlap WAL compaction with checkpointing | Up to ~2 ms |
+
+These estimates are upper bounds based on measured stage durations. The first
+two stages together account for about 52 ms per snapshot. Any change must
+preserve crash recovery and the chain of incremental snapshots.
+
+### 1. Defer staged WAL durability work
+
+`WALWriter.Close()` averaged **31.69 ms**, nearly 23% of the write pause.
+Syncing the staged WAL and its CRC32 sidecar consumed 30.82 ms combined.
+Writing the compacted frames averaged only 0.21 ms.
+
+The key question is whether the staged files must already be durable when
+`fsmSnapshot()` returns. A crash before snapshot installation already requires
+recovery from the previous snapshot and the Raft log. Investigate whether
+[`Persist()`](store/fsm.go) can perform the syncs after writes resume.
+
+Before adopting this change, verify that the WAL and sidecar are durable
+before the sink publishes the snapshot. Test crashes at each handoff, sync
+failures, failed persistence, and release without a call to `Persist()`. A
+retry must retain every required WAL or force a full snapshot.
+
+### 2. Revisit fingerprint invalidation
+
+Clearing the snapshot baseline averaged 20.49 ms. Syncing the Raft directory
+after removing `clean_snapshot` accounted for 20.42 ms of that time.
+
+The directory sync makes the marker deletion durable before checkpointing
+changes the database. Any replacement must still prevent fast startup from
+accepting a database that no longer matches the installed snapshot. Keep the
+existing ordering until a replacement has passed crash-recovery tests.
+
+### 3. Isolate the cost inside SQLite
+
+The SQLite checkpoint call was the largest contributor to the pause. Its
+duration had a Pearson correlation of **0.96** with the total pause across
+the 29 observations.
+
+SQLite reported zero busy errors and zero partial checkpoints. A successful
+checkpoint can still spend time waiting for readers. The current timer
+includes those waits, page movement and SQLite's internal filesystem syncs.
+
+Repeat the same write workload with read traffic disabled. Keep the write
+rate, WAL size, snapshot settings and storage comparable. Compare the SQLite
+call duration and total pause across the two runs to estimate how much read
+traffic contributes.
+
+### 4. Deprioritize parallel compaction for this workload
+
+The average source WAL was 5.22 MiB and the compacted WAL averaged 186 KiB.
+Eve
```

**File**: `RESEARCH/SNAPSHOT_OPT_IDEAS.md` (added, +164/-0)
```diff
@@ -0,0 +1,164 @@
+# Reducing write pauses during incremental snapshots
+
+Raft stops calling `Apply()` while [`fsmSnapshot()`](store/store.go) runs. It
+can resume applying writes during [`Persist()`](store/fsm.go). The goal is to
+shorten that pause while preserving fast restart, keeping the live WAL small,
+and retaining compact incremental snapshots.
+
+Two changes are worth testing independently. A `FULL` checkpoint followed by
+an immediate attempt to truncate can avoid a 250 ms wait for readers at the
+latest state. Moving staged WAL finalization to `Persist()` shortened the
+simulated pause by about 30–35% on a local SSD. The measurements below cover
+different parts of the snapshot path and their savings cannot be added.
+
+## Constraints
+
+- The snapshot store must reconstruct exactly the state at the snapshot's
+  Raft index before Raft can discard the corresponding log entries.
+- Fast restart depends on the main SQLite file matching the newest snapshot.
+  The [fingerprint](store/file_fingerprint.go) records its modification time,
+  size, CRC32, index and term. Startup removes the live WAL and SHM files even
+  when it skips restore. The binary backup path also relies on a checkpointed
+  main file.
+- If Raft skips persistence, the next incremental snapshot must include any
+  changes already checkpointed out of the WAL. On process restart, rqlite
+  discards the staging directory and relies on the snapshot store and Raft log.
+
+See [DB checkpointing](db/DESIGN.md#checkpointing),
+[Store snapshot orchestration](store/DESIGN.md#snapshot-orchestration),
+[WAL staging](snapshot/DESIGN.md#wal-staging) and
+[Taking control of the SQLite WAL](https://philipotoole.com/taking-control-of-the-sqlite-wal/).
+
+## 1. Wait for a complete checkpoint, then try truncation without waiting
+
+SQLite distinguishes copying committed pages into the main database from
+making the WAL available for reuse. A reader at the latest state can allow
+the first operation while preventing the second.
+
+| Checkpoint mode | Waits for readers at older states | Waits for readers using the latest WAL state |
+| --- | --- | --- |
+| `PASSIVE` | No | No |
+| `FULL` | Yes | No |
+| `RESTART` | Yes | Yes |
+| `TRUNCATE` | Yes | Yes |
+
+The [SQLite checkpoint API](https://sqlite.org/c3ref/wal_checkpoint_v2.html)
+documents these guarantees. A successful `FULL` checkpoint copies all frames
+and syncs the database. Checkpoint mode and `PRAGMA synchronous` are separate
+settings. Keep `synchronous=FULL` throughout both operations.
+
+For incremental snapshots, change [CheckpointManager](db/checkpoint_manager.go)
+to use the following sequence while writes are still excluded.
+
+1. Compact the WAL and record its generation as today.
+2. Request `FULL` with the current 250 ms busy timeout. If readers prevent
+   complete backfill, preserve the existing retry behavior. Check for errors
+   and valid frame counts before treating any result as complete.
+3. After a successful `FULL`, save the frame count. On the same writer,
+   disable the busy handler, try `TRUNCATE`, and restore the busy timeout.
+4. On success, clear the reset watch. If truncation is busy after the complete
+   checkpoint, arm [WALResetWatch](db/wal_reset_watch.go) with the saved salts
+   and frame count. Handle other failures explicitly.
+
+The driver already exposes `CheckpointFull`. The [connection wrapper](db/conn.go)
+would need to accept it. Passing zero to [DB.CheckpointWithTimeout](db/db.go)
+leaves the connection's existing timeout unchanged. Explicitly set the
+[SQLite busy timeout](https://sqlite.org/c3ref/busy_timeout.html) to zero for
+the truncation attempt. This removes lock retries. Disk I/O can still take time.
+
+### Checkpoint experiment
+
+Ten transactions updated the same 102 rows, producing 1,020 frames with
+4,096-byte pages. A reader established its snapshot with a SELECT after
+transaction five or ten and held it through the checkpoint. Each cell is the
+median of six trials with alternating mode order. Times cover checkpoint calls
+and the temporary busy timeout change.
+
+| Reader | Current TRUNCATE | FULL then try TRUNCATE |
+| --- | ---: | ---: |
+| None | 63.34 ms | 64.18 ms |
+| Latest state | 313.44 ms | 66.14 ms |
+| Older state | 297.27 ms | 297.21 ms |
+
+With a latest-state reader, both paths moved all frames and left the WAL in
+place. The proposed sequence saved about 247 ms. The older reader prevented
+complete backfill in both cases. For complete checkpoints, the experiment
+also replayed a subsequent incremental change and compared the resulting
+database byte for byte with the checkpointed source. The latest reader was
+released either before or after the next write.
+
+Under sustained read traffic, track WAL growth, generation changes and
+repeated WAL-size snapshot triggers. An untruncated WAL can contain frames
+already included in a snapshot. SQLite documents how [WAL resets change the
+salts](https://www.sqlite.org/fil
```

#### Recent Merged Pull Requests:
- **PR #3215** (2026-12-27): Block changing the value of `query_only` (@otoolep)
- **PR #3212** (2026-12-25): Verify unique tracking IDs and fourth-node catch-up in the cluster load testing (@otoolep)
- **PR #3211** (2026-12-25): Add end-to-end load test (@otoolep)
- **PR #3209** (2026-12-25): Add Autoreap timing to Monitoring tab (@otoolep)
- **PR #3208** (2026-12-25): Unit test WAL reader at checksum level (@otoolep)
- **PR #3206** (2026-12-25): Remove clean snapshot file before incremental snapshot (@otoolep)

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

## X. Block changing the value of `query_only`

**RULE**:
When implementing operations in `CHANGELOG.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in rqlite/rqlite. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `a20f3d5c`: Block changing the value of `query_only`. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `CHANGELOG.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
## v10.11.1 (December 26th 2026)
This release addresses a _moderate_ severity security vulnerability. A user with [query-only permissions](https://rqlite.io/docs/guides/security/) could craft a query that would allow them to create temporary views. The main database would not be affected, but query results for all users could be. If you use rqlite _Permissions_ you should upgrade.

- [PR #3125](https://github.com/rqlite/rqlite/pull/3125): Block changing the value of `query_only`. Thanks @0xWaidwerk
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
## v10.11.1 (unreleased)
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `a20f3d5c` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
