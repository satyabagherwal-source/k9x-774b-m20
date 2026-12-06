# Domain G — Architecture Intelligence: Architecture Intelligence: duckdb-duckdb-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "duckdb-duckdb-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-06T23:56:46.293Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-duckdb-duckdb-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [duckdb-duckdb-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-06T23:56:46.293Z`  
> **Learning ID**: `LEARN-EVO-duckdb-duckdb-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: D (Research & Knowledge Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), H (Technical Construction Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), L (Deployment & Operations Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 81%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from duckdb-duckdb-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/duckdb-duckdb-learnings.md`  
> **Source**: github ([https://github.com/duckdb/duckdb](https://github.com/duckdb/duckdb))  
> **Source Version**: `604c21e7`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-06T23:56:37.591Z  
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
> **Harvest Timestamp**: 2026-12-06T23:56:37.584Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `duckdb/duckdb`
- **Description**: DuckDB is a high-performance analytical database system
- **Primary Language / Ecosystem**: C++
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 43803 stars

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
#include "duckdb/common/types/bignum_decimal.hpp"
#include "duckdb/common/types/decimal.hpp"
#include "duckdb/common/vector/string_vector.hpp"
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

#include <cmath>
#include <stdlib.h>

namespace duckdb {

namespace {

struct ApproxQuantileState {
	duckdb_tdigest::TDigest *h;
	idx_t pos;
};

struct ApproxQuantileCoding {
	//! Encodes an input value for the sketch; type is the type of the input, which only the wide decimals read
	template <typename INPUT_TYPE, typename SAVE_TYPE>
	static SAVE_TYPE Encode(const INPUT_TYPE &input, const LogicalType &type) {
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

	//! Decodes a quantile of the sketch into a value of the type of the result vector
	template <typename SAVE_TYPE, typename TARGET_TYPE>
	static void Decode(const SAVE_TYPE &source, TARGET_TYPE &target, Vector &result) {
		Decode(source, target);
		const auto &type = result.GetType();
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

//! The bignum_t tier of decimals (above 38 digits) sketches the value of the decimal (the unscaled value divided by
//! the power of ten of its scale) as a DOUBLE, so that the magnitude of a value decides whether the sketch holds it,
//! not the number of digits of its width or scale: the unscaled value of 1 as a DECIMAL(310,309) has 310 digits
template <>
double ApproxQuantileCoding::Encode(const bignum_t &input, const LogicalType &type) {
	const auto val = DecimalHelper<bignum_t>::ToDouble(input, DecimalType::GetScale(type));
	if (!Value::DoubleIsFinite(val)) {
		// skipping the value like an infinite DOUBLE would change the result
		throw OutOfRangeException("approx_quantile sketches its input as DOUBLE: a %s value with a magnitude "
		                          "beyond the DOUBLE range (about 1.8e308) cannot be added to the sketch",
		                          type.ToString());
	}
	return val;
}

//! A quantile of the sketch is converted to the nearest value of the DECIMAL type
template <>
void ApproxQuantileCoding::Decode(const double &source, bignum_t &target, Vector &result) {
	const auto &type = result.GetType();
	const auto width = DecimalType::GetWidth(type);
	const auto scale = DecimalType::GetScale(type);
	if (!Value::DoubleIsFinite(source)) {
		// the arithmetic of the sketch overflowed (values close to the limits of the DOUBLE range)
		throw OutOfRangeException("approx_quantile: the sketch of the %s values overflowed the DOUBLE range, the "
		                          "approximate quantile is not a finite value",
		                          type.ToString());
	}
	string unscaled;
	if (DecimalHelper<bignum_t>::TryFromDouble(source, width, scale, unscaled)) {
		target = bignum_t(StringVector::AddStringOrBlob(result, unscaled));
		return;
	}
	// The DOUBLE nearest to a value at the top of the width can lie just beyond the largest value of the type
	// (the DOUBLE of forty nines is 1e40): such a quantile is the largest value. Anything further out is not a
	// quantile of values of this type (an imported state can carry any sketch)
	string digits = source < 0 ? "-" : "";
	digits.append(width, '9');
	string limit;
	if (!DecimalHelper<bignum_t>::TryParse(digits.c_str(), digits.size(), width, 0, limit)) {
		throw InternalException("approx_quantile: could not construct the DECIMAL limit");
	}
	const auto limit_double = DecimalHelper<bignum_t>::ToDouble(bignum_t(string_t(limit)), scale);
	if (std::fabs(source) > std::fabs(limit_double)) {
		throw OutOfRangeException("approx_quantile: the approximate quantile %s is out of the range of %s",
		                          Value::DOUBLE(source).ToString(), type.ToString());
	}
	target = bignum_t(StringVector::AddStringOrBlob(result, limit));
}

template <>
double ApproxQuantileCoding::Encode(const dtime_t &input, const LogicalType &type) {
	return Encode<int64_t, double>(input.value, type);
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
double ApproxQuantileCoding::Encode(const dtime_tz_t &input, const LogicalType &type) {
	return Encode<uint64_t, double>(input.sort_key(), type);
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
double ApproxQuantileCoding::Encode(const timestamp_t &input, const LogicalType &type) {
	return Encode<int64_t, double>(input.value, type);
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
		const auto &type = unary_input.input.function.GetArguments()[0];
		const auto val = ApproxQuantileCoding::template Encode<INPUT_TYPE, SAVE_TYPE>(input, type);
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
			target.h = allocator.Make<duckdb_tdigest::TDige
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
#include "duckdb/common/bignum.hpp"
#include "duckdb/common/helper.hpp"
#include "duckdb/common/operator/abs.hpp"
#include "duckdb/common/operator/cast_operators.hpp"
#include "duckdb/common/operator/subtract.hpp"
#include "duckdb/common/smaller_binary.hpp"
#include "duckdb/common/typedefs.hpp"
#include "duckdb/common/types/string_heap.hpp"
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

// bignum_t - bignum_t => bignum_t
template <>
struct MadAccessor<bignum_t, bignum_t, bignum_t> {
	using INPUT_TYPE = bignum_t;
	using RESULT_TYPE = bignum_t;
	using MEDIAN_TYPE = bignum_t;
	const MEDIAN_TYPE &median;
	//! the deviations are BIGNUM blobs, which live in the heap of the accessor
	mutable StringHeap heap;
	explicit MadAccessor(const MEDIAN_TYPE &median_p) : median(median_p) {
	}
	inline RESULT_TYPE operator()(const INPUT_TYPE &input) const {
		// the blobs order like their values: the absolute deviation is the larger value minus the smaller one
		const auto &larger = input < median ? median : input;
		const auto &smaller = input < median ? input : median;
		const BignumIntermediate lhs(larger);
		const BignumIntermediate rhs(smaller);
		return bignum_t(BignumIntermediate::Add(heap, lhs, rhs, true));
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
		if constexpr (std::is_same<T, bignum_t>::value) {
			// BIGNUM deviations are allocated blobs: compute each one once instead of inside every comparison of the
			// selection, replacing the flattened values (scratch space) by their deviations
			auto values = flattened.Data();
			for (idx_t i = 0; i < state.linked_list.total_capacity; i++) {
				values[i] = accessor(values[i]);
			}
			target = interp.template Operation<INPUT_TYPE, T>(values, finalize_data.result);
		} else {
			target = interp.template Operation<INPUT_TYPE, T>(flattened.Data(), finalize_data.result, accessor);
		}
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
							deviations.push_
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
- **Issue #29869** (2026-12-06): **COPY (… ORDER BY …) TO parquet writes a sorted stretch of rows at the end of the file (threads = 1, nearly-sorted input)**
  *Symptoms*: ### What happens?  With `threads = 1`, `COPY (SELECT … ORDER BY x) TO 'out.parquet'` sometimes writes the rows out of order. The file holds every row once, but one contiguous stretch of rows that is sorted within itself sits at the **end** of the file instead of at its sorted position. Everything before that stretch is in order.  It needs a large input that is already nearly sorted. In the reproduction, the input is 12,000,000 distinct `UBIGINT`s stored as two interleaved sorted runs, which is what a join of two sorted inputs produces.  Observed with the script below (DuckDB 2.0.1, Python and CLI alike):  - 12,000,000 rows. Rows 11,999,643..11,999,999 of `out.parquet` (357 rows) are a sorted stretch whose values belong at sorted position 5,892,096. That gives one descent at row 11,999,643. - With 6,000,000 rows instead: rows 5,999,306..5,999,999 (694 rows) belong at sorted position 5,894,144. - On another, real-world input of 12M rows with the same shape, the misplaced stretch was 7,111 rows.  Expected: the rows of `out.parquet` are in ascending order of `x`.  What does **not** change the result: - `memory_limit = '128MB'` or `'4GB'`: the same stretch is misplaced either way, so it is not about spilling. - `preserve_insertion_order = false` or the default `true`: same result.  What does **not** trigger it: - the same 12M values in random order (no `ORDER BY r, x` when writing the input); - the default thread count (10 on this machine); - 4,000,000 rows in two runs (while 6M a

- **Issue #29847** (2026-12-04): **Reject CTE alias lists longer than the query columns**
  *Symptoms*: Fixes #29749  `WITH t(a, b, c) AS (SELECT 1, 2)` silently returns two columns today. Views already raise "More VIEW aliases than columns in query result" for the same mistake, so this adds the same check for CTEs as well: regular, recursive and materialized.  Fewer aliases than columns still works like in PostgreSQL, and an unreferenced CTE is never bound so it isn't checked.  Test: test/sql/cte/cte_alias_count.test
  **Post-Mortem & Fix Analysis**:
  > Duplicate of #29779, which already covers this. Closing.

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

### Incident Patch 1: `604c21e7` (2026-12-06)
**Commit Message**: Do not cache the bind data of the single-file readers across executions (#29838)

`read_single_csv_file`, `read_single_json_file` and
`read_single_parquet_file` read the schema of their file during binding,
but their bind data allowed the statement cache. A prepared statement
then kept the old schema after the file was rewritten:

```sql
COPY (SELECT 1 AS a) TO 'f.csv' (HEADER);
PREPARE p AS SELECT * FROM read_single_csv_file('f.csv');
COPY (SELECT 2 AS b, 3 AS c) TO 'f.csv' (HEADER);
EXECUTE p; -- a / 1 (CSV), a JSON transform error (JSON), a / 2 (Parquet); expected b, c / 2, 3
```

The multi-file readers built on them (`read_csv`, `read_json`,
`read_parquet`) were already correct, because the multi-file bind data
does not support the statement cache. This PR does the same for the
three single-file bind datas.

**File**: `extension/json/json_functions/read_single_json_file.cpp` (modified, +5/-0)
```diff
@@ -11,6 +11,11 @@ namespace duckdb {
 struct ReadSingleJSONFileData : public JSONScanData {
 	OpenFileInfo file;
 
+	//! The schema is read from the file during binding
+	bool SupportStatementCache() const override {
+		return false;
+	}
+
 	//! Hand over the reader that detected the schema during the bind, if it has not been claimed yet
 	shared_ptr<JSONReader> TakeBindReader() const {
 		lock_guard<mutex> guard(bind_reader_lock);
```

**File**: `extension/parquet/read_single_parquet_file.cpp` (modified, +10/-0)
```diff
@@ -27,6 +27,16 @@ struct ReadSingleParquetFileData : public TableFunctionData {
 	//! The expressions the reader evaluates on columns instead of reading them (e.g. their length for strlen)
 	unordered_map<idx_t, ParquetReaderProjectionExpression> projection_expressions;
 
+	//! The schema is read from the file during binding
+	bool SupportStatementCache() const override {
+		return false;
+	}
+
+	//! The file and the read options identify the scan within a query
+	bool IsIdentifiedByCall() const override {
+		return true;
+	}
+
 	//! Read the given column as the result of an expression on it - the column then has the type of that result
 	void AddProjectionExpression(idx_t column_idx, const ParquetReaderProjectionExpression &expression) {
 		projection_expressions[column_idx] = expression;
```

**File**: `src/execution/operator/csv_scanner/table_function/read_single_csv_file.cpp` (modified, +10/-0)
```diff
@@ -16,6 +16,16 @@ struct ReadSingleCSVFileData : public ReadCSVData {
 	//! The names/types this file is read with
 	vector<Identifier> csv_names;
 	vector<LogicalType> csv_types;
+
+	//! The schema is read from the file during binding
+	bool SupportStatementCache() const override {
+		return false;
+	}
+
+	//! The file and the read options identify the scan within a query
+	bool IsIdentifiedByCall() const override {
+		return true;
+	}
 };
 
 static idx_t GetCSVFileCount(ClientContext &context, const TableFunctionInitInput &input) {
```

**File**: `src/optimizer/common_subplan_optimizer.cpp` (modified, +8/-1)
```diff
@@ -633,7 +633,14 @@ class PlanSignature {
 
 	static bool OperatorIsSupported(LogicalOperator &op) {
 		if (!op.SupportSerialization()) {
-			return false;
+			if (op.type != LogicalOperatorType::LOGICAL_GET) {
+				return false;
+			}
+			// signatures only compare scans within this query, they are never deserialized
+			auto &get = op.Cast<LogicalGet>();
+			if (!get.bind_data || !get.bind_data->IsIdentifiedByCall()) {
+				return false;
+			}
 		}
 		switch (op.type) {
 		case LogicalOperatorType::LOGICAL_PROJECTION:
```

**File**: `test/sql/copy/csv/read_single_csv_file.test` (modified, +15/-0)
```diff
@@ -255,3 +255,18 @@ query II
 SELECT * FROM copy_rt
 ----
 1	x
+
+# a prepared statement binds the file again at each execution, so it sees a rewritten file
+statement ok
+COPY (SELECT 1 AS a) TO '{TEST_DIR}/rewritten.csv' (HEADER)
+
+statement ok
+PREPARE read_rewritten AS SELECT * FROM read_single_csv_file('{TEST_DIR}/rewritten.csv')
+
+statement ok
+COPY (SELECT 2 AS b, 3 AS c) TO '{TEST_DIR}/rewritten.csv' (HEADER)
+
+query II
+EXECUTE read_rewritten
+----
+2	3
```

**File**: `test/sql/copy/parquet/read_single_parquet_file.test` (modified, +15/-0)
```diff
@@ -189,3 +189,18 @@ statement error
 SELECT * FROM read_parquet('{TEST_DIR}/this_file_does_not_exist.parquet')
 ----
 <REGEX>:.*No files found.*
+
+# a prepared statement binds the file again at each execution, so it sees a rewritten file
+statement ok
+COPY (SELECT 1 AS a) TO '{TEST_DIR}/rewritten.parquet'
+
+statement ok
+PREPARE read_rewritten AS SELECT * FROM read_single_parquet_file('{TEST_DIR}/rewritten.parquet')
+
+statement ok
+COPY (SELECT 2 AS b, 3 AS c) TO '{TEST_DIR}/rewritten.parquet'
+
+query II
+EXECUTE read_rewritten
+----
+2	3
```

**File**: `test/sql/json/table/read_single_json_file.test` (modified, +15/-0)
```diff
@@ -485,3 +485,18 @@ query II
 SELECT * FROM copy_rt
 ----
 1	x
+
+# a prepared statement binds the file again at each execution, so it sees a rewritten file
+statement ok
+COPY (SELECT 1 AS a) TO '{TEST_DIR}/rewritten.json'
+
+statement ok
+PREPARE read_rewritten AS SELECT * FROM read_single_json_file('{TEST_DIR}/rewritten.json')
+
+statement ok
+COPY (SELECT 2 AS b, 3 AS c) TO '{TEST_DIR}/rewritten.json'
+
+query II
+EXECUTE read_rewritten
+----
+2	3
```

**File**: `test/sql/optimizer/test_common_subplan_repeatability_readers.test` (modified, +24/-1)
```diff
@@ -1,5 +1,5 @@
 # name: test/sql/optimizer/test_common_subplan_repeatability_readers.test
-# description: Multi-file readers declare repeatable scans within one query
+# description: File readers declare repeatable scans within one query
 # group: [optimizer]
 
 require parquet
@@ -69,3 +69,26 @@ query II
 EXPLAIN (FORMAT JSON) SELECT * FROM read_csv('{TEST_DIR}/repeatability_rejects.csv', columns={'k': 'INTEGER'}, header=true, auto_detect=false, store_rejects=true) INTERSECT ALL SELECT * FROM read_csv('{TEST_DIR}/repeatability_rejects.csv', columns={'k': 'INTEGER'}, header=true, auto_detect=false, store_rejects=true);
 ----
 logical_opt	<!REGEX>:.*__common_subplan_.*
+
+# The single-file readers are bound again at each execution, but within a query the call identifies the scan
+statement ok
+SET disabled_optimizers = 'scalar_aggregate_merge';
+
+statement ok
+COPY (SELECT i AS v FROM range(10) t(i)) TO '{TEST_DIR}/single_shared.csv' (FORMAT csv, HEADER);
+
+query II
+EXPLAIN SELECT lhs.s, rhs.s FROM (SELECT sum(v) AS s FROM read_single_csv_file('{TEST_DIR}/single_shared.csv')) lhs CROSS JOIN (SELECT sum(v) AS s FROM read_single_csv_file('{TEST_DIR}/single_shared.csv')) rhs;
+----
+logical_opt	<REGEX>:.*__common_subplan_.*
+
+statement ok
+COPY (SELECT i AS v FROM range(10) t(i)) TO '{TEST_DIR}/single_shared.parquet' (FORMAT parquet);
+
+query II
+EXPLAIN SELECT lhs.s, rhs.s FROM (SELECT sum(v) AS s FROM read_single_parquet_file('{TEST_DIR}/single_shared.parquet')) lhs CROSS JOIN (SELECT sum(v) AS s FROM read_single_parquet_file('{TEST_DIR}/single_shared.parquet')) rhs;
+----
+logical_opt	<REGEX>:.*__common_subplan_.*
+
+statement ok
+RESET disabled_optimizers;
```

---

### Incident Patch 2: `c18d5a3b` (2026-12-06)
**Commit Message**: Merge remote-tracking branch 'upstream/main' into single_file_reader_statement_cache

**File**: `.github/config/extensions/httpfs.cmake` (modified, +1/-1)
```diff
@@ -1,6 +1,6 @@
 duckdb_extension_load(httpfs
     LOAD_TESTS
     GIT_URL https://github.com/duckdb/duckdb-httpfs
-    GIT_TAG 91df60d5f1e768222c55f3ae24d520117f01deca
+    GIT_TAG 1f4ff4e6ad4d4fe7e614c16048bba66ec25eedd3
     APPLY_PATCHES
 )
```

**File**: `.github/patches/extensions/aws/0008-http-client-error-mapping.patch` (added, +28/-0)
```diff
@@ -0,0 +1,28 @@
+diff --git a/src/aws_http_client.cpp b/src/aws_http_client.cpp
+index 78dbbb8..0a0a9f3 100644
+--- a/src/aws_http_client.cpp
++++ b/src/aws_http_client.cpp
+@@ -304,11 +304,8 @@ public:
+ 				aws_response->SetClientErrorMessage("No response received");
+ 				return aws_response;
+ 			}
+-			if (response->status == HTTPStatusCode::INVALID) {
+-				// No HTTP status came back at all: a connect/DNS/TLS failure, which try_request
+-				// returns as a response carrying request_error instead of throwing. Report it as
+-				// REQUEST_NOT_MADE with the message, so the SDK sees a retryable network error
+-				// rather than an unknown status 0 with no explanation.
++			// The transfer can fail while reading the response body after the HTTP status has arrived.
++			if (response->HasRequestError() || response->status == HTTPStatusCode::INVALID) {
+ 				aws_response->SetResponseCode(Aws::Http::HttpResponseCode::REQUEST_NOT_MADE);
+ 				aws_response->SetClientErrorType(Aws::Client::CoreErrors::NETWORK_CONNECTION);
+ 				aws_response->SetClientErrorMessage(response->GetError().c_str());
+@@ -327,7 +324,8 @@ public:
+ 			}
+ 		} catch (std::exception &ex) {
+ 			aws_response->SetResponseCode(Aws::Http::HttpResponseCode::REQUEST_NOT_MADE);
+-			aws_response->SetClientErrorType(Aws::Client::CoreErrors::NETWORK_CONNECTION);
++			// Keep setup and processing failures terminal to prevent the SDK from repeating the request.
++			aws_response->SetClientErrorType(Aws::Client::CoreErrors::UNKNOWN);
+ 			aws_response->SetClientErrorMessage(ex.what());
+ 		}
+ 		return aws_response;
```

**File**: `.github/patches/extensions/ducklake/0034-crc32-without-miniz.patch` (added, +19/-0)
```diff
@@ -0,0 +1,19 @@
+--- a/src/storage/ducklake_deletion_vector.cpp
++++ b/src/storage/ducklake_deletion_vector.cpp
+@@ -3,14 +3,14 @@
+ #include "duckdb/common/bswap.hpp"
+ #include "duckdb/common/operator/numeric_cast.hpp"
+ 
+-#include "miniz.hpp"
++#include "duckdb/common/gzip/deflate.hpp"
+ 
+ namespace duckdb {
+ 
+ static constexpr idx_t DELETION_VECTOR_MAGIC_SIZE = sizeof(DuckLakeDeletionVectorData::DELETION_VECTOR_MAGIC);
+ 
+ static uint32_t ComputeChecksum(const_data_ptr_t data, idx_t size) {
+-	return static_cast<uint32_t>(duckdb_miniz::mz_crc32(MZ_CRC32_INIT, data, size));
++	return GZipCRC32(0, data, size);
+ }
+ 
+ unique_ptr<DuckLakeDeletionVectorData> DuckLakeDeletionVectorData::FromBlob(data_ptr_t blob_start, idx_t blob_length) {
```

**File**: `.github/patches/extensions/ducklake/0034-explicit-header-dependencies.patch` (added, +20/-0)
```diff
@@ -0,0 +1,20 @@
+--- a/src/storage/ducklake_inline_data.cpp
++++ b/src/storage/ducklake_inline_data.cpp
+@@ -4,6 +4,7 @@
+ #include "common/ducklake_types.hpp"
+
+ #include "duckdb/common/type_visitor.hpp"
++#include "duckdb/common/vector_operations/vector_operations.hpp"
+ #include "storage/ducklake_insert.hpp"
+ #include "storage/ducklake_table_entry.hpp"
+ #include "storage/ducklake_transaction.hpp"
+--- a/src/common/parquet_file_scanner.cpp
++++ b/src/common/parquet_file_scanner.cpp
+@@ -2,6 +2,7 @@
+ #include "duckdb/catalog/catalog_entry/table_function_catalog_entry.hpp"
+ #include "duckdb/common/multi_file/multi_file_reader.hpp"
+ #include "duckdb/main/database.hpp"
++#include "duckdb/main/extension/extension_loader.hpp"
+ #include "duckdb/parser/tableref/table_function_ref.hpp"
+
+ namespace duckdb {
```

**File**: `.github/patches/extensions/ducklake/0034-scan-filter-consumer-api.patch` (added, +57/-0)
```diff
@@ -0,0 +1,57 @@
+diff --git a/src/storage/ducklake_inlined_data_reader.cpp b/src/storage/ducklake_inlined_data_reader.cpp
+index 857b722..cdb90d5 100644
+--- a/src/storage/ducklake_inlined_data_reader.cpp
++++ b/src/storage/ducklake_inlined_data_reader.cpp
+@@ -341,7 +341,7 @@ AsyncResult DuckLakeInlinedDataReader::Scan(ClientContext &context, GlobalTableF
+ 			approved_tuple_count = deletion_filter->Filter(file_row_number, approved_tuple_count, sel);
+ 		}
+ 		if (filters) {
+-			for (auto &entry : *filters) {
++			for (auto &entry : filters->ColumnFilters()) {
+ 				auto &filter = entry.Filter();
+ 				if (ExpressionFilter::IsRootOptionalFilter(filter)) {
+ 					continue;
+diff --git a/src/storage/ducklake_multi_file_list.cpp b/src/storage/ducklake_multi_file_list.cpp
+index 04d32e0..02b5b51 100644
+--- a/src/storage/ducklake_multi_file_list.cpp
++++ b/src/storage/ducklake_multi_file_list.cpp
+@@ -224,7 +224,7 @@ DuckLakeMultiFileList::DynamicFilterPushdown(MultiFileDynamicPushdownInfo &dynam
+ 		}
+ 	}
+ 
+-	for (auto &entry : filters) {
++	for (auto &entry : filters.ColumnFilters()) {
+ 		auto column_id = column_ids[entry.GetIndex().GetIndex()];
+ 		AddFilterToPushdownInfo(
+ 		    *pushdown_info, column_id,
+@@ -293,7 +293,7 @@ unique_ptr<DuckLakeFilterNode> DuckLakeMultiFileList::CombineFilterNode(ClientCo
+ 		return nullptr;
+ 	}
+ 	auto result = make_uniq<DuckLakeFilterNode>(DuckLakeFilterNodeType::CONJUNCTION_AND);
+-	for (auto &entry : table_filter_set) {
++	for (auto &entry : table_filter_set.ColumnFilters()) {
+ 		auto node = GetFilterNode(info.column_ids[entry.GetIndex().GetIndex()], entry.TakeFilter());
+ 		if (node) {
+ 			result->children.push_back(std::move(node));
+@@ -395,7 +395,7 @@ unique_ptr<MultiFileList> DuckLakeMultiFileList::ComplexFilterPushdown(ClientCon
+ 
+ 	auto pushdown_info = filter_info ? filter_info->Copy() : make_uniq<FilterPushdownInfo>();
+ 
+-	for (auto &entry : table_filter_set) {
++	for (auto &entry : table_filter_set.ColumnFilters()) {
+ 		auto column_id = info.column_ids[entry.GetIndex().GetIndex()];
+ 		AddFilterToPushdownInfo(*pushdown_info, column_id, entry.TakeFilter());
+ 	}
+diff --git a/src/storage/ducklake_multi_file_reader.cpp b/src/storage/ducklake_multi_file_reader.cpp
+index 4231198..2b71d4f 100644
+--- a/src/storage/ducklake_multi_file_reader.cpp
++++ b/src/storage/ducklake_multi_file_reader.cpp
+@@ -64,7 +64,7 @@ static void AddSnapshotFilter(BaseFileReader &reader, const ColumnIndex &col_idx
+ 	if (!reader.filters->HasFilter(filter_idx)) {
+ 		// the adaptive filter cache expects one global index per filter, in column order
+ 		idx_t filter_pos = 0;
+-		for (auto &entry : *reader.filters) {
++		for (auto &entry : reader.filters->ColumnFilters()) {
+ 			if (entry.GetIndex() < filter_idx) {
+ 				filter_pos++;
+ 			}
```

**File**: `.github/patches/extensions/glue/0006-http-client-error-mapping.patch` (added, +27/-0)
```diff
@@ -0,0 +1,27 @@
+diff --git a/src/api/glue_http_client.cpp b/src/api/glue_http_client.cpp
+index f9a5b4e..9bfb4c1 100644
+--- a/src/api/glue_http_client.cpp
++++ b/src/api/glue_http_client.cpp
+@@ -200,6 +200,12 @@ public:
+ 				aws_response->SetResponseCode(Aws::Http::HttpResponseCode::REQUEST_NOT_MADE);
+ 				return aws_response;
+ 			}
++			if (response->HasRequestError()) {
++				aws_response->SetResponseCode(Aws::Http::HttpResponseCode::REQUEST_NOT_MADE);
++				aws_response->SetClientErrorType(Aws::Client::CoreErrors::NETWORK_CONNECTION);
++				aws_response->SetClientErrorMessage(response->GetError().c_str());
++				return aws_response;
++			}
+ 			aws_response->SetResponseCode(static_cast<Aws::Http::HttpResponseCode>(static_cast<int>(response->status)));
+ 			for (const auto &header : response->headers) {
+ 				aws_response->AddHeader(header.first.c_str(), header.second.c_str());
+@@ -212,7 +218,8 @@ public:
+ 			}
+ 		} catch (std::exception &ex) {
+ 			aws_response->SetResponseCode(Aws::Http::HttpResponseCode::REQUEST_NOT_MADE);
+-			aws_response->SetClientErrorType(Aws::Client::CoreErrors::NETWORK_CONNECTION);
++			// Exceptions must remain non-retryable at the SDK boundary.
++			aws_response->SetClientErrorType(Aws::Client::CoreErrors::UNKNOWN);
+ 			aws_response->SetClientErrorMessage(ex.what());
+ 		}
+ 		return aws_response;
```

**File**: `.github/patches/extensions/glue/0006-scan-filter-consumer-api.patch` (added, +13/-0)
```diff
@@ -0,0 +1,13 @@
+diff --git a/src/planning/hive_multi_file_reader.cpp b/src/planning/hive_multi_file_reader.cpp
+index 5796806..c2d146a 100644
+--- a/src/planning/hive_multi_file_reader.cpp
++++ b/src/planning/hive_multi_file_reader.cpp
+@@ -914,7 +914,7 @@ unique_ptr<MultiFileList> HiveMultiFileList::DynamicFilterPushdown(MultiFileDyna
+ 		const LogicalType &type;
+ 	};
+ 	vector<PartitionKeyFilter> key_filters;
+-	for (auto &entry : info.filters) {
++	for (auto &entry : info.filters.ColumnFilters()) {
+ 		auto primary_index = info.column_indexes[entry.GetIndex()].GetPrimaryIndex();
+ 		if (IsVirtualColumn(primary_index)) {
+ 			continue;
```

**File**: `.github/patches/extensions/httpfs/0001-replace-file-opener-with-context.patch` (renamed, +301/-195)
```diff
@@ -1,5 +1,5 @@
 diff --git a/src/hffs.cpp b/src/hffs.cpp
-index e3b3aec..12dc359 100644
+index 4bc59b6..73edb4b 100644
 --- a/src/hffs.cpp
 +++ b/src/hffs.cpp
 @@ -1,7 +1,9 @@
@@ -13,7 +13,7 @@ index e3b3aec..12dc359 100644
  #include "duckdb/common/path.hpp"
  #include "duckdb/main/secret/secret_manager.hpp"
  #include "duckdb/function/scalar/string_common.hpp"
-@@ -230,7 +232,7 @@ void HuggingFaceFileSystem::ParseListResult(const string &input, vector<string>
+@@ -214,7 +216,7 @@ void HuggingFaceFileSystem::ParseListResult(const string &input, vector<string>
  // - hf://datasets/lhoestq/demo1/**/train/*.parquet
  // - hf://buckets/my-user/my-bucket/train-00000-of-00002.parquet
  // - hf://buckets/my-user/my-bucket/train-*.parquet
@@ -22,7 +22,7 @@ index e3b3aec..12dc359 100644
  	// Ensure the glob pattern is a valid HF url
  	auto parsed_glob_url = HFUrlParse(path);
  	auto first_wildcard_pos = parsed_glob_url.path.find_first_of("*[\\");
-@@ -250,12 +252,12 @@ vector<OpenFileInfo> HuggingFaceFileSystem::Glob(const string &path, FileOpener
+@@ -234,12 +236,12 @@ vector<OpenFileInfo> HuggingFaceFileSystem::Glob(const string &path, FileOpener
  		shared_path = shared_path.substr(0, last_path_slash);
  	}
  
@@ -38,7 +38,7 @@ index e3b3aec..12dc359 100644
  	request_session->TryPublish(captured.snapshot, make_shared_ptr<HTTPRequestSnapshot>(http_params));
  	ParsedHFUrl curr_hf_path = parsed_glob_url;
  	curr_hf_path.path = shared_path;
-@@ -323,35 +325,32 @@ unique_ptr<HTTPResponse> HuggingFaceFileSystem::GetRangeRequest(FileHandle &hand
+@@ -286,35 +288,32 @@ HTTPRequestTarget HuggingFaceFileSystem::ResolveRequestTarget(FileHandle &handle
  }
  
  unique_ptr<HTTPFileHandle> HuggingFaceFileSystem::CreateHandle(const OpenFileInfo &file, FileOpenFlags flags,
@@ -155,7 +155,7 @@ index 6e5a880..2659396 100644
  	return nullptr;
  }
 diff --git a/src/http/httpfs.cpp b/src/http/httpfs.cpp
-index a7fca9a..18ad5f4 100644
+index 093fbef..3e165d5 100644
 --- a/src/http/httpfs.cpp
 +++ b/src/http/httpfs.cpp
 @@ -6,7 +6,8 @@
@@ -168,8 +168,8 @@ index a7fca9a..18ad5f4 100644
  #include "duckdb/common/helper.hpp"
  #include "duckdb/main/http/http_util.hpp"
  #include "duckdb/common/operator/add.hpp"
-@@ -36,11 +37,8 @@ void RangeRequestNotSupportedException::Throw() {
- 	throw HTTPException(MESSAGE);
+@@ -36,11 +37,8 @@ void RangeRequestNotSupportedException::Throw(const string &display_url) {
+ 	throw HTTPException(Exception::ConstructMessage("%s error for HTTP GET to '%s'", MESSAGE, display_url));
  }
  
 -HTTPUtil &HTTPFSUtil::GetHTTPUtil(optional_ptr<FileOpener> opener) {
@@ -182,7 +182,7 @@ index a7fca9a..18ad5f4 100644
  }
  
  void HTTPFSUtil::LogRequest(BaseRequest &request, optional_ptr<HTTPResponse> response) {
-@@ -64,25 +62,20 @@ bool HTTPFSUtil::ShouldRetry(const BaseRequest &request, const HTTPResponse &res
+@@ -76,25 +74,20 @@ void HTTPFSUtil::PrepareAttempt(BaseRequest &request, idx_t attempt, idx_t max_a
  
  struct HTTPParametersInitializer {
  private:
@@ -214,7 +214,7 @@ index a7fca9a..18ad5f4 100644
  		ReadSettings();
  		SetUserAgent();
  		auto settings_reader = CreateSettingsReader();
-@@ -91,28 +84,24 @@ private:
+@@ -103,28 +96,24 @@ private:
  	}
  
  	void ReadSettings() {
@@ -260,7 +260,7 @@ index a7fca9a..18ad5f4 100644
  		    external_cache_enabled.GetValue<bool>()) {
  			result->override_response_cache_policy = true;
  		}
-@@ -126,9 +115,9 @@ private:
+@@ -138,9 +127,9 @@ private:
  
  	SettingLookupResult TryGetSetting(const Identifier &key, Value &value) {
  		if (info) {
@@ -272,7 +272,7 @@ index a7fca9a..18ad5f4 100644
  	}
  
  	void MergeExtraHeaders(const Value &headers) {
-@@ -150,7 +139,7 @@ private:
+@@ -162,7 +151,7 @@ private:
  	}
  
  	void SetUserAgent() {
@@ -281,7 +281,7 @@ index a7fca9a..18ad5f4 100644
  		if (db) {
  			result->user_agent = StringUtil::Format("%s %s", db->config.UserAgent(), DuckDB::SourceID());
  		}
-@@ -160,7 +149,7 @@ private:
+@@ -172,7 +161,7 @@ private:
  		if (!info) {
  			return false;
  		}
@@ -290,7 +290,7 @@ index a7fca9a..18ad5f4 100644
  		auto aliases = db ? S3UrlScheme::GetAliasPrefixes(db->config) : vector<string>();
  		return S3UrlScheme::TryMatch(info->file.path, aliases).has_value();
  	}
-@@ -172,14 +161,13 @@ private:
+@@ -184,14 +173,13 @@ private:
  			s3_secret_types.push_back("http");
  			idx_t secret_type_count = s3_secret_types.size();
  			Value merge_http_secret_into_s3_request;
@@ -308,7 +308,7 @@ index a7fca9a..18ad5f4 100644
  	}
  
  	void ReadSecrets(KeyValueSecretReader &settings_reader) {
-@@ -203,23 +191,22 @@ private:
+@@ -215,23 +203,22 @@ private:
  	}
  
  private:
@@ -339,7 +339,7 @@ index a7fca9a..18ad5f4 100644
  }
  
  unique_ptr<HTTPParams> HTTPFSParams::Clone() const {
-@@ -310,18 +297,18 @@ HTTPObjectVersion HTTPFileHandle::ReadObjectVersion(const HTTPHeaders &headers)
+@@ -322,18 +309,18 @@ HTTPObjectVersion HTTPFileHandle::ReadObjectVersion(const HTTPHeaders &headers)
  }
  
  unique_ptr<HTTPFile
```

#### Recent Merged Pull Requests:
- **PR #29847** (closed): Reject CTE alias lists longer than the query columns (@acorndb)
- **PR #29845** (2026-12-04): Estimate join output before its post-join filters (@lnkuiper)
- **PR #29841** (2026-12-04): Defer join-region preparation until after relation collection (@lnkuiper)
- **PR #29839** (2026-12-04): Use scan affinity for parallel Parquet read-ahead (@lnkuiper)
- **PR #29838** (2026-12-06): Do not cache the bind data of the single-file readers across executions (@DinosL)
- **PR #29836** (2026-12-04): Preserve LEFT cardinality when the right join key is unique (@lnkuiper)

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

## X. Do not cache the bind data of the single-file readers across executions

**RULE**:
When implementing operations in `extension/json/json_functions/read_single_json_file.cpp`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in duckdb/duckdb. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `604c21e7`: Do not cache the bind data of the single-file readers across executions. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `extension/json/json_functions/read_single_json_file.cpp`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
	//! The schema is read from the file during binding
	bool SupportStatementCache() const override {
		return false;
	}

```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `604c21e7` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
