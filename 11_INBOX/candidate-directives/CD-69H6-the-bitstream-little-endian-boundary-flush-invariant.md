# Candidate Directive: [CD-69H6] The BitStream Little-Endian Boundary Flush Invariant

<!-- PROVENANCE_START
{
  "source_repository": "StarRocks/starrocks",
  "source_url": "https://github.com/StarRocks/starrocks",
  "source_version": "bd1cae93",
  "license": "Apache-2.0",
  "timestamp": "2026-12-14T08:20:41.466Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-starrocks-starrocks",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [StarRocks/starrocks](https://github.com/StarRocks/starrocks) (Revision: `bd1cae93`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-14T08:20:41.466Z`  
> **Learning ID**: `learn-github-starrocks-starrocks`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When writing packed variable-width bit streams into an unaligned underlying byte buffer, bit offsets MUST NEVER be flushed into memory without zeroing out uninitialized high-order padding bits, and any transition between bit-packed encoding and byte-aligned blocks MUST explicitly align and reset the accumulator bit offset to zero.

**WHY**:
Failure to mask high-order bits when shifting or failing to reset bit offsets on byte alignment causes dirty padding bits to leak into subsequent variable-length quantity (VLQ) or run-length encoded (RLE) headers. This leads to invalid frame headers, silent data corruption, or decompression crashes (`DCHECK_LE` failures) during query reading.

**WHEN TO APPLY**:
- Storage codecs, columnar encodings (Parquet, ORC, Arrow), RLE, and bit-packing implementations.

**VERIFIED IMPLEMENTATION PATTERN**:
```cpp
inline void BitWriter::PutValue(uint64_t v, int num_bits) {
    DCHECK_LE(num_bits, 64);
    // Explicitly mask off any higher-order bits (essential for signed integers)
    if (num_bits < 64) {
        v &= (~0ULL) >> (64 - num_bits);
    }

    buffered_values_ |= (v << bit_offset_);
    bit_offset_ += num_bits;

    if (PREDICT_FALSE(bit_offset_ >= 64)) {
        buffer_->reserve(ALIGN_UP(byte_offset_ + 8, 8));
        buffer_->resize(byte_offset_ + 8);
        memcpy(buffer_->data() + byte_offset_, &buffered_values_, 8);
        
        buffered_values_ = 0;
        byte_offset_ += 8;
        bit_offset_ -= 64;
        // Shift remaining bits down to base offset
        buffered_values_ = BitUtil::ShiftRightZeroOnOverflow(v, (num_bits - bit_offset_));
    }
    DCHECK_LT(bit_offset_, 64);
}

inline void BitWriter::Flush(bool align) {
    int num_bytes = BitUtil::Ceil(bit_offset_, 8);
    buffer_->reserve(ALIGN_UP(byte_offset_ + num_bytes, 8));
    buffer_->resize(byte_offset_ + num_bytes);
    memcpy(buffer_->data() + byte_offset_, &buffered_values_, num_bytes);

    if (align) {
        buffered_values_ = 0;
        byte_offset_ += num_bytes;
        bit_offset_ = 0; // Invariant: strict alignment reset
    }
}
```

**NEGATIVE CONSTRAINT**:
```cpp
// ANTI-PATTERN: Appending aligned byte data without flushing bit accumulator
void BadBitWriter::PutBytes(const uint8_t* data, size_t len) {
    // BUG: bit_offset_ > 0 means bits are buffered in accumulator!
    // Appending directly to buffer_ corrupts the stream order.
    buffer_->append(data, len);
}
```

**VERIFICATION METHOD**:
Fuzz testing of arbitrary bit-width packing interleaved with VLQ integers:
```cpp
TEST(BitStreamTest, InterleavedBitAndByteWrites) {
    faststring buf;
    BitWriter writer(&buf);
    writer.PutValue(5, 3); // 3 bits
    writer.Flush(/*align=*/true); // Must pad 5 bits and advance 1 byte
    writer.PutVlqInt(128); // Multi-byte VLQ
    
    BitReader reader(buf.data(), buf.size());
    uint64_t v;
    EXPECT_TRUE(reader.GetValue(3, &v));
    EXPECT_EQ(5, v);
    reader.advance_bytes(0); // Align
    uint32_t vlq;
    EXPECT_TRUE(reader.GetVlqInt(&vlq));
    EXPECT_EQ(128, vlq);
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-14T08:20:41.465Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797236441465",
    "title": "The BitStream Little-Endian Boundary Flush Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "StarRocks/starrocks",
    "source_uri": "https://github.com/StarRocks/starrocks",
    "source_version": "HEAD",
    "content_hash": "09c92faba423c714435eb60692f2c97d088f2657c6d1320e68d0e9f95a5e3cad"
  },
  "evidence_fingerprint": "5c7fbcc97293e38f",
  "dimensions": {
    "source_reliability": {
      "status": "PASS",
      "score": 0.6,
      "tier": "TIER_3_COMMUNITY_OPEN",
      "findings": [],
      "details": [
        "Source originates from community open repository",
        "Source version unpinned (HEAD), subject to upstream drift",
        "Cryptographic SHA-256 payload integrity hash present"
      ]
    },
    "evidence_quality": {
      "status": "FAIL",
      "score": 0,
      "corroboration_tier": "INDEPENDENCE_UNVERIFIED",
      "effective_sources": 0,
      "direct_evidence_ratio": 0,
      "findings": [],
      "details": [
        "Direct empirical evidence ratio: 0% (0/5)",
        "Evidence-to-claim lexical alignment: 0%"
      ]
    },
    "technical_correctness": {
      "status": "PASS",
      "score": 1,
      "is_adversarial": false,
      "has_dangerous_security": false,
      "directive_opposition": false,
      "opposing_rule": null,
      "unsupported_assumptions": [],
      "findings": [],
      "details": [
        "No direct opposition with canonical operating directives",
        "Substantive technical content verified (> 40 chars)"
      ]
    },
    "reusability": {
      "status": "PASS",
      "score": 1,
      "is_generic_pattern": true,
      "has_local_paths": false,
      "findings": [],
      "details": [
        "Free of local workstation path artifacts",
        "Expresses generalized engineering invariants (3 architectural markers)",
        "Explicit WHEN TO APPLY scope defined"
      ]
    },
    "completeness": {
      "status": "PASS",
      "score": 1,
      "has_rule": true,
      "has_why": true,
      "has_when": true,
      "missing_fields": [],
      "details": [
        "Preserves normative RULE declaration",
        "Preserves technical rationale (WHY)",
        "Preserves operational boundary (WHEN TO APPLY)",
        "Includes explicit negative example / anti-pattern contrast"
      ]
    },
    "freshness": {
      "status": "WARN",
      "score": 1,
      "staleness_risk": "MEDIUM",
      "findings": [],
      "details": [
        "Free of known deprecated runtimes (Python 2, Node < 14, Webpack 1-3, React < 16)",
        "Harvested/verified timestamp recorded: 2026-12-14T08:20:41.465Z"
      ]
    },
    "duplication_and_conflict": {
      "status": "PASS",
      "score": 1,
      "is_duplicate": false,
      "duplicate_target": null,
      "is_contradiction": false,
      "conflicting_rule": null,
      "findings": [],
      "details": []
    }
  },
  "detected_contradictions": [],
  "missing_information": [
    "Empirical evidence records"
  ],
  "limitations": [
    "Staleness risk: MEDIUM"
  ],
  "evidence_references": [
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "72325cdcada66aee97e7742448685dcf89d4274822af26966b7552b99745af78"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
