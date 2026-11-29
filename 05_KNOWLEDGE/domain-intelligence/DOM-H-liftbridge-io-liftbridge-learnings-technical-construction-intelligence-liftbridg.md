# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: liftbridge-io-liftbridge-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "liftbridge-io-liftbridge-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-11-29T23:20:48.587Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-liftbridge-io-liftbridge-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [liftbridge-io-liftbridge-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-11-29T23:20:48.587Z`  
> **Learning ID**: `LEARN-EVO-liftbridge-io-liftbridge-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), L (Deployment & Operations Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence), I (Content & Information Intelligence)
- **Confidence Rating**: 73%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from liftbridge-io-liftbridge-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/liftbridge-io-liftbridge-learnings.md`  
> **Source**: github ([https://github.com/liftbridge-io/liftbridge](https://github.com/liftbridge-io/liftbridge))  
> **Source Version**: `125e9129`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-11-29T23:20:42.471Z  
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
> **Harvest Timestamp**: 2026-11-29T23:20:42.464Z  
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
	"os"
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

### Incident Patch 1: `4259109a` (2026-11-28)
**Commit Message**: fix(server): keep follower truncation no worse than before in failure cases

Address review findings on the follower epoch truncation change.

- A follower term that never truncated against its leader (it couldn't
  reach it) ends by truncating to the HW, in stopFollowing, whatever
  comes next: leading, following another leader, closing or pausing.
  Retrying until stopped otherwise let the replica carry an uncommitted
  tail that diverges from what the skipped leader wrote into the next
  term, where the previous HW fallback happened to prevent that. The
  state is persisted as a marker file in the partition directory
  (written with the HW checkpointed first, fsynced with its directory),
  so a restart after a crash truncates to the same HW before any term
  starts. A leader term always removes the marker. Epoch-aware
  truncation (KIP-279) will replace this; tracked separately.
- Non-leaders stay silent on leader epoch offset requests instead of
  replying NotLeader. A request takes the first reply, so a stale
  server's immediate refusal beat the real leader's answer and followers
  reported a healthy leader. A server answers if it leads in the
  requester's epoch or a later o

**File**: `CHANGELOG.md` (modified, +22/-6)
```diff
@@ -26,9 +26,19 @@ This replaces the previous semantic versioning (v1.x.x) to better reflect the pr
   still reported after `clustering.replica.max.leader.timeout`.
 - **Old leaders could answer for the new leader**: a server that had lost
   leadership but not yet applied the change still answered leader epoch offset
-  requests with its own log end, which could include uncommitted messages. Only
-  the leader for the requester's leader epoch answers now; others reply "not
-  leader". Replicas on earlier versions get the previous behavior.
+  requests with its own log end, which could include uncommitted messages.
+  Requests now carry the requester's leader epoch, and only a server leading in
+  that epoch (or a later one) answers; anyone else stays silent, so a stale
+  server can't beat the real leader's answer either. Requests from replicas on
+  earlier versions are answered if leading, as before.
+- **A follower term that never reconciled with its leader ends by truncating
+  to the high watermark.** A follower that never reached its leader (and so
+  never truncated) could otherwise carry an uncommitted tail that diverges from
+  what that leader wrote into whatever comes next: leading, following a later
+  leader, or a restart. The partition truncates to its high watermark when such
+  a term ends, and a marker file in the partition directory makes a restart do
+  the same if the server stopped before that. This matches the previous
+  behavior for that case.
 - **Leader changes no longer block metadata updates**: follower truncation used
   to run inside the Raft FSM, blocking all metadata changes on the server while
   it waited for the new leader. It now runs in the follower's own goroutine.
@@ -37,9 +47,15 @@ This replaces the previous semantic versioning (v1.x.x) to better reflect the pr
   delaying commits for `AckPolicy_ALL` publishes. It now retries with a short
   backoff (50 ms up to 1 s).
 - **Stopping a follower now waits for its replication loop**, so it never
-  overlaps the next leader or follower term, and partitions stop leading or
-  following before their log is closed or deleted. A follower appending to a
-  closed log during shutdown or stream deletion could panic.
+  overlaps the next leader or follower term. Closing or deleting a partition
+  stops it and, if that succeeded, waits for all of its leader and follower
+  goroutines (including a term being stopped concurrently by a leader change)
+  before closing or deleting the log. A follower appending to a closed log during shutdown or
+  stream deletion could panic.
+- **Leader failover needed a fresh quorum only once**: after a partition or
+  consumer group failover, the witnesses that triggered it were kept, so a
+  single report about the next leader triggered another failover without a
+  quorum. Witnesses now reset after each failover.
 - **Partition leader step-down didn't wait for its goroutines**: the helpers
   that register partition goroutines took their `sync.WaitGroup` by value
   (since 2022), so a partition stepping down as leader returned without waiting
```

**File**: `server/commitlog/commitlog.go` (modified, +12/-0)
```diff
@@ -829,6 +829,18 @@ func (l *commitLog) checkpointHWLoop() {
 	}
 }
 
+// CheckpointHW writes the current high watermark to disk now, rather than
+// waiting for the periodic checkpoint. It returns ErrCommitLogClosed if the log
+// is closed.
+func (l *commitLog) CheckpointHW() error {
+	l.mu.RLock()
+	defer l.mu.RUnlock()
+	if l.IsClosed() {
+		return ErrCommitLogClosed
+	}
+	return l.checkpointHW()
+}
+
 func (l *commitLog) checkpointHW() error {
 	var (
 		hw   = l.hw
```

**File**: `server/commitlog/interface.go` (modified, +5/-0)
```diff
@@ -2,6 +2,11 @@ package commitlog
 
 // CommitLog is the durable write-ahead log interface used to back each stream.
 type CommitLog interface {
+	// CheckpointHW writes the current high watermark to disk now, rather than
+	// waiting for the periodic checkpoint. It returns ErrCommitLogClosed if the
+	// log is closed.
+	CheckpointHW() error
+
 	// Delete closes the log and removes all data associated with it from the
 	// filesystem.
 	Delete() error
```

**File**: `server/failover.go` (modified, +5/-0)
```diff
@@ -64,7 +64,12 @@ func (f *failoverStatus) report(ctx context.Context, witness string) *status.Sta
 	if leaderFailed {
 		if f.timer != nil {
 			f.timer.Stop()
+			f.timer = nil
 		}
+		// Start over for the next failover. These witnesses reported the
+		// leader being replaced; keeping them would let a single report about
+		// a later leader trigger another failover without a quorum.
+		f.witnesses = make(map[string]struct{})
 		f.mu.Unlock()
 		return f.failover.Failover(ctx)
 	}
```

**File**: `server/failover_test.go` (added, +47/-0)
```diff
@@ -0,0 +1,47 @@
+package server
+
+import (
+	"context"
+	"sync/atomic"
+	"testing"
+	"time"
+
+	"github.com/stretchr/testify/require"
+	"google.golang.org/grpc/status"
+)
+
+type testFailover struct {
+	quorum    int
+	failovers int32
+	expired   int32
+}
+
+func (f *testFailover) Quorum() int            { return f.quorum }
+func (f *testFailover) Timeout() time.Duration { return time.Hour }
+func (f *testFailover) OnExpired()             { atomic.AddInt32(&f.expired, 1) }
+func (f *testFailover) Failover(context.Context) *status.Status {
+	atomic.AddInt32(&f.failovers, 1)
+	return nil
+}
+
+// Ensure a failover needs a fresh quorum of witnesses each time. Witnesses that
+// triggered a failover reported the previous leader; they must not count
+// toward failing over its successor.
+func TestFailoverStatusQuorumResetsAfterFailover(t *testing.T) {
+	f := &testFailover{quorum: 1}
+	status := newFailoverStatus(f)
+	ctx := context.Background()
+
+	require.Nil(t, status.report(ctx, "a"))
+	require.Equal(t, int32(0), atomic.LoadInt32(&f.failovers))
+	require.Nil(t, status.report(ctx, "b"))
+	require.Equal(t, int32(1), atomic.LoadInt32(&f.failovers))
+
+	// A single report about the next leader isn't a quorum.
+	require.Nil(t, status.report(ctx, "a"))
+	require.Equal(t, int32(1), atomic.LoadInt32(&f.failovers),
+		"failed over again on a single report")
+	require.Nil(t, status.report(ctx, "c"))
+	require.Equal(t, int32(2), atomic.LoadInt32(&f.failovers))
+	status.cancel()
+}
```

**File**: `server/partition.go` (modified, +196/-43)
```diff
@@ -4,6 +4,7 @@ import (
 	"context"
 	"fmt"
 	"math/rand"
+	"os"
 	"path/filepath"
 	"strconv"
 	"sync"
@@ -26,6 +27,11 @@ import (
 // message processing loop.
 const recvChannelSize = 64 * 1024
 
+// followerUntruncatedMarker is the name of a file in the partition directory
+// that exists while a follower term hasn't truncated against its leader yet,
+// so a restart knows the log may hold a divergent tail (see becomeFollower).
+const followerUntruncatedMarker = "follower-untruncated"
+
 const (
 	// replicaRetryMinBackoff and replicaRetryMaxBackoff bound the backoff a
 	// follower uses when a request to the partition leader fails.
@@ -34,10 +40,6 @@ const (
 )
 
 var (
-	// errNotLeader is returned when the server asked for a leader epoch offset
-	// is not the partition leader for the requester's leader epoch.
-	errNotLeader = errors.New("not the partition leader for this leader epoch")
-
 	// errMalformedLeaderOffsetResponse is returned when a leader epoch offset
 	// response can't be decoded.
 	errMalformedLeaderOffsetResponse = errors.New("malformed leader epoch offset response")
@@ -149,7 +151,9 @@ type partition struct {
 	isFollowing                   bool
 	isClosed                      bool
 	followerShutdown              sync.WaitGroup // Tracks the follower replication loop so stopFollowing can wait for it
-	closing                       bool // Set when close() begins; any path that starts a leader/follower term must check it after stopLeadingOrFollowing (which may release mu)
+	followerUntruncated           bool           // A follower term started and hasn't truncated against its leader yet (persisted as followerUntruncatedMarker)
+	dir                           string         // Partition data directory
+	closing                       bool           // Set when close() begins; any path that starts a leader/follower term must check it after stopLeadingOrFollowing (which may release mu)
 	replicas                      map[string]struct{}
 	isr                           map[string]*replica
 	minISR                        int
@@ -241,6 +245,7 @@ func (s *Server) newPartition(protoPartition *proto.Partition, recovered bool, c
 
 	st := &partition{
 		Partition:                     protoPartition,
+		dir:                           file,
 		log:                           log,
 		srv:                           s,
 		replicas:                      replicas,
@@ -266,6 +271,21 @@ func (s *Server) newPartition(protoPartition *proto.Partition, recovered bool, c
 		st.encryptionHandler = encryptionHandler
 	}
 
+	// A follower term that never truncated against its leader before the
+	// server stopped (e.g. it crashed while its leader was unreachable) left a
+	// marker. Truncate to the HW before any term starts, as the follower would
+	// have done had it given up on reaching the leader.
+	if _, err := os.Stat(filepath.Join(file, followerUntruncatedMarker)); err == nil {
+		s.logger.Warnf("Partition %s was following without having truncated against its "+
+			"leader when last stopped, truncating log to the HW", name)
+		if err := st.truncateToHW(); err != nil {
+			return nil, errors.Wrap(err, "failed to truncate log")
+		}
+		if err := removeFollowerMarker(file); err != nil {
+			return nil, errors.Wrap(err, "failed to remove follower marker")
+		}
+	}
+
 	return st, nil
 }
 
@@ -310,8 +330,12 @@ func (p *partition) close() error {
 	// to a closed log. A follower appending replicated data to a closed log
 	// panics. Close the log even if stopping failed (e.g. a NATS unsubscribe
 	// error during shutdown): an open log keeps its background checkpointing
-	// running after the partition is gone.
+	// running after the partition is gone. We can't wait for the goroutines
+	// then, since a failed stopLeading never signalled them to stop.
 	stopErr := p.stopLeadingOrFollowing()
+	if stopErr == nil {
+		p.waitForTermGoroutines()
+	}
 
 	if err := p.log.Close(); err != nil {
 		return err
@@ -324,6 +348,20 @@ func (p *partition) close() error {
 	return nil
 }
 
+// waitForTermGoroutines waits for the leader and follower goroutines of any
+// term to exit, releasing the partition mutex while waiting since they acquire
+// it. stopLeadingOrFollowing only waits for the term it stops itself; if
+// another caller (e.g. a leader change applied by the Raft FSM) is already
+// stopping the term, it finds nothing to stop and returns while that term's
+// goroutines are still running. Must be called with the mutex held and
+// p.closing set, so no new term starts meanwhile.
+func (p *partition) waitForTermGoroutines() {
+	p.mu.Unlock()
+	p.shutdown.Wait()
+	p.followerShutdown.Wait()
+	p.mu.Lock()
+}
+
 // Close stops the partition if it is running and closes the commit log.
 func (p *partition) Close() error {
 	p.mu.Lock()
@@ -387,9 +425,13 @@ func (p *partition) Delete() error {
 
 	// As in close: no new term may start, and stop leading or following before
 	// deleting the log so the partition goroutines 
```

**File**: `server/partition_test.go` (modified, +396/-46)
```diff
@@ -894,9 +894,9 @@ func TestPartitionStopLeadingWaitsForLeaderGoroutines(t *testing.T) {
 }
 
 // Ensure a Close that arrives while a leader change is stepping the partition
-// down (Close waits on nothing; the step-down is waiting for leader goroutines)
-// succeeds, and the step-down then does not start a follower term on the closed
-// partition. Truncating the closed log would replace its segment with an empty
+// down (the step-down is waiting for leader goroutines) waits for them before
+// closing the log, and the step-down then does not start a follower term on
+// the closed partition. Truncating the closed log would replace its segment with an empty
 // one. Server shutdown closes partitions while the Raft FSM may be applying a
 // leader change.
 func TestPartitionCloseDuringStepDownToFollower(t *testing.T) {
@@ -929,21 +929,24 @@ func TestPartitionCloseDuringStepDownToFollower(t *testing.T) {
 	go func() { stepped <- p.SetLeader("b", 2) }()
 	waitForStepDown(t, p)
 
+	// Close must not close the log while the term's goroutines still run, so
+	// it waits for them too.
 	closed := make(chan error, 1)
 	go func() { closed <- p.Close() }()
 	select {
-	case err := <-closed:
-		require.NoError(t, err)
-	case <-time.After(5 * time.Second):
-		t.Fatal("Close blocked while the step-down was waiting")
+	case <-closed:
+		t.Fatal("Close returned while leader goroutines were still running")
+	case <-time.After(200 * time.Millisecond):
 	}
 
 	release()
-	select {
-	case err := <-stepped:
-		require.NoError(t, err)
-	case <-time.After(5 * time.Second):
-		t.Fatal("step-down did not return after leader goroutines exited")
+	for _, ch := range []chan error{closed, stepped} {
+		select {
+		case err := <-ch:
+			require.NoError(t, err)
+		case <-time.After(5 * time.Second):
+			t.Fatal("Close or the step-down did not return after leader goroutines exited")
+		}
 	}
 
 	p.mu.Lock()
@@ -1212,9 +1215,10 @@ func TestPartitionFollowerTruncatesAgainstLateLeader(t *testing.T) {
 		"follower truncated messages the leader still has")
 }
 
-// Ensure only the current partition leader answers leader epoch offset
-// requests, and that replicas which don't send their leader epoch (older
-// versions) get the previous behavior.
+// Ensure only the partition leader answers leader epoch offset requests, and
+// that a server which is no longer leading but still subscribed stays silent:
+// its log end may include uncommitted entries, and any reply from it would race
+// the real leader's answer (a request takes the first reply).
 func TestPartitionLeaderOffsetRequestFencing(t *testing.T) {
 	defer cleanupStorage(t)
 
@@ -1228,51 +1232,56 @@ func TestPartitionLeaderOffsetRequestFencing(t *testing.T) {
 	p := newFollowerPartitionWithLog(t, server)
 	defer p.Close()
 
-	request := func(currentEpoch uint64) (*proto.LeaderEpochOffsetResponse, error) {
+	request := func(currentEpoch uint64) (int64, error) {
 		data, err := proto.MarshalLeaderEpochOffsetRequest(&proto.LeaderEpochOffsetRequest{
 			LeaderEpoch:        1,
 			CurrentLeaderEpoch: currentEpoch,
 		})
 		require.NoError(t, err)
-		msg, err := nc.Request(p.getLeaderOffsetRequestInbox(), data, 500*time.Millisecond)
+		msg, err := nc.Request(p.getLeaderOffsetRequestInbox(), data, 300*time.Millisecond)
 		if err != nil {
-			return nil, err
+			return 0, err
 		}
-		return proto.UnmarshalLeaderEpochOffsetResponse(msg.Data)
+		resp, err := proto.UnmarshalLeaderEpochOffsetResponse(msg.Data)
+		require.NoError(t, err)
+		return resp.EndOffset, nil
 	}
 
-	// Leading in epoch 2.
+	// Leading in epoch 2: answers requesters in epoch 2, behind it (1), and
+	// older replicas that don't send an epoch (0). Stays silent for a
+	// requester in a later epoch: this server would be a stale leader.
 	require.NoError(t, p.SetLeader("a", 2))
-	resp, err := request(2)
-	require.NoError(t, err)
-	require.False(t, resp.NotLeader)
-	require.Equal(t, int64(9), resp.EndOffset)
-
-	resp, err = request(3)
-	require.NoError(t, err)
-	require.True(t, resp.NotLeader, "answered for a different leader epoch")
-
-	resp, err = request(0)
-	require.NoError(t, err)
-	require.False(t, resp.NotLeader)
-	require.Equal(t, int64(9), resp.EndOffset)
+	for _, epoch := range []uint64{2, 1, 0} {
+		end, err := request(epoch)
+		require.NoError(t, err, "epoch %d", epoch)
+		require.Equal(t, int64(9), end)
+	}
+	_, err = request(3)
+	require.Error(t, err, "answered a requester in a later leader epoch")
 
 	// No longer leading, but still subscribed (an old leader that hasn't
-	// stepped down yet). Simulate the stale subscription with the handler.
+	// stepped down yet), alongside the real leader whose log ends at 7. Every
+	// request must get the real leader's answer.
 	require.NoError(t, p.SetLeader("b", 3))
-	sub, err := nc.Subscribe(p.getLeaderOffsetRequestInbox(), p.handleLeaderOffsetRequest)
+	stale, err := nc.Subscribe(p.getLeaderOffsetRequestInbox(), p.handleLeaderOffsetRequest)
 	require.NoError(t, err)

```

**File**: `server/protocol/internal.pb.go` (modified, +127/-169)
```diff
@@ -2108,7 +2108,6 @@ func (m *LeaderEpochOffsetRequest) GetCurrentLeaderEpoch() uint64 {
 
 type LeaderEpochOffsetResponse struct {
 	EndOffset            int64    `protobuf:"varint,1,opt,name=endOffset,proto3" json:"endOffset,omitempty"`
-	NotLeader            bool     `protobuf:"varint,2,opt,name=notLeader,proto3" json:"notLeader,omitempty"`
 	XXX_NoUnkeyedLiteral struct{} `json:"-"`
 	XXX_unrecognized     []byte   `json:"-"`
 	XXX_sizecache        int32    `json:"-"`
@@ -2154,13 +2153,6 @@ func (m *LeaderEpochOffsetResponse) GetEndOffset() int64 {
 	return 0
 }
 
-func (m *LeaderEpochOffsetResponse) GetNotLeader() bool {
-	if m != nil {
-		return m.NotLeader
-	}
-	return false
-}
-
 type PropagatedRequest struct {
 	Op                               Op                                `protobuf:"varint,1,opt,name=op,proto3,enum=protocol.Op" json:"op,omitempty"`
 	CreateStreamOp                   *CreateStreamOp                   `protobuf:"bytes,2,opt,name=createStreamOp,proto3" json:"createStreamOp,omitempty"`
@@ -2875,134 +2867,133 @@ func init() {
 func init() { proto.RegisterFile("server/protocol/internal.proto", fileDescriptor_7d9410777bf851c3) }
 
 var fileDescriptor_7d9410777bf851c3 = []byte{
-	// 2018 bytes of a gzipped FileDescriptorProto
-	0x1f, 0x8b, 0x08, 0x00, 0x00, 0x00, 0x00, 0x00, 0x02, 0xff, 0xe4, 0x58, 0x4f, 0x6f, 0x23, 0x49,
-	0x15, 0x5f, 0xdb, 0xb1, 0x63, 0x3f, 0x27, 0x5e, 0xa7, 0x26, 0xc9, 0x78, 0x86, 0xd9, 0x10, 0x1a,
-	0x46, 0x0a, 0xa3, 0x25, 0x23, 0x32, 0xab, 0x41, 0x42, 0x02, 0xe1, 0x71, 0x9a, 0x99, 0xde, 0x75,
-	0xec, 0xa8, 0xec, 0x0c, 0x2c, 0x42, 0x1b, 0x75, 0xba, 0xcb, 0x4e, 0x0f, 0xed, 0xae, 0xa6, 0xba,
-	0x1c, 0x65, 0x3e, 0x00, 0xdf, 0x80, 0x03, 0x20, 0x2e, 0x9c, 0xf8, 0x20, 0x5c, 0xe0, 0xc6, 0x91,
-	0xe3, 0x6a, 0xf8, 0x02, 0x7c, 0x04, 0x54, 0xd5, 0xd5, 0xff, 0x6d, 0x47, 0x38, 0x1c, 0x90, 0xb8,
-	0xf5, 0x7b, 0xf5, 0x7b, 0x7f, 0xea, 0xd5, 0xab, 0xf7, 0x5e, 0x17, 0x1c, 0x04, 0x84, 0xdd, 0x10,
-	0xf6, 0xdc, 0x67, 0x94, 0x53, 0x8b, 0xba, 0xcf, 0x1d, 0x8f, 0x13, 0xe6, 0x99, 0xee, 0xb1, 0xe4,
-	0xa0, 0x7a, 0xb4, 0xa0, 0x7d, 0x17, 0x9a, 0x23, 0x89, 0x1d, 0x71, 0x93, 0x13, 0xf4, 0x18, 0xea,
-	0xa1, 0xa8, 0x71, 0xda, 0x29, 0x1d, 0x96, 0x8e, 0x1a, 0x38, 0xa6, 0xb5, 0x7f, 0x6d, 0xc2, 0x26,
-	0x36, 0x27, 0xbc, 0x4f, 0xa7, 0xe8, 0x09, 0x94, 0xa9, 0x2f, 0x11, 0xad, 0x93, 0xad, 0xe3, 0x48,
-	0xdb, 0xf1, 0xd0, 0xc7, 0x65, 0xea, 0xa3, 0x9f, 0x40, 0xcb, 0x62, 0xc4, 0xe4, 0x64, 0xc4, 0x19,
-	0x31, 0x67, 0x43, 0xbf, 0x53, 0x3e, 0x2c, 0x1d, 0x35, 0x4f, 0x3a, 0x09, 0xb2, 0x97, 0x59, 0xc7,
-	0x39, 0x3c, 0xfa, 0x01, 0x34, 0x83, 0x6b, 0xe6, 0x78, 0xbf, 0x32, 0x46, 0x78, 0xe8, 0x77, 0x2a,
-	0x52, 0x7c, 0x2f, 0x11, 0x1f, 0x25, 0x8b, 0x38, 0x8d, 0x94, 0xa6, 0xaf, 0x4d, 0x6f, 0x4a, 0xfa,
-	0xc4, 0xb4, 0x09, 0x1b, 0xfa, 0x9d, 0x8d, 0x82, 0xe9, 0xcc, 0x3a, 0xce, 0xe1, 0x85, 0x69, 0x72,
-	0xeb, 0x9b, 0x9e, 0x1d, 0x9a, 0xae, 0xe6, 0x4d, 0xeb, 0xc9, 0x22, 0x4e, 0x23, 0x85, 0x69, 0x9b,
-	0xb8, 0x24, 0xb5, 0xeb, 0x5a, 0xde, 0xf4, 0x69, 0x66, 0x1d, 0xe7, 0xf0, 0xe8, 0x47, 0xb0, 0xed,
-	0x9b, 0xf3, 0x20, 0x51, 0xb0, 0x29, 0x15, 0x3c, 0x4c, 0x14, 0x9c, 0xa7, 0x97, 0x71, 0x16, 0x2d,
-	0x1c, 0x60, 0x24, 0x98, 0xcf, 0x12, 0xf9, 0x7a, 0xde, 0x01, 0x9c, 0x59, 0xc7, 0x39, 0x3c, 0x32,
-	0x60, 0xc7, 0x9f, 0x5f, 0xb9, 0x4e, 0x70, 0xdd, 0xb5, 0xb8, 0x73, 0xe3, 0xf0, 0xf7, 0x43, 0xbf,
-	0xd3, 0x90, 0x4a, 0xbe, 0x91, 0x72, 0x22, 0x0f, 0xc1, 0x45, 0x29, 0x34, 0x84, 0x07, 0x01, 0xe1,
-	0xa1, 0x66, 0x4c, 0x4c, 0x9b, 0x7a, 0xae, 0x50, 0x06, 0x52, 0xd9, 0x27, 0xa9, 0x93, 0x2c, 0x82,
-	0xf0, 0x22, 0x49, 0x74, 0x01, 0x7b, 0x61, 0x92, 0xf4, 0xa8, 0x27, 0x9c, 0x66, 0xaf, 0x19, 0x9d,
-	0xfb, 0x43, 0xbf, 0xd3, 0x94, 0x2a, 0xbf, 0x99, 0xcf, 0xad, 0x1c, 0x0c, 0x2f, 0x96, 0x16, 0x7e,
-	0xbe, 0xa3, 0x8e, 0x97, 0x57, 0xba, 0x95, 0xf7, 0xf3, 0xf3, 0x22, 0x08, 0x2f, 0x92, 0x44, 0x18,
-	0x76, 0x5d, 0x62, 0xde, 0x14, 0xdc, 0xdc, 0x96, 0x1a, 0x0f, 0x12, 0x8d, 0xfd, 0x05, 0x28, 0xbc,
-	0x50, 0x16, 0xdd, 0xc0, 0x61, 0x98, 0xa5, 0x99, 0x85, 0x1e, 0xa5, 0xcc, 0x76, 0x3c, 0x93, 0x53,
-	0x91, 0xe7, 0x2d, 0xa9, 0xff, 0x59, 0x3e, 0xcf, 0x97, 0x4b, 0xe0, 0x3b, 0x75, 0x6a, 0x3f, 0x84,
-	0x56, 0xf6, 0xa2, 0xa2, 0x23, 0xa8, 0x05, 0xf2, 0x5b, 0x5e, 0xfe, 0xe6, 0x49, 0x3b, 0x75, 0x92,
-	0xe1, 0x89, 0xa9, 0x75, 0xed, 0xcf, 0x25, 0x68, 0xa6, 0xae, 0x29, 0xda, 0xcf, 0x48, 0x36, 0x22,
-	0x1c, 0x7a, 0x02, 0x0d, 0xdf, 0x64, 0xdc, 0xe1, 0x0e, 0xf5, 0x64, 0x9d, 0xa8, 0xe2, 0x84, 0x81,
-	0x8e, 0xe0, 0x63, 0x46, 0x7c, 0xd7, 0xb1, 0xcc, 0x31, 0xc5, 0x64, 0x46, 0x6f, 0x88, 0x2c, 0x06,
-	0x0d, 0x9c, 0x67, 0x0b, 0xfd, 0xae, 0xbc, 0xc3, 0xf2, 0xc6, 0x37, 0xb0, 0xa2, 0xd0, 0x21, 0x34,
-	0xc3, 0x2f, 0xdd, 0xa7, 0xd6, 0xb5, 0xbc, 0xcf, 0x1b, 0x38, 0xcd, 0xd2, 0xfe, 0x54, 0x82, 0x66,
-	0xea, 0x56, 0xaf, 0xe9, 0xa9, 0x06, 0x5b, 0xb1, 0x4b, 0x5d, 0xdb, 0x56, 0x6e, 0x66, 0x78, 0xf7,
-	0xf0, 0xf1, 0x08, 0x5a, 0xd9, 0xe2, 0xb1, 0xcc, 0x4b, 0x8d, 0xc0, 0x76, 0xa6, 0x4a, 0x2c, 0xdd,
-	0xce, 0x01, 0x40, 0xec, 0x7d, 0xd0, 0x29, 0x1f, 0x56, 0x8e, 0xaa, 0x38, 0xc5, 0x11, 0xdb, 0x0d,
-	0xcb,
```

---

### Incident Patch 2: `c66b4672` (2026-11-28)
**Commit Message**: fix(server): retry follower epoch truncation instead of falling back to HW

When a replica becomes follower it asks the new leader for the end offset
of its latest leader epoch and truncates its log to it. The request only
retried nats.ErrTimeout. A new leader that hasn't subscribed yet yields
nats.ErrNoResponders immediately (no-responders is enabled whenever the
server supports headers), so the follower fell back to truncating to its
high watermark. That is common, not just a race: the Raft leader node
applies the leader change first, so a follower on it asks before the new
partition leader has applied anything. If that follower was then elected
leader before catching up, messages above its stale HW were lost (#38).
Reproduced in a 3-node cluster on every stream creation.

- Truncation moves from becomeFollower (which runs on the Raft FSM
  goroutine, where waiting stalls all metadata apply on the server) to
  the start of the follower loop. It retries with backoff until the
  leader answers or the follower is stopped, and the loop never fetches
  before truncating. HW fallback remains only for a malformed response.
  Failed attempts don't count as hearing from the leader, so a l

**File**: `CHANGELOG.md` (modified, +26/-0)
```diff
@@ -14,6 +14,32 @@ This replaces the previous semantic versioning (v1.x.x) to better reflect the pr
 ## Unreleased
 
 ### Bug Fixes
+- **Followers could truncate acknowledged messages after a leader change**: a
+  replica becoming follower asks the new leader where its log ends before
+  fetching. If the new leader hadn't subscribed yet (which is common: the Raft
+  leader node applies the change first) the request failed immediately with
+  "no responders", which wasn't retried, and the follower fell back to
+  truncating its log to its high watermark. If that follower was then elected
+  leader before catching up, messages above its stale high watermark were lost
+  (issue #38). Followers now retry until the leader answers or the follower is
+  stopped, and never fetch before truncating; a leader that never answers is
+  still reported after `clustering.replica.max.leader.timeout`.
+- **Old leaders could answer for the new leader**: a server that had lost
+  leadership but not yet applied the change still answered leader epoch offset
+  requests with its own log end, which could include uncommitted messages. Only
+  the leader for the requester's leader epoch answers now; others reply "not
+  leader". Replicas on earlier versions get the previous behavior.
+- **Leader changes no longer block metadata updates**: follower truncation used
+  to run inside the Raft FSM, blocking all metadata changes on the server while
+  it waited for the new leader. It now runs in the follower's own goroutine.
+- **~10 s commit stall after a leader change**: after a failed fetch the follower
+  waited `clustering.replica.max.idle.wait` (10 s by default) before retrying,
+  delaying commits for `AckPolicy_ALL` publishes. It now retries with a short
+  backoff (50 ms up to 1 s).
+- **Stopping a follower now waits for its replication loop**, so it never
+  overlaps the next leader or follower term, and partitions stop leading or
+  following before their log is closed or deleted. A follower appending to a
+  closed log during shutdown or stream deletion could panic.
 - **Partition leader step-down didn't wait for its goroutines**: the helpers
   that register partition goroutines took their `sync.WaitGroup` by value
   (since 2022), so a partition stepping down as leader returned without waiting
```

**File**: `server/partition.go` (modified, +261/-87)
```diff
@@ -7,6 +7,7 @@ import (
 	"path/filepath"
 	"strconv"
 	"sync"
+	"sync/atomic"
 	"time"
 
 	"github.com/Workiva/go-datastructures/queue"
@@ -25,6 +26,23 @@ import (
 // message processing loop.
 const recvChannelSize = 64 * 1024
 
+const (
+	// replicaRetryMinBackoff and replicaRetryMaxBackoff bound the backoff a
+	// follower uses when a request to the partition leader fails.
+	replicaRetryMinBackoff = 50 * time.Millisecond
+	replicaRetryMaxBackoff = time.Second
+)
+
+var (
+	// errNotLeader is returned when the server asked for a leader epoch offset
+	// is not the partition leader for the requester's leader epoch.
+	errNotLeader = errors.New("not the partition leader for this leader epoch")
+
+	// errMalformedLeaderOffsetResponse is returned when a leader epoch offset
+	// response can't be decoded.
+	errMalformedLeaderOffsetResponse = errors.New("malformed leader epoch offset response")
+)
+
 // timestamp returns the current time in Unix nanoseconds. This function exists
 // for mocking purposes.
 var timestamp = func() int64 { return time.Now().UnixNano() }
@@ -130,6 +148,7 @@ type partition struct {
 	isLeading                     bool
 	isFollowing                   bool
 	isClosed                      bool
+	followerShutdown              sync.WaitGroup // Tracks the follower replication loop so stopFollowing can wait for it
 	closing                       bool // Set when close() begins; any path that starts a leader/follower term must check it after stopLeadingOrFollowing (which may release mu)
 	replicas                      map[string]struct{}
 	isr                           map[string]*replica
@@ -286,12 +305,19 @@ func (p *partition) close() error {
 	// we are about to close, or have just closed).
 	p.closing = true
 
+	// Stop leading or following before closing the log, so the leader and
+	// follower goroutines (which stopLeadingOrFollowing waits for) never write
+	// to a closed log. A follower appending replicated data to a closed log
+	// panics. Close the log even if stopping failed (e.g. a NATS unsubscribe
+	// error during shutdown): an open log keeps its background checkpointing
+	// running after the partition is gone.
+	stopErr := p.stopLeadingOrFollowing()
+
 	if err := p.log.Close(); err != nil {
 		return err
 	}
-
-	if err := p.stopLeadingOrFollowing(); err != nil {
-		return err
+	if stopErr != nil {
+		return stopErr
 	}
 
 	p.isClosed = true
@@ -359,11 +385,16 @@ func (p *partition) Delete() error {
 	p.mu.Lock()
 	defer p.mu.Unlock()
 
+	// As in close: no new term may start, and stop leading or following before
+	// deleting the log so the partition goroutines never write to it once it's
+	// closed. Delete the log even if stopping failed.
+	p.closing = true
+	stopErr := p.stopLeadingOrFollowing()
+
 	if err := p.log.Delete(); err != nil {
 		return err
 	}
-
-	return p.stopLeadingOrFollowing()
+	return stopErr
 }
 
 // Subscribe sets up a subscription on the partition and begins sending
@@ -871,8 +902,14 @@ func (p *partition) becomeLeader(epoch uint64) error {
 
 	// Subscribe to the NATS subject and begin sequencing messages.
 	// TODO: This should be drained on shutdown.
+	// The send is bounded by stop: once the processing loop has exited nobody
+	// receives, and a blocked send would block NATS dispatch forever.
+	leaderStop := p.stopLeader
 	sub, err := p.srv.nc.QueueSubscribe(p.getSubject(), p.Group, func(m *nats.Msg) {
-		recvChan <- m
+		select {
+		case recvChan <- m:
+		case <-leaderStop:
+		}
 	})
 	if err != nil {
 		return abort(errors.Wrap(err, "failed to subscribe to NATS"))
@@ -985,12 +1022,11 @@ func (p *partition) becomeFollower() error {
 		return nil
 	}
 
-	// Truncate potentially uncommitted messages from the log.
-	if err := p.truncateUncommitted(); err != nil {
-		return errors.Wrap(err, "failed to truncate log")
-	}
-
-	// Start fetching messages from the leader's log starting at the HW.
+	// Start the follower loop. It first truncates potentially uncommitted
+	// messages from the log, then fetches from the leader. Truncation happens
+	// there rather than here because it has to ask the leader, which may not
+	// be ready yet, and this runs on the Raft FSM goroutine: waiting here would
+	// stall all metadata changes on this server.
 	p.stopFollower = make(chan struct{})
 	// Capture the leader, epoch and stop channel while holding the partition
 	// mutex. Reading them inside the goroutine races with later leader
@@ -1003,9 +1039,9 @@ func (p *partition) becomeFollower() error {
 		stop   = p.stopFollower
 	)
 	p.srv.logger.Debugf("Replicating partition %s from leader %s", p, leader)
-	p.srv.startGoroutine(func() {
+	p.srv.startGoroutineWG(func() {
 		p.replicationRequestLoop(leader, epoch, stop)
-	})
+	}, &p.followerShutdown)
 
 	p.isFollowing = true
 	p.isLeading = false
@@ -1016,10 +1052,22 @@ func (p *partition) becomeFollower() error {
 // stopFollowing causes the partition to step down as a follower by stopping
 // replication requests a
```

**File**: `server/partition_test.go` (modified, +369/-1)
```diff
@@ -7,6 +7,7 @@ import (
 	"path/filepath"
 	"strconv"
 	"sync"
+	"sync/atomic"
 	"testing"
 	"time"
 
@@ -537,7 +538,16 @@ func TestPartitionReplicationRequestLoopPreempt(t *testing.T) {
 
 	leaderEpoch := uint64(1)
 
-	// Set up mock leader.
+	// Set up mock leader. The follower loop first asks for the leader epoch
+	// end offset to truncate its log; answer with an empty log.
+	_, err = nc.Subscribe(p.getLeaderOffsetRequestInbox(), func(msg *nats.Msg) {
+		resp, err := proto.MarshalLeaderEpochOffsetResponse(
+			&proto.LeaderEpochOffsetResponse{EndOffset: -1})
+		if err == nil {
+			msg.Respond(resp)
+		}
+	})
+	require.NoError(t, err)
 	requests := make(chan struct{}, 2)
 	_, err = nc.Subscribe(p.getReplicationRequestInbox(), func(msg *nats.Msg) {
 		// Send empty replication response.
@@ -1115,3 +1125,361 @@ func TestPartitionLeaderFollowerFlipFlop(t *testing.T) {
 		t.Fatal("leader/follower transitions deadlocked")
 	}
 }
+
+// newFollowerPartitionWithLog creates partition foo/0 with replicas a (this
+// server) and b, writes messages at offsets 0..9 in leader epoch 1, and sets the
+// HW to 4, so the tail 5..9 is uncommitted from this replica's point of view.
+func newFollowerPartitionWithLog(t *testing.T, server *Server) *partition {
+	p, err := server.newPartition(&proto.Partition{
+		Subject:  "foo",
+		Stream:   "foo",
+		Replicas: []string{"a", "b"},
+		Leader:   "a",
+		Isr:      []string{"a", "b"},
+	}, false, nil)
+	require.NoError(t, err)
+	require.NoError(t, p.log.NewLeaderEpoch(1))
+	for i := 0; i < 10; i++ {
+		_, err := p.log.Append([]*commitlog.Message{{
+			Value:       []byte(strconv.Itoa(i)),
+			Timestamp:   time.Now().UnixNano(),
+			LeaderEpoch: 1,
+		}})
+		require.NoError(t, err)
+	}
+	p.log.SetHighWatermark(4)
+	require.Equal(t, int64(9), p.log.NewestOffset())
+	return p
+}
+
+// respondLeaderOffset answers leader epoch offset requests on behalf of a mock
+// leader whose log ends at endOffset, and counts requests.
+func respondLeaderOffset(t *testing.T, nc *nats.Conn, p *partition, endOffset int64, count *int32) *nats.Subscription {
+	sub, err := nc.Subscribe(p.getLeaderOffsetRequestInbox(), func(msg *nats.Msg) {
+		atomic.AddInt32(count, 1)
+		resp, err := proto.MarshalLeaderEpochOffsetResponse(
+			&proto.LeaderEpochOffsetResponse{EndOffset: endOffset})
+		if err == nil {
+			msg.Respond(resp)
+		}
+	})
+	require.NoError(t, err)
+	require.NoError(t, nc.Flush())
+	return sub
+}
+
+// Ensure a follower whose new leader hasn't subscribed yet (no responders)
+// keeps asking instead of falling back to HW truncation, which would drop the
+// tail the leader still has and can lose acknowledged messages if this
+// follower is later elected leader (issue #38). The leader change itself must
+// not block on this: it runs on the Raft FSM goroutine.
+func TestPartitionFollowerTruncatesAgainstLateLeader(t *testing.T) {
+	defer cleanupStorage(t)
+
+	config := getTestConfig("a", true, 5050)
+	config.Clustering.ReplicaMaxIdleWait = time.Hour
+	server := runServerWithConfig(t, config)
+	defer server.Stop()
+
+	nc, err := nats.GetDefaultOptions().Connect()
+	require.NoError(t, err)
+	defer nc.Close()
+
+	p := newFollowerPartitionWithLog(t, server)
+	defer p.Close()
+
+	// Become follower of "b". Nobody answers for "b" yet.
+	start := time.Now()
+	require.NoError(t, p.SetLeader("b", 2))
+	require.Less(t, int64(time.Since(start)), int64(500*time.Millisecond),
+		"leader change blocked waiting for the leader")
+
+	// The leader comes up later; its log has all of 0..9.
+	time.Sleep(300 * time.Millisecond)
+	var answered int32
+	respondLeaderOffset(t, nc, p, 9, &answered)
+
+	deadline := time.Now().Add(5 * time.Second)
+	for atomic.LoadInt32(&answered) == 0 {
+		if time.Now().After(deadline) {
+			t.Fatal("follower did not retry the leader epoch offset request")
+		}
+		time.Sleep(10 * time.Millisecond)
+	}
+	// Give truncation a moment to complete after the answer.
+	time.Sleep(100 * time.Millisecond)
+	require.Equal(t, int64(9), p.log.NewestOffset(),
+		"follower truncated messages the leader still has")
+}
+
+// Ensure only the current partition leader answers leader epoch offset
+// requests, and that replicas which don't send their leader epoch (older
+// versions) get the previous behavior.
+func TestPartitionLeaderOffsetRequestFencing(t *testing.T) {
+	defer cleanupStorage(t)
+
+	server := runServerWithConfig(t, getTestConfig("a", true, 5050))
+	defer server.Stop()
+
+	nc, err := nats.GetDefaultOptions().Connect()
+	require.NoError(t, err)
+	defer nc.Close()
+
+	p := newFollowerPartitionWithLog(t, server)
+	defer p.Close()
+
+	request := func(currentEpoch uint64) (*proto.LeaderEpochOffsetResponse, error) {
+		data, err := proto.MarshalLeaderEpochOffsetRequest(&proto.LeaderEpochOffsetRequest{
+			LeaderEpoch:        1,
+			CurrentLeaderEpoch: currentEpoch,
+		})
+		require.NoError(t, err)
+		msg, err := nc.Request(p.getLeaderOffsetRequestInbox(), data, 500*time.Millisecond)
+		if err != ni
```

**File**: `server/protocol/internal.pb.go` (modified, +203/-125)
```diff
@@ -2053,6 +2053,7 @@ func (m *ReplicationRequest) GetLeaderEpoch() uint64 {
 
 type LeaderEpochOffsetRequest struct {
 	LeaderEpoch          uint64   `protobuf:"varint,1,opt,name=leaderEpoch,proto3" json:"leaderEpoch,omitempty"`
+	CurrentLeaderEpoch   uint64   `protobuf:"varint,2,opt,name=currentLeaderEpoch,proto3" json:"currentLeaderEpoch,omitempty"`
 	XXX_NoUnkeyedLiteral struct{} `json:"-"`
 	XXX_unrecognized     []byte   `json:"-"`
 	XXX_sizecache        int32    `json:"-"`
@@ -2098,8 +2099,16 @@ func (m *LeaderEpochOffsetRequest) GetLeaderEpoch() uint64 {
 	return 0
 }
 
+func (m *LeaderEpochOffsetRequest) GetCurrentLeaderEpoch() uint64 {
+	if m != nil {
+		return m.CurrentLeaderEpoch
+	}
+	return 0
+}
+
 type LeaderEpochOffsetResponse struct {
 	EndOffset            int64    `protobuf:"varint,1,opt,name=endOffset,proto3" json:"endOffset,omitempty"`
+	NotLeader            bool     `protobuf:"varint,2,opt,name=notLeader,proto3" json:"notLeader,omitempty"`
 	XXX_NoUnkeyedLiteral struct{} `json:"-"`
 	XXX_unrecognized     []byte   `json:"-"`
 	XXX_sizecache        int32    `json:"-"`
@@ -2145,6 +2154,13 @@ func (m *LeaderEpochOffsetResponse) GetEndOffset() int64 {
 	return 0
 }
 
+func (m *LeaderEpochOffsetResponse) GetNotLeader() bool {
+	if m != nil {
+		return m.NotLeader
+	}
+	return false
+}
+
 type PropagatedRequest struct {
 	Op                               Op                                `protobuf:"varint,1,opt,name=op,proto3,enum=protocol.Op" json:"op,omitempty"`
 	CreateStreamOp                   *CreateStreamOp                   `protobuf:"bytes,2,opt,name=createStreamOp,proto3" json:"createStreamOp,omitempty"`
@@ -2859,132 +2875,134 @@ func init() {
 func init() { proto.RegisterFile("server/protocol/internal.proto", fileDescriptor_7d9410777bf851c3) }
 
 var fileDescriptor_7d9410777bf851c3 = []byte{
-	// 1997 bytes of a gzipped FileDescriptorProto
-	0x1f, 0x8b, 0x08, 0x00, 0x00, 0x00, 0x00, 0x00, 0x02, 0xff, 0xe4, 0x58, 0x5f, 0x6f, 0x1b, 0x4b,
-	0x15, 0xbf, 0xb6, 0x63, 0xc7, 0x3e, 0x4e, 0x5c, 0x67, 0x9a, 0xa4, 0x6e, 0xe9, 0x0d, 0x61, 0xa1,
-	0x52, 0xa8, 0x2e, 0xad, 0x48, 0xaf, 0x8a, 0x40, 0x80, 0x70, 0x9d, 0xa5, 0xdd, 0x7b, 0x1d, 0x3b,
-	0x1a, 0x3b, 0x15, 0x17, 0xa1, 0x1b, 0x6d, 0x76, 0xc7, 0xce, 0x96, 0xf5, 0xce, 0x32, 0x3b, 0x8e,
-	0xd2, 0x0f, 0xc0, 0x37, 0xe0, 0x01, 0x10, 0x2f, 0x3c, 0xf1, 0x41, 0x78, 0x81, 0x37, 0x1e, 0x79,
-	0xbc, 0x2a, 0x5f, 0x80, 0x8f, 0x80, 0x66, 0x76, 0xf6, 0xbf, 0xed, 0x08, 0x87, 0x07, 0xa4, 0xfb,
-	0xb6, 0xe7, 0xcc, 0xef, 0xfc, 0x9b, 0x39, 0x73, 0xce, 0xd9, 0x81, 0x83, 0x80, 0xb0, 0x6b, 0xc2,
-	0x9e, 0xfb, 0x8c, 0x72, 0x6a, 0x51, 0xf7, 0xb9, 0xe3, 0x71, 0xc2, 0x3c, 0xd3, 0x7d, 0x26, 0x39,
-	0xa8, 0x1e, 0x2d, 0x68, 0xdf, 0x85, 0xe6, 0x48, 0x62, 0x47, 0xdc, 0xe4, 0x04, 0x3d, 0x82, 0x7a,
-	0x28, 0x6a, 0x9c, 0x74, 0x4a, 0x87, 0xa5, 0xa3, 0x06, 0x8e, 0x69, 0xed, 0xdf, 0x9b, 0xb0, 0x89,
-	0xcd, 0x09, 0xef, 0xd3, 0x29, 0x7a, 0x0c, 0x65, 0xea, 0x4b, 0x44, 0xeb, 0x78, 0xeb, 0x59, 0xa4,
-	0xed, 0xd9, 0xd0, 0xc7, 0x65, 0xea, 0xa3, 0x9f, 0x41, 0xcb, 0x62, 0xc4, 0xe4, 0x64, 0xc4, 0x19,
-	0x31, 0x67, 0x43, 0xbf, 0x53, 0x3e, 0x2c, 0x1d, 0x35, 0x8f, 0x3b, 0x09, 0xb2, 0x97, 0x59, 0xc7,
-	0x39, 0x3c, 0xfa, 0x01, 0x34, 0x83, 0x2b, 0xe6, 0x78, 0xbf, 0x36, 0x46, 0x78, 0xe8, 0x77, 0x2a,
-	0x52, 0x7c, 0x2f, 0x11, 0x1f, 0x25, 0x8b, 0x38, 0x8d, 0x94, 0xa6, 0xaf, 0x4c, 0x6f, 0x4a, 0xfa,
+	// 2018 bytes of a gzipped FileDescriptorProto
+	0x1f, 0x8b, 0x08, 0x00, 0x00, 0x00, 0x00, 0x00, 0x02, 0xff, 0xe4, 0x58, 0x4f, 0x6f, 0x23, 0x49,
+	0x15, 0x5f, 0xdb, 0xb1, 0x63, 0x3f, 0x27, 0x5e, 0xa7, 0x26, 0xc9, 0x78, 0x86, 0xd9, 0x10, 0x1a,
+	0x46, 0x0a, 0xa3, 0x25, 0x23, 0x32, 0xab, 0x41, 0x42, 0x02, 0xe1, 0x71, 0x9a, 0x99, 0xde, 0x75,
+	0xec, 0xa8, 0xec, 0x0c, 0x2c, 0x42, 0x1b, 0x75, 0xba, 0xcb, 0x4e, 0x0f, 0xed, 0xae, 0xa6, 0xba,
+	0x1c, 0x65, 0x3e, 0x00, 0xdf, 0x80, 0x03, 0x20, 0x2e, 0x9c, 0xf8, 0x20, 0x5c, 0xe0, 0xc6, 0x91,
+	0xe3, 0x6a, 0xf8, 0x02, 0x7c, 0x04, 0x54, 0xd5, 0xd5, 0xff, 0x6d, 0x47, 0x38, 0x1c, 0x90, 0xb8,
+	0xf5, 0x7b, 0xf5, 0x7b, 0x7f, 0xea, 0xd5, 0xab, 0xf7, 0x5e, 0x17, 0x1c, 0x04, 0x84, 0xdd, 0x10,
+	0xf6, 0xdc, 0x67, 0x94, 0x53, 0x8b, 0xba, 0xcf, 0x1d, 0x8f, 0x13, 0xe6, 0x99, 0xee, 0xb1, 0xe4,
+	0xa0, 0x7a, 0xb4, 0xa0, 0x7d, 0x17, 0x9a, 0x23, 0x89, 0x1d, 0x71, 0x93, 0x13, 0xf4, 0x18, 0xea,
+	0xa1, 0xa8, 0x71, 0xda, 0x29, 0x1d, 0x96, 0x8e, 0x1a, 0x38, 0xa6, 0xb5, 0x7f, 0x6d, 0xc2, 0x26,
+	0x36, 0x27, 0xbc, 0x4f, 0xa7, 0xe8, 0x09, 0x94, 0xa9, 0x2f, 0x11, 0xad, 0x93, 0xad, 0xe3, 0x48,
+	0xdb, 0xf1, 0xd0, 0xc7, 0x65, 0xea, 0xa3, 0x9f, 0x40, 0xcb, 0x62, 0xc4, 0xe4, 0x64, 0xc4, 0x19,
+	0x31, 0x67, 0x43, 0xbf, 0x53, 0x3e, 0x2c, 0x1d, 0x35, 0x4f, 0x3a, 0x09, 0xb2, 0x97, 0x59, 0xc7,
+	0x39, 0x3c, 0xfa, 0x01, 0x34, 0x83, 0x6b, 0xe6, 0x78, 0xbf, 0x32, 0x46, 0x78, 0xe8, 0x77, 0x2a,
+	0x52, 0x7c, 0x2f, 0x11, 0x1f, 0x25, 0x8b, 0x38, 0x8d, 0x94, 0xa6, 0xaf, 0x4d, 0x6f, 0x4a, 0xfa,
 	0xc4, 0xb4, 0x09, 0x1b, 0xfa, 0x9d, 0x8d, 0x82, 0xe9, 0xcc, 0x3a, 0xce, 0xe1, 0x85, 0x69, 0x72,
-	0xe3, 0x9b, 0x
```

**File**: `server/protocol/internal.proto` (modified, +3/-1)
```diff
@@ -214,11 +214,13 @@ message ReplicationRequest {
 }
 
 message LeaderEpochOffsetRequest {
-    uint64 leaderEpoch = 1;
+    uint64 leaderEpoch        = 1; // Latest leader epoch in the requester's log
+    uint64 currentLeaderEpoch = 2; // Requester's view of the partition leader epoch (0 = unknown, older replicas)
 }
 
 message LeaderEpochOffsetResponse {
     int64 endOffset = 1;
+    bool  notLeader = 2; // Responder is not the partition leader for currentLeaderEpoch; endOffset is unset
 }
 
 message PropagatedRequest {
```

**File**: `server/replicator_test.go` (modified, +32/-3)
```diff
@@ -913,9 +913,11 @@ func TestReplicatorNotifyNewData(t *testing.T) {
 		follower = s1
 	}
 
-	// At this point, the follower is caught up with the leader since there
-	// aren't any messages. Set up a NATS subscription to intercept
-	// notifications.
+	// Wait until the leader has seen the follower caught up (it registers a
+	// data waiter for it then). The follower first truncates its log against
+	// the leader, retrying while the new leader subscribes, so it may not
+	// have fetched yet. Set up a NATS subscription to intercept notifications.
+	waitForReplicaCaughtUp(t, 5*time.Second, leader, name, 0, follower.config.Clustering.ServerID)
 	var (
 		notifications = make(chan *proto.PartitionNotification, 1)
 		inbox         = follower.getPartitionNotificationInbox(
@@ -1025,3 +1027,30 @@ func TestShrinkExpandISR(t *testing.T) {
 	// Wait for ISR to expand to 3.
 	waitForISR(t, 10*time.Second, name, 0, 3, servers...)
 }
+
+// waitForReplicaCaughtUp waits until the leader's replicator for the given
+// replica has seen it caught up with the leader's log, i.e. it registered a
+// waiter to notify the replica of new data.
+func waitForReplicaCaughtUp(t *testing.T, timeout time.Duration, leader *Server,
+	stream string, partitionID int32, replica string) {
+
+	deadline := time.Now().Add(timeout)
+	for time.Now().Before(deadline) {
+		partition := leader.metadata.GetPartition(stream, partitionID)
+		if partition != nil {
+			partition.mu.RLock()
+			r := partition.replicators[replica]
+			partition.mu.RUnlock()
+			if r != nil {
+				r.mu.RLock()
+				caughtUp := r.waiter != nil
+				r.mu.RUnlock()
+				if caughtUp {
+					return
+				}
+			}
+		}
+		time.Sleep(5 * time.Millisecond)
+	}
+	stackFatalf(t, "Replica %s for partition %d of stream %s did not catch up", replica, partitionID, stream)
+}
```

---

### Incident Patch 3: `c5c35b1b` (2026-11-29)
**Commit Message**: fix(server): shut down gracefully on SIGTERM

Only SIGINT and SIGHUP were handled, so SIGTERM (what docker stop,
Kubernetes and systemd send) got Go's default action: the process died
without Server.Stop (no Raft shutdown, no stream close, no final HW
checkpoint). Every container stop was an ungraceful kill.

- SIGTERM shuts down gracefully like SIGINT: exit status 0, or 1 if Stop
  fails.
- Stop runs in its own goroutine so the handler keeps reading signals: a
  second SIGTERM/SIGINT while shutting down exits immediately with status
  1 (previously further signals sat unread), and SIGHUP still works.
- SIGHUP on a server without authorization configured no longer
  dereferences a nil enforcer (it panicked).
- Config.DisableSignalHandling (Go API only) lets applications that
  embed the server and handle signals themselves keep the server from
  installing its process-wide handlers.
- k8s/entrypoint.sh execs liftbridge: bash running as PID 1 doesn't
  forward SIGTERM, so pods waited for SIGKILL.
- Deployment docs describe shutdown behavior.

Tests re-execute the test binary as a server process (telemetry off,
free ports) and assert exit status after SIGTERM/SIGINT, that a second
SI

**File**: `CHANGELOG.md` (modified, +13/-0)
```diff
@@ -14,6 +14,19 @@ This replaces the previous semantic versioning (v1.x.x) to better reflect the pr
 ## Unreleased
 
 ### Bug Fixes
+- **Graceful shutdown on SIGTERM**: only SIGINT and SIGHUP were handled, so
+  `docker stop`, Kubernetes and systemd (which send SIGTERM) killed the server
+  without shutting it down. SIGTERM now shuts down gracefully like SIGINT, and
+  a second SIGTERM or SIGINT while shutting down exits immediately with status
+  1. The Kubernetes entrypoint script now `exec`s Liftbridge so it receives the
+  signal (bash as PID 1 didn't forward it, and pods waited for SIGKILL).
+  Applications embedding the server that handle signals themselves can set
+  the new `Config.DisableSignalHandling` (Go API only) so the server installs
+  no signal handlers; otherwise SIGTERM now stops the server and exits the
+  process, as SIGINT already did.
+- **SIGHUP without authorization no longer crashes the server**: it
+  dereferenced the authorization enforcer, which only exists when TLS client
+  authorization is configured.
 - **Shutdown races with the Raft FSM**: `Stop` closed every stream before
   shutting down Raft, and didn't wait for Raft to stop before closing its log
   store. Metadata changes could still be applied while (or after) streams were
```

**File**: `documentation/deployment.md` (modified, +17/-0)
```diff
@@ -109,3 +109,20 @@ To tear down your local environment, run:
 ```shell
 $ make kind-down
 ```
+
+## Shutdown
+
+Liftbridge shuts down gracefully on `SIGTERM` (what `docker stop`, Kubernetes
+and systemd send) and `SIGINT` (Ctrl-C): it stops accepting client requests,
+shuts down its Raft node, closes its streams and exits with status 0, or 1 if
+an error occurred while shutting down. A second `SIGTERM` or `SIGINT` while it
+is shutting down makes it exit immediately with status 1.
+
+When running Liftbridge from a wrapper script, start it with `exec` so it
+receives these signals (a shell running as PID 1 in a container doesn't forward
+them). Under systemd, a shutdown that fails (exit status 1) marks the unit as
+failed.
+
+Applications embedding the server that handle signals themselves can set
+`Config.DisableSignalHandling` so the server doesn't install signal handlers,
+and call `Stop` themselves.
```

**File**: `k8s/entrypoint.sh` (modified, +4/-2)
```diff
@@ -5,8 +5,10 @@ CLUSTER_NAME=${CLUSTER_NAME:=cluster}
 if [[ "$HOSTNAME" =~ -0$ ]] && [[ "$SKIP_SEED" != "true" ]];
 then
   echo "Running in $HOSTNAME as a bootstrap seed..."
-  LIFTBRIDGE_HOST=$(hostname -i) liftbridge --data-dir=/data --config /etc/liftbridge.yaml --raft-bootstrap-seed --id="${CLUSTER_NAME}-$HOSTNAME"
+  # exec so liftbridge is PID 1 and receives SIGTERM (bash as PID 1 doesn't
+  # forward it, so the pod would wait for SIGKILL).
+  LIFTBRIDGE_HOST=$(hostname -i) exec liftbridge --data-dir=/data --config /etc/liftbridge.yaml --raft-bootstrap-seed --id="${CLUSTER_NAME}-$HOSTNAME"
 else
   echo "Running in $HOSTNAME..."
-  LIFTBRIDGE_HOST=$(hostname -i) liftbridge --data-dir=/data --config /etc/liftbridge.yaml --id="${CLUSTER_NAME}-$HOSTNAME"
+  LIFTBRIDGE_HOST=$(hostname -i) exec liftbridge --data-dir=/data --config /etc/liftbridge.yaml --id="${CLUSTER_NAME}-$HOSTNAME"
 fi
```

**File**: `server/config.go` (modified, +7/-0)
```diff
@@ -393,6 +393,13 @@ type Config struct {
 	CursorsStream        CursorsStreamConfig
 	Groups               GroupsConfig
 	Telemetry            TelemetryConfig
+
+	// DisableSignalHandling stops the server from installing its process-wide
+	// signal handlers (SIGINT/SIGTERM: graceful shutdown then exit, SIGHUP:
+	// reload authorization permissions). Applications embedding the server
+	// that handle signals themselves should set it and call Stop. Not
+	// settable from the configuration file.
+	DisableSignalHandling bool
 }
 
 // NewDefaultConfig creates a new Config with default settings.
```

**File**: `server/server.go` (modified, +3/-1)
```diff
@@ -216,7 +216,9 @@ func (s *Server) Start() (err error) {
 		return errors.Wrap(err, "failed to subscribe to partition notification subject")
 	}
 
-	s.handleSignals()
+	if !s.config.DisableSignalHandling {
+		s.handleSignals()
+	}
 
 	if err := s.startAPIServer(); err != nil {
 		return errors.Wrap(err, "failed to start API server")
```

**File**: `server/signal.go` (modified, +25/-7)
```diff
@@ -6,23 +6,42 @@ import (
 	"syscall"
 )
 
-// handleSignals sets up a handler for SIGINT to do a graceful shutdown.
+// handleSignals sets up handlers for SIGINT and SIGTERM, which shut the
+// server down gracefully and exit the process, and SIGHUP, which reloads
+// authorization permissions. A second SIGINT or SIGTERM while shutting down
+// exits immediately. Disabled by Config.DisableSignalHandling.
 func (s *Server) handleSignals() {
 	c := make(chan os.Signal, 1)
-	signal.Notify(c, os.Interrupt, syscall.SIGHUP)
+	signal.Notify(c, os.Interrupt, syscall.SIGTERM, syscall.SIGHUP)
 	// Use a naked goroutine instead of startGoroutine because this stops the
 	// server which would cause a deadlock.
 	go func() {
+		stopping := false
 		for sig := range c {
 			switch sig {
-			case os.Interrupt:
-				if err := s.Stop(); err != nil {
-					s.logger.Errorf("Error occurred shutting down server while handling interrupt: %v", err)
+			case os.Interrupt, syscall.SIGTERM:
+				if stopping {
+					s.logger.Errorf("Received %s while shutting down, exiting immediately", sig)
 					os.Exit(1)
 				}
-				os.Exit(0)
+				stopping = true
+				s.logger.Infof("Received %s, shutting down gracefully", sig)
+				// Stop in its own goroutine so this loop keeps handling
+				// signals (a second one forces an exit, SIGHUP still works).
+				go func() {
+					if err := s.Stop(); err != nil {
+						s.logger.Errorf("Error occurred shutting down server: %v", err)
+						os.Exit(1)
+					}
+					os.Exit(0)
+				}()
 
 			case syscall.SIGHUP:
+				// Authorization is only set up with TLS client authorization.
+				if s.authzEnforcer == nil {
+					s.logger.Warn("Received SIGHUP but authorization is not enabled, nothing to reload")
+					continue
+				}
 				// Reload authz permissions from storage
 				s.authzEnforcer.authzLock.Lock()
 				// LoadPolicy, if fails, will likely throw panic
@@ -35,7 +54,6 @@ func (s *Server) handleSignals() {
 				}
 				s.authzEnforcer.authzLock.Unlock()
 				s.logger.Info("Reloaded authorization permissions successfully")
-
 			}
 		}
 	}()
```

**File**: `server/signal_test.go` (added, +199/-0)
```diff
@@ -0,0 +1,199 @@
+//go:build !windows
+
+package server
+
+import (
+	"fmt"
+	"net"
+	"os"
+	"os/exec"
+	"path/filepath"
+	"strings"
+	"sync"
+	"syscall"
+	"testing"
+	"time"
+
+	"github.com/stretchr/testify/require"
+)
+
+const signalHelperEnv = "LIFTBRIDGE_SIGNAL_TEST_HELPER"
+
+// TestSignalHelperProcess isn't a real test: it's the server process the
+// signal tests start (re-executing the test binary) and send signals to,
+// since the handler exits the process.
+func TestSignalHelperProcess(t *testing.T) {
+	mode := os.Getenv(signalHelperEnv)
+	if mode == "" {
+		t.Skip("helper process for signal tests")
+	}
+	dataDir := os.Getenv(signalHelperEnv + "_DIR")
+	natsPort := os.Getenv(signalHelperEnv + "_NATS_PORT")
+
+	natsConf := filepath.Join(dataDir, "nats.conf")
+	if err := os.WriteFile(natsConf, []byte("port: "+natsPort+"\n"), 0o644); err != nil {
+		fmt.Println("ERROR", err)
+		os.Exit(3)
+	}
+	config := getTestConfig("a", true, 0)
+	config.DataDir = filepath.Join(dataDir, "data")
+	config.EmbeddedNATS = true
+	config.EmbeddedNATSConfig = natsConf
+	config.NATS.Servers = []string{"nats://127.0.0.1:" + natsPort}
+	config.LogSilent = false
+	config.Telemetry.Enabled = false
+	config.DisableSignalHandling = mode == "no-signals"
+
+	server := New(config)
+	if err := server.Start(); err != nil {
+		fmt.Println("ERROR", err)
+		os.Exit(3)
+	}
+	if mode == "slow-stop" {
+		// A server goroutine that never exits keeps Stop waiting at its end.
+		server.startGoroutine(func() { select {} })
+	}
+	fmt.Println("READY")
+	select {}
+}
+
+func freePort(t *testing.T) int {
+	l, err := net.Listen("tcp", "127.0.0.1:0")
+	require.NoError(t, err)
+	defer l.Close()
+	return l.Addr().(*net.TCPAddr).Port
+}
+
+// lockedBuffer collects a process's output; safe to read while it's written.
+type lockedBuffer struct {
+	mu  sync.Mutex
+	buf strings.Builder
+}
+
+func (b *lockedBuffer) Write(p []byte) (int, error) {
+	b.mu.Lock()
+	defer b.mu.Unlock()
+	return b.buf.Write(p)
+}
+
+func (b *lockedBuffer) String() string {
+	b.mu.Lock()
+	defer b.mu.Unlock()
+	return b.buf.String()
+}
+
+type signalHelper struct {
+	cmd    *exec.Cmd
+	output *lockedBuffer
+	done   chan struct{}
+}
+
+// startSignalHelper starts the helper server process and waits until it's
+// ready. The process is killed when the test ends if it's still running.
+func startSignalHelper(t *testing.T, mode string) *signalHelper {
+	cmd := exec.Command(os.Args[0], "-test.run=^TestSignalHelperProcess$", "-test.v",
+		"-test.timeout=2m")
+	cmd.Env = append(os.Environ(),
+		signalHelperEnv+"="+mode,
+		signalHelperEnv+"_DIR="+t.TempDir(),
+		fmt.Sprintf("%s_NATS_PORT=%d", signalHelperEnv, freePort(t)),
+	)
+	h := &signalHelper{cmd: cmd, output: &lockedBuffer{}, done: make(chan struct{})}
+	// With a non-file writer, Wait waits for output copying to finish, so no
+	// output written before exit is lost.
+	cmd.Stdout = h.output
+	cmd.Stderr = h.output
+	require.NoError(t, cmd.Start())
+	go func() {
+		cmd.Wait()
+		close(h.done)
+	}()
+	t.Cleanup(func() {
+		select {
+		case <-h.done:
+		default:
+			cmd.Process.Kill()
+			<-h.done
+		}
+	})
+	h.waitOutput(t, "READY", 30*time.Second)
+	return h
+}
+
+// waitOutput waits until the helper's output contains s.
+func (h *signalHelper) waitOutput(t *testing.T, s string, timeout time.Duration) {
+	deadline := time.Now().Add(timeout)
+	for !strings.Contains(h.output.String(), s) {
+		select {
+		case <-h.done:
+			t.Fatalf("helper exited before printing %q:\n%s", s, h.output.String())
+		default:
+		}
+		if time.Now().After(deadline) {
+			t.Fatalf("helper didn't print %q within %s:\n%s", s, timeout, h.output.String())
+		}
+		time.Sleep(10 * time.Millisecond)
+	}
+}
+
+// waitExit waits for the helper to exit and returns its state.
+func (h *signalHelper) waitExit(t *testing.T, timeout time.Duration) *os.ProcessState {
+	select {
+	case <-h.done:
+		return h.cmd.ProcessState
+	case <-time.After(timeout):
+		t.Fatalf("helper didn't exit within %s:\n%s", timeout, h.output.String())
+		return nil
+	}
+}
+
+// Ensure SIGTERM (what Docker, Kubernetes and systemd send) and SIGINT shut
+// the server down gracefully: exit code 0, rather than being killed by the
+// signal's default action.
+func TestSignalGracefulShutdown(t *testing.T) {
+	for _, sig := range []syscall.Signal{syscall.SIGTERM, syscall.SIGINT} {
+		t.Run(sig.String(), func(t *testing.T) {
+			h := startSignalHelper(t, "normal")
+			require.NoError(t, h.cmd.Process.Signal(sig))
+			state := h.waitExit(t, 30*time.Second)
+			require.True(t, state.Exited(), "killed by signal instead of exiting:\n%s", h.output.String())
+			require.Equal(t, 0, state.ExitCode(), h.output.String())
+			require.Contains(t, h.output.String(), "shutting down gracefully")
+		})
+	}
+}
+
+// Ensure a second SIGTERM while shutting down forces an immediate exit with a
+// non-zero code, instead of waiting for a slow shutdown.
+func TestSignalSecondSignalForcesExit(t *testing.T) {
+	h := startS
```

#### Recent Merged Pull Requests:
- **PR #499** (2026-11-29): fix(server): count replicas being added to the ISR when committing (@xe-nvdk)
- **PR #496** (2026-11-29): chore(bench): reproducible benchmark matrix and baseline tooling (@xe-nvdk)
- **PR #495** (2026-11-29): feat(server): hand off partition leadership on graceful shutdown (@xe-nvdk)
- **PR #493** (2026-11-29): fix(server): keep committed messages on every electable replica (@xe-nvdk)
- **PR #490** (2026-11-29): fix(server): reconcile followers with the leader through leader epochs (@xe-nvdk)
- **PR #485** (2026-11-29): fix(commitlog): reconcile segment log and index after a crash (@xe-nvdk)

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

## X. server): keep follower truncation no worse than before in failure cases

**RULE**:
When implementing operations in `CHANGELOG.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in liftbridge-io/liftbridge. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `4259109a`: server): keep follower truncation no worse than before in failure cases. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `CHANGELOG.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
  requests with its own log end, which could include uncommitted messages.
  Requests now carry the requester's leader epoch, and only a server leading in
  that epoch (or a later one) answers; anyone else stays silent, so a stale
  server can't beat the real leader's answer either. Requests from replicas on
  earlier versions are answered if leading, as before.
- **A follower term that never reconciled with its leader ends by truncating
  to the high watermark.** A follower that never reached its leader (and so
  never truncated) could otherwise carry an uncommitted tail that diverges from
  what that leader wrote into whatever comes next: leading, following a later
  leader, or a restart. The partition truncates to its high watermark when such
  a term ends, and a marker file in the partition directory makes a restart do
  the same if the server stopped before that. This matches the previous
  behavior for that case.
  overlaps the next leader or follower term. Closing or deleting a partition
  stops it and, if that succeeded, waits for all of its leader and follower
  goroutines (including a term being stopped concurrently by a leader change)
  before closing or deleting the log
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
  requests with its own log end, which could include uncommitted messages. Only
  the leader for the requester's leader epoch answers now; others reply "not
  leader". Replicas on earlier versions get the previous behavior.
  overlaps the next leader or follower term, and partitions stop leading or
  following before their log is closed or deleted. A follower appending to a
  closed log during shutdown or stream deletion could panic.
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `4259109a` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
