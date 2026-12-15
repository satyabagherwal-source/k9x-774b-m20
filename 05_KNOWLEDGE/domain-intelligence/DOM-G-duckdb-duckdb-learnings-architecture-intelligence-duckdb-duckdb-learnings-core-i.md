# Domain G — Architecture Intelligence: Architecture Intelligence: duckdb-duckdb-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "duckdb-duckdb-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-15T10:14:47.827Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-duckdb-duckdb-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [duckdb-duckdb-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-15T10:14:47.827Z`  
> **Learning ID**: `LEARN-EVO-duckdb-duckdb-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), H (Technical Construction Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), F (Design Intelligence), L (Deployment & Operations Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 80%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from duckdb-duckdb-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/duckdb-duckdb-learnings.md`  
> **Source**: github ([https://github.com/duckdb/duckdb](https://github.com/duckdb/duckdb))  
> **Source Version**: `4c173439`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-15T10:10:17.844Z  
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
> **Harvest Timestamp**: 2026-12-15T10:10:17.671Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `duckdb/duckdb`
- **Description**: DuckDB is a high-performance analytical database system
- **Primary Language / Ecosystem**: C++
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 43965 stars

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
- **Issue #30388** (2026-12-15): **Honor collations in DISTINCT window aggregates**
  *Symptoms*: ## Summary  `list(DISTINCT s) OVER ()` returned two values for `'A'` and `'a'` under `COLLATE NOCASE`, while the grouped aggregate returned one. Windowed DISTINCT now compares collation keys and keeps the original value in the result. The self-join rewrite keeps these aggregates in the window executor when they need separate comparison keys.  Fixes #30322.  ## Verification  The regression failed before the fix and passed after rebuilding on Windows. Ten targeted SQL test suites passed, including the window DISTINCT, streaming, collation, and self-join tests. Local verification used base commit `bdceff3c`. 

- **Issue #30386** (2026-12-15): **Fix #28551: Avoid unnecessary collation copy on uncollated nested types in min/max**
  *Symptoms*: Fixes #28551 (rebased follow-up to #28554, which was closed by the stale bot, updated for the `CollationType` signature in `MinMaxUsesCollation`).  ### Problem `MinMaxUsesCollation` in `src/function/aggregate/distributive/minmax.cpp` unconditionally returned `true` for all `STRUCT`, `LIST`, and `ARRAY` types regardless of whether their child types actually use collation. As a result, `BindMinMax` and `MinMaxNBind` called `arguments[0]->Copy()` even on uncollated nested expressions containing a subquery (e.g., `SELECT min((SELECT [1]))` or `SELECT max((SELECT {'k': x}))`), throwing `INTERNAL Error: Cannot copy BoundSubqueryExpression`.  ### Solution - Make `MinMaxUsesCollation` recursively inspect child types of unaliased `STRUCT`, `TUPLE`, `LIST`, and `ARRAY` types (preserving `CollationType` propagation) so uncollated nested types return `false` without cloning the bound argument. - Add regression tests in `test/sql/aggregate/aggregates/test_minmax_subquery_collation.test`.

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

### Incident Patch 1: `8d5ba44c` (2026-12-14)
**Commit Message**: Avoid rebuilding incoming dependencies in DependencyManager::AlterObject on in-place ALTER (#30269)

Hi team, in the current implementation,
[`DependencyManager::AlterObject`](https://github.com/duckdb/duckdb/blob/3b0e3274be8ab4a2d651664a90259d6ec9644765/src/catalog/dependency_manager.cpp#L738-L837)
treats every `ALTER` like a rename, unconditionally scanning and
rebuilding all incoming dependent edges even when the object's identity
(`old_info == new_info`) has not changed. This makes in-place `ALTER`s
(e.g., `COMMENT ON`, `SET DEFAULT`, `ADD COLUMN`) $O(D)$ in the number
of dependents, and turns creating or dropping $N$ foreign-key child
tables on the same parent into $O(N^2)$ catalog work.

In this PR, we add a fast path for in-place alters (`old_info ==
new_info`): we skip `ScanDependents` when dependents are allowed, return
in $O(1)$ if outgoing dependencies are unchanged, and otherwise replace
only outgoing non-ownership edges while leaving incoming and `OWNED BY`
edges untouched.

Background

**Before (`main`, `3b0e3274be8`)**

```
DependencyManager::AlterObject(old_obj, new_obj, alter_info)   [old_info == new_info, D incoming dependents]
  -> ScanDependents(old_info)       

**File**: `src/catalog/dependency_manager.cpp` (modified, +62/-55)
```diff
@@ -735,6 +735,26 @@ void DependencyManager::ReorderEntries(catalog_entry_vector_t &entries, CatalogT
 	entries = reordered;
 }
 
+// Returns whether this alter is permitted when other catalog entries depend on the target object.
+static bool AlterAllowsDependents(const AlterInfo &alter_info) {
+	switch (alter_info.type) {
+	case AlterType::ALTER_TABLE:
+		switch (alter_info.Cast<AlterTableInfo>().alter_table_type) {
+		case AlterTableType::FOREIGN_KEY_CONSTRAINT:
+		case AlterTableType::ADD_COLUMN:
+		case AlterTableType::SET_DEFAULT:
+			return true;
+		default:
+			return false;
+		}
+	case AlterType::SET_COLUMN_COMMENT:
+	case AlterType::SET_COMMENT:
+		return true;
+	default:
+		return false;
+	}
+}
+
 void DependencyManager::AlterObject(CatalogTransaction transaction, CatalogEntry &old_obj, CatalogEntry &new_obj,
                                     AlterInfo &alter_info) {
 	if (IsSystemEntry(new_obj)) {
@@ -745,64 +765,55 @@ void DependencyManager::AlterObject(CatalogTransaction transaction, CatalogEntry
 
 	const auto old_info = GetLookupProperties(old_obj);
 	const auto new_info = GetLookupProperties(new_obj);
+	const bool identity_changed = !(old_info == new_info);
+	const bool allows_dependents = AlterAllowsDependents(alter_info);
 
 	vector<DependencyInfo> dependencies;
-	// Other entries that depend on us
-	ScanDependents(transaction, old_info, [&](DependencyEntry &dep) {
-		// It makes no sense to have a schema depend on anything
-		D_ASSERT(dep.EntryInfo().type != CatalogType::SCHEMA_ENTRY);
-
-		bool disallow_alter = true;
-		switch (alter_info.type) {
-		case AlterType::ALTER_TABLE: {
-			auto &alter_table = alter_info.Cast<AlterTableInfo>();
-			switch (alter_table.alter_table_type) {
-			case AlterTableType::FOREIGN_KEY_CONSTRAINT: {
-				// These alters are made as part of a CREATE or DROP table statement when a foreign key column is
-				// present either adding or removing a reference to the referenced primary key table
-				disallow_alter = false;
-				break;
-			}
-			case AlterTableType::ADD_COLUMN:
-			case AlterTableType::SET_DEFAULT: {
-				disallow_alter = false;
-				break;
-			}
-			default:
-				break;
-			}
-			break;
-		}
-		case AlterType::SET_COLUMN_COMMENT:
-		case AlterType::SET_COMMENT: {
-			disallow_alter = false;
-			break;
-		}
-		default:
-			break;
-		}
+	if (identity_changed || !allows_dependents) {
+		const bool renames_owning_table =
+		    alter_info.type == AlterType::ALTER_TABLE &&
+		    alter_info.Cast<AlterTableInfo>().alter_table_type == AlterTableType::RENAME_TABLE;
+		// Other entries that depend on us
+		ScanDependents(transaction, old_info, [&](DependencyEntry &dep) {
+			// It makes no sense to have a schema depend on anything
+			D_ASSERT(dep.EntryInfo().type != CatalogType::SCHEMA_ENTRY);
 
-		bool renames_owning_table = alter_info.type == AlterType::ALTER_TABLE &&
-		                            alter_info.Cast<AlterTableInfo>().alter_table_type == AlterTableType::RENAME_TABLE;
-		if (dep.EntryInfo().type == CatalogType::TRIGGER_ENTRY && !dep.Dependent().flags.IsAlterBlocking() &&
-		    !renames_owning_table) {
 			// a trigger does not prevent altering the table it is defined on unless its body reads from it too
 			// or the table is being renamed (its stored identity is keyed on the table's name)
-			disallow_alter = false;
-		}
-		if (disallow_alter) {
-			throw DependencyException("Cannot alter entry %s because there are entries that "
-			                          "depend on it.",
-			                          old_obj.name);
-		}
+			const bool exempt_trigger = dep.EntryInfo().type == CatalogType::TRIGGER_ENTRY &&
+			                            !dep.Dependent().flags.IsAlterBlocking() && !renames_owning_table;
+			if (!allows_dependents && !exempt_trigger) {
+				throw DependencyException("Cannot alter entry %s because there are entries that "
+				                          "depend on it.",
+				                          old_obj.name);
+			}
+			if (identity_changed) {
+				auto dep_info = DependencyInfo::FromDependent(dep);
+				dep_info.subject.entry = new_info;
+				dependencies.emplace_back(dep_info);
+			}
+		});
+	}
 
-		auto dep_info = DependencyInfo::FromDependent(dep);
-		dep_info.subject.entry = new_info;
-		dependencies.emplace_back(dep_info);
-	});
+	bool has_new_dependencies = alter_info.new_dependencies.get();
+	if (!identity_changed) {
+		if (has_new_dependencies) {
+			// Only outgoing non-ownership dependencies changed; keep incoming and ownership edges intact
+			vector<DependencyInfo> to_remove;
+			ScanSubjects(transaction, old_info, [&](DependencyEntry &dep) {
+				if (!dep.Subject().flags.IsOwnership()) {
+					to_remove.push_back(DependencyInfo::FromSubject(dep));
+				}
+			});
+			for (auto &dep : to_remove) {
+				RemoveDependency(transaction, dep);
+			}
+			CreateDependencies(transaction, new_obj, *alter_info.new_dependencies);
+		}
+		return;
+	}
 
 	// Keep old dependencies
-	bool has_new_dependencies = alte
```

**File**: `test/sql/catalog/dependencies/alter_in_place_preserves_dependencies.test` (added, +212/-0)
```diff
@@ -0,0 +1,212 @@
+# name: test/sql/catalog/dependencies/alter_in_place_preserves_dependencies.test
+# description: In-place ALTERs preserve incoming dependencies while updating outgoing dependencies
+# group: [dependencies]
+
+require skip_reload
+
+statement ok
+SET enable_view_dependencies = true;
+
+statement ok
+CREATE SCHEMA s;
+
+statement ok
+CREATE SEQUENCE s.seq1;
+
+statement ok
+CREATE SEQUENCE s.seq2;
+
+statement ok
+CREATE SEQUENCE s.seq3;
+
+statement ok
+CREATE TABLE s.parent (id INTEGER PRIMARY KEY, v INTEGER DEFAULT nextval('s.seq1'));
+
+statement ok
+CREATE TABLE s.c1 (pid INTEGER, FOREIGN KEY (pid) REFERENCES s.parent(id));
+
+statement ok
+CREATE TABLE s.c2 (pid INTEGER, FOREIGN KEY (pid) REFERENCES s.parent(id));
+
+statement ok
+CREATE VIEW s.v AS SELECT id, v FROM s.parent;
+
+# COMMENT ON TABLE (no new_dependencies) and COMMENT ON COLUMN (new_dependencies) preserve all edges
+statement ok
+COMMENT ON TABLE s.parent IS 'parent table';
+
+statement ok
+COMMENT ON COLUMN s.parent.v IS 'value column';
+
+statement error
+ALTER TABLE s.parent RENAME TO parent_renamed;
+----
+Dependency Error: Cannot alter entry "parent" because there are entries that depend on it.
+
+statement error
+DROP SEQUENCE s.seq1;
+----
+Cannot drop entry "seq1" because there are entries that depend on it.
+
+# SET DEFAULT, ADD COLUMN, and FK create/drop update outgoing edges without disturbing incoming edges
+statement ok
+ALTER TABLE s.parent ALTER COLUMN v SET DEFAULT nextval('s.seq2');
+
+statement ok
+DROP SEQUENCE s.seq1;
+
+statement ok
+ALTER TABLE s.parent ADD COLUMN extra INTEGER DEFAULT nextval('s.seq3');
+
+statement ok
+CREATE TABLE s.c3 (pid INTEGER, FOREIGN KEY (pid) REFERENCES s.parent(id));
+
+statement ok
+DROP TABLE s.c1;
+
+# Rolling back an in-place ALTER restores removed outgoing edges and keeps incoming edges
+statement ok
+BEGIN TRANSACTION;
+
+statement ok
+ALTER TABLE s.parent ALTER COLUMN v DROP DEFAULT;
+
+statement ok
+DROP SEQUENCE s.seq2;
+
+statement ok
+ROLLBACK;
+
+statement error
+DROP SEQUENCE s.seq2;
+----
+Cannot drop entry "seq2" because there are entries that depend on it.
+
+statement error
+DROP SEQUENCE s.seq3;
+----
+Cannot drop entry "seq3" because there are entries that depend on it.
+
+# Dropping FK children leaves the view dependency blocking DROP and RENAME
+statement ok
+DROP TABLE s.c2;
+
+statement ok
+DROP TABLE s.c3;
+
+statement error
+DROP TABLE s.parent;
+----
+Dependency Error: Cannot drop entry "parent" because there are entries that depend on it.
+
+statement error
+ALTER TABLE s.parent RENAME TO parent_renamed;
+----
+Dependency Error: Cannot alter entry "parent" because there are entries that depend on it.
+
+# Once all dependents are dropped, RENAME TABLE re-links outgoing dependencies to the new name
+statement ok
+DROP VIEW s.v;
+
+statement ok
+ALTER TABLE s.parent RENAME TO parent_renamed;
+
+statement error
+DROP SEQUENCE s.seq2;
+----
+table "parent_renamed" depends on sequence "seq2".
+
+statement error
+DROP SEQUENCE s.seq3;
+----
+table "parent_renamed" depends on sequence "seq3".
+
+statement error
+DROP SCHEMA s;
+----
+Cannot drop entry "s" because there are entries that depend on it.
+
+statement ok
+DROP TABLE s.parent_renamed;
+
+statement ok
+DROP SEQUENCE s.seq2;
+
+statement ok
+DROP SEQUENCE s.seq3;
+
+statement ok
+DROP SCHEMA s;
+
+# Concurrent in-place ALTER does not conflict with dropping a dependent view
+statement ok
+CREATE TABLE conc_t (i INTEGER);
+
+statement ok
+CREATE VIEW conc_v AS SELECT i FROM conc_t;
+
+statement ok con1
+BEGIN;
+
+statement ok con2
+BEGIN;
+
+statement ok con1
+COMMENT ON TABLE conc_t IS 'x';
+
+statement ok con2
+DROP VIEW conc_v;
+
+statement ok con1
+COMMIT;
+
+statement ok con2
+COMMIT;
+
+statement ok
+DROP TABLE conc_t;
+
+# Concurrent in-place ALTER with outgoing-edge replacement does not conflict with dropping a dependent view
+statement ok
+CREATE SEQUENCE conc_old_seq;
+
+statement ok
+CREATE SEQUENCE conc_new_seq;
+
+statement ok
+CREATE TABLE conc_t2 (i INTEGER DEFAULT nextval('conc_old_seq'));
+
+statement ok
+CREATE VIEW conc_v2 AS SELECT i FROM conc_t2;
+
+statement ok con1
+BEGIN;
+
+statement ok con2
+BEGIN;
+
+statement ok con1
+ALTER TABLE conc_t2 ALTER COLUMN i SET DEFAULT nextval('conc_new_seq');
+
+statement ok con2
+DROP VIEW conc_v2;
+
+statement ok con1
+COMMIT;
+
+statement ok con2
+COMMIT;
+
+statement ok
+DROP SEQUENCE conc_old_seq;
+
+statement error
+DROP SEQUENCE conc_new_seq;
+----
+table "conc_t2" depends on sequence "conc_new_seq".
+
+statement ok
+DROP TABLE conc_t2;
+
+statement ok
+DROP SEQUENCE conc_new_seq;
```

**File**: `test/sql/catalog/dependencies/test_alter_dependency_ownership.test` (modified, +49/-0)
```diff
@@ -536,3 +536,52 @@ statement error
 SELECT nextval('sequence4');
 ----
 Catalog Error: Sequence with name sequence4 does not exist!
+
+##TEST: In-place ALTERs preserve ownership and incoming edges while updating outgoing dependencies
+statement ok
+CREATE SEQUENCE sequence1;
+
+statement ok
+CREATE SEQUENCE sequence2;
+
+statement ok
+CREATE TABLE tablename (id integer PRIMARY KEY, colname integer DEFAULT nextval('sequence2'));
+
+statement ok
+ALTER SEQUENCE sequence1 OWNED BY tablename;
+
+statement ok
+CREATE TABLE child_table (pid integer, FOREIGN KEY (pid) REFERENCES tablename(id));
+
+statement ok
+COMMENT ON TABLE tablename IS 'owned table';
+
+statement ok
+COMMENT ON COLUMN tablename.colname IS 'owned col';
+
+statement ok
+ALTER TABLE tablename ALTER COLUMN colname DROP DEFAULT;
+
+statement ok
+DROP SEQUENCE sequence2;
+
+statement error
+DROP SEQUENCE sequence1;
+----
+table "tablename" depends on sequence "sequence1".
+
+statement error
+ALTER TABLE tablename RENAME TO other_tablename;
+----
+Cannot alter entry "tablename" because there are entries that depend on it.
+
+statement ok
+DROP TABLE child_table;
+
+statement ok
+DROP TABLE tablename;
+
+statement error
+SELECT nextval('sequence1');
+----
+Catalog Error: Sequence with name sequence1 does not exist!
```

---

### Incident Patch 2: `4c173439` (2026-12-15)
**Commit Message**: Upgrade ccache and fix regression cleanup (#30363)

Upgrade ccache-action from v1.2.22 to v1.2.28 and remove the Windows
unzip shim. The new release includes
https://github.com/hendrikmuhs/ccache-action/pull/488, which extracts
Windows packages with the built-in `tar.exe`, handling Git for Windows
installations that no longer ship `unzip`.

The regression job runs a copy of the ccache wrapper from
`.cache/actions`, keeping its definition stable when the workspace
switches to the base revision. This prevents post-job cleanup from
reloading a different composite step layout.

Validation: actionlint passed. A checkout reproduction using the exact
failing PR/base revisions confirmed the copied action survives `make
clean` and the base checkout unchanged, while the base source tree stays
clean.

**File**: `.github/actions/ccache-action/action.yml` (modified, +1/-26)
```diff
@@ -27,36 +27,11 @@ runs:
          fi
          echo "key=duckdb-${release_line}-${CACHE_KEY}" >> "$GITHUB_OUTPUT"
 
-     # ccache-action extracts its Windows binary with `unzip`, which Git for Windows 2.56.1 no longer ships
-     # (hendrikmuhs/ccache-action#487); provide one backed by the bsdtar that ships with Windows.
-     - name: Provide unzip on Windows
-       if: ${{ github.workflow != 'NightlyTests' && runner.os == 'Windows' }}
-       shell: bash
-       run: |
-         set -euo pipefail
-         if command -v unzip >/dev/null 2>&1; then
-           exit 0
-         fi
-         shim_dir="$RUNNER_TEMP/unzip-shim"
-         mkdir -p "$shim_dir"
-         cat > "$shim_dir/unzip" <<'EOF'
-         #!/bin/sh
-         set -e
-         if [ "$#" -ne 3 ] || [ "$2" != "-d" ]; then
-           echo "unzip shim: only 'unzip ARCHIVE -d DIR' is supported, got: $*" >&2
-           exit 2
-         fi
-         mkdir -p "$3"
-         exec "$(cygpath -u "${SYSTEMROOT:-C:/Windows}")/System32/tar.exe" -xf "$1" -C "$3"
-         EOF
-         chmod +x "$shim_dir/unzip"
-         echo "$shim_dir" >> "$GITHUB_PATH"
-
      # Without ccache on PATH, CMake finds no compiler launcher and the build runs uncached
      - name: Setup Ccache
        if: ${{ github.workflow != 'NightlyTests' }}
        continue-on-error: true
-       uses: hendrikmuhs/ccache-action@v1.2.22
+       uses: hendrikmuhs/ccache-action@v1.2.28
        with:
          key: ${{ steps.cache-key.outputs.key }}
          restore-keys: ${{ steps.cache-key.outputs.key }}
```

**File**: `.github/workflows/Regression.yml` (modified, +7/-1)
```diff
@@ -59,7 +59,13 @@ jobs:
           fetch_depth: 0
           ref: ${{ env.GIT_REF }}
 
-      - uses: ./.github/actions/ccache-action
+      # Keep the action definition stable across the base checkout for post-job cleanup.
+      - name: Copy ccache action
+        run: |
+          mkdir -p .cache/actions
+          cp -R .github/actions/ccache-action .cache/actions/
+
+      - uses: ./.cache/actions/ccache-action
 
       - name: Build current release
         if: ${{ inputs.build_current_release }}
```

---

### Incident Patch 3: `fccbedd5` (2026-12-15)
**Commit Message**: Return singleton non-NULL dictionary matches as constants in Parquet and native scans (#30361)

Both Parquet and native DICT_FSST scans evaluate cacheable predicates
over dictionary entries. When a pure predicate selects exactly one
non-NULL entry, every surviving row has the same value. Publish that
value as a constant, keeping the selection in input-row coordinates
until the scan compacts its output. The validity check happens once when
the cache is built. NULL matches keep their dictionary representation.
Adaptive predicates and multiple matching entries follow the dictionary
path.

Plain native dictionaries can borrow out-of-line string bytes from their
storage block. Attach a block pin to the dictionary when those bytes can
be referenced by a result. The pin is shared through the existing
string-heap ownership mechanism and released with the final reference.

On Graviton3, Clang 15 Release, one thread, warm TPC-H SF1, `WHERE
l_returnflag='N'`, elapsed time for `sum(length(l_returnflag))` changed
by -35.5% on native storage, -23.8% on uncompressed Parquet v1, and
-24.5% on uncompressed Parquet v2. For `any_value(l_returnflag)` the
changes were -10.4%, -6.7% and -7.3%. The spars

**File**: `benchmark/parquet/dictionary_filter_single_match.benchmark` (added, +15/-0)
```diff
@@ -0,0 +1,15 @@
+# name: benchmark/parquet/dictionary_filter_single_match.benchmark
+# description: Aggregate a filtered string with one matching Parquet dictionary entry
+# group: [parquet]
+
+require parquet
+
+load
+COPY (SELECT CASE WHEN i % 2 = 0 THEN 'retained' ELSE 'other' END AS flag FROM range(4000000) t(i))
+TO '${BENCHMARK_DIR}/dictionary_filter_single_match.parquet' (FORMAT parquet, COMPRESSION uncompressed);
+
+run
+SELECT sum(length(flag)) FROM '${BENCHMARK_DIR}/dictionary_filter_single_match.parquet' WHERE flag = 'retained';
+
+result I
+16000000
```

**File**: `extension/parquet/decoder/dictionary_decoder.cpp` (modified, +9/-6)
```diff
@@ -115,7 +115,7 @@ idx_t DictionaryDecoder::GetValidValues(uint8_t *defines, idx_t read_count, idx_
 	return valid_count;
 }
 
-idx_t DictionaryDecoder::Read(uint8_t *defines, idx_t read_count, Vector &result, idx_t result_offset) {
+idx_t DictionaryDecoder::ReadIndices(uint8_t *defines, idx_t read_count, idx_t result_offset) {
 	if (!dictionary) {
 		throw std::runtime_error("Parquet file is likely corrupted, missing dictionary");
 	}
@@ -141,6 +141,11 @@ idx_t DictionaryDecoder::Read(uint8_t *defines, idx_t read_count, Vector &result
 #ifdef DEBUG
 	dictionary_selection_vector.Verify(read_count, dictionary_size + can_have_nulls);
 #endif
+	return valid_count;
+}
+
+idx_t DictionaryDecoder::Read(uint8_t *defines, idx_t read_count, Vector &result, idx_t result_offset) {
+	auto valid_count = ReadIndices(defines, read_count, result_offset);
 	if (result_offset == 0) {
 		result.Dictionary(dictionary, dictionary_selection_vector, read_count);
 		D_ASSERT(result.GetVectorType() == VectorType::DICTIONARY_VECTOR);
@@ -195,12 +200,10 @@ bool DictionaryDecoder::HasFilter(TableFilterState &state) {
 
 void DictionaryDecoder::Filter(uint8_t *defines, const idx_t read_count, Vector &result, SelectionVector &sel,
                                idx_t &approved_tuple_count) {
-	if (!dictionary) {
-		throw std::runtime_error("Parquet file is likely corrupted, missing dictionary");
-	}
+	ReadIndices(defines, read_count, 0);
 	D_ASSERT(filter_cache);
-	Read(defines, read_count, result, 0);
-	filter_cache->Filter(dictionary_selection_vector, sel, approved_tuple_count);
+	filter_cache->FilterDictionary(dictionary, dictionary_selection_vector, read_count, result, sel,
+	                               approved_tuple_count);
 }
 
 } // namespace duckdb
```

**File**: `extension/parquet/include/decoder/dictionary_decoder.hpp` (modified, +1/-0)
```diff
@@ -50,6 +50,7 @@ class DictionaryDecoder {
 
 private:
 	void CreateFilterCache(TableFilterState &state);
+	idx_t ReadIndices(uint8_t *defines, idx_t read_count, idx_t result_offset);
 	idx_t GetValidValues(uint8_t *defines, idx_t read_count, idx_t result_offset);
 	void ConvertDictToSelVec(uint32_t *offsets, const SelectionVector &rows, idx_t count);
 
```

**File**: `src/include/duckdb/planner/table_filter_state.hpp` (modified, +7/-0)
```diff
@@ -12,6 +12,7 @@
 #include "duckdb/execution/expression_executor.hpp"
 #include "duckdb/common/shared_ptr.hpp"
 #include "duckdb/common/optional.hpp"
+#include "duckdb/common/optional_idx.hpp"
 
 namespace duckdb {
 
@@ -29,6 +30,10 @@ class TableFilterCache {
 
 	bool IsValidFor(const TableFilterState &state) const;
 	void Filter(const SelectionVector &value_indices, SelectionVector &sel, idx_t &count);
+	//! Apply a cache built on dictionary->data. On a nonempty result, sel indexes the original input rows.
+	//! Only those positions may be read. With zero surviving rows, result is untouched.
+	void FilterDictionary(const buffer_ptr<DictionaryEntry> &dictionary, const SelectionVector &value_indices,
+	                      idx_t input_row_count, Vector &result, SelectionVector &sel, idx_t &selected_count);
 	void FilterConstant(idx_t value_index, idx_t &count);
 	//! Selection indexes runs; row_counts supplies the logical row weight of each run.
 	void FilterRuns(const SelectionVector &value_indices, array_ptr<const idx_t> row_counts, SelectionVector &sel,
@@ -56,6 +61,8 @@ class TableFilterCache {
 
 private:
 	friend struct TableFilterState;
+	//! Set only when an immutable predicate selects exactly one dictionary entry and that entry is non-NULL.
+	optional_idx single_matching_value_index;
 	shared_ptr<TableFilterCacheIdentity> identity;
 };
 
```

**File**: `src/planner/table_filter_state.cpp` (modified, +25/-0)
```diff
@@ -130,6 +130,24 @@ void TableFilterCache::Filter(const SelectionVector &values, SelectionVector &se
 	FilterInternal(values, sel, count);
 }
 
+void TableFilterCache::FilterDictionary(const buffer_ptr<DictionaryEntry> &dictionary,
+                                        const SelectionVector &value_indices, idx_t input_row_count, Vector &result,
+                                        SelectionVector &sel, idx_t &selected_count) {
+	D_ASSERT(selected_count <= input_row_count);
+	D_ASSERT(result.GetType() == dictionary->data.GetType());
+	Filter(value_indices, sel, selected_count);
+	if (selected_count == 0) {
+		return;
+	}
+	if (single_matching_value_index.IsValid()) {
+		auto &values = dictionary->data;
+		ConstantVector::Reference(result, count_t(input_row_count), values, single_matching_value_index.GetIndex(),
+		                          values.size());
+	} else {
+		result.Dictionary(dictionary, value_indices, input_row_count);
+	}
+}
+
 void TableFilterCache::FilterConstant(idx_t value_index, idx_t &count) {
 	if (identity && !identity->valid) {
 		throw InternalException("Filter cache outlived its filter state");
@@ -158,6 +176,13 @@ unique_ptr<TableFilterCache> TableFilterState::CreateCache(Vector &values, idx_t
 		auto selected_count = count;
 		ColumnSegment::FilterSelection(selected, values, *this, count, selected_count);
 		result = make_uniq<BooleanFilterCache>(selected, selected_count, count);
+		// Both storage readers supply flat dictionary entries. A NULL match has no value payload to propagate.
+		if (selected_count == 1 && values.GetVectorType() == VectorType::FLAT_VECTOR) {
+			auto index = selected.get_index(0);
+			if (!FlatVector::IsNull(values, index)) {
+				result->single_matching_value_index = index;
+			}
+		}
 	} else {
 		result = state.fast_executor->CreateCache(values, count);
 	}
```

**File**: `src/storage/compression/dict_fsst.cpp` (modified, +2/-2)
```diff
@@ -236,8 +236,8 @@ static void DictFSSTFilter(ColumnSegment &segment, ColumnScanState &state, idx_t
 			    filter_state.CreateCache(scan_state.dictionary->data, scan_state.layout.dict_count);
 		}
 		const auto &dict_sel = scan_state.GetSelVec(start, vector_count);
-		scan_state.filter_cache->Filter(dict_sel, sel, sel_count);
-		result.Dictionary(scan_state.dictionary, dict_sel, vector_count);
+		scan_state.filter_cache->FilterDictionary(scan_state.dictionary, dict_sel, vector_count, result, sel,
+		                                          sel_count);
 		return;
 	}
 	// fallback: scan + filter
```

**File**: `src/storage/compression/dict_fsst/decompression.cpp` (modified, +6/-0)
```diff
@@ -4,6 +4,7 @@
 #include "duckdb/common/vector/dictionary_vector.hpp"
 #include "duckdb/common/vector/flat_vector.hpp"
 #include "duckdb/common/vector/string_vector.hpp"
+#include "duckdb/storage/buffer_manager.hpp"
 #include "duckdb/storage/table/column_segment.hpp"
 #include "fsst.h"
 
@@ -245,6 +246,11 @@ bool CompressedStringScanState::EnsureDictionary() {
 	LoadStringLengths();
 	dictionary = DictionaryVector::CreateReusableDictionary(segment.GetType(), layout.dict_count);
 	auto &dict_data = dictionary->data;
+	if (layout.mode == DictFSSTMode::DICTIONARY && !all_values_inlined) {
+		// Out-of-line plain strings borrow bytes from the block, and the dictionary can outlive this scan.
+		auto &buffer_manager = BufferManager::GetBufferManager(segment.GetDatabase());
+		StringVector::AddHandle(dict_data, buffer_manager.Pin(segment.GetBlockHandle()));
+	}
 	auto dict_child_data = FlatVector::GetDataMutable<string_t>(dict_data);
 	auto &validity = FlatVector::ValidityMutable(dict_data);
 	D_ASSERT(layout.dict_count >= 1);
```

**File**: `test/api/test_compression_select.cpp` (modified, +49/-0)
```diff
@@ -98,6 +98,55 @@ TEST_CASE("Sparse DICT_FSST filtering retains strings from an already decoded di
 	con.Commit();
 }
 
+TEST_CASE("A singleton filter result keeps a plain native dictionary block pinned",
+          "[storage][compression][dict_fsst]") {
+	auto path = TestCreatePath("dict_fsst_single_match_block.db");
+	DeleteDatabase(path);
+	DuckDB db(path);
+	Connection con(db);
+	REQUIRE_NO_FAIL(con.Query("SET threads=1"));
+	REQUIRE_NO_FAIL(con.Query("SET force_compression='dict_fsst'"));
+	const string prefix = "a long dictionary value ";
+	const auto rows = MaxValue<idx_t>(16384, STANDARD_VECTOR_SIZE);
+	REQUIRE_NO_FAIL(con.Query("CREATE TABLE data AS SELECT '" + prefix + "' || (i % 4)::VARCHAR AS v FROM range(" +
+	                          std::to_string(rows) + ") t(i)"));
+	REQUIRE_NO_FAIL(con.Query("CHECKPOINT"));
+	con.BeginTransaction();
+	auto &table =
+	    Catalog::GetEntry<TableCatalogEntry>(*con.context, QualifiedName(INVALID_CATALOG, DEFAULT_SCHEMA, "data"))
+	        .Cast<DuckTableEntry>();
+	auto &column = table.GetStorage().GetRowGroupCollection()->GetRowGroup(0)->GetRawColumnData(0);
+	auto node = column.GetSegmentTree().GetRootSegment();
+	REQUIRE(node);
+	auto &segment = node->GetNode();
+	auto &memory = segment.GetBlockHandle()->GetMemory();
+	auto readers_before = memory.GetReaders();
+	const Value expected(prefix + "0");
+	{
+		Vector result(LogicalType::VARCHAR);
+		{
+			ColumnScanState state(nullptr, *con.context);
+			state.current = node;
+			state.offset_in_column = node->GetRowStart();
+			segment.InitializeScan(state);
+			auto &scan = state.scan_state->Cast<dict_fsst::CompressedStringScanState>();
+			REQUIRE(scan.layout.mode == dict_fsst::DictFSSTMode::DICTIONARY);
+			auto filter = ExpressionFilter::CreateComparisonFilter(ExpressionType::COMPARE_EQUAL, expected);
+			auto filter_state = TableFilterState::Initialize(*con.context, *filter);
+			SelectionVector sel;
+			idx_t count = STANDARD_VECTOR_SIZE;
+			segment.Filter(state, STANDARD_VECTOR_SIZE, result, sel, count, *filter, *filter_state);
+			REQUIRE(count > 0);
+			REQUIRE(result.GetVectorType() == VectorType::CONSTANT_VECTOR);
+			result.Slice(sel, count);
+		}
+		REQUIRE(memory.GetReaders() == readers_before + 1);
+		REQUIRE(result.GetValue(0) == expected);
+	}
+	REQUIRE(memory.GetReaders() == readers_before);
+	con.Commit();
+}
+
 static unique_ptr<ColumnSegment> MakeRLETestSegment(DuckDB &db, const CompressionFunction &function,
                                                     const vector<uint16_t> &counts, idx_t row_count) {
 	auto &buffers = BufferManager::GetBufferManager(*db.instance);
```

#### Recent Merged Pull Requests:
- **PR #30388** (closed): Honor collations in DISTINCT window aggregates (@mkhlz)
- **PR #30386** (2026-12-15): Fix #28551: Avoid unnecessary collation copy on uncollated nested types in min/max (@zaidrain06)
- **PR #30379** (2026-12-15): Avoid spurious `WAITING` on FetchBlocking first chunk (@dentiny)
- **PR #30376** (2026-12-15): Skip runtime filter row-count assertions at small vector sizes (@Robinho-MR)
- **PR #30371** (2026-12-15): fix(stacktrace): demangle symbols when the path contains underscores (@gishor)
- **PR #30369** (2026-12-15): Evaluate comparisons between columns during Parquet scans (@lnkuiper)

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

## X. Avoid rebuilding incoming dependencies in DependencyManager::AlterObject on in-p

**RULE**:
When implementing operations in `src/catalog/dependency_manager.cpp`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in duckdb/duckdb. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `8d5ba44c`: Avoid rebuilding incoming dependencies in DependencyManager::AlterObject on in-place ALTER. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/catalog/dependency_manager.cpp`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
// Returns whether this alter is permitted when other catalog entries depend on the target object.
static bool AlterAllowsDependents(const AlterInfo &alter_info) {
	switch (alter_info.type) {
	case AlterType::ALTER_TABLE:
		switch (alter_info.Cast<AlterTableInfo>().alter_table_type) {
		case AlterTableType::FOREIGN_KEY_CONSTRAINT:
		case AlterTableType::ADD_COLUMN:
		case AlterTableType::SET_DEFAULT:
			return true;
		default:
			return false;
		}
	case AlterType::SET_COLUMN_COMMENT:
	case AlterType::SET_COMMENT:
		return true;
	default:
		return false;
	}
}

	const bool identity_changed = !(old_info == new_info);
	const bool allows_dependents = AlterAllowsDependents(alter_info);
	if (identity_changed || !allows_dependents) {
		const bool renames_owning_table =
		    alter_info.type == AlterType::ALTER_TABLE &&
		    alter_info.Cast<AlterTableInfo>().alter_table_type == AlterTableType::RENAME_TABLE;
		// Other entries that depend on us
		ScanDependents(transaction, old_info, [&](DependencyEntry &dep) {
			// It makes no sense to have a schema depend on anything
			D_ASSERT(dep.EntryInfo().type != CatalogType::SCHEMA_ENTRY);
			const bool exempt_trigger = dep.EntryInfo().type == Cat
```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
	// Other entries that depend on us
	ScanDependents(transaction, old_info, [&](DependencyEntry &dep) {
		// It makes no sense to have a schema depend on anything
		D_ASSERT(dep.EntryInfo().type != CatalogType::SCHEMA_ENTRY);

		bool disallow_alter = true;
		switch (alter_info.type) {
		case AlterType::ALTER_TABLE: {
			auto &alter_table = alter_info.Cast<AlterTableInfo>();
			switch (alter_table.alter_table_type) {
			case AlterTableType::FOREIGN_KEY_CONSTRAINT: {
				// These alters are made as part of a CREATE or DROP table statement when a foreign key column is
				// present either adding or removing a reference to the referenced primary key table
				disallow_alter = false;
				break;
			}
			case AlterTableType::ADD_COLUMN:
			case AlterTableType::SET_DEFAULT: {
				disallow_alter = false;
				break;
			}
			default:
				break;
			}
			break;
		}
		case AlterType::SET_COLUMN_COMMENT:
		case AlterType::SET_COMMENT: {
			disallow_alter = false;
			break;
		}
		default:
			break;
		}
		bool renames_owning_table = alter_info.type == AlterType::ALTER_TABLE &&
		                            alter_info.Cast<AlterTableInfo>().alter_table_type == AlterTableType::RENAME_TABLE;
		if (dep
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `8d5ba44c` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
