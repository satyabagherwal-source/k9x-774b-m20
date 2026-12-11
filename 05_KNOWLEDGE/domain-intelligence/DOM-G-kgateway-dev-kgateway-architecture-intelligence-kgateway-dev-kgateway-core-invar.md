# Domain G — Architecture Intelligence: Architecture Intelligence: kgateway-dev/kgateway Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "kgateway-dev/kgateway",
  "source_url": "https://github.com/kgateway-dev/kgateway",
  "source_version": "90fb51d0",
  "license": "Apache-2.0",
  "timestamp": "2026-12-11T10:15:00.600Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-kgateway-dev-kgateway",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [kgateway-dev/kgateway](https://github.com/kgateway-dev/kgateway) (Revision: `90fb51d0`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-11T10:15:00.600Z`  
> **Learning ID**: `learn-github-kgateway-dev-kgateway`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 70%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from kgateway-dev/kgateway:

# Forensic Learning Record (Deep Inspection): kgateway-dev/kgateway

> **Canonical Artifact**: `07_PROJECT_LEARNING/kgateway-dev-kgateway-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/kgateway-dev/kgateway](https://github.com/kgateway-dev/kgateway))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-11T10:14:58.667Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `kgateway-dev/kgateway`
- **Description**: The Cloud-Native API Gateway and AI Gateway
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md
- **Stars / Engagement**: 5771 stars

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
- **Issue #15205** (2026-12-10): **[2.4](chore) bump go to 1.26.12**
  *Symptoms*: # Description  Moves Go from 1.26.11 to 1.26.12, the latest 1.26 patch release, in:  - `go.mod` - `tools/go.mod` - `test/e2e/defaults/extproc/go.mod`  No dependencies change.  # Change Type  /kind bump  # Changelog  ```release-note NONE ```

- **Issue #15204** (2026-12-09): **[2.5](chore) bump Go to 1.27.5**
  *Symptoms*: # Description  Moves Go from 1.27.4 to 1.27.5, the latest patch release, in:  - `go.mod` - `tools/go.mod` - `.oss-scanner/Dockerfile`  No dependencies change.  # Change Type  /kind bump  # Changelog  ```release-note NONE ```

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

### Incident Patch 1: `263f5e4f` (2026-12-10)
**Commit Message**: fix(listener): resolve plain HTTP listener isolation with the port hostname index (#15170)

Signed-off-by: omar <[REDACTED_EMAIL]>
Signed-off-by: David L. Chandler <[REDACTED_EMAIL]>
Co-authored-by: David L. Chandler <[REDACTED_EMAIL]>
Co-authored-by: David L. Chandler <[REDACTED_EMAIL]>
Co-authored-by: Claude Opus 5.5 <[REDACTED_EMAIL]>

**File**: `pkg/kgateway/translator/listener/gateway_listener_translator.go` (modified, +45/-98)
```diff
@@ -159,7 +159,6 @@ func (ml *MergedListeners) appendHttpListener(
 		gatewayListenerName: query.GenerateRouteKey(listener.Parent, string(listener.Name)),
 		gatewayListener:     listener,
 		routesWithHosts:     routesWithHosts,
-		attachedPolicies:    listener.AttachedPolicies,
 		listenerReporter:    reporter,
 	}
 	merged := ml.mergedListenerForPort(listener)
@@ -192,7 +191,7 @@ func (ml *MergedListeners) appendHttpsListener(
 
 	merged := ml.mergedListenerForPort(listener)
 	merged.httpsFilterChains = append(merged.httpsFilterChains, mfc)
-	merged.sniListeners = append(merged.sniListeners, sniListener{name: mfc.gatewayListenerName, listener: listener})
+	merged.sniListeners = append(merged.sniListeners, portListener{name: mfc.gatewayListenerName, listener: listener})
 }
 
 func (ml *MergedListeners) AppendTcpListener(
@@ -263,7 +262,7 @@ func (ml *MergedListeners) AppendTlsListener(
 
 	merged := ml.mergedListenerForPort(listener)
 	merged.TcpFilterChains = append(merged.TcpFilterChains, filterChains...)
-	merged.sniListeners = append(merged.sniListeners, sniListener{
+	merged.sniListeners = append(merged.sniListeners, portListener{
 		name:     query.GenerateRouteKey(listener.Parent, string(listener.Name)),
 		listener: listener,
 	})
@@ -460,35 +459,36 @@ func resolvePortSNIDomains(translated []translatedTcpChain, hostnames *portHostn
 	return conflicts
 }
 
-// sniListener is an HTTPS or TLS Gateway listener of a port. Its hostname selects
-// its filter chains by SNI.
-type sniListener struct {
+// portListener is a Gateway listener of a port that it shares with other
+// listeners by hostname: the HTTP listeners of a port, or its HTTPS and TLS
+// listeners.
+type portListener struct {
 	// name is the listener's key, as in query.GenerateRouteKey.
 	name     string
 	listener ir.Listener
 }
 
-func (l sniListener) hostname() string {
+func (l portListener) hostname() string {
 	return string(ptr.Deref(l.listener.Hostname, ""))
 }
 
-// portHostnames indexes the HTTPS and TLS Gateway listeners of a port by
-// hostname, to answer which listener a hostname belongs to under listener
+// portHostnames indexes the Gateway listeners that share a port by hostname,
+// to answer which listener a hostname belongs to under listener
 // isolation: the one with the most specific hostname that covers it. Lookups
 // walk the hostname's less specific forms (lessSpecificHostname), so they cost
 // its number of labels, not the number of listeners of the port.
 type portHostnames struct {
 	// byHostname has the listener of each listener hostname; "" for the
 	// listener without one. The hostnames of the listeners of a port are unique.
-	byHostname map[string]*sniListener
+	byHostname map[string]*portListener
 	// moreSpecific has, by listener name, the hostnames of the more specific
 	// listeners of the port within the listener's own hostname.
 	moreSpecific map[string][]string
 }
 
-func newPortHostnames(listeners []sniListener) *portHostnames {
+func newPortHostnames(listeners []portListener) *portHostnames {
 	p := &portHostnames{
-		byHostname:   make(map[string]*sniListener, len(listeners)),
+		byHostname:   make(map[string]*portListener, len(listeners)),
 		moreSpecific: map[string][]string{},
 	}
 	for i := range listeners {
@@ -510,7 +510,7 @@ func newPortHostnames(listeners []sniListener) *portHostnames {
 
 // owner returns the listener the hostname belongs to: the one with the most
 // specific hostname that covers it, or nil if none does.
-func (p *portHostnames) owner(hostname string) *sniListener {
+func (p *portHostnames) owner(hostname string) *portListener {
 	for h, ok := hostname, true; ok; h, ok = lessSpecificHostname(h) {
 		if l := p.byHostname[h]; l != nil {
 			return l
@@ -526,6 +526,19 @@ func (p *portHostnames) ownedByMoreSpecificListener(listener ir.Listener, hostna
 	return owner != nil && listenerHostnamePrecedes(listener.Hostname, owner.listener.Hostname)
 }
 
+// ownedHostnames returns the route hostnames of the listener that it serves
+// under listener isolation: those that do not belong to a more specific
+// listener of the port.
+func (p *portHostnames) ownedHostnames(listener ir.Listener, routeHostnames []string) []string {
+	owned := make([]string, 0, len(routeHostnames))
+	for _, hostname := range routeHostnames {
+		if !p.ownedByMoreSpecificListener(listener, hostname) {
+			owned = append(owned, hostname)
+		}
+	}
+	return owned
+}
+
 // lessSpecificHostname returns the next less specific hostname that covers the
 // given one: a.example.com, *.example.com, *.com, then "" for any hostname. It
 // returns false for "", which nothing covers.
@@ -589,7 +602,7 @@ func sniServedByLessSpecificFilterChain(sniDomain string, sniDomains map[string]
 // The rejecting filter chain's tcp_proxy points at the blackhole cluster, which
 // is never materialized. A hostname that no filter chain would serve needs
 // nothing: Envoy closes connections that match no filter chain.
-func rej
```

**File**: `pkg/kgateway/translator/listener/gateway_listener_translator_internal_test.go` (modified, +7/-3)
```diff
@@ -20,7 +20,7 @@ import (
 	"github.com/kgateway-dev/kgateway/v2/pkg/reports"
 )
 
-func TestFilterHTTPListenerIsolationHostnames(t *testing.T) {
+func TestPortHostnamesOwnedHostnames(t *testing.T) {
 	tests := []struct {
 		name             string
 		currentHostname  *gwv1.Hostname
@@ -135,9 +135,13 @@ func TestFilterHTTPListenerIsolationHostnames(t *testing.T) {
 				parents = append(parents, listenerIsolationParent(fmt.Sprintf("sibling-%d", i), hostname))
 			}
 
-			got := filterHTTPListenerIsolationHostnames(current, parents, tt.inputHostnames)
+			listeners := make([]portListener, 0, len(parents))
+			for _, parent := range parents {
+				listeners = append(listeners, portListener{name: parent.gatewayListenerName, listener: parent.gatewayListener})
+			}
+			got := newPortHostnames(listeners).ownedHostnames(current.gatewayListener, tt.inputHostnames)
 			if diff := cmp.Diff(tt.wantHostnames, got); diff != "" {
-				t.Fatalf("filterHTTPListenerIsolationHostnames() mismatch (-want +got):\n%s", diff)
+				t.Fatalf("ownedHostnames() mismatch (-want +got):\n%s", diff)
 			}
 		})
 	}
```

**File**: `pkg/kgateway/translator/listener/http_listener_isolation_test.go` (added, +74/-0)
```diff
@@ -0,0 +1,74 @@
+package listener
+
+import (
+	"context"
+	"testing"
+
+	"github.com/stretchr/testify/assert"
+	"github.com/stretchr/testify/require"
+	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
+	gwv1 "sigs.k8s.io/gateway-api/apis/v1"
+
+	"github.com/kgateway-dev/kgateway/v2/pkg/kgateway/query"
+	"github.com/kgateway-dev/kgateway/v2/pkg/pluginsdk/ir"
+	"github.com/kgateway-dev/kgateway/v2/pkg/reports"
+)
+
+// TestHTTPVirtualHostBelongsToOwningListener checks that each virtual host of a shared HTTP port
+// reports to the listener that owns its hostname, in whichever order the listeners are declared.
+func TestHTTPVirtualHostBelongsToOwningListener(t *testing.T) {
+	type httpTestListener struct {
+		name, hostname string
+		routeHostnames []string
+	}
+	listeners := []httpTestListener{
+		{name: "fallback", routeHostnames: []string{"other.org"}},
+		{name: "wildcard", hostname: "*.example.com", routeHostnames: []string{"b.example.com"}},
+		// A single-letter label makes the hostname as long as the wildcard that covers it.
+		{name: "exact", hostname: "a.example.com", routeHostnames: []string{"a.example.com"}},
+		{name: "narrow-wildcard", hostname: "*.b.example.com", routeHostnames: []string{"x.b.example.com"}},
+	}
+	wantListener := map[string]string{
+		"other.org":       "fallback",
+		"b.example.com":   "wildcard",
+		"a.example.com":   "exact",
+		"x.b.example.com": "narrow-wildcard",
+	}
+
+	translate := func(t *testing.T, listeners []httpTestListener) ir.HttpFilterChainIR {
+		t.Helper()
+		reportMap := reports.NewReportMap()
+		reporter := reports.NewReporter(&reportMap)
+		gw := &gwv1.Gateway{ObjectMeta: metav1.ObjectMeta{Namespace: "default", Name: "gw"}}
+		ml := &MergedListeners{}
+		for _, l := range listeners {
+			listener := listenerIsolationParent(l.name, nil).gatewayListener
+			if l.hostname != "" {
+				listener.Hostname = listenerIsolationHostname(l.hostname)
+			}
+			listener.Protocol = gwv1.HTTPProtocolType
+			listener.Port = 80
+			listener.Parent = gw
+			routes := []*query.RouteInfo{listenerIsolationRouteInfo(l.routeHostnames)}
+			require.NoError(t, ml.AppendListener(listener, routes, reporter.Gateway(gw).ListenerName(l.name)), "listener %s should be appended", l.name)
+		}
+		translated := ml.translateListeners(nil, context.Background(), nil, reporter)
+		require.Len(t, translated, 1, "listeners on one port should merge")
+		require.Len(t, translated[0].HttpFilterChain, 1, "HTTP listeners of a port share one filter chain")
+		return translated[0].HttpFilterChain[0]
+	}
+
+	orders := map[string][]httpTestListener{
+		"as declared": listeners,
+		"reversed":    {listeners[3], listeners[2], listeners[1], listeners[0]},
+	}
+	for name, order := range orders {
+		t.Run(name, func(t *testing.T) {
+			got := map[string]string{}
+			for _, vhost := range translate(t, order).Vhosts {
+				got[vhost.Hostname] = string(vhost.ParentRef.Name)
+			}
+			assert.Equal(t, wantListener, got, "listener of each virtual host")
+		})
+	}
+}
```

**File**: `pkg/kgateway/translator/listener/port_hostnames_test.go` (modified, +5/-5)
```diff
@@ -33,18 +33,18 @@ func TestLessSpecificHostname(t *testing.T) {
 }
 
 func TestPortHostnames(t *testing.T) {
-	sniTestListeners := func(hostnames ...string) []sniListener {
-		var listeners []sniListener
+	portTestListeners := func(hostnames ...string) []portListener {
+		var listeners []portListener
 		for _, hostname := range hostnames {
 			l := ir.Listener{Listener: gwv1.Listener{Name: gwv1.SectionName(hostname)}}
 			if hostname != "" {
 				l.Hostname = new(gwv1.Hostname(hostname))
 			}
-			listeners = append(listeners, sniListener{name: "listener " + hostname, listener: l})
+			listeners = append(listeners, portListener{name: "listener " + hostname, listener: l})
 		}
 		return listeners
 	}
-	listeners := sniTestListeners("", "*.example.com", "a.example.com", "*.b.example.com", "other.org")
+	listeners := portTestListeners("", "*.example.com", "a.example.com", "*.b.example.com", "other.org")
 	hostnames := newPortHostnames(listeners)
 
 	owners := map[string]string{
@@ -67,7 +67,7 @@ func TestPortHostnames(t *testing.T) {
 			assert.Equal(t, "listener "+want, owner.name, "owner of %q", hostname)
 		}
 	}
-	assert.Nil(t, newPortHostnames(sniTestListeners("*.example.com")).owner("other.org"), "no listener covers the hostname")
+	assert.Nil(t, newPortHostnames(portTestListeners("*.example.com")).owner("other.org"), "no listener covers the hostname")
 
 	// The hostnames each listener answers 421 Misdirected Request for.
 	assert.Equal(t, map[string][]string{
```

---

### Incident Patch 2: `aefabef9` (2026-12-10)
**Commit Message**: fix(trafficpolicy): run OIDC discovery off the GatewayExtension queue (#15132)

Signed-off-by: omar <[REDACTED_EMAIL]>

**File**: `pkg/kgateway/extensions2/plugins/trafficpolicy/gateway_extension.go` (modified, +4/-5)
```diff
@@ -131,18 +131,17 @@ func TranslateGatewayExtensionBuilder(
 	commoncol *collections.CommonCollections,
 ) func(krtctx krt.HandlerContext, gExt ir.GatewayExtension) *TrafficPolicyGatewayExtensionIR {
 	oidcDiscoverer := newOIDCProviderConfigDiscoverer(
-		commoncol.GatewayExtensions.List,
-		commoncol.KrtOpts.ToOptions("OIDCDiscoveryTrigger")...,
+		newOIDCDiscoveryTargets(commoncol, commoncol.KrtOpts.ToOptions("OIDCDiscoveryTargets")...),
+		commoncol.KrtOpts.ToOptions("OIDCDiscoveryStates")...,
 	)
 	go oidcDiscoverer.run(ctx)
 
-	return gatewayExtensionBuilder(ctx, commoncol, oidcDiscoverer)
+	return gatewayExtensionBuilder(commoncol, oidcDiscoverer)
 }
 
 // gatewayExtensionBuilder is split out of TranslateGatewayExtensionBuilder so that tests can
 // supply a discoverer with shorter refresh intervals than the production defaults.
 func gatewayExtensionBuilder(
-	ctx context.Context,
 	commoncol *collections.CommonCollections,
 	oidcDiscoverer *oidcProviderConfigDiscoverer,
 ) func(krtctx krt.HandlerContext, gExt ir.GatewayExtension) *TrafficPolicyGatewayExtensionIR {
@@ -245,7 +244,7 @@ func gatewayExtensionBuilder(
 			p.Jwt = buildCompositeJwtFilter(jwtConfig)
 
 		case gExt.OAuth2 != nil:
-			out, err := buildOAuth2ProviderConfig(ctx, krtctx, &gExt, commoncol.BackendIndex, commoncol.Secrets, oidcDiscoverer)
+			out, err := buildOAuth2ProviderConfig(krtctx, &gExt, commoncol.BackendIndex, commoncol.Secrets, oidcDiscoverer)
 			if err != nil {
 				p.Err = fmt.Errorf("error building OAuth2 config: %w", err)
 				return p
```

**File**: `pkg/kgateway/extensions2/plugins/trafficpolicy/oauth2.go` (modified, +31/-23)
```diff
@@ -1,7 +1,6 @@
 package trafficpolicy
 
 import (
-	"context"
 	"errors"
 	"fmt"
 	"slices"
@@ -152,8 +151,22 @@ func upstreamTLSValidationForBackend(backend *ir.BackendObjectIR) (*ir.UpstreamT
 	return provider.UpstreamTLSValidation(), nil
 }
 
+// resolveOAuth2Backend resolves the backend of an OAuth2 extension, for its token endpoint
+// cluster and for the trust material discovery validates its issuer with.
+func resolveOAuth2Backend(
+	krtctx krt.HandlerContext,
+	backends *krtcollections.BackendIndex,
+	ext ir.GatewayExtension,
+) (*ir.BackendObjectIR, error) {
+	ref := ext.OAuth2.BackendRef.BackendObjectReference
+	backend, err := backends.GetBackendFromRef(krtctx, ext.ObjectSource, ref)
+	if err != nil || backend == nil {
+		return nil, fmt.Errorf("error resolving oauth2 backend %v: %w", ref, err)
+	}
+	return backend, nil
+}
+
 func buildOAuth2ProviderConfig(
-	ctx context.Context,
 	krtctx krt.HandlerContext,
 	ext *ir.GatewayExtension,
 	backends *krtcollections.BackendIndex,
@@ -170,35 +183,30 @@ func buildOAuth2ProviderConfig(
 		jwksURI = ptr.Deref(in.JWT.JWKSURI, "").String()
 	}
 
-	// Resolve the backend before discovering, so discovery can trust the CA of its
-	// BackendTLSPolicy.
-	backend, err := backends.GetBackendFromRef(krtctx, ext.ObjectSource, in.BackendRef.BackendObjectReference)
-	if err != nil || backend == nil {
-		// Release the entry the previous translation bound; the backend is a tracked krt
-		// input, so its appearance re-runs this transform and binds afresh.
-		discoverer.unbind(ext.ResourceName())
-		return nil, fmt.Errorf("error resolving oauth2 backend %v: %w", in.BackendRef.BackendObjectReference, err)
+	backend, err := resolveOAuth2Backend(krtctx, backends, *ext)
+	if err != nil {
+		return nil, err
 	}
 
-	// Only discover if we need to, i.e. when the issuer is set and at least one endpoint is
+	// Only use discovery if we need to, i.e. when the issuer is set and at least one endpoint is
 	// left for the well-known document to supply.
 	if oidcDiscoveryRequired(in) {
-		// Register a dependency on the discovery cache before fetching, so this extension
-		// is re-translated when the discovered config changes. This is what un-latches a
-		// discovery failure: the provider is not a Kubernetes resource, so without it a
-		// provider that was down at startup would keep this extension (and every
-		// TrafficPolicy referencing it) rejected until the control plane restarted.
-		discoverer.markDependant(krtctx)
-		tlsValidation, err := upstreamTLSValidationForBackend(backend)
+		target, err := resolveDiscoveryTarget(*ext, backend)
 		if err != nil {
-			// Same as above: the policy is a tracked input, so fixing it rebinds.
-			discoverer.unbind(ext.ResourceName())
 			return nil, err
 		}
-		openidCfg, err := discoverer.get(ctx, ext.ResourceName(), *in.IssuerURI, tlsValidation)
-		if err != nil {
-			return nil, err
+		// Discovery runs off this queue: state is what it published for this extension, and the
+		// extension is re-translated whenever that changes, including when a provider that was
+		// down recovers. Until there is a state it accepts, which includes the moment after the
+		// issuer was edited, the extension reports the issuer it names pending.
+		state := discoverer.state(krtctx, ext.ResourceName())
+		if !target.accepts(state) {
+			return nil, pendingDiscoveryErr(target.discoveryURL, "")
+		}
+		if state.err != nil {
+			return nil, state.err
 		}
+		openidCfg := state.cfg
 		if tokenEndpoint == "" {
 			tokenEndpoint = openidCfg.TokenEndpoint
 		}
```

**File**: `pkg/kgateway/extensions2/plugins/trafficpolicy/oidc.go` (modified, +563/-309)
```diff
@@ -9,20 +9,18 @@ import (
 	"encoding/json"
 	"errors"
 	"fmt"
+	"net"
 	"net/http"
 	"net/url"
-	"slices"
 	"sync"
 	"time"
 
 	"github.com/avast/retry-go/v4"
-	"golang.org/x/sync/errgroup"
-	"golang.org/x/sync/singleflight"
 	"istio.io/istio/pkg/kube/krt"
-	"k8s.io/apimachinery/pkg/util/sets"
 	"k8s.io/utils/ptr"
 
 	kgwv1a1 "github.com/kgateway-dev/kgateway/v2/api/v1alpha1/kgateway"
+	"github.com/kgateway-dev/kgateway/v2/pkg/pluginsdk/collections"
 	"github.com/kgateway-dev/kgateway/v2/pkg/pluginsdk/ir"
 )
 
@@ -47,21 +45,34 @@ const (
 	// oidcDiscoveryHTTPTimeout bounds a single discovery request.
 	oidcDiscoveryHTTPTimeout = 30 * time.Second
 
-	// foregroundDiscoveryTimeout bounds discovery performed from a krt transform, which blocks
-	// the event loop and therefore translation of everything downstream of GatewayExtensions.
-	// It is deliberately tight: the background refresh loop retries, so giving up quickly costs
-	// only a short-lived error on the policy rather than a lost configuration.
-	foregroundDiscoveryTimeout = 10 * time.Second
+	// firstDiscoveryTimeout bounds the first discovery of an issuer, and the wait at startup for
+	// the issuers of the initial state. Until a first discovery completes, the extensions naming
+	// that issuer carry a pending error, so it is deliberately tight: the
+	// refresh loop retries a failure, so giving up quickly costs only a short-lived error on
+	// the policy rather than a lost configuration.
+	firstDiscoveryTimeout = 10 * time.Second
 
-	// backgroundDiscoveryTimeout bounds discovery performed by the refresh loop. It can afford
-	// to be more generous than the foreground budget because it runs off the event loop.
+	// backgroundDiscoveryTimeout bounds a re-discovery by the refresh loop. It can afford to be
+	// more generous than the first-discovery budget, since the cached outcome keeps being
+	// served meanwhile.
 	backgroundDiscoveryTimeout = 30 * time.Second
 
-	// backgroundDiscoveryConcurrency bounds how many issuers the refresh loop re-discovers at
-	// once, so recovery latency does not scale with the number of unreachable providers.
-	backgroundDiscoveryConcurrency = 4
+	// maxDiscoveriesInFlight bounds the discoveries, first or refresh, running at once.
+	maxDiscoveriesInFlight = 16
+
+	// maxDiscoveriesInFlightPerNamespace bounds the discoveries running at once on behalf of
+	// the GatewayExtensions of one namespace. The issuer URI is arbitrary user input, so
+	// without it whoever can write GatewayExtensions in one namespace decides how many
+	// connections the controller holds open, and can take every slot of
+	// maxDiscoveriesInFlight from the other namespaces.
+	maxDiscoveriesInFlightPerNamespace = 4
 )
 
+// errOIDCDiscoveryPending is the error of an extension whose issuer has no discovered outcome
+// yet: its first discovery is in flight, or is waiting for a discovery slot. It is transient:
+// the outcome is published as soon as the discovery completes.
+var errOIDCDiscoveryPending = errors.New("OpenID provider config discovery pending")
+
 // discoveryKey identifies a cache entry: an issuer plus the trust material used to reach it,
 // so a config discovered under one CA is never served for another.
 type discoveryKey struct {
@@ -70,13 +81,6 @@ type discoveryKey struct {
 	tlsDigest string
 }
 
-func (k discoveryKey) String() string {
-	if k.tlsDigest == "" {
-		return k.issuerURI
-	}
-	return k.issuerURI + "|" + k.tlsDigest
-}
-
 // tlsDigest identifies a trust configuration for cache keying. The system trust store
 // digests to the empty string.
 func tlsDigest(v *ir.UpstreamTLSValidation) string {
@@ -124,7 +128,7 @@ func (c *discoveryClients) get(digest string, v *ir.UpstreamTLSValidation) (*htt
 	if err != nil {
 		return nil, err
 	}
-	// Every client owns its transport, so that retain closing its idle connections cannot
+	// Every client owns its transport, so that drop closing its idle connections cannot
 	// affect anything else sharing http.DefaultTransport.
 	transport := newDiscoveryTransport()
 	transport.TLSClientConfig = tlsCfg
@@ -137,24 +141,51 @@ func (c *discoveryClients) get(digest string, v *ir.UpstreamTLSValidation) (*htt
 }
 
 // newDiscoveryTransport returns a copy of http.DefaultTransport, keeping its proxy and timeout
-// defaults, or a transport with the same proxy behavior if DefaultTransport has been replaced.
+// defaults, or a transport with the same proxy behavior if DefaultTransport has been replaced,
+// whose connections live no longer than the request they were dialed for.
+//
+// http.Transport detaches a dial from its request's cancellation, so that a later request can
+// use the connection, and a TLS handshake with a host that never answers then outlives the
+// discovery that gave up on it by up to TLSHandshakeTimeout. The issuer is user input, so that
+// would let whoever writes GatewayExtensions hold more connections open than they have
+// discovery slots. Dials here follow the
```

**File**: `pkg/kgateway/extensions2/plugins/trafficpolicy/oidc_async_test.go` (added, +926/-0)
```diff
@@ -0,0 +1,926 @@
+package trafficpolicy
+
+import (
+	"encoding/json"
+	"errors"
+	"fmt"
+	"net"
+	"net/http"
+	"net/http/httptest"
+	"sync"
+	"sync/atomic"
+	"testing"
+	"time"
+
+	"github.com/stretchr/testify/require"
+	"istio.io/istio/pkg/kube/controllers"
+	"istio.io/istio/pkg/kube/krt"
+	corev1 "k8s.io/api/core/v1"
+	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
+	"k8s.io/apimachinery/pkg/util/intstr"
+	"sigs.k8s.io/controller-runtime/pkg/client"
+	gwv1 "sigs.k8s.io/gateway-api/apis/v1"
+
+	apisettings "github.com/kgateway-dev/kgateway/v2/api/settings"
+	"github.com/kgateway-dev/kgateway/v2/api/v1alpha1/kgateway"
+	"github.com/kgateway-dev/kgateway/v2/pkg/apiclient"
+	apifake "github.com/kgateway-dev/kgateway/v2/pkg/apiclient/fake"
+	k8splugin "github.com/kgateway-dev/kgateway/v2/pkg/kgateway/extensions2/plugins/kubernetes"
+	"github.com/kgateway-dev/kgateway/v2/pkg/kgateway/wellknown"
+	"github.com/kgateway-dev/kgateway/v2/pkg/pluginsdk/collections"
+	"github.com/kgateway-dev/kgateway/v2/pkg/pluginsdk/ir"
+	"github.com/kgateway-dev/kgateway/v2/pkg/pluginsdk/krtutil"
+)
+
+// silentHost is a host that accepts TCP connections and never answers, so a discovery against
+// it waits for a TLS ServerHello until its context expires. It is the cheapest way for whoever
+// writes a GatewayExtension to hold a discovery open, and any number of distinct issuer URIs
+// can name it by varying the path.
+type silentHost struct {
+	addr string
+	mu   sync.Mutex
+	open int
+	peak int
+}
+
+func newSilentHost(t *testing.T) *silentHost {
+	t.Helper()
+	listener, err := net.Listen("tcp", "127.0.0.1:0")
+	require.NoError(t, err)
+	h := &silentHost{addr: listener.Addr().String()}
+	var conns []net.Conn
+	go func() {
+		for {
+			conn, err := listener.Accept()
+			if err != nil {
+				return
+			}
+			h.mu.Lock()
+			h.open++
+			h.peak = max(h.peak, h.open)
+			conns = append(conns, conn)
+			h.mu.Unlock()
+			go func() {
+				// Drain until the client gives up and closes its end: the first read returns
+				// as soon as its ClientHello arrives, while it still holds the connection.
+				buf := make([]byte, 1<<16)
+				for {
+					if _, err := conn.Read(buf); err != nil {
+						break
+					}
+				}
+				h.mu.Lock()
+				h.open--
+				h.mu.Unlock()
+			}()
+		}
+	}()
+	t.Cleanup(func() {
+		listener.Close()
+		h.mu.Lock()
+		defer h.mu.Unlock()
+		for _, conn := range conns {
+			conn.Close()
+		}
+	})
+	return h
+}
+
+func (h *silentHost) issuer(i int) string {
+	return fmt.Sprintf("https://%s/issuer-%d", h.addr, i)
+}
+
+// peakConnections is the most connections the host has held open at once.
+func (h *silentHost) peakConnections() int {
+	h.mu.Lock()
+	defer h.mu.Unlock()
+	return h.peak
+}
+
+func newHealthyIssuer(t *testing.T, tokenEndpoint string) (*httptest.Server, *atomic.Int64) {
+	t.Helper()
+	var requests atomic.Int64
+	server := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, req *http.Request) {
+		requests.Add(1)
+		w.Header().Set("Content-Type", "application/json")
+		json.NewEncoder(w).Encode(oidcProviderConfig{
+			TokenEndpoint:         tokenEndpoint,
+			AuthorizationEndpoint: "https://example.com/auth",
+		})
+	}))
+	t.Cleanup(server.Close)
+	return server, &requests
+}
+
+// gatedIssuer is an issuer whose n-th discovery request (from 0) is answered only once
+// release(n) is called.
+type gatedIssuer struct {
+	*httptest.Server
+	mu       sync.Mutex
+	gates    map[int]chan struct{}
+	requests atomic.Int64
+}
+
+func newGatedIssuer(t *testing.T, tokenEndpoint string) *gatedIssuer {
+	t.Helper()
+	g := &gatedIssuer{gates: map[int]chan struct{}{}}
+	g.Server = httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, req *http.Request) {
+		<-g.gate(int(g.requests.Add(1) - 1))
+		w.Header().Set("Content-Type", "application/json")
+		json.NewEncoder(w).Encode(oidcProviderConfig{
+			TokenEndpoint:         tokenEndpoint,
+			AuthorizationEndpoint: "https://example.com/auth",
+		})
+	}))
+	t.Cleanup(g.Close)
+	// Runs first: Close waits for the handlers, so release any still held.
+	t.Cleanup(func() {
+		g.mu.Lock()
+		defer g.mu.Unlock()
+		for n, gate := range g.gates {
+			select {
+			case <-gate:
+			default:
+				close(g.gates[n])
+			}
+		}
+	})
+	return g
+}
+
+func (g *gatedIssuer) gate(n int) chan struct{} {
+	g.mu.Lock()
+	defer g.mu.Unlock()
+	if g.gates[n] == nil {
+		g.gates[n] = make(chan struct{})
+	}
+	return g.gates[n]
+}
+
+func (g *gatedIssuer) release(n int) {
+	close(g.gate(n))
+}
+
+func extSource(namespace string, i int) ir.ObjectSource {
+	return ir.ObjectSource{Namespace: namespace, Name: fmt.Sprintf("ext-%d", i)}
+}
+
+// oidcHarness is a GatewayExtension collection built from the real collections, with the
+// discoverer wired in as TranslateGatewayExtensionBuilder wires it.
+type oidcHarness struct {
+	client     apiclient.Client
+	discoverer *oidcProviderConfigDiscoverer
+	extensions krt.Collection[TrafficPolicyGatewayExtensionIR]
+}
+
+func oauth2Exte
```

**File**: `pkg/kgateway/extensions2/plugins/trafficpolicy/oidc_recompute_test.go` (modified, +48/-217)
```diff
@@ -10,39 +10,15 @@ import (
 	"time"
 
 	"github.com/stretchr/testify/require"
-	"istio.io/istio/pkg/kube/krt"
-	corev1 "k8s.io/api/core/v1"
-	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
-	"k8s.io/apimachinery/pkg/util/intstr"
-	gwv1 "sigs.k8s.io/gateway-api/apis/v1"
-
-	apisettings "github.com/kgateway-dev/kgateway/v2/api/settings"
-	"github.com/kgateway-dev/kgateway/v2/api/v1alpha1/kgateway"
-	apifake "github.com/kgateway-dev/kgateway/v2/pkg/apiclient/fake"
-	k8splugin "github.com/kgateway-dev/kgateway/v2/pkg/kgateway/extensions2/plugins/kubernetes"
-	"github.com/kgateway-dev/kgateway/v2/pkg/kgateway/wellknown"
-	"github.com/kgateway-dev/kgateway/v2/pkg/pluginsdk/collections"
-	"github.com/kgateway-dev/kgateway/v2/pkg/pluginsdk/krtutil"
 )
 
-// TestGatewayExtensionRecoversFromOIDCDiscoveryFailure is the regression test for
-// https://github.com/kgateway-dev/kgateway/issues/14497. It drives the real krt collection
-// built from TranslateGatewayExtensionBuilder, so it covers the mechanism the fix depends on
-// end to end: the transform registering as a dependant of the discovery trigger (including on
-// the error path), the background loop re-discovering, and the resulting recomputation clearing
-// TrafficPolicyGatewayExtensionIR.Err.
-//
-// Unlike the discoverer-level tests, this fails if markDependant is dropped from
-// buildOAuth2ProviderConfig or moved after the get() error return.
-func TestGatewayExtensionRecoversFromOIDCDiscoveryFailure(t *testing.T) {
-	ctx := t.Context()
-
-	// Serve the 521 from the issue report until the test marks the provider healthy, mirroring
-	// an IdP that is still starting up while the control plane translates.
-	var healthy atomic.Bool
-	var requestCount atomic.Int64
-	idp := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, req *http.Request) {
-		requestCount.Add(1)
+// flakyIssuer is an issuer that answers 521, as an IdP still starting up does, until healthy is
+// set.
+func flakyIssuer(t *testing.T, healthy *atomic.Bool) (*httptest.Server, *atomic.Int64) {
+	t.Helper()
+	var requests atomic.Int64
+	server := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, req *http.Request) {
+		requests.Add(1)
 		if !healthy.Load() {
 			w.WriteHeader(521)
 			return
@@ -53,78 +29,25 @@ func TestGatewayExtensionRecoversFromOIDCDiscoveryFailure(t *testing.T) {
 			AuthorizationEndpoint: "https://idp.example.com/auth",
 		})
 	}))
-	defer idp.Close()
-
-	gwExt := &kgateway.GatewayExtension{
-		ObjectMeta: metav1.ObjectMeta{Name: "dex-auth", Namespace: "default"},
-		Spec: kgateway.GatewayExtensionSpec{
-			OAuth2: &kgateway.OAuth2Provider{
-				IssuerURI:  new(idp.URL),
-				LogoutPath: "/logout",
-				BackendRef: gwv1.BackendRef{
-					BackendObjectReference: gwv1.BackendObjectReference{
-						Kind: new(gwv1.Kind("Service")),
-						Name: "dex",
-						Port: new(gwv1.PortNumber(80)),
-					},
-				},
-				Credentials: kgateway.OAuth2Credentials{
-					ClientID:        "kgateway",
-					ClientSecretRef: corev1.LocalObjectReference{Name: "dex-client-secret"},
-				},
-			},
-		},
-	}
-
-	fakeClient := apifake.NewClient(t,
-		gwExt,
-		&corev1.Service{
-			ObjectMeta: metav1.ObjectMeta{Name: "dex", Namespace: "default"},
-			Spec: corev1.ServiceSpec{
-				Ports: []corev1.ServicePort{{Port: 80, TargetPort: intstr.FromInt32(80)}},
-			},
-		},
-		&corev1.Secret{
-			ObjectMeta: metav1.ObjectMeta{Name: "dex-client-secret", Namespace: "default"},
-			Data:       map[string][]byte{clientSecretKey: []byte("shhh")},
-		},
-		&corev1.Secret{
-			ObjectMeta: metav1.ObjectMeta{
-				Name:      wellknown.OAuth2HMACSecret.Name,
-				Namespace: wellknown.OAuth2HMACSecret.Namespace,
-			},
-			Data: map[string][]byte{wellknown.OAuth2HMACSecretKey: []byte("hmac")},
-		},
-	)
-
-	settings := apisettings.Settings{}
-	krtopts := krtutil.NewKrtOptions(ctx.Done(), nil)
-	commoncol, err := collections.NewCommonCollections(
-		ctx, krtopts, fakeClient, wellknown.DefaultGatewayControllerName, settings,
-	)
-	require.NoError(t, err)
-	// The kubernetes plugin contributes Service-backed Backends, which the OAuth2 backendRef
-	// above resolves against.
-	commoncol.InitPlugins(ctx, k8splugin.NewPlugin(ctx, commoncol), settings)
-
-	// Build the discoverer exactly as TranslateGatewayExtensionBuilder does, but with short
-	// intervals so the test does not wait out the production 30s retry floor.
-	discoverer := newOIDCProviderConfigDiscoverer(commoncol.GatewayExtensions.List)
-	discoverer.cacheRefreshInterval = 200 * time.Millisecond
-	discoverer.failureRetryInterval = 20 * time.Millisecond
-	go discoverer.run(ctx)
-
-	extensions := krt.NewCollection(commoncol.GatewayExtensions, gatewayExtensionBuilder(ctx, commoncol, discoverer))
-
-	fakeClient.RunAndWait(ctx.Done())
-	require.Eventually(t, func() bool {
-		return commoncol.HasSynced() && commoncol.BackendIndex.HasSynced() && extensions.HasSynced()
-	}, 10*time.Second, 50*time.Millisecond, "collections should sync")
+	t
```

**File**: `pkg/kgateway/extensions2/plugins/trafficpolicy/oidc_test.go` (modified, +440/-279)
```diff
@@ -12,41 +12,184 @@ import (
 	"time"
 
 	"github.com/stretchr/testify/require"
-	"k8s.io/apimachinery/pkg/util/sets"
+	"istio.io/istio/pkg/kube/krt"
 	"k8s.io/utils/ptr"
 
 	kgwv1a1 "github.com/kgateway-dev/kgateway/v2/api/v1alpha1/kgateway"
 	"github.com/kgateway-dev/kgateway/v2/pkg/pluginsdk/ir"
 )
 
-// testExtensionSource identifies the GatewayExtension the tests discover as. Cache liveness
-// is consumer-aware, so a discoverer only retains entries a live extension is bound to.
+// testExtensionSource identifies the GatewayExtension the tests discover as.
 var testExtensionSource = ir.ObjectSource{Namespace: "ns", Name: "ext"}
 
-// testExtName is that extension's identity, derived the same way get() and the live set
-// derive it so the two cannot disagree on the binding key.
-var testExtName = testExtensionSource.ResourceName()
+// testDiscoverer is a started discoverer whose targets the test sets directly, standing in for
+// the targets collection the GatewayExtensions produce.
+type testDiscoverer struct {
+	*oidcProviderConfigDiscoverer
+	targets krt.StaticCollection[discoveryTarget]
+	// ctx is the context the discoverer was started with.
+	ctx context.Context
+	// updates counts the state updates published, which is what re-translates extensions.
+	updates atomic.Int64
+}
+
+// newTestDiscoverer returns a started discoverer with short intervals, so refresh behavior is
+// observable in tests. Nothing refreshes unless the test calls refreshSync or refreshLoop.
+func newTestDiscoverer(t *testing.T) *testDiscoverer {
+	return newTestDiscovererWithContext(t, t.Context())
+}
+
+func newTestDiscovererWithContext(t *testing.T, ctx context.Context) *testDiscoverer {
+	t.Helper()
+	targets := krt.NewMutableCollection[discoveryTarget](nil, nil)
+	d := &testDiscoverer{
+		oidcProviderConfigDiscoverer: newOIDCProviderConfigDiscoverer(targets.AsCollection()),
+		targets:                      targets,
+		ctx:                          ctx,
+	}
+	d.cacheRefreshInterval = 50 * time.Millisecond
+	d.failureRetryInterval = 20 * time.Millisecond
+	d.states.AsCollection().Register(func(ev krt.Event[oidcDiscoveryState]) {
+		if ev.New != nil {
+			d.updates.Add(1)
+		}
+	})
+	require.True(t, d.start(ctx), "discoverer should start")
+	return d
+}
+
+func testKey(issuerURI string, tlsValidation *ir.UpstreamTLSValidation) discoveryKey {
+	return discoveryKey{issuerURI: issuerURI, tlsDigest: tlsDigest(tlsValidation)}
+}
+
+// testTarget is the target of ext reading issuerURI, validated with tlsValidation, as
+// newOIDCDiscoveryTargets resolves it.
+func testTarget(ext ir.ObjectSource, issuerURI string, tlsValidation *ir.UpstreamTLSValidation) discoveryTarget {
+	discoveryURL, err := oidcDiscoveryURL(issuerURI)
+	if err != nil {
+		panic(err)
+	}
+	return discoveryTarget{
+		ext:          ext.ResourceName(),
+		namespace:    ext.Namespace,
+		key:          testKey(issuerURI, tlsValidation),
+		discoveryURL: discoveryURL,
+		tls:          tlsValidation,
+	}
+}
+
+// setTarget points ext at issuerURI, validated with tlsValidation, as a translation of it would.
+func (d *testDiscoverer) setTarget(ext ir.ObjectSource, issuerURI string, tlsValidation *ir.UpstreamTLSValidation) {
+	d.targets.UpdateObject(testTarget(ext, issuerURI, tlsValidation))
+}
+
+// refreshOnce runs a refresh pass under the discoverer's context.
+func (d *testDiscoverer) refreshOnce() {
+	d.oidcProviderConfigDiscoverer.refreshOnce(d.ctx)
+}
+
+// dropTarget records that ext no longer relies on discovery, or is gone.
+func (d *testDiscoverer) dropTarget(ext ir.ObjectSource) {
+	d.targets.DeleteObject(ext.ResourceName())
+}
 
-// testExtension returns a GatewayExtension named testExtName that relies on discovery from
-// issuerURI, which is what makes the refresh loop treat its cache entry as live.
-func testExtension(issuerURI string) ir.GatewayExtension {
-	return ir.GatewayExtension{
-		ObjectSource: testExtensionSource,
-		OAuth2:       &kgwv1a1.OAuth2Provider{IssuerURI: &issuerURI},
+func (d *testDiscoverer) stateOf(ext ir.ObjectSource) *oidcDiscoveryState {
+	return d.states.GetKey(ext.ResourceName())
+}
+
+// load returns a copy of the cached entry at key.
+func (d *testDiscoverer) load(key discoveryKey) (discoveryEntry, bool) {
+	d.mu.Lock()
+	defer d.mu.Unlock()
+	e, ok := d.entries[key]
+	if !ok {
+		return discoveryEntry{}, false
 	}
+	return *e, true
 }
 
-// newTestDiscoverer returns a discoverer whose refresh loop considers an extension per given
-// issuer URI live, with short intervals so refresh behavior is observable in tests.
-func newTestDiscoverer(issuerURIs ...string) *oidcProviderConfigDiscoverer {
-	exts := make([]ir.GatewayExtension, 0, len(issuerURIs))
-	for _, issuerURI := range issuerURIs {
-		exts = append(exts, testExtension(issuerURI))
+// expire makes the entries at keys due for a refresh.
+func (d *testDiscoverer) expire(keys ...discoveryKey) {
+	d.mu.Lock()
+	defer d.mu.Unlock()
+	for _, key := range keys {
+		d.entries[
```

**File**: `pkg/kgateway/extensions2/plugins/trafficpolicy/oidc_tls_test.go` (modified, +46/-171)
```diff
@@ -1,7 +1,6 @@
 package trafficpolicy
 
 import (
-	"context"
 	"crypto/ecdsa"
 	"crypto/elliptic"
 	"crypto/rand"
@@ -112,9 +111,9 @@ func TestOIDCDiscoveryHonorsBackendCA(t *testing.T) {
 	for _, tt := range tests {
 		t.Run(tt.name, func(t *testing.T) {
 			r := require.New(t)
-			o := newTestDiscoverer(issuer)
+			o := newTestDiscoverer(t)
 
-			cfg, err := o.get(context.Background(), testExtName, issuer, tt.validation)
+			cfg, err := discoverSync(t, o, testExtensionSource, issuer, tt.validation)
 			if tt.expectError {
 				r.Error(err)
 				r.Nil(cfg)
@@ -144,12 +143,12 @@ func TestOIDCDiscoveryAuthenticatesTheIssuerURLHost(t *testing.T) {
 	issuerByName := strings.Replace(server.URL, "127.0.0.1", "localhost", 1)
 	r.NotEqual(issuerByIP, issuerByName, "test server should be addressed by IP")
 
-	cfg, err := newTestDiscoverer(issuerByIP).get(context.Background(), testExtName, issuerByIP,
+	cfg, err := discoverSync(t, newTestDiscoverer(t), testExtensionSource, issuerByIP,
 		&ir.UpstreamTLSValidation{CAPEM: caPEM})
 	r.NoError(err, "the issuer URL's host is covered by the certificate")
 	r.NotNil(cfg)
 
-	_, err = newTestDiscoverer(issuerByName).get(context.Background(), testExtName, issuerByName,
+	_, err = discoverSync(t, newTestDiscoverer(t), testExtensionSource, issuerByName,
 		&ir.UpstreamTLSValidation{CAPEM: caPEM})
 	r.Error(err, "a host the certificate does not carry must fail even with the right CA")
 	r.Contains(err.Error(), "certificate is valid for")
@@ -185,26 +184,28 @@ func TestOIDCDiscoveryCacheKeyedByTrustMaterial(t *testing.T) {
 
 	server, caPEM, requests := newTLSDiscoveryServer(t)
 	issuer := server.URL
-	o := newTestDiscoverer(issuer)
+	o := newTestDiscoverer(t)
+	// A second extension names the same issuer under different trust material.
+	otherSource := ir.ObjectSource{Namespace: "ns", Name: "other-ext"}
 
 	withCA := &ir.UpstreamTLSValidation{CAPEM: caPEM}
 	withExtraRoot := &ir.UpstreamTLSValidation{CAPEM: caPEM + unrelatedCAPEM(t)}
 
-	cfg, err := o.get(context.Background(), testExtName, issuer, withCA)
+	cfg, err := discoverSync(t, o, testExtensionSource, issuer, withCA)
 	r.NoError(err)
 	r.NotNil(cfg)
 	r.Equal(int64(1), atomic.LoadInt64(requests))
 
-	cfg, err = o.get(context.Background(), testExtName, issuer, withExtraRoot)
+	cfg, err = discoverSync(t, o, otherSource, issuer, withExtraRoot)
 	r.NoError(err)
 	r.NotNil(cfg)
 	r.Equal(int64(2), atomic.LoadInt64(requests),
 		"a different trust configuration must discover rather than reuse the cached entry")
 
 	// Both entries are still cached, and each is served from its own slot.
-	_, err = o.get(context.Background(), testExtName, issuer, withCA)
+	_, err = discoverSync(t, o, testExtensionSource, issuer, withCA)
 	r.NoError(err)
-	_, err = o.get(context.Background(), testExtName, issuer, withExtraRoot)
+	_, err = discoverSync(t, o, otherSource, issuer, withExtraRoot)
 	r.NoError(err)
 	r.Equal(int64(2), atomic.LoadInt64(requests), "both entries should be served from cache")
 }
@@ -243,231 +244,105 @@ func TestTLSDigestSeparatesDistinctConfigurations(t *testing.T) {
 		tlsDigest(&ir.UpstreamTLSValidation{CAPEM: "ca-a"}), "digest must be stable")
 }
 
-// TestRefreshReleasesRotatedTrustKey asserts that rotating the CA on the issuer's backend
-// stops the entry discovered under the old CA from being polled: the extension rebinds to the
-// new entry, leaving the old one with no consumer.
-func TestRefreshReleasesRotatedTrustKey(t *testing.T) {
+// TestRotatedTrustKeyReleasesEntry asserts that rotating the CA on the issuer's backend
+// drops the entry discovered under the old CA: the extension moves to the new entry, leaving
+// the old one with no reader.
+func TestRotatedTrustKeyReleasesEntry(t *testing.T) {
 	r := require.New(t)
 
 	server, caPEM, _ := newTLSDiscoveryServer(t)
 	issuer := server.URL
-	o := newTestDiscoverer(issuer)
+	o := newTestDiscoverer(t)
 
 	oldCA := &ir.UpstreamTLSValidation{CAPEM: caPEM + unrelatedCAPEM(t)}
 	newCA := &ir.UpstreamTLSValidation{CAPEM: caPEM}
-	oldKey := discoveryKey{issuerURI: issuer, tlsDigest: tlsDigest(oldCA)}
-	newKey := discoveryKey{issuerURI: issuer, tlsDigest: tlsDigest(newCA)}
+	oldKey := testKey(issuer, oldCA)
+	newKey := testKey(issuer, newCA)
 
-	_, err := o.get(context.Background(), testExtName, issuer, oldCA)
+	_, err := discoverSync(t, o, testExtensionSource, issuer, oldCA)
 	r.NoError(err)
 
 	// The CA rotates: the same extension is translated again under new trust material.
-	_, err = o.get(context.Background(), testExtName, issuer, newCA)
+	_, err = discoverSync(t, o, testExtensionSource, issuer, newCA)
 	r.NoError(err)
 
 	_, cached := o.load(oldKey)
-	r.True(cached, "both entries are cached until a refresh pass runs")
-
-	o.refreshOnce(context.Background())
-
-	_, cached = o.load(oldKey)
 	r.False(cached, "the entry the rotation released should be pruned")
 	_, cached = o.load(newKey)
 	r.True(cached, "the entry the extension is bound to must survive the prun
```

#### Recent Merged Pull Requests:
- **PR #15205** (2026-12-10): [2.4](chore) bump go to 1.26.12 (@sheidkamp)
- **PR #15204** (2026-12-09): [2.5](chore) bump Go to 1.27.5 (@sheidkamp)
- **PR #15203** (2026-12-09): (chore) Bump Go 1.27.5 (@sheidkamp)
- **PR #15200** (2026-12-10): [2.4] fix(listener): give each hostname of a shared port to the listener that owns it (#15158) (@puertomontt)
- **PR #15199** (2026-12-10): [2.5] fix(listener): give each hostname of a shared port to the listener that owns it (#15158) (@puertomontt)
- **PR #15196** (2026-12-09): [2.4] CVE bumps with sandwich plugin change (@sheidkamp)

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

## X. listener): resolve plain HTTP listener isolation with the port hostname index

**RULE**:
When implementing operations in `pkg/kgateway/translator/listener/gateway_listener_translator.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in kgateway-dev/kgateway. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `263f5e4f`: listener): resolve plain HTTP listener isolation with the port hostname index. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `pkg/kgateway/translator/listener/gateway_listener_translator.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
	merged.sniListeners = append(merged.sniListeners, portListener{name: mfc.gatewayListenerName, listener: listener})
	merged.sniListeners = append(merged.sniListeners, portListener{
// portListener is a Gateway listener of a port that it shares with other
// listeners by hostname: the HTTP listeners of a port, or its HTTPS and TLS
// listeners.
type portListener struct {
func (l portListener) hostname() string {
// portHostnames indexes the Gateway listeners that share a port by hostname,
// to answer which listener a hostname belongs to under listener
	byHostname map[string]*portListener
func newPortHostnames(listeners []portListener) *portHostnames {
		byHostname:   make(map[string]*portListener, len(listeners)),
func (p *portHostnames) owner(hostname string) *portListener {
// ownedHostnames returns the route hostnames of the listener that it serves
// under listener isolation: those that do not belong to a more specific
// listener of the port.
func (p *portHostnames) ownedHostnames(listener ir.Listener, routeHostnames []string) []string {
	owned := make([]string, 0, len(routeHostnames))
	for _, hostname := range routeHostnames {
		if !p.ownedByMoreSpecificListener(listener, hos
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
		attachedPolicies:    listener.AttachedPolicies,
	merged.sniListeners = append(merged.sniListeners, sniListener{name: mfc.gatewayListenerName, listener: listener})
	merged.sniListeners = append(merged.sniListeners, sniListener{
// sniListener is an HTTPS or TLS Gateway listener of a port. Its hostname selects
// its filter chains by SNI.
type sniListener struct {
func (l sniListener) hostname() string {
// portHostnames indexes the HTTPS and TLS Gateway listeners of a port by
// hostname, to answer which listener a hostname belongs to under listener
	byHostname map[string]*sniListener
func newPortHostnames(listeners []sniListener) *portHostnames {
		byHostname:   make(map[string]*sniListener, len(listeners)),
func (p *portHostnames) owner(hostname string) *sniListener {
func rej
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `263f5e4f` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
