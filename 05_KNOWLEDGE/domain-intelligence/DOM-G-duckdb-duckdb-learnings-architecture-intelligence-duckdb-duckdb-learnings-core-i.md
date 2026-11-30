# Domain G — Architecture Intelligence: Architecture Intelligence: duckdb-duckdb-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "duckdb-duckdb-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-11-30T19:15:48.084Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-duckdb-duckdb-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [duckdb-duckdb-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-11-30T19:15:48.084Z`  
> **Learning ID**: `LEARN-EVO-duckdb-duckdb-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: E (Creative Intelligence), D (Research & Knowledge Intelligence), H (Technical Construction Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), F (Design Intelligence), L (Deployment & Operations Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 66%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from duckdb-duckdb-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/duckdb-duckdb-learnings.md`  
> **Source**: github ([https://github.com/duckdb/duckdb](https://github.com/duckdb/duckdb))  
> **Source Version**: `06afe915`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-11-30T19:15:41.950Z  
> **Learning ID**: `learn-github-duckdb-duckdb`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): duckdb/duckdb

> **Canonical Artifact**: `07_PROJECT_LEARNING/duckdb-duckdb-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/duckdb/duckdb](https://github.com/duckdb/duckdb))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-11-30T19:15:41.944Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `duckdb/duckdb`
- **Description**: DuckDB is a high-performance analytical database system
- **Primary Language / Ecosystem**: C++
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 43522 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `benchmark/micro/concurrent_commits.cpp`
```
#include "benchmark_runner.hpp"
#include "duckdb_benchmark_macro.hpp"
#include "duckdb/common/local_file_system.hpp"
#include "duckdb/common/virtual_file_system.hpp"

#include <chrono>
#include <thread>
#include <vector>

using namespace duckdb;

// A LocalFileSystem whose fsync is a fixed delay, emulating high-latency durable storage (e.g.
// networked disks). A zero delay skips the fsync altogether, which measures the commit path itself
class DelayFsyncFileSystem : public LocalFileSystem {
public:
	explicit DelayFsyncFileSystem(int64_t delay_us_p) : delay_us(delay_us_p) {
	}
	void FileSync(FileHandle &handle) override {
		if (delay_us > 0) {
			std::this_thread::sleep_for(std::chrono::microseconds(delay_us));
		}
	}

private:
	int64_t delay_us;
};

// Owns a persistent database whose WAL fsync latency is simulated. The base
// DuckDBBenchmarkState db/conn (in-memory) are unused; all work runs on persistent_db.
struct ConcurrentCommitState : public DuckDBBenchmarkState {
	duckdb::unique_ptr<DuckDB> persistent_db;

	explicit ConcurrentCommitState(int64_t delay_us) : DuckDBBenchmarkState(string()) {
		DBConfig config;
		config.file_system = make_uniq<VirtualFileSystem>(make_uniq<DelayFsyncFileSystem>(delay_us));
		string path = "duckdb_concurrent_commits_bench.db";
		DeleteDatabase(path);
		persistent_db = make_uniq<DuckDB>(path, &config);
		Connection con(*persistent_db);
		// keep the whole run on the WAL path - do not checkpoint mid-run
		con.Query("SET checkpoint_threshold='1TB'");
	}
};

// NUM_THREADS connections each commit COMMITS_PER_THREAD single-row INSERTs. Every auto-commit
// INSERT is its own transaction, so concurrent committers share their WAL fsyncs
struct ConcurrentCommits {
	static void Load(DuckDBBenchmarkState *state_p) {
		auto state = (ConcurrentCommitState *)state_p;
		Connection con(*state->persistent_db);
		con.Query("CREATE TABLE integers(i INTEGER, t INTEGER)");
	}
	static void Run(DuckDBBenchmarkState *state_p, int64_t num_threads, int64_t commits_per_thread) {
		auto state = (ConcurrentCommitState *)state_p;
		std::vector<std::thread> threads;
		for (int64_t t = 0; t < num_threads; t++) {
			threads.emplace_back([state, t, commits_per_thread]() {
				Connection con(*state->persistent_db);
				for (int64_t i = 0; i < commits_per_thread; i++) {
					con.Query("INSERT INTO integers VALUES (" + std::to_string(i) + ", " + std::to_string(t) + ")");
				}
			});
		}
		for (auto &thread : threads) {
			thread.join();
		}
	}
	static void Cleanup(DuckDBBenchmarkState *state_p) {
		auto state = (ConcurrentCommitState *)state_p;
		Connection con(*state->persistent_db);
		con.Query("DROP TABLE integers");
		con.Query("CREATE TABLE integers(i INTEGER, t INTEGER)");
	}
	static string Info(int64_t num_threads, int64_t commits_per_thread, int64_t delay_us) {
		return std::to_string(num_threads) + " threads commit " + std::to_string(num_threads * commits_per_thread) +
		       " INSERT transactions, " + std::to_string(delay_us) + "us simulated WAL fsync latency";
	}
};

#define CONCURRENT_COMMITS_BENCHMARK(NUM_THREADS, COMMITS_PER_THREAD, DELAY_US)                                        \
	duckdb::unique_ptr<DuckDBBenchmarkState> CreateBenchmarkState() override {                                         \
		return make_uniq<ConcurrentCommitState>(DELAY_US);                                                             \
	}                                                                                                                  \
	void Load(DuckDBBenchmarkState *state) override {                                                                  \
		ConcurrentCommits::Load(state);                                                                                \
	}                                                                                                                  \
	void RunBenchmark(DuckDBBenchmarkState *state) override {                                                          \
		ConcurrentCommits::Run(state, NUM_THREADS, COMMITS_PER_THREAD);                                                \
	}                                                                                                                  \
	void Cleanup(DuckDBBenchmarkState *state) override {                                                               \
		ConcurrentCommits::Cleanup(state);                                                                             \
	}                                                                                                                  \
	string VerifyResult(QueryResult *result) override {                                                                \
		return string();                                                                                               \
	}                                                                                                                  \
	string BenchmarkInfo() override {                                                                                  \
		return ConcurrentCommits::Info(NUM_THREADS, COMMITS_PER_THREAD, DELAY_US);                                     \
	}

// no fsync (fixed 16000 total commits)
DUCKDB_BENCHMARK(ConcurrentCommits1Thread, "[wal]")
CONCURRENT_COMMITS_BENCHMARK(1, 16000, 0)
FINISH_BENCHMARK(ConcurrentCommits1Thread)

DUCKDB_BENCHMARK(ConcurrentCommits4Threads, "[wal]")
CONCURRENT_COMMITS_BENCHMARK(4, 4000, 0)
FINISH_BENCHMARK(ConcurrentCommits4Threads)

DUCKDB_BENCHMARK(ConcurrentCommits8Threads, "[wal]")
CONCURRENT_COMMITS_BENCHMARK(8, 2000, 0)
FINISH_BENCHMARK(ConcurrentCommits8Threads)

DUCKDB_BENCHMARK(ConcurrentCommits16Threads, "[wal]")
CONCURRENT_COMMITS_BENCHMARK(16, 1000, 0)
FINISH_BENCHMARK(ConcurrentCommits16Threads)

DUCKDB_BENCHMARK(ConcurrentCommits32Threads, "[wal]")
CONCURRENT_COMMITS_BENCHMARK(32, 500, 0)
FINISH_BENCHMARK(ConcurrentCommits32Threads)

// 1ms simulated fsync latency (fixed 800 total commits)
DUCKDB_BENCHMARK(ConcurrentCommits1Thread1ms, "[wal]")
CONCURRENT_COMMITS_BENCHMARK(1, 800, 1000)
FINISH_BENCHMARK(ConcurrentCommits1Thread1ms)

DUCKDB_BENCHMARK(ConcurrentCommits4Threads1ms, "[wal]")
CONCURRENT_COMMITS_BENCHMARK(4, 200, 1000)
FINISH_BENCHMARK(ConcurrentCommits4Threads1ms)

DUCKDB_BENCHMARK(ConcurrentCommits8Threads1ms, "[wal]")
CONCURRENT_COMMITS_BENCHMARK(8, 100, 1000)
FINISH_BENCHMARK(ConcurrentCommits8Threads1ms)

DUCKDB_BENCHMARK(ConcurrentCommits16Threads1ms, "[wal]")
CONCURRENT_COMMITS_BENCHMARK(16, 50, 1000)
FINISH_BENCHMARK(ConcurrentCommits16Threads1ms)

DUCKDB_BENCHMARK(ConcurrentCommits32Threads1ms, "[wal]")
CONCURRENT_COMMITS_BENCHMARK(32, 25, 1000)
FINISH_BENCHMARK(ConcurrentCommits32Threads1ms)

// 10ms simulated fsync latency (fixed 160 total commits)
DUCKDB_BENCHMARK(ConcurrentCommits1Thread10ms, "[wal]")
CONCURRENT_COMMITS_BENCHMARK(1, 160, 10000)
FINISH_BENCHMARK(ConcurrentCommits1Thread10ms)

DUCKDB_BENCHMARK(ConcurrentCommits4Threads10ms, "[wal]")
CONCURRENT_COMMITS_BENCHMARK(4, 40, 10000)
FINISH_BENCHMARK(ConcurrentCommits4Threads10ms)

DUCKDB_BENCHMARK(ConcurrentCommits8Threads10ms, "[wal]")
CONCURRENT_COMMITS_BENCHMARK(8, 20, 10000)
FINISH_BENCHMARK(ConcurrentCommits8Threads10ms)

DUCKDB_BENCHMARK(ConcurrentCommits16Threads10ms, "[wal]")
CONCURRENT_COMMITS_BENCHMARK(16, 10, 10000)
FINISH_BENCHMARK(ConcurrentCommits16Threads10ms)

DUCKDB_BENCHMARK(ConcurrentCommits32Threads10ms, "[wal]")
CONCURRENT_COMMITS_BENCHMARK(32, 5, 10000)
FINISH_BENCHMARK(ConcurrentCommits32Threads10ms)

```

### Core Architecture Module: `extension/core_functions/aggregate/algebraic/avg.cpp`
```
#include "core_functions/aggregate/algebraic_functions.hpp"
#include "core_functions/aggregate/sum_helpers.hpp"
#include "duckdb/common/bignum.hpp"
#include "duckdb/common/types/decimal_helper.hpp"
#include "duckdb/common/types/string_heap.hpp"
#include "duckdb/common/types/decimal.hpp"
#include "duckdb/common/types/hugeint.hpp"
#include "duckdb/common/types/time.hpp"
#include "duckdb/function/aggregate/bignum_aggregates.hpp"
#include "duckdb/common/exception.hpp"
#include "duckdb/common/likely.hpp"
#include "duckdb/function/function_set.hpp"
#include "duckdb/planner/expression.hpp"
#include "duckdb/planner/expression/bound_aggregate_expression.hpp"

#include <cmath>

namespace duckdb {

namespace {

template <class T>
struct AvgState {
	static constexpr const char *STATE_NAMES[] = {"count", "value"};
	using STATE_TYPE = StructStateType<uint64_t, T>;

	uint64_t count;
	T value;

	void Combine(const AvgState<T> &other) {
		this->count += other.count;
		CombineSumStateValue(this->value, other.value);
	}
};

struct IntervalAvgState {
	static constexpr const char *STATE_NAMES[] = {"count", "value"};
	using STATE_TYPE = StructStateType<int64_t, interval_t>;

	int64_t count;
	interval_t value;

	void Combine(const IntervalAvgState &other) {
		this->count += other.count;
		this->value = AddOperator::Operation<interval_t, interval_t, interval_t>(this->value, other.value);
	}
};

struct KahanAvgState {
	static constexpr const char *STATE_NAMES[] = {"count", "value", "err"};
	using STATE_TYPE = StructStateType<uint64_t, double, double>;

	uint64_t count;
	double value;
	double err;

	void Combine(const KahanAvgState &other) {
		this->count += other.count;
		KahanAddInternal(other.value, this->value, this->err);
		this->err += other.err;
	}
};

struct AverageDecimalBindData : public FunctionData {
	AverageDecimalBindData(double scale, uint32_t decimal_scale) : scale(scale), decimal_scale(decimal_scale) {
	}

	//! 10^decimal_scale, the divisor of the unscaled sum
	double scale;
	uint32_t decimal_scale;

public:
	unique_ptr<FunctionData> Copy() const override {
		return make_uniq<AverageDecimalBindData>(scale, decimal_scale);
	};

	bool Equals(const FunctionData &other_p) const override {
		auto &other = other_p.Cast<AverageDecimalBindData>();
		return scale == other.scale && decimal_scale == other.decimal_scale;
	}
};

struct AverageSetOperation {
	template <class STATE>
	static void Combine(const STATE &source, STATE &target, AggregateInputData &) {
		target.Combine(source);
	}
	template <class STATE>
	static void AddValues(STATE &state, idx_t count) {
		state.count += count;
	}
};

template <class T>
static T GetAverageDivident(uint64_t count, optional_ptr<const FunctionData> bind_data) {
	T divident = T(count);
	if (bind_data) {
		auto &avg_bind_data = bind_data->Cast<AverageDecimalBindData>();
		divident *= avg_bind_data.scale;
	}
	return divident;
}

struct IntegerAverageOperation : public BaseSumOperation<AverageSetOperation, RegularAdd> {
	template <class STATE, class OP>
	static void RepeatedCombine(const STATE &source, STATE &target, AggregateInputData &input, idx_t count) {
		RepeatedAverageState::Combine(source, target, input, count);
	}

	template <class T, class STATE>
	static void Finalize(STATE &state, T &target, AggregateFinalizeData &finalize_data) {
		if (state.count == 0) {
			finalize_data.ReturnNull();
		} else {
			double divident = GetAverageDivident<double>(state.count, finalize_data.input.bind_data);
			target = double(state.value) / divident;
		}
	}
};

struct IntegerAverageOperationHugeint : public BaseSumOperation<AverageSetOperation, AddToHugeint> {
	template <class STATE, class OP>
	static void RepeatedCombine(const STATE &source, STATE &target, AggregateInputData &input, idx_t count) {
		RepeatedAverageState::Combine(source, target, input, count);
	}

	template <class T, class STATE>
	static void Finalize(STATE &state, T &target, AggregateFinalizeData &finalize_data) {
		if (state.count == 0) {
			finalize_data.ReturnNull();
		} else {
			long double divident = GetAverageDivident<long double>(state.count, finalize_data.input.bind_data);
			target = Hugeint::Cast<long double>(state.value) / divident;
		}
	}
};

struct DiscreteAverageOperation : public BaseSumOperation<AverageSetOperation, AddToHugeint> {
	template <class STATE, class OP>
	static void RepeatedCombine(const STATE &source, STATE &target, AggregateInputData &input, idx_t count) {
		RepeatedAverageState::Combine(source, target, input, count);
	}

	template <class T, class STATE>
	static void Finalize(STATE &state, T &target, AggregateFinalizeData &finalize_data) {
		if (state.count == 0) {
			finalize_data.ReturnNull();
		} else {
			hugeint_t remainder;
			target = Hugeint::Cast<T>(Hugeint::DivMod(state.value, state.count, remainder));
			// Round the result
			target += (remainder > (state.count / 2));
		}
	}
};

//! The average of timestamps with an infinity is that infinity, or NULL with both, as for DOUBLE it is NaN. A state
//! that saw an infinity has the maximum count and the infinities as its value
struct TimestampAverageOperation : public DiscreteAverageOperation {
	static constexpr uint64_t INFINITE_COUNT = NumericLimits<uint64_t>::Maximum();
	static constexpr uint64_t POSITIVE_INFINITY = 1;
	static constexpr uint64_t NEGATIVE_INFINITY = 2;
	static constexpr uint64_t BOTH_INFINITIES = POSITIVE_INFINITY | NEGATIVE_INFINITY;

	template <class STATE>
	static void AddInfinities(STATE &state, uint64_t infinities) {
		if (state.count != INFINITE_COUNT) {
			state.count = INFINITE_COUNT;
			state.value = hugeint_t(0);
		}
		state.value.lower |= infinities;
	}

	static uint64_t GetInfinity(int64_t input) {
		return input > 0 ? POSITIVE_INFINITY : NEGATIVE_INFINITY;
	}

	template <class STATE, class OP>
	static void Combine(const STATE &source, STATE &target, AggregateInputData &) {
		if (source.count == INFINITE_COUNT) {
			AddInfinities(target, source.value.lower);
		} else if (source.count != 0 && target.count != INFINITE_COUNT) {
			if (target.count == 0) {
				// an empty target holds no sum
				target.value = hugeint_t(0);
			}
			if (!TryAddOperator::Operation(target.count, source.count, target.count) ||
			    target.count == INFINITE_COUNT) {
				throw OutOfRangeException("Overflow in aggregate state combine");
			}
			CombineSumStateValue(target.value, source.value);
		}
	}

	template <class STATE, class OP>
	static void RepeatedCombine(const STATE &source, STATE &target, AggregateInputData &input, idx_t count) {
		if (source.count == INFINITE_COUNT) {
			if (count > 0) {
				AddInfinities(target, source.value.lower);
			}
		} else if (target.count != INFINITE_COUNT) {
			DiscreteAverageOperation::RepeatedCombine<STATE, OP>(source, target, input, count);
			if (target.count == INFINITE_COUNT) {
				throw OutOfRangeException("Overflow in repeated aggregate state combine");
			}
		}
	}

	template <class INPUT_TYPE, class STATE, class OP>
	static void Operation(STATE &state, const INPUT_TYPE &input, AggregateUnaryInput &unary_input) {
		if (DUCKDB_UNLIKELY(!timestamp_t(input).IsFinite())) {
			AddInfinities(state, GetInfinity(input));
		} else if (state.count != INFINITE_COUNT) {
			DiscreteAverageOperation::Operation<INPUT_TYPE, STATE, OP>(state, input, unary_input);
		}
	}

	template <class INPUT_TYPE, class STATE, class OP>
	static void ConstantOperation(STATE &state, const INPUT_TYPE &input, AggregateUnaryInput &unary_input,
	                              idx_t count) {
		if (DUCKDB_UNLIKELY(!timestamp_t(input).IsFinite())) {
			AddInfinities(state, GetInfinity(input));
		} else if (state.count != INFINITE_COUNT) {
			DiscreteAverageOperation::ConstantOperation<INPUT_TYPE, STATE, OP>(state, input, unary_input, count);
		}
	}

	template <class T, class STATE>
	static void Finalize(STATE &state, T &target, AggregateFinalizeData &finalize_data) {
		if (state.count != INFINITE_COUNT) {
			DiscreteAverageOperation::Finalize<T, STATE>(state, target, finalize_data);
		} else if (state.value == hugeint_t(POSITIVE_INFINITY)) {
			target = timestamp_t::infinity().value;
		} else if (state.value == hugeint_t(NEGATIVE_INFINITY)) {
			target = timestamp_t::ninfinity().value;
		} else {
			finalize_data.ReturnNull();
		}
	}
};

//! The average of timestamps in nanosecond resolution - mirrors TimestampAverageOperation, but
//! interprets the state value as a nanosecond timestamp so infinity is the ns infinity
template <class NS_TIMESTAMP>
struct TimestampNSAverageOperation : public DiscreteAverageOperation {
	static constexpr uint64_t INFINITE_COUNT = NumericLimits<uint64_t>::Maximum();
	static constexpr uint64_t POSITIVE_INFINITY = 1;
	static constexpr uint64_t NEGATIVE_INFINITY = 2;
	static constexpr uint64_t BOTH_INFINITIES = POSITIVE_INFINITY | NEGATIVE_INFINITY;

	template <class STATE>
	static void AddInfinities(STATE &state, uint64_t infinities) {
		if (state.count != INFINITE_COUNT) {
			state.count = INFINITE_COUNT;
			state.value = hugeint_t(0);
		}
		state.value.lower |= infinities;
	}

	static uint64_t GetInfinity(int64_t input) {
		return input > 0 ? POSITIVE_INFINITY : NEGATIVE_INFINITY;
	}

	template <class STATE, class OP>
	static void Combine(const STATE &source, STATE &target, AggregateInputData &) {
		if (source.count == INFINITE_COUNT) {
			AddInfinities(target, source.value.lower);
		} else if (source.count != 0 && target.count != INFINITE_COUNT) {
			if (target.count == 0) {
				// an empty target holds no sum
				target.value = hugeint_t(0);
			}
			if (!TryAddOperator::Operation(target.count, source.count, target.count) ||
			    target.count == INFINITE_COUNT) {
				throw OutOfRangeException("Overflow in aggregate state combine");
			}
			CombineSumStateValue(target.value, source.value);
		}
	}

	template <class STATE, class OP>
	static void RepeatedCombine(const STATE &source, STATE &target, AggregateInputData &input, idx_t count) {
		if (source.count == INFINITE_COUNT) {
			if (count > 0) {
				AddInfinit
```

### Core Architecture Module: `extension/core_functions/aggregate/algebraic/corr.cpp`
```
#include "core_functions/aggregate/algebraic_functions.hpp"
#include "core_functions/aggregate/algebraic/covar.hpp"
#include "core_functions/aggregate/algebraic/stddev.hpp"
#include "core_functions/aggregate/algebraic/corr.hpp"
#include "duckdb/function/function_set.hpp"

namespace duckdb {

AggregateFunction CorrFun::GetFunction() {
	auto fun = AggregateFunction::BinaryAggregate<CorrState, double, double, double, CorrOperation>(
	    LogicalType::DOUBLE, LogicalType::DOUBLE, LogicalType::DOUBLE);
	fun.GetSignature().GetParameter(0).SetName("y");
	fun.GetSignature().GetParameter(1).SetName("x");
	return fun;
}
} // namespace duckdb

```

### Core Architecture Module: `extension/core_functions/aggregate/algebraic/covar.cpp`
```
#include "core_functions/aggregate/algebraic_functions.hpp"
#include "core_functions/aggregate/algebraic/covar.hpp"

namespace duckdb {

AggregateFunction CovarPopFun::GetFunction() {
	auto fun = AggregateFunction::BinaryAggregate<CovarState, double, double, double, CovarPopOperation>(
	    LogicalType::DOUBLE, LogicalType::DOUBLE, LogicalType::DOUBLE);
	fun.GetSignature().GetParameter(0).SetName("y");
	fun.GetSignature().GetParameter(1).SetName("x");
	return fun;
}

AggregateFunction CovarSampFun::GetFunction() {
	auto fun = AggregateFunction::BinaryAggregate<CovarState, double, double, double, CovarSampOperation>(
	    LogicalType::DOUBLE, LogicalType::DOUBLE, LogicalType::DOUBLE);
	fun.GetSignature().GetParameter(0).SetName("y");
	fun.GetSignature().GetParameter(1).SetName("x");
	return fun;
}

} // namespace duckdb

```

### Core Architecture Module: `extension/core_functions/aggregate/algebraic/stddev.cpp`
```
#include "core_functions/aggregate/algebraic_functions.hpp"
#include "duckdb/function/function_set.hpp"
#include "core_functions/aggregate/algebraic/stddev.hpp"

namespace duckdb {

AggregateFunction StdDevSampFun::GetFunction() {
	auto fun = AggregateFunction::UnaryAggregate<StddevState, double, double, STDDevSampOperation>(LogicalType::DOUBLE,
	                                                                                               LogicalType::DOUBLE);
	fun.GetSignature().GetParameter(0).SetName("x");
	return fun;
}

AggregateFunction StdDevPopFun::GetFunction() {
	auto fun = AggregateFunction::UnaryAggregate<StddevState, double, double, STDDevPopOperation>(LogicalType::DOUBLE,
	                                                                                              LogicalType::DOUBLE);
	fun.GetSignature().GetParameter(0).SetName("x");
	return fun;
}

AggregateFunction VarPopFun::GetFunction() {
	auto fun = AggregateFunction::UnaryAggregate<StddevState, double, double, VarPopOperation>(LogicalType::DOUBLE,
	                                                                                           LogicalType::DOUBLE);
	fun.GetSignature().GetParameter(0).SetName("x");
	return fun;
}

AggregateFunction VarSampFun::GetFunction() {
	auto fun = AggregateFunction::UnaryAggregate<StddevState, double, double, VarSampOperation>(LogicalType::DOUBLE,
	                                                                                            LogicalType::DOUBLE);
	fun.GetSignature().GetParameter(0).SetName("x");
	return fun;
}

AggregateFunction StandardErrorOfTheMeanFun::GetFunction() {
	auto fun = AggregateFunction::UnaryAggregate<StddevState, double, double, StandardErrorOfTheMeanOperation>(
	    LogicalType::DOUBLE, LogicalType::DOUBLE);
	fun.GetSignature().GetParameter(0).SetName("x");
	return fun;
}

} // namespace duckdb

```

### Core Architecture Module: `extension/core_functions/aggregate/holistic/approx_top_k.cpp`
```
#include "duckdb/common/vector/flat_vector.hpp"
#include "duckdb/common/vector/vector_iterator.hpp"
#include "duckdb/common/vector/list_vector.hpp"
#include "duckdb/common/vector/struct_vector.hpp"
#include "core_functions/aggregate/histogram_helpers.hpp"
#include "core_functions/aggregate/holistic_functions.hpp"
#include "duckdb/common/arena_containers/arena_vector.hpp"

namespace duckdb {

namespace {

static constexpr int64_t MAX_APPROX_K = 1000000;

struct ApproxTopKString {
	ApproxTopKString() : str(UINT32_C(0)), hash(0) {
	}
	ApproxTopKString(string_t str_p, hash_t hash_p) : str(str_p), hash(hash_p) {
	}

	string_t str;
	hash_t hash;
};

// approx top k algorithm based on "A parallel space saving algorithm for frequent items and the Hurwitz zeta
// distribution" arxiv link -  https://arxiv.org/pdf/1401.0702
// together with the filter extension (Filtered Space-Saving) from "Estimating Top-k Destinations in Data Streams"
struct ApproxTopKValue {
	//! The counter
	idx_t count = 0;
	//! Index in the values array
	idx_t index = 0;
	//! The string value
	ApproxTopKString str_val;
	//! Allocated data
	char *dataptr = nullptr;
	uint32_t size = 0;
	idx_t capacity = 0;
};

struct InternalApproxTopKState {
	explicit InternalApproxTopKState(ArenaAllocator &allocator) : values(allocator), filter(allocator) {
	}

	// the top-k data structure has two components
	// a list of k values sorted on "count" (i.e. values[0] has the lowest count)
	// a lookup table: open addressing over the stored values, 0 = empty, otherwise the stored_values index + 1
	ApproxTopKValue *stored_values = nullptr;
	unsafe_arena_vector<reference<ApproxTopKValue>> values;
	unsafe_arena_vector<idx_t> filter;
	uint32_t *lookup = nullptr;
	idx_t lookup_mask = 0;
	idx_t lookup_count = 0;
	idx_t k = 0;
	idx_t capacity = 0;
	idx_t filter_mask = 0;

	void Initialize(ArenaAllocator &allocator, idx_t kval) {
		static constexpr idx_t MONITORED_VALUES_RATIO = 3;
		static constexpr idx_t FILTER_RATIO = 8;

		D_ASSERT(values.empty());
		k = kval;
		if (k > MAX_APPROX_K) {
			throw InvalidInputException("Requested 'k' (%d) is bigger than accepted max (%d)", kval, MAX_APPROX_K);
		}
		capacity = kval * MONITORED_VALUES_RATIO;
		// the stored values are constructed when they are first used
		stored_values = reinterpret_cast<ApproxTopKValue *>(
		    allocator.AllocateAligned(MaxValue<idx_t>(capacity, 1) * sizeof(ApproxTopKValue)));
		values.reserve(capacity);

		// at most half of the lookup table is ever used, so probing always ends at an empty slot
		const idx_t lookup_size = NextPowerOfTwo(capacity * 2);
		lookup_mask = lookup_size - 1;
		lookup = reinterpret_cast<uint32_t *>(allocator.AllocateAligned(lookup_size * sizeof(uint32_t)));
		memset(lookup, 0, lookup_size * sizeof(uint32_t));

		// we scale the filter based on the amount of values we are monitoring
		idx_t filter_size = NextPowerOfTwo(capacity * FILTER_RATIO);
		filter_mask = filter_size - 1;
		filter.resize(filter_size);
	}

	uint32_t SlotId(const ApproxTopKValue &value) const {
		D_ASSERT(&value >= stored_values && &value < stored_values + capacity);
		return UnsafeNumericCast<uint32_t>(&value - stored_values);
	}

	ApproxTopKValue *Find(const ApproxTopKString &key) const {
		for (idx_t pos = key.hash & lookup_mask; lookup[pos] != 0; pos = (pos + 1) & lookup_mask) {
			auto &entry = stored_values[lookup[pos] - 1];
			if (entry.str_val.hash == key.hash && Equals::Operation(entry.str_val.str, key.str)) {
				return &entry;
			}
		}
		return nullptr;
	}

	//! Insert a value whose key is known to be absent
	void Insert(ApproxTopKValue &value) {
		D_ASSERT(lookup_count < capacity);
		idx_t pos = value.str_val.hash & lookup_mask;
		while (lookup[pos] != 0) {
			pos = (pos + 1) & lookup_mask;
		}
		lookup[pos] = SlotId(value) + 1;
		lookup_count++;
	}

	//! Insert a value, returns false if its key is already present
	bool TryInsert(ApproxTopKValue &value) {
		idx_t pos = value.str_val.hash & lookup_mask;
		for (; lookup[pos] != 0; pos = (pos + 1) & lookup_mask) {
			auto &entry = stored_values[lookup[pos] - 1];
			if (entry.str_val.hash == value.str_val.hash && Equals::Operation(entry.str_val.str, value.str_val.str)) {
				return false;
			}
		}
		lookup[pos] = SlotId(value) + 1;
		lookup_count++;
		return true;
	}

	//! Remove a value (by identity) from the lookup table, backward-shifting the entries after it
	void Erase(const ApproxTopKValue &value) {
		const auto id = SlotId(value) + 1;
		idx_t pos = value.str_val.hash & lookup_mask;
		while (lookup[pos] != id) {
			if (lookup[pos] == 0) {
				throw InternalException("approx_top_k: erased value is not in the lookup table");
			}
			pos = (pos + 1) & lookup_mask;
		}
		lookup[pos] = 0;
		lookup_count--;
		for (idx_t next = (pos + 1) & lookup_mask; lookup[next] != 0; next = (next + 1) & lookup_mask) {
			const idx_t home = stored_values[lookup[next] - 1].str_val.hash & lookup_mask;
			if (((next - home) & lookup_mask) >= ((next - pos) & lookup_mask)) {
				lookup[pos] = lookup[next];
				lookup[next] = 0;
				pos = next;
			}
		}
	}

	static void CopyValue(ApproxTopKValue &value, const ApproxTopKString &input, ArenaAllocator &allocator) {
		value.str_val.hash = input.hash;
		if (input.str.IsInlined()) {
			// no need to copy
			value.str_val = input;
			return;
		}
		value.size = UnsafeNumericCast<uint32_t>(input.str.GetSize());
		if (value.size > value.capacity) {
			// need to re-allocate for this value
			value.capacity = NextPowerOfTwo(value.size);
			value.dataptr = char_ptr_cast(allocator.Allocate(value.capacity));
		}
		// copy over the data
		memcpy(value.dataptr, input.str.GetData(), value.size);
		value.str_val.str = string_t(value.dataptr, value.size);
	}

	void InsertOrReplaceEntry(const ApproxTopKString &input, AggregateInputData &aggr_input, idx_t increment = 1) {
		if (values.size() < capacity) {
			D_ASSERT(increment > 0);
			// we can always add this entry
			auto &val = *new (stored_values + values.size()) ApproxTopKValue();
			val.index = values.size();
			values.push_back(val);
		}
		auto &value = values.back().get();
		if (value.count > 0) {
			// the capacity is reached - replace the entry with the lowest count
			// erase it from the lookup table (before CopyValue overwrites its hash and data)
			// and set the filter for the minimum value back to the current minimum value
			filter[value.str_val.hash & filter_mask] = value.count;
			Erase(value);
		}
		CopyValue(value, input, aggr_input.allocator);
		Insert(value);
		IncrementCount(value, increment);
	}

	//! Returns true if an unmonitored input is only counted in the filter
	bool FilterInput(const ApproxTopKString &input) {
		if (values.size() < capacity) {
			return false;
		}
		// instead of monitoring the value immediately, we add to its slot in the filter
		// ONLY when the filter slot reaches the current min count, we start monitoring the value
		// this speeds up the algorithm as switching monitor values means we need to erase/insert in the hash table
		auto &filter_value = filter[input.hash & filter_mask];
		if (filter_value + 1 < values.back().get().count) {
			filter_value++;
			return true;
		}
		return false;
	}

	void IncrementCount(ApproxTopKValue &value, idx_t increment = 1) {
		value.count += increment;
		// maintain sortedness of "values"
		// swap while we have a higher count than the next entry
		while (value.index > 0 && values[value.index].get().count > values[value.index - 1].get().count) {
			// swap the elements around
			auto &left = values[value.index];
			auto &right = values[value.index - 1];
			std::swap(left.get().index, right.get().index);
			std::swap(left, right);
		}
	}

	void Verify() const {
#ifdef DEBUG
		D_ASSERT(lookup_count == values.size());
		D_ASSERT(values.size() <= capacity);
		for (idx_t k = 0; k < values.size(); k++) {
			auto &val = values[k].get();
			D_ASSERT(val.count > 0);
			// verify the lookup table finds exactly this value
			D_ASSERT(Find(val.str_val) == &val);
			// verify the index is correct
			D_ASSERT(val.index == k);
			if (k > 0) {
				// sortedness
				D_ASSERT(val.count <= values[k - 1].get().count);
			}
		}
#endif
	}
};

struct ApproxTopKState {
	//! nullptr if no value has been added yet
	InternalApproxTopKState *state;
};

struct ApproxTopKOperation {
	template <class TYPE, class STATE>
	static void Operation(STATE &aggr_state, const TYPE &input, AggregateInputData &aggr_input,
	                      const Vector &top_k_vector, idx_t offset, idx_t count) {
		if (!aggr_state.state || aggr_state.state->values.empty()) {
			static constexpr int64_t MAX_APPROX_K = 1000000;
			// not initialized yet - initialize the K value and set all counters to 0
			auto top_k_format = top_k_vector.Values<int64_t>();
			auto top_k_entry = top_k_format[offset];
			if (!top_k_entry.IsValid()) {
				throw InvalidInputException("Invalid input for approx_top_k: k value cannot be NULL");
			}
			auto kval = top_k_entry.GetValue();
			if (kval <= 0) {
				throw InvalidInputException("Invalid input for approx_top_k: k value must be > 0");
			}
			if (kval >= MAX_APPROX_K) {
				throw InvalidInputException("Invalid input for approx_top_k: k value must be < %d", MAX_APPROX_K);
			}
			// an existing empty state is only reused if its k matches
			if (!aggr_state.state || aggr_state.state->k != UnsafeNumericCast<idx_t>(kval)) {
				aggr_state.state = aggr_input.allocator.Make<InternalApproxTopKState>(aggr_input.allocator);
				aggr_state.state->Initialize(aggr_input.allocator, UnsafeNumericCast<idx_t>(kval));
			}
		}
		auto &state = *aggr_state.state;
		ApproxTopKString topk_string(input, Hash(input));
		auto entry = state.Find(topk_string);
		if (entry) {
			// the input is monitored - increment the count
			state.IncrementCount(*entry);
		} else if (!state.FilterInput(topk_string)) {
			// the input is not monitored and passes the filter - start monitoring it
			state.InsertOrReplaceEntry(topk_string, aggr_input);
		}
	}

	template <cla
```

### Core Architecture Module: `extension/core_functions/aggregate/holistic/approximate_quantile.cpp`
```
#include "duckdb/common/operator/add.hpp"
#include "duckdb/common/types/decimal.hpp"
#include "duckdb/common/vector/flat_vector.hpp"
#include "duckdb/common/vector/vector_iterator.hpp"
#include "duckdb/common/vector/list_vector.hpp"
#include "duckdb/execution/expression_executor.hpp"
#include "core_functions/aggregate/holistic_functions.hpp"
#include "t_digest.hpp"
#include "duckdb/planner/expression.hpp"
#include "duckdb/common/operator/cast_operators.hpp"
#include "duckdb/common/serializer/serializer.hpp"
#include "duckdb/common/serializer/deserializer.hpp"

#include <stdlib.h>

namespace duckdb {

namespace {

struct ApproxQuantileState {
	duckdb_tdigest::TDigest *h;
	idx_t pos;
};

struct ApproxQuantileCoding {
	template <typename INPUT_TYPE, typename SAVE_TYPE>
	static SAVE_TYPE Encode(const INPUT_TYPE &input) {
		return Cast::template Operation<INPUT_TYPE, SAVE_TYPE>(input);
	}

	template <typename SAVE_TYPE, typename TARGET_TYPE>
	static bool Decode(const SAVE_TYPE &source, TARGET_TYPE &target) {
		// The result is approximate, so clamp instead of overflowing.
		if (TryCast::Operation(source, target, false)) {
			return true;
		} else if (source < 0) {
			target = NumericLimits<TARGET_TYPE>::Minimum();
		} else {
			target = NumericLimits<TARGET_TYPE>::Maximum();
		}
		return false;
	}

	template <typename SAVE_TYPE, typename TARGET_TYPE>
	static void Decode(const SAVE_TYPE &source, TARGET_TYPE &target, const LogicalType &type) {
		Decode(source, target);
		if (type.id() != LogicalTypeId::DECIMAL) {
			return;
		}
		// The unscaled decimal range can be narrower than its physical integer range.
		const auto limit = Hugeint::POWERS_OF_TEN[DecimalType::GetWidth(type)] - 1;
		const auto value = Cast::Operation<TARGET_TYPE, hugeint_t>(target);
		if (value > limit) {
			target = Cast::Operation<hugeint_t, TARGET_TYPE>(limit);
		} else if (value < -limit) {
			target = Cast::Operation<hugeint_t, TARGET_TYPE>(-limit);
		}
	}
};

template <>
double ApproxQuantileCoding::Encode(const dtime_t &input) {
	return Encode<int64_t, double>(input.value);
}

template <>
bool ApproxQuantileCoding::Decode(const double &source, dtime_t &target) {
	int64_t micros;
	auto decoded = Decode<double, int64_t>(source, micros);
	if (micros < 0 || micros > Interval::MICROS_PER_DAY) {
		micros = MinValue<int64_t>(MaxValue<int64_t>(micros, 0), Interval::MICROS_PER_DAY);
		decoded = false;
	}
	target = dtime_t(micros);
	return decoded;
}

template <>
double ApproxQuantileCoding::Encode(const dtime_tz_t &input) {
	return Encode<uint64_t, double>(input.sort_key());
}

template <>
bool ApproxQuantileCoding::Decode(const double &source, dtime_tz_t &target) {
	uint64_t sort_key;
	const auto decoded = Decode<double, uint64_t>(source, sort_key);
	if (decoded) {
		//	The offset bits of an interpolated sort key are meaningless: return the normalized time at +00.
		auto micros = dtime_tz_t::decode_micros(sort_key);
		micros -= int64_t(dtime_tz_t::MAX_OFFSET * dtime_tz_t::OFFSET_MICROS);
		micros = (micros % Interval::MICROS_PER_DAY + Interval::MICROS_PER_DAY) % Interval::MICROS_PER_DAY;
		target = dtime_tz_t(dtime_t(micros), 0);
	} else if (source < 0) {
		target = Value::MinimumValue(LogicalTypeId::TIME_TZ).GetValue<dtime_tz_t>();
	} else {
		target = Value::MaximumValue(LogicalTypeId::TIME_TZ).GetValue<dtime_tz_t>();
	}

	return decoded;
}

template <>
double ApproxQuantileCoding::Encode(const timestamp_t &input) {
	return Encode<int64_t, double>(input.value);
}

template <>
bool ApproxQuantileCoding::Decode(const double &source, timestamp_t &target) {
	int64_t value;
	const auto decoded = Decode<double, int64_t>(source, value);
	// the infinities are the largest and smallest timestamps - do not return anything beyond them
	if (value >= timestamp_t::infinity().value) {
		target = timestamp_t::infinity();
	} else if (value <= timestamp_t::ninfinity().value) {
		target = timestamp_t::ninfinity();
	} else {
		target = timestamp_t(value);
	}
	return decoded;
}

struct ApproximateQuantileBindData : public FunctionData {
	ApproximateQuantileBindData() {
	}
	explicit ApproximateQuantileBindData(float quantile_p) : quantiles(1, quantile_p) {
	}

	explicit ApproximateQuantileBindData(vector<float> quantiles_p) : quantiles(std::move(quantiles_p)) {
	}

	unique_ptr<FunctionData> Copy() const override {
		return make_uniq<ApproximateQuantileBindData>(quantiles);
	}

	bool Equals(const FunctionData &other_p) const override {
		auto &other = other_p.Cast<ApproximateQuantileBindData>();
		//		return quantiles == other.quantiles;
		if (quantiles != other.quantiles) {
			return false;
		}
		return true;
	}

	static void Serialize(Serializer &serializer, const optional_ptr<const FunctionData> bind_data_p,
	                      const BoundAggregateFunction &function) {
		auto &bind_data = bind_data_p->Cast<ApproximateQuantileBindData>();
		serializer.WriteProperty(100, "quantiles", bind_data.quantiles);
	}

	static unique_ptr<FunctionData> Deserialize(Deserializer &deserializer, BoundAggregateFunction &function) {
		auto result = make_uniq<ApproximateQuantileBindData>();
		deserializer.ReadProperty(100, "quantiles", result->quantiles);
		return std::move(result);
	}

	vector<float> quantiles;
};

struct ApproxQuantileOperation {
	using SAVE_TYPE = duckdb_tdigest::Value;

	template <class INPUT_TYPE, class STATE, class OP>
	static void ConstantOperation(STATE &state, const INPUT_TYPE &input, AggregateUnaryInput &unary_input,
	                              idx_t count) {
		for (idx_t i = 0; i < count; i++) {
			Operation<INPUT_TYPE, STATE, OP>(state, input, unary_input);
		}
	}

	template <class INPUT_TYPE, class STATE, class OP>
	static void Operation(STATE &state, const INPUT_TYPE &input, AggregateUnaryInput &unary_input) {
		auto val = ApproxQuantileCoding::template Encode<INPUT_TYPE, SAVE_TYPE>(input);
		if (!Value::DoubleIsFinite(val)) {
			return;
		}
		if (!state.h) {
			// the digest and its buffers live in the aggregate's arena, so an aborted query does not leak them
			auto &allocator = unary_input.input.allocator;
			state.h = allocator.Make<duckdb_tdigest::TDigest>(allocator, 100);
		}
		state.h->add(val);
		state.pos++;
	}

	template <class STATE, class OP>
	static void Combine(const STATE &source, STATE &target, AggregateInputData &aggr_input_data) {
		if (source.pos == 0) {
			return;
		}
		D_ASSERT(source.h);
		auto &allocator = aggr_input_data.allocator;
		if (!target.h) {
			target.h = allocator.Make<duckdb_tdigest::TDigest>(allocator, 100);
		} else if (&target.h->getAllocator() != &allocator) {
			// Copied states can share a sink arena across partitions being combined in parallel.
			target.h = allocator.Make<duckdb_tdigest::TDigest>(allocator, *target.h);
		}
		if (!TryAddOperator::Operation(target.pos, source.pos, target.pos)) {
			throw OutOfRangeException("Overflow in aggregate state combine");
		}
		target.h->merge(source.h);
	}

	static bool IgnoreNull() {
		return true;
	}
};

struct ApproxQuantileScalarOperation : public ApproxQuantileOperation {
	template <class TARGET_TYPE, class STATE>
	static void Finalize(STATE &state, TARGET_TYPE &target, AggregateFinalizeData &finalize_data) {
		if (state.pos == 0) {
			finalize_data.ReturnNull();
			return;
		}
		D_ASSERT(state.h);
		D_ASSERT(finalize_data.input.bind_data);
		state.h->compress();
		auto &bind_data = finalize_data.input.bind_data->template Cast<ApproximateQuantileBindData>();
		D_ASSERT(bind_data.quantiles.size() == 1);
		const auto source = state.h->quantile(bind_data.quantiles[0]);
		ApproxQuantileCoding::Decode(source, target, finalize_data.result.GetType());
	}
};

//===--------------------------------------------------------------------===//
// State Export
//===--------------------------------------------------------------------===//
//! Exported state: STRUCT(count, min, max, centroids) - the value count, exact min/max and the t-digest centroids.
LogicalType ApproxQuantileExportType() {
	child_list_t<LogicalType> centroid_children;
	centroid_children.emplace_back("mean", LogicalType::DOUBLE);
	centroid_children.emplace_back("weight", LogicalType::DOUBLE);

	child_list_t<LogicalType> children;
	children.emplace_back("count", LogicalType::UBIGINT);
	children.emplace_back("min", LogicalType::DOUBLE);
	children.emplace_back("max", LogicalType::DOUBLE);
	children.emplace_back("centroids", LogicalType::LIST(LogicalType::STRUCT(std::move(centroid_children))));
	return LogicalType::STRUCT(std::move(children));
}

//! Rebuilds the quantile parameter (e.g. 0.5 or [0.25, 0.75]) from the bind data so re-binding can supply it.
//! param_type is the declared type of the quantile argument.
Value ApproxQuantileParameterValue(const ApproximateQuantileBindData &bind_data, const LogicalType &param_type) {
	vector<Value> quantiles;
	for (auto &q : bind_data.quantiles) {
		quantiles.push_back(Value::FLOAT(q));
	}
	if (param_type.id() != LogicalTypeId::LIST && param_type.id() != LogicalTypeId::ARRAY) {
		D_ASSERT(quantiles.size() == 1);
		return quantiles[0];
	}
	return Value::LIST(LogicalType::FLOAT, std::move(quantiles));
}

AggregateStateLayout ApproxQuantileGetStateType(AggregateLayoutInput &input) {
	auto &function = input.function;
	AggregateStateLayout layout;
	layout.type = ApproxQuantileExportType();
	layout.total_state_size = AlignValue<idx_t>(sizeof(ApproxQuantileState));
	if (input.bind_data && function.GetArguments().size() == 2) {
		// the quantile parameter must be a constant at bind time (BindApproxQuantile folds it into the bind data) -
		// record its value so that re-binding the exported state can supply it and reconstruct the bind data
		auto &bind_data = input.bind_data->Cast<ApproximateQuantileBindData>();
		layout.constant_parameters.emplace(1, ApproxQuantileParameterValue(bind_data, function.GetArguments()[1]));
	}
	return layout;
}

//! The shape of the exported state: STRUCT(count, min, max, centroids LIST(STRUCT(mean, weight)))
using APPROX_QUANTILE_EXPORT_TYPE =
   
```

### Core Architecture Module: `extension/core_functions/aggregate/holistic/lttb.cpp`
```
#include "core_functions/aggregate/holistic_functions.hpp"
#include "duckdb/common/exception.hpp"
#include "duckdb/common/limits.hpp"
#include "duckdb/common/numeric_utils.hpp"
#include "duckdb/common/serializer/deserializer.hpp"
#include "duckdb/common/serializer/serializer.hpp"
#include "duckdb/common/types/hugeint.hpp"
#include "duckdb/common/vector/list_vector.hpp"
#include "duckdb/common/vector/struct_vector.hpp"
#include "duckdb/execution/expression_executor.hpp"
#include "duckdb/function/aggregate/list_aggregate.hpp"

#include <cmath>

namespace duckdb {

namespace {

//! LTTB (Largest Triangle Three Buckets) downsampling. Buffers all (x, y) points as a linked list of STRUCT(x, y),
//! reusing the "list" aggregate callbacks, and selects the representative points at finalize time. Like other
//! order-sensitive aggregates, the points are expected to arrive ordered by x (use "lttb(x, y, n ORDER BY x)").
struct LTTBState : ListAggState {};

//! Holds the constant target point count folded into the bind data.
struct LTTBBindData : FunctionData {
	idx_t n;

	explicit LTTBBindData(const idx_t n) : n(n) {
	}

	unique_ptr<FunctionData> Copy() const override {
		return make_uniq<LTTBBindData>(n);
	}
	bool Equals(const FunctionData &other_p) const override {
		return n == other_p.Cast<LTTBBindData>().n;
	}
};

//! The element type buffered in the state and returned in the list: STRUCT(x, y)
auto LTTBStructType(const LogicalType &x_type, const LogicalType &y_type) -> LogicalType {
	child_list_t<LogicalType> children;
	children.emplace_back("x", x_type);
	children.emplace_back("y", y_type);
	return LogicalType::STRUCT(std::move(children));
}

struct LTTBFunction {
	//! The type of the values buffered in the linked list, used by ListCombineFunction
	static LogicalType GetElementType(AggregateInputData &aggr_input_data) {
		return ListType::GetChildType(aggr_input_data.function.GetReturnType());
	}
};

//! Packs the two (x, y) input columns into a single STRUCT vector.
//! Points with a NULL x or y are marked NULL so the list append can filter them out.
//! Returns true if any NULLs were found, so that the faster non-filtering path can be used otherwise.
auto LTTBPackPoints(Vector inputs[], idx_t count, Vector &packed) -> bool {
	auto &entries = StructVector::GetEntries(packed);
	entries[0].Reference(inputs[0]);
	entries[1].Reference(inputs[1]);
	FlatVector::SetSize(packed, count);

	const auto x_validity = entries[0].Validity();
	const auto y_validity = entries[1].Validity();
	if (!x_validity.CanHaveNull() && !y_validity.CanHaveNull()) {
		return false;
	}

	auto &point_validity = FlatVector::ValidityMutable(packed);
	point_validity.EnsureWritable();

	bool any_null = false;
	for (idx_t i = 0; i < count; i++) {
		if (!x_validity.IsValid(i) || !y_validity.IsValid(i)) {
			point_validity.SetInvalid(i);
			any_null = true;
		}
	}
	return any_null;
}

//! The number of points is folded into the bind data by the bind, but stays part of the expression tree - only the
//! leading x and y arguments are consumed
void LTTBUpdate(Vector inputs[], AggregateInputData &aggr_input_data, idx_t input_count, Vector &states, idx_t count) {
	D_ASSERT(input_count >= 2);
	if (count == 0) {
		return;
	}
	Vector packed(ListType::GetChildType(aggr_input_data.function.GetReturnType()), count);
	if (LTTBPackPoints(inputs, count, packed)) {
		ListUpdateFunction<true>(&packed, aggr_input_data, 1, states, count);
	} else {
		ListUpdateFunction<false>(&packed, aggr_input_data, 1, states, count);
	}
}

//! The clustered variant of LTTBUpdate
void LTTBClusterUpdate(Vector inputs[], AggregateInputData &aggr_input_data, idx_t input_count,
                       const ClusteredAggr &clustered, idx_t count) {
	D_ASSERT(input_count >= 2);
	if (count == 0) {
		return;
	}
	Vector packed(ListType::GetChildType(aggr_input_data.function.GetReturnType()), count);
	if (LTTBPackPoints(inputs, count, packed)) {
		ListClusterUpdate<true>(&packed, aggr_input_data, 1, clustered, count);
	} else {
		ListClusterUpdate<false>(&packed, aggr_input_data, 1, clustered, count);
	}
}

//! Converts axis values to double. Timestamp axes are normalized against an origin taken from the data.
//! Absolute epoch values do not fit the 53-bit double mantissa (nanoseconds around 2020 need ~61 bits).
//! Translating an axis does not change any triangle area.
template <class T>
struct LTTBAxis {
	explicit LTTBAxis(const T *) {
	}
	double operator()(const T value) const {
		return static_cast<double>(value);
	}
};

template <>
struct LTTBAxis<int64_t> {
	explicit LTTBAxis(const int64_t *values) : origin(values[0]) {
	}
	double operator()(const int64_t value) const {
		// infinity timestamps are INT64_MIN/MAX, so the subtraction can overflow int64_t
		return Hugeint::Cast<double>(hugeint_t(value) - hugeint_t(origin));
	}

	int64_t origin;
};

//! Compacts the materialized points down to the non-NULL ones, returning the remaining count.
//! The update path already drops NULL points, but an imported state can still contain them, so we do this to be safe.
template <class XTYPE, class YTYPE>
auto LTTBDropNullPoints(Vector &points, XTYPE *vx, YTYPE *vy, const idx_t v) -> idx_t {
	auto &axes = StructVector::GetEntries(points);
	auto &point_validity = FlatVector::Validity(points);
	auto &x_validity = FlatVector::Validity(axes[0]);
	auto &y_validity = FlatVector::Validity(axes[1]);

	// the validity is reset (and so allocated) for every group, so the bits have to be checked rather than the mask
	if (point_validity.CheckAllValid(v) && x_validity.CheckAllValid(v) && y_validity.CheckAllValid(v)) {
		return v;
	}

	idx_t valid = 0;
	for (idx_t i = 0; i < v; i++) {
		if (!point_validity.RowIsValid(i) || !x_validity.RowIsValid(i) || !y_validity.RowIsValid(i)) {
			continue;
		}
		vx[valid] = vx[i];
		vy[valid] = vy[i];
		valid++;
	}

	// the compacted prefix is fully valid
	FlatVector::ValidityMutable(points).SetAllValid(valid);
	for (auto &axis : axes) {
		FlatVector::ValidityMutable(axis).SetAllValid(valid);
	}
	return valid;
}

//! XTYPE/YTYPE are the physical C++ types of the x and y columns: float/double for a FLOAT/DOUBLE axis, int64_t for
//! any of the TIMESTAMP axes. We perform all computations with doubles, but we need the templates to cast the input
//! correctly.
template <class XTYPE, class YTYPE>
auto LTTBFinalize(Vector &vec, AggregateFinalizeInputData &data, Vector &result, idx_t count, idx_t offset) -> void {
	D_ASSERT(result.GetType().id() == LogicalTypeId::LIST);

	const auto states = vec.Values<LTTBState *>();
	const auto &bdata = data.bind_data->Cast<LTTBBindData>();

	const auto n = bdata.n;
	const auto struct_type = ListType::GetChildType(result.GetType());

	ListSegmentFunctions functions;
	GetSegmentDataFunctions(functions, struct_type);

	const auto list_entries = FlatVector::GetDataMutable<list_entry_t>(result);

	// The reusable selection vector is only needed if any group downsamples (v > n). In that case n is smaller than
	// the largest buffered group, so the allocation is bounded by the points themselves even for an oversized n.
	idx_t max_v = 0;

	// Figure out the largest list size
	for (idx_t state_idx = 0; state_idx < count; state_idx++) {
		max_v = MaxValue(max_v, states[state_idx].GetValue()->linked_list.total_capacity);
	}

	SelectionVector sel;

	// If a list contains more points than the target, we will downsample
	if (max_v > n) {
		// The selected point indices must fit in the selection vector entries
		if (max_v > NumericLimits<sel_t>::Maximum()) {
			throw OutOfRangeException("lttb: cannot downsample a group of more than %llu points",
			                          static_cast<uint64_t>(NumericLimits<sel_t>::Maximum()));
		}

		// Initialize the selection vector
		sel.Initialize(reinterpret_cast<sel_t *>(data.allocator.AllocateAligned(n * sizeof(sel_t))), n);
	}

	// Reusable vector for materializing each groups points, sized up-front to the largest group.
	// A group can be the whole input, so the vector is allocated through the (tracked) base allocator.
	DataChunk points_chunk;
	points_chunk.Initialize(data.allocator.GetUnderlyingAllocator(), {struct_type}, MaxValue<idx_t>(max_v, 1));
	auto &points = points_chunk.data[0];

	// Now do the selection for each list
	for (idx_t state_idx = 0; state_idx < count; state_idx++) {
		const auto rid = offset + state_idx;
		const auto &state = *states[state_idx].GetValue();

		auto v = state.linked_list.total_capacity;

		if (v == 0) {
			// Empty list (or all points filtered out as NULL)
			FlatVector::SetNull(result, rid, true);
			continue;
		}

		// Materialize the buffered (x, y) points (kept in insertion order, i.e. ordered by x).
		// The scan only ever marks entries invalid, so the reused validity has to be cleared for each group.
		FlatVector::ValidityMutable(points).SetAllValid(v);
		for (auto &child : StructVector::GetEntries(points)) {
			FlatVector::ValidityMutable(child).SetAllValid(v);
		}
		functions.BuildListVector(state.linked_list, points, 0);

		auto &axes = StructVector::GetEntries(points);
		const auto vx = FlatVector::GetDataMutable<XTYPE>(axes[0]);
		const auto vy = FlatVector::GetDataMutable<YTYPE>(axes[1]);

		// Imported states may contain NULL points, drop them before reading any of the axis data
		v = LTTBDropNullPoints(points, vx, vy, v);
		if (v == 0) {
			FlatVector::SetNull(result, rid, true);
			continue;
		}

		const auto old_size = ListVector::GetListSize(result);

		if (v <= n) {
			// Too few points to downsample, keep all points
			ListVector::Append(result, points, v);
			list_entries[rid] = list_entry_t(old_size, v);
			continue;
		}

		if (n < 3) {
			// n == 2: Keep only the first and the last point
			sel[0] = 0;
			sel[1] = v - 1;
			ListVector::Append(result, points, sel, 2);
			list_entries[rid] = list_entry_t(old_size, 2);
			continue;
		}

		// Downsample the v points into n buckets: the first point, n - 2 "middle" buckets, and the last point
		// Functors to normalize 
```

### Core Architecture Module: `extension/core_functions/aggregate/holistic/mad.cpp`
```
#include "core_functions/aggregate/holistic_functions.hpp"
#include "core_functions/aggregate/quantile_state.hpp"
#include "duckdb/common/helper.hpp"
#include "duckdb/common/operator/abs.hpp"
#include "duckdb/common/operator/cast_operators.hpp"
#include "duckdb/common/operator/subtract.hpp"
#include "duckdb/common/smaller_binary.hpp"
#include "duckdb/common/typedefs.hpp"
#include "duckdb/planner/expression.hpp"

namespace duckdb {

namespace {

//===--------------------------------------------------------------------===//
// Median Absolute Deviation
//===--------------------------------------------------------------------===//
template <typename T, typename R, typename MEDIAN_TYPE>
struct MadAccessor {
	using INPUT_TYPE = T;
	using RESULT_TYPE = R;
	const MEDIAN_TYPE &median;
	explicit MadAccessor(const MEDIAN_TYPE &median_p) : median(median_p) {
	}

	inline RESULT_TYPE operator()(const INPUT_TYPE &input) const {
		if constexpr (std::is_same<RESULT_TYPE, hugeint_t>::value) {
			// values of opposite sign (e.g. DECIMAL(38)) can be further apart than the range of a hugeint - such
			// deviations are larger than any other, so saturate them
			RESULT_TYPE delta;
			if (!TrySubtractOperator::Operation<RESULT_TYPE, RESULT_TYPE, RESULT_TYPE>(
			        input, UnsafeNumericCast<RESULT_TYPE>(median), delta) ||
			    delta == NumericLimits<RESULT_TYPE>::Minimum()) {
				return NumericLimits<RESULT_TYPE>::Maximum();
			}
			return TryAbsOperator::Operation<RESULT_TYPE, RESULT_TYPE>(delta);
		} else {
			const RESULT_TYPE delta = input - UnsafeNumericCast<RESULT_TYPE>(median);
			return TryAbsOperator::Operation<RESULT_TYPE, RESULT_TYPE>(delta);
		}
	}
};

// hugeint_t - double => undefined
template <>
struct MadAccessor<hugeint_t, double, double> {
	using INPUT_TYPE = hugeint_t;
	using RESULT_TYPE = double;
	using MEDIAN_TYPE = double;
	const MEDIAN_TYPE &median;
	explicit MadAccessor(const MEDIAN_TYPE &median_p) : median(median_p) {
	}
	inline RESULT_TYPE operator()(const INPUT_TYPE &input) const {
		const auto delta = Hugeint::Cast<double>(input) - median;
		return TryAbsOperator::Operation<double, double>(delta);
	}
};

// date_t - timestamp_t => interval_t
template <>
struct MadAccessor<date_t, interval_t, timestamp_t> {
	using INPUT_TYPE = date_t;
	using RESULT_TYPE = interval_t;
	using MEDIAN_TYPE = timestamp_t;
	const MEDIAN_TYPE &median;
	explicit MadAccessor(const MEDIAN_TYPE &median_p) : median(median_p) {
	}
	inline RESULT_TYPE operator()(const INPUT_TYPE &input) const {
		const auto dt = Cast::Operation<date_t, timestamp_t>(input);
		const auto delta = SubtractOperator::Operation<timestamp_t, MEDIAN_TYPE, int64_t>(dt, median);
		return Interval::FromMicro(TryAbsOperator::Operation<int64_t, int64_t>(delta));
	}
};

// timestamp_t - timestamp_t => int64_t
template <>
struct MadAccessor<timestamp_t, interval_t, timestamp_t> {
	using INPUT_TYPE = timestamp_t;
	using RESULT_TYPE = interval_t;
	using MEDIAN_TYPE = timestamp_t;
	const MEDIAN_TYPE &median;
	explicit MadAccessor(const MEDIAN_TYPE &median_p) : median(median_p) {
	}
	inline RESULT_TYPE operator()(const INPUT_TYPE &input) const {
		const auto delta = SubtractOperator::Operation<timestamp_t, MEDIAN_TYPE, int64_t>(input, median);
		return Interval::FromMicro(TryAbsOperator::Operation<int64_t, int64_t>(delta));
	}
};

// dtime_t - dtime_t => int64_t
template <>
struct MadAccessor<dtime_t, interval_t, dtime_t> {
	using INPUT_TYPE = dtime_t;
	using RESULT_TYPE = interval_t;
	using MEDIAN_TYPE = dtime_t;
	const MEDIAN_TYPE &median;
	explicit MadAccessor(const MEDIAN_TYPE &median_p) : median(median_p) {
	}
	inline RESULT_TYPE operator()(const INPUT_TYPE &input) const {
		const auto delta = input - median;
		return Interval::FromMicro(TryAbsOperator::Operation<int64_t, int64_t>(delta));
	}
};

// Find the element at zero-based rank k in the union of two sorted ranges.
// Instead of combining and sorting the ranges, partition each range so that their two lower partitions together
// contain the first k + 1 elements of the union. The largest element in that combined partition is the element at
// rank k.
template <typename RESULT_TYPE, typename LEFT_OP, typename RIGHT_OP>
static RESULT_TYPE SelectUnionNth(idx_t left_count, idx_t right_count, idx_t k, LEFT_OP &&left, RIGHT_OP &&right) {
	D_ASSERT(k < left_count + right_count);

	// Lower bound: assume the right range contributes as many elements as it can, leftovers are supplied by the left
	// range.
	idx_t lo = k + 1 > right_count ? k + 1 - right_count : 0;
	// Upper bound: the left range cannot contribute more elements than it contains.
	idx_t hi = MinValue(k + 1, left_count);

	// Binary-search the number of elements contributed by the left range.
	while (lo < hi) {
		const idx_t i = lo + (hi - lo) / 2;
		const idx_t j = k + 1 - i;

		D_ASSERT(i < left_count);
		D_ASSERT(j > 0);

		if (LessThan::Operation(left(i), right(j - 1))) {
			// The chosen partition size for the left range is too small. The next unselected value from the left range
			// precedes the last selected value from the right range, so that left value belongs in the combined lower
			// partition.
			lo = i + 1;
		} else {
			hi = i;
		}
	}

	const idx_t i = lo;
	const idx_t j = k + 1 - i;
	if (i == 0) {
		return right(j - 1);
	}
	if (j == 0) {
		return left(i - 1);
	}

	const auto l = left(i - 1);
	const auto r = right(j - 1);
	return LessThan::Operation(r, l) ? l : r;
}

template <typename MEDIAN_TYPE>
struct MedianAbsoluteDeviationOperation : QuantileOperation {
	template <class T, class STATE>
	static void Finalize(STATE &state, T &target, AggregateFinalizeData &finalize_data) {
		if (state.linked_list.total_capacity == 0) {
			finalize_data.ReturnNull();
			return;
		}
		using INPUT_TYPE = typename STATE::InputType;
		D_ASSERT(finalize_data.input.bind_data);
		auto &bind_data = finalize_data.input.bind_data->Cast<QuantileBindData>();
		D_ASSERT(bind_data.quantiles.size() == 1);
		const auto &q = bind_data.quantiles[0];
		auto &flattened = FlattenedQuantileValues<INPUT_TYPE>::Flatten(finalize_data, state.linked_list);
		QuantileInterpolator<false> interp(q, state.linked_list.total_capacity, false);
		const auto med = interp.template Operation<INPUT_TYPE, MEDIAN_TYPE>(flattened.Data(), finalize_data.result);

		MadAccessor<INPUT_TYPE, T, MEDIAN_TYPE> accessor(med);
		target = interp.template Operation<INPUT_TYPE, T>(flattened.Data(), finalize_data.result, accessor);
	}

	template <class STATE, class INPUT_TYPE, class RESULT_TYPE>
	static void Window(AggregateInputData &aggr_input_data, const WindowPartitionInput &partition,
	                   const_data_ptr_t g_state, data_ptr_t l_state, const SubFrames *subframes_per_row, idx_t count,
	                   Vector &result, idx_t row_idx) {
		using MAD = MadAccessor<INPUT_TYPE, RESULT_TYPE, MEDIAN_TYPE>;

		auto &state = STATE::Get(l_state);
		auto gstate = STATE::Get(g_state);

		auto &data = state.GetOrCreateWindowCursor(partition);
		const auto &fmask = partition.filter_mask;

		auto rdata = FlatVector::GetDataMutable<RESULT_TYPE>(result);
		auto &rmask = FlatVector::ValidityMutable(result);

		QuantileIncluded<INPUT_TYPE> included(fmask, data);

		D_ASSERT(aggr_input_data.bind_data);
		auto &bind_data = aggr_input_data.bind_data->Cast<QuantileBindData>();

		D_ASSERT(bind_data.quantiles.size() == 1);
		const auto &quantile = bind_data.quantiles[0];

		auto &window_state = state.GetOrCreateWindowState();
		auto &prevs = window_state.prevs;
		vector<RESULT_TYPE> deviations;
		MEDIAN_TYPE med;

		for (idx_t ridx = 0; ridx < count; ++ridx) {
			const auto &frames = subframes_per_row[ridx];
			const auto n = FrameSize(included, frames);
			if (!n) {
				rmask.Set(ridx, false);
				continue;
			}

			if (gstate && gstate->HasTree()) {
				med = gstate->GetWindowState().template WindowScalar<MEDIAN_TYPE, false>(partition.context.client, data,
				                                                                         frames, n, result, quantile);
			} else {
				window_state.UpdateSkip(data, frames, included);
				med = window_state.template WindowScalar<MEDIAN_TYPE, false>(partition.context.client, data, frames, n,
				                                                             result, quantile);
			}

			QuantileInterpolator<false> interp(quantile, n, false);
			MAD mad(med);

			if (gstate && gstate->HasTree()) {
				deviations.clear();
				deviations.reserve(n);

				if (included.AllValid()) {
					for (const auto &frame : frames) {
						for (auto i = frame.start; i < frame.end; ++i) {
							deviations.push_back(mad(data[i]));
						}
					}
				} else {
					for (const auto &frame : frames) {
						for (auto i = frame.start; i < frame.end; ++i) {
							if (included(i)) {
								deviations.push_back(mad(data[i]));
							}
						}
					}
				}

				D_ASSERT(deviations.size() == n);
				rdata[ridx] = interp.template Operation<RESULT_TYPE, RESULT_TYPE>(deviations.data(), result);
			} else {
				// The median lies between the two halves of the values stored in the sorted skip list. Absolute
				// deviations decrease as values in the lower half approach the median and increase as values in the
				// upper half move away from the median. Reading the lower half in reverse therefore produces two
				// non-decreasing deviation ranges without materializing or sorting those ranges.
				const auto left_count = (n + 1) / 2;
				const auto right_count = n - left_count;
				auto left = [&](idx_t i) {
					return mad(window_state.SkipNth(left_count - i - 1));
				};
				auto right = [&](idx_t i) {
					return mad(window_state.SkipNth(left_count + i));
				};

				array<RESULT_TYPE, 2> dest;
				dest[0] = SelectUnionNth<RESULT_TYPE>(left_count, right_count, interp.FRN, left, right);
				if (interp.CRN != interp.FRN) {
					dest[1] = SelectUnionNth<RESULT_TYPE>(left_count, right_count, interp.CRN, left, right);
				}

				rdata[ridx] = interp.template Extract<RESULT_TYPE, RESULT_TYPE>(dest.data
```

### Core Architecture Module: `extension/core_functions/aggregate/holistic/mode.cpp`
```
#include "core_functions/aggregate/distributive_functions.hpp"
#include "core_functions/aggregate/holistic_functions.hpp"
#include "duckdb/catalog/catalog.hpp"
#include "duckdb/catalog/catalog_entry/aggregate_function_catalog_entry.hpp"
#include "duckdb/common/arena_containers/arena_sql_value_map.hpp"
#include "duckdb/common/exception.hpp"
#include "duckdb/common/operator/comparison_operators.hpp"
#include "duckdb/common/owning_string_map.hpp"
#include "duckdb/common/smaller_binary.hpp"
#include "duckdb/common/types/column/column_data_collection.hpp"
#include "duckdb/common/types/sql_value_map.hpp"
#include "duckdb/common/vector/vector_iterator.hpp"
#include "duckdb/common/uhugeint.hpp"
#include "duckdb/function/aggregate/sort_key_helpers.hpp"
#include "duckdb/function/create_sort_key.hpp"
#include "duckdb/function/function_binder.hpp"
#include "duckdb/optimizer/aggregate_rewrite.hpp"
#include "duckdb/planner/expression/bound_aggregate_expression.hpp"
#include "duckdb/planner/expression/bound_columnref_expression.hpp"
#include "duckdb/planner/expression/bound_constant_expression.hpp"
#include "duckdb/planner/expression/bound_operator_expression.hpp"

// MODE( <expr1> )
// Returns the most frequent value for the values within expr1.
// NULL values are ignored. If all the values are NULL, or there are 0 rows, then the function returns NULL.

namespace std {} // namespace std

namespace duckdb {

namespace {

static unique_ptr<BoundAggregateExpression> BindAggregate(ClientContext &context, const char *name,
                                                          vector<unique_ptr<Expression>> children,
                                                          unique_ptr<Expression> filter = nullptr) {
	auto &catalog = Catalog::GetSystemCatalog(context);
	auto &entry = catalog.GetEntry<AggregateFunctionCatalogEntry>(
	    context, QualifiedName(catalog.GetName(), Identifier::DefaultSchema(), name));
	vector<LogicalType> child_types;
	for (auto &child : children) {
		child_types.push_back(child->GetReturnType());
	}
	const auto &function = entry.functions.GetFunctionByArguments(context, child_types);
	FunctionBinder function_binder(context);
	return function_binder.BindAggregateFunction(function, std::move(children), std::move(filter));
}

static unique_ptr<Expression> BindScalar(ClientContext &context, const char *name,
                                         vector<unique_ptr<Expression>> children) {
	FunctionBinder function_binder(context);
	return function_binder.BindScalarFunction(Identifier::DefaultSchema(), name, std::move(children));
}

static unique_ptr<Expression> BindScalar(ClientContext &context, const char *name, unique_ptr<Expression> child) {
	vector<unique_ptr<Expression>> children;
	children.push_back(std::move(child));
	return BindScalar(context, name, std::move(children));
}

static unique_ptr<Expression> BindScalar(ClientContext &context, const char *name, unique_ptr<Expression> left,
                                         unique_ptr<Expression> right) {
	vector<unique_ptr<Expression>> children;
	children.push_back(std::move(left));
	children.push_back(std::move(right));
	return BindScalar(context, name, std::move(children));
}

static FrequencyAggregateFinalizeResult FinalizeModeRewrite(FrequencyAggregateFinalizeInput &input) {
	vector<unique_ptr<Expression>> children;
	children.push_back(std::move(input.value));
	const char *aggregate_name;
	if (input.order_key) {
		vector<unique_ptr<Expression>> sort_children;
		sort_children.push_back(std::move(input.frequency));
		sort_children.push_back(make_uniq<BoundConstantExpression>(Value("DESC NULLS LAST")));
		sort_children.push_back(std::move(input.order_key));
		sort_children.push_back(make_uniq<BoundConstantExpression>(Value("ASC NULLS LAST")));
		auto sort_key = BindScalar(input.rewrite_input.context, "create_sort_key", std::move(sort_children));
		children.push_back(std::move(sort_key));
		aggregate_name = "arg_min";
	} else {
		children.push_back(std::move(input.frequency));
		aggregate_name = "arg_max";
	}

	FrequencyAggregateFinalizeResult result;
	auto aggregate =
	    BindAggregate(input.rewrite_input.context, aggregate_name, std::move(children), std::move(input.filter));
	D_ASSERT(aggregate->GetReturnType() == input.rewrite_input.aggregate.GetReturnType());
	result.aggregates.push_back(std::move(aggregate));
	result.result = make_uniq<BoundColumnRefExpression>(input.rewrite_input.aggregate.GetReturnType(),
	                                                    ColumnBinding(input.aggregate_index, ProjectionIndex(0)));
	return result;
}

static unique_ptr<AggregateRewritePlan> RewriteMode(AggregateRewriteInput &input) {
	return FrequencyAggregateRewrite::Create(input, true, true, FinalizeModeRewrite);
}

struct ModeAttr {
	ModeAttr() : count(0), first_row(std::numeric_limits<idx_t>::max()) {
	}
	size_t count;
	idx_t first_row;
};

template <class T>
struct ModeStandard {
	using MAP_TYPE = arena_sql_value_map_t<T, ModeAttr>;

	static MAP_TYPE *CreateEmpty(ArenaAllocator &allocator) {
		return allocator.Make<MAP_TYPE>(typename MAP_TYPE::allocator_type(allocator));
	}

	static ModeAttr &GetOrCreate(MAP_TYPE &map, const T &key, ArenaAllocator &) {
		return map[key];
	}

	template <class INPUT_TYPE, class RESULT_TYPE>
	static RESULT_TYPE Assign(Vector &result, INPUT_TYPE input) {
		return RESULT_TYPE(input);
	}

	static bool IsEqual(const T &left, const T &right) {
		return Equals::Operation(left, right);
	}

	static T *Update(T *mode, idx_t &, const T &key, AggregateInputData &aggr_input_data) {
		if (!mode) {
			mode = aggr_input_data.allocator.Make<T>(key);
		}
		*mode = key;

		return mode;
	}
};

struct ModeString {
	using MAP_TYPE = ArenaOwningStringMap<ModeAttr>;

	static MAP_TYPE *CreateEmpty(ArenaAllocator &allocator) {
		return allocator.Make<MAP_TYPE>(allocator);
	}

	static ModeAttr &GetOrCreate(MAP_TYPE &map, const string_t &key, ArenaAllocator &allocator) {
		return map.GetOrCreate(key, allocator);
	}

	template <class INPUT_TYPE, class RESULT_TYPE>
	static RESULT_TYPE Assign(Vector &result, INPUT_TYPE input) {
		return StringVector::AddStringOrBlob(result, input);
	}

	static bool IsEqual(const string_t &left, const string_t &right) {
		return Equals::Operation(left, right);
	}

	static string_t *Update(string_t *mode, idx_t &alloc_size, const string_t &key,
	                        AggregateInputData &aggr_input_data) {
		if (key.IsInlined()) {
			if (!mode) {
				mode = aggr_input_data.allocator.Make<string_t>();
			}
			*mode = key;
			alloc_size = 0;
			return mode;
		}

		// non-inlined string, need to allocate space for it somehow
		const auto len = key.GetSize();
		char *ptr;
		if (mode && alloc_size >= len) {
			// this fits into the current arena allocation - reuse it
			ptr = mode->GetDataWriteable();
		} else {
			// round up so repeatedly growing keys don't churn through a new arena allocation every time
			alloc_size = NextPowerOfTwo(len);
			ptr = char_ptr_cast(aggr_input_data.allocator.Allocate(alloc_size));
			if (!mode) {
				mode = aggr_input_data.allocator.Make<string_t>();
			}
		}
		memcpy(ptr, key.GetData(), len);
		*mode = string_t(ptr, len);
		return mode;
	}
};

template <class KEY_TYPE, class TYPE_OP>
struct ModeState {
	using Counts = typename TYPE_OP::MAP_TYPE;

	ModeState() {
	}

	SubFrames prevs;
	Counts *frequency_map = nullptr;
	KEY_TYPE *mode = nullptr;
	//! Must be wide enough for NextPowerOfTwo(MAX_STRING_SIZE), which does not fit in a uint32_t
	idx_t mode_alloc_size = 0;
	size_t nonzero = 0;
	bool valid = false;
	size_t count = 0;

	//! The collection being read
	const ColumnDataCollection *inputs;
	//! The state used for reading the collection on this thread
	unique_ptr<ColumnDataScanState> scan;
	//! The arena of the frequency map in the window path, reset when the frames are recomputed
	unique_ptr<ArenaAllocator> window_arena;
	//! The data chunk paged into into
	DataChunk page;
	//! Cell access into the page, rebuilt per page load - scans can return constant and dictionary vectors
	unique_ptr<VectorIterator<KEY_TYPE>> values;

	void InitializePage(const WindowPartitionInput &partition) {
		if (!scan) {
			scan = make_uniq<ColumnDataScanState>();
		}
		if (page.ColumnCount() == 0) {
			D_ASSERT(partition.inputs);
			inputs = partition.inputs;
			D_ASSERT(partition.column_ids.size() == 1);
			inputs->InitializeScan(*scan, partition.column_ids);
			inputs->InitializeScanChunk(*scan, page);
		}
	}

	inline sel_t RowOffset(idx_t row_idx) const {
		D_ASSERT(RowIsVisible(row_idx));
		return UnsafeNumericCast<sel_t>(row_idx - scan->current_row_index);
	}

	inline bool RowIsVisible(idx_t row_idx) const {
		return (row_idx < scan->next_row_index && scan->current_row_index <= row_idx);
	}

	inline idx_t Seek(idx_t row_idx) {
		if (!RowIsVisible(row_idx)) {
			D_ASSERT(inputs);
			inputs->Seek(row_idx, *scan, page);
			values = make_uniq<VectorIterator<KEY_TYPE>>(page.data[0]);
		}
		return RowOffset(row_idx);
	}

	inline const KEY_TYPE &GetCell(idx_t row_idx) {
		const auto offset = Seek(row_idx);
		return (*values)[offset].GetValueUnsafe();
	}

	inline bool RowIsValid(idx_t row_idx) {
		const auto offset = Seek(row_idx);
		return (*values)[offset].IsValid();
	}

	void Reset() {
		if (frequency_map) {
			// rebuild the map instead of clearing it, the arena would retain the erased nodes
			D_ASSERT(window_arena);
			const auto previous_size = frequency_map->size();
			window_arena->Reset();
			frequency_map = TYPE_OP::CreateEmpty(*window_arena);
			frequency_map->reserve(previous_size);
		}
		nonzero = 0;
		count = 0;
		valid = false;
	}

	void ModeAdd(idx_t row, AggregateInputData &aggr_input_data) {
		const auto &key = GetCell(row);
		auto &attr = TYPE_OP::GetOrCreate(*frequency_map, key, *window_arena);
		auto new_count = (attr.count += 1);
		nonzero += size_t(new_count == 1);
		if (new_count > count) {
			valid = true;
			count = new_count;
			Update(key, aggr_input_data);
		} else if (new_coun
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #29599** (2026-11-30): **Backport 29506 and 29588 to v2.0**
  *Symptoms*: For more info see #29506 and #29588

- **Issue #29598** (2026-11-30): **Buffer managed indexes 7b - Read through pins in ARTMerger and remove old Prefix class **
  *Symptoms*: https://github.com/duckdblabs/duckdb-internal/issues/10564  Follow-up to https://github.com/duckdb/duckdb/pull/29586: the ARTMerger now also reads through pins. GetBytes and ExtractChildren copy into the arena under a ConstNodeHandle. Previously, BaseLeaf::GetBytes returned a view into an unpinned leaf while MergeLeaves inserted into the other leaf. MergePrefixes reads both prefixes through ConstPrefixHandles and releases them before Split, Reduce or FreeNode.  Prefix::Reduce is ported to PrefixHandle::Reduce. The old version wrote the shifted bytes and the count through a read-only Get, so the buffer was never marked modified. The new one pins with a NodeHandle, which fixes that.  The legacy Prefix class has no callers left and is removed; its layout constants moved to PrefixHandle. The on-disk format is unchanged.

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

### Incident Patch 1: `529209fb` (2026-11-30)
**Commit Message**: Fix LEAD/LAG with secondary ORDER BY: return the default on IGNORE NULLS overflow (#29546)

Fixes #29538

`LEAD`/`LAG` with a secondary `ORDER BY` inside the aggregate and
`IGNORE NULLS` returned NULL instead of the explicit default when the
computed index ran past the non-NULL values of the frame:

```sql
SELECT o, LEAD(v, 1, 999 ORDER BY v IGNORE NULLS)
       OVER (ORDER BY o ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING)
FROM (VALUES (1, 10), (2, NULL), (3, NULL), (4, NULL)) t(o, v) ORDER BY o;
-- main:  NULL, NULL, NULL, 999
-- fixed: 999,  999,  999,  999
```

`COALESCE(LEAD(v, 1 ORDER BY v IGNORE NULLS), 999)` already returns
`999` for the same input, so the explicit-default form should agree.

### Root cause

In `WindowLeadLagExecutor::GetData` the lookup is frame-bounded: an
index outside the frame returns the default (`has_default`). But when
the index falls inside the frame and `WindowIndexTree::SelectNth`
overflows — which happens with `IGNORE NULLS`, because the value tree
indexes only the non-NULL rows — the overflow branch emitted NULL
unconditionally.

### Fix

Return the explicit default in the overflow branch when one was
supplied, and NULL otherwise.



**File**: `src/function/window/window_value_function.cpp` (modified, +5/-1)
```diff
@@ -710,7 +710,11 @@ void WindowLeadLagExecutor::GetData(ExecutionContext &context, DataChunk &eval_c
 				// (4) evaluate the expression provided to LEAD/LAG on this row.
 				if (nth_index.second) {
 					//	Overflow
-					FlatVector::SetNull(result, i, true);
+					if (has_default) {
+						leadlag_default.CopyCell(result, i);
+					} else {
+						FlatVector::SetNull(result, i, true);
+					}
 				} else {
 					cursor.CopyCell(0, nth_index.first, result, i);
 				}
```

**File**: `test/sql/window/test_leadlag_orderby_default.test` (added, +110/-0)
```diff
@@ -0,0 +1,110 @@
+# name: test/sql/window/test_leadlag_orderby_default.test
+# description: Test LEAD/LAG with secondary ORDER BY and IGNORE NULLS returns the default value (issue #29538)
+# group: [window]
+
+statement ok
+CREATE TABLE t (o INTEGER, v INTEGER);
+
+statement ok
+INSERT INTO t VALUES (1, 10), (2, NULL), (3, NULL), (4, NULL);
+
+# the value tree holds a single value, so every forward offset past it overflows
+query III
+SELECT o,
+	LEAD(v, 1, 999 ORDER BY v IGNORE NULLS)
+		OVER (ORDER BY o ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING),
+	COALESCE(LEAD(v, 1 ORDER BY v IGNORE NULLS)
+		OVER (ORDER BY o ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING), 999)
+FROM t
+ORDER BY o
+----
+1	999	999
+2	999	999
+3	999	999
+4	999	999
+
+# without a default the overflow is NULL
+query II
+SELECT o,
+	LEAD(v, 1 ORDER BY v IGNORE NULLS)
+		OVER (ORDER BY o ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING)
+FROM t
+ORDER BY o
+----
+1	NULL
+2	NULL
+3	NULL
+4	NULL
+
+statement ok
+CREATE TABLE u (o INTEGER, v INTEGER);
+
+statement ok
+INSERT INTO u VALUES (1, 10), (2, 20), (3, 30), (4, NULL);
+
+# offsets that land on a value are unaffected
+query IIII
+SELECT o,
+	LEAD(v, 2, 999 ORDER BY v IGNORE NULLS)
+		OVER (ORDER BY o ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING),
+	LEAD(v, -1, 999 ORDER BY v IGNORE NULLS)
+		OVER (ORDER BY o ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING),
+	LAG(v, -1, 999 ORDER BY v IGNORE NULLS)
+		OVER (ORDER BY o ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING)
+FROM u
+ORDER BY o
+----
+1	30	999	20
+2	999	10	30
+3	999	20	999
+4	999	30	999
+
+# descending secondary ordering
+query II
+SELECT o,
+	LEAD(v, 1, 999 ORDER BY v DESC IGNORE NULLS)
+		OVER (ORDER BY o ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING)
+FROM u
+ORDER BY o
+----
+1	999
+2	10
+3	20
+4	999
+
+# the default is per partition: the all-NULL partition has no values at all
+statement ok
+CREATE TABLE p (o INTEGER, g INTEGER, v INTEGER);
+
+statement ok
+INSERT INTO p VALUES (1, 1, 10), (2, 1, 30), (3, 1, NULL), (4, 2, NULL), (5, 2, NULL);
+
+query II
+SELECT o,
+	LEAD(v, 1, 999 ORDER BY v IGNORE NULLS)
+		OVER (PARTITION BY g ORDER BY o ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING)
+FROM p
+ORDER BY o
+----
+1	30
+2	999
+3	999
+4	999
+5	999
+
+statement ok
+CREATE TABLE s (o INTEGER, v VARCHAR);
+
+statement ok
+INSERT INTO s VALUES (1, 'a'), (2, NULL), (3, NULL);
+
+query II
+SELECT o,
+	LEAD(v, 1, 'none' ORDER BY v IGNORE NULLS)
+		OVER (ORDER BY o ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING)
+FROM s
+ORDER BY o
+----
+1	none
+2	none
+3	none
```

---

### Incident Patch 2: `e11c9d2f` (2026-11-30)
**Commit Message**: Buffer managed indexes 7b - Read through pins in ARTMerger and remove old Prefix class  (#29598)

https://github.com/duckdblabs/duckdb-internal/issues/10564

Follow-up to https://github.com/duckdb/duckdb/pull/29586: the ARTMerger
now also reads through pins. GetBytes and ExtractChildren copy into the
arena under a ConstNodeHandle. Previously, BaseLeaf::GetBytes returned a
view into an unpinned leaf while MergeLeaves inserted into the other
leaf. MergePrefixes reads both prefixes through ConstPrefixHandles and
releases them before Split, Reduce or FreeNode.

Prefix::Reduce is ported to PrefixHandle::Reduce. The old version wrote
the shifted bytes and the count through a read-only Get, so the buffer
was never marked modified. The new one pins with a NodeHandle, which
fixes that.

The legacy Prefix class has no callers left and is removed; its layout
constants moved to PrefixHandle. The on-disk format is unchanged.

**File**: `src/execution/index/art/CMakeLists.txt` (modified, +0/-1)
```diff
@@ -15,7 +15,6 @@ add_library_unity(
   node256.cpp
   node256_leaf.cpp
   node48.cpp
-  prefix.cpp
   prefix_handle.cpp
   const_prefix_handle.cpp)
 
```

**File**: `src/execution/index/art/art.cpp` (modified, +10/-9)
```diff
@@ -17,7 +17,7 @@
 #include "duckdb/execution/index/art/node256.hpp"
 #include "duckdb/execution/index/art/node256_leaf.hpp"
 #include "duckdb/execution/index/art/node48.hpp"
-#include "duckdb/execution/index/art/prefix.hpp"
+#include "duckdb/execution/index/art/prefix_handle.hpp"
 #include "duckdb/optimizer/matcher/expression_matcher.hpp"
 #include "duckdb/planner/expression/bound_between_expression.hpp"
 #include "duckdb/planner/expression/bound_comparison_expression.hpp"
@@ -124,7 +124,7 @@ ART::ART(const Identifier &name, const IndexConstraintType index_constraint_type
 	SetPrefixCount(info);
 	if (!allocators) {
 		owns_data = true;
-		auto prefix_size = NumericCast<idx_t>(prefix_count) + NumericCast<idx_t>(Prefix::METADATA_SIZE);
+		auto prefix_size = NumericCast<idx_t>(prefix_count) + NumericCast<idx_t>(PrefixHandle::METADATA_SIZE);
 		auto &block_manager = table_io_manager.GetIndexBlockManager();
 		const auto leaf256_size = GetNode256LeafSegmentSize(info, db.GetStorageManager().GetStorageVersion());
 
@@ -1131,8 +1131,9 @@ void ART::TransformToDeprecated() {
 	auto idx = NodePtr::GetAllocatorIdx(NType::PREFIX);
 	auto &block_manager = (*allocators)[idx]->block_manager;
 	unsafe_unique_ptr<FixedSizeAllocator> deprecated_allocator = nullptr;
-	if (prefix_count != Prefix::DEPRECATED_COUNT) {
-		auto prefix_size = NumericCast<idx_t>(Prefix::DEPRECATED_COUNT) + NumericCast<idx_t>(Prefix::METADATA_SIZE);
+	if (prefix_count != PrefixHandle::DEPRECATED_COUNT) {
+		auto prefix_size =
+		    NumericCast<idx_t>(PrefixHandle::DEPRECATED_COUNT) + NumericCast<idx_t>(PrefixHandle::METADATA_SIZE);
 		deprecated_allocator = make_unsafe_uniq<FixedSizeAllocator>(prefix_size, block_manager);
 	}
 
@@ -1147,7 +1148,7 @@ void ART::TransformToDeprecated() {
 	// Replace the prefix allocator with the deprecated allocator.
 	if (state->HasAllocator()) {
 		deprecated_allocator = state->TakeAllocator();
-		prefix_count = Prefix::DEPRECATED_COUNT;
+		prefix_count = PrefixHandle::DEPRECATED_COUNT;
 
 		D_ASSERT((*allocators)[idx]->Empty());
 		(*allocators)[idx]->Reset();
@@ -1185,7 +1186,7 @@ IndexStorageInfo ART::PrepareSerialize(const ARTSerializationFormat target_forma
 		D_ASSERT((*allocators)[NodePtr::GetAllocatorIdx(NType::NODE_15_LEAF)]->Empty());
 		D_ASSERT((*allocators)[NodePtr::GetAllocatorIdx(NType::NODE_256_LEAF)]->Empty());
 		D_ASSERT((*allocators)[NodePtr::GetAllocatorIdx(NType::PREFIX)]->GetSegmentSize() ==
-		         Prefix::DEPRECATED_COUNT + Prefix::METADATA_SIZE);
+		         PrefixHandle::DEPRECATED_COUNT + PrefixHandle::METADATA_SIZE);
 	}
 #endif
 
@@ -1263,12 +1264,12 @@ void ART::Deserialize(const BlockPointer &pointer) {
 
 void ART::SetPrefixCount(const IndexStorageInfo &info) {
 	if (info.IsValid() && info.root_block_ptr.IsValid()) {
-		prefix_count = Prefix::DEPRECATED_COUNT;
+		prefix_count = PrefixHandle::DEPRECATED_COUNT;
 		return;
 	}
 
 	if (info.IsValid()) {
-		auto serialized_count = info.allocator_infos[0].segment_size - Prefix::METADATA_SIZE;
+		auto serialized_count = info.allocator_infos[0].segment_size - PrefixHandle::METADATA_SIZE;
 		prefix_count = NumericCast<uint8_t>(serialized_count);
 		return;
 	}
@@ -1281,7 +1282,7 @@ void ART::SetPrefixCount(const IndexStorageInfo &info) {
 	// Get the maximum possible prefix size.
 	// Minus one to index the prefix count (last byte).
 	auto numeric_max = NumericLimits<uint8_t>().Maximum();
-	uint8_t max_aligned = AlignValueFloor<uint8_t>(numeric_max - Prefix::METADATA_SIZE) - 1;
+	uint8_t max_aligned = AlignValueFloor<uint8_t>(numeric_max - PrefixHandle::METADATA_SIZE) - 1;
 
 	// Ceiling of compound size,
 	// minus one to index the prefix count (last byte).
```

**File**: `src/execution/index/art/art_merger.cpp` (modified, +40/-28)
```diff
@@ -3,7 +3,7 @@
 #include "duckdb/common/swap.hpp"
 #include "duckdb/execution/index/art/base_leaf.hpp"
 #include "duckdb/execution/index/art/node256_leaf.hpp"
-#include "duckdb/execution/index/art/prefix.hpp"
+#include "duckdb/execution/index/art/const_prefix_handle.hpp"
 #include "duckdb/execution/index/art/prefix_handle.hpp"
 #include "duckdb/execution/index/art/base_node.hpp"
 #include "duckdb/execution/index/art/node48.hpp"
@@ -135,13 +135,14 @@ ARTConflictType ARTMerger::MergeNodeAndInlined(NodePtr &left_ptr, NodeEntry &ent
 
 array_ptr<uint8_t> ARTMerger::GetBytes(NodePtr &leaf_ptr) {
 	const auto type = leaf_ptr.GetType();
+	ConstNodeHandle handle(art, leaf_ptr);
 	switch (type) {
 	case NType::NODE_7_LEAF:
-		return NodePtr::Ref<Node7Leaf>(art, leaf_ptr, type).GetBytes();
+		return handle.Get<Node7Leaf>().GetBytes(arena);
 	case NType::NODE_15_LEAF:
-		return NodePtr::Ref<Node15Leaf>(art, leaf_ptr, type).GetBytes();
+		return handle.Get<Node15Leaf>().GetBytes(arena);
 	case NType::NODE_256_LEAF:
-		return NodePtr::Ref<Node256Leaf>(art, leaf_ptr, type).GetBytes(arena);
+		return handle.Get<Node256Leaf>().GetBytes(arena);
 	default:
 		throw InternalException("invalid node type for ARTMerger::GetBytes: %s", EnumUtil::ToString(type));
 	}
@@ -172,15 +173,16 @@ void ARTMerger::MergeLeaves(NodePtr &left_ptr, NodeEntry &entry) {
 
 NodeChildren ARTMerger::ExtractChildren(NodePtr &node_ptr) {
 	const auto type = node_ptr.GetType();
+	ConstNodeHandle handle(art, node_ptr);
 	switch (type) {
 	case NType::NODE_4:
-		return NodePtr::Ref<Node4>(art, node_ptr, type).ExtractChildren(arena);
+		return handle.Get<Node4>().ExtractChildren(arena);
 	case NType::NODE_16:
-		return NodePtr::Ref<Node16>(art, node_ptr, type).ExtractChildren(arena);
+		return handle.Get<Node16>().ExtractChildren(arena);
 	case NType::NODE_48:
-		return NodePtr::Ref<Node48>(art, node_ptr, type).ExtractChildren(arena);
+		return handle.Get<Node48>().ExtractChildren(arena);
 	case NType::NODE_256:
-		return NodePtr::Ref<Node256>(art, node_ptr, type).ExtractChildren(arena);
+		return handle.Get<Node256>().ExtractChildren(arena);
 	default:
 		throw InternalException("invalid node type for ARTMerger::GetChildren: %s", EnumUtil::ToString(type));
 	}
@@ -236,9 +238,9 @@ void ARTMerger::MergeNodeAndPrefix(NodePtr &node_ptr, NodePtr &prefix_ptr, const
 	D_ASSERT(node_ptr.IsInternalNode());
 	D_ASSERT(prefix_ptr.GetType() == NType::PREFIX);
 
-	const auto byte = Prefix::GetByte(art, prefix_ptr, pos);
+	const auto byte = ConstPrefixHandle(art, prefix_ptr).GetByte(pos);
 	// Reduce the prefix to the bytes after pos.
-	Prefix::Reduce(art, prefix_ptr, pos);
+	PrefixHandle::Reduce(art, prefix_ptr, pos);
 
 	{
 		// Get the child at the prefix byte, or nullptr, if there is no child.
@@ -281,18 +283,31 @@ void ARTMerger::MergePrefixes(NodePtr &left_ptr, NodeEntry &entry) {
 	// the prefixes are the same. That means, we only need to keep
 	// one of them around.
 
-	Prefix l_prefix(art, left_ptr, true);
-	Prefix r_prefix(art, entry.right_ptr, true);
-	const auto count = art.PrefixCount();
-
-	// Find a byte at pos where the prefixes differ.
-	// If they match up to max_count, then pos stays invalid.
-	const auto max_count = MinValue(l_prefix.data[count], r_prefix.data[count]);
+	uint8_t l_count;
+	uint8_t r_count;
+	uint8_t max_count;
 	optional_idx pos;
-	for (idx_t i = 0; i < max_count; i++) {
-		if (l_prefix.data[i] != r_prefix.data[i]) {
-			pos = i;
-			break;
+	uint8_t l_byte = 0;
+	uint8_t r_byte = 0;
+	NodePtr r_child_ptr;
+	{
+		// Release the pins before Split, Reduce, or FreeNode change the prefixes.
+		ConstPrefixHandle l_prefix(art, left_ptr);
+		ConstPrefixHandle r_prefix(art, entry.right_ptr);
+		l_count = l_prefix.GetCount(art);
+		r_count = r_prefix.GetCount(art);
+		r_child_ptr = r_prefix.Child(art);
+
+		// Find a byte at pos where the prefixes differ.
+		// If they match up to max_count, then pos stays invalid.
+		max_count = MinValue(l_count, r_count);
+		for (idx_t i = 0; i < max_count; i++) {
+			if (l_prefix.GetByte(i) != r_prefix.GetByte(i)) {
+				pos = i;
+				l_byte = l_prefix.GetByte(i);
+				r_byte = r_prefix.GetByte(i);
+				break;
+			}
 		}
 	}
 
@@ -302,37 +317,34 @@ void ARTMerger::MergePrefixes(NodePtr &left_ptr, NodeEntry &entry) {
 		// Then, we insert both remainders into a new Node4.
 		// Then, we are done.
 		const auto split_pos = UnsafeNumericCast<uint8_t>(pos.GetIndex());
-		const auto l_byte = Prefix::GetByte(art, left_ptr, split_pos);
-		const auto r_byte = Prefix::GetByte(art, entry.right_ptr, split_pos);
 
 		// Split and reduce.
 		NodePtr branching_node4_ptr;
 		Node4::New(art, branching_node4_ptr);
 		auto l_child_ptr = PrefixHandle::Split(art, left_ptr, branching_node4_ptr, split_pos);
-		Prefix::Reduce(art, entry.right_ptr, split_pos);
+		PrefixHandle::Reduce(art, entry.right_ptr, split_pos);
 
 		Node4::InsertChild(art, branching_node4_ptr, l_byte, l_child_ptr);
 		Node4::InsertChild(art, branching_n
```

**File**: `src/execution/index/art/base_leaf.cpp` (modified, +1/-1)
```diff
@@ -3,7 +3,7 @@
 #include "duckdb/execution/index/art/art_key.hpp"
 #include "duckdb/execution/index/art/base_node.hpp"
 #include "duckdb/execution/index/art/leaf.hpp"
-#include "duckdb/execution/index/art/prefix.hpp"
+#include "duckdb/execution/index/art/prefix_handle.hpp"
 #include "duckdb/execution/index/art/node256_leaf.hpp"
 
 namespace duckdb {
```

**File**: `src/execution/index/art/iterator.cpp` (modified, +5/-5)
```diff
@@ -7,7 +7,7 @@
 #include "duckdb/execution/index/art/const_prefix_handle.hpp"
 #include "duckdb/execution/index/art/node.hpp"
 #include "duckdb/execution/index/art/node_handle.hpp"
-#include "duckdb/execution/index/art/prefix.hpp"
+#include "duckdb/execution/index/art/prefix_handle.hpp"
 
 namespace duckdb {
 
@@ -191,7 +191,7 @@ void Iterator::FindMinimum(NodePtr current_ptr) {
 					if (status == GateStatus::GATE_SET) {
 						row_id[nested_depth] = data[i];
 						nested_depth++;
-						D_ASSERT(nested_depth < Prefix::ROW_ID_SIZE);
+						D_ASSERT(nested_depth < PrefixHandle::ROW_ID_SIZE);
 					}
 				}
 				// Copy the child locator before releasing the prefix handle.
@@ -212,7 +212,7 @@ void Iterator::FindMinimum(NodePtr current_ptr) {
 		if (status == GateStatus::GATE_SET) {
 			row_id[nested_depth] = byte;
 			nested_depth++;
-			D_ASSERT(nested_depth < Prefix::ROW_ID_SIZE);
+			D_ASSERT(nested_depth < PrefixHandle::ROW_ID_SIZE);
 		}
 		nodes.emplace(current_ptr, byte);
 		current_ptr = child_ptr.Get();
@@ -355,7 +355,7 @@ void Iterator::PopNode() {
 		current_key.Pop(1);
 		if (status == GateStatus::GATE_SET) {
 			nested_depth--;
-			D_ASSERT(nested_depth < Prefix::ROW_ID_SIZE);
+			D_ASSERT(nested_depth < PrefixHandle::ROW_ID_SIZE);
 		}
 
 	} else {
@@ -367,7 +367,7 @@ void Iterator::PopNode() {
 
 		if (status == GateStatus::GATE_SET) {
 			nested_depth -= prefix_byte_count;
-			D_ASSERT(nested_depth < Prefix::ROW_ID_SIZE);
+			D_ASSERT(nested_depth < PrefixHandle::ROW_ID_SIZE);
 		}
 	}
 	nodes.pop();
```

**File**: `src/execution/index/art/leaf.cpp` (modified, +1/-2)
```diff
@@ -7,7 +7,6 @@
 #include "duckdb/execution/index/art/base_node.hpp"
 #include "duckdb/execution/index/art/iterator.hpp"
 #include "duckdb/execution/index/art/node.hpp"
-#include "duckdb/execution/index/art/prefix.hpp"
 #include "duckdb/execution/index/art/prefix_handle.hpp"
 #include "duckdb/execution/index/art/art_operator.hpp"
 
@@ -47,7 +46,7 @@ void Leaf::MergeInlined(ArenaAllocator &arena, ART &art, NodePtr &left_ptr, Node
 	auto right_byte = right_key.data[pos];
 
 	NodePtr merged_root_ptr;
-	if (pos == Prefix::ROW_ID_COUNT) {
+	if (pos == PrefixHandle::ROW_ID_COUNT) {
 		// The row IDs differ on the last byte.
 		Node7Leaf::New(art, merged_root_ptr);
 		Node7Leaf::InsertByte(art, merged_root_ptr, left_byte);
```

**File**: `src/execution/index/art/node.cpp` (modified, +0/-1)
```diff
@@ -13,7 +13,6 @@
 #include "duckdb/execution/index/art/node256_leaf.hpp"
 #include "duckdb/execution/index/art/node48.hpp"
 #include "duckdb/execution/index/art/const_prefix_handle.hpp"
-#include "duckdb/execution/index/art/prefix.hpp"
 #include "duckdb/execution/index/art/prefix_handle.hpp"
 #include "duckdb/storage/table_io_manager.hpp"
 
```

**File**: `src/execution/index/art/node256_leaf.cpp` (modified, +2/-3)
```diff
@@ -53,14 +53,13 @@ bool Node256Leaf::HasByte(const uint8_t byte) const {
 	return ValidityMask::RowIsValid(mask[entry_idx], idx_in_entry);
 }
 
-array_ptr<uint8_t> Node256Leaf::GetBytes(ArenaAllocator &arena) {
+array_ptr<uint8_t> Node256Leaf::GetBytes(ArenaAllocator &arena) const {
 	auto mem = arena.AllocateAligned(sizeof(uint8_t) * count);
 	array_ptr<uint8_t> bytes(mem, count);
 
-	ValidityMask v_mask(&mask[0], Node256::CAPACITY);
 	uint16_t ptr_idx = 0;
 	for (uint16_t i = 0; i < CAPACITY; i++) {
-		if (v_mask.RowIsValid(i)) {
+		if (HasByte(UnsafeNumericCast<uint8_t>(i))) {
 			bytes[ptr_idx++] = UnsafeNumericCast<uint8_t>(i);
 		}
 	}
```

---

### Incident Patch 3: `7a721351` (2026-11-30)
**Commit Message**: Merge upstream main for LIMIT membership fixture integration

**File**: `src/common/settings.json` (modified, +1/-1)
```diff
@@ -1070,7 +1070,7 @@
     },
     {
         "name": "external_file_cache_request_sizing",
-        "description": "How reads of cached files are sized: AUTO lets each reader choose, GRID reads the aligned blocks of the cache block size around each read, EXACT reads exactly the requested bytes. Reads of files that are not cached are always exact.",
+        "description": "How external file reads are sized: AUTO lets each reader choose, GRID aligns cached reads to cache block boundaries, and EXACT uses reader-sized ranges. When the external file cache is disabled, EXACT also skips splitting reads at the cache block size.",
         "type": "ENUM<ExternalFileCacheRequestSizing>",
         "scope": "global",
         "default_value": "AUTO"
```

**File**: `src/execution/index/art/art.cpp` (modified, +3/-1)
```diff
@@ -1489,7 +1489,9 @@ bool ART::MergeIndexes(IndexLock &state, BoundIndex &source_index) {
 		ArenaAllocator arena(Allocator::Get(db));
 		ARTMerger merger(arena, *this);
 		merger.Init(root_ptr, other_art.root_ptr);
-		return merger.Merge() == ARTConflictType::NO_CONFLICT;
+		const auto conflict_type = merger.Merge();
+		other_art.root_ptr.Clear();
+		return conflict_type == ARTConflictType::NO_CONFLICT;
 	}
 
 	root_ptr = other_art.root_ptr;
```

**File**: `src/execution/index/art/art_merger.cpp` (modified, +78/-49)
```diff
@@ -13,8 +13,9 @@
 
 namespace duckdb {
 
-void ARTMerger::Init(NodePtr &left_ptr, NodePtr &right_ptr) {
-	Emplace(left_ptr, right_ptr, GateStatus::GATE_NOT_SET, 0);
+void ARTMerger::Init(NodePtr &left_ptr, const NodePtr right_ptr) {
+	root_ptr = left_ptr;
+	Emplace(left_ptr, NodePtr(), 0, right_ptr, GateStatus::GATE_NOT_SET, 0);
 }
 
 ARTConflictType ARTMerger::Merge() {
@@ -23,7 +24,11 @@ ARTConflictType ARTMerger::Merge() {
 		auto entry = s.top();
 		s.pop();
 
-		const auto left_type = entry.left_ptr.GetType();
+		// Pin the location of the left NodePtr for this step.
+		auto left_ptr_handle = PinLeft(entry);
+		auto &left_ptr = left_ptr_handle.Get();
+
+		const auto left_type = left_ptr.GetType();
 		const auto right_type = entry.right_ptr.GetType();
 
 		// Early-out due to a constraint violation.
@@ -37,13 +42,13 @@ ARTConflictType ARTMerger::Merge() {
 		if (left_type == NType::LEAF_INLINED) {
 			// Both left and right are inlined leaves.
 			D_ASSERT(right_type == NType::LEAF_INLINED);
-			Leaf::MergeInlined(arena, art, entry.left_ptr, entry.right_ptr, entry.status, entry.depth);
+			Leaf::MergeInlined(arena, art, left_ptr, entry.right_ptr, entry.status, entry.depth);
 			continue;
 		}
 
 		if (right_type == NType::LEAF_INLINED) {
 			// Left is any node except LEAF_INLINED, right is LEAF_INLINED.
-			auto result = MergeNodeAndInlined(entry);
+			auto result = MergeNodeAndInlined(left_ptr, entry);
 			if (result != ARTConflictType::NO_CONFLICT) {
 				return result;
 			}
@@ -52,32 +57,33 @@ ARTConflictType ARTMerger::Merge() {
 
 		if (entry.right_ptr.IsNestedLeaf()) {
 			// Both left and right are nested leaves.
-			D_ASSERT(entry.left_ptr.IsNestedLeaf());
-			MergeLeaves(entry);
+			D_ASSERT(left_ptr.IsNestedLeaf());
+			MergeLeaves(left_ptr, entry);
 			continue;
 		}
 
-		if (entry.left_ptr.IsInternalNode() && entry.right_ptr.IsInternalNode()) {
+		if (left_ptr.IsInternalNode() && entry.right_ptr.IsInternalNode()) {
 			// Both left and right are internal nodes.
-			MergeNodes(entry);
+			MergeNodes(left_ptr, entry);
 			continue;
 		}
 
 		D_ASSERT(right_type == NType::PREFIX);
 		if (left_type == NType::PREFIX) {
 			// Both left and right are prefixes.
-			MergePrefixes(entry);
+			MergePrefixes(left_ptr, entry);
 			continue;
 		}
 		// Left is a node, right is a PREFIX.
-		MergeNodeAndPrefix(entry.left_ptr, entry.right_ptr, entry.status, entry.depth);
+		MergeNodeAndPrefix(left_ptr, entry.right_ptr, entry.status, entry.depth);
 	}
 
 	// We exhausted the stack.
 	return ARTConflictType::NO_CONFLICT;
 }
 
-void ARTMerger::Emplace(NodePtr &left_ptr, NodePtr &right_ptr, const GateStatus parent_status, const idx_t depth) {
+void ARTMerger::Emplace(NodePtr &left_ptr, const NodePtr left_parent_ptr, const uint8_t left_byte, NodePtr right_ptr,
+                        const GateStatus parent_status, const idx_t depth) {
 	const auto left_type = left_ptr.GetType();
 	const auto right_type = right_ptr.GetType();
 
@@ -91,23 +97,39 @@ void ARTMerger::Emplace(NodePtr &left_ptr, NodePtr &right_ptr, const GateStatus
 	// When outside the gate, we propagate the parent_status (GATE_NOT_SET) and the depth.
 	// When inside the gate, we already reset the depth, and we propagate the parent_status (GATE_SET).
 	if (left_ptr.GetGateStatus() == GateStatus::GATE_NOT_SET) {
-		s.emplace(left_ptr, right_ptr, parent_status, depth);
+		s.emplace(left_parent_ptr, left_byte, right_ptr, parent_status, depth);
 		return;
 	}
 
 	// Enter a gate.
 	// Reset the depth.
 	D_ASSERT(parent_status == GateStatus::GATE_NOT_SET);
-	s.emplace(left_ptr, right_ptr, GateStatus::GATE_SET, 0);
+	s.emplace(left_parent_ptr, left_byte, right_ptr, GateStatus::GATE_SET, 0);
+}
+
+NodePtrHandle ARTMerger::PinLeft(const NodeEntry &entry) {
+	if (!entry.left_parent_ptr.HasMetadata()) {
+		return NodePtrHandle::Unpinned(*root_ptr);
+	}
+	NodeHandle parent_handle(art, entry.left_parent_ptr);
+	if (entry.left_parent_ptr.GetType() == NType::PREFIX) {
+		return NodePtrHandle::PrefixChild(art, std::move(parent_handle));
+	}
+	D_ASSERT(entry.left_parent_ptr.IsInternalNode());
+	auto child_ptr_handle = NodePtrHandle::Child(std::move(parent_handle), entry.left_byte);
+	if (!child_ptr_handle) {
+		throw InternalException("ARTMerger: no child at byte %d of the parent of a stack entry", entry.left_byte);
+	}
+	return std::move(*child_ptr_handle);
 }
 
-ARTConflictType ARTMerger::MergeNodeAndInlined(NodeEntry &entry) {
+ARTConflictType ARTMerger::MergeNodeAndInlined(NodePtr &left_ptr, NodeEntry &entry) {
 	D_ASSERT(entry.right_ptr.GetType() == NType::LEAF_INLINED);
 	D_ASSERT(entry.status == GateStatus::GATE_SET);
 
 	// We fall back to the ART insertion code.
 	auto row_id_key = ARTKey::CreateARTKey<row_t>(arena, entry.right_ptr.GetRowId());
-	return ARTOperator::Insert(arena, art, entry.left_ptr, row_id_key, entry.depth, row_id_key, GateStatus::GATE_SET,
+	return ARTOperator::Insert(arena, art, left_ptr, row_id_key, entry.depth, row_id_key, GateSta
```

**File**: `src/execution/index/art/node.cpp` (modified, +0/-4)
```diff
@@ -230,10 +230,6 @@ const unsafe_optional_ptr<NodePtr> NodePtr::GetChild(ART &art, const uint8_t byt
 	return GetChildInternal(art, *this, byte, false);
 }
 
-unsafe_optional_ptr<NodePtr> NodePtr::GetChildMutableUnsafe(ART &art, const uint8_t byte) const {
-	return GetChildInternal(art, *this, byte, false);
-}
-
 OptionalNodePtr NodePtr::GetChildNode(const ART &art, const uint8_t byte) const {
 	D_ASSERT(HasMetadata());
 	auto type = GetType();
```

**File**: `src/function/window/window_value_function.cpp` (modified, +5/-1)
```diff
@@ -710,7 +710,11 @@ void WindowLeadLagExecutor::GetData(ExecutionContext &context, DataChunk &eval_c
 				// (4) evaluate the expression provided to LEAD/LAG on this row.
 				if (nth_index.second) {
 					//	Overflow
-					FlatVector::SetNull(result, i, true);
+					if (has_default) {
+						leadlag_default.CopyCell(result, i);
+					} else {
+						FlatVector::SetNull(result, i, true);
+					}
 				} else {
 					cursor.CopyCell(0, nth_index.first, result, i);
 				}
```

**File**: `src/include/duckdb/execution/index/art/art_merger.hpp` (modified, +22/-10)
```diff
@@ -10,6 +10,7 @@
 
 #include "duckdb/common/stack.hpp"
 #include "duckdb/execution/index/art/art.hpp"
+#include "duckdb/execution/index/art/node_handle.hpp"
 
 namespace duckdb {
 
@@ -26,7 +27,7 @@ class ARTMerger {
 
 public:
 	//! Init the merge by setting the initial nodes.
-	void Init(NodePtr &left_ptr, NodePtr &right_ptr);
+	void Init(NodePtr &left_ptr, const NodePtr right_ptr);
 	//! Merge until (1) triggering constraint violation or (2) all nodes have been processed.
 	ARTConflictType Merge();
 
@@ -35,13 +36,18 @@ class ARTMerger {
 	//! The ARTMerger always merges into the left node.
 	//! If inside a gate, status is always GATE_SET, otherwise, it is GATE_NOT_SET.
 	//! The depth resets when entering a gate.
+	//! The left NodePtr is stored as its location: the child at left_byte of the inner node left_parent_ptr,
+	//! the child of the prefix left_parent_ptr, or the root, if left_parent_ptr is empty.
 	struct NodeEntry {
 		NodeEntry() = delete;
-		NodeEntry(NodePtr &left_ptr, NodePtr &right_ptr, const GateStatus status, const idx_t depth)
-		    : left_ptr(left_ptr), right_ptr(right_ptr), status(status), depth(depth) {};
+		NodeEntry(const NodePtr left_parent_ptr, const uint8_t left_byte, const NodePtr right_ptr,
+		          const GateStatus status, const idx_t depth)
+		    : left_parent_ptr(left_parent_ptr), left_byte(left_byte), right_ptr(right_ptr), status(status),
+		      depth(depth) {};
 
-		NodePtr &left_ptr;
-		NodePtr &right_ptr;
+		NodePtr left_parent_ptr;
+		uint8_t left_byte;
+		NodePtr right_ptr;
 		GateStatus status;
 		idx_t depth;
 	};
@@ -50,22 +56,28 @@ class ARTMerger {
 	ArenaAllocator &arena;
 	//! The ART holding the node memory.
 	ART &art;
+	//! The root of the ART merged into.
+	optional_ptr<NodePtr> root_ptr;
 	//! The stack. While merging, NodeEntry elements are pushed onto of the stack.
 	stack<NodeEntry> s;
 
 private:
 	// When pushing anything on the stack, we ensure that:
 	// - if left is LEAF_INLINED, then right is also LEAF_INLINED.
 	// - if left is PREFIX, then right is also PREFIX (except for PREFIX + LEAF_INLINED).
-	void Emplace(NodePtr &left_ptr, NodePtr &right_ptr, const GateStatus parent_status, const idx_t depth);
+	// left_parent_ptr is the node that contains left_ptr. The caller keeps it pinned.
+	void Emplace(NodePtr &left_ptr, const NodePtr left_parent_ptr, const uint8_t left_byte, NodePtr right_ptr,
+	             const GateStatus parent_status, const idx_t depth);
+	//! Pins the location of the entry's left NodePtr.
+	NodePtrHandle PinLeft(const NodeEntry &entry);
 
-	ARTConflictType MergeNodeAndInlined(NodeEntry &entry);
+	ARTConflictType MergeNodeAndInlined(NodePtr &left_ptr, NodeEntry &entry);
 
 	array_ptr<uint8_t> GetBytes(NodePtr &leaf_ptr);
-	void MergeLeaves(NodeEntry &entry);
+	void MergeLeaves(NodePtr &left_ptr, NodeEntry &entry);
 
 	NodeChildren ExtractChildren(NodePtr &node_ptr);
-	void MergeNodes(NodeEntry &entry);
+	void MergeNodes(NodePtr &left_ptr, NodeEntry &entry);
 
 	//! Merges a node and a prefix.
 	//! pos determines up to which position we need to reduce the prefix.
@@ -75,7 +87,7 @@ class ARTMerger {
 	                        const idx_t parent_depth, const uint8_t pos);
 	void MergeNodeAndPrefix(NodePtr &node_ptr, NodePtr &prefix_ptr, const GateStatus parent_status,
 	                        const idx_t parent_depth);
-	void MergePrefixes(NodeEntry &entry);
+	void MergePrefixes(NodePtr &left_ptr, NodeEntry &entry);
 };
 
 } // namespace duckdb
```

**File**: `src/include/duckdb/execution/index/art/node.hpp` (modified, +0/-2)
```diff
@@ -163,8 +163,6 @@ class NodePtr : public IndexPointer {
 	OptionalNodePtr GetNextChildNode(const ART &art, uint8_t &byte) const;
 	//! Get the immutable child at byte.
 	const unsafe_optional_ptr<NodePtr> GetChild(ART &art, const uint8_t byte) const;
-	//! Get the child at byte.
-	unsafe_optional_ptr<NodePtr> GetChildMutableUnsafe(ART &art, const uint8_t byte) const;
 	//! Get the first immutable child greater than or equal to the byte.
 	const unsafe_optional_ptr<NodePtr> GetNextChild(ART &art, uint8_t &byte) const;
 	//! Returns true, if the byte exists, else false.
```

**File**: `src/include/duckdb/execution/index/art/node_handle.hpp` (modified, +6/-3)
```diff
@@ -88,11 +88,14 @@ class ConstNodeHandle {
 
 //! NodePtrHandle refers to a mutable NodePtr and owns the pin on the node storing it.
 //! NodeHandle pins the node that a NodePtr points to; NodePtrHandle pins the node that contains the NodePtr.
-//! Use it only to pass a NodePtr to a callee that may free the node storing it, as in Delete: the callee releases
-//! the pin before that free. Otherwise, keep a NodeHandle in scope and use a NodePtr reference, as Insert does.
-//! Only ARTOperator can create an unpinned NodePtrHandle, for a NodePtr that no node stores, e.g., the ART root.
+//! Use it to pass a NodePtr to a callee that may free the node storing it, as in Delete: the callee releases
+//! the pin before that free. ARTMerger uses it to pin the node that contains the left NodePtr of a merge step.
+//! Otherwise, keep a NodeHandle in scope and use a NodePtr reference, as Insert does.
+//! Only ARTOperator and ARTMerger can create an unpinned NodePtrHandle, for a NodePtr that no node stores,
+//! e.g., the ART root.
 class NodePtrHandle {
 	friend class ARTOperator;
+	friend class ARTMerger;
 
 public:
 	NodePtrHandle(const NodePtrHandle &) = delete;
```

#### Recent Merged Pull Requests:
- **PR #29599** (2026-11-30): Backport 29506 and 29588 to v2.0 (@DinosL)
- **PR #29598** (2026-11-30): Buffer managed indexes 7b - Read through pins in ARTMerger and remove old Prefix class  (@artjomPlaunov)
- **PR #29597** (2026-11-30): Reconstruct selected join trees iteratively (@lnkuiper)
- **PR #29596** (2026-11-30): Share partition-selection bookkeeping between column and tuple data (@lnkuiper)
- **PR #29595** (2026-11-30): Traverse binding replacement expressions iteratively (@lnkuiper)
- **PR #29593** (2026-11-30): Improve aggregation and pipeline execution performance (@lnkuiper)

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

## X. LEAD/LAG with secondary ORDER BY: return the default on IGNORE NULLS overflow

**RULE**:
When implementing operations in `src/function/window/window_value_function.cpp`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in duckdb/duckdb. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `529209fb`: LEAD/LAG with secondary ORDER BY: return the default on IGNORE NULLS overflow. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/function/window/window_value_function.cpp`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
					if (has_default) {
						leadlag_default.CopyCell(result, i);
					} else {
						FlatVector::SetNull(result, i, true);
					}
```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
					FlatVector::SetNull(result, i, true);
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `529209fb` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
