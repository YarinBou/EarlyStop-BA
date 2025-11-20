# EarlyStop-BA Lab - Architecture Document

**Project:** Early Stopping Byzantine Agreement Laboratory
**Author:** Winston (Architect Agent) + Yarin
**Date:** 2025-11-18
**Version:** 1.0 (Complete)

---

## Executive Summary

EarlyStop-BA Lab is a research-grade implementation platform for early-stopping Byzantine Agreement protocols. This architecture defines a custom three-layer system (State/Verification/Communication) built from scratch in Python 3.13, with pluggable cryptographic backends, a strategy-based adversarial testing framework, and a four-tier metrics collection system. The architecture prioritizes correctness validation, reproducibility, and AI agent implementation consistency through explicit decision documentation and comprehensive implementation patterns.

**Key Architectural Characteristics:**
- Three-layer architecture (State/Verification/Communication) with clean separation of concerns
- Pluggable cryptographic backends (mock for development, Ed25519 for experiments)
- Strategy pattern for Byzantine adversarial behaviors
- Synchronous network simulation with logical time (rounds)
- YAML-driven experiment orchestration with Pydantic validation
- Four-tier metrics collection with fail-fast correctness validation
- Research-oriented structure optimized for reproducibility and scientific rigor

---

## Project Initialization

**Decision:** Build custom structure from scratch (no starter template)

**Rationale:** EarlyStop-BA Lab requires highly specialized architecture for cryptographic protocols, network simulation, and adversarial testing. Standard Python templates (Cookiecutter Data Science, Scientific Python Cookie) provide only basic scaffolding (~5% of needed structure) and would require extensive customization. The custom three-layer architecture pattern is unique to this research domain.

**Initial Setup Commands:**
```bash
# Install uv package manager
pipx install uv

# Initialize project
mkdir earlystop_ba_lab
cd earlystop_ba_lab
uv init

# Create directory structure (see Project Structure section below)
# Add dependencies to pyproject.toml
# Run: uv sync
```

---

## Decision Summary

| Category | Decision | Version | Verification Date | Affects FR Categories | Rationale |
|----------|----------|---------|-------------------|----------------------|-----------|
| **Runtime** | Python | 3.13.0 | 2025-11-17 | All implementation | Latest stable, active maintenance, full scientific library support, performance improvements |
| **Package Manager** | uv | 0.9.9 | 2025-11-17 | All development | 10-100x faster than pip, automatic lock files for reproducibility |
| **Testing** | pytest | 9.0.1 | 2025-11-17 | FR54-FR57 | Industry standard, excellent Python 3.13 support, parameterized testing |
| **Cryptography** | PyNaCl | 1.6.1 | 2025-11-17 | FR8-FR12 | Ed25519 signatures, libsodium bindings, research-grade crypto |
| **Config Parsing** | PyYAML | 6.0.3 | 2025-11-17 | FR28-FR36 | YAML experiment configuration |
| **Data Analysis** | pandas | 2.3.3 | 2025-11-17 | FR50-FR53 | DataFrame-based metrics aggregation |
| **Visualization** | matplotlib | 3.9+ | 2025-11-17 | Research output | Publication-quality plots |
| **Config Validation** | Pydantic | Latest v2 | 2025-11-17 | FR28-FR36 | Type-safe YAML validation |
| **State Pattern** | Immutable dataclasses | Python 3.13 | N/A | State layer | Functional state transitions, easier debugging |
| **Crypto Abstraction** | ABC + backends | N/A | N/A | FR8-FR12 | Mock for dev, Ed25519 for experiments |
| **Message Passing** | Round-based queue | N/A | N/A | FR13-FR16 | Synchronous delivery, adversary hooks |
| **Logging** | JSON-lines + stdlib | N/A | N/A | FR60 | Structured logs, machine-parseable |
| **Error Handling** | Custom exceptions | N/A | N/A | FR59 | Clear correctness violations, fail-fast |
| **Experiment Config** | YAML + Pydantic | N/A | N/A | FR28-FR36 | Type-safe, version-controlled, reproducible |

---

## Complete Project Structure

```
earlystop_ba_lab/
│
├── pyproject.toml              # Project metadata, dependencies, build config
├── uv.lock                     # Locked dependency versions
├── pytest.ini                  # pytest configuration
├── .gitignore                  # Git ignore patterns
├── README.md                   # Project overview, setup instructions
│
├── src/earlystop_ba/           # Main package (importable)
│   ├── __init__.py             # Package version, public API
│   │
│   ├── state/                  # Layer 1: Node State Management
│   │   ├── __init__.py
│   │   ├── node_state.py       # NodeState dataclass (round, decision, F_i, etc.)
│   │   ├── consensus_state.py  # ConsensusState (global view for experiments)
│   │   └── transitions.py      # State transition functions
│   │
│   ├── verification/           # Layer 2: Cryptographic Verification
│   │   ├── __init__.py
│   │   ├── crypto_interface.py # CryptoBackend ABC
│   │   ├── mock_crypto.py      # MockCrypto implementation
│   │   ├── ed25519_crypto.py   # Ed25519Crypto (PyNaCl)
│   │   ├── pop.py              # Proof of Participation logic
│   │   ├── signature_chain.py  # Signature chain verification
│   │   └── validators.py       # Message and PoP validators
│   │
│   ├── communication/          # Layer 3: Network & Messaging
│   │   ├── __init__.py
│   │   ├── scheduler.py        # SynchronousScheduler (round-by-round)
│   │   ├── message_types.py    # Message dataclasses (CoDMessage, GDAMessage, etc.)
│   │   ├── delivery.py         # Message delivery queue and routing
│   │   └── network.py          # Network abstraction (bounded delay Δ)
│   │
│   ├── protocols/              # Byzantine Agreement Protocols
│   │   ├── __init__.py
│   │   ├── pop.py              # Proof of Participation protocol
│   │   ├── cod.py              # d-Correct-or-Detect (Πd-CoD)
│   │   ├── gda1.py             # (0,1)-Graded Agreement (Π1-GDA)
│   │   ├── gda2.py             # (0,1,2)-Graded Agreement (Π2-GDA)
│   │   ├── common_coin.py      # Common coin for randomized protocol
│   │   ├── ba_deterministic.py # ΠBA,d controller
│   │   ├── ba_randomized.py    # ΠBA,r controller
│   │   └── base.py             # Protocol base class/interface
│   │
│   ├── adversaries/            # Adversary Strategy Framework
│   │   ├── __init__.py
│   │   ├── base.py             # AdversaryStrategy ABC
│   │   ├── honest.py           # HonestAdversary (baseline)
│   │   ├── equivocate.py       # EquivocateInCoD
│   │   ├── delayed.py          # DelayedEquivocation
│   │   ├── selective.py        # SelectiveParticipation
│   │   ├── random_byzantine.py # RandomByzantine
│   │   ├── adaptive.py         # AdaptiveCorruption
│   │   ├── pop_manipulate.py   # PoPManipulation
│   │   └── grade_breaking.py   # GradeBreaking
│   │
│   ├── experiments/            # Experiment Orchestration
│   │   ├── __init__.py
│   │   ├── config.py           # Pydantic models for YAML config
│   │   ├── runner.py           # ExperimentRunner (main orchestration)
│   │   ├── parameter_sweep.py  # Parameter sweep logic (n, f, adversary)
│   │   └── reproducibility.py  # Seed management, deterministic execution
│   │
│   ├── metrics/                # 4-Tier Metrics Collection
│   │   ├── __init__.py
│   │   ├── tier1_correctness.py   # Validity, Agreement, Termination
│   │   ├── tier2_performance.py   # Rounds, messages, crypto ops
│   │   ├── tier3_early_stopping.py # Early stopping analysis
│   │   ├── tier4_fault_detection.py # Detection accuracy, latency
│   │   ├── collector.py           # MetricsCollector (aggregates all tiers)
│   │   └── exporter.py            # Export to CSV/JSON/DataFrame
│   │
│   ├── utils/                  # Shared Utilities
│   │   ├── __init__.py
│   │   ├── logging_setup.py    # Logging configuration
│   │   ├── exceptions.py       # Custom exception classes
│   │   ├── constants.py        # Global constants
│   │   └── types.py            # Common type aliases
│   │
│   └── cli/                    # Command-Line Interface (optional)
│       ├── __init__.py
│       └── main.py             # Entry point for running experiments
│
├── tests/                      # Test Suite (mirrors src/ structure)
│   ├── __init__.py
│   ├── conftest.py             # pytest fixtures
│   │
│   ├── test_state/
│   │   ├── test_node_state.py
│   │   └── test_transitions.py
│   │
│   ├── test_verification/
│   │   ├── test_mock_crypto.py
│   │   ├── test_ed25519_crypto.py
│   │   ├── test_pop.py
│   │   └── test_validators.py
│   │
│   ├── test_communication/
│   │   ├── test_scheduler.py
│   │   ├── test_delivery.py
│   │   └── test_message_types.py
│   │
│   ├── test_protocols/
│   │   ├── test_pop_protocol.py
│   │   ├── test_cod.py
│   │   ├── test_gda1.py
│   │   ├── test_gda2.py
│   │   ├── test_ba_deterministic.py
│   │   └── test_ba_randomized.py
│   │
│   ├── test_adversaries/
│   │   ├── test_honest.py
│   │   ├── test_equivocate.py
│   │   └── test_adaptive.py
│   │
│   ├── test_experiments/
│   │   ├── test_config.py
│   │   ├── test_runner.py
│   │   └── test_parameter_sweep.py
│   │
│   ├── test_metrics/
│   │   ├── test_tier1.py
│   │   ├── test_tier2.py
│   │   └── test_collector.py
│   │
│   └── integration/            # Integration tests
│       ├── test_full_protocol.py
│       └── test_adversary_scenarios.py
│
├── experiments/                # YAML Experiment Configurations
│   ├── phase1/
│   │   ├── mvp_n4_honest.yaml
│   │   └── mvp_n4_equivocate.yaml
│   ├── phase2/
│   │   ├── sweep_n_4_to_16.yaml
│   │   └── deterministic_vs_randomized.yaml
│   └── phase3/
│       ├── research_question_a.yaml
│       ├── research_question_b.yaml
│       └── research_question_c.yaml
│
├── results/                    # Experimental Output
│   ├── .gitkeep               # Track empty directory
│   └── README.md              # Output format documentation
│
├── notebooks/                  # Jupyter Analysis Notebooks
│   ├── exploratory/
│   │   └── initial_data_exploration.ipynb
│   ├── visualization/
│   │   ├── early_stopping_plots.ipynb
│   │   └── fault_detection_analysis.ipynb
│   └── thesis/
│       └── publication_quality_figures.ipynb
│
└── docs/                       # Documentation (existing thesis docs)
    ├── product-brief-*.md
    ├── PRD.md
    ├── architecture.md         # THIS DOCUMENT
    └── bmm-workflow-status.yaml
```

---

## FR Category to Architecture Mapping

| FR Category | FR Numbers | Architecture Components |
|-------------|------------|------------------------|
| **Protocol Implementation** | FR1-FR7 | `protocols/` module: `pop.py`, `cod.py`, `gda1.py`, `gda2.py`, `common_coin.py`, `ba_deterministic.py`, `ba_randomized.py` |
| **Cryptographic Operations** | FR8-FR12 | `verification/` layer: `crypto_interface.py`, `mock_crypto.py`, `ed25519_crypto.py`, `validators.py`, `signature_chain.py` |
| **Network Simulation** | FR13-FR16 | `communication/` layer: `scheduler.py`, `network.py`, `delivery.py`, `message_types.py` |
| **Byzantine Adversary Framework** | FR17-FR27 | `adversaries/` module: All strategy implementations + `scheduler.py` integration hooks |
| **Experiment Orchestration** | FR28-FR36 | `experiments/` module: `config.py`, `runner.py`, `parameter_sweep.py`, `reproducibility.py` |
| **Metrics Collection** | FR37-FR53 | `metrics/` module: All four tiers + `collector.py` + `exporter.py` |
| **Development & Testing** | FR54-FR60 | `tests/` structure, `utils/logging_setup.py`, `utils/exceptions.py` |

---

## Architecture Layers and Module Boundaries

### Layer 1: State (Pure Data)

**Purpose:** Represent node and consensus state as immutable data structures

**Modules:**
- `node_state.py` - Individual node state (round, decision, F_i set, PoPs received)
- `consensus_state.py` - Global consensus view for experiment orchestration
- `transitions.py` - Pure state transition functions

**Design Principles:**
- Immutable dataclasses (`frozen=True`)
- No dependencies on Layers 2 or 3
- Functional style: state transitions return new instances
- All state changes are explicit and traceable

**Key Types:**
```python
@dataclass(frozen=True)
class NodeState:
    node_id: int
    round: int
    decision: Optional[int]
    F_i: Set[int]  # Detected faulty nodes
    pops_received: Dict[int, ProofOfParticipation]
    cod_values: Dict[int, int]
    gda_grade: Optional[int]
```

---

### Layer 2: Verification (Cryptography)

**Purpose:** All cryptographic operations and validation logic

**Modules:**
- `crypto_interface.py` - `CryptoBackend` ABC (pluggable backends)
- `mock_crypto.py` - Instant, deterministic crypto for development
- `ed25519_crypto.py` - Real Ed25519 signatures via PyNaCl
- `pop.py` - Proof of Participation validation logic
- `signature_chain.py` - Signature chain verification for CoD
- `validators.py` - Message and PoP integrity validators

**Design Principles:**
- Pluggable backends via ABC pattern
- Mock crypto allows fast unit testing
- Real crypto for experimental validation
- All signature operations go through CryptoBackend interface

**CryptoBackend Interface:**
```python
class CryptoBackend(ABC):
    @abstractmethod
    def generate_keypair(self) -> Tuple[PublicKey, PrivateKey]:
        pass

    @abstractmethod
    def sign(self, message: bytes, private_key: PrivateKey) -> bytes:
        pass

    @abstractmethod
    def verify(self, message: bytes, signature: bytes, public_key: PublicKey) -> bool:
        pass

    @abstractmethod
    def verify_pop(self, pop: ProofOfParticipation) -> bool:
        pass

    @abstractmethod
    def verify_chain(self, chain: SignatureChain) -> bool:
        pass
```

**Dependencies:** Layer 1 (state structures only)

---

### Layer 3: Communication (Network & Messaging)

**Purpose:** Message delivery, round scheduling, synchronous network simulation

**Modules:**
- `scheduler.py` - Round-by-round synchronous execution
- `message_types.py` - Typed message dataclasses
- `delivery.py` - Message queue with bounded delay Δ
- `network.py` - Network abstraction

**Design Principles:**
- Synchronous rounds (no wall-clock time)
- Bounded message delay enforcement
- Adversary hooks before delivery
- Typed messages (no generic dicts)

**Message Types:**
```python
@dataclass(frozen=True)
class CoDMessage:
    sender: int
    round: int
    value: int
    signature: bytes
    pop: ProofOfParticipation

@dataclass(frozen=True)
class GDAMessage:
    sender: int
    round: int
    grade: int
    value: int
    signature: bytes
```

**Scheduler Interface:**
```python
class SynchronousScheduler:
    def execute_round(self, round: int) -> List[Message]:
        """Execute one round: collect messages, apply adversary, deliver."""
        pass

    def run_until_decision(self, max_rounds: int) -> ConsensusState:
        """Run protocol until all nodes decide or max_rounds reached."""
        pass
```

**Dependencies:** Layers 1 and 2 (messages contain signatures)

---

### Protocols Module

**Purpose:** Core Byzantine Agreement protocol implementations

**Modules:**
- `pop.py` - Proof of Participation protocol
- `cod.py` - d-Correct-or-Detect broadcast
- `gda1.py` - (0,1)-Graded Agreement
- `gda2.py` - (0,1,2)-Graded Agreement
- `common_coin.py` - Common coin for ΠBA,r
- `ba_deterministic.py` - ΠBA,d main controller
- `ba_randomized.py` - ΠBA,r main controller
- `base.py` - Protocol interface

**Design Principles:**
- Each protocol is self-contained
- Composable: BA controllers call subprotocols
- All correctness checks are assertions
- Clean separation: protocol logic vs network/crypto

**Protocol Interface:**
```python
class Protocol(ABC):
    @abstractmethod
    def execute(self, state: NodeState, messages: List[Message]) -> NodeState:
        """Execute one round of the protocol, return new state."""
        pass

    def validate_correctness(self, state: ConsensusState) -> None:
        """Check Validity, Agreement, Termination properties."""
        pass
```

**Dependencies:** All three layers

---

### Adversaries Module

**Purpose:** Strategy pattern for Byzantine adversary behaviors

**Modules:**
- `base.py` - `AdversaryStrategy` ABC
- `honest.py` - Baseline (no Byzantine behavior)
- `equivocate.py` - Send different values to different nodes
- `delayed.py` - Delayed equivocation detection
- `selective.py` - Selective message participation
- `random_byzantine.py` - Random Byzantine actions
- `adaptive.py` - Adaptive corruption based on protocol state
- `pop_manipulate.py` - PoP manipulation attacks
- `grade_breaking.py` - Grade-breaking strategies

**Design Principles:**
- Strategy pattern for pluggability
- Adversaries manipulate messages before delivery
- No direct protocol knowledge (black-box attacks)
- Configurable corrupt node sets

**AdversaryStrategy Interface:**
```python
class AdversaryStrategy(ABC):
    def __init__(self, corrupt_nodes: List[int]):
        self.corrupt_nodes = corrupt_nodes

    @abstractmethod
    def manipulate_messages(
        self,
        round: int,
        messages: List[Message]
    ) -> List[Message]:
        """Manipulate messages from corrupt nodes before delivery."""
        pass
```

**Dependencies:** Communication layer (message manipulation)

---

### Experiments Module

**Purpose:** Orchestrate experiment execution, configuration, reproducibility

**Modules:**
- `config.py` - Pydantic models for YAML validation
- `runner.py` - `ExperimentRunner` main orchestration
- `parameter_sweep.py` - Sweep across (n, f, adversary)
- `reproducibility.py` - Deterministic seed management

**Design Principles:**
- YAML-driven configuration
- Type-safe validation via Pydantic
- Reproducible: fixed seeds, version-controlled configs
- Batch execution support

**Configuration Schema:**
```yaml
experiment:
  name: "early_stopping_validation"
  protocol: "deterministic"  # or "randomized"
  parameters:
    n: 7
    f: 2
  adversary:
    type: "EquivocateInCoD"
    corrupt_nodes: [0, 1]
  crypto: "mock"  # or "ed25519"
  seed: 42
```

**Dependencies:** All other modules

---

### Metrics Module

**Purpose:** Four-tier metrics collection and export

**Modules:**
- `tier1_correctness.py` - Validity, Agreement, Termination assertions
- `tier2_performance.py` - Rounds, messages, crypto operations
- `tier3_early_stopping.py` - Rounds vs f analysis, bound validation
- `tier4_fault_detection.py` - Detection accuracy, latency, false positives
- `collector.py` - `MetricsCollector` aggregates all tiers
- `exporter.py` - Export to CSV/JSON/DataFrame

**Design Principles:**
- Automatic collection during execution
- Tier 1 failures stop experiment immediately
- Structured output for statistical analysis
- pandas-compatible data structures

**Metrics Output Format:**
```python
{
    "experiment_id": str,
    "protocol": str,
    "n": int,
    "f": int,
    "adversary": str,
    "correctness": {
        "validity": bool,
        "agreement": bool,
        "termination": bool
    },
    "performance": {
        "rounds_to_decision": int,
        "total_messages": int,
        "crypto_operations": int
    },
    "early_stopping": {
        "observed_rounds": int,
        "theoretical_bound": float,
        "epsilon": float
    },
    "fault_detection": {
        "true_positives": int,
        "false_positives": int,
        "detection_latency": float
    }
}
```

**Dependencies:** Protocols, state

---

## Novel Architectural Patterns

These patterns were designed specifically for EarlyStop-BA Lab and don't have standard framework solutions:

### Pattern 1: Byzantine Adversary Strategy System

**Challenge:** Need a pluggable framework where different Byzantine adversary strategies can manipulate protocol messages differently, without knowing protocol internals.

**Components:**
- `AdversaryStrategy` base class (ABC)
- Concrete adversary implementations (8+ strategies)
- Message interception hooks in scheduler
- Corrupt node set management

**Data Flow:**
```
Round starts → Protocol generates messages → Scheduler invokes adversary.manipulate_messages()
→ Adversary alters messages (equivocation, delays, etc.) → Scheduler delivers manipulated messages
```

**Implementation Pattern:**
```python
# Pattern: Strategy Pattern with Message Interception
class AdversaryStrategy(ABC):
    def __init__(self, corrupt_nodes: List[int]):
        self.corrupt_nodes = corrupt_nodes

    @abstractmethod
    def manipulate_messages(
        self,
        round: int,
        messages: List[Message]
    ) -> List[Message]:
        """Intercept and manipulate messages from corrupt nodes."""
        pass

# Scheduler integration point
class SynchronousScheduler:
    def execute_round(self, round: int, adversary: AdversaryStrategy):
        messages = self.collect_messages()
        # CRITICAL: Adversary hook before delivery
        manipulated = adversary.manipulate_messages(round, messages)
        self.deliver_messages(manipulated)
```

**Affects FR Categories:** FR17-FR27 (Byzantine Adversary Framework)

---

### Pattern 2: Pluggable Cryptographic Backend with Dual Modes

**Challenge:** Need to switch between instant mock crypto (for fast tests) and real Ed25519 crypto (for experiments) without changing protocol code.

**Components:**
- `CryptoBackend` ABC interface
- `MockCrypto` implementation (deterministic, instant)
- `Ed25519Crypto` implementation (PyNaCl, real signatures)
- Configuration-driven backend selection

**Implementation Pattern:**
```python
# Pattern: Abstract Factory + Dependency Injection
class CryptoBackend(ABC):
    @abstractmethod
    def sign(self, message: bytes, private_key: PrivateKey) -> bytes: pass

    @abstractmethod
    def verify(self, message: bytes, signature: bytes, public_key: PublicKey) -> bool: pass

    @abstractmethod
    def verify_pop(self, pop: ProofOfParticipation) -> bool: pass

# Factory function
def create_crypto_backend(backend_type: str) -> CryptoBackend:
    if backend_type == "mock":
        return MockCrypto()
    elif backend_type == "ed25519":
        return Ed25519Crypto()
    else:
        raise ValueError(f"Unknown backend: {backend_type}")

# Usage in protocols - always through interface
class Protocol:
    def __init__(self, crypto: CryptoBackend):
        self.crypto = crypto  # Injected dependency
```

**Affects FR Categories:** FR8-FR12 (Cryptographic Operations)

---

### Pattern 3: Four-Tier Metrics Collection System

**Challenge:** Need to collect correctness, performance, early-stopping, and fault-detection metrics automatically during protocol execution, with tier 1 failures stopping experiments immediately.

**Components:**
- Tier 1: Correctness validators (assertions)
- Tier 2: Performance counters
- Tier 3: Early stopping analyzers
- Tier 4: Fault detection trackers
- `MetricsCollector` orchestrator

**Data Flow:**
```
Protocol executes → Each tier observes state transitions → Tier 1 validates (fail-fast)
→ Tiers 2-4 accumulate metrics → End of run: aggregate and export
```

**Implementation Pattern:**
```python
# Pattern: Observer Pattern with Fail-Fast Tier 1
class MetricsCollector:
    def __init__(self):
        self.tier1 = CorrectnessValidator()  # Fail-fast
        self.tier2 = PerformanceMetrics()
        self.tier3 = EarlyStoppingAnalyzer()
        self.tier4 = FaultDetectionMetrics()

    def observe_round_complete(self, state: ConsensusState):
        # CRITICAL: Tier 1 runs first and raises on violation
        self.tier1.validate(state)  # Raises if invalid

        # Only reached if Tier 1 passes
        self.tier2.record_round(state)
        self.tier3.analyze_rounds(state)
        self.tier4.track_detections(state)

    def export_results(self) -> Dict:
        return {
            "correctness": self.tier1.results(),
            "performance": self.tier2.results(),
            "early_stopping": self.tier3.results(),
            "fault_detection": self.tier4.results()
        }
```

**Affects FR Categories:** FR37-FR53 (Metrics Collection & Analysis)

---

### Pattern 4: Synchronous Round-Based Network Simulation

**Challenge:** Simulate a synchronous distributed system in a single process, with bounded delay Δ and adversary manipulation hooks, while maintaining logical time (rounds, not wall-clock).

**Components:**
- `SynchronousScheduler` - round executor
- Message queue with round numbers
- Bounded delay enforcement (Δ)
- Logical time tracking

**Implementation Pattern:**
```python
# Pattern: Event Loop with Logical Time
class SynchronousScheduler:
    def __init__(self, delta: int = 1):
        self.delta = delta  # Bounded delay
        self.current_round = 0
        self.message_queue: Dict[int, List[Message]] = {}

    def execute_round(self) -> ConsensusState:
        """Execute one logical round (not real time)."""
        # 1. Collect messages for this round
        messages = self.collect_messages(self.current_round)

        # 2. Adversary manipulation hook
        if self.adversary:
            messages = self.adversary.manipulate_messages(
                self.current_round, messages
            )

        # 3. Deliver to all nodes (bounded by Δ)
        self.deliver_messages(messages)

        # 4. Advance logical time
        self.current_round += 1

        return self.get_consensus_state()

    def run_until_decision(self, max_rounds: int):
        """Run rounds until all honest nodes decide."""
        while not self.all_decided() and self.current_round < max_rounds:
            self.execute_round()
```

**Affects FR Categories:** FR13-FR16 (Network Simulation)

---

### Pattern 5: Proof of Participation (PoP) Validation Chain

**Challenge:** Each protocol message must include a valid PoP proving the sender participated in prior rounds. Need to validate PoP chains without creating circular dependencies.

**Components:**
- `ProofOfParticipation` dataclass
- PoP generation logic (sign round participation)
- PoP validation logic (verify signature + freshness)
- PoP chain tracking per node

**Implementation Pattern:**
```python
# Pattern: Signature Chain with Round-Based Freshness
@dataclass(frozen=True)
class ProofOfParticipation:
    node_id: int
    round: int
    signature: bytes  # Signs (node_id, round)

class PoPValidator:
    def __init__(self, crypto: CryptoBackend):
        self.crypto = crypto
        self.known_pops: Dict[Tuple[int, int], ProofOfParticipation] = {}

    def validate_pop(
        self,
        pop: ProofOfParticipation,
        expected_round: int,
        public_key: PublicKey
    ) -> bool:
        """Validate PoP is fresh and authentic."""
        # 1. Check round freshness
        if pop.round != expected_round:
            return False

        # 2. Verify signature
        message = f"{pop.node_id}:{pop.round}".encode()
        if not self.crypto.verify(message, pop.signature, public_key):
            return False

        # 3. Cache valid PoP
        self.known_pops[(pop.node_id, pop.round)] = pop
        return True
```

**Affects FR Categories:** FR1 (PoP Protocol), FR11 (PoP Validation)

---

## Implementation Patterns

These patterns ensure multiple AI agents write compatible code:

### NAMING PATTERNS

**File Naming:**
- Module files: `snake_case.py` (e.g., `node_state.py`, `ba_deterministic.py`)
- Test files: `test_<module>.py` (e.g., `test_node_state.py`, `test_ba_deterministic.py`)
- Config files: `lowercase.yaml` or `lowercase.json`

**Class Naming:**
- Classes: `PascalCase` (e.g., `NodeState`, `AdversaryStrategy`, `CryptoBackend`)
- Dataclasses: `PascalCase` with `@dataclass` decorator
- Abstract base classes: `PascalCase` inheriting from `ABC`

**Function/Method Naming:**
- Functions: `snake_case` (e.g., `execute_round`, `validate_pop`, `manipulate_messages`)
- Private methods: `_leading_underscore` (e.g., `_check_validity`)
- Test functions: `test_<what_is_tested>` (e.g., `test_pop_validation_with_invalid_signature`)

**Variable Naming:**
- Variables: `snake_case` (e.g., `node_id`, `current_round`, `corrupt_nodes`)
- Constants: `UPPER_SNAKE_CASE` (e.g., `MAX_ROUNDS`, `DEFAULT_DELTA`)
- Type variables: `PascalCase` (e.g., `PrivateKey`, `PublicKey`)

**Protocol Naming:**
- Protocols follow paper notation: `ΠBA,d` → class `BADeterministic` or `DeterministicBA`
- Subprotocols: `Πd-CoD` → `DCorrectOrDetect` or `CoD`
- Graded Agreement: `Π1-GDA` → `GDA1` or `GradedAgreementOne`

### STRUCTURE PATTERNS

**Test Organization:**
- Tests mirror `src/` structure in `tests/` directory
- Co-located fixtures in `tests/conftest.py`
- Integration tests in `tests/integration/`
- Example: `src/earlystop_ba/protocols/cod.py` → `tests/test_protocols/test_cod.py`

**Component Organization:**
- By layer first, then by functionality
- Layers: `state/`, `verification/`, `communication/`, `protocols/`, `adversaries/`, `experiments/`, `metrics/`
- Within layer: one concept per file (e.g., `protocols/pop.py`, `protocols/cod.py`)

**Import Organization:**
- Standard library first
- Third-party libraries second
- Local imports third
- Alphabetical within each group
- Example:
  ```python
  import logging
  from dataclasses import dataclass
  from typing import List, Optional

  import pytest
  from nacl.signing import SigningKey

  from earlystop_ba.state.node_state import NodeState
  from earlystop_ba.verification.crypto_interface import CryptoBackend
  ```

### FORMAT PATTERNS

**Data Exchange - Message Formats:**
- All messages are immutable `@dataclass(frozen=True)`
- Required fields first, optional fields last
- Example:
  ```python
  @dataclass(frozen=True)
  class CoDMessage:
      sender: int
      round: int
      value: int
      signature: bytes
      pop: ProofOfParticipation
  ```

**Error Format:**
- Custom exceptions with structured context
- Pattern:
  ```python
  class ValidityViolation(Exception):
      def __init__(self, message: str, context: Dict[str, Any]):
          self.message = message
          self.context = context
          super().__init__(f"{message} | Context: {context}")
  ```

**Logging Format:**
- JSON-lines for experiments: `{"timestamp": "...", "level": "INFO", "module": "...", "message": "..."}`
- Human-readable for development (console)
- Logger naming: `logger = logging.getLogger(__name__)`

**Configuration Format:**
- YAML for experiment configs
- Pydantic models for validation
- Example structure:
  ```yaml
  experiment:
    name: "early_stopping_validation"
    protocol: "deterministic"
    parameters:
      n: 7
      f: 2
    adversary:
      type: "EquivocateInCoD"
      corrupt_nodes: [0, 1]
    crypto: "mock"
    seed: 42
  ```

### COMMUNICATION PATTERNS

**State Transitions:**
- Pure functions returning new state (no mutation)
- Pattern: `new_state = transition_function(old_state, event)`
- All state is immutable dataclasses

**Event/Message Flow:**
- Round-based message passing through scheduler
- No direct node-to-node communication
- Pattern: `Node → Scheduler → Adversary → Scheduler → Recipients`

**Protocol Execution:**
- Stateless protocol methods
- Pattern: `execute(state: NodeState, messages: List[Message]) -> NodeState`
- Protocols never modify input state directly

### LIFECYCLE PATTERNS

**Initialization:**
- Experiments start with seed setting: `random.seed(config.seed)`
- Crypto backend created via factory: `crypto = create_crypto_backend(config.crypto)`
- Scheduler initialized with all nodes

**Error Handling:**
- Correctness violations: **Raise exception immediately** (fail-fast)
- Byzantine behavior detection: **Log as WARNING**, add to F_i set, continue
- Configuration errors: **Raise early** before protocol execution
- Pattern:
  ```python
  # Protocol correctness
  if not self._check_validity(state):
      raise ValidityViolation(
          "Output differs from input",
          context={"node_id": node.id, "expected": 0, "actual": 1}
      )

  # Byzantine detection
  if invalid_signature:
      logger.warning(f"Invalid signature from node {sender}")
      state.F_i.add(sender)  # Detect, don't crash
  ```

**Cleanup:**
- Experiments export metrics to CSV/JSON at end
- Temporary state cleared between runs
- No persistent state across experiments

### LOCATION PATTERNS

**Configuration Files:**
- Experiment configs: `experiments/phase{N}/{name}.yaml`
- Project config: `pyproject.toml` (dependencies, build)
- Pytest config: `pytest.ini`

**Output Files:**
- Experiment results: `results/{experiment_id}_{timestamp}.csv`
- Logs: `results/{experiment_id}_{timestamp}.log`
- Plots: `results/figures/{plot_name}.png`

**Data Files:**
- Analysis notebooks: `notebooks/{category}/{name}.ipynb`
- Documentation: `docs/{name}.md`

**Constants:**
- Protocol-specific constants: Define in protocol module (e.g., `MAX_ITERATIONS` in `ba_deterministic.py`)
- Global constants: Define in `utils/constants.py`
- Configuration constants: Define in YAML configs, not code

### CONSISTENCY PATTERNS

**Type Hints:**
- **ALL** public functions must have type hints
- Return types required
- Pattern: `def execute_round(self, round: int) -> ConsensusState:`

**Docstrings:**
- All public classes, functions, methods require docstrings
- Format: Google-style docstrings
- Example:
  ```python
  def validate_pop(self, pop: ProofOfParticipation) -> bool:
      """Validate a Proof of Participation.

      Args:
          pop: The PoP to validate

      Returns:
          True if valid, False otherwise

      Raises:
          PoPIntegrityViolation: If PoP is structurally invalid
      """
  ```

**Testing Patterns:**
- Parameterized tests for different (n, f) values
- Pattern:
  ```python
  @pytest.mark.parametrize("n,f", [(4, 1), (7, 2), (10, 3)])
  def test_protocol_correctness(n, f):
      # Test implementation
  ```
- Fixtures for common setup in `conftest.py`
- Mock crypto for unit tests, real crypto for integration tests

**Date/Time Handling:**
- Protocol logic: **Integer round numbers only** (logical time)
- Metadata: **ISO 8601 timestamps** for experiment start/end
- No wall-clock time in protocol code
- Pattern:
  ```python
  # Protocol code
  current_round: int = 0

  # Experiment metadata
  start_time: str = datetime.now(timezone.utc).isoformat()
  ```

**Assertion Patterns:**
- Use assertions for invariants and correctness checks
- Pattern:
  ```python
  assert all(node.decision is not None for node in honest_nodes), \
      "Termination violated: not all honest nodes decided"
  ```

---

## Cross-Cutting Concerns

### Error Handling Strategy

**How all agents handle errors:**

1. **Protocol Correctness Violations:**
   - Raise custom exceptions immediately
   - `ValidityViolation` - Invalid input or output detected
   - `AgreementViolation` - Nodes disagree when they shouldn't
   - `TerminationViolation` - Protocol fails to terminate
   - `PoPIntegrityViolation` - Invalid PoP detected

2. **Byzantine Behavior Detection:**
   - Caught and recorded, NOT raised (expected behavior)
   - Logged as WARNING level
   - Added to F_i detected fault set

3. **Configuration Errors:**
   - Raise `ConfigurationError` early in experiment setup
   - Fail fast before any protocol execution

4. **Experiment Harness:**
   - Catches all exceptions
   - Logs error details
   - Marks experiment as FAILED in results

**Pattern for all protocol implementations:**
```python
def validate_correctness(self, state: ConsensusState) -> None:
    """All protocols MUST validate correctness properties."""
    if not self._check_validity(state):
        raise ValidityViolation(f"Validity violated: {details}")
    if not self._check_agreement(state):
        raise AgreementViolation(f"Agreement violated: {details}")
    if not self._check_termination(state):
        raise TerminationViolation(f"Termination violated: {details}")
```

---

### Logging Format and Levels

**Structured logging for all modules:**

**Format:** JSON-lines for machine parsing
```json
{
  "timestamp": "2025-11-18T10:23:45.123Z",
  "level": "INFO",
  "module": "protocols.ba_deterministic",
  "round": 3,
  "node_id": 1,
  "message": "Decision reached",
  "decision": 0
}
```

**Log Levels:**
- `DEBUG`: Detailed protocol steps (message contents, state transitions)
- `INFO`: Round transitions, decisions, key events
- `WARNING`: Fault detections, Byzantine behavior observed
- `ERROR`: Correctness violations, unexpected failures

**Log Destinations:**
- Experiment mode: JSON file per run (`results/exp_{id}.log`)
- Development mode: Colored console output (human-readable)

**Logger Naming Convention:**
```python
import logging
logger = logging.getLogger(__name__)  # Use module name
```

---

### Date/Time Handling

**Time representation:**

1. **Logical Time (Primary):** Integer round numbers
   - Protocols operate on round numbers only
   - No wall-clock time in protocol logic

2. **Timestamps (Metadata Only):** ISO 8601 format
   - Used only for experiment start/end metadata
   - Python: `datetime.now(timezone.utc).isoformat()`

**Rationale:** Byzantine Agreement uses synchronous rounds (logical time). Wall-clock time is irrelevant to protocol correctness.

---

### Configuration Pattern

**How experiments and components are configured:**

1. **Experiment Configurations:** YAML files with schema validation
2. **Schema Validation:** Pydantic models for type-safe config parsing
3. **Default Values:** Sensible defaults in code, YAML overrides
4. **No Environment Variables:** Everything in YAML for reproducibility

**Example Configuration:**
```yaml
experiment:
  name: "early_stopping_validation"
  protocol: "deterministic"  # or "randomized"
  parameters:
    n: 7
    f: 2
  adversary:
    type: "EquivocateInCoD"
    corrupt_nodes: [0, 1]
  crypto: "mock"  # or "ed25519"
  seed: 42  # Reproducibility
  max_rounds: 100
```

---

### Data Exchange Formats

**Standard formats for data exchange between components:**

1. **Between Protocol Layers:** Typed dataclasses (Python 3.13 dataclasses)
   ```python
   @dataclass(frozen=True)
   class CoDMessage:
       sender: int
       round: int
       value: int
       signature: bytes
       pop: ProofOfParticipation
   ```

2. **Experiment Results:** Structured dictionaries → pandas DataFrame → CSV/JSON
   - In-memory: Python dicts
   - Analysis: pandas DataFrames
   - Storage: CSV (tabular) or JSON (nested)

3. **Error Format:** Exception with structured context dict
   ```python
   raise ValidityViolation(
       message="Output value differs from input",
       context={"node_id": 1, "input": 0, "output": 1, "round": 5}
   )
   ```

**Rationale:** Type safety during development, easy data analysis, reproducible results

---

### Testing Strategy

**Comprehensive testing approach:**

1. **Unit Tests (pytest):**
   - Every protocol, crypto, adversary module
   - Test file naming: `test_<module>.py`
   - Parameterized tests for different (n, f) values
   - Location: `tests/` mirrors `src/` structure

2. **Integration Tests:**
   - Full protocol runs with known outcomes
   - Test honest execution (f=0) produces correct decision
   - Test Byzantine scenarios produce expected detections
   - Location: `tests/integration/`

3. **Correctness Tests (Automated Assertions):**
   - Every experiment validates Validity, Agreement, Termination
   - Runs as part of experiment harness
   - Fails fast if correctness violated

4. **Coverage Targets:**
   - `>90%` for protocols/, verification/, state/
   - `>70%` for experiments/, adversaries/

5. **Property-Based Testing:**
   - Deferred to Phase 3
   - Use Hypothesis library for random test generation

**Test Execution:**
```bash
# Run all tests
uv run pytest

# Run with coverage
uv run pytest --cov=src/earlystop_ba --cov-report=html

# Run specific test suite
uv run pytest tests/test_protocols/
```

---

## Development Environment

### Prerequisites

**Required Software:**
- Python 3.13.0 (latest stable)
- uv 0.9.9 (package manager)
- Git (version control)

**Optional Tools:**
- Jupyter (for notebooks)
- VS Code or PyCharm (recommended IDEs)
- Docker (for future distributed deployment experiments)

### Setup Commands

```bash
# 1. Install uv package manager
pipx install uv

# 2. Clone repository (if exists) or create new project
mkdir earlystop_ba_lab
cd earlystop_ba_lab

# 3. Initialize uv project
uv init

# 4. Create directory structure
mkdir -p src/earlystop_ba/{state,verification,communication,protocols,adversaries,experiments,metrics,utils,cli}
mkdir -p tests/{test_state,test_verification,test_communication,test_protocols,test_adversaries,test_experiments,test_metrics,integration}
mkdir -p experiments/{phase1,phase2,phase3}
mkdir -p results notebooks/{exploratory,visualization,thesis} docs

# 5. Add dependencies to pyproject.toml
uv add pytest==9.0.1 pynacl==1.6.1 pyyaml==6.0.3 pandas==2.3.3 matplotlib pydantic pytest-cov

# 6. Sync dependencies
uv sync

# 7. Verify installation
uv run pytest --version
uv run python --version
```

---

## Architecture Decision Records (ADRs)

### ADR-001: Build from Scratch (No Starter Template)

**Decision:** Build custom structure from scratch instead of using a starter template.

**Context:** Standard Python templates provide only basic scaffolding. The three-layer architecture (State/Verification/Communication) is unique to Byzantine Agreement research.

**Consequences:**
- More initial setup work
- Complete control over architecture
- No unnecessary boilerplate
- Custom structure optimized for research needs

---

### ADR-002: Pluggable Cryptographic Backend

**Decision:** Use ABC pattern with mock and Ed25519 implementations.

**Context:** Need fast unit tests (<1s) but cryptographically secure experiments.

**Consequences:**
- Mock crypto enables rapid TDD
- Ed25519 provides research-grade security
- Easy to add threshold crypto later
- All protocols work with both backends

---

### ADR-003: Four-Tier Metrics Collection

**Decision:** Separate metrics into four tiers with fail-fast Tier 1.

**Context:** Research requires both correctness validation and performance analysis.

**Consequences:**
- Correctness violations detected immediately
- Performance metrics don't interfere with correctness
- Clear separation of concerns
- Easy to extend with new metrics

---

### ADR-004: Synchronous Rounds (No Async)

**Decision:** Use synchronous round-based execution, not async/await.

**Context:** Byzantine Agreement theory assumes synchronous model with bounded delay.

**Consequences:**
- Simpler implementation
- Matches theoretical model
- No async complexity
- Single-process sufficient

---

### ADR-005: YAML + Pydantic for Configuration

**Decision:** YAML experiment configs validated by Pydantic models.

**Context:** Need type-safe, version-controlled, reproducible experiment definitions.

**Consequences:**
- Human-readable YAML files
- Type safety via Pydantic
- Git-friendly (text-based)
- Validation before execution

---

### ADR-006: Immutable State with Dataclasses

**Decision:** All state represented as immutable `@dataclass(frozen=True)`.

**Context:** Need pure functional state transitions for correctness and debugging.

**Consequences:**
- Easier to reason about state changes
- Thread-safe (future multi-process)
- Explicit state transitions
- Debugging simplified

---

## Security Architecture

**Threat Model:**
- Byzantine adversaries (up to f < n/2 nodes)
- Authenticated channels (signatures cannot be forged)
- No Sybil attacks (participation controlled)
- No network-level attacks (simulation context)

**Security Mechanisms:**
- Ed25519 signatures for authentication (PyNaCl)
- Proof of Participation prevents replay attacks
- Signature chain validation for d-CoD
- F_i set tracking for fault detection

**Security Assumptions:**
- Private keys remain secret
- Cryptographic primitives are secure
- n and f are correctly configured (f < n/2)
- Random seeds are unpredictable (for experiments)

---

## Performance Considerations

**Optimization Strategy:**
- Mock crypto for development speed
- Single-process execution for n ≤ 30
- Efficient data structures (immutable, but minimal copying)
- Lazy evaluation where possible

**Performance Targets (from NFRs):**
- Single experiment at n=16: <10 seconds
- Unit tests with mock crypto: <1 second per test
- Support n ≤ 30 on laptop (16GB RAM)
- Stretch goal: n = 50

**Bottleneck Analysis:**
- Cryptographic operations (mitigated by mock crypto)
- Message passing overhead (minimized by single-process)
- State copying (minimized by immutable structures)

---

## Deployment Architecture

**Primary Deployment:** Single-process simulation on laptop

**Execution Modes:**
- Development: Local Python with mock crypto
- Experiments: Local Python with Ed25519 crypto
- Analysis: Jupyter notebooks for visualization

**Future Deployment (Post-Thesis):**
- Multi-process local execution
- Cloud deployment for n > 100
- Docker containers for reproducibility

---

_Generated by BMAD Decision Architecture Workflow v1.0_
_Date: 2025-11-18_
_For: Yarin_
