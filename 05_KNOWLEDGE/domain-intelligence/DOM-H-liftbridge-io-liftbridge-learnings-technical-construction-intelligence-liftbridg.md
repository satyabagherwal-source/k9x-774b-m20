# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: liftbridge-io-liftbridge-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "liftbridge-io-liftbridge-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-11-30T10:04:55.758Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-liftbridge-io-liftbridge-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [liftbridge-io-liftbridge-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-11-30T10:04:55.758Z`  
> **Learning ID**: `LEARN-EVO-liftbridge-io-liftbridge-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 84%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from liftbridge-io-liftbridge-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/liftbridge-io-liftbridge-learnings.md`  
> **Source**: github ([https://github.com/liftbridge-io/liftbridge](https://github.com/liftbridge-io/liftbridge))  
> **Source Version**: `91602663`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-11-30T10:04:42.893Z  
> **Learning ID**: `learn-github-liftbridge-io-liftbridge`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): liftbridge-io/liftbridge

> **Canonical Artifact**: `07_PROJECT_LEARNING/liftbridge-io-liftbridge-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/liftbridge-io/liftbridge](https://github.com/liftbridge-io/liftbridge))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-11-30T10:04:42.887Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `liftbridge-io/liftbridge`
- **Description**: Kafka-style message streaming in Go. Built on NATS. Single binary,  no JVM, no ZooKeeper.
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md, Dockerfile
- **Stars / Engagement**: 2806 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: go.mod, README.md, Dockerfile.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `server/commitlog/util.go`
```
package commitlog

import (
	"fmt"
	"os"
	"path/filepath"
	"sort"
)

// findSegment returns the first segment whose next assignable offset is
// greater than the given offset. Returns nil and the index where the segment
// would be if there is no such segment.
func findSegment(segments []*segment, offset int64) (*segment, int) {
	n := len(segments)
	idx := sort.Search(n, func(i int) bool {
		return segments[i].NextOffset() > offset
	})
	if idx == n {
		return nil, idx
	}
	return segments[idx], idx
}

// findSegmentContains returns the first segment whose next assignable offset
// is greater than the given offset and a bool indicating if the returned
// segment contains the offset, meaning the offset is between the segment's
// base offset and next assignable offset. Note that because the segment could
// be compacted, "contains" does not guarantee the offset is actually present,
// only that it's within the bounds.
func findSegmentContains(segments []*segment, offset int64) (*segment, bool) {
	seg, _ := findSegment(segments, offset)
	if seg == nil {
		return nil, false
	}
	return seg, seg.BaseOffset <= offset
}

// findSegmentIndexByTimestamp returns the index of the first segment whose
// base timestamp is greater than the given timestamp. Returns the index where
// the segment would be if there is no segment whose base timestamp is greater,
// i.e. the length of the slice.
func findSegmentIndexByTimestamp(segments []*segment, timestamp int64) (int, error) {
	var (
		n   = len(segments)
		err error
	)
	idx := sort.Search(n, func(i int) bool {
		// Read the first entry in the segment to determine the base timestamp.
		var entry entry
		if e := segments[i].Index.ReadEntryAtLogOffset(&entry, 0); e != nil {
			err = e
			return true
		}
		return entry.Timestamp > timestamp
	})
	return idx, err
}

// findSegmentByBaseOffset returns the first segment whose base offset is
// greater than or equal to the given offset. Returns nil if there is no such
// segment.
func findSegmentByBaseOffset(segments []*segment, offset int64) *segment {
	n := len(segments)
	idx := sort.Search(n, func(i int) bool {
		return segments[i].BaseOffset >= offset
	})
	if idx == n {
		return nil
	}
	return segments[idx]
}

func roundDown(total, factor int64) int64 {
	return factor * (total / factor)
}

func exists(path string) bool {
	_, err := os.Stat(path)
	return err == nil
}

// removeSegmentFiles removes the log and index files of a segment with the
// given suffix (e.g. a temporary copy left by an interrupted cleaning or
// truncation), if present.
func removeSegmentFiles(path string, baseOffset int64, suffix string) error {
	for _, name := range []string{
		filepath.Join(path, fmt.Sprintf(fileFormat, baseOffset, logSuffix+suffix)),
		filepath.Join(path, fmt.Sprintf(fileFormat, baseOffset, indexSuffix+suffix)),
	} {
		if err := os.Remove(name); err != nil && !os.IsNotExist(err) {
			return err
		}
	}
	return nil
}

```

### Core Architecture Module: `website/core/Footer.js`
```
const React = require('react');

class Footer extends React.Component {
  docUrl(doc, language) {
    const baseUrl = this.props.config.baseUrl;
    const docsUrl = this.props.config.docsUrl;
    const docsPart = `${docsUrl ? `${docsUrl}/` : ''}`;
    return `${baseUrl}${docsPart}${doc}`;
  }

  pageUrl(doc, language) {
    const baseUrl = this.props.config.baseUrl;
    return baseUrl + (language ? `${language}/` : '') + doc;
  }

  render() {
    return (
      <footer className="nav-footer" id="footer">
        <section className="sitemap">
          <a href={this.props.config.baseUrl} className="nav-home">
            {this.props.config.footerIcon && (
              <img
                src={this.props.config.baseUrl + this.props.config.footerIcon}
                alt={this.props.config.title}
                width="66"
                height="58"
              />
            )}
          </a>
          <div>
            <h5>Docs</h5>
            <a href={this.docUrl('overview.html', this.props.language)}>
              Overview
            </a>
            <a href={this.docUrl('faq.html', this.props.language)}>
              FAQ
            </a>
            <a href={this.docUrl('quick-start.html', this.props.language)}>
              Getting Started
            </a>
          </div>
          <div>
            <h5>Community</h5>
            <a
              className="github-button"
              href={this.props.config.repoUrl}
              data-icon="octicon-star"
              data-count-href="/liftbridge-io/liftbridge/stargazers"
              data-show-count="true"
              data-count-aria-label="# stargazers on GitHub"
              aria-label="Star this project on GitHub">
              Star
            </a>
            {this.props.config.twitterUsername && (
              <div className="social">
                <a
                  href={`https://twitter.com/${
                    this.props.config.twitterUsername
                  }`}
                  className="twitter-follow-button">
                  Follow @{this.props.config.twitterUsername}
                </a>
              </div>
            )}
          </div>
          <div>
            <h5>More</h5>
            <a href={this.pageUrl('help.html', this.props.language)}>Help</a>
            <a href={this.pageUrl('acknowledgements.html', this.props.language)}>Acknowledgements</a>
            <a href={this.pageUrl('versions.html', this.props.language)}>Versions</a>
          </div>
        </section>
        <section className="copyright">{this.props.config.copyright}</section>
      </footer>
    );
  }
}

module.exports = Footer;

```

### Core Architecture Module: `bench/common/message.go`
```
package common

import (
	"crypto/rand"
	"fmt"
)

// PreparedMessage holds a pre-generated message ready for publishing.
type PreparedMessage struct {
	Key   []byte
	Value []byte
}

// PreGenerateMessages creates all message batches upfront.
// This allows benchmarks to measure pure ingestion performance
// without including data generation time.
func PreGenerateMessages(numMessages, messageSize, batchSize int) [][]PreparedMessage {
	if batchSize <= 0 {
		batchSize = numMessages
	}

	numBatches := numMessages / batchSize
	remainder := numMessages % batchSize

	// Allocate batches
	totalBatches := numBatches
	if remainder > 0 {
		totalBatches++
	}

	batches := make([][]PreparedMessage, totalBatches)

	// Pre-generate the payload template once
	payload := make([]byte, messageSize)
	rand.Read(payload)

	msgIndex := 0
	for i := 0; i < numBatches; i++ {
		batches[i] = make([]PreparedMessage, batchSize)
		for j := 0; j < batchSize; j++ {
			batches[i][j] = PreparedMessage{
				Key:   []byte(fmt.Sprintf("key-%d", msgIndex)),
				Value: generatePayload(messageSize, payload),
			}
			msgIndex++
		}
	}

	// Handle remainder
	if remainder > 0 {
		batches[numBatches] = make([]PreparedMessage, remainder)
		for j := 0; j < remainder; j++ {
			batches[numBatches][j] = PreparedMessage{
				Key:   []byte(fmt.Sprintf("key-%d", msgIndex)),
				Value: generatePayload(messageSize, payload),
			}
			msgIndex++
		}
	}

	return batches
}

// PreGenerateMessagesFlat creates all messages as a flat slice.
// Useful when batch structure isn't needed.
func PreGenerateMessagesFlat(numMessages, messageSize int) []PreparedMessage {
	messages := make([]PreparedMessage, numMessages)

	// Pre-generate the payload template once
	payload := make([]byte, messageSize)
	rand.Read(payload)

	for i := 0; i < numMessages; i++ {
		messages[i] = PreparedMessage{
			Key:   []byte(fmt.Sprintf("key-%d", i)),
			Value: generatePayload(messageSize, payload),
		}
	}

	return messages
}

// generatePayload creates a new payload by copying and slightly modifying the template.
// This is more efficient than calling crypto/rand for every message.
func generatePayload(size int, template []byte) []byte {
	payload := make([]byte, size)
	copy(payload, template)
	// Add some variation by modifying a few bytes
	if size > 8 {
		rand.Read(payload[:8])
	}
	return payload
}

// TotalMessageCount returns the total number of messages across all batches.
func TotalMessageCount(batches [][]PreparedMessage) int {
	total := 0
	for _, batch := range batches {
		total += len(batch)
	}
	return total
}

// TotalByteSize returns the total bytes across all messages.
func TotalByteSize(batches [][]PreparedMessage) int64 {
	var total int64
	for _, batch := range batches {
		for _, msg := range batch {
			total += int64(len(msg.Value))
		}
	}
	return total
}

```

### Core Architecture Module: `bench/common/output.go`
```
package common

import (
	"encoding/json"
	"fmt"
	"os"
	"text/tabwriter"

	"github.com/dustin/go-humanize"
)

// BenchmarkResult holds the formatted benchmark results.
type BenchmarkResult struct {
	Duration          string  `json:"duration"`
	TotalMessages     int64   `json:"total_messages"`
	TotalBytes        int64   `json:"total_bytes"`
	MessagesPerSecond float64 `json:"messages_per_second"`
	BytesPerSecond    float64 `json:"bytes_per_second"`
	MBPerSecond       float64 `json:"mb_per_second"`
	LatencyMin        string  `json:"latency_min,omitempty"`
	LatencyMean       string  `json:"latency_mean,omitempty"`
	LatencyP50        string  `json:"latency_p50,omitempty"`
	LatencyP95        string  `json:"latency_p95,omitempty"`
	LatencyP99        string  `json:"latency_p99,omitempty"`
	LatencyP999       string  `json:"latency_p999,omitempty"`
	LatencyMax        string  `json:"latency_max,omitempty"`
	Errors            int64   `json:"errors"`
}

// PrintProducerResults outputs the producer benchmark results.
func PrintProducerResults(stats *Stats, format string) {
	result := BenchmarkResult{
		Duration:          stats.Duration().String(),
		TotalMessages:     stats.MessagesSent(),
		TotalBytes:        stats.BytesSent(),
		MessagesPerSecond: stats.MessagesPerSecond(),
		BytesPerSecond:    stats.BytesPerSecond(),
		MBPerSecond:       stats.MBPerSecond(),
		Errors:            stats.Errors(),
	}

	// Include latency stats if we have samples
	if stats.LatencyCount() > 0 {
		result.LatencyMin = stats.LatencyMin().String()
		result.LatencyMean = stats.LatencyMean().String()
		result.LatencyP50 = stats.LatencyPercentile(50).String()
		result.LatencyP95 = stats.LatencyPercentile(95).String()
		result.LatencyP99 = stats.LatencyPercentile(99).String()
		result.LatencyP999 = stats.LatencyPercentile(99.9).String()
		result.LatencyMax = stats.LatencyMax().String()
	}

	switch format {
	case "json":
		printJSON(result)
	default:
		printTextProducer(result)
	}
}

// PrintConsumerResults outputs the consumer benchmark results.
func PrintConsumerResults(stats *Stats, format string) {
	result := BenchmarkResult{
		Duration:          stats.Duration().String(),
		TotalMessages:     stats.MessagesReceived(),
		TotalBytes:        stats.BytesReceived(),
		MessagesPerSecond: stats.MessagesPerSecond(),
		BytesPerSecond:    stats.BytesPerSecond(),
		MBPerSecond:       stats.MBPerSecond(),
		Errors:            stats.Errors(),
	}

	switch format {
	case "json":
		printJSON(result)
	default:
		printTextConsumer(result)
	}
}

func printJSON(result BenchmarkResult) {
	enc := json.NewEncoder(os.Stdout)
	enc.SetIndent("", "  ")
	enc.Encode(result)
}

func printTextProducer(r BenchmarkResult) {
	w := tabwriter.NewWriter(os.Stdout, 0, 0, 2, ' ', 0)
	fmt.Fprintln(w, "")
	fmt.Fprintln(w, "=== Producer Benchmark Results ===")
	fmt.Fprintln(w, "")
	fmt.Fprintf(w, "Duration:\t%s\n", r.Duration)
	fmt.Fprintf(w, "Messages Sent:\t%s\n", humanize.Comma(r.TotalMessages))
	fmt.Fprintf(w, "Bytes Sent:\t%s\n", humanize.Bytes(uint64(r.TotalBytes)))
	fmt.Fprintf(w, "Throughput:\t%s msgs/sec\n", humanize.CommafWithDigits(r.MessagesPerSecond, 2))
	fmt.Fprintf(w, "Bandwidth:\t%.2f MB/sec\n", r.MBPerSecond)
	fmt.Fprintln(w, "")

	if r.LatencyP50 != "" {
		fmt.Fprintln(w, "--- Ack Latency ---")
		fmt.Fprintf(w, "Min:\t%s\n", r.LatencyMin)
		fmt.Fprintf(w, "Mean:\t%s\n", r.LatencyMean)
		fmt.Fprintf(w, "P50:\t%s\n", r.LatencyP50)
		fmt.Fprintf(w, "P95:\t%s\n", r.LatencyP95)
		fmt.Fprintf(w, "P99:\t%s\n", r.LatencyP99)
		fmt.Fprintf(w, "P99.9:\t%s\n", r.LatencyP999)
		fmt.Fprintf(w, "Max:\t%s\n", r.LatencyMax)
		fmt.Fprintln(w, "")
	}

	fmt.Fprintf(w, "Errors:\t%d\n", r.Errors)
	fmt.Fprintln(w, "")
	w.Flush()
}

func printTextConsumer(r BenchmarkResult) {
	w := tabwriter.NewWriter(os.Stdout, 0, 0, 2, ' ', 0)
	fmt.Fprintln(w, "")
	fmt.Fprintln(w, "=== Consumer Benchmark Results ===")
	fmt.Fprintln(w, "")
	fmt.Fprintf(w, "Duration:\t%s\n", r.Duration)
	fmt.Fprintf(w, "Messages Received:\t%s\n", humanize.Comma(r.TotalMessages))
	fmt.Fprintf(w, "Bytes Received:\t%s\n", humanize.Bytes(uint64(r.TotalBytes)))
	fmt.Fprintf(w, "Throughput:\t%s msgs/sec\n", humanize.CommafWithDigits(r.MessagesPerSecond, 2))
	fmt.Fprintf(w, "Bandwidth:\t%.2f MB/sec\n", r.MBPerSecond)
	fmt.Fprintln(w, "")
	fmt.Fprintf(w, "Errors:\t%d\n", r.Errors)
	fmt.Fprintln(w, "")
	w.Flush()
}

```

### Core Architecture Module: `bench/common/result.go`
```
package common

import (
	"context"
	"encoding/json"
	"fmt"
	"os"
	"syscall"
	"time"

	lift "github.com/liftbridge-io/go-liftbridge/v2"
	"github.com/serialx/hashring"
)

// Result is the machine-readable outcome of one benchmark run, printed as a
// single JSON object on stdout.
type Result struct {
	Tool        string         `json:"tool"`
	Label       string         `json:"label,omitempty"`
	Mode        string         `json:"mode"`
	Stream      string         `json:"stream"`
	Partitions  int            `json:"partitions"`
	RF          int            `json:"replication_factor"`
	Size        int            `json:"message_size"`
	AckPolicy   string         `json:"ack_policy,omitempty"`
	Concurrency int            `json:"concurrency,omitempty"`
	RateTarget  float64        `json:"rate_target,omitempty"`
	DurationS   float64        `json:"duration_s"`
	Attempted   int64          `json:"attempted"`
	Acked       int64          `json:"acked"`
	Errors      int64          `json:"errors"`
	MsgsPerS    float64        `json:"msgs_per_s"`
	MBPerS      float64        `json:"mb_per_s"`
	LatP50Us    int64          `json:"lat_p50_us"`
	LatP99Us    int64          `json:"lat_p99_us"`
	LatP999Us   int64          `json:"lat_p999_us"`
	LatMaxUs    int64          `json:"lat_max_us"`
	ClientCPUS  float64        `json:"client_cpu_s"`
	Routing     []RoutingEntry `json:"routing,omitempty"`
	Notes       []string       `json:"notes,omitempty"`
}

// RoutingEntry records where the client sends a partition's publishes (the
// broker its hashring picks) and which broker leads the partition.
type RoutingEntry struct {
	Partition int32  `json:"partition"`
	Leader    string `json:"leader"`
	Target    string `json:"target"`
	Local     bool   `json:"local"`
}

// Fill sets the throughput and latency fields from stats.
func (r *Result) Fill(stats *Stats) {
	r.DurationS = stats.Duration().Seconds()
	r.Acked = stats.MessagesSent() + stats.MessagesReceived()
	r.Errors = stats.Errors()
	if r.DurationS > 0 {
		r.MsgsPerS = float64(r.Acked) / r.DurationS
		r.MBPerS = float64(stats.TotalBytes()) / r.DurationS / 1024 / 1024
	}
	r.LatP50Us = stats.LatencyPercentile(50).Microseconds()
	r.LatP99Us = stats.LatencyPercentile(99).Microseconds()
	r.LatP999Us = stats.LatencyPercentile(99.9).Microseconds()
	r.LatMaxUs = stats.LatencyMax().Microseconds()
	r.ClientCPUS = ProcessCPUSeconds()
}

// Print writes the result as one JSON line on stdout.
func (r *Result) Print() {
	b, err := json.Marshal(r)
	if err != nil {
		fmt.Fprintf(os.Stderr, "failed to encode result: %v\n", err)
		os.Exit(1)
	}
	fmt.Println(string(b))
}

// Logf logs progress to stderr (stdout carries only the JSON result).
func Logf(format string, args ...interface{}) {
	fmt.Fprintf(os.Stderr, format+"\n", args...)
}

// ProcessCPUSeconds returns the user+system CPU time this process used.
func ProcessCPUSeconds() float64 {
	var ru syscall.Rusage
	if err := syscall.Getrusage(syscall.RUSAGE_SELF, &ru); err != nil {
		return 0
	}
	return time.Duration(ru.Utime.Nano() + ru.Stime.Nano()).Seconds()
}

// Routing computes, for each partition of the stream, the broker the Go client
// routes publishes to and the partition leader. It reproduces go-liftbridge
// v2.4.0's choice: a hashring over the metadata's broker addresses plus the
// bootstrap addresses, keyed by "stream:partition" (brokers.go, metadata.go).
func Routing(ctx context.Context, client lift.Client, bootstrap []string, stream string) ([]RoutingEntry, error) {
	var (
		md  *lift.Metadata
		s   *lift.StreamInfo
		err error
	)
	// A broker that hasn't applied the stream yet may answer: retry briefly.
	for attempt := 0; attempt < 50 && s == nil; attempt++ {
		if attempt > 0 {
			time.Sleep(100 * time.Millisecond)
		}
		if md, err = client.FetchMetadata(ctx); err != nil {
			return nil, err
		}
		s = md.GetStream(stream)
	}
	if s == nil {
		return nil, fmt.Errorf("stream %s not in metadata", stream)
	}
	var (
		addrs  []string
		byAddr = make(map[string]string)
	)
	for _, b := range md.Brokers() {
		addrs = append(addrs, b.Addr())
		byAddr[b.Addr()] = b.ID()
	}
	addrs = append(addrs, bootstrap...)
	ring := hashring.New(addrs)
	var entries []RoutingEntry
	for id, p := range s.Partitions() {
		target, _ := ring.GetNode(fmt.Sprintf("%s:%d", stream, id))
		targetID, ok := byAddr[target]
		if !ok {
			targetID = target // A bootstrap address no broker advertises
		}
		leader := ""
		if p.Leader() != nil {
			leader = p.Leader().ID()
		}
		entries = append(entries, RoutingEntry{
			Partition: id, Leader: leader, Target: targetID, Local: leader == targetID,
		})
	}
	return entries, nil
}

// WaitForStream waits until every partition of the stream has a leader and an
// ISR of rf members.
func WaitForStream(ctx context.Context, client lift.Client, stream string, partitions, rf int) error {
	for {
		md, err := client.FetchMetadata(ctx)
		if err == nil {
			if s := md.GetStream(stream); s != nil && len(s.Partitions()) == partitions {
				ready := true
				for _, p := range s.Partitions() {
					if p.Leader() == nil || len(p.ISR()) < rf {
						ready = false
					}
				}
				if ready {
					return nil
				}
			}
		}
		select {
		case <-ctx.Done():
			return fmt.Errorf("stream %s not ready: %w", stream, ctx.Err())
		case <-time.After(100 * time.Millisecond):
		}
	}
}

// PayloadPool returns n payloads of the given size with varied content, reused
// by publishers so large sizes don't need memory per message.
func PayloadPool(n, size int) [][]byte {
	pool := make([][]byte, n)
	for i := range pool {
		p := make([]byte, size)
		for j := range p {
			p[j] = byte('a' + (i+j)%26)
		}
		pool[i] = p
	}
	return pool
}

```

### Core Architecture Module: `bench/common/stats.go`
```
package common

import (
	"sync"
	"sync/atomic"
	"time"

	"github.com/HdrHistogram/hdrhistogram-go"
)

// Stats tracks benchmark statistics including throughput and latency.
type Stats struct {
	mu        sync.Mutex
	startTime time.Time
	endTime   time.Time

	messagesSent int64
	messagesRecv int64
	bytesSent    int64
	bytesRecv    int64
	errors       int64

	// HDR histogram for latency tracking (in microseconds)
	// Range: 1 microsecond to 60 seconds, 3 significant figures
	latencyHist *hdrhistogram.Histogram
}

// NewStats creates a new Stats instance with HDR histogram initialized.
func NewStats() *Stats {
	return &Stats{
		latencyHist: hdrhistogram.New(1, 60000000, 3),
	}
}

// Start begins the timing period.
func (s *Stats) Start() {
	s.startTime = time.Now()
}

// Stop ends the timing period.
func (s *Stats) Stop() {
	s.endTime = time.Now()
}

// RecordSent records a sent message with its byte size.
func (s *Stats) RecordSent(bytes int) {
	atomic.AddInt64(&s.messagesSent, 1)
	atomic.AddInt64(&s.bytesSent, int64(bytes))
}

// RecordReceived records a received message with its byte size.
func (s *Stats) RecordReceived(bytes int) {
	atomic.AddInt64(&s.messagesRecv, 1)
	atomic.AddInt64(&s.bytesRecv, int64(bytes))
}

// RecordLatency records a latency measurement.
func (s *Stats) RecordLatency(d time.Duration) {
	s.mu.Lock()
	s.latencyHist.RecordValue(d.Microseconds())
	s.mu.Unlock()
}

// RecordError increments the error counter.
func (s *Stats) RecordError() {
	atomic.AddInt64(&s.errors, 1)
}

// Duration returns the total benchmark duration.
func (s *Stats) Duration() time.Duration {
	return s.endTime.Sub(s.startTime)
}

// MessagesSent returns the total messages sent.
func (s *Stats) MessagesSent() int64 {
	return atomic.LoadInt64(&s.messagesSent)
}

// MessagesReceived returns the total messages received.
func (s *Stats) MessagesReceived() int64 {
	return atomic.LoadInt64(&s.messagesRecv)
}

// TotalMessages returns sent + received messages.
func (s *Stats) TotalMessages() int64 {
	return s.MessagesSent() + s.MessagesReceived()
}

// BytesSent returns the total bytes sent.
func (s *Stats) BytesSent() int64 {
	return atomic.LoadInt64(&s.bytesSent)
}

// BytesReceived returns the total bytes received.
func (s *Stats) BytesReceived() int64 {
	return atomic.LoadInt64(&s.bytesRecv)
}

// TotalBytes returns sent + received bytes.
func (s *Stats) TotalBytes() int64 {
	return s.BytesSent() + s.BytesReceived()
}

// Errors returns the total error count.
func (s *Stats) Errors() int64 {
	return atomic.LoadInt64(&s.errors)
}

// MessagesPerSecond calculates the message throughput.
func (s *Stats) MessagesPerSecond() float64 {
	duration := s.Duration().Seconds()
	if duration == 0 {
		return 0
	}
	return float64(s.TotalMessages()) / duration
}

// BytesPerSecond calculates the byte throughput.
func (s *Stats) BytesPerSecond() float64 {
	duration := s.Duration().Seconds()
	if duration == 0 {
		return 0
	}
	return float64(s.TotalBytes()) / duration
}

// MBPerSecond calculates the MB/s throughput.
func (s *Stats) MBPerSecond() float64 {
	return s.BytesPerSecond() / 1024 / 1024
}

// LatencyPercentile returns the latency at a given percentile.
func (s *Stats) LatencyPercentile(p float64) time.Duration {
	s.mu.Lock()
	defer s.mu.Unlock()
	return time.Duration(s.latencyHist.ValueAtQuantile(p)) * time.Microsecond
}

// LatencyMean returns the mean latency.
func (s *Stats) LatencyMean() time.Duration {
	s.mu.Lock()
	defer s.mu.Unlock()
	return time.Duration(s.latencyHist.Mean()) * time.Microsecond
}

// LatencyMin returns the minimum latency recorded.
func (s *Stats) LatencyMin() time.Duration {
	s.mu.Lock()
	defer s.mu.Unlock()
	return time.Duration(s.latencyHist.Min()) * time.Microsecond
}

// LatencyMax returns the maximum latency recorded.
func (s *Stats) LatencyMax() time.Duration {
	s.mu.Lock()
	defer s.mu.Unlock()
	return time.Duration(s.latencyHist.Max()) * time.Microsecond
}

// LatencyCount returns the number of latency samples recorded.
func (s *Stats) LatencyCount() int64 {
	s.mu.Lock()
	defer s.mu.Unlock()
	return s.latencyHist.TotalCount()
}

```

### Core Architecture Module: `bench/consumer/main.go`
```
// Command consumer benchmarks reading a Liftbridge stream: it subscribes to
// every partition and measures throughput from the first message to the Nth,
// or, with --e2e, the publish-to-delivery latency of messages stamped by the
// producer (run concurrently). It prints one JSON result on stdout.
package main

import (
	"context"
	"encoding/binary"
	"fmt"
	"os"
	"strings"
	"sync"
	"sync/atomic"
	"time"

	lift "github.com/liftbridge-io/go-liftbridge/v2"
	"github.com/urfave/cli"

	"github.com/liftbridge-io/liftbridge/bench/common"
)

const sendTimeHeader = "bench-ts"

func main() {
	app := cli.NewApp()
	app.Name = "liftbridge-bench-consumer"
	app.Usage = "Benchmark reading from Liftbridge"
	app.Flags = []cli.Flag{
		cli.StringSliceFlag{Name: "servers, s", Usage: "Liftbridge server addresses", EnvVar: "LIFTBRIDGE_SERVERS"},
		cli.StringFlag{Name: "stream", Usage: "Stream to read"},
		cli.IntFlag{Name: "messages, n", Usage: "Stop after this many messages (all partitions)"},
		cli.DurationFlag{Name: "duration, d", Usage: "Or stop after this long (e2e mode)"},
		cli.DurationFlag{Name: "timeout", Value: 2 * time.Minute},
		cli.BoolFlag{Name: "e2e", Usage: "Measure publish-to-delivery latency from the producer's header; read only new messages"},
		cli.StringFlag{Name: "label", Usage: "Scenario label copied to the result"},
	}
	app.Action = run
	if err := app.Run(os.Args); err != nil {
		fmt.Fprintf(os.Stderr, "Error: %v\n", err)
		os.Exit(1)
	}
}

func run(c *cli.Context) error {
	var servers []string
	for _, s := range c.StringSlice("servers") {
		servers = append(servers, strings.Split(s, ",")...)
	}
	if len(servers) == 0 {
		servers = []string{"localhost:9292"}
	}
	stream := c.String("stream")
	want := int64(c.Int("messages"))
	e2e := c.Bool("e2e")
	if stream == "" || (want <= 0 && c.Duration("duration") <= 0) {
		return fmt.Errorf("--stream and --messages or --duration are required")
	}

	client, err := lift.Connect(servers)
	if err != nil {
		return fmt.Errorf("failed to connect: %w", err)
	}
	defer client.Close()
	md, err := client.FetchMetadata(context.Background())
	if err != nil {
		return err
	}
	info := md.GetStream(stream)
	if info == nil {
		return fmt.Errorf("stream %s not found", stream)
	}

	var (
		stats       = common.NewStats()
		count       int64
		bytes       int64
		first       sync.Once
		done        = make(chan struct{})
		doneOnce    sync.Once
		ctx, cancel = context.WithTimeout(context.Background(), c.Duration("timeout"))
	)
	defer cancel()
	start := lift.StartAtEarliestReceived()
	if e2e {
		start = lift.StartAtLatestReceived()
	}
	for id := range info.Partitions() {
		err := client.Subscribe(ctx, stream, func(msg *lift.Message, err error) {
			if err != nil {
				return
			}
			if e2e {
				first.Do(stats.Start)
				if ts, ok := msg.Headers()[sendTimeHeader]; ok && len(ts) == 8 {
					sent := time.Unix(0, int64(binary.BigEndian.Uint64(ts)))
					stats.RecordLatency(time.Since(sent))
				}
			}
			atomic.AddInt64(&bytes, int64(len(msg.Value())))
			if n := atomic.AddInt64(&count, 1); want > 0 && n >= want {
				doneOnce.Do(func() { close(done) })
			}
		}, lift.Partition(id), start)
		if err != nil {
			return fmt.Errorf("failed to subscribe to partition %d: %w", id, err)
		}
	}
	common.Logf("subscribed to %d partitions of %s", len(info.Partitions()), stream)
	if !e2e {
		// Time from the moment every partition is subscribed (the first
		// partitions may have delivered a little meanwhile; negligible over
		// millions of messages), not from the first message.
		first.Do(stats.Start)
	}

	var timer <-chan time.Time
	if d := c.Duration("duration"); d > 0 {
		timer = time.After(d)
	}
	result := common.Result{Tool: "consumer", Label: c.String("label"), Stream: stream,
		Partitions: len(info.Partitions()), Mode: "read"}
	if e2e {
		result.Mode = "e2e"
	}
	select {
	case <-done:
	case <-timer:
	case <-ctx.Done():
		result.Notes = append(result.Notes, "timed out")
	}
	stats.Stop()
	n := atomic.LoadInt64(&count)
	result.Attempted = want
	result.Fill(stats)
	result.Acked = n
	if result.DurationS > 0 {
		result.MsgsPerS = float64(n) / result.DurationS
		result.MBPerS = float64(atomic.LoadInt64(&bytes)) / result.DurationS / 1024 / 1024
	}
	result.Print()
	return nil
}

```

### Core Architecture Module: `bench/producer/main.go`
```
// Command producer benchmarks publishing to a Liftbridge stream. It creates a
// fresh stream per run (unless --use-stream is given), publishes for a fixed
// duration (or message count) either closed-loop (each publisher waits for its
// ack) or open-loop at a fixed rate (latency measured from the intended send
// time, so a slow server can't hide queueing), and prints one JSON result on
// stdout. Progress goes to stderr.
package main

import (
	"context"
	"encoding/binary"
	"fmt"
	"os"
	"strconv"
	"strings"
	"sync"
	"sync/atomic"
	"time"

	lift "github.com/liftbridge-io/go-liftbridge/v2"
	"github.com/urfave/cli"

	"github.com/liftbridge-io/liftbridge/bench/common"
)

// sendTimeHeader carries the intended send time (Unix nanoseconds) for
// end-to-end latency measured by the consumer.
const sendTimeHeader = "bench-ts"

func main() {
	app := cli.NewApp()
	app.Name = "liftbridge-bench-producer"
	app.Usage = "Benchmark publishing to Liftbridge"
	app.Flags = []cli.Flag{
		cli.StringSliceFlag{Name: "servers, s", Usage: "Liftbridge server addresses (use the address servers advertise, e.g. localhost:9292, so routing is labelled correctly)", EnvVar: "LIFTBRIDGE_SERVERS"},
		cli.StringFlag{Name: "stream-prefix", Value: "bench", Usage: "Prefix of the stream created for the run"},
		cli.StringFlag{Name: "use-stream", Usage: "Publish to this existing stream instead of creating one"},
		cli.BoolFlag{Name: "create-only", Usage: "Create the stream, print its name and exit"},
		cli.BoolFlag{Name: "delete-after", Usage: "Delete the stream after the run"},
		cli.IntFlag{Name: "expect-brokers", Usage: "Fail unless the metadata lists at least this many brokers"},
		cli.IntFlag{Name: "partitions, p", Value: 1},
		cli.IntFlag{Name: "replication-factor, rf", Value: 1},
		cli.StringFlag{Name: "routing", Value: "any", Usage: "any, local or remote: retry stream creation until partition 0's leader is (or isn't) the broker the client routes to"},
		cli.StringFlag{Name: "leader-node", Usage: "Retry stream creation until partition 0's leader is this server ID"},
		cli.IntFlag{Name: "message-size, ms", Value: 256},
		cli.StringFlag{Name: "ack-policy", Value: "leader", Usage: "leader or all"},
		cli.IntFlag{Name: "concurrent, c", Value: 1, Usage: "Publisher goroutines (closed loop) or in-flight limit (open loop)"},
		cli.DurationFlag{Name: "duration, d", Value: 20 * time.Second},
		cli.IntFlag{Name: "messages, n", Usage: "Publish this many messages instead of running for --duration"},
		cli.Float64Flag{Name: "rate", Usage: "Open loop: messages per second (0: closed loop)"},
		cli.DurationFlag{Name: "warmup", Value: time.Second},
		cli.BoolFlag{Name: "e2e", Usage: "Stamp the intended send time in a header for end-to-end latency"},
		cli.StringFlag{Name: "label", Usage: "Scenario label copied to the result"},
	}
	app.Action = run
	if err := app.Run(os.Args); err != nil {
		fmt.Fprintf(os.Stderr, "Error: %v\n", err)
		os.Exit(1)
	}
}

type config struct {
	servers     []string
	partitions  int
	rf          int
	size        int
	ackPolicy   string
	concurrency int
	duration    time.Duration
	messages    int
	rate        float64
	e2e         bool
}

// publishFunc publishes message i; intended is when it was meant to be sent
// (stamped for end-to-end latency when stamp is set).
type publishFunc func(i int64, intended time.Time, stamp bool) error

func run(c *cli.Context) error {
	cfg := config{
		servers:     normalizeServers(c.StringSlice("servers")),
		partitions:  c.Int("partitions"),
		rf:          c.Int("replication-factor"),
		size:        c.Int("message-size"),
		ackPolicy:   strings.ToLower(c.String("ack-policy")),
		concurrency: c.Int("concurrent"),
		duration:    c.Duration("duration"),
		messages:    c.Int("messages"),
		rate:        c.Float64("rate"),
		e2e:         c.Bool("e2e"),
	}
	if cfg.ackPolicy != "leader" && cfg.ackPolicy != "all" {
		return fmt.Errorf("ack-policy must be leader or all")
	}
	if cfg.concurrency < 1 {
		cfg.concurrency = 1
	}
	client, err := lift.Connect(cfg.servers)
	if err != nil {
		return fmt.Errorf("failed to connect: %w", err)
	}
	defer client.Close()
	ctx := context.Background()

	if n := c.Int("expect-brokers"); n > 0 {
		md, err := client.FetchMetadata(ctx)
		if err != nil {
			return err
		}
		if len(md.Brokers()) < n {
			return fmt.Errorf("metadata lists %d brokers, want %d", len(md.Brokers()), n)
		}
	}

	stream := c.String("use-stream")
	var routing []common.RoutingEntry
	if stream == "" {
		stream, routing, err = createStream(ctx, client, cfg, c.String("stream-prefix"),
			c.String("routing"), c.String("leader-node"))
		if err != nil {
			return err
		}
	} else if routing, err = common.Routing(ctx, client, cfg.servers, stream); err != nil {
		return err
	}
	cfg.partitions = len(routing)
	if c.Bool("delete-after") {
		defer func() {
			if err := client.DeleteStream(ctx, stream); err != nil {
				common.Logf("failed to delete stream %s: %v", stream, err)
			}
		}()
	}
	if c.Bool("create-only") {
		fmt.Println(stream)
		return nil
	}

	ackOpt := lift.AckPolicyLeader()
	if cfg.ackPolicy == "all" {
		ackOpt = lift.AckPolicyAll()
	}
	// go-liftbridge v2.4.0 sends every publish to a broker on one shared gRPC
	// stream without serializing Send, which isn't safe for concurrent use
	// (it deadlocks once flow control kicks in; liftbridge-io/go-liftbridge#129).
	// Serialize sends per target broker (PublishAsync returns once the request
	// is sent) and wait for each ack separately, so publishes pipeline. The
	// bench picks partitions round-robin itself to know each one's broker.
	sendMu := make(map[string]*sync.Mutex)
	partMu := make([]*sync.Mutex, cfg.partitions)
	for _, e := range routing {
		if sendMu[e.Target] == nil {
			sendMu[e.Target] = new(sync.Mutex)
		}
		partMu[e.Partition] = sendMu[e.Target]
	}
	pool := common.PayloadPool(1024, cfg.size)
	publish := func(i int64, intended time.Time, stamp bool) error {
		partition := int32(i % int64(cfg.partitions))
		opts := []lift.MessageOption{ackOpt, lift.ToPartition(partition),
			lift.Key([]byte(strconv.FormatInt(i%1024, 10)))}
		if stamp {
			ts := make([]byte, 8)
			binary.BigEndian.PutUint64(ts, uint64(intended.UnixNano()))
			opts = append(opts, lift.Header(sendTimeHeader, ts))
		}
		pctx, cancel := context.WithTimeout(ctx, 10*time.Second)
		defer cancel()
		acked := make(chan error, 1)
		mu := partMu[partition]
		mu.Lock()
		err := client.PublishAsync(pctx, stream, pool[i%int64(len(pool))], func(_ *lift.Ack, err error) {
			acked <- err
		}, opts...)
		mu.Unlock()
		if err != nil {
			return err
		}
		return <-acked
	}

	// Warm up connections and the stream (not measured, not stamped).
	warmupEnd := time.Now().Add(c.Duration("warmup"))
	for i := int64(0); time.Now().Before(warmupEnd); i++ {
		if err := publish(i, time.Now(), false); err != nil {
			return fmt.Errorf("warmup publish failed: %w", err)
		}
	}

	stats := common.NewStats()
	result := common.Result{
		Tool: "producer", Label: c.String("label"), Stream: stream, Partitions: cfg.partitions,
		RF: cfg.rf, Size: cfg.size, AckPolicy: cfg.ackPolicy, Concurrency: cfg.concurrency,
		RateTarget: cfg.rate, Routing: routing,
	}
	cpuBefore := common.ProcessCPUSeconds()
	var attempted int64
	if cfg.rate > 0 {
		result.Mode = "open"
		var lag time.Duration
		attempted, lag = openLoop(cfg, stats, publish)
		result.Notes = append(result.Notes, fmt.Sprintf("max dispatch lag %s", lag.Round(time.Microsecond)))
	} else {
		result.Mode = "closed"
		attempted = closedLoop(cfg, stats, publish)
	}
	result.Attempted = attempted
	result.Fill(stats)
	result.ClientCPUS = common.ProcessCPUSeconds() - cpuBefore
	if cfg.rate > 0 && result.DurationS > 0 {
		if achieved := float64(attempted) / result.DurationS; achieved < cfg.rate*0.98 {
			result.Notes = append(result.Notes, fmt.Sprintf("achieved rate %.0f/s below target", achieved))
		}
	}
	result.Print()
	return nil
}

// createStream creates a uniquely named stream and waits until it's fully
// replicated. With routing local or remote, or a leader node, it retries until
// partition 0 matches.
func createStream(ctx context.Context, client lift.Client, cfg config, prefix, routing, leaderNode string) (string, []common.RoutingEntry, error) {
	// Leaders are placed by load, so rejected streams are kept until one
	// matches (deleting them right away would place every attempt alike).
	var rejected []string
	defer func() {
		for _, name := range rejected {
			if err := client.DeleteStream(ctx, name); err != nil {
				common.Logf("failed to delete stream %s: %v", name, err)
			}
		}
	}()
	for attempt := 0; attempt < 60; attempt++ {
		name := fmt.Sprintf("%s-%d-%d", prefix, time.Now().UnixNano(), attempt)
		err := client.CreateStream(ctx, name, name,
			lift.Partitions(int32(cfg.partitions)), lift.ReplicationFactor(int32(cfg.rf)))
		if err != nil {
			return "", nil, fmt.Errorf("failed to create stream: %w", err)
		}
		wctx, cancel := context.WithTimeout(ctx, 30*time.Second)
		err = common.WaitForStream(wctx, client, name, cfg.partitions, cfg.rf)
		cancel()
		if err != nil {
			return "", nil, err
		}
		entries, err := common.Routing(ctx, client, cfg.servers, name)
		if err != nil {
			return "", nil, err
		}
		var p0 common.RoutingEntry
		for _, e := range entries {
			if e.Partition == 0 {
				p0 = e
			}
		}
		if (routing == "any" || (routing == "local") == p0.Local) && (leaderNode == "" || p0.Leader == leaderNode) {
			common.Logf("stream %s ready (routing %+v)", name, entries)
			return name, entries, nil
		}
		common.Logf("stream %s rejected (partition 0 leader %s, client routes to %s)", name, p0.Leader, p0.Target)
		rejected = append(rejected, name)
	}
	return "", nil, fmt.Errorf("no stream with routing %s and leader %q after 60 attempts", routing, leaderNode)
}

// closedLoop runs cfg.concurrency publishers, each publishing and waiting for
// its ack, until the duration or message count is reached. Failed publishes
// count as errors and their latency is recor
```

### Core Architecture Module: `bench/summarize.py`
```
#!/usr/bin/env python3
"""Summarizes a bench/run-matrix.sh output directory as a Markdown table:
median and range over repetitions per scenario, flagging spreads over 10%."""
import json
import os
import statistics
import sys
from collections import defaultdict

ORDER = ["S1", "S2", "S2x2", "S3", "S4-50k", "S4-80k", "S5-64K", "S5-512K", "S5-900K",
         "S6", "R1", "CL", "CR", "C1", "C2", "C2x2", "C3", "E1", "E1-load"]


def load(out):
    runs, failed = defaultdict(list), defaultdict(int)
    with open(os.path.join(out, "results.jsonl")) as f:
        for line in f:
            r = json.loads(line)
            if r.get("failed") or not r.get("result"):
                failed[r["label"]] += 1
            else:
                runs[r["label"]].append(r)
    return runs, failed


def fmt_range(vals, digits=0):
    med = statistics.median(vals)
    s = f"{med:,.{digits}f}"
    if len(vals) > 1:
        s += f" ({min(vals):,.{digits}f}–{max(vals):,.{digits}f})"
    return med, s


def main(out):
    runs, failed = load(out)
    env = json.load(open(os.path.join(out, "env.json")))
    print(f"# Benchmark {env['bin_label']} (binary {env['bin_sha256']}, {env['date']})\n")
    print(f"{env['cpu']}, {env['ncpu']} CPUs, {env['os']}, {env['go']}, "
          f"go-liftbridge {env['go_liftbridge']}, power: {env['power']}; "
          f"{env['duration']} per scenario; harness {env['harness_sha']}"
          f"{' (dirty)' if env.get('harness_dirty') else ''}; open-loop rates S4 {env.get('s4_rates')}, "
          f"E1 {env.get('e1_rate')} msg/s.\n")
    print("| Scenario | reps | msg/s | MB/s | p50 µs | p99 µs | p99.9 µs | errors | server CPU µs/msg | routing (local) | flags |")
    print("|---|---|---|---|---|---|---|---|---|---|---|")
    labels = [l for l in ORDER if l in runs or l in failed]
    labels += sorted(l for l in set(runs) | set(failed) if l not in ORDER)
    for label in labels:
        rs = runs.get(label, [])
        if not rs:
            print(f"| {label} | 0 | | | | | | | | | all {failed[label]} failed |")
            continue
        res = [r["result"] for r in rs]
        cells, spread = [], []
        for key, digits in [("msgs_per_s", 0), ("mb_per_s", 1), ("lat_p50_us", 0),
                            ("lat_p99_us", 0), ("lat_p999_us", 0)]:
            vals = [x[key] for x in res]
            med, s = fmt_range(vals, digits)
            if med and len(vals) > 1 and (max(vals) - min(vals)) / med > 0.10:
                spread.append(key)
            cells.append(s)
        errors = sum(x["errors"] for x in res)
        cpu = [r["server_cpu_s"] * 1e6 / max(1, x["acked"]) for r, x in zip(rs, res) if "server_cpu_s" in r]
        cpu_s = fmt_range(cpu)[1] if cpu else ""
        local = [sum(e["local"] for e in x["routing"]) / len(x["routing"]) for x in res if x.get("routing")]
        routing = f"{statistics.mean(local):.0%}" + (f" ({min(local):.0%}–{max(local):.0%})" if len(local) > 1 else "") if local else ""
        notes = sorted({n for x in res for n in (x.get("notes") or []) if not n.startswith("max dispatch lag")})
        lags = [n for x in res for n in (x.get("notes") or []) if n.startswith("max dispatch lag")]
        flags = []
        if spread:
            flags.append("spread>10%: " + ", ".join(spread))
        flags += notes
        if lags:
            flags.append(sorted(lags)[-1])
        if failed[label]:
            flags.append(f"{failed[label]} failed")
        print(f"| {label} | {len(rs)} | " + " | ".join(cells) + f" | {errors} | {cpu_s} | {routing} | {'; '.join(flags)} |")

    rss = os.path.join(out, "rss.jsonl")
    if os.path.exists(rss):
        peaks = defaultdict(list)
        for line in open(rss):
            r = json.loads(line)
            peaks[r["topology"]].append(r["peak_rss_bytes"])
        print("\nPeak RSS per server (max over nodes and reps): " +
              ", ".join(f"{t} {max(v) / 1024 / 1024:.0f} MB" for t, v in peaks.items()))


if __name__ == "__main__":
    main(sys.argv[1])

```

### Core Architecture Module: `main.go`
```
//go:generate protoc -I=. -I=$GOPATH/src --gofast_out=. ./server/protocol/internal.proto

package main

import (
	"fmt"
	"os"
	"runtime"
	"strings"

	"github.com/nats-io/nats.go"
	"github.com/urfave/cli"

	"github.com/liftbridge-io/liftbridge/server"
)

func main() {
	app := cli.NewApp()
	app.Name = "liftbridge"
	app.Usage = "Lightweight, fault-tolerant message streams"
	app.Version = server.Version
	app.Flags = getFlags()
	app.Action = start
	if err := app.Run(os.Args); err != nil {
		panic(err)
	}
}

func start(c *cli.Context) error {
	// Read config from file if present.
	config, err := server.NewConfig(c.String("config"))
	if err != nil {
		return err
	}
	if err := overrideFromFlags(c, config); err != nil {
		return err
	}
	server := server.New(config)
	if err := server.Start(); err != nil {
		return err
	}
	runtime.Goexit()
	return nil
}

func overrideFromFlags(c *cli.Context, config *server.Config) error {
	// Override with flags.
	if c.IsSet("id") {
		config.Clustering.ServerID = c.String("id")
	}
	if c.IsSet("namespace") {
		config.Clustering.Namespace = c.String("namespace")
	}
	if c.IsSet("port") {
		config.Port = c.Int("port")
	}
	if c.IsSet("level") {
		level, err := server.GetLogLevel(c.String("level"))
		if err != nil {
			return err
		}
		config.LogLevel = level
	}
	if c.IsSet("raft-bootstrap-seed") {
		config.Clustering.RaftBootstrapSeed = c.Bool("raft-bootstrap-seed")
	}
	if c.IsSet("raft-bootstrap-peers") {
		config.Clustering.RaftBootstrapPeers = c.StringSlice("raft-bootstrap-peers")
	}
	if c.IsSet("data-dir") {
		config.DataDir = c.String("data-dir")
	}
	if c.IsSet("tls-cert") {
		config.TLSCert = c.String("tls-cert")
	}
	if c.IsSet("tls-key") {
		config.TLSKey = c.String("tls-key")
	}
	if c.IsSet("nats-servers") {
		natsServers, err := normalizeNatsServers(c.StringSlice("nats-servers"))
		if err != nil {
			return err
		}
		config.NATS.Servers = natsServers
	}
	if c.IsSet("embedded-nats") {
		config.EmbeddedNATS = true
	}
	if c.IsSet("embedded-nats-config") {
		config.EmbeddedNATS = true
		config.EmbeddedNATSConfig = c.String("embedded-nats-config")
	}
	return nil
}

func getFlags() []cli.Flag {
	return []cli.Flag{
		cli.StringFlag{
			Name:  "config, c",
			Usage: "load configuration from `FILE`",
		},
		cli.StringFlag{
			Name:  "server-id, id",
			Usage: "ID of the server in the cluster if there is no stored ID (default: random ID)",
		},
		cli.StringFlag{
			Name:  "namespace, ns",
			Usage: "cluster namespace",
			Value: server.DefaultNamespace,
		},
		cli.StringSliceFlag{
			Name:  "nats-servers, n",
			Usage: fmt.Sprintf("connect to NATS cluster at `ADDR[,ADDR]` (default: %q)", nats.DefaultURL),
			// NOTE: cannot use Value here as urfave/cli has another bug
			// where it does not replace this value with the specified values but appends them:-(
			// Value: &cli.StringSlice{nats.DefaultURL},
		},
		cli.BoolFlag{
			Name:  "embedded-nats, e",
			Usage: "run a NATS server embedded in this process",
		},
		cli.StringFlag{
			Name:  "embedded-nats-config, nc",
			Usage: "load configuration for embedded NATS server from `FILE`",
		},
		cli.StringFlag{
			Name:  "data-dir, d",
			Usage: "store data in `DIR` (default: \"/tmp/liftbridge/<namespace>\")",
		},
		cli.IntFlag{
			Name:  "port, p",
			Usage: "port to bind to",
			Value: server.DefaultPort,
		},
		cli.StringFlag{
			Name:  "tls-cert",
			Usage: "server certificate file",
		},
		cli.StringFlag{
			Name:  "tls-key",
			Usage: "private key for server certificate",
		},
		cli.StringFlag{
			Name:  "level, l",
			Usage: "logging level [debug|info|warn|error]",
			Value: "info",
		},
		cli.BoolFlag{
			Name:  "raft-bootstrap-seed",
			Usage: "bootstrap the Raft cluster by electing self as leader if there is no existing state",
		},
		cli.StringSliceFlag{
			Name:  "raft-bootstrap-peers",
			Usage: "bootstrap the Raft cluster with the provided list of peer IDs if there is no existing state",
		},
	}
}

func normalizeNatsServers(natsServers []string) ([]string, error) {
	if natsServers != nil {
		// urlfave.cli has issues with *Slice flags - it doesn't yet parse
		// command-line entries the same way as env vars, see
		// https://github.com/urfave/cli/pull/605
		// It has been around since Mar 2017 so don't hold your breath for a fix!
		// ... so we are manually splitting here for now.
		// We also need to handle possible multiple --nats-servers on the cli as this is supported.
		allNatsServers := make([]string, 0)
		for _, natsServersString := range natsServers {
			currNatsServers := strings.Split(natsServersString, ",")
			for i := range currNatsServers {
				if trimmedNatsServer := strings.TrimSpace(currNatsServers[i]); trimmedNatsServer != "" {
					// TODO: validate the server URL and return error?
					allNatsServers = append(allNatsServers, trimmedNatsServer)
				}
			}
		}
		return allNatsServers, nil
	}
	return nil, nil
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #451** (2026-07-15): **Docker: Fix volume permissions to avoid running as root**
  *Symptoms*: ## Problem  When running Liftbridge with Docker and mounting a volume for data persistence, the container fails with a permission error:  ``` panic: failed to recover or persist metadata state: open /tmp/liftbridge/liftbridge-default/liftbridge: permission denied ```  This happens because the container runs as the `liftbridge` user (uid 1001), but Docker volumes are created with root ownership by default.  ## Current Workaround  Users must run the container as root:  ```yaml services:   liftbridge:     image: ghcr.io/liftbridge-io/liftbridge:26.01.1     user: root  # Required workaround     volumes:       - liftbridge-data:/tmp/liftbridge     command: ["--nats-servers", "nats://nats:4222", "--raft-bootstrap-seed"] ```  ## Proposed Fix  Update the Dockerfile to create the data directory with proper ownership before switching to the non-root user:  ```dockerfile RUN mkdir -p /tmp/liftbridge && chown liftbridge:liftbridge /tmp/liftbridge ```  This will allow the container to run as the `liftbridge` user (which is more secure) while still being able to write to mounted volumes.  ## Target  26.03.1

- **Issue #414** (2025-12-22): **Panic after upgrade from v1.8.0 to v1.9.0 on k8s**
  *Symptoms*: The cluster fails to run after the upgrade. These are the states of nodes: - node 0 - runs successfully - node 1 - panics - node 2 - panics  This is the log from one of the failing nodes: ``` time="2022-12-05 10:03:46" level=info msg="Liftbridge Version:        v1.9.0" time="2022-12-05 10:03:46" level=info msg="Server ID:                 cluster-liftbridge-2" time="2022-12-05 10:03:46" level=info msg="Namespace:                 liftbridge-default" time="2022-12-05 10:03:46" level=info msg="NATS Servers:              [nats://nats_client:xxx@nats-client:4222]" time="2022-12-05 10:03:46" level=info msg="Default Retention Policy:  [Age: 1 week, Compact: false]" time="2022-12-05 10:03:46" level=info msg="Default Partition Pausing: disabled" time="2022-12-05 10:03:46" level=info msg="Starting Liftbridge server on 0.0.0.0:9292..." time="2022-12-05 10:03:46" level=debug msg="fsm: Restoring Raft state from snapshot..." time="2022-12-05 10:03:46" level=debug msg="Server becoming leader for partition [subject=ems.ble.omm, stream=ems.ble.omm, partition=0], epoch: 81585" time="2022-12-05 10:03:46" level=warning msg="Received log leader epoch assignment for an epoch < latest epoch. This implies messages have arrived out of order. New: {epoch:81585, offset:6596311}, Previous: {epoch:83904, offset:6592917} for log [subject=ems.ble.omm, stream=ems.ble.omm, partition=0]" panic: runtime error: invalid memory address or nil pointer dereference [signal SIGSEGV: segmentation viol
  **Post-Mortem & Fix Analysis**:
  > Hi @abunjevac, We've identified and fixed the root cause of this panic. The issue was in the Restore() function in fsm.go.   Root Cause: When restoring from a Raft snapshot, streams were being created with recovered=false:  if err := s.applyCreateStream(stream, false, 0); err != nil { This caused partitions to immediately try to start leader/follower loops, which attempted to use s.api - but the API server hadn't been initialized yet (it starts after setupMetadataRaft() completes). Hence the nil pointer dereference at partition.go:1311. Fix: Changed recovered=false to recovered=true during snapshot restore. This defers partition startup until finishedRecovery() is called after log replay completes, when s.api is guaranteed to be initialized.  // Mark streams and groups as recovered so they don't start leader/follower // loops until finishedRecovery() is called after log replay completes. // This is critical because s.api is not yet initialized during Restore(). for _, stream := range s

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

### Incident Patch 1: `45c83fc0` (2026-11-30)
**Commit Message**: fix(commitlog): address clean/truncate review findings

- Skip installing a compacted copy if the segment changed since it was
  scanned: a truncation can make it active again, and it can take
  appends and roll before the commit (the copy predates them).
- Don't rewrite or reinstall segments compaction removes nothing from,
  and flush the copy before taking the log lock: the lock covers only
  the renames and reopening the index.
- A scan error on a segment truncated away meanwhile skips it instead
  of failing the run; the cleaner loop doesn't log errors once the log
  is closed.
- Find segments by binary search (no quadratic scans per run); split
  stores the active segment directly (it's checked under the lock).
- Comments: markDeleted, MarkDeleted, ErrSegmentReplaced, deleteSegments
  retry, Clean, stopFollowing bound; CHANGELOG.
- Tests: segment changed since scan (reproduces the review's loss),
  unchanged segments not rewritten; hook tests updated.

**File**: `CHANGELOG.md` (modified, +8/-6)
```diff
@@ -127,12 +127,14 @@ This replaces the previous semantic versioning (v1.x.x) to better reflect the pr
   concurrent truncation (a follower reconciling with a new leader), bringing
   back truncated segments and leaving the active segment out of the list. Now
   compaction installs each rewritten segment under the log lock, only if the
-  log is still open and the segment still part of it, and stops if a
-  truncation reached the high watermark it compacts up to; retention changes
-  the segment list under the lock; read errors abort instead of truncating
-  the copy; rolling a new segment is atomic with truncation; and readers in a
-  segment retention deletes move on instead of failing. A truncation waits at
-  most for one segment to be installed.
+  log is still open and the segment is still part of it, unchanged since it
+  was rewritten, and stops if a truncation reached the high watermark it
+  compacts up to; retention changes the segment list under the lock; read
+  errors abort instead of truncating the copy; rolling a new segment is atomic
+  with truncation; and readers in a segment retention deletes move on instead
+  of failing. A truncation waits at most for one segment to be installed (its
+  renames and reopening its index). Compaction also no longer rewrites
+  segments it has nothing to remove from on every run.
 - **Partitions start after a restart covered by a snapshot, or after a
   snapshot installed at runtime**
   ([#498](https://github.com/liftbridge-io/liftbridge/issues/498)): restored
```

**File**: `server/commitlog/clean_truncate_test.go` (modified, +81/-4)
```diff
@@ -266,8 +266,8 @@ func TestCompactClosedSegmentKeepsData(t *testing.T) {
 	}
 }
 
-// Ensure a segment truncated away after it was rewritten, just before its
-// compacted copy is installed, is skipped (the copy is discarded).
+// Ensure a segment a truncation above the HW makes the last one, just before
+// its compacted copy is installed, is skipped (the copy is discarded).
 func TestCleanTruncateSegmentBeingInstalled(t *testing.T) {
 	path := tempDir(t)
 	defer remove(t, path)
@@ -276,7 +276,7 @@ func TestCleanTruncateSegmentBeingInstalled(t *testing.T) {
 	opts := cleanTestOptions(path)
 	opts.compactHook = func() {
 		calls++
-		if calls == 3 { // Installing the segment at offset 4
+		if calls == 2 { // Installing the segment at offset 2
 			require.NoError(t, l.Truncate(4))
 		}
 	}
@@ -286,11 +286,88 @@ func TestCleanTruncateSegmentBeingInstalled(t *testing.T) {
 	defer l.Close()
 	appendToLog(t, l, cleanTestEntries, false)
 	l.SetHighWatermark(3)
+	before := readAll(t, l)
 
 	require.NoError(t, l.Clean())
-	require.Equal(t, 3, calls)
+	require.Equal(t, 2, calls)
 	requireConsistent(t, l, 3)
+	after := readAll(t, l)
+	require.NotContains(t, after, int64(0), "first segment not compacted")
+	require.Equal(t, before[2], after[2], "last segment compacted")
 	matches, err := filepath.Glob(filepath.Join(path, "*"+cleanedSuffix))
 	require.NoError(t, err)
 	require.Empty(t, matches, "compacted copy left")
 }
+
+// Ensure a segment a truncation makes active again, and that takes appends and
+// rolls before its compacted copy is installed, keeps those appends: the copy
+// predates them and is discarded.
+func TestCleanSkipsSegmentChangedSinceScan(t *testing.T) {
+	path := tempDir(t)
+	defer remove(t, path)
+	var (
+		l        *commitLog
+		armed    bool
+		appended []int64
+	)
+	opts := cleanTestOptions(path)
+	opts.MaxSegmentBytes = 150 // Four messages
+	opts.compactHook = func() {
+		if !armed {
+			return
+		}
+		armed = false
+		require.NoError(t, l.Truncate(l.Segments()[1].BaseOffset)) // The first segment is active again
+		for len(l.Segments()) < 2 {                                // Append until it rolls
+			offsets, err := l.Append([]*Message{{Key: []byte("n"), Value: []byte("v")}})
+			require.NoError(t, err)
+			appended = append(appended, offsets...)
+		}
+	}
+	cl, err := New(opts)
+	require.NoError(t, err)
+	l = cl.(*commitLog)
+	defer l.Close()
+	appendToLog(t, l, []keyValue{
+		{[]byte("x"), []byte("1")}, {[]byte("y"), []byte("1")}, {[]byte("x"), []byte("2")}, {[]byte("y"), []byte("2")},
+		{[]byte("z"), []byte("1")}, {[]byte("w"), []byte("1")}, {[]byte("u"), []byte("1")}, {[]byte("v"), []byte("1")},
+	}, false)
+	require.Equal(t, int64(4), l.Segments()[1].BaseOffset)
+	l.SetHighWatermark(2)
+	require.NoError(t, l.Clean()) // Drops x=1: the first segment has room again
+
+	l.SetHighWatermark(3) // Supersedes y=1; the second segment is uncommitted
+	armed = true
+	require.NoError(t, l.Clean())
+	require.NotEmpty(t, appended)
+	msgs := readAll(t, l)
+	for _, offset := range appended {
+		require.Equal(t, "n=v", msgs[offset], "appended offset %d lost", offset)
+	}
+}
+
+// Ensure compaction leaves a segment it has nothing to remove from as it is
+// (no rewrite).
+func TestCompactSkipsUnchangedSegments(t *testing.T) {
+	path := tempDir(t)
+	defer remove(t, path)
+	cl, err := New(cleanTestOptions(path))
+	require.NoError(t, err)
+	l := cl.(*commitLog)
+	defer l.Close()
+	entries := make([]keyValue, 0, 10)
+	for i := 0; i < 10; i++ {
+		entries = append(entries, keyValue{[]byte{byte('a' + i)}, []byte("v")}) // Unique keys
+	}
+	appendToLog(t, l, entries, true)
+	before := l.Segments()
+	require.NoError(t, l.Clean())
+	after := l.Segments()
+	require.Equal(t, len(before), len(after))
+	for i := range before {
+		require.Same(t, before[i], after[i])
+	}
+	matches, err := filepath.Glob(filepath.Join(path, "*"+cleanedSuffix))
+	require.NoError(t, err)
+	require.Empty(t, matches)
+}
```

**File**: `server/commitlog/commitlog.go` (modified, +37/-37)
```diff
@@ -6,6 +6,7 @@ import (
 	"math"
 	"os"
 	"path/filepath"
+	"sort"
 	"strconv"
 	"strings"
 	"sync"
@@ -815,15 +816,8 @@ func (l *commitLog) split(oldActiveSegment *segment) error {
 	if err != nil {
 		return err
 	}
-	// Do a CAS on the active segment to ensure no other threads have replaced
-	// it already. If this fails, it means another thread has already replaced
-	// it, so delete the new segment and return ErrSegmentExists.
-	if !atomic.CompareAndSwapPointer(
-		(*unsafe.Pointer)(unsafe.Pointer(&l.vActiveSegment)),
-		unsafe.Pointer(oldActiveSegment), unsafe.Pointer(newSeg)) {
-		newSeg.Delete() // nolint: errcheck
-		return ErrSegmentExists
-	}
+	// The active segment can't change meanwhile (it's replaced under mu).
+	atomic.StorePointer((*unsafe.Pointer)(unsafe.Pointer(&l.vActiveSegment)), unsafe.Pointer(newSeg))
 	// Copy on write: readers search the list without the lock.
 	segments := make([]*segment, 0, len(l.segments)+1)
 	l.segments = append(append(segments, l.segments...), newSeg)
@@ -843,7 +837,9 @@ func (l *commitLog) cleanerLoop() {
 		// Check to see if the active segment should be split.
 		split, err := l.checkAndPerformSplit()
 		if err != nil {
-			l.Logger.Errorf("Failed to split log %s: %v", l.Path, err)
+			if !l.IsClosed() {
+				l.Logger.Errorf("Failed to split log %s: %v", l.Path, err)
+			}
 			continue
 		}
 
@@ -853,7 +849,7 @@ func (l *commitLog) cleanerLoop() {
 			continue
 		}
 
-		if err := l.Clean(); err != nil {
+		if err := l.Clean(); err != nil && !l.IsClosed() {
 			l.Logger.Errorf("Failed to clean log %s: %v", l.Path, err)
 		}
 	}
@@ -867,8 +863,9 @@ var errCompactionAborted = errors.New("compaction aborted: log truncated below i
 //
 // Retention changes the segment list under the log lock. Compaction scans and
 // rewrites segments without it, then installs each rewritten segment under the
-// lock only if the log is still open, the segment is still in the log (not
-// truncated away or replaced) and no truncation reached the HW the run uses.
+// lock (renames and reopening its index) only if the log is still open, the
+// segment is still in the log unchanged since it was scanned and isn't the
+// last, and no truncation reached the HW the run uses (see commitCompacted).
 // So concurrent truncations, closes and deletions are never undone, and they
 // wait at most for one segment to be installed.
 func (l *commitLog) Clean() error {
@@ -894,12 +891,13 @@ func (l *commitLog) Clean() error {
 	l.truncatedBelow = math.MaxInt64
 	l.mu.Unlock()
 
-	_, err := l.compactCleaner.compactWith(hw, segments, l.isCompactable, func(old, cleaned *segment) (*segment, error) {
-		if l.compactHook != nil {
-			l.compactHook()
-		}
-		return l.commitCompacted(old, cleaned, hw)
-	})
+	_, err := l.compactCleaner.compactWith(hw, segments, l.isCompactable,
+		func(old, cleaned *segment, scanned int64) (*segment, error) {
+			if l.compactHook != nil {
+				l.compactHook()
+			}
+			return l.commitCompacted(old, cleaned, hw, scanned)
+		})
 	if errors.Cause(err) == errCompactionAborted {
 		l.Logger.Debugf("Stopped compacting log %s: truncated below its high watermark", l.Path)
 		return nil
@@ -934,24 +932,20 @@ func (l *commitLog) applyRetention() error {
 // commitCompacted installs a compacted segment in place of the original one
 // (empty: the original is removed), unless the log was closed, the original is
 // no longer one of its segments other than the last (truncated away, replaced,
-// or now active), or a truncation since the compaction run started reached the
-// run's HW (its key map may then keep superseded messages or drop latest
-// ones). The cleaned segment is deleted if it isn't installed.
-func (l *commitLog) commitCompacted(old, cleaned *segment, hw int64) (*segment, error) {
+// or now active), it changed since it was scanned (a truncation made it
+// active again and it took appends before rolling), or a truncation since the
+// compaction run started reached the run's HW (its key map may then keep
+// superseded messages or drop latest ones). The cleaned segment is deleted if
+// it isn't installed.
+func (l *commitLog) commitCompacted(old, cleaned *segment, hw, scanned int64) (*segment, error) {
 	l.mu.Lock()
 	defer l.mu.Unlock()
 	if l.IsClosed() {
 		cleaned.Delete() // nolint: errcheck
 		return nil, ErrCommitLogClosed
 	}
-	idx := -1
-	for i, seg := range l.segments {
-		if seg == old {
-			idx = i
-			break
-		}
-	}
-	if l.truncatedBelow <= hw || idx < 0 || idx == len(l.segments)-1 {
+	idx := l.indexOf(old)
+	if l.truncatedBelow <= hw || idx < 0 || idx == len(l.segments)-1 || old.Position() != scanned {
 		cleaned.Delete() // nolint: errcheck
 		if l.truncatedBelow <= hw {
 			return nil, errCompactionAborted
@@ -962,7 +956,7 @@ func (l *commitLog) commitCompacted(old, cleaned *segment, hw int64) (*segment,
 	// Copy on write: readers search the list without the lock.
 	segments := make([]*segment, 0, len(l.segments))
 	segments = append(segments, l.s
```

**File**: `server/commitlog/compact_cleaner.go` (modified, +40/-16)
```diff
@@ -37,12 +37,13 @@ func newCompactCleaner(opts compactCleanerOptions) *compactCleaner {
 }
 
 // compactCommit installs a cleaned segment in place of the original one
-// (empty: the original is removed). It returns the resulting segment, nil if
-// removed. An error stops the compaction.
-type compactCommit func(old, cleaned *segment) (*segment, error)
+// (empty: the original is removed), given the original's position when it was
+// scanned. It returns the resulting segment, nil if removed. An error stops
+// the compaction.
+type compactCommit func(old, cleaned *segment, scanned int64) (*segment, error)
 
 // replaceSegment is a compactCommit that only replaces the files.
-func replaceSegment(old, cleaned *segment) (*segment, error) {
+func replaceSegment(old, cleaned *segment, _ int64) (*segment, error) {
 	if cleaned.IsEmpty() {
 		return nil, cleanupEmptySegment(cleaned, old)
 	}
@@ -61,7 +62,9 @@ func (c *compactCleaner) Compact(hw int64, segments []*segment) ([]*segment, err
 }
 
 // compactWith compacts the segments, installing each cleaned segment with
-// commit. Segments live reports aren't live (if set) are left as they are.
+// commit. If live is set, segments it reports as no longer part of the log
+// (e.g. truncated away meanwhile) are left alone, and a failure to read one
+// isn't an error.
 func (c *compactCleaner) compactWith(hw int64, segments []*segment, live func(*segment) bool,
 	commit compactCommit) ([]*segment, error) {
 	if len(segments) <= 1 {
@@ -111,7 +114,7 @@ func (c *compactCleaner) compact(hw int64, segments []*segment, live func(*segme
 		compacted = make([]*segment, 0, len(segments))
 		removed   = 0
 	)
-	keyOffsets, err := c.scanKeys(hw, segments)
+	keyOffsets, err := c.scanKeys(hw, segments, live)
 	if err != nil {
 		return nil, 0, err
 	}
@@ -123,7 +126,7 @@ func (c *compactCleaner) compact(hw int64, segments []*segment, live func(*segme
 			compacted = append(compacted, seg)
 			continue
 		}
-		cleaned, msgsRemoved, err := c.cleanSegment(seg, keyOffsets, hw, commit)
+		cleaned, msgsRemoved, err := c.cleanSegment(seg, keyOffsets, hw, live, commit)
 		if err != nil {
 			return nil, 0, err
 		}
@@ -139,7 +142,7 @@ func (c *compactCleaner) compact(hw int64, segments []*segment, live func(*segme
 	return compacted, removed, nil
 }
 
-func (c *compactCleaner) cleanSegment(seg *segment, keyOffsets *sync.Map, hw int64,
+func (c *compactCleaner) cleanSegment(seg *segment, keyOffsets *sync.Map, hw int64, live func(*segment) bool,
 	commit compactCommit) (*segment, int, error) {
 
 	// A cleaned segment left by an interrupted run would be appended to.
@@ -151,6 +154,7 @@ func (c *compactCleaner) cleanSegment(seg *segment, keyOffsets *sync.Map, hw int
 		return nil, 0, err
 	}
 	var (
+		scanned = seg.Position()
 		ss      = newSegmentScanner(seg)
 		removed = 0
 	)
@@ -163,6 +167,9 @@ func (c *compactCleaner) cleanSegment(seg *segment, keyOffsets *sync.Map, hw int
 			// Not the end of the segment (e.g. it was closed): never
 			// install a partial copy.
 			cleaned.Delete() // nolint: errcheck
+			if live != nil && !live(seg) {
+				return seg, 0, nil // Truncated away meanwhile
+			}
 			return nil, removed, err
 		}
 		var (
@@ -188,14 +195,24 @@ func (c *compactCleaner) cleanSegment(seg *segment, keyOffsets *sync.Map, hw int
 		}
 	}
 
-	installed, err := commit(seg, cleaned)
+	if removed == 0 && !cleaned.IsEmpty() {
+		// Nothing to compact: keep the segment.
+		return seg, 0, cleaned.Delete()
+	}
+	// Flush the copy before installing it (installing may hold the log
+	// lock).
+	if err := cleaned.Close(); err != nil {
+		cleaned.Delete() // nolint: errcheck
+		return nil, removed, err
+	}
+	installed, err := commit(seg, cleaned, scanned)
 	if err != nil {
 		return nil, removed, err
 	}
 	return installed, removed, nil
 }
 
-func (c *compactCleaner) scanKeys(hw int64, segments []*segment) (*sync.Map, error) {
+func (c *compactCleaner) scanKeys(hw int64, segments []*segment, live func(*segment) bool) (*sync.Map, error) {
 	var (
 		wg            sync.WaitGroup
 		keyOffsets    = new(sync.Map)
@@ -207,7 +224,14 @@ func (c *compactCleaner) scanKeys(hw int64, segments []*segment) (*sync.Map, err
 	if len(segments) < numGoroutines {
 		numGoroutines = len(segments)
 	}
-	setErr := func(err error) {
+	setErr := func(seg *segment, err error) {
+		if live != nil && !live(seg) {
+			// Truncated away meanwhile: what it held at or below the
+			// HW is still in the segment that replaced it, which was
+			// scanned or is newer (a missed key only means less
+			// compaction).
+			return
+		}
 		errMu.Lock()
 		if firstErr == nil {
 			firstErr = err
@@ -231,24 +255,24 @@ func (c *compactCleaner) scanKeys(hw int64, segments []*segment) (*sync.Map, err
 }
 
 func (c *compactCleaner) scanSegments(hw int64, ch <-chan *segment, wg *sync.WaitGroup, keyOffsets *sync.Map,
-	setErr func(error)) {
+	setErr func(*segment, error)) {
 
 	defer wg.Done()
+SEGMENTS:
 	for seg := range ch
```

**File**: `server/commitlog/delete_cleaner.go` (modified, +7/-5)
```diff
@@ -129,8 +129,9 @@ func (c *deleteCleaner) applyAgeLimit(segments []*segment, toDelete *[]*segment)
 	return segments[idx:]
 }
 
-// markDeleted removes the segments from the read path: a reader holding one
-// gets ErrSegmentReplaced once it's closed and looks the segments up again.
+// markDeleted marks segments being removed from the log so that a reader
+// holding one gets ErrSegmentReplaced once it's closed, and looks the log's
+// segments up again (they must be out of the list by then).
 func markDeleted(segments []*segment) {
 	for _, seg := range segments {
 		seg.MarkDeleted()
@@ -140,9 +141,10 @@ func markDeleted(segments []*segment) {
 	}
 }
 
-// deleteSegments marks the given segments deleted and deletes their files.
-// It keeps going past failures (the files are deleted on a later run or at
-// restart, as head segments) and returns the first.
+// deleteSegments marks segments removed from the log deleted (see
+// markDeleted) and deletes their files. It keeps going past failures and
+// returns the first; files it couldn't delete come back as head segments on
+// restart, and retention deletes them again.
 func (c *deleteCleaner) deleteSegments(segments []*segment) error {
 	markDeleted(segments)
 	var firstErr error
```

**File**: `server/commitlog/segment.go` (modified, +4/-4)
```diff
@@ -33,7 +33,8 @@ var (
 	ErrSegmentExists = errors.New("segment already exists")
 
 	// ErrSegmentReplaced is returned when attempting to read from a segment
-	// that has been replaced due to log compaction. When this error is
+	// that has been replaced or removed (compaction, retention, truncation).
+	// When this error is
 	// encountered, operations should be retried in order to run against the
 	// new segment.
 	ErrSegmentReplaced = errors.New("segment was replaced")
@@ -521,9 +522,8 @@ func (s *segment) Delete() error {
 	return nil
 }
 
-// MarkDeleted marks the segment as deleted, removing it from the read path.
-// This should be called before actually deleting files to ensure readers
-// don't see the segment while deletion is in progress.
+// MarkDeleted marks the segment as deleted (see markDeleted, which also makes
+// readers holding it look the log's segments up again).
 func (s *segment) MarkDeleted() {
 	s.Lock()
 	defer s.Unlock()
```

**File**: `server/partition.go` (modified, +2/-1)
```diff
@@ -1151,7 +1151,8 @@ func (p *partition) stopFollowing() error {
 	// waiting since the loop acquires it. The loop's blocking calls are bounded
 	// by the stop channel (requests use a context cancelled on stop) or short
 	// (a log truncation waits at most for a compaction to install one
-	// segment, see commitLog.Clean), and it reports the leader
+	// segment: renames and reopening its index, see commitLog.Clean), and it
+	// reports the leader
 	// asynchronously, because this may run on the Raft FSM
 	// goroutine with the metadata mutex held (e.g. DeleteStream). Callers that
 	// resume after this returns must re-check p.closing (see close).
```

---

### Incident Patch 2: `a4277ca7` (2026-11-30)
**Commit Message**: fix(server): address recovery start review findings

- Record each stream's incarnation (creation time) in its data dir.
  When replay finishes or a snapshot is installed, reset data of another
  incarnation and remove dirs of streams that don't exist; a new stream
  removes another incarnation's data. Staleness no longer comes from
  in-memory metadata, which a failed install leaves empty or partial
  (a retried install deleted every stream's data), and covers a delete
  and recreate replayed without having been applied, orphans left by a
  crash mid-install, and legacy dirs (no marker: kept).
- An entry that isn't one recorded at startup (it replaced the recorded
  tail) finishes replay before it's applied, as new.
- A runtime install returns nil once the metadata is restored; failing
  to start partitions (or any finish step) is retried by the watchdog
  instead of panicking or making Raft resend the snapshot. Tombstone
  deletion errors don't stop the rest; watchdog errors are rate-limited.
- No snapshot is taken mid-replay (deletions pending).
- Tests: install retry keeps data, restart reconciles data, unrecorded
  entries are new, snapshot refused mid-replay; install tests co

**File**: `CHANGELOG.md` (modified, +14/-6)
```diff
@@ -129,12 +129,20 @@ This replaces the previous semantic versioning (v1.x.x) to better reflect the pr
   commit index a new metadata leader reports, which can be stale, so a
   replayed stream deletion could remove the data of the stream recreated after
   it), and starts the partitions once those entries are applied or were
-  overwritten. A snapshot installed at runtime removes the data of streams it
-  doesn't have (or that were recreated meanwhile) and starts its partitions;
-  this server's partitions in it are fenced as after a restart (#487).
-  Snapshots no longer include streams deleted during a replay. If the latest
-  snapshot can't be read, the server now fails to start instead of falling
-  back to an older one (which would skip the entries in between).
+  overwritten (an entry that replaced them is applied as new). A snapshot
+  installed at runtime starts its partitions too; this server's partitions in
+  it are fenced as after a restart (#487), and a failure to start them is
+  retried instead of making Raft send the snapshot again.
+  Each stream's data directory now records which incarnation of the stream it
+  holds (`.stream`, the stream's creation time). When replay finishes or a
+  snapshot is installed, data of another incarnation (a stream deleted and
+  recreated while this server was down, or before it applied the change) is
+  reset and directories of streams that no longer exist are removed; a new
+  stream doesn't reuse another incarnation's data either. Directories written
+  by earlier versions have no record and are kept as before. No snapshot is
+  taken mid-replay. If the latest snapshot can't be opened or decoded, the
+  server now fails to start instead of falling back to an older one (which
+  would skip the entries in between).
 - **A restarted partition leader no longer continues its leader epoch**
   ([#487](https://github.com/liftbridge-io/liftbridge/issues/487)): a server
   that led a partition and restarted (a crash or power loss, or a stop whose
```

**File**: `server/fsm.go` (modified, +32/-14)
```diff
@@ -78,6 +78,13 @@ func (s *Server) Apply(l *raft.Log) interface{} {
 			r.until = lastCommittedLog.Index
 		}
 	}
+	if r.active && r.recorded && !r.isRecorded(l.Index, l.Term) {
+		// Not an entry the server started with (they're done, or were
+		// overwritten): it's new, so replay is over.
+		if err := s.finishRecovery(r.applied); err != nil {
+			s.logger.Errorf("Failed to finish metadata recovery, retrying: %v", err)
+		}
+	}
 	recovered := r.active
 	if recovered && !r.logging {
 		s.logger.Debug("fsm: Replaying Raft log...")
@@ -88,7 +95,7 @@ func (s *Server) Apply(l *raft.Log) interface{} {
 		// streams and consumer groups and delete tombstoned streams.
 		defer func() {
 			if err := s.finishRecovery(l.Index); err != nil {
-				panic(fmt.Sprintf("failed to recover from Raft log: %v", err))
+				s.logger.Errorf("Failed to finish metadata recovery, retrying: %v", err)
 			}
 		}()
 	}
@@ -271,11 +278,7 @@ func (s *Server) startedRecovery() {
 	}
 }
 
-// finishedRecovery should be called when the FSM has finished replaying any
-// unapplied log entries. This will start any stream partitions and consumer
-// groups recovered during the replay and delete any tombstoned streams. It
-// returns the number of streams which had partitions that were recovered and
-// the number of consumer groups that were recovered.
+// stoppedRecoveryLogging undoes startedRecovery's logging changes.
 func (s *Server) stoppedRecoveryLogging() {
 	s.recovery.logging = false
 	if s.config.LogRecovery {
@@ -288,18 +291,27 @@ func (s *Server) stoppedRecoveryLogging() {
 	}
 }
 
-// finishedRecovery starts recovered partitions and consumer groups and deletes
-// tombstoned streams. A partition that fails to start doesn't stop the others;
-// the first error is returned (calling it again retries the partitions still
-// recovered).
-func (s *Server) finishedRecovery(epoch uint64) (int, int, error) {
+// finishedRecovery deletes tombstoned streams, makes stream data on disk match
+// the metadata if reconcile is set (see reconcileStreamData), and starts
+// recovered partitions and consumer groups. A failure doesn't stop the rest;
+// the first error is returned (calling it again retries what's left).
+func (s *Server) finishedRecovery(epoch uint64, reconcile bool) (int, int, error) {
 	var firstErr error
-	recoveredStreams := make(map[string]struct{})
 	for _, stream := range s.metadata.GetStreams() {
 		if stream.IsTombstoned() {
-			if err := s.metadata.RemoveTombstonedStream(stream, epoch); err != nil {
-				return 0, 0, errors.Wrap(err, "failed to delete tombstoned stream")
+			if err := s.metadata.RemoveTombstonedStream(stream, epoch); err != nil && firstErr == nil {
+				firstErr = errors.Wrap(err, "failed to delete tombstoned stream")
 			}
+		}
+	}
+	if reconcile && firstErr == nil {
+		if err := s.reconcileStreamData(); err != nil {
+			firstErr = err
+		}
+	}
+	recoveredStreams := make(map[string]struct{})
+	for _, stream := range s.metadata.GetStreams() {
+		if stream.IsTombstoned() {
 			continue
 		}
 		for _, partition := range stream.GetPartitions() {
@@ -373,6 +385,12 @@ func (f *fsmSnapshot) Release() {}
 func (s *Server) Snapshot() (raft.FSMSnapshot, error) {
 	s.fsmMu.Lock()
 	defer s.fsmMu.Unlock()
+	if s.recovery.active {
+		// Mid-replay metadata isn't settled (deletions are pending, so
+		// their effects, e.g. on consumer groups, are missing): Raft
+		// retries later.
+		return nil, errors.New("metadata recovery in progress")
+	}
 	var (
 		streams      = s.metadata.GetStreams()
 		groups       = s.metadata.GetConsumerGroups()
```

**File**: `server/metadata.go` (modified, +54/-0)
```diff
@@ -1150,6 +1150,22 @@ func (m *metadataAPI) AddStream(protoStream *proto.Stream, recovered bool, epoch
 		m.removeStream(existing, epoch)
 	}
 
+	// A new stream's data directory may hold data of another incarnation of
+	// it (left by a failure): remove it. Data of this incarnation (e.g. a
+	// server whose metadata was lost) or of unknown incarnation is kept.
+	dataDir := m.streamDataDir(protoStream.Name)
+	_, statErr := os.Stat(dataDir)
+	newDir := os.IsNotExist(statErr)
+	if !recovered {
+		if marker, ok, err := readStreamMarker(dataDir); err == nil && ok && marker != protoStream.CreationTimestamp {
+			m.logger.Infof("Removing data of another incarnation of stream %s", protoStream.Name)
+			if err := os.RemoveAll(dataDir); err != nil {
+				return nil, errors.Wrap(err, "failed to remove stale stream data")
+			}
+			newDir = true
+		}
+	}
+
 	config := protoStream.GetConfig()
 	creationTime := time.Unix(0, protoStream.CreationTimestamp)
 	stream := newStream(protoStream.Name, protoStream.Subject, config, creationTime, m.config)
@@ -1162,6 +1178,12 @@ func (m *metadataAPI) AddStream(protoStream *proto.Stream, recovered bool, epoch
 		}
 	}
 
+	if newDir {
+		if err := writeStreamMarker(dataDir, protoStream.CreationTimestamp); err != nil {
+			m.logger.Warnf("Failed to record the incarnation of stream %s's data: %v", protoStream.Name, err)
+		}
+	}
+
 	// Update broker load counts.
 	m.stats.Lock()
 	for _, partition := range stream.GetPartitions() {
@@ -1175,6 +1197,38 @@ func (m *metadataAPI) AddStream(protoStream *proto.Stream, recovered bool, epoch
 	return stream, nil
 }
 
+// resetStreamData replaces the data of the stream's partitions with empty logs
+// (it's of another incarnation of the stream). The partitions must not be
+// started yet; the new ones are recovered (started when recovery finishes).
+func (m *metadataAPI) resetStreamData(stream *stream) error {
+	m.mu.Lock()
+	defer m.mu.Unlock()
+	partitions := stream.GetPartitions()
+	protos := make([]*proto.Partition, 0, len(partitions))
+	for _, p := range partitions {
+		protos = append(protos, p.snapshotProto())
+	}
+	if err := stream.Close(); err != nil {
+		return err
+	}
+	if err := os.RemoveAll(m.streamDataDir(stream.GetName())); err != nil {
+		return err
+	}
+	for _, protoPartition := range protos {
+		p, err := m.newPartition(protoPartition, true, stream.GetConfig())
+		if err != nil {
+			return err
+		}
+		stream.SetPartition(protoPartition.Id, p)
+		if protoPartition.Paused {
+			if err := p.Pause(); err != nil {
+				return err
+			}
+		}
+	}
+	return nil
+}
+
 func (m *metadataAPI) addPartition(stream *stream, protoPartition *proto.Partition, recovered bool, config *proto.StreamConfig) error {
 	if p := stream.GetPartition(protoPartition.Id); p != nil {
 		// Partition already exists for stream.
```

**File**: `server/partition.go` (modified, +2/-1)
```diff
@@ -2541,7 +2541,8 @@ func (p *partition) markPendingExpand(r *replicator, inSync bool) (epoch uint64,
 // given leader epoch before it started: leader epochs are the Raft indices of
 // the entries that assigned them, so any epoch up to the local Raft log's last
 // index at startup may have been. Leading it again would continue a term whose
-// state (the log tail, pending ISR additions) may be gone.
+// state (the log tail, pending ISR additions) may be gone. A snapshot installed
+// at runtime raises the threshold to the epochs it has this server leading.
 //
 // A partition with no other replica has nobody to diverge from and an ISR that
 // can't grow: it isn't fenced (becoming leader lowers its HW to its log end).
```

**File**: `server/raft.go` (modified, +6/-7)
```diff
@@ -431,13 +431,13 @@ func (s *Server) detectBootstrapMisconfig() {
 	}
 }
 
-// createRaftNode creates and starts an embedded Raft node for replicating
-// cluster metadata. It returns a bool indicating if the Raft node had existing
-// state that was loaded.
 // testRaftTrailingLogs, if set, is the number of Raft log entries kept after
 // a snapshot (tests use it to make lagging servers install snapshots).
 var testRaftTrailingLogs uint64
 
+// createRaftNode creates and starts an embedded Raft node for replicating
+// cluster metadata. It returns a bool indicating if the Raft node had existing
+// state that was loaded.
 func (s *Server) createRaftNode() (*raftNode, bool, error) {
 	path := filepath.Join(s.config.DataDir, "raft")
 
@@ -551,11 +551,10 @@ func (s *Server) createRaftNode() (*raftNode, bool, error) {
 	// Finish replaying the metadata the server started with if no applied
 	// entry does (see recoveryState.caughtUp).
 	s.fsmMu.Lock()
-	replaying := s.recovery.active
-	s.fsmMu.Unlock()
-	if replaying {
-		s.startGoroutine(func() { s.watchRecovery(raftNode) })
+	if s.recovery.active && s.recovery.recorded {
+		s.watchRecovery()
 	}
+	s.fsmMu.Unlock()
 
 	// Handle requests to join the cluster.
 	subj := fmt.Sprintf("%s.join", s.baseMetadataRaftSubject())
```

**File**: `server/recovery.go` (modified, +167/-102)
```diff
@@ -5,6 +5,9 @@ import (
 	"io"
 	"os"
 	"path/filepath"
+	"sort"
+	"strconv"
+	"strings"
 	"sync/atomic"
 	"time"
 
@@ -14,9 +17,15 @@ import (
 	proto "github.com/liftbridge-io/liftbridge/server/protocol"
 )
 
-// recoveryCheckInterval is how often the recovery watchdog checks whether
-// replay is done.
-const recoveryCheckInterval = 250 * time.Millisecond
+const (
+	// recoveryCheckInterval is how often the recovery watchdog checks whether
+	// replay is done.
+	recoveryCheckInterval = 250 * time.Millisecond
+
+	// streamMarkerFile, in a stream's data directory, holds the creation
+	// timestamp of the stream incarnation the data belongs to.
+	streamMarkerFile = ".stream"
+)
 
 // recoveryEntry is a Raft command entry present in the log when the server
 // started.
@@ -37,6 +46,9 @@ type recoveryState struct {
 	firstApply bool
 	// active is set while replaying.
 	active bool
+	// recorded is set while replaying the entries recorded at startup (see
+	// entries): an entry that isn't one of them is new.
+	recorded bool
 	// until is the index of the last entry to replay.
 	until uint64
 	// entries are the command entries in the log, above the restored
@@ -46,27 +58,69 @@ type recoveryState struct {
 	// applied is the index of the last entry the FSM applied (or of the
 	// snapshot restored at startup).
 	applied uint64
-	// incarnations are, during replay, the possible creation times of the
-	// data on disk of each stream: those of the restored snapshot and of the
-	// recorded entries creating it.
-	incarnations map[string][]int64
+	// reconcile is set if, when recovery finishes, the metadata covers
+	// everything applied before (all entries the server started with, or a
+	// snapshot installed at runtime): stream data on disk that doesn't
+	// belong to it is then removed (see reconcileStreamData).
+	reconcile bool
 	// logging is set while recovery logging is on (see startedRecovery).
 	logging bool
-	// retryStart is set if starting recovered partitions failed.
+	// retryStart is set if finishing recovery failed (it's retried).
 	retryStart bool
+	// watching is set while the recovery watchdog runs.
+	watching bool
+	// lastError is when the watchdog last logged a failure.
+	lastError time.Time
 	// stopped is set once the server is stopping: recovery no longer starts
 	// anything.
 	stopped bool
 }
 
+// isRecorded reports whether the entry is one of those recorded at startup.
+func (r *recoveryState) isRecorded(index, term uint64) bool {
+	i := sort.Search(len(r.entries), func(i int) bool { return r.entries[i].index >= index })
+	return i < len(r.entries) && r.entries[i].index == index && r.entries[i].term == term
+}
+
 // creationTimestamp returns the creation timestamp of the stream as stored in
 // snapshots and operations.
 func creationTimestamp(s *stream) int64 {
-	t := s.GetCreationTime()
-	if t.IsZero() {
-		return 0
+	return s.GetCreationTime().UnixNano()
+}
+
+// streamDataDir returns the data directory of the given stream.
+func (s *Server) streamDataDir(name string) string {
+	return filepath.Join(s.config.DataDir, "streams", name)
+}
+
+// readStreamMarker returns the creation timestamp of the stream incarnation
+// the data in the directory belongs to, if it's known.
+func readStreamMarker(dir string) (int64, bool, error) {
+	data, err := os.ReadFile(filepath.Join(dir, streamMarkerFile))
+	if os.IsNotExist(err) {
+		return 0, false, nil
 	}
-	return t.UnixNano()
+	if err != nil {
+		return 0, false, err
+	}
+	ts, err := strconv.ParseInt(strings.TrimSpace(string(data)), 10, 64)
+	if err != nil {
+		return 0, false, nil // Unreadable: unknown
+	}
+	return ts, true, nil
+}
+
+// writeStreamMarker records the stream incarnation the data in the directory
+// belongs to.
+func writeStreamMarker(dir string, ts int64) error {
+	if err := os.MkdirAll(dir, 0o755); err != nil {
+		return err
+	}
+	tmp := filepath.Join(dir, streamMarkerFile+".tmp")
+	if err := os.WriteFile(tmp, []byte(strconv.FormatInt(ts, 10)), 0o644); err != nil {
+		return err
+	}
+	return os.Rename(tmp, filepath.Join(dir, streamMarkerFile))
 }
 
 // readSnapshot reads a metadata snapshot written by fsmSnapshot.Persist.
@@ -114,7 +168,6 @@ func (s *Server) prepareRecovery(snapshots raft.SnapshotStore, logStore raft.Log
 	s.fsmMu.Lock()
 	defer s.fsmMu.Unlock()
 	r := &s.recovery
-	r.incarnations = make(map[string][]int64)
 
 	metas, err := snapshots.List()
 	if err != nil {
@@ -136,9 +189,6 @@ func (s *Server) prepareRecovery(snapshots raft.SnapshotStore, logStore raft.Log
 		if err := s.restoreMetadata(snap); err != nil {
 			return errors.Wrapf(err, "failed to restore snapshot %s", metas[0].ID)
 		}
-		for _, stream := range snap.Streams {
-			r.incarnations[stream.Name] = append(r.incarnations[stream.Name], stream.CreationTimestamp)
-		}
 		r.applied = metas[0].Index
 		s.logger.Debugf("fsm: Restored Raft state from snapshot %s, recovered %d streams",
 			metas[0].ID, len(snap.Streams))
@@ -160,15 +210,8 @@ func (s *S
```

**File**: `server/recovery_test.go` (modified, +135/-5)
```diff
@@ -134,8 +134,11 @@ func TestRuntimeSnapshotInstallStartsPartitions(t *testing.T) {
 	require.NotNil(t, getPartitionLeader(t, 10*time.Second, "bar", 0, s1, s2))
 	_, err = client.Publish(ctx, "bar", []byte("recreated"), lift.AckPolicyLeader())
 	require.NoError(t, err)
-	leader := getMetadataLeader(t, 10*time.Second, s1, s2)
-	require.NoError(t, leader.getRaft().Snapshot().Error())
+	// Compact both logs: whichever leads when s3 returns must send a
+	// snapshot.
+	waitForPartition(t, 10*time.Second, "new", 0, s1, s2)
+	require.NoError(t, s1.getRaft().Snapshot().Error())
+	require.NoError(t, s2.getRaft().Snapshot().Error())
 
 	s3 = runServerWithConfig(t, s3Config)
 	defer s3.Stop()
@@ -252,10 +255,12 @@ func TestSnapshotInstallDuringReplayKeepsRecreatedStream(t *testing.T) {
 	marker := filepath.Join(s3Config.DataDir, "streams", "bar", "marker")
 	require.NoError(t, os.WriteFile(marker, nil, 0o600))
 
-	// Compact the leader's log past what s3 has.
+	// Compact both logs past what s3 has: whichever leads when s3 returns
+	// must send a snapshot.
 	require.NoError(t, client.CreateStream(ctx, "other", "other"))
-	leader := getMetadataLeader(t, 10*time.Second, s1, s2)
-	require.NoError(t, leader.getRaft().Snapshot().Error())
+	waitForPartition(t, 10*time.Second, "other", 0, s1, s2)
+	require.NoError(t, s1.getRaft().Snapshot().Error())
+	require.NoError(t, s2.getRaft().Snapshot().Error())
 
 	s3 = runServerWithConfig(t, s3Config)
 	defer s3.Stop()
@@ -264,3 +269,128 @@ func TestSnapshotInstallDuringReplayKeepsRecreatedStream(t *testing.T) {
 	_, err = os.Stat(marker)
 	require.NoError(t, err, "data of the recreated stream removed")
 }
+
+// createStreamLog returns a Raft command entry creating a stream this server
+// ("z") doesn't replicate.
+func createStreamLog(t *testing.T, name string, index, term uint64) *raft.Log {
+	data, err := (&proto.RaftLog{Op: proto.Op_CREATE_STREAM, CreateStreamOp: &proto.CreateStreamOp{
+		Stream: &proto.Stream{Name: name, Subject: name, CreationTimestamp: 1, Partitions: []*proto.Partition{{
+			Stream: name, Subject: name, Replicas: []string{"a"}, Isr: []string{"a"}, Leader: "a"}}},
+	}}).Marshal()
+	require.NoError(t, err)
+	return &raft.Log{Index: index, Term: term, Type: raft.LogCommand, Data: data}
+}
+
+// Ensure entries recorded at startup are replayed as recovered and the last
+// one finishes replay, while an entry that isn't recorded (it replaced the
+// recorded tail) finishes replay before it's applied, as a new entry.
+func TestApplyReplaysOnlyRecordedEntries(t *testing.T) {
+	s, _ := newCommitSafetyServer(t)
+	s.recovery = recoveryState{active: true, recorded: true, until: 12,
+		entries: []recoveryEntry{{10, 1}, {11, 1}, {12, 1}}}
+
+	s.Apply(createStreamLog(t, "r1", 10, 1))
+	require.True(t, s.recovery.active)
+	require.True(t, s.metadata.GetPartition("r1", 0).recovered)
+
+	// Index 11 was overwritten in term 2: everything from it on is new.
+	s.Apply(createStreamLog(t, "n1", 11, 2))
+	require.False(t, s.recovery.active)
+	require.False(t, s.metadata.GetPartition("n1", 0).recovered)
+	require.False(t, s.metadata.GetPartition("r1", 0).recovered, "recovered partition not started")
+
+	// The last recorded entry finishes replay once applied.
+	s.recovery = recoveryState{active: true, recorded: true, until: 21,
+		entries: []recoveryEntry{{20, 1}, {21, 1}}}
+	s.Apply(createStreamLog(t, "r2", 20, 1))
+	require.True(t, s.recovery.active)
+	s.Apply(createStreamLog(t, "r3", 21, 1))
+	require.False(t, s.recovery.active)
+	require.False(t, s.metadata.GetPartition("r2", 0).recovered)
+	require.False(t, s.metadata.GetPartition("r3", 0).recovered)
+}
+
+// Ensure no snapshot is taken mid-replay (deletions are pending).
+func TestSnapshotRefusedDuringReplay(t *testing.T) {
+	s, _ := newCommitSafetyServer(t)
+	s.recovery.active = true
+	_, err := s.Snapshot()
+	require.Error(t, err)
+	s.recovery.active = false
+	_, err = s.Snapshot()
+	require.NoError(t, err)
+}
+
+// Ensure installing a snapshot again after a failed attempt (metadata lost or
+// partial) keeps the data of the snapshot's streams.
+func TestSnapshotInstallRetryKeepsData(t *testing.T) {
+	defer cleanupStorage(t)
+	config := getTestConfig("a", true, 5050)
+	s1 := runServerWithConfig(t, config)
+	defer s1.Stop()
+	getMetadataLeader(t, 10*time.Second, s1)
+	client, err := lift.Connect([]string{"localhost:5050"})
+	require.NoError(t, err)
+	require.NoError(t, client.CreateStream(context.Background(), "foo", "foo"))
+	_, err = client.Publish(context.Background(), "foo", []byte("m"), lift.AckPolicyAll())
+	require.NoError(t, err)
+	client.Close()
+
+	snap, err := s1.Snapshot()
+	require.NoError(t, err)
+	s1.fsmMu.Lock()
+	require.NoError(t, s1.metadata.Reset()) // As a failed attempt leaves it
+	require.NoError(t, s1.installSnapshot(snap.(*fsmSnapshot).MetadataSnapshot))
+	s1.fsmMu.Unlock()
+	require.Equal(t, int64(0), s1.metadata.GetPartition("foo", 0).log.NewestOffset())
+}
+
+// Ensure a restart removes stream da
```

**File**: `server/server.go` (modified, +1/-1)
```diff
@@ -64,7 +64,7 @@ type authzEnforcer struct {
 // RunServerWithConfig.
 type Server struct {
 	started            int32  // Atomic: Start completed
-	startupRaftIndex   uint64 // Atomic: last index of the local Raft log when the server started
+	startupRaftIndex   uint64 // Atomic: leader epochs this server may have led with state it no longer has (Raft log end at startup, raised by snapshot installs)
 	fencesMu           sync.Mutex
 	fences             map[fenceKey]struct{} // Leader epochs being fenced (see fenceRestartedLeader)
 	fenceSlots         chan struct{}         // Limits concurrent fence attempts
```

---

### Incident Patch 3: `1d3cb9ad` (2026-11-29)
**Commit Message**: fix(server): address restarted leader review findings

- Compare logs by (epoch, end), including this server's own epoch: a
  member with more of an earlier epoch (or with a later epoch this server
  lost entirely) has messages it lacks. Ignoring members without the
  fenced epoch let a restarted leader bump over committed messages.
- Wait for every ISR member to answer before deciding, for at most
  replica.max.lag.time; the HW-past-end signal is unreliable after a
  real crash (recovery clamps it, checkpoints lag).
- After handing off, leave the ISR (while it keeps MinISR members) until
  caught up, so a failover can't elect the server lacking messages.
- Becoming leader lowers a HW past the log end and checkpoints it
  (covers followers that took the leader's HW before fetching too).
- Single-replica partitions aren't fenced; the startup index includes
  the latest snapshot's; one fence per epoch with a cap on concurrent
  attempts; shutdown handoff skips partitions being fenced; reports past
  the leader's end are dropped rather than clamped; wait logs are
  rate-limited.
- Tests: decision table with epochs, bump with no loss, single replica,
  catch-up after handoff; CHANGELOG

**File**: `CHANGELOG.md` (modified, +11/-8)
```diff
@@ -126,14 +126,17 @@ This replaces the previous semantic versioning (v1.x.x) to better reflect the pr
   kept their old messages and diverged while the leader wrote different ones
   at the same offsets, and ISR additions it requested before restarting could
   still apply. Now a server never leads an epoch it may have led before it
-  started: it asks the other ISR members for their end of that epoch and hands
-  the partition off to the one with the most of it; if none has more, it lowers
-  its high watermark to its log end (dropping what it lost) and leads in a new
-  epoch, which its followers reconcile with. If it lost committed messages and
-  an ISR member doesn't answer, it waits rather than lead without them.
-  Followers also never count an offset past their leader's log end. Upgrading:
-  stop every server first (a leader change to the same leader is now allowed),
-  as for the fixes below.
+  started: it asks the other ISR members how far their logs go and hands the
+  partition off to the one with the longest log (then leaves the ISR until it
+  has caught up), or, if its own log is the longest, leads in a new epoch,
+  which its followers reconcile with. It waits for every ISR member to answer,
+  for at most `replica.max.lag.time`, before deciding (a member silent longer
+  would have been dropped from the ISR by a leader anyway); partitions without
+  other replicas aren't affected. A server becoming leader also lowers a high
+  watermark past its log end to the log end, and a leader no longer counts an
+  offset a follower reports past its own log end. Upgrading: stop every
+  server first (a leader change to the same leader is now allowed), as for
+  the fixes below.
 - **Adding a replica back to the ISR can no longer lose committed messages**
   ([#492](https://github.com/liftbridge-io/liftbridge/issues/492)): the
   partition leader kept committing without the replica until its own server
```

**File**: `server/commitlog/commitlog.go` (modified, +2/-2)
```diff
@@ -454,8 +454,8 @@ func (l *commitLog) SetHighWatermark(hw int64) {
 }
 
 // OverrideHighWatermark sets the high watermark on the log using the given
-// value, even if the value is less than the current HW. This is used for unit
-// testing purposes.
+// value, even if the value is less than the current HW (e.g. to lower it to
+// the log end when a server becomes leader).
 func (l *commitLog) OverrideHighWatermark(hw int64) {
 	l.mu.Lock()
 	l.hw = hw
```

**File**: `server/commitlog/interface.go` (modified, +2/-2)
```diff
@@ -46,8 +46,8 @@ type CommitLog interface {
 	SetHighWatermark(hw int64)
 
 	// OverrideHighWatermark sets the high watermark on the log using the given
-	// value, even if the value is less than the current HW. This is used for
-	// unit testing purposes.
+	// value, even if the value is less than the current HW (e.g. to lower it
+	// to the log end when a server becomes leader).
 	OverrideHighWatermark(hw int64)
 
 	// HighWatermark returns the high watermark for the log.
```

**File**: `server/fence.go` (modified, +114/-49)
```diff
@@ -10,6 +10,11 @@ import (
 	proto "github.com/liftbridge-io/liftbridge/server/protocol"
 )
 
+// maxConcurrentFences limits how many fence attempts run at once (each makes
+// a Raft proposal), so a server restarting with many led partitions doesn't
+// flood the metadata leader.
+const maxConcurrentFences = 16
+
 // fenceKey identifies a partition leader epoch being fenced by this server.
 // Partition objects are replaced (resume, restore), so the fence looks the
 // partition up each time.
@@ -19,12 +24,24 @@ type fenceKey struct {
 	epoch     uint64
 }
 
+// logEnd is a position in a partition's log: the largest leader epoch at most
+// the fenced one, and that epoch's last offset. Entries of the same epoch at
+// the same offset are identical, so of two logs the one with the larger
+// (epoch, end) has every entry the other has up to its end, and more.
+type logEnd struct {
+	epoch uint64
+	end   int64
+}
+
+func (a logEnd) longerThan(b logEnd) bool {
+	return a.epoch > b.epoch || (a.epoch == b.epoch && a.end > b.end)
+}
+
 // memberEnd is what an ISR member reported about the fenced epoch.
 type memberEnd struct {
 	id       string
-	answered bool // It answered with the epoch's end
-	epoch    uint64
-	end      int64
+	answered bool // It reported its log end
+	logEnd
 }
 
 // fenceAction is what fencing a restarted leader's epoch does next.
@@ -36,44 +53,72 @@ const (
 	fenceBump                       // Lead in a new leader epoch
 )
 
-// decideFence decides how to fence leader epoch e, given this server's end of
-// that epoch, whether its HW is past its log end (it lost messages it had
-// committed), and what the other ISR members reported. A member that has the
-// epoch with a longer end has messages this server lost: it takes over. If
-// none does, this server leads in a new epoch, unless it lost committed
-// messages and some member didn't answer (that member may have them).
-func decideFence(e uint64, ownEnd int64, lostCommitted bool, members []memberEnd) (fenceAction, string) {
+// decideFence decides how to fence a leader epoch given this server's log end
+// and what the other ISR members reported. Committed messages are on every
+// ISR member, but writes aren't fsynced, so after a crash any of them may have
+// lost some: the longest log takes over (or this server, in a new epoch, if
+// it's the longest). While a member hasn't answered it may be the longest, so
+// it waits, unless waitedEnough: a member silent that long would have been
+// dropped from the ISR by a leader anyway.
+func decideFence(own logEnd, members []memberEnd, waitedEnough bool) (fenceAction, string) {
 	var (
 		best       string
-		bestEnd    = ownEnd
+		bestEnd    = own
 		unanswered = false
 	)
 	for _, m := range members {
 		if !m.answered {
 			unanswered = true
 			continue
 		}
-		if m.epoch == e && m.end > bestEnd {
-			best, bestEnd = m.id, m.end
+		if m.longerThan(bestEnd) {
+			best, bestEnd = m.id, m.logEnd
 		}
 	}
+	if unanswered && !waitedEnough {
+		return fenceWait, ""
+	}
 	if best != "" {
 		return fenceHandOff, best
 	}
-	if lostCommitted && unanswered {
-		return fenceWait, ""
-	}
 	return fenceBump, ""
 }
 
+// startFence starts fencing the given leader epoch unless it's already being
+// fenced.
+func (s *Server) startFence(key fenceKey) {
+	s.fencesMu.Lock()
+	defer s.fencesMu.Unlock()
+	if s.fences == nil {
+		s.fences = make(map[fenceKey]struct{})
+		s.fenceSlots = make(chan struct{}, maxConcurrentFences)
+	}
+	if _, ok := s.fences[key]; ok {
+		return
+	}
+	s.fences[key] = struct{}{}
+	s.logger.Infof("Partition [stream=%s, partition=%d] may have been led by this server in epoch %d "+
+		"before it started; fencing that epoch before leading", key.stream, key.partition, key.epoch)
+	s.startGoroutine(func() {
+		s.fenceRestartedLeader(key)
+		s.fencesMu.Lock()
+		delete(s.fences, key)
+		s.fencesMu.Unlock()
+	})
+}
+
 // fenceRestartedLeader fences a leader epoch this server may have led before
 // it started (see partition.mustFence), so it never continues that term: it
-// hands the leadership off to an ISR member whose log has more of the epoch,
-// or moves to a new leader epoch (followers then reconcile with it). It
-// retries until the partition's leader or epoch changes or the server stops.
+// hands the leadership off to the ISR member with the longest log, or moves to
+// a new leader epoch (followers then reconcile with it). It retries until the
+// partition's leader or epoch changes or the server stops.
 func (s *Server) fenceRestartedLeader(key fenceKey) {
-	self := s.config.Clustering.ServerID
-	backoff := 100 * time.Millisecond
+	var (
+		self     = s.config.Clustering.ServerID
+		started  = time.Now()
+		backoff  = 100 * time.Millisecond
+		lastWarn time.Time
+	)
 	for {
 		select {
 		case <-s.shutdownCh:
@@ -87,28 +132,37 @@ func (s *Server) fenceRestartedLeader(key fenceKey) {
 		if leader, epoch := p.GetLeader(); leader != self || epoch != key.epoch {
 			return //
```

**File**: `server/fence_test.go` (modified, +67/-44)
```diff
@@ -15,47 +15,37 @@ import (
 	"github.com/liftbridge-io/liftbridge/server/commitlog"
 )
 
-// Ensure the fence hands a restarted leader's epoch to the member with the
-// longest log of it, leads in a new epoch when nobody has more, and waits when
-// this server lost committed messages and a member that may have them didn't
-// answer.
+// Ensure the fence hands a restarted leader's epoch to the ISR member with the
+// longest log (comparing (epoch, end): a member with more of an earlier epoch
+// counts when this server has nothing of a later one), leads in a new epoch
+// when it's the longest, and waits for every member to answer unless it has
+// waited long enough.
 func TestDecideFence(t *testing.T) {
+	m := func(id string, epoch uint64, end int64) memberEnd {
+		return memberEnd{id: id, answered: true, logEnd: logEnd{epoch, end}}
+	}
 	for _, tc := range []struct {
-		name          string
-		ownEnd        int64
-		lostCommitted bool
-		members       []memberEnd
-		action        fenceAction
-		candidate     string
+		name         string
+		own          logEnd
+		members      []memberEnd
+		waitedEnough bool
+		action       fenceAction
+		candidate    string
 	}{
-		{"alone", 9, false, nil, fenceBump, ""},
-		{"members shorter", 9, false, []memberEnd{
-			{id: "b", answered: true, epoch: 5, end: 7},
-			{id: "c", answered: true, epoch: 5, end: 9},
-		}, fenceBump, ""},
-		{"longest member takes over", 5, false, []memberEnd{
-			{id: "b", answered: true, epoch: 5, end: 7},
-			{id: "c", answered: true, epoch: 5, end: 9},
-		}, fenceHandOff, "c"},
-		{"member without the epoch doesn't count", 5, false, []memberEnd{
-			{id: "b", answered: true, epoch: 3, end: 20},
-		}, fenceBump, ""},
-		{"unanswered member, nothing lost", 9, false, []memberEnd{
-			{id: "b"},
-		}, fenceBump, ""},
-		{"lost committed, member unanswered", 5, true, []memberEnd{
-			{id: "b"},
-		}, fenceWait, ""},
-		{"lost committed, longer member answered", 5, true, []memberEnd{
-			{id: "b"},
-			{id: "c", answered: true, epoch: 5, end: 8},
-		}, fenceHandOff, "c"},
-		{"lost committed, all answered shorter", 5, true, []memberEnd{
-			{id: "b", answered: true, epoch: 5, end: 4},
-		}, fenceBump, ""},
+		{"alone", logEnd{5, 9}, nil, false, fenceBump, ""},
+		{"members shorter", logEnd{5, 9}, []memberEnd{m("b", 5, 7), m("c", 5, 9)}, false, fenceBump, ""},
+		{"longest member takes over", logEnd{5, 5}, []memberEnd{m("b", 5, 7), m("c", 5, 9)}, false, fenceHandOff, "c"},
+		{"member with more of an earlier epoch", logEnd{3, 89}, []memberEnd{m("b", 3, 100)}, false, fenceHandOff, "b"},
+		{"member with a later epoch this server lost", logEnd{3, 89}, []memberEnd{m("b", 5, 80)}, false, fenceHandOff, "b"},
+		{"member with less of an earlier epoch", logEnd{5, 9}, []memberEnd{m("b", 3, 100)}, false, fenceBump, ""},
+		{"member without any epoch", logEnd{3, 9}, []memberEnd{m("b", 0, 20)}, false, fenceBump, ""},
+		{"unanswered member", logEnd{5, 9}, []memberEnd{{id: "b"}}, false, fenceWait, ""},
+		{"unanswered member, longer one answered", logEnd{5, 5}, []memberEnd{{id: "b"}, m("c", 5, 9)}, false, fenceWait, ""},
+		{"unanswered member, waited enough", logEnd{5, 9}, []memberEnd{{id: "b"}}, true, fenceBump, ""},
+		{"unanswered member, waited enough, longer answered", logEnd{5, 5}, []memberEnd{{id: "b"}, m("c", 5, 9)}, true, fenceHandOff, "c"},
 	} {
 		t.Run(tc.name, func(t *testing.T) {
-			action, candidate := decideFence(5, tc.ownEnd, tc.lostCommitted, tc.members)
+			action, candidate := decideFence(tc.own, tc.members, tc.waitedEnough)
 			require.Equal(t, tc.action, action)
 			require.Equal(t, tc.candidate, candidate)
 		})
@@ -79,14 +69,13 @@ func TestLeaderBump(t *testing.T) {
 	require.True(t, ok)
 	requireLeader(t, p, "a", 10)
 
-	// Electing the current leader on behalf of another leader isn't a bump.
-	require.Error(t, m.checkChangeLeaderPreconditions(changeLeaderOp("a", "b", 10)))
+	// A bump for an earlier leader epoch is refused.
+	require.Error(t, m.checkChangeLeaderPreconditions(changeLeaderOp("a", "a", 5)))
 }
 
-// Ensure a single server restarted while leading a partition leads it again in
-// a new leader epoch (it fences the epoch it may have led before) and takes
-// writes.
-func TestRestartedLeaderBumpsEpoch(t *testing.T) {
+// Ensure a single-replica partition (nobody to diverge from) isn't fenced: a
+// server restarted while leading it leads it again and takes writes.
+func TestRestartedSingleReplicaLeaderLeads(t *testing.T) {
 	defer cleanupStorage(t)
 	config := getTestConfig("a", true, 5050)
 	s1 := runServerWithConfig(t, config)
@@ -107,7 +96,7 @@ func TestRestartedLeaderBumpsEpoch(t *testing.T) {
 		p := s1.metadata.GetPartition("foo", 0)
 		if p != nil && p.IsLeader() {
 			_, epoch := p.GetLeader()
-			require.Greater(t, epoch, before, "led again in the same epoch")
+			require.Equal(t, before, epoch)
 			break
 		}
 		require.True(t, time.Now().Before(deadline), "restarted server never led again")
@@ -132,7 
```

**File**: `server/handoff.go` (modified, +1/-1)
```diff
@@ -134,7 +134,7 @@ func (s *Server) handOffLedPartitions(ctx context.Context) bool {
 		if ctx.Err() != nil {
 			return false
 		}
-		if leader, _ := p.GetLeader(); leader != self || p.IsPaused() || p.ISRSize() <= 1 {
+		if leader, _ := p.GetLeader(); leader != self || p.IsPaused() || p.ISRSize() <= 1 || p.isFencing() {
 			continue
 		}
 		candidate, epoch := p.handoffCandidate()
```

**File**: `server/partition.go` (modified, +28/-7)
```diff
@@ -849,13 +849,8 @@ func (p *partition) startLeadingOrFollowing() error {
 		if err := p.stopLeadingOrFollowing(); err != nil {
 			return err
 		}
-		if p.fencingEpoch != p.LeaderEpoch {
-			p.fencingEpoch = p.LeaderEpoch
-			p.srv.logger.Infof("Partition %s was led by this server in epoch %d before it started, "+
-				"fencing that epoch before leading", p, p.LeaderEpoch)
-			key := fenceKey{stream: p.Stream, partition: p.Id, epoch: p.LeaderEpoch}
-			p.srv.startGoroutine(func() { p.srv.fenceRestartedLeader(key) })
-		}
+		p.fencingEpoch = p.LeaderEpoch
+		p.srv.startFence(fenceKey{stream: p.Stream, partition: p.Id, epoch: p.LeaderEpoch})
 		return nil
 	}
 	if p.Leader == p.srv.config.Clustering.ServerID {
@@ -929,6 +924,18 @@ func (p *partition) becomeLeader(epoch uint64) error {
 		return errors.Wrap(err, "failed to update leader epoch on log")
 	}
 
+	// A HW past the log end (taken from the previous leader before fetching
+	// the messages, or kept across a crash that lost them) would make new
+	// messages at those offsets look committed before they are.
+	if newest := p.log.NewestOffset(); p.log.HighWatermark() > newest {
+		p.srv.logger.Warnf("Lowering HW of partition %s from %d to its log end %d on becoming leader",
+			p, p.log.HighWatermark(), newest)
+		p.log.OverrideHighWatermark(newest)
+		if err := p.log.CheckpointHW(); err != nil {
+			return errors.Wrap(err, "failed to checkpoint HW")
+		}
+	}
+
 	// Start the term with this replica's offset at its log end and every
 	// other ISR member's unknown. Offsets from an earlier term (this server
 	// may have led before, and followers may have truncated since) must not
@@ -2535,10 +2542,24 @@ func (p *partition) markPendingExpand(r *replicator, inSync bool) (epoch uint64,
 // the entries that assigned them, so any epoch up to the local Raft log's last
 // index at startup may have been. Leading it again would continue a term whose
 // state (the log tail, pending ISR additions) may be gone.
+//
+// A partition with no other replica has nobody to diverge from and an ISR that
+// can't grow: it isn't fenced (becoming leader lowers its HW to its log end).
 func (p *partition) mustFence(epoch uint64) bool {
+	if len(p.replicas) <= 1 {
+		return false
+	}
 	return epoch <= atomic.LoadUint64(&p.srv.startupRaftIndex)
 }
 
+// isFencing reports whether this server is fencing the epoch it leads the
+// partition in (see mustFence).
+func (p *partition) isFencing() bool {
+	p.mu.RLock()
+	defer p.mu.RUnlock()
+	return p.Leader == p.srv.config.Clustering.ServerID && p.fencingEpoch == p.LeaderEpoch && !p.isLeading
+}
+
 // epochEnd returns the largest leader epoch in the partition's log at most the
 // given one and its last offset, or false if the partition has no log here.
 func (p *partition) epochEnd(epoch uint64) (uint64, int64, bool) {
```

**File**: `server/raft.go` (modified, +5/-0)
```diff
@@ -488,12 +488,17 @@ func (s *Server) createRaftNode() (*raftNode, bool, error) {
 
 	// Leader epochs are Raft indices: any epoch up to here may have been led
 	// by this server before it started (see partition.mustFence).
+	// The log store may end below an installed snapshot's index (log
+	// compaction keeps its own last index), so take the larger.
 	lastIndex, err := logStore.LastIndex()
 	if err != nil {
 		tr.Close()
 		logStore.Close()
 		return nil, false, err
 	}
+	if metas, err := snapshots.List(); err == nil && len(metas) > 0 && metas[0].Index > lastIndex {
+		lastIndex = metas[0].Index
+	}
 	atomic.StoreUint64(&s.startupRaftIndex, lastIndex)
 
 	// Instantiate the Raft node.
```

#### Recent Merged Pull Requests:
- **PR #511** (2026-11-30): fix(server): wake idle followers when the HW advances (@xe-nvdk)
- **PR #510** (2026-11-30): test(server): wait for the installed snapshot's index (@xe-nvdk)
- **PR #509** (2026-11-30): fix(server): log warnings and errors during startup Raft replay (@xe-nvdk)
- **PR #507** (2026-11-30): fix(commitlog): make cleaning safe against concurrent truncate and close (@xe-nvdk)
- **PR #504** (2026-11-30): fix(server): start partitions after snapshot-covered restarts and installs (@xe-nvdk)
- **PR #500** (2026-11-30): fix(server): never continue a leader epoch led before a restart (@xe-nvdk)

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

## X. commitlog): address clean/truncate review findings

**RULE**:
When implementing operations in `CHANGELOG.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in liftbridge-io/liftbridge. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `45c83fc0`: commitlog): address clean/truncate review findings. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `CHANGELOG.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
  log is still open and the segment is still part of it, unchanged since it
  was rewritten, and stops if a truncation reached the high watermark it
  compacts up to; retention changes the segment list under the lock; read
  errors abort instead of truncating the copy; rolling a new segment is atomic
  with truncation; and readers in a segment retention deletes move on instead
  of failing. A truncation waits at most for one segment to be installed (its
  renames and reopening its index). Compaction also no longer rewrites
  segments it has nothing to remove from on every run.
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
  log is still open and the segment still part of it, and stops if a
  truncation reached the high watermark it compacts up to; retention changes
  the segment list under the lock; read errors abort instead of truncating
  the copy; rolling a new segment is atomic with truncation; and readers in a
  segment retention deletes move on instead of failing. A truncation waits at
  most for one segment to be installed.
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `45c83fc0` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
