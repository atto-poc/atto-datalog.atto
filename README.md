# atto-datalog.atto

Recursive fact queries, incremental inference, indexes and historical facts.

## Proof of concept

Update a relation and compare affected derived facts with full recomputation.

## Status

This repository currently documents the proposed scope.

<!-- atto-poc-roadmap-v1 -->
## Implementation roadmap

Proposed work, not verified functionality. Preserve existing evidence and holds.

**First executable demo:** Evaluate recursive reachability and compare with naive fixed point.

### Architecture
- fact store
- rule compiler
- semi-naive evaluator
- query API

Use typed operations, explicit state ownership, bounded queues and replaceable I/O adapters.

### Milestones
1. Define state, operations, errors, package entry point and deterministic reference fixture.
2. Implement the components above and compare the demo against the reference.
3. Add applicable concurrency, cancellation, backpressure, resource bounds and negative tests.
4. Add applicable persistence and networking; exercise interruption, duplication and recovery.
5. Check domain invariants through property tests and bounded model checking or SMT where appropriate; record assumptions and counterexamples.
6. Qualify real guest execution and benchmark throughput, p50/p95/p99 latency, peak memory and allocations on pinned workloads.

### Acceptance
- Sound fixed point; explicit handling of unsupported recursion.
- Distinguish planned, implemented, executed, host-only, unsupported and NOT_EXECUTED; zero-step CI is not evidence.
- Test applicable Java, Rust, LLVM, Forge, Cranelift, .NET, WASM and JS independently. AOT/zero guest GC are targets where supported; pin source/compiler SHAs and runner receipts.
- Keep reproducible fixtures and report compiler/runtime/library gaps upstream.

Layout: `src/` domain/adapters, `tests/` fixtures, `formal/` models, `bench/` workloads, `docs/` evidence. See [spec](https://github.com/atto-lang/atto-spec) and [POC conformance](https://github.com/atto-poc/atto-poc-conformance).
<!-- /atto-poc-roadmap-v1 -->

<!-- atto-poc-implementation-v2 -->
## Detailed implementation design (proposed)

**Components:** Fact tables, rule compiler, semi-naive evaluator, provenance index. Use explicit state owners and bounded typed messages.

### Algorithm and implementation order
Parse a finite positive Datalog subset; use indexed joins and delta relations to compute least fixed point. Reject unsafe variables, then add stratified negation separately.

### Executable acceptance workload
Compute ancestor and reachability on small graphs; compare to naive fixed point, test cycles, duplicate facts and invalid rules.

### Formal obligations
Soundness/completeness relative to finite positive rules; termination over finite domain. Document assumptions, model bounds and counterexamples; model evidence does not certify guest execution.

### Benchmark
Facts/sec, join work, iterations and memory. Pin workload, compiler/source SHAs, environment and actual runner; record raw measurements.

### Delivery gates
- Deterministic Atto fixture with independent oracle and negative tests.
- Real guest integration and bounded-resource/failure tests, when authorized.
- Formal checks and applicable backend parity; AOT/zero-guest-GC require measured evidence. Host-only and zero-step CI are not guest evidence.
<!-- /atto-poc-implementation-v2 -->
