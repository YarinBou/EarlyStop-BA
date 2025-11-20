# EarlyStop-BA Lab - Product Requirements Document

**Author:** BMad
**Date:** 2025-11-16
**Version:** 1.0

---

## Executive Summary

EarlyStop-BA Lab bridges the gap between elegant theoretical Byzantine Agreement protocols and adversarial reality. This M.Sc. research project provides the first complete, correct implementation of early-stopping BA protocols (Elsheimy, Loss, Papamanthou), enabling empirical validation of the (1+ε)·f early-stopping bounds that have never been tested in practice. The platform systematically evaluates protocol behavior under strategic adversarial attacks, compares deterministic vs randomized variants, and produces publication-quality empirical data answering unanswered research questions.

### What Makes This Special

This is the **first bridge from elegant theory to adversarial reality** for early-stopping Byzantine Agreement. Not just implementing—empirically validating theoretical bounds never tested, revealing protocol behaviors under strategic attacks no paper has studied, and creating publication-quality insights answering unanswered research questions.

The compelling moment: Graphs proving (or refuting!) the (1+ε)·f early-stopping claim across multiple adversary strategies, with ΠBA,d vs ΠBA,r comparisons revealing practical differences theory never predicted.

---

## Project Classification

**Technical Type:** Scientific/Research Software (with Developer Tool characteristics)
**Domain:** Scientific Computing / Distributed Systems Research
**Complexity:** High

This is a research artifact, not a traditional product. Success means empirical validation + thesis contribution + reusable platform for future Byzantine Agreement research.

**Project Characteristics:**
- Research-grade implementation quality
- Systematic adversarial testing framework
- Reproducible experimental methodology
- Publication-quality data and analysis
- Modular platform for future BA research

**Domain Context:**
Byzantine Agreement research requires rigorous correctness validation, reproducible experimental design, statistical rigor, and peer-reviewable results. The project operates at the intersection of distributed systems theory, cryptography, and experimental computer science.

---

---

## Success Criteria

### Academic Success (Primary)

**Core Research Questions Answered:**
1. **Does (1+ε)·f early-stopping hold empirically?** Graphs showing actual rounds vs f across multiple adversary strategies, validating or refuting theoretical bounds
2. **When does ΠBA,r outperform ΠBA,d in practice?** Comparative analysis revealing practical differences theory never predicted
3. **How effective is fault detection?** Detection latency, accuracy, and false positive characterization under different adversaries

**Thesis Contribution:**
- ✓ First empirical validation of early-stopping bounds
- ✓ First complete implementation of PoP, CoD, GDA, BA protocols
- ✓ First adversarial robustness study of early-stopping BA
- ✓ Novel insights on deterministic vs randomized comparison
- ✓ Publication-quality plots and statistical analysis

**Success Definition:** Thesis-quality empirical data that answers unanswered research questions with graphs proving (or refuting!) the theoretical claims.

### Technical Success Metrics

**Correctness (Must-Have):**
- All Validity, Agreement, Termination properties verified across all experiments
- Zero violations of Byzantine Agreement safety properties
- PoP integrity maintained (no invalid PoPs accepted)

**Performance (Measure & Analyze):**
- Rounds to decision vs f (primary metric)
- Observed rounds ≈ (1+ε)·f for small ε
- Message complexity scaling
- Detection latency per adversary type

**Scale Targets:**
- Primary: n ∈ {4, 7, 10, 13, 16, 20, 30}
- Stretch: n = 50
- Optional: n = 100 (server access dependent)

---

## Product Scope

### MVP Scope (Phase 1: Weeks 1-3)

**Must-Have - Foundation:**
- Deterministic protocol (ΠBA,d) fully implemented
- n=4 execution with f ∈ {0, 1}
- Proof of Participation (PoP) protocol
- d-Correct-or-Detect (Πd-CoD) for 1-bit values
- (0,1)-Graded Agreement (Π1-GDA)
- Pluggable crypto interface (mock + Ed25519)
- Synchronous network simulator
- Basic adversaries (Honest, EquivocateInCoD)
- Correctness validation (Validity, Agreement, Termination)

**Why This MVP:**
Proves protocol correctness at small scale before investing in full implementation. Gate 1 validation ensures foundation is solid.

### Growth Features (Phase 2: Weeks 4-9)

**Production-Ready Expansion:**
- Randomized protocol (ΠBA,r) with common coin
- (0,1,2)-Graded Agreement (Π2-GDA)
- Scale to n=16
- 5+ adversary strategies (Random, Delayed, Selective, Adaptive)
- YAML-driven experiment framework
- 4-tier metrics collection system
- pytest suite with parameterized tests
- Initial empirical data showing early-stopping trends

**Why Growth:**
Enables systematic experimental evaluation and answers research questions A & B.

### Vision Features (Phase 3: Weeks 10-16)

**Research-Grade Platform:**
- Scale to n ∈ {20, 30, 50}
- 8+ adversary strategies
- Complete research question exploration
- Publication-quality visualization suite
- Statistical analysis framework
- Reproducibility validation
- All three research questions fully answered with empirical data

**Why Vision:**
Complete thesis contribution with publication-ready results.

### Explicitly Out of Scope

**Beyond M.Sc. Thesis:**
- n > 100 (cloud deployment)
- ML-based adversaries
- True distributed deployment (Docker/Kubernetes)
- Partial synchrony
- Multi-valued consensus (MCoD)
- Formal verification (TLA+)
- Interactive visualization dashboard

---

## Domain Context

### Byzantine Agreement Research Domain

**Domain Characteristics:**
- Requires rigorous correctness validation (safety properties non-negotiable)
- Reproducible experimental design is critical for peer review
- Statistical rigor needed for empirical claims
- Publication-quality results expected

**Domain Requirements That Shape Product:**

1. **Correctness First:** Every protocol execution MUST validate Validity, Agreement, Termination
2. **Reproducibility:** Experiments must be version-controlled, deterministic (fixed seeds), repeatable
3. **Provenance:** Complete parameter tracking for every experimental run
4. **Statistical Rigor:** Confidence intervals, variance analysis, multiple runs per configuration
5. **Peer Reviewability:** Clear methodology, transparent metrics, auditable results

**Impact on Architecture:**
- Automated correctness assertions (not manual verification)
- YAML configuration for reproducibility
- Comprehensive metrics collection (4 tiers)
- Structured output formats (CSV/JSON for analysis)

---

## Project Classification

**Technical Type:** Scientific/Research Software (with Developer Tool characteristics)
**Domain:** Scientific Computing / Distributed Systems Research
**Complexity:** High

**Project Characteristics:**
- Research-grade implementation quality
- Systematic adversarial testing framework
- Reproducible experimental methodology
- Publication-quality data and analysis
- Modular platform for future BA research

**What Makes This Special:**

This is the **first bridge from elegant theory to adversarial reality** for early-stopping Byzantine Agreement. The compelling moment is seeing graphs that prove (or refute!) the (1+ε)·f early-stopping claim across multiple adversary strategies, revealing protocol behaviors under strategic attacks no paper has studied.

---

## Functional Requirements

### Protocol Implementation

**Core Protocols:**
- FR1: System implements Proof of Participation (PoP) protocol with signature-based participation verification
- FR2: System implements d-Correct-or-Detect broadcast (Πd-CoD) for reliable 1-bit value dissemination
- FR3: System implements (0,1)-Graded Agreement (Π1-GDA) for deterministic protocol
- FR4: System implements (0,1,2)-Graded Agreement (Π2-GDA) for randomized protocol
- FR5: System implements common coin mechanism for randomization
- FR6: System implements deterministic BA controller (ΠBA,d) integrating all subprotocols
- FR7: System implements randomized BA controller (ΠBA,r) integrating all subprotocols

**Cryptographic Operations:**
- FR8: System provides pluggable cryptographic backend interface
- FR9: System implements mock crypto backend for development (instant, deterministic)
- FR10: System implements Ed25519 crypto backend (PyNaCl) for experiments
- FR11: System validates all signatures and PoPs for authenticity
- FR12: System validates signature chains for CoD messages

**Network Simulation:**
- FR13: System simulates synchronous network with round-by-round execution
- FR14: System enforces bounded message delay (Δ) within each round
- FR15: System supports configurable n parties with t < n/2 fault tolerance
- FR16: System delivers messages reliably to all honest nodes per round

### Byzantine Adversary Framework

**Adversary Strategies:**
- FR17: System supports honest adversary (baseline, no Byzantine behavior)
- FR18: System supports equivocation adversary (send different values to different nodes)
- FR19: System supports delayed equivocation adversary
- FR20: System supports selective participation adversary
- FR21: System supports random Byzantine adversary
- FR22: System supports adaptive corruption adversary
- FR23: System supports PoP manipulation adversary
- FR24: System supports grade-breaking adversary

**Adversary Configuration:**
- FR25: Users can configure which nodes are corrupted per experiment
- FR26: Users can select adversary strategy type via configuration
- FR27: System executes adversary behaviors before message delivery each round

### Experiment Orchestration

**Configuration & Execution:**
- FR28: Users can define experiments via YAML configuration files
- FR29: Users can specify protocol type (deterministic/randomized) per experiment
- FR30: Users can configure experiment parameters (n, f, adversary, crypto backend)
- FR31: System validates experiment configurations before execution
- FR32: System executes single experiment runs with complete metrics collection
- FR33: System executes parameter sweeps across (n, f, adversary) ranges

**Reproducibility:**
- FR34: Users can specify random seeds for deterministic experiment execution
- FR35: System tracks complete provenance (parameters, versions, timestamps) for every run
- FR36: Users can re-run experiments with identical configurations and produce identical results

### Metrics Collection & Analysis

**Tier 1: Correctness Metrics:**
- FR37: System automatically validates Validity property (output relates to input)
- FR38: System automatically validates Agreement property (all honest nodes decide same value)
- FR39: System automatically validates Termination property (all honest nodes eventually decide)
- FR40: System fails experiment immediately if any correctness property violated

**Tier 2: Performance Metrics:**
- FR41: System counts rounds to decision for all nodes
- FR42: System counts total messages sent across all rounds
- FR43: System counts cryptographic operations (signatures, verifications)

**Tier 3: Early Stopping Analysis:**
- FR44: System calculates observed rounds vs f ratio
- FR45: System validates observed rounds against (1+ε)·f theoretical bound
- FR46: System calculates epsilon value for early stopping analysis

**Tier 4: Fault Detection Metrics:**
- FR47: System tracks detection accuracy (true positives, false positives)
- FR48: System measures detection latency (rounds until fault detected)
- FR49: System counts nodes in F_i (detected faulty set) per node

**Data Export:**
- FR50: System exports experiment results to CSV format for analysis
- FR51: System exports experiment results to JSON format for programmatic access
- FR52: System exports results as pandas DataFrame for statistical analysis
- FR53: System generates structured logs (JSON-lines) for debugging

### Development & Testing

**Testing Infrastructure:**
- FR54: Developers can run unit tests for all protocol modules
- FR55: Developers can run integration tests for full protocol execution
- FR56: Developers can run parameterized tests across different (n, f) configurations
- FR57: System reports code coverage metrics for test suite

**Development Tools:**
- FR58: Developers can switch between mock and real crypto backends via configuration
- FR59: System provides clear error messages for protocol violations and configuration errors
- FR60: System logs protocol execution details at multiple verbosity levels (DEBUG, INFO, WARNING, ERROR)

---

## Non-Functional Requirements

### Correctness & Reliability

**NFR1: Absolute Correctness**
All Byzantine Agreement safety properties (Validity, Agreement, Termination) must be verified for 100% of experiment runs. Zero tolerance for correctness violations.

**NFR2: Reproducibility**
Identical experiment configurations with identical seeds must produce bit-identical results across multiple executions.

**NFR3: Crypto Integrity**
All signature verifications and PoP validations must use cryptographically secure implementations (Ed25519 via PyNaCl) for experimental runs.

### Performance

**NFR4: Experiment Execution Time**
Single experiment at n=16 should complete within 10 seconds to enable large parameter sweeps.

**NFR5: Scale Support**
System must successfully execute experiments at n≤30 without errors or memory issues on standard laptop (16GB RAM).

**NFR6: Development Iteration Speed**
Unit tests with mock crypto should complete in <1 second per test to enable rapid development.

### Code Quality

**NFR7: Test Coverage**
Maintain >90% test coverage for protocols/, verification/, and state/ modules. Maintain >70% for experiments/ and adversaries/.

**NFR8: Type Safety**
Use Python type hints throughout codebase to catch errors during development.

**NFR9: Documentation**
All public modules, classes, and functions must have docstrings explaining purpose, parameters, and return values.

### Research Quality

**NFR10: Statistical Rigor**
All experimental claims must include confidence intervals and variance analysis across multiple runs.

**NFR11: Publication Quality**
Visualization outputs must meet academic publication standards (matplotlib with proper labels, legends, error bars).

**NFR12: Peer Reviewability**
All experimental methodology, configurations, and raw data must be version-controlled and auditable.

---

## References

- Product Brief: docs/product-brief-EarlyStop-BA-Lab-2025-11-16.md
- Brainstorming Session: docs/bmm-brainstorming-session-2025-11-15.md

---

_Last Updated: 2025-11-17_
