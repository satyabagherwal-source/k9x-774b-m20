# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: kgateway-dev-kgateway-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "kgateway-dev-kgateway-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-22T18:37:16.942Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-kgateway-dev-kgateway-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [kgateway-dev-kgateway-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-22T18:37:16.942Z`  
> **Learning ID**: `LEARN-EVO-kgateway-dev-kgateway-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), H (Technical Construction Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence), B (Product Intelligence), L (Deployment & Operations Intelligence), F (Design Intelligence)
- **Confidence Rating**: 52%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from kgateway-dev-kgateway-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/kgateway-dev-kgateway-learnings.md`  
> **Source**: github ([https://github.com/kgateway-dev/kgateway](https://github.com/kgateway-dev/kgateway))  
> **Source Version**: `fcc01cd4`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-22T18:37:04.749Z  
> **Learning ID**: `learn-github-kgateway-dev-kgateway`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): kgateway-dev/kgateway

> **Canonical Artifact**: `07_PROJECT_LEARNING/kgateway-dev-kgateway-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/kgateway-dev/kgateway](https://github.com/kgateway-dev/kgateway))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-22T18:37:04.743Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `kgateway-dev/kgateway`
- **Description**: The Cloud-Native API Gateway and AI Gateway
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md
- **Stars / Engagement**: 5784 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: go.mod, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `hack/utils/applier/cmd/apply.go`
```
package cmd

import (
	"fmt"

	"github.com/spf13/cobra"
	"k8s.io/cli-runtime/pkg/genericclioptions"
	"k8s.io/client-go/dynamic"
	"k8s.io/client-go/tools/clientcmd"
	cmdutil "k8s.io/kubectl/pkg/cmd/util"

	"github.com/kgateway-dev/kgateway/v2/hack/utils/applier/pkg/applier"
)

var (
	fileNameFlags *genericclioptions.FileNameFlags

	dryRun        bool
	startIndex    int
	endIndex      int
	numIterations int
	force         bool

	deleteResources bool

	async   bool
	workers int

	qps   float32
	burst int
)

// applyCmd represents the apply command
var applyCmd = &cobra.Command{
	Use: "apply",
	RunE: func(cmd *cobra.Command, args []string) error {
		fmt.Println("apply called")

		if burst < int(qps) {
			burst = int(qps)
		}

		configFlags.WithDiscoveryBurst(burst).WithDiscoveryQPS(qps)

		userSpecifiedContext, err := cmd.Flags().GetString("context")
		if err != nil {
			return err
		}

		restConfig, err := clientcmd.NewNonInteractiveDeferredLoadingClientConfig(
			&clientcmd.ClientConfigLoadingRules{ExplicitPath: configFlags.ToRawKubeConfigLoader().ConfigAccess().GetDefaultFilename()},
			&clientcmd.ConfigOverrides{
				CurrentContext: userSpecifiedContext,
			}).ClientConfig()
		if err != nil {
			return err
		}

		restConfig.QPS = qps
		restConfig.Burst = burst

		factory := cmdutil.NewFactory(matchVersionKubeConfigFlags)
		validationDirective, err := cmdutil.GetValidationDirective(cmd)
		if err != nil {
			return err
		}

		dynamicClient, err := dynamic.NewForConfig(restConfig)
		if err != nil {
			return err
		}
		validator, err := factory.Validator(validationDirective)
		if err != nil {
			return err
		}
		filenameOptions := fileNameFlags.ToOptions()

		if numIterations > 0 {
			endIndex = startIndex + numIterations
		}

		a := applier.Applier{
			Start:  startIndex,
			End:    endIndex,
			DryRun: dryRun,
			Force:  force,
			Delete: deleteResources,

			Async:   async,
			Workers: workers,
		}

		return a.Apply(dynamicClient, factory, filenameOptions, validator)
	},
}

func init() {
	rootCmd.AddCommand(applyCmd)

	filenames := []string{}
	recursive := false
	kustomize := ""
	fileNameFlags = &genericclioptions.FileNameFlags{Usage: "", Filenames: &filenames, Kustomize: &kustomize, Recursive: &recursive}

	fileNameFlags.AddFlags(applyCmd.PersistentFlags())
	cmdutil.AddValidateFlags(applyCmd)

	applyCmd.Flags().IntVar(&startIndex, "start", 0, "Start index for the loop")
	applyCmd.Flags().IntVar(&numIterations, "iterations", 0, "If set, end index will be set to start+this")
	applyCmd.Flags().IntVar(&endIndex, "end", 3000, "End index for the loop. (If start is 0, this is the number times to apply the manifest)")
	applyCmd.Flags().BoolVarP(&dryRun, "dry-run", "d", false, "Dry run - print yamls to stdout")
	applyCmd.Flags().BoolVar(&force, "force", false, "Force apply - delete and recreate objects")
	applyCmd.Flags().Float32Var(&qps, "qps", 50, "QPS")
	applyCmd.Flags().IntVar(&burst, "burst", 75, "Burst")

	applyCmd.Flags().BoolVar(&async, "async", false, "Run in async mode. Use this if not hitting your QPS.")
	applyCmd.Flags().IntVar(&workers, "workers", 10, "Number of workers to use when using async mode. each worker submits requests in parallel.")

	applyCmd.Flags().BoolVar(&deleteResources, "delete", false, "Delete resources instead of applying them (useful for cleanup)")
}

```

### Core Architecture Module: `hack/utils/applier/cmd/root.go`
```
package cmd

import (
	"os"

	"github.com/spf13/cobra"
	"k8s.io/cli-runtime/pkg/genericclioptions"
	cmdutil "k8s.io/kubectl/pkg/cmd/util"
)

var (
	configFlags                 = genericclioptions.NewConfigFlags(true)
	matchVersionKubeConfigFlags = cmdutil.NewMatchVersionFlags(configFlags)
)

// rootCmd represents the base command when called without any subcommands
var rootCmd = &cobra.Command{
	Use: "applier",
}

// Execute adds all child commands to the root command and sets flags appropriately.
// This is called by main.main(). It only needs to happen once to the rootCmd.
func Execute() {
	err := rootCmd.Execute()
	if err != nil {
		os.Exit(1)
	}
}

func init() {
	configFlags.AddFlags(rootCmd.PersistentFlags())
	matchVersionKubeConfigFlags.AddFlags(rootCmd.PersistentFlags())
}

```

### Core Architecture Module: `hack/utils/applier/main.go`
```
package main

import (
	_ "k8s.io/client-go/plugin/pkg/client/auth"

	"github.com/kgateway-dev/kgateway/v2/hack/utils/applier/cmd"
)

func main() {
	cmd.Execute()
}

```

### Core Architecture Module: `hack/utils/applier/pkg/applier/apply.go`
```
package applier

import (
	"bytes"
	"context"
	"fmt"
	"os"
	"sync"
	"text/template"
	"time"

	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
	"k8s.io/apimachinery/pkg/apis/meta/v1/unstructured"
	"k8s.io/apimachinery/pkg/runtime/serializer/json"
	utilerrors "k8s.io/apimachinery/pkg/util/errors"
	"k8s.io/cli-runtime/pkg/resource"
	"k8s.io/client-go/dynamic"
	"k8s.io/client-go/kubernetes/scheme"
	cmdutil "k8s.io/kubectl/pkg/cmd/util"
	"k8s.io/kubectl/pkg/validation"
)

type Applier struct {
	DryRun bool
	Start  int
	End    int

	Force  bool
	Delete bool

	Async   bool
	Workers int

	getLock sync.Mutex
}

func (a *Applier) Apply(dynamicClient dynamic.Interface, factory cmdutil.Factory, fo resource.FilenameOptions, validator validation.Schema) error {
	ctx := context.Background()
	templateObjects, err := a.getobjects(factory, fo, validator)
	if err != nil {
		return err
	}

	if a.DryRun {
		for i := a.Start; i < a.End; i++ {
			for _, obj := range templateObjects {
				u := obj.Get(i)
				s := json.NewYAMLSerializer(json.DefaultMetaFactory, scheme.Scheme, scheme.Scheme)
				s.Encode(u, os.Stdout)
				fmt.Fprintln(os.Stdout, "---")
			}
		}
	} else {
		errs := []error{}
		iterations := (a.End - a.Start)
		expectedNumObjs := iterations * len(templateObjects)
		fmt.Println("We have", iterations, "iterations and", len(templateObjects), "objects to apply in each iteration. For a total of", expectedNumObjs, "objects to apply.")
		fmt.Println("objects start: ", time.Now().Format(time.RFC3339))
		defer func() { fmt.Println("objects done: ", time.Now().Format(time.RFC3339)) }()

		progress := newProgressTracker(expectedNumObjs)

		if !a.Async {
			firstError := false
			for i := a.Start; i < a.End; i++ {
				for _, obj := range templateObjects {
					err = a.applyOne(ctx, i, obj, dynamicClient)
					if err != nil {
						if !firstError {
							fmt.Printf("First error encountered at index: %d %v\n", i, err)
							firstError = true
						}
						errs = append(errs, err)
					}
					progress.Increment()
				}
			}
		} else {
			var firstError error
			errIndex := 0
			for result := range a.runner(ctx, templateObjects, dynamicClient) {
				if result.err != nil {
					if firstError == nil || errIndex > result.index {
						firstError = result.err
						errIndex = result.index
						fmt.Printf("Potential first error encountered at index: %d %v\n", errIndex, firstError)
					}
					errs = append(errs, result.err)
				}
				progress.Increment()
			}
			if firstError != nil {
				fmt.Printf("First error encountered at index: %d %v\n", errIndex, firstError)
			}
		}
		if len(errs) == 1 {
			return errs[0]
		}
		if len(errs) > 1 {
			return utilerrors.NewAggregate(errs)
		}
	}

	return nil
}

func (a *Applier) getobjects(factory cmdutil.Factory, fo resource.FilenameOptions, validator validation.Schema) ([]*TemplateInfo, error) {
	builder := factory.NewBuilder()

	if a.Workers == 0 {
		a.Workers = 10
	}

	namespace, enforceNamespace, err := factory.ToRawKubeConfigLoader().Namespace()
	if err != nil {
		return nil, err
	}
	// read the yaml or yaml array from the template file
	r := builder.
		Unstructured().
		Schema(validator).
		ContinueOnError().
		NamespaceParam(namespace).DefaultNamespace().
		FilenameParam(enforceNamespace, &fo).
		Flatten().
		Do()
	objects, err := r.Infos()
	if err != nil {
		return nil, err
	}

	var templateObjects []*TemplateInfo
	for _, info := range objects {
		templateObjects = append(templateObjects, NewTemplateInfo(info))
	}
	return templateObjects, nil
}

func (a *Applier) applyOne(ctx context.Context, i int, obj *TemplateInfo, dynamicClient dynamic.Interface) error {
	a.getLock.Lock()
	objToCreate := obj.Get(i).DeepCopy()
	a.getLock.Unlock()
	var err error
	if a.Delete {
		err = dynamicClient.Resource(obj.Mapping.Resource).Namespace(objToCreate.GetNamespace()).Delete(ctx, objToCreate.GetName(), metav1.DeleteOptions{})
	} else {
		_, err = dynamicClient.Resource(obj.Mapping.Resource).Namespace(objToCreate.GetNamespace()).Apply(ctx, objToCreate.GetName(), objToCreate, metav1.ApplyOptions{FieldManager: "kgateway-dev/applier", Force: a.Force})
	}
	return err
}

type result struct {
	err   error
	index int
}

func (a *Applier) runner(ctx context.Context, templateObjects []*TemplateInfo, dynamicClient dynamic.Interface) <-chan result {
	resultc := make(chan result, 100)
	var wg sync.WaitGroup

	type queueItem struct {
		index int
	}
	queue := make(chan queueItem, 100)
	go func() {
		// put all objects in the queue
		defer close(queue)
		for i := a.Start; i < a.End; i++ {
			queue <- queueItem{
				index: i,
			}
		}
	}()

	// spawn workers to process the queue
	for i := 0; i < a.Workers; i++ {
		wg.Go(func() {
			for item := range queue {
				// create objects in order in case there are dependencies
				for _, obj := range templateObjects {
					err := a.applyOne(ctx, item.index, obj, dynamicClient)
					resultc <- result{index: item.index, err: err}
				}
			}
		})
	}

	go func() {
		wg.Wait()
		// we all workers are done, close the result channel
		close(resultc)
	}()
	return resultc
}

type TemplateContext struct {
	Index int
}

type progressTracker struct {
	count int
	step  int
	total int
}

func newProgressTracker(total int) *progressTracker {
	step := max(total/20, 1)

	return &progressTracker{
		step:  step,
		total: total,
	}
}

func (p *progressTracker) Increment() {
	p.count++
	if p.count == p.total || p.count%p.step == 0 {
		fmt.Printf("Progress: %d/%d\n", p.count, p.total)
	}
}

type TemplateInfo struct {
	*resource.Info
	Modifiers         []func(TemplateContext)
	UnstructuedObject *unstructured.Unstructured
}

func NewTemplateInfo(info *resource.Info) *TemplateInfo {
	ti := &TemplateInfo{
		Info:              info,
		UnstructuedObject: info.Object.(*unstructured.Unstructured).DeepCopy(),
	}

	ti.addModifiers(ti.UnstructuedObject.Object)
	return ti
}

func (ti *TemplateInfo) addModifiers(obj map[string]any) {
	// Object is a JSON compatible map with string, float, int, bool, []interface{}, or
	// map[string]interface{}
	// children.
	for k, v := range obj {
		switch v := v.(type) {
		case string:
			ti.maybeTemplatify(v, func(n string) {
				obj[k] = n
			})
			// test if we need a template

		case map[string]any:
			ti.addModifiers(v)
		case []any:
			for i, elem := range v {
				switch elem := elem.(type) {
				case string:
					ti.maybeTemplatify(elem, func(n string) {
						v[i] = n
					})
				case map[string]any:
					ti.addModifiers(elem)
				}
			}
		}
	}
}

func (ti *TemplateInfo) maybeTemplatify(originalValue string, f func(n string)) {
	// test if we need a template
	t := template.Must(template.New("test").Funcs(funcMap()).Parse(originalValue))
	var b bytes.Buffer
	// test if we need a template
	t.Execute(&b, TemplateContext{})
	if b.String() != originalValue {
		ti.Modifiers = append(ti.Modifiers, func(tc TemplateContext) {
			var b bytes.Buffer
			t.Execute(&b, tc)
			f(b.String())
		})
	}
}

func (ti *TemplateInfo) Get(index int) *unstructured.Unstructured {
	tc := TemplateContext{
		Index: index,
	}
	for _, m := range ti.Modifiers {
		m(tc)
	}
	return ti.UnstructuedObject
}

```

### Core Architecture Module: `hack/utils/applier/pkg/applier/funcs.go`
```
package applier

import (
	"fmt"
	"math"
	"reflect"
	"text/template"
)

func funcMap() template.FuncMap {
	return template.FuncMap{
		"add":      add,
		"subtract": subtract,
	}
}

func convert(a reflect.Value) (int64, error) {
	switch a.Kind() {
	case reflect.Int, reflect.Int8, reflect.Int16, reflect.Int32, reflect.Int64:
		return a.Int(), nil
	case reflect.Uint, reflect.Uint8, reflect.Uint16, reflect.Uint32, reflect.Uint64:
		value := a.Uint()
		if value > math.MaxInt64 {
			return 0, fmt.Errorf("unsupported unsigned value: %d", value)
		}
		return int64(value), nil
	default:
		return 0, fmt.Errorf("unsupported type: %T", a)
	}
}

func add(a, b reflect.Value) (any, error) {
	a64, err := convert(a)
	if err != nil {
		return nil, err
	}
	b64, err := convert(b)
	if err != nil {
		return nil, err
	}
	return a64 + b64, nil
}

func subtract(a, b reflect.Value) (any, error) {
	a64, err := convert(a)
	if err != nil {
		return nil, err
	}
	b64, err := convert(b)
	if err != nil {
		return nil, err
	}
	return a64 - b64, nil
}

```

### Core Architecture Module: `hack/utils/crdbounds/bounds.go`
```
package main

import (
	"cmp"
	"fmt"
	"math"
	"regexp"
	"slices"
	"strconv"
	"strings"
)

// The Go types behind a CRD decode with encoding/json, which fails a whole List
// when one item holds a number that does not fit its Go field. The API server
// enforces a `format: int32` bound only from Kubernetes 1.36, never a
// `format: int64` bound, and never a bound on an int-or-string node, so one
// object with an oversized number stops the informer for its kind from ever
// syncing. Explicit `minimum`/`maximum` bounds make the API server reject such
// values at admission on every Kubernetes version.
//
// The tool edits the manifests as text rather than re-encoding them, so it
// works on Helm-templated CRDs and leaves the rest of the file byte-for-byte
// unchanged.

// maxExactInt64 is the largest int64 that a float64 holds exactly and that
// does not round up past math.MaxInt64.
const maxExactInt64 = math.MaxInt64 - 1023

type intRange struct {
	min, max         float64
	minText, maxText string
}

func newRange(lo, hi int64) intRange {
	return intRange{
		min: float64(lo), max: float64(hi),
		minText: strconv.FormatInt(lo, 10), maxText: strconv.FormatInt(hi, 10),
	}
}

var (
	int32Range = newRange(math.MinInt32, math.MaxInt32)
	// The API server holds bounds as float64. math.MaxInt64 rounds up to 2^63,
	// which some versions (1.33 at least) convert back to int64 as
	// math.MinInt64, rejecting every value; and kube-openapi rejects a bound
	// of exactly -2^63 as not an int64. ±(2^63-1024) round-trips exactly.
	int64Range   = newRange(-maxExactInt64, maxExactInt64)
	formatRanges = map[string]intRange{
		"int32": int32Range,
		"int64": int64Range,
		// Set explicitly with +kubebuilder:validation:Format=uint32, so a uint32
		// keeps its full range instead of the int32 one controller-gen implies.
		"uint32": newRange(0, math.MaxUint32),
	}
)

var (
	// A mapping key line: optional "- " sequence marker, then `key:` and an optional value.
	keyLineRE = regexp.MustCompile(`^( *)(- )?([A-Za-z0-9_$-]+):(?: (.*))?$`)
	// A block scalar indicator (`|`, `|-`, `>`, ...).
	blockScalarRE = regexp.MustCompile(`^[|>][-+]?[0-9]?$`)
)

type line struct {
	text string
	// indent is the column of the key on this line; a leading "- " counts as
	// indentation, so the first key of a sequence item has the same indent as
	// the keys below it.
	indent int
	key    string
	value  string
	// dash is true when the line starts a sequence item.
	dash bool
	// isKey is false for blank lines, block scalar content, scalar sequence
	// items and continuation lines.
	isKey bool
}

func parseLines(src string) []line {
	raw := strings.Split(src, "\n")
	out := make([]line, len(raw))
	blockIndent := -1
	for i, t := range raw {
		out[i].text = t
		trimmed := strings.TrimLeft(t, " ")
		if blockIndent >= 0 {
			if trimmed == "" || len(t)-len(trimmed) > blockIndent {
				continue
			}
			blockIndent = -1
		}
		m := keyLineRE.FindStringSubmatch(t)
		if m == nil {
			continue
		}
		l := &out[i]
		l.isKey = true
		l.dash = m[2] != ""
		l.indent = len(m[1]) + len(m[2])
		l.key = m[3]
		l.value = strings.TrimSpace(m[4])
		if blockScalarRE.MatchString(l.value) {
			blockIndent = l.indent
		}
	}
	return out
}

// node is one mapping in the schema: the keys that share an indentation level.
type node struct {
	indent int
	// keys maps each key of the mapping to its line index.
	keys map[string]int
	// order is the key line indexes in file order.
	order []int
	// end is the index of the first line after the mapping.
	end int
}

// nodeAt returns the mapping that contains the key at line i.
//
// controller-gen writes sequences without extra indentation: the items of a
// sequence under a key at column K start with "- " at column K, so the first
// key of each item sits at column K+2. Because parseLines records that column
// as the key's indent, a sibling's sequence items look like children here.
func nodeAt(lines []line, i int) (node, error) {
	ind := lines[i].indent
	n := node{indent: ind, keys: map[string]int{}}
	start := i
	if !lines[i].dash {
		for j := i - 1; j >= 0; j-- {
			l := lines[j]
			if !l.isKey || l.indent > ind {
				continue
			}
			if l.indent < ind {
				break
			}
			start = j
			if l.dash {
				break
			}
		}
	}
	n.end = len(lines)
	for j := start; j < len(lines); j++ {
		l := lines[j]
		if !l.isKey {
			trimmed := strings.TrimLeft(l.text, " ")
			if trimmed != "" && len(l.text)-len(trimmed) < ind {
				n.end = j
				break
			}
			continue
		}
		if j > start && (l.indent < ind || (l.indent == ind && l.dash)) {
			n.end = j
			break
		}
		if l.indent == ind {
			if _, dup := n.keys[l.key]; dup {
				return n, fmt.Errorf("line %d: duplicate key %q in mapping", j+1, l.key)
			}
			n.keys[l.key] = j
			n.order = append(n.order, j)
		}
	}
	return n, nil
}

// required returns the range a mapping must be bounded to, if any.
func required(lines []line, n node) (intRange, bool) {
	// An enum already limits the value to a fixed set, so bounds would only repeat it.
	if _, ok := n.keys["enum"]; ok {
		return intRange{}, false
	}
	if i, ok := n.keys["x-kubernetes-int-or-string"]; ok && lines[i].value == "true" {
		// resource.Quantity is also int-or-string, but it carries a pattern and
		// decodes numbers of any size, so it needs no bound. intstr.IntOrString
		// holds its number in an int32.
		if _, hasPattern := n.keys["pattern"]; hasPattern {
			return intRange{}, false
		}
		return int32Range, true
	}
	t, ok := n.keys["type"]
	if !ok || lines[t].value != "integer" {
		return intRange{}, false
	}
	f, ok := n.keys["format"]
	if !ok {
		return intRange{}, false
	}
	r, ok := formatRanges[lines[f].value]
	return r, ok
}

// isTrigger reports whether a line identifies its mapping as a possible
// integer schema.
func isTrigger(l line) bool {
	return l.isKey && ((l.key == "type" && l.value == "integer") ||
		(l.key == "x-kubernetes-int-or-string" && l.value == "true"))
}

// integerNodes calls fn once for every mapping that is an integer schema with
// a known range.
func integerNodes(lines []line, fn func(n node, r intRange) error) error {
	seen := map[int]bool{}
	for i, l := range lines {
		if !isTrigger(l) {
			continue
		}
		n, err := nodeAt(lines, i)
		if err != nil {
			return err
		}
		if seen[n.order[0]] {
			continue
		}
		seen[n.order[0]] = true
		if r, ok := required(lines, n); ok {
			if err := fn(n, r); err != nil {
				return err
			}
		}
	}
	return nil
}

// Process adds any missing `minimum`/`maximum` to every int32, int64 and
// int-or-string schema in a CRD manifest that has no enum. Existing bounds are kept; Check
// reports any that fall outside the Go type.
func Process(src string) (string, error) {
	lines := parseLines(src)
	inserts := map[int][]string{}
	err := integerNodes(lines, func(n node, r intRange) error {
		for _, add := range []struct{ key, val string }{{"maximum", r.maxText}, {"minimum", r.minText}} {
			if _, ok := n.keys[add.key]; ok {
				continue
			}
			// controller-gen sorts keys, so keep them sorted.
			at := n.end
			for _, j := range n.order {
				if lines[j].key > add.key {
					at = j
					break
				}
			}
			if at != n.end && lines[at].dash {
				return fmt.Errorf("line %d: cannot insert %s before the first key of a sequence item", at+1, add.key)
			}
			if at == n.end {
				for at > n.order[0] && strings.TrimSpace(lines[at-1].text) == "" {
					at--
				}
			}
			inserts[at] = append(inserts[at], strings.Repeat(" ", n.indent)+add.key+": "+add.val)
		}
		return nil
	})
	if err != nil {
		return "", err
	}
	if len(inserts) == 0 {
		return src, nil
	}
	var b strings.Builder
	for i, l := range lines {
		for _, s := range inserts[i] {
			b.WriteString(s)
			b.WriteString("\n")
		}
		b.WriteString(l.text)
		if i < len(lines)-1 {
			b.WriteString("\n")
		}
	}
	for _, s := range inserts[len(lines)] {
		b.WriteString("\n")
		b.WriteString(s)
	}
	return b.String(), nil
}

// Violation is an integer schema whose bounds do not keep values decodable.
type Violation struct {
	Line   int
	Reason string
}

func (v Violation) String() string { return fmt.Sprintf("line %d: %s", v.Line, v.Reason) }

// Check reports every int32, int64 and int-or-string schema without an enum that lacks a
// bound, or whose bound lies outside the range of its Go type.
func Check(src string) ([]Violation, error) {
	lines := parseLines(src)
	var out []Violation
	err := integerNodes(lines, func(n node, r intRange) error {
		for _, k := range []string{"minimum", "maximum"} {
			j, ok := n.keys[k]
			if !ok {
				out = append(out, Violation{Line: n.order[0] + 1, Reason: "missing " + k})
				continue
			}
			v, err := strconv.ParseFloat(lines[j].value, 64)
			if err != nil {
				out = append(out, Violation{Line: j + 1, Reason: fmt.Sprintf("unparsable %s %q", k, lines[j].value)})
				continue
			}
			if v < r.min || v > r.max {
				out = append(out, Violation{Line: j + 1, Reason: fmt.Sprintf("%s %s is outside [%s, %s]", k, lines[j].value, r.minText, r.maxText)})
			}
		}
		return nil
	})
	slices.SortStableFunc(out, func(a, b Violation) int { return cmp.Compare(a.Line, b.Line) })
	return out, err
}

```

### Core Architecture Module: `hack/utils/crdbounds/main.go`
```
// Command crdbounds adds explicit minimum/maximum bounds to every int32, int64
// and int-or-string schema in CRD manifests, so the API server rejects numbers
// that the controller's Go types cannot decode. See bounds.go for why.
//
// Usage:
//
//	crdbounds [-check] FILE...
//
// Without -check, files are rewritten in place. With -check, nothing is
// written and the command fails if any schema is unbounded.
package main

import (
	"flag"
	"fmt"
	"os"
)

func main() {
	check := flag.Bool("check", false, "report unbounded integer schemas instead of fixing them")
	flag.Parse()
	failed := false
	for _, path := range flag.Args() {
		if err := run(path, *check); err != nil {
			fmt.Fprintf(os.Stderr, "%s: %v\n", path, err)
			failed = true
		}
	}
	if failed {
		os.Exit(1)
	}
}

func run(path string, check bool) error {
	b, err := os.ReadFile(path)
	if err != nil {
		return err
	}
	if check {
		v, err := Check(string(b))
		if err != nil {
			return err
		}
		if len(v) > 0 {
			return fmt.Errorf("%d unbounded integer schemas, first: %s", len(v), v[0])
		}
		return nil
	}
	out, err := Process(string(b))
	if err != nil {
		return err
	}
	if out == string(b) {
		return nil
	}
	info, err := os.Stat(path)
	if err != nil {
		return err
	}
	// The paths are CRD manifests named by the generate scripts.
	return os.WriteFile(path, []byte(out), info.Mode()) //nolint:gosec // G703: trusted build-time input
}

```

### Core Architecture Module: `hack/utils/jwt/jwt-generator.go`
```
package main

import (
	"crypto/rand"
	"crypto/rsa"
	"crypto/x509"
	"crypto/x509/pkix"
	"encoding/json"
	"fmt"
	"math/big"
	random "math/rand"
	"os"
	"strconv"
	"time"

	jose "github.com/go-jose/go-jose/v4"
	"github.com/golang-jwt/jwt/v5"
)

// use this to generate jwks and a jwt signed by the key in it

func main() {
	kid := strconv.Itoa(random.Int()) //nolint:gosec
	jwks, key, err := generateJWKS(kid)
	if err != nil {
		fmt.Printf("error generating jwks: %s", err.Error())
		os.Exit(1)
	}

	serializedJwks, err := json.Marshal(jwks)
	if err != nil {
		fmt.Printf("error serializing jwks: %s", err.Error())
		os.Exit(1)
	}

	jwt, err := generateJwt("ignore@kgateway.dev", kid, key)
	if err != nil {
		fmt.Printf("error generating jwt: %s", err.Error())
		os.Exit(1)
	}

	jwt1, err := generateJwt("boom@kgateway.dev", kid, key)
	if err != nil {
		fmt.Printf("error generating jwt: %s", err.Error())
		os.Exit(1)
	}

	fmt.Printf("jwks: %s\n", string(serializedJwks))
	fmt.Printf("jwt, sub: 'ignore@kgateway.dev': %s\n", jwt)
	fmt.Printf("jwt, sub: 'boom@kgateway.dev': %s\n", jwt1)
}

func generateJWKS(kid string) (*jose.JSONWebKeySet, *rsa.PrivateKey, error) {
	rsaKey, err := rsa.GenerateKey(rand.Reader, 2048)
	if err != nil {
		return nil, nil, err
	}
	serialNumber, err := rand.Int(rand.Reader, big.NewInt(100))
	if err != nil {
		return nil, nil, err
	}

	template := x509.Certificate{
		SerialNumber: serialNumber,
		Subject: pkix.Name{
			Organization: []string{"kgateway.dev"},
		},
		NotBefore:             time.Now(),
		NotAfter:              time.Now().Add(2 * time.Hour),
		KeyUsage:              x509.KeyUsageKeyEncipherment | x509.KeyUsageDigitalSignature,
		ExtKeyUsage:           []x509.ExtKeyUsage{x509.ExtKeyUsageServerAuth},
		BasicConstraintsValid: true,
	}

	derBytes, err := x509.CreateCertificate(rand.Reader, &template, &template, &rsaKey.PublicKey, rsaKey)
	if err != nil {
		return nil, nil, err
	}
	certificate, err := x509.ParseCertificate(derBytes)
	if err != nil {
		return nil, nil, err
	}

	return &jose.JSONWebKeySet{
		Keys: []jose.JSONWebKey{
			{
				Certificates: []*x509.Certificate{certificate},
				Key:          &rsaKey.PublicKey,
				KeyID:        kid,
				Use:          "sig",
			},
		},
	}, rsaKey, nil
}

func generateJwt(sub, kid string, key *rsa.PrivateKey) (string, error) {
	token := jwt.NewWithClaims(jwt.SigningMethodRS256, jwt.RegisteredClaims{
		Issuer:    "https://kgateway.dev",
		Subject:   sub,
		IssuedAt:  jwt.NewNumericDate(time.Now()),
		NotBefore: jwt.NewNumericDate(time.Now()),
		ExpiresAt: jwt.NewNumericDate(time.Now().Add(85440 * time.Hour)), // 10 years
	})
	token.Header["kid"] = kid
	return token.SignedString(key)
}

```

### Core Architecture Module: `hack/utils/oss_compliance/oss_compliance.go`
```
package main

import (
	"fmt"
	"os"

	"github.com/solo-io/go-list-licenses/pkg/license"
)

func main() {
	// dependencies for this package which are used on mac, and will not be present in linux CI
	macOnlyDependencies := []string{
		"github.com/mitchellh/go-homedir",
		"github.com/containerd/continuity",
	}

	app, err := license.CliAllPackages(macOnlyDependencies)
	if err != nil {
		fmt.Printf("unable to list all kgateway dependencies: %v\n", err)
		os.Exit(1)
	}
	if err := app.Execute(); err != nil {
		fmt.Printf("unable to run oss compliance check: %v\n", err)
		os.Exit(1)
	}
}

```

### Core Architecture Module: `hack/utils/releasenotes/check.go`
```
package main

import (
	"fmt"
	"strings"
)

// checkPRBody returns every problem with a PR description that would stop the
// release notes from using it: a missing or empty Description section, a
// missing or unsupported /kind, a missing or empty release-note block, or a
// real note on a PR whose kinds never go in release notes.
func checkPRBody(raw string) []string {
	body := parsePRBody(raw)
	supported := strings.Join(supportedKinds(), " ")
	var problems []string

	if text, hasHeading := body.description(); !hasHeading {
		problems = append(problems, `No "# Description" section found. Add one, as in the PR template, explaining the change.`)
	} else if text == "" {
		problems = append(problems, `The "# Description" section is empty. Explain what the change does and why.`)
	}

	kinds := body.kinds()
	if len(kinds) == 0 {
		problems = append(problems, fmt.Sprintf(`No /kind line found. Add one on its own line, outside the HTML comments, such as "/kind fix". Supported kinds: %s.`, supported))
	}
	for _, kind := range kinds {
		if !strings.Contains(" "+supported+" ", " "+kind+" ") {
			problems = append(problems, fmt.Sprintf(`Unsupported "/kind %s". Supported kinds: %s.`, kind, supported))
		}
	}

	note, hasBlock := body.releaseNote()
	switch {
	case !hasBlock:
		problems = append(problems, "No release-note block found. Add a fenced block that starts with ```release-note, holding one user-facing sentence, or NONE if the change needs no release note.")
	case note == "":
		problems = append(problems, "The release-note block is empty. Write one user-facing sentence, or NONE if the change needs no release note.")
	case !isNone(note) && len(kinds) > 0 && pickSection(kinds) == "" && hasNoNoteKind(kinds):
		problems = append(problems, fmt.Sprintf("The release note would be dropped: /kind %s PRs do not go in release notes. Use NONE, or add the kind the note belongs under.", strings.Join(noNoteKinds, " ")))
	}
	return problems
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #15332** (2026-12-22): **test: pull Istio e2e test images from Docker Hub (#15289)**
  *Symptoms*: <!-- Thanks for opening a PR! Please delete any sections that don’t apply. -->  # Description  <!-- A concise explanation of the change. You may include: - **Motivation:** why this change is needed - **What changed:** key implementation details - **Related issues:** e.g., `Fixes #123` -->  Backport [#15289](https://github.com/kgateway-dev/kgateway/pull/15289)  # Change Type  <!-- Select one or more of the following by including the corresponding slash-command.  If you pick more than one, the release note is filed under whichever appears first here (manual reordering does not have any effect): ``` /kind breaking_change /kind feature /kind fix /kind deprecation /kind documentation /kind cleanup /kind install /kind bump (the following kinds are not included in release notes) /kind design /kind flake /kind test ``` -->  /kind cleanup  # Changelog  <!-- Provide the exact line to appear in the release notes for this PR.  A PR gets one release note, filed under the highest-precedence /kind above. If this change needs no release note, write "NONE" in the block below. -->  ```release-note None ```  # Additional Notes  <!-- Any extra context or edge cases for reviewers. --> 

- **Issue #15331** (2026-12-22): **[2.5] backendconfigpolicy: add per-host and per-request SNI to tls (#15285)**
  *Symptoms*: # Description  Backport of #15285 to v2.5.x.  **Motivation:** A `priorityGroups` Backend merges the hosts of the Static Backends it references into one cluster, so it gets one TLS config from the BackendConfigPolicy that targets it. `tls.sni` is a single value, so when the hosts of different groups (or of one group) need different SNI values, one value is wrong for some of them: their handshakes and health checks fail the certificate check, they are marked unhealthy, and failover has nowhere to go.  **What changed:** three fields on BackendConfigPolicy `tls`, translated as directly as possible to the Envoy fields:  - `autoHostSni` → `UpstreamTlsContext.auto_host_sni`: each host is sent its own hostname as the SNI. Static Backend hosts already carry their hostname on the endpoint, so each host of a priority-groups cluster, and each health check of that host, is sent its own name (Envoy passes the host to health-check connections too). Hosts without a hostname, such as Service endpoints, fall back to `sni`. - `autoSni: {header}` → the cluster's `upstream_http_protocol_options.auto_sni` / `override_auto_sni_header`: the SNI comes from the request's host, or the named header. HTTP only; it is applied with the policy's TLS, so not when a BackendTLSPolicy wins for TLS. - `autoSniSanValidation` → `UpstreamTlsContext.auto_sni_san_validation`: checks the certificate against the SNI actually sent. Only `true` is accepted; CEL rejects it with `verifySubjectAltNames` or `insecureSkipVeri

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

### Incident Patch 1: `f6b88a0f` (2026-12-21)
**Commit Message**: feat(oauth2): expose remote JWKS cache, async fetch, retry and timeout on OAuth2 JWT config (#15017)

Signed-off-by: Mo Khan <[REDACTED_EMAIL]>

**File**: `api/tests/testdata/gatewayextension.yaml` (modified, +142/-0)
```diff
@@ -226,3 +226,145 @@ spec:
         name: ext-proc
         port: 80
     messageTimeout: 2h
+---
+# GatewayExtension: oauth2 jwt accepts remote JWKS fetch options
+apiVersion: gateway.kgateway.dev/v1alpha1
+kind: GatewayExtension
+metadata:
+  name: oauth2-jwt-remote-jwks-options-valid
+spec:
+  oauth2:
+    backendRef:
+      name: oauth-provider
+      port: 443
+    tokenEndpoint: https://auth.example.com/token
+    authorizationEndpoint: https://auth.example.com/auth
+    credentials:
+      clientID: client-id
+      clientSecretRef:
+        name: oauth-client-secret
+    jwt:
+      jwksURI: https://auth.example.com/.well-known/jwks.json
+      cacheDuration: 30m
+      timeout: 10s
+      asyncFetch:
+        fastListener: true
+        failedRefetchDuration: 5s
+      retryPolicy:
+        numRetries: 3
+        backOff:
+          baseInterval: 500ms
+          maxInterval: 5s
+      idToken: {}
+---
+# GatewayExtension: oauth2 jwt rejects an invalid cacheDuration
+_err: invalid duration value
+apiVersion: gateway.kgateway.dev/v1alpha1
+kind: GatewayExtension
+metadata:
+  name: oauth2-jwt-cache-duration-invalid
+spec:
+  oauth2:
+    backendRef:
+      name: oauth-provider
+      port: 443
+    tokenEndpoint: https://auth.example.com/token
+    authorizationEndpoint: https://auth.example.com/auth
+    credentials:
+      clientID: client-id
+      clientSecretRef:
+        name: oauth-client-secret
+    jwt:
+      jwksURI: https://auth.example.com/.well-known/jwks.json
+      cacheDuration: 10x
+      idToken: {}
+---
+# GatewayExtension: oauth2 jwt rejects a subsecond cacheDuration, which Envoy truncates to zero
+_err: cacheDuration must be at least 1s.
+apiVersion: gateway.kgateway.dev/v1alpha1
+kind: GatewayExtension
+metadata:
+  name: oauth2-jwt-cache-duration-subsecond
+spec:
+  oauth2:
+    backendRef:
+      name: oauth-provider
+      port: 443
+    tokenEndpoint: https://auth.example.com/token
+    authorizationEndpoint: https://auth.example.com/auth
+    credentials:
+      clientID: client-id
+      clientSecretRef:
+        name: oauth-client-secret
+    jwt:
+      jwksURI: https://auth.example.com/.well-known/jwks.json
+      cacheDuration: 500ms
+      idToken: {}
+---
+# GatewayExtension: oauth2 jwt accepts the minimum cacheDuration
+apiVersion: gateway.kgateway.dev/v1alpha1
+kind: GatewayExtension
+metadata:
+  name: oauth2-jwt-cache-duration-minimum
+spec:
+  oauth2:
+    backendRef:
+      name: oauth-provider
+      port: 443
+    tokenEndpoint: https://auth.example.com/token
+    authorizationEndpoint: https://auth.example.com/auth
+    credentials:
+      clientID: client-id
+      clientSecretRef:
+        name: oauth-client-secret
+    jwt:
+      jwksURI: https://auth.example.com/.well-known/jwks.json
+      cacheDuration: 1s
+      idToken: {}
+---
+# GatewayExtension: oauth2 jwt rejects a zero timeout
+_err: timeout must be at least 1ms.
+apiVersion: gateway.kgateway.dev/v1alpha1
+kind: GatewayExtension
+metadata:
+  name: oauth2-jwt-timeout-zero
+spec:
+  oauth2:
+    backendRef:
+      name: oauth-provider
+      port: 443
+    tokenEndpoint: https://auth.example.com/token
+    authorizationEndpoint: https://auth.example.com/auth
+    credentials:
+      clientID: client-id
+      clientSecretRef:
+        name: oauth-client-secret
+    jwt:
+      jwksURI: https://auth.example.com/.well-known/jwks.json
+      timeout: 0s
+      idToken: {}
+---
+# GatewayExtension: oauth2 jwt rejects a retry maxInterval below baseInterval
+_err: maxInterval must be greater than or equal to baseInterval
+apiVersion: gateway.kgateway.dev/v1alpha1
+kind: GatewayExtension
+metadata:
+  name: oauth2-jwt-retry-backoff-invalid
+spec:
+  oauth2:
+    backendRef:
+      name: oauth-provider
+      port: 443
+    tokenEndpoint: https://auth.example.com/token
+    authorizationEndpoint: https://auth.example.com/auth
+    credentials:
+      clientID: client-id
+      clientSecretRef:
+        name: oauth-client-secret
+    jwt:
+      jwksURI: https://auth.example.com/.well-known/jwks.json
+      retryPolicy:
+        backOff:
+          baseInterval: 5s
+          maxInterval: 1s
+      idToken: {}
```

**File**: `api/v1alpha1/kgateway/oauth2.go` (modified, +33/-0)
```diff
@@ -2,6 +2,7 @@ package kgateway
 
 import (
 	corev1 "k8s.io/api/core/v1"
+	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
 	gwv1 "sigs.k8s.io/gateway-api/apis/v1"
 
 	"github.com/kgateway-dev/kgateway/v2/api/v1alpha1/shared"
@@ -212,6 +213,38 @@ type OAuth2JWTConfig struct {
 	// +optional
 	JWKSBackendRef *gwv1.BackendObjectReference `json:"jwksBackendRef,omitempty"`
 
+	// CacheDuration specifies the duration after which the cached JWKS expires.
+	// It applies to the JWKS shared by the access and ID token.
+	// If unspecified, Envoy's default cache duration of 10 minutes is used.
+	// Envoy truncates the value to whole seconds, so it must be at least 1s.
+	// +optional
+	// +kubebuilder:validation:Type=string
+	// +kubebuilder:validation:MaxLength=32
+	// +kubebuilder:validation:XValidation:rule="matches(self, '^([0-9]{1,5}(h|m|s|ms)){1,4}$')",message="invalid duration value"
+	// +kubebuilder:validation:XValidation:rule="duration(self) >= duration('1s')",message="cacheDuration must be at least 1s."
+	CacheDuration *metav1.Duration `json:"cacheDuration,omitempty"`
+
+	// AsyncFetch configures fetching the JWKS asynchronously and caching it on a timer,
+	// instead of fetching it on demand during request handling.
+	// When unset, each Envoy worker thread fetches and caches its own copy of the JWKS on demand,
+	// and requests wait for that fetch whenever the worker's cached copy has expired.
+	// +optional
+	AsyncFetch *JWKSAsyncFetch `json:"asyncFetch,omitempty"`
+
+	// RetryPolicy configures how the JWKS fetch is retried (with exponential backoff)
+	// when the remote JWKS server is unavailable.
+	// If unset, a failed fetch is not retried.
+	// +optional
+	RetryPolicy *JWKSRetryPolicy `json:"retryPolicy,omitempty"`
+
+	// Timeout for fetching the remote JWKS. If not specified, defaults to 5s.
+	// +optional
+	// +kubebuilder:validation:Type=string
+	// +kubebuilder:validation:MaxLength=32
+	// +kubebuilder:validation:XValidation:rule="matches(self, '^([0-9]{1,5}(h|m|s|ms)){1,4}$')",message="invalid duration value"
+	// +kubebuilder:validation:XValidation:rule="duration(self) >= duration('1ms')",message="timeout must be at least 1ms."
+	Timeout *metav1.Duration `json:"timeout,omitempty"`
+
 	// AccessToken specifies how to process the retrieved access token.
 	// This requires the access token cookie to be enabled. Requests missing the token will be rejected.
 	// The token will be verified against the provided JWKS.
```

**File**: `api/v1alpha1/kgateway/zz_generated.deepcopy.go` (modified, +20/-0)
```diff
@@ -4411,6 +4411,26 @@ func (in *OAuth2JWTConfig) DeepCopyInto(out *OAuth2JWTConfig) {
 		*out = new(apisv1.BackendObjectReference)
 		(*in).DeepCopyInto(*out)
 	}
+	if in.CacheDuration != nil {
+		in, out := &in.CacheDuration, &out.CacheDuration
+		*out = new(v1.Duration)
+		**out = **in
+	}
+	if in.AsyncFetch != nil {
+		in, out := &in.AsyncFetch, &out.AsyncFetch
+		*out = new(JWKSAsyncFetch)
+		(*in).DeepCopyInto(*out)
+	}
+	if in.RetryPolicy != nil {
+		in, out := &in.RetryPolicy, &out.RetryPolicy
+		*out = new(JWKSRetryPolicy)
+		(*in).DeepCopyInto(*out)
+	}
+	if in.Timeout != nil {
+		in, out := &in.Timeout, &out.Timeout
+		*out = new(v1.Duration)
+		**out = **in
+	}
 	if in.AccessToken != nil {
 		in, out := &in.AccessToken, &out.AccessToken
 		*out = new(OAuth2JWTProcessingConfig)
```

**File**: `install/helm/kgateway-crds/templates/gateway.kgateway.dev_gatewayextensions.yaml` (modified, +101/-0)
```diff
@@ -1726,6 +1726,46 @@ spec:
                             minItems: 1
                             type: array
                         type: object
+                      asyncFetch:
+                        description: |-
+                          AsyncFetch configures fetching the JWKS asynchronously and caching it on a timer,
+                          instead of fetching it on demand during request handling.
+                          When unset, each Envoy worker thread fetches and caches its own copy of the JWKS on demand,
+                          and requests wait for that fetch whenever the worker's cached copy has expired.
+                        properties:
+                          failedRefetchDuration:
+                            description: |-
+                              FailedRefetchDuration is how long to wait before retrying the fetch after a failure.
+                              If unspecified, Envoy default of 1 second is used.
+                            maxLength: 32
+                            type: string
+                            x-kubernetes-validations:
+                            - message: invalid duration value
+                              rule: matches(self, '^([0-9]{1,5}(h|m|s|ms)){1,4}$')
+                            - message: failedRefetchDuration must be at least 1ms.
+                              rule: duration(self) >= duration('1ms')
+                          fastListener:
+                            description: |-
+                              FastListener controls when the listener is considered ready relative to the
+                              initial JWKS fetch.
+                              If false or unset, the listener waits for the first JWKS fetch to complete before
+                              it starts serving traffic, so requests are never validated against an empty key set.
+                              If true, the listener starts immediately and the first fetch happens in the background.
+                            type: boolean
+                        type: object
+                      cacheDuration:
+                        description: |-
+                          CacheDuration specifies the duration after which the cached JWKS expires.
+                          It applies to the JWKS shared by the access and ID token.
+                          If unspecified, Envoy's default cache duration of 10 minutes is used.
+                          Envoy truncates the value to whole seconds, so it must be at least 1s.
+                        maxLength: 32
+                        type: string
+                        x-kubernetes-validations:
+                        - message: invalid duration value
+                          rule: matches(self, '^([0-9]{1,5}(h|m|s|ms)){1,4}$')
+                        - message: cacheDuration must be at least 1s.
+                          rule: duration(self) >= duration('1s')
                       idToken:
                         description: |-
                           IDToken specifies how to process the retrieved ID token.
@@ -1853,6 +1893,67 @@ spec:
                           Refer to https://datatracker.ietf.org/doc/html/rfc7517#section-5 for more details.
                         pattern: ^https://([a-zA-Z0-9]([a-zA-Z0-9\-]{0,61}[a-zA-Z0-9])?\.)*[a-zA-Z0-9]([a-zA-Z0-9\-]{0,61}[a-zA-Z0-9])?(:[0-9]{1,5})?(/[a-zA-Z0-9\-._~!$&'()*+,;=:@%]*)*/?(\?[a-zA-Z0-9\-._~!$&'()*+,;=:@%/?]*)?$
                         type: string
+                      retryPolicy:
+                        description: |-
+                          RetryPolicy configures how the JWKS fetch is retried (with exponential backoff)
+                          when the remote JWKS server is unavailable.
+                          If unset, a failed fetch is not retried.
+                        properties:
+                          backOff:
+                            description: |-
+                              BackOff configures the exponential backoff strategy between retries.
+                              If unset, the default base interval is 1000ms and the default maximum interval is
+                              10 times the base interval.
+                            properties:
+                              baseInterval:
+                                description: |-
+                                  BaseInterval is the base interval for the exponential backoff computation.
+                                  It must be greater than zero and less than or equal to MaxInterval.
+                                maxLength: 32
+                                type: string
+                                x-kubernetes-validations:
+                                - message: invalid duration value
+                                  rule: matches(self, '^([0-9]{1,5}(h|m|s|ms)){1,4}$')
+                                - message: baseInterval must be at least 1ms.
+                                  rul
```

**File**: `pkg/kgateway/extensions2/plugins/trafficpolicy/jwt.go` (modified, +39/-24)
```diff
@@ -21,6 +21,7 @@ import (
 	"google.golang.org/protobuf/types/known/wrapperspb"
 	"istio.io/istio/pkg/kube/krt"
 	corev1 "k8s.io/api/core/v1"
+	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
 	"k8s.io/apimachinery/pkg/types"
 	"k8s.io/utils/ptr"
 	gwv1 "sigs.k8s.io/gateway-api/apis/v1"
@@ -324,34 +325,48 @@ func translateJwks(
 			return fmt.Errorf("remote jwks: unresolved backend ref: %w", err)
 		}
 
-		timeout := &durationpb.Duration{Seconds: remoteJWKSTimeoutSecs}
-		if remote.Timeout != nil {
-			timeout = durationpb.New(remote.Timeout.Duration)
-		}
+		out.JwksSourceSpecifier = translateRemoteJwks(
+			remote.URL, backend.ClusterName(),
+			remote.Timeout, remote.CacheDuration, remote.AsyncFetch, remote.RetryPolicy,
+		)
+	}
+	return nil
+}
 
-		jwksOut := &jwtauthnv3.JwtProvider_RemoteJwks{
-			RemoteJwks: &jwtauthnv3.RemoteJwks{
-				HttpUri: &envoycorev3.HttpUri{
-					Timeout: timeout,
-					Uri:     remote.URL,
-					HttpUpstreamType: &envoycorev3.HttpUri_Cluster{
-						Cluster: backend.ClusterName(),
-					},
+// translateRemoteJwks builds the Envoy remote JWKS source shared by JWT providers and OAuth2 JWT parsing.
+// Unset options keep the defaults: a 5s fetch timeout and Envoy's defaults for everything else.
+func translateRemoteJwks(
+	uri, cluster string,
+	timeout, cacheDuration *metav1.Duration,
+	asyncFetch *kgateway.JWKSAsyncFetch,
+	retryPolicy *kgateway.JWKSRetryPolicy,
+) *jwtauthnv3.JwtProvider_RemoteJwks {
+	fetchTimeout := &durationpb.Duration{Seconds: remoteJWKSTimeoutSecs}
+	if timeout != nil {
+		fetchTimeout = durationpb.New(timeout.Duration)
+	}
+
+	out := &jwtauthnv3.JwtProvider_RemoteJwks{
+		RemoteJwks: &jwtauthnv3.RemoteJwks{
+			HttpUri: &envoycorev3.HttpUri{
+				Timeout: fetchTimeout,
+				Uri:     uri,
+				HttpUpstreamType: &envoycorev3.HttpUri_Cluster{
+					Cluster: cluster,
 				},
 			},
-		}
-		if remote.CacheDuration != nil {
-			jwksOut.RemoteJwks.CacheDuration = durationpb.New(remote.CacheDuration.Duration)
-		}
-		if remote.AsyncFetch != nil {
-			jwksOut.RemoteJwks.AsyncFetch = translateJwksAsyncFetch(remote.AsyncFetch)
-		}
-		if remote.RetryPolicy != nil {
-			jwksOut.RemoteJwks.RetryPolicy = translateJwksRetryPolicy(remote.RetryPolicy)
-		}
-		out.JwksSourceSpecifier = jwksOut
+		},
 	}
-	return nil
+	if cacheDuration != nil {
+		out.RemoteJwks.CacheDuration = durationpb.New(cacheDuration.Duration)
+	}
+	if asyncFetch != nil {
+		out.RemoteJwks.AsyncFetch = translateJwksAsyncFetch(asyncFetch)
+	}
+	if retryPolicy != nil {
+		out.RemoteJwks.RetryPolicy = translateJwksRetryPolicy(retryPolicy)
+	}
+	return out
 }
 
 func translateJwksAsyncFetch(in *kgateway.JWKSAsyncFetch) *jwtauthnv3.JwksAsyncFetch {
```

**File**: `pkg/kgateway/extensions2/plugins/trafficpolicy/oauth2.go` (modified, +4/-11)
```diff
@@ -445,17 +445,10 @@ func buildOAuth2JWTConfig(
 	providers := map[string]*envoyjwtauthnv3.JwtProvider{}
 	var requirements []*envoyjwtauthnv3.JwtRequirement
 
-	jwksSource := &envoyjwtauthnv3.JwtProvider_RemoteJwks{
-		RemoteJwks: &envoyjwtauthnv3.RemoteJwks{
-			HttpUri: &envoycorev3.HttpUri{
-				Timeout: &durationpb.Duration{Seconds: remoteJWKSTimeoutSecs},
-				Uri:     jwksURI,
-				HttpUpstreamType: &envoycorev3.HttpUri_Cluster{
-					Cluster: jwksBackend.ClusterName(),
-				},
-			},
-		},
-	}
+	jwksSource := translateRemoteJwks(
+		jwksURI, jwksBackend.ClusterName(),
+		jwt.Timeout, jwt.CacheDuration, jwt.AsyncFetch, jwt.RetryPolicy,
+	)
 	if jwt.AccessToken != nil {
 		claimsToHeaders := translateJWTClaimsToHeaders(jwt.AccessToken.ClaimsToHeaders)
 		providers[oauthJWTAccessTokenProvider] = &envoyjwtauthnv3.JwtProvider{
```

**File**: `pkg/kgateway/extensions2/plugins/trafficpolicy/oauth2_test.go` (modified, +61/-0)
```diff
@@ -3,11 +3,13 @@ package trafficpolicy
 import (
 	"fmt"
 	"testing"
+	"time"
 
 	envoyroutev3 "github.com/envoyproxy/go-control-plane/envoy/config/route/v3"
 	envoyoauth2v3 "github.com/envoyproxy/go-control-plane/envoy/extensions/filters/http/oauth2/v3"
 	"github.com/stretchr/testify/assert"
 	"github.com/stretchr/testify/require"
+	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
 
 	kgwv1a1 "github.com/kgateway-dev/kgateway/v2/api/v1alpha1/kgateway"
 	"github.com/kgateway-dev/kgateway/v2/pkg/pluginsdk/filters"
@@ -68,6 +70,65 @@ func TestBuildOAuth2JWTConfig(t *testing.T) {
 		assert.Equal(t, jwksBackend.ClusterName(), cluster)
 		assert.NotEqual(t, primaryBackend.ClusterName(), cluster)
 	})
+
+	t.Run("leaves remote JWKS fetch options at their defaults when unset", func(t *testing.T) {
+		ext := &ir.GatewayExtension{
+			OAuth2: &kgwv1a1.OAuth2Provider{
+				JWT: &kgwv1a1.OAuth2JWTConfig{
+					AccessToken: &kgwv1a1.OAuth2JWTProcessingConfig{},
+				},
+			},
+		}
+
+		jwtCfg, err := buildOAuth2JWTConfig(ext, "https://example.com/jwks.json", cookieNames, makeBackend("jwks-backend"))
+
+		require.NoError(t, err)
+		remote := jwtCfg.Providers[oauthJWTAccessTokenProvider].GetRemoteJwks()
+		require.NotNil(t, remote)
+		assert.Equal(t, 5*time.Second, remote.GetHttpUri().GetTimeout().AsDuration(), "fetch timeout should default to 5s")
+		assert.Nil(t, remote.GetCacheDuration(), "cache duration should be left to Envoy's default")
+		assert.Nil(t, remote.GetAsyncFetch(), "async fetch should be off by default")
+		assert.Nil(t, remote.GetRetryPolicy(), "retry policy should be off by default")
+	})
+
+	t.Run("applies remote JWKS fetch options to access and ID token providers", func(t *testing.T) {
+		ext := &ir.GatewayExtension{
+			OAuth2: &kgwv1a1.OAuth2Provider{
+				JWT: &kgwv1a1.OAuth2JWTConfig{
+					CacheDuration: &metav1.Duration{Duration: 30 * time.Minute},
+					Timeout:       &metav1.Duration{Duration: 10 * time.Second},
+					AsyncFetch: &kgwv1a1.JWKSAsyncFetch{
+						FastListener:          new(true),
+						FailedRefetchDuration: &metav1.Duration{Duration: 5 * time.Second},
+					},
+					RetryPolicy: &kgwv1a1.JWKSRetryPolicy{
+						NumRetries: new(int32(3)),
+						BackOff: &kgwv1a1.JWKSRetryBackOff{
+							BaseInterval: metav1.Duration{Duration: 500 * time.Millisecond},
+							MaxInterval:  &metav1.Duration{Duration: 5 * time.Second},
+						},
+					},
+					AccessToken: &kgwv1a1.OAuth2JWTProcessingConfig{},
+					IDToken:     &kgwv1a1.OAuth2JWTProcessingConfig{},
+				},
+			},
+		}
+
+		jwtCfg, err := buildOAuth2JWTConfig(ext, "https://example.com/jwks.json", cookieNames, makeBackend("jwks-backend"))
+
+		require.NoError(t, err)
+		for _, name := range []string{oauthJWTAccessTokenProvider, oauthJWTIDTokenProvider} {
+			remote := jwtCfg.Providers[name].GetRemoteJwks()
+			require.NotNil(t, remote, "provider %s should use remote JWKS", name)
+			assert.Equal(t, 10*time.Second, remote.GetHttpUri().GetTimeout().AsDuration(), name)
+			assert.Equal(t, 30*time.Minute, remote.GetCacheDuration().AsDuration(), name)
+			assert.True(t, remote.GetAsyncFetch().GetFastListener(), name)
+			assert.Equal(t, 5*time.Second, remote.GetAsyncFetch().GetFailedRefetchDuration().AsDuration(), name)
+			assert.Equal(t, uint32(3), remote.GetRetryPolicy().GetNumRetries().GetValue(), name)
+			assert.Equal(t, 500*time.Millisecond, remote.GetRetryPolicy().GetRetryBackOff().GetBaseInterval().AsDuration(), name)
+			assert.Equal(t, 5*time.Second, remote.GetRetryPolicy().GetRetryBackOff().GetMaxInterval().AsDuration(), name)
+		}
+	})
 }
 
 func TestRedirectPath(t *testing.T) {
```

**File**: `pkg/kgateway/translator/gateway/gateway_translator_test.go` (modified, +11/-0)
```diff
@@ -4336,6 +4336,17 @@ func TestBasic(t *testing.T) {
 			},
 		})
 	})
+
+	t.Run("OAuth2 policy with remote JWKS fetch options", func(t *testing.T) {
+		test(t, translatorTestCase{
+			inputFiles: []string{"traffic-policy/oauth2-jwks-remote-options.yaml"},
+			outputFile: "traffic-policy/oauth2-jwks-remote-options.yaml",
+			gwNN: types.NamespacedName{
+				Namespace: "default",
+				Name:      "test",
+			},
+		})
+	})
 }
 
 // setupStructuralSchemas returns the structural schemas for kgateway's CRDs plus the
```

---

### Incident Patch 2: `712b2d69` (2026-12-21)
**Commit Message**: Various fixes (#15306)

Signed-off-by: Andy Fong <[REDACTED_EMAIL]>

**File**: `design/14789-http-connect-tunnels.md` (modified, +6/-4)
```diff
@@ -132,8 +132,10 @@ BackendConfigPolicy's hook:
    active health checks.
 4. Rewrites the destination cluster to `STATIC` with one pipe endpoint,
    `@tunnel_<hash>`, whose `hostname` is the destination host, for
-   `autoHostRewrite`. The hash is FNV-64a of the cluster name, which keeps the
-   socket path within its 108-byte limit.
+   `autoHostRewrite`. The hash is SHA-256 of the cluster name, which keeps the
+   socket path within its 108-byte limit. It is collision resistant because
+   every namespace's tunnels share a proxy's sockets and users choose Backend
+   names.
 5. Returns a listener on that socket, named `tunnel_<cluster name>` so
    its stats and secrets identify the backend, whose TCP proxy has a
    `tunneling_config` with the destination `host:port` and points at the proxy
@@ -157,12 +159,12 @@ load_assignment:
   - lb_endpoints:
     - endpoint:
         hostname: api.example.com
-        address: {pipe: {path: "@tunnel_4f73a2c1d09e8b65"}}
+        address: {pipe: {path: "@tunnel_ad054a114f011a05c5fd6f40e2b5358aee0d81a146b68fa70b987590f2a96edb"}}
 ---
 # Generated listener
 name: tunnel_backend_default_api_0
 stat_prefix: tunnel_backend_default_api_0
-address: {pipe: {path: "@tunnel_4f73a2c1d09e8b65"}}
+address: {pipe: {path: "@tunnel_ad054a114f011a05c5fd6f40e2b5358aee0d81a146b68fa70b987590f2a96edb"}}
 filter_chains:
 - filters:
   - name: envoy.filters.network.tcp_proxy
```

**File**: `internal/envoy_modules/filters/rustformation/src/lib.rs` (modified, +46/-0)
```diff
@@ -554,6 +554,29 @@ impl<EHF: EnvoyHttpFilter> HttpFilter<EHF> for Filter {
         abi::envoy_dynamic_module_type_on_http_filter_request_body_status::StopIterationAndBuffer
     }
 
+    fn on_request_trailers(
+        &self,
+        envoy_filter: &mut EHF,
+    ) -> abi::envoy_dynamic_module_type_on_http_filter_request_trailers_status {
+        self.set_per_route_config(envoy_filter);
+        self.populate_request_headers_map(envoy_filter.get_request_headers());
+        let Some(transform) = self.get_request_transform() else {
+            return abi::envoy_dynamic_module_type_on_http_filter_request_trailers_status::Continue;
+        };
+        if transform.is_empty() || self.skip_buffering(transform) {
+            return abi::envoy_dynamic_module_type_on_http_filter_request_trailers_status::Continue;
+        }
+
+        // Trailers end the stream without an end-of-stream DATA callback. Apply
+        // the pending transform to the headers and complete buffered body here.
+        if self.transform_request(envoy_filter, ProcessFlags::HEADER | ProcessFlags::BODY) {
+            return abi::envoy_dynamic_module_type_on_http_filter_request_trailers_status::Continue;
+        }
+
+        // A critical transformation error has already sent a local reply.
+        abi::envoy_dynamic_module_type_on_http_filter_request_trailers_status::StopIteration
+    }
+
     fn on_response_headers(
         &self,
         envoy_filter: &mut EHF,
@@ -640,6 +663,29 @@ impl<EHF: EnvoyHttpFilter> HttpFilter<EHF> for Filter {
         // so return StopIteration here
         abi::envoy_dynamic_module_type_on_http_filter_response_body_status::StopIterationAndBuffer
     }
+
+    fn on_response_trailers(
+        &self,
+        envoy_filter: &mut EHF,
+    ) -> abi::envoy_dynamic_module_type_on_http_filter_response_trailers_status {
+        self.set_per_route_config(envoy_filter);
+        self.populate_request_headers_map(envoy_filter.get_request_headers());
+        let Some(transform) = self.get_response_transform() else {
+            return abi::envoy_dynamic_module_type_on_http_filter_response_trailers_status::Continue;
+        };
+        if transform.is_empty() || self.skip_buffering(transform) {
+            return abi::envoy_dynamic_module_type_on_http_filter_response_trailers_status::Continue;
+        }
+
+        // Trailers end the stream without an end-of-stream DATA callback. Apply
+        // the pending transform to the headers and complete buffered body here.
+        if self.transform_response(envoy_filter, ProcessFlags::HEADER | ProcessFlags::BODY) {
+            return abi::envoy_dynamic_module_type_on_http_filter_response_trailers_status::Continue;
+        }
+
+        // A critical transformation error has already sent a local reply.
+        abi::envoy_dynamic_module_type_on_http_filter_response_trailers_status::StopIteration
+    }
 }
 
 #[cfg(test)]
```

**File**: `internal/envoy_modules/filters/rustformation/src/tests.rs` (modified, +345/-0)
```diff
@@ -72,6 +72,351 @@ fn local_reply_can_reenter_response_headers() {
     );
 }
 
+#[test]
+fn test_request_transformation_at_trailers() {
+    for with_body in [false, true] {
+        let mut envoy_filter = MockEnvoyHttpFilter::default();
+        let transform = if with_body {
+            serde_json::json!({
+                "remove": ["x-sensitive"],
+                "body": {"parseAs": "AsJson"},
+                "set": [{"name": "x-model", "value": "{{ model }}"}]
+            })
+        } else {
+            serde_json::json!({"remove": ["x-sensitive"]})
+        };
+        let config = serde_json::json!({"request": transform});
+        let filter_conf = FilterConfig::new(&config.to_string()).unwrap();
+        let filter = filter_conf.new_http_filter(&mut envoy_filter);
+        envoy_filter
+            .expect_get_most_specific_route_config()
+            .returning(|| None);
+        envoy_filter
+            .expect_get_request_headers()
+            .returning(Vec::new);
+
+        assert_eq!(
+            filter.on_request_headers(&mut envoy_filter, false),
+            abi::envoy_dynamic_module_type_on_http_filter_request_headers_status::StopIteration
+        );
+        if with_body {
+            // All DATA frames precede trailers and therefore lack END_STREAM.
+            for _ in 0..2 {
+                assert_eq!(
+                    filter.on_request_body(&mut envoy_filter, false),
+                    abi::envoy_dynamic_module_type_on_http_filter_request_body_status::StopIterationAndBuffer
+                );
+            }
+            let mut body = br#"{"model":"gpt-4"}"#.to_vec();
+            // Trailers carry no DATA frame, so Envoy reports no received body.
+            envoy_filter
+                .expect_received_buffered_request_body()
+                .return_const(false);
+            envoy_filter
+                .expect_get_received_request_body()
+                .returning(|| None);
+            envoy_filter
+                .expect_get_buffered_request_body()
+                .returning(move || {
+                    // SAFETY: the mock owns this allocation throughout each synchronous
+                    // transformation; no buffer outlives the callback or mutates it.
+                    Some(unsafe { vec![EnvoyMutBuffer::new(body.as_mut_slice())] })
+                });
+            envoy_filter
+                .expect_set_request_header()
+                .with(predicate::eq("x-model"), predicate::eq(b"gpt-4".as_slice()))
+                .times(1)
+                .return_const(true);
+        }
+        // Register mutations only after headers and DATA: they must happen at trailers.
+        envoy_filter
+            .expect_remove_request_header()
+            .with(predicate::eq("x-sensitive"))
+            .times(1)
+            .return_const(true);
+        assert_eq!(
+            filter.on_request_trailers(&mut envoy_filter),
+            abi::envoy_dynamic_module_type_on_http_filter_request_trailers_status::Continue
+        );
+    }
+}
+
+#[test]
+fn test_request_trailers_skip_already_processed_or_absent_transform() {
+    for transform in [
+        serde_json::Value::Null,
+        serde_json::json!({}),
+        serde_json::json!({
+            "body": {"parseAs": "None"},
+            "add": [{"name": "x-once", "value": "once"}]
+        }),
+    ] {
+        let mut envoy_filter = MockEnvoyHttpFilter::default();
+        let skip_buffering = transform.get("body").is_some();
+        let config = serde_json::json!({"request": transform});
+        let filter_conf = FilterConfig::new(&config.to_string()).unwrap();
+        let filter = filter_conf.new_http_filter(&mut envoy_filter);
+        envoy_filter
+            .expect_get_most_specific_route_config()
+            .returning(|| None);
+        envoy_filter
+            .expect_get_request_headers()
+            .returning(Vec::new);
+
+        if skip_buffering {
+            envoy_filter
+                .expect_add_request_header()
+                .with(predicate::eq("x-once"), predicate::eq(b"once".as_slice()))
+                .times(1)
+                .return_const(true);
+        }
+        assert_eq!(
+            filter.on_request_headers(&mut envoy_filter, false),
+            abi::envoy_dynamic_module_type_on_http_filter_request_headers_status::Continue
+        );
+        assert_eq!(
+            filter.on_request_body(&mut envoy_filter, false),
+            abi::envoy_dynamic_module_type_on_http_filter_request_body_status::Continue
+        );
+        assert_eq!(
+            filter.on_request_trailers(&mut envoy_filter),
+            abi::envoy_dynamic_module_type_on_http_filter_request_trailers_status::Continue
+        );
+    }
+}
+
+#[test]
+fn test_request_trailers_stop_on_invalid_json() {
+    let mut envoy_filter = MockEnvoyHttpFilter::default();
+    let config = serde_json::json!({
+        "request": {"body": {"parseAs": "AsJson"}, "remove": ["x-sensitive"]}

```

**File**: `internal/envoy_modules/lib/envoy-helpers/src/http.rs` (modified, +15/-5)
```diff
@@ -59,13 +59,20 @@ pub fn detect_upgrade_request(headers: &HashMap<String, Vec<String>>) -> bool {
 /// separated by ';'. For duplicate names the first occurrence wins. Cookie
 /// values may contain '=' characters; only the first '=' in each segment is
 /// used as the name/value delimiter.
+///
+/// Only SP and HTAB (HTTP optional whitespace) are trimmed around names and
+/// values. `str::trim()` must not be used here: it also strips Unicode
+/// whitespace such as U+00A0, which would fold a differently named cookie
+/// (e.g. "\u{a0}session") onto the name being looked up and, being first,
+/// shadow the real one.
 pub fn parse_cookie_string(cookie_str: &str) -> HashMap<String, String> {
+    const OWS: [char; 2] = [' ', '\t'];
     let mut cookies = HashMap::new();
     for segment in cookie_str.split(';') {
-        let pair = segment.trim();
+        let pair = segment.trim_matches(OWS);
         if let Some(eq_pos) = pair.find('=') {
-            let name = pair[..eq_pos].trim().to_string();
-            let value = pair[eq_pos + 1..].trim().to_string();
+            let name = pair[..eq_pos].trim_matches(OWS).to_string();
+            let value = pair[eq_pos + 1..].trim_matches(OWS).to_string();
             if !name.is_empty() {
                 cookies.entry(name).or_insert(value);
             }
@@ -84,7 +91,10 @@ type CookieMaps = (
 /// single pass over the headers.
 ///
 /// - `need_exact`: build a map with original-case keys for `get_cookie()`.
-/// - `need_insensitive`: build a map with lowercase keys for `get_cookie_i()`.
+/// - `need_insensitive`: build a map with ASCII-lowercased keys for
+///   `get_cookie_i()`. Only ASCII letters are folded so that a non-ASCII
+///   character (e.g. U+212A KELVIN SIGN, which `to_lowercase()` maps to 'k')
+///   cannot turn one cookie name into another.
 ///
 /// When both flags are true the headers are iterated only once. Returns
 /// `(exact_map, insensitive_map)` where each is `None` if its flag was false.
@@ -107,7 +117,7 @@ pub fn parse_cookie_maps(
         for cookie_str in cookie_values {
             for (name, value) in parse_cookie_string(cookie_str) {
                 if let Some(ref mut m) = insensitive_m {
-                    m.entry(name.to_lowercase())
+                    m.entry(name.to_ascii_lowercase())
                         .or_insert_with(|| value.clone());
                 }
                 if let Some(ref mut m) = exact_m {
```

**File**: `internal/envoy_modules/lib/envoy-helpers/src/http/tests.rs` (modified, +48/-0)
```diff
@@ -145,6 +145,40 @@ fn test_parse_cookie_string_whitespace_trimmed() {
     assert_eq!(cookies.get("user"), Some(&"johndoe".to_string()));
 }
 
+#[test]
+fn test_parse_cookie_string_tab_trimmed() {
+    let cookies = parse_cookie_string("\tsession\t=\tabc123\t;\tuser=johndoe");
+    assert_eq!(cookies.get("session"), Some(&"abc123".to_string()));
+    assert_eq!(cookies.get("user"), Some(&"johndoe".to_string()));
+}
+
+#[test]
+fn test_parse_cookie_string_non_http_whitespace_not_trimmed() {
+    // Only SP and HTAB are whitespace in a Cookie header. A name padded with
+    // anything else str::trim() would strip is a different cookie and must
+    // not shadow the real one.
+    for ws in [
+        '\u{0b}', '\u{0c}', '\u{85}', '\u{a0}', '\u{1680}', '\u{2000}', '\u{2028}', '\u{202f}',
+        '\u{205f}', '\u{3000}',
+    ] {
+        let cookies = parse_cookie_string(&format!(
+            "{ws}tenant=evil; tenant{ws}=evil; tenant=good; other=val{ws}"
+        ));
+        assert_eq!(cookies.get("tenant"), Some(&"good".to_string()), "{ws:?}");
+        assert_eq!(
+            cookies.get(format!("{ws}tenant").as_str()),
+            Some(&"evil".to_string()),
+            "{ws:?}"
+        );
+        assert_eq!(
+            cookies.get(format!("tenant{ws}").as_str()),
+            Some(&"evil".to_string()),
+            "{ws:?}"
+        );
+        assert_eq!(cookies.get("other"), Some(&format!("val{ws}")), "{ws:?}");
+    }
+}
+
 #[test]
 fn test_parse_cookies_from_header_map_missing_cookie() {
     let headers: HashMap<String, Vec<String>> = HashMap::new();
@@ -191,6 +225,20 @@ fn test_parse_cookies_from_header_map_case_insensitive() {
     assert_eq!(cookies.get("Session"), None);
 }
 
+#[test]
+fn test_parse_cookies_from_header_map_case_insensitive_ascii_only() {
+    // U+212A KELVIN SIGN lowercases to ASCII 'k' under Unicode case mapping;
+    // it must not make "to\u{212a}en" shadow the "token" cookie.
+    let mut headers: HashMap<String, Vec<String>> = HashMap::new();
+    headers.insert(
+        "cookie".to_string(),
+        vec!["to\u{212a}en=evil; TOKEN=good".to_string()],
+    );
+    let cookies = parse_cookies_from_header_map(&headers, true);
+    assert_eq!(cookies.get("token"), Some(&"good".to_string()));
+    assert_eq!(cookies.get("to\u{212a}en"), Some(&"evil".to_string()));
+}
+
 #[test]
 fn test_parse_cookie_maps_both_none_when_neither_needed() {
     let mut headers: HashMap<String, Vec<String>> = HashMap::new();
```

**File**: `internal/envoy_modules/lib/transformation/src/jinja.rs` (modified, +132/-16)
```diff
@@ -45,14 +45,16 @@ use serde_json::Value as JsonValue;
 use std::collections::{HashMap, HashSet};
 use std::env;
 
-// These keys are used in a shared scope in the State where we will also put the parsed json body in.
-// So, they needs to be as uniq as possible to minimize collision.
-const STATE_LOOKUP_KEY_BODY: &str = "body.dev.kgateway";
-const STATE_LOOKUP_KEY_CONTEXT: &str = "context.dev.kgateway";
-const STATE_LOOKUP_KEY_HEADERS: &str = "headers.dev.kgateway";
-const STATE_LOOKUP_KEY_REQ_HEADERS: &str = "request_headers.dev.kgateway";
-const STATE_LOOKUP_KEY_COOKIES: &str = "cookies.dev.kgateway";
-const STATE_LOOKUP_KEY_COOKIES_I: &str = "cookies_i.dev.kgateway";
+// Internal state shares a scope with top-level JSON body fields. Reserve this
+// suffix and reject matching fields when merging JSON so clients and upstreams
+// cannot replace the state read by template functions.
+const STATE_LOOKUP_KEY_SUFFIX: &str = "jinja.dev.kgateway";
+const STATE_LOOKUP_KEY_BODY: &str = "body.jinja.dev.kgateway";
+const STATE_LOOKUP_KEY_CONTEXT: &str = "context.jinja.dev.kgateway";
+const STATE_LOOKUP_KEY_HEADERS: &str = "headers.jinja.dev.kgateway";
+const STATE_LOOKUP_KEY_REQ_HEADERS: &str = "request_headers.jinja.dev.kgateway";
+const STATE_LOOKUP_KEY_COOKIES: &str = "cookies.jinja.dev.kgateway";
+const STATE_LOOKUP_KEY_COOKIES_I: &str = "cookies_i.jinja.dev.kgateway";
 
 const REQUEST_BODY_TEMPLATE_LOOKUP_KEY: &str = "request_body_0";
 const RESPONSE_BODY_TEMPLATE_LOOKUP_KEY: &str = "response_body_0";
@@ -65,22 +67,29 @@ static GLOBALS_LOOKUP: Lazy<HashSet<&'static str>> =
 // substring can be called with either two or three arguments --
 // the first argument is the string to be modified, the second is the start position
 // of the substring, and the optional third argument is the length of the substring.
+// Start and length count Unicode scalar values, not bytes or grapheme clusters.
 // If the third argument is not provided or invalid, the substring will extend to
 // the end of the string.
 fn substring(input: &str, start: usize, len: Option<usize>) -> String {
     let input_len = input.len();
-    if start >= input_len {
+    if start >= input_len || len == Some(0) {
         return String::default();
     }
 
-    let mut end = input_len;
-    if let Some(len) = len {
-        if start + len <= input_len {
-            end = start + len
-        }
+    let end = len.map_or(input_len, |len| start.saturating_add(len).min(input_len));
+    // Only the prefix determining the offsets needs to be ASCII. With no
+    // length, the suffix can contain any UTF-8 without changing the start.
+    let prefix_end = if len.is_none() { start } else { end };
+    if input.as_bytes()[..prefix_end].is_ascii() {
+        return input[start..end].to_string();
     }
 
-    input[start..end].to_string()
+    // Treat the input as potentially multibyte UTF-8, counting characters instead of bytes.
+    input
+        .chars()
+        .skip(start)
+        .take(len.unwrap_or(usize::MAX))
+        .collect()
 }
 
 fn lookup_header(headers: Option<minijinja::Value>, key: &str) -> String {
@@ -131,7 +140,8 @@ fn get_cookie(state: &State, name: &str) -> String {
 }
 
 fn get_cookie_i(state: &State, name: &str) -> String {
-    let lower_name = name.to_lowercase();
+    // ASCII-only folding, matching the keys built by parse_cookie_maps().
+    let lower_name = name.to_ascii_lowercase();
     // Pre-parsed map is stored separately with lowercase keys.
     if let Some(cookies_value) = state.lookup(STATE_LOOKUP_KEY_COOKIES_I) {
         if let Ok(cookies) = <HashMap<String, String>>::deserialize(cookies_value) {
@@ -416,6 +426,9 @@ fn add_context_from_json_body(
     }
     if let JsonValue::Object(map) = json_body {
         for (k, v) in map {
+            if k.ends_with(STATE_LOOKUP_KEY_SUFFIX) {
+                continue;
+            }
             m.insert(k, minijinja::Value::from_serialize(&v));
         }
     }
@@ -868,3 +881,106 @@ pub fn create_env_with_templates(
     }
     Ok(env)
 }
+
+#[cfg(test)]
+mod tests {
+    use super::*;
+    use serde_json::json;
+
+    #[test]
+    fn substring_counts_characters() {
+        for (input, start, len, expected) in [
+            ("abcdef", 1, Some(2), "bc"),
+            ("abcdef", 1, None, "bcdef"),
+            ("é€🦀-hello", 1, None, "€🦀-hello"),
+            ("é€🦀-hello", 1, Some(2), "€🦀"),
+            ("éabc", 2, Some(1), "b"),
+            ("abé€🦀z", 1, Some(2), "bé"),
+            ("abcdefé", 1, Some(2), "bc"),
+            ("abcdefé", 1, None, "bcdefé"),
+            ("é€🦀", 0, None, "é€🦀"),
+            ("é€🦀", 1, Some(0), ""),
+            ("é€🦀", 3, None, ""),
+            ("", 0, None, ""),
+            ("abc", usize::MAX, None, ""),
+            ("abc", 1, Some(usize::MAX), "bc"),
+            ("é€🦀", 1, Some(usize::MAX), "€🦀"),
+            ("e\u{301}x", 1, Some(1), "\u{301}"),
+        ] {
+            assert_eq!(
+                substring(inpu
```

**File**: `pkg/deployer/deployer.go` (modified, +30/-0)
```diff
@@ -172,6 +172,14 @@ func (d *Deployer) RenderManifest(ns, name string, vals map[string]any) ([]byte,
 	if err != nil {
 		return nil, fmt.Errorf("failed to render helm chart for %s.%s: %w", ns, name, err)
 	}
+	// The chart has none of these characters, so one in the manifest comes from a helm value.
+	// YAML ends a line there, but Helm's indent and nindent only indent after "\n" and toYaml
+	// leaves LS and PS as they are in the block scalar it writes for a multi-line string. The text
+	// that follows would drop out of its scalar and be parsed as part of the manifest, e.g. as
+	// metadata.namespace or a second pod template.
+	if strings.ContainsAny(release.Manifest, yamlOnlyLineBreaks) {
+		return nil, fmt.Errorf("failed to render helm chart for %s.%s: helm values must not contain the line breaks U+0085, U+2028 or U+2029", ns, name)
+	}
 	return []byte(release.Manifest), nil
 }
 
@@ -187,6 +195,10 @@ func (d *Deployer) objectGVK(obj client.Object) schema.GroupVersionKind {
 	return obj.GetObjectKind().GroupVersionKind()
 }
 
+// yamlOnlyLineBreaks are the characters YAML treats as line breaks in addition to CR and LF:
+// NEL (U+0085), LS (U+2028) and PS (U+2029).
+const yamlOnlyLineBreaks = "\u0085\u2028\u2029"
+
 // GetObjsToDeploy does the following:
 //
 // * uses HelmValuesGenerator to perform lookup/merging etc to get a final set of helm values
@@ -220,6 +232,9 @@ func (d *Deployer) GetObjsToDeploy(ctx context.Context, obj client.Object) ([]cl
 	if err != nil {
 		return nil, fmt.Errorf("failed to get objects to deploy %s.%s: %w", obj.GetNamespace(), obj.GetName(), err)
 	}
+	if err := checkRenderedNamespaces(objs, rns); err != nil {
+		return nil, fmt.Errorf("failed to get objects to deploy %s.%s: %w", obj.GetNamespace(), obj.GetName(), err)
+	}
 
 	// Apply post-processing if the HelmValuesGenerator implements ObjectPostProcessor
 	if postProcessor, ok := d.helmValues.(ObjectPostProcessor); ok {
@@ -233,6 +248,21 @@ func (d *Deployer) GetObjsToDeploy(ctx context.Context, obj client.Object) ([]cl
 	return objs, nil
 }
 
+// checkRenderedNamespaces returns an error if a rendered object names a namespace other
+// than the release namespace. Charts either leave metadata.namespace empty or set it to
+// the release namespace, so any other value means the rendered manifest is not what the
+// chart is meant to produce, and applying it would write outside the owner's namespace.
+func checkRenderedNamespaces(objs []client.Object, releaseNamespace string) error {
+	var errs []error
+	for _, obj := range objs {
+		if ns := obj.GetNamespace(); ns != "" && ns != releaseNamespace {
+			errs = append(errs, fmt.Errorf("rendered %s %s/%s is outside the release namespace %q",
+				obj.GetObjectKind().GroupVersionKind().Kind, ns, obj.GetName(), releaseNamespace))
+		}
+	}
+	return errors.Join(errs...)
+}
+
 // Deprecated: use SetNamespaceAndOwnerWithGVK
 // Using this without specifying the GVK breaks with client-go clients which do not set the
 // GVK in the TypeMeta after the initial List()
```

**File**: `pkg/deployer/deployer_internal_test.go` (modified, +83/-0)
```diff
@@ -58,6 +58,43 @@ func TestGetObjsToDeployDoesNotLogValues(t *testing.T) {
 	assert.NotContains(t, logs.String(), secret)
 }
 
+// TestGetObjsToDeployRejectsOtherNamespaces checks that a rendered object naming a
+// namespace other than the release namespace fails the render instead of being deployed.
+func TestGetObjsToDeployRejectsOtherNamespaces(t *testing.T) {
+	const template = "apiVersion: v1\nkind: ConfigMap\nmetadata:\n  name: test\n" +
+		"{{- with .Values.namespace }}\n  namespace: {{ . }}\n{{- end }}\n"
+	testChart := &chart.Chart{
+		Metadata:  &chart.Metadata{APIVersion: chart.APIVersionV2, Name: "test", Version: "0.1.0"},
+		Templates: []*chart.File{{Name: "templates/configmap.yaml", Data: []byte(template)}},
+	}
+	gw := &gwv1.Gateway{ObjectMeta: metav1.ObjectMeta{Name: "gw", Namespace: "default"}}
+
+	tests := []struct {
+		name      string
+		namespace string
+		wantErr   string
+	}{
+		{name: "namespace left empty"},
+		{name: "release namespace", namespace: "default"},
+		{name: "other namespace", namespace: "other", wantErr: `rendered ConfigMap other/test is outside the release namespace "default"`},
+	}
+	for _, tt := range tests {
+		t.Run(tt.name, func(t *testing.T) {
+			d := NewDeployer("test", runtime.NewScheme(), nil, testChart, staticValues{"namespace": tt.namespace},
+				func(client.Object) (string, string) { return "test", "default" })
+
+			objs, err := d.GetObjsToDeploy(t.Context(), gw)
+			if tt.wantErr != "" {
+				require.ErrorContains(t, err, tt.wantErr)
+				assert.Nil(t, objs, "no objects should be returned for a rejected render")
+				return
+			}
+			require.NoError(t, err)
+			require.Len(t, objs, 1, "the chart should render the ConfigMap")
+		})
+	}
+}
+
 // failingValues is a HelmValuesGenerator whose GetValues always fails.
 type failingValues struct{}
 
@@ -88,3 +125,49 @@ func TestGetObjsToDeployErrorNamesKindStably(t *testing.T) {
 		"failed to get helm values for object gateway.networking.k8s.io/v1, Kind=Gateway default/gw: invalid parameters")
 	require.EqualError(t, errWith, errWithout.Error(), "the message must not depend on TypeMeta")
 }
+
+// TestGetObjsToDeployRejectsYAMLOnlyLineBreaks guards against helm values that break out of the
+// scalar they are rendered into: YAML ends a line at NEL, LS and PS, but indent and nindent do not
+// indent the text that follows them.
+func TestGetObjsToDeployRejectsYAMLOnlyLineBreaks(t *testing.T) {
+	annotatedChart := &chart.Chart{
+		Metadata: &chart.Metadata{APIVersion: chart.APIVersionV2, Name: "test", Version: "0.1.0"},
+		Templates: []*chart.File{{
+			Name: "templates/configmap.yaml",
+			Data: []byte("apiVersion: v1\nkind: ConfigMap\nmetadata:\n  annotations:\n    {{- toYaml .Values.annotations | nindent 4 }}\n  name: test\n" +
+				"data:\n  text: |\n{{ .Values.text | indent 4 }}\n"),
+		}},
+	}
+	gw := &gwv1.Gateway{ObjectMeta: metav1.ObjectMeta{Name: "gw", Namespace: "default"}}
+	render := func(annotations any, text string) ([]client.Object, error) {
+		d := NewDeployer("test", runtime.NewScheme(), nil, annotatedChart, staticValues{"annotations": annotations, "text": text},
+			func(client.Object) (string, string) { return "test", "default" })
+		return d.GetObjsToDeploy(t.Context(), gw)
+	}
+
+	objs, err := render(map[string]any{"note": "first\nsecond\nnamespace: other"}, "first\nsecond\nimmutable: true")
+	require.NoError(t, err)
+	require.Len(t, objs, 1)
+	assert.Empty(t, objs[0].GetNamespace(), "a multi-line value stays inside its annotation")
+
+	const rejected = "helm values must not contain the line breaks"
+	for name, lineBreak := range map[string]string{"LS": "\u2028", "PS": "\u2029"} {
+		t.Run(name, func(t *testing.T) {
+			value := "first\nsecond" + lineBreak + "namespace: other"
+			_, err := render(map[string]any{"note": value}, "")
+			require.ErrorContains(t, err, rejected)
+			assert.NotContains(t, err.Error(), "namespace: other", "the value should not be echoed")
+
+			// values that did not go through JSON are rendered the same way
+			_, err = render(map[string]string{"note": value}, "")
+			require.ErrorContains(t, err, rejected)
+		})
+	}
+	// toYaml does not leave NEL as it is, but a value can also be printed without it
+	for name, lineBreak := range map[string]string{"NEL": "\u0085", "LS": "\u2028", "PS": "\u2029"} {
+		t.Run(name+" without toYaml", func(t *testing.T) {
+			_, err := render(map[string]any{}, "first"+lineBreak+"immutable: true")
+			require.ErrorContains(t, err, rejected)
+		})
+	}
+}
```

---

### Incident Patch 3: `537be958` (2026-12-21)
**Commit Message**: fix(ir): carry the listener parent kind in the IR (#15251)

Signed-off-by: omar <[REDACTED_EMAIL]>

**File**: `pkg/kgateway/proxy_syncer/status_cycle_test.go` (modified, +1/-1)
```diff
@@ -270,7 +270,7 @@ func newStatusCycleFixture(t *testing.T) statusCycleFixture {
 	reporter := reports.NewReporter(&reportMap)
 	reporter.Gateway(gw)
 	reporter.Route(route).ParentRef(&cycleParentRef)
-	reporter.ListenerSet(ls)
+	reporter.ListenerSet(wellknown.ListenerSetGVK, ls)
 	translated := krt.NewStaticCollection(nil,
 		reports.StatusContributionsFromReportMap(
 			reports.StatusSource{Kind: reports.GatewayStatusSource, Name: cycleNamespace + "/gw"}, reportMap),
```

**File**: `pkg/kgateway/proxy_syncer/xlistenerset_status_test.go` (modified, +2/-2)
```diff
@@ -75,11 +75,11 @@ func newXListenerSetFixture(t *testing.T, ls *gwv1.ListenerSet) xListenerSetFixt
 	// The report comes from the real reporter and is keyed by the object's own GVK, so a
 	// writer reading reports under the promoted GVK would find nothing here.
 	reportMap := reports.NewReportMap()
-	reports.NewReporter(&reportMap).ListenerSet(ls)
+	reports.NewReporter(&reportMap).ListenerSet(wellknown.XListenerSetGVK, ls)
 	nn := types.NamespacedName{Namespace: ls.Namespace, Name: ls.Name}
 	reportCol := krt.NewStaticCollection(nil, []statussync.ResourceReports{{
 		Resource: statussync.Resource{GroupVersionKind: wellknown.XListenerSetGVK, NamespacedName: nn},
-		Report:   reports.StatusReport{ListenerSet: reportMap.ListenerSet(ls)},
+		Report:   reports.StatusReport{ListenerSet: reportMap.ListenerSet(wellknown.XListenerSetGVK, ls)},
 	}}, krtopts.ToOptions("XListenerSetStatusReports")...)
 	objects := krt.NewMutableCollection(nil, []*gwv1.ListenerSet{ls},
 		krtopts.ToOptions("XListenerSets")...)
```

**File**: `pkg/kgateway/query/query.go` (modified, +4/-15)
```diff
@@ -16,7 +16,6 @@ import (
 	"sigs.k8s.io/controller-runtime/pkg/client"
 	gwv1 "sigs.k8s.io/gateway-api/apis/v1"
 
-	"github.com/kgateway-dev/kgateway/v2/pkg/kgateway/wellknown"
 	"github.com/kgateway-dev/kgateway/v2/pkg/krtcollections"
 	"github.com/kgateway-dev/kgateway/v2/pkg/pluginsdk/collections"
 	"github.com/kgateway-dev/kgateway/v2/pkg/pluginsdk/ir"
@@ -184,11 +183,11 @@ func parentRefMatchListener(ref *gwv1.ParentReference, l *gwv1.Listener) bool {
 //   - TCPRoute
 //   - TLSRoute
 //   - GRPCRoute
-func getParentRefsForResource(resource client.Object, obj ir.Route) []gwv1.ParentReference {
+func getParentRefsForResource(gvk schema.GroupVersionKind, resource client.Object, obj ir.Route) []gwv1.ParentReference {
 	var ret []gwv1.ParentReference
 
 	for _, pRef := range obj.GetParentRefs() {
-		if isParentRefForResource(&pRef, resource, obj.GetNamespace()) {
+		if isParentRefForResource(&pRef, gvk, resource, obj.GetNamespace()) {
 			ret = append(ret, pRef)
 		}
 	}
@@ -197,22 +196,12 @@ func getParentRefsForResource(resource client.Object, obj ir.Route) []gwv1.Paren
 }
 
 // isParentRefForResource checks if a ParentReference is associated with the provided resource.
-// The resource must either be a Gateway or a ListenerSet
-func isParentRefForResource(pRef *gwv1.ParentReference, resource client.Object, defaultNs string) bool {
+// The resource must either be a Gateway or a ListenerSet, and gvk the kind it was read as.
+func isParentRefForResource(pRef *gwv1.ParentReference, gvk schema.GroupVersionKind, resource client.Object, defaultNs string) bool {
 	if resource == nil || pRef == nil {
 		return false
 	}
 
-	gvk := resource.GetObjectKind().GroupVersionKind()
-	if gvk.Empty() {
-		switch resource.(type) {
-		case *gwv1.Gateway:
-			gvk = wellknown.GatewayGVK
-		case *gwv1.ListenerSet:
-			gvk = wellknown.ListenerSetGVK
-		}
-	}
-
 	if pRef.Group != nil && *pRef.Group != gwv1.Group(gvk.Group) {
 		return false
 	}
```

**File**: `pkg/kgateway/query/query_test.go` (modified, +12/-2)
```diff
@@ -1180,7 +1180,7 @@ func TestQuery(t *testing.T) {
 		irGW := ir.Gateway{
 			Obj: gwWithListener,
 			AllowedListenerSets: map[schema.GroupVersionKind]ir.ListenerSets{
-				wellknown.XListenerSetGVK: []ir.ListenerSet{{Obj: lsWithListener}},
+				wellknown.XListenerSetGVK: []ir.ListenerSet{listenerSetIR(wellknown.XListenerSetGVK, lsWithListener)},
 			},
 		}
 
@@ -1249,7 +1249,7 @@ func TestQuery(t *testing.T) {
 		irGW := ir.Gateway{
 			Obj: gwWithListener,
 			AllowedListenerSets: map[schema.GroupVersionKind]ir.ListenerSets{
-				wellknown.ListenerSetGVK: []ir.ListenerSet{{Obj: lsWithListener}},
+				wellknown.ListenerSetGVK: []ir.ListenerSet{listenerSetIR(wellknown.ListenerSetGVK, lsWithListener)},
 			},
 		}
 
@@ -1456,3 +1456,13 @@ func ls() *gwv1.ListenerSet {
 	ls.SetGroupVersionKind(wellknown.XListenerSetGVK)
 	return ls
 }
+
+// listenerSetIR builds the IR of a ListenerSet read as the given kind. The object itself carries
+// no TypeMeta, as when it comes from a typed informer.
+func listenerSetIR(gvk schema.GroupVersionKind, ls *gwv1.ListenerSet) ir.ListenerSet {
+	return ir.ListenerSet{
+		ObjectSource: ir.ObjectSource{Group: gvk.Group, Kind: gvk.Kind, Namespace: ls.Namespace, Name: ls.Name},
+		Version:      gvk.Version,
+		Obj:          ls,
+	}
+}
```

**File**: `pkg/kgateway/query/route.go` (modified, +9/-15)
```diff
@@ -10,6 +10,7 @@ import (
 
 	"istio.io/istio/pkg/kube/krt"
 	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
+	"k8s.io/apimachinery/pkg/runtime/schema"
 	"k8s.io/apimachinery/pkg/types"
 	"k8s.io/apimachinery/pkg/util/sets"
 	"sigs.k8s.io/controller-runtime/pkg/client"
@@ -362,7 +363,9 @@ func (r *gatewayQueries) fetchRoutesByRef(
 	return refChildren, nil
 }
 
-func (r *gatewayQueries) GetRoutesForResource(kctx krt.HandlerContext, ctx context.Context, resource client.Object) (*RoutesForGwResult, error) {
+// GetRoutesForResource finds the routes attached to a Gateway or ListenerSet. gvk is the kind
+// the resource was read as (ir.ListenerSet.GVK for a ListenerSet).
+func (r *gatewayQueries) GetRoutesForResource(kctx krt.HandlerContext, ctx context.Context, gvk schema.GroupVersionKind, resource client.Object) (*RoutesForGwResult, error) {
 	nns := types.NamespacedName{
 		Namespace: resource.GetNamespace(),
 		Name:      resource.GetName(),
@@ -371,20 +374,10 @@ func (r *gatewayQueries) GetRoutesForResource(kctx krt.HandlerContext, ctx conte
 	// Process each route
 	ret := NewRoutesForGwResult()
 
-	gvk := resource.GetObjectKind().GroupVersionKind()
-	if gvk.Empty() {
-		switch resource.(type) {
-		case *gwv1.Gateway:
-			gvk = wellknown.GatewayGVK
-		case *gwv1.ListenerSet:
-			gvk = wellknown.ListenerSetGVK
-		}
-	}
-
 	routes := r.collections.Routes.RoutesFor(kctx, nns, gvk.Group, gvk.Kind)
 
 	for _, route := range routes {
-		if err := r.processRoute(kctx, ctx, resource, route, ret); err != nil {
+		if err := r.processRoute(kctx, ctx, gvk, resource, route, ret); err != nil {
 			return nil, err
 		}
 	}
@@ -393,14 +386,14 @@ func (r *gatewayQueries) GetRoutesForResource(kctx krt.HandlerContext, ctx conte
 }
 
 func (r *gatewayQueries) GetRoutesForGateway(kctx krt.HandlerContext, ctx context.Context, gw *ir.Gateway) (*RoutesForGwResult, error) {
-	routes, err := r.GetRoutesForResource(kctx, ctx, gw.Obj)
+	routes, err := r.GetRoutesForResource(kctx, ctx, wellknown.GatewayGVK, gw.Obj)
 	if err != nil {
 		return nil, err
 	}
 
 	for _, gvkLS := range gw.AllowedListenerSets {
 		for _, ls := range gvkLS {
-			lsRoutes, err := r.GetRoutesForResource(kctx, ctx, ls.Obj)
+			lsRoutes, err := r.GetRoutesForResource(kctx, ctx, ls.GVK(), ls.Obj)
 			if err != nil {
 				return nil, err
 			}
@@ -439,11 +432,12 @@ func getListeners(resource client.Object) ([]gwv1.Listener, error) {
 func (r *gatewayQueries) processRoute(
 	kctx krt.HandlerContext,
 	ctx context.Context,
+	gvk schema.GroupVersionKind,
 	resource client.Object,
 	route ir.Route,
 	ret *RoutesForGwResult,
 ) error {
-	refs := getParentRefsForResource(resource, route)
+	refs := getParentRefsForResource(gvk, resource, route)
 	routeKind := route.GetGroupKind().Kind
 
 	for _, ref := range refs {
```

**File**: `pkg/kgateway/translator/irtranslator/gateway_internal_test.go` (modified, +4/-3)
```diff
@@ -9,6 +9,7 @@ import (
 	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
 	gwv1 "sigs.k8s.io/gateway-api/apis/v1"
 
+	"github.com/kgateway-dev/kgateway/v2/pkg/kgateway/wellknown"
 	"github.com/kgateway-dev/kgateway/v2/pkg/pluginsdk/ir"
 	reportssdk "github.com/kgateway-dev/kgateway/v2/pkg/pluginsdk/reporter"
 	"github.com/kgateway-dev/kgateway/v2/pkg/reports"
@@ -23,8 +24,8 @@ func TestGetReporterForFilterChain(t *testing.T) {
 	rm := reports.NewReportMap()
 	r := reports.NewReporter(&rm)
 	for _, fc := range []ir.FilterChainCommon{
-		{FilterChainName: "https", Listener: &ir.Listener{Parent: gw, Listener: gwv1.Listener{Name: "https"}}},
-		{FilterChainName: "default/ls/https", Listener: &ir.Listener{Parent: ls, Listener: gwv1.Listener{Name: "https"}}},
+		{FilterChainName: "https", Listener: &ir.Listener{Parent: gw, ParentGVK: wellknown.GatewayGVK, Listener: gwv1.Listener{Name: "https"}}},
+		{FilterChainName: "default/ls/https", Listener: &ir.Listener{Parent: ls, ParentGVK: wellknown.ListenerSetGVK, Listener: gwv1.Listener{Name: "https"}}},
 	} {
 		getReporterForFilterChain(gwIR, r, fc).SetCondition(reportssdk.ListenerCondition{
 			Type:   gwv1.ListenerConditionAccepted,
@@ -35,7 +36,7 @@ func TestGetReporterForFilterChain(t *testing.T) {
 
 	gwReport := rm.Gateway(gw)
 	require.NotNil(t, gwReport, "the Gateway that owns the first chain must have a report")
-	lsReport := rm.ListenerSet(ls)
+	lsReport := rm.ListenerSet(wellknown.ListenerSetGVK, ls)
 	require.NotNil(t, lsReport, "the ListenerSet that owns the second chain must have a report")
 	for owner, listener := range map[string]reportssdk.ListenerReporter{
 		"Gateway":     gwReport.ListenerName("https"),
```

**File**: `pkg/kgateway/translator/listener/gateway_listener_translator.go` (modified, +1/-11)
```diff
@@ -1395,21 +1395,11 @@ func translateTLSConfig(
 	var certificates []ir.TLSCertificate
 	var certErr error
 	for _, certRef := range tls.CertificateRefs {
-		parentGVK := listener.Parent.GetObjectKind().GroupVersionKind()
-		if parentGVK.Empty() {
-			switch listener.Parent.(type) {
-			case *gwv1.Gateway:
-				parentGVK = wellknown.GatewayGVK
-			case *gwv1.ListenerSet:
-				parentGVK = wellknown.XListenerSetGVK
-			}
-		}
-
 		// validate secret reference exists
 		secret, err := queries.GetSecretForRef(
 			kctx,
 			ctx,
-			parentGVK.GroupKind(),
+			listener.ParentGVK.GroupKind(),
 			listener.Parent.GetNamespace(),
 			certRef,
 		)
```

**File**: `pkg/kgateway/translator/listener/gateway_listener_translator_test.go` (modified, +2/-1)
```diff
@@ -156,7 +156,8 @@ func findProgrammedCondition(conds []metav1.Condition) *metav1.Condition {
 
 func lisToIr(l gwv1.Listener) ir.Listener {
 	return ir.Listener{
-		Listener: l,
+		Listener:  l,
+		ParentGVK: wellknown.GatewayGVK,
 		Parent: &gwv1.Gateway{
 			ObjectMeta: metav1.ObjectMeta{
 				Name:      "gw",
```

#### Recent Merged Pull Requests:
- **PR #15332** (closed): test: pull Istio e2e test images from Docker Hub (#15289) (@alexliu541)
- **PR #15331** (2026-12-22): [2.5] backendconfigpolicy: add per-host and per-request SNI to tls (#15285) (@puertomontt)
- **PR #15330** (2026-12-22): [2.4] backendconfigpolicy: add per-host and per-request SNI to tls (#15285) (@puertomontt)
- **PR #15306** (2026-12-21): Various fixes (@andy-fong)
- **PR #15305** (2026-12-22): [2.4] fix(serviceentry): sort selected workloads so endpoint order is stable (#15288) (@puertomontt)
- **PR #15304** (2026-12-22): [2.5] fix(serviceentry): sort selected workloads so endpoint order is stable (#15288) (@puertomontt)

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

## X. oauth2): expose remote JWKS cache, async fetch, retry and timeout on OAuth2 JWT 

**RULE**:
When implementing operations in `api/tests/testdata/gatewayextension.yaml`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in kgateway-dev/kgateway. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `f6b88a0f`: oauth2): expose remote JWKS cache, async fetch, retry and timeout on OAuth2 JWT config. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `api/tests/testdata/gatewayextension.yaml`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
---
# GatewayExtension: oauth2 jwt accepts remote JWKS fetch options
apiVersion: gateway.kgateway.dev/v1alpha1
kind: GatewayExtension
metadata:
  name: oauth2-jwt-remote-jwks-options-valid
spec:
  oauth2:
    backendRef:
      name: oauth-provider
      port: 443
    tokenEndpoint: https://auth.example.com/token
    authorizationEndpoint: https://auth.example.com/auth
    credentials:
      clientID: client-id
      clientSecretRef:
        name: oauth-client-secret
    jwt:
      jwksURI: https://auth.example.com/.well-known/jwks.json
      cacheDuration: 30m
      timeout: 10s
      asyncFetch:
        fastListener: true
        failedRefetchDuration: 5s
      retryPolicy:
        numRetries: 3
        backOff:
          baseInterval: 500ms
          maxInterval: 5s
      idToken: {}
---
# GatewayExtension: oauth2 jwt rejects an invalid cacheDuration
_err: invalid duration value
apiVersion: gateway.kgateway.dev/v1alpha1
kind: GatewayExtension
metadata:
  name: oauth2-jwt-cache-duration-invalid
spec:
  oauth2:
    backendRef:
      name: oauth-provider
      port: 443
    tokenEndpoint: https://auth.example.com/token
    authorizationEndpoint: https://auth.example.com/auth
    cre
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `f6b88a0f` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
