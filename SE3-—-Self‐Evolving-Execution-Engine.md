Welcome # SE3 — Self-Evolving Execution Engine

**SE3 (Self-Evolving Execution Engine)** is a research-oriented autonomous data execution system designed to continuously discover, evaluate, and improve execution strategies for analytical workloads.

Rather than being tied to a specific query engine or storage format, SE3 acts as an intelligent execution layer capable of selecting and combining heterogeneous compute engines according to workload characteristics and observed performance.

Its primary objective is to **minimize end-to-end execution latency**, while considering secondary constraints such as network traffic, shuffle cost, memory consumption, compute resources, and execution stability.

## Overview

Traditional query optimizers generally generate an execution plan using predefined rules, cost models, and statistics.

Adaptive execution systems can further modify a plan during execution when runtime statistics differ from initial estimates.

SE3 extends this concept by introducing **continuous learning across workloads and executions**.

A simplified SE3 feedback loop is:

```text
              Workload
                  │
                  ▼
        Workload Characterization
                  │
                  ▼
          Plan Generation
                  │
                  ▼
       Bandit / Policy Selection
                  │
                  ▼
           Plan Execution
                  │
        ┌─────────┴─────────┐
        │                   │
     DuckDB               Spark
        │                   │
        └─────────┬─────────┘
                  ▼
             Telemetry
                  │
                  ▼
        Experience Repository
                  │
                  ▼
           Meta-Learning
                  │
                  ▼
        New / Improved Plans
                  │
                  └──────────►
```

The system therefore treats every execution as a learning opportunity.

## Design Principles

### Engine agnosticism

SE3 is not intended to replace existing execution engines.

Instead, it provides an abstraction layer above them.

For example, a workload may be executed using:

* DuckDB
* Apache Spark
* a combination of DuckDB and Spark
* future execution engines

The architecture is designed so that additional engines can be integrated through execution adapters.

### Storage-format agnosticism

SE3 does not require a particular storage format.

Data may originate from:

* CSV
* JSON
* Parquet
* ORC
* Avro
* relational databases
* object storage
* APIs
* streaming systems
* other structured or semi-structured sources

The storage format becomes one of the characteristics considered by the optimizer rather than an architectural dependency.

## Self-Evolving Execution

The defining characteristic of SE3 is its ability to evolve its execution strategies.

A plan can be represented as a directed acyclic graph (DAG) containing operations such as:

```text
Scan
Filter
Project
Join
Aggregate
Exchange
Partition
Cache
Materialize
```

SE3 can generate alternative plans by modifying properties such as:

* execution engine;
* operator ordering;
* join strategy;
* partitioning strategy;
* data locality;
* aggregation strategy;
* materialization;
* caching;
* shuffle placement;
* parallelism.

The resulting plans are evaluated using real execution measurements.

High-performing strategies are retained and used as candidates for future workloads.

## Contextual Bandits

SE3 uses contextual decision-making to select between competing execution strategies.

The context can include:

```text
Dataset size
Row count
Column count
Cardinality
Data distribution
Data skew
Storage format
Network characteristics
Available memory
Available compute
Cluster load
Historical workload characteristics
```

The candidate actions may be:

```text
Execute with DuckDB
Execute with Spark
Execute with a hybrid plan
Use plan A
Use plan B
Generate a new plan
```

The reward function is primarily latency-oriented.

A simplified formulation is:

```text
Reward = - execution latency
```

Additional penalties can be introduced for resource consumption, network traffic, failures, or instability.

## Latency Optimization

SE3 is designed around a **latency-first optimization strategy**.

The objective is not to apply a universal latency threshold to every workload. Instead, SE3 attempts to discover the lowest practical latency for a given workload and execution environment.

Relevant measurements include:

* total execution latency;
* startup latency;
* data-access latency;
* CPU execution time;
* network latency;
* shuffle time;
* serialization and deserialization time;
* memory pressure;
* queueing time;
* tail latency.

Percentile-based measurements such as P50, P95, and P99 can be used to distinguish consistently fast execution from occasional fast executions.

## Meta-Learning

The meta-learning layer operates above the individual plan-selection mechanism.

Instead of only learning which plan is effective, SE3 can learn **how to make better decisions**.

Potential meta-learning objectives include:

* selecting the most appropriate bandit strategy;
* determining exploration levels;
* learning which workload features are predictive;
* improving plan-generation strategies;
* identifying useful plan mutations;
* predicting execution latency;
* identifying workloads that are likely to benefit from a particular execution engine.

This creates a hierarchy:

```text
Meta-Learning
      │
      ▼
Decision Strategy
      │
      ▼
Plan Selection
      │
      ▼
Execution
      │
      ▼
Observed Performance
      │
      └──────────► Learning
```

## Evolutionary Plan Generation

SE3 may use evolutionary mechanisms to expand its execution-plan search space.

A plan can be treated as an individual in a population.

```text
Plan A
   │
   ├── mutation
   │
   ▼
Plan A'
```

Possible mutations include:

```text
Change join order
Change partitioning
Change execution engine
Introduce local aggregation
Remove unnecessary shuffle
Change materialization strategy
Modify parallelism
```

Plans can then be evaluated according to their measured performance.

This creates an evolutionary loop:

```text
Generate
   ↓
Execute
   ↓
Measure
   ↓
Select
   ↓
Mutate
   ↓
Generate improved candidates
```

The evolutionary component is complementary to the bandit layer: evolution generates and explores strategies, while the bandit mechanism controls which strategies should be tested or exploited under a particular context.

## Experience Repository

Every execution produces an experience record.

A simplified record may contain:

```text
Workload
Plan
Execution Engine
Dataset Characteristics
Infrastructure Context
Execution Metrics
Latency
Shuffle Volume
Memory Usage
CPU Usage
Network Usage
Outcome
Reward
```

This historical repository becomes the long-term memory of SE3.

It allows the system to distinguish between:

```text
What worked once
```

and:

```text
What consistently works for this class of workloads
```

## Architecture

A conceptual SE3 deployment can be divided into several layers.

```text
┌─────────────────────────────────────────────┐
│                 Applications                │
└──────────────────────┬──────────────────────┘
                       │
┌──────────────────────▼──────────────────────┐
│              SE3 API / Gateway              │
└──────────────────────┬──────────────────────┘
                       │
┌──────────────────────▼──────────────────────┐
│          Workload Characterization          │
└──────────────────────┬──────────────────────┘
                       │
┌──────────────────────▼──────────────────────┐
│            Plan Generation Engine           │
└──────────────────────┬──────────────────────┘
                       │
┌──────────────────────▼──────────────────────┐
│       Bandit / Policy Decision Layer        │
└──────────────────────┬──────────────────────┘
                       │
             ┌─────────┴─────────┐
             ▼                   ▼
       DuckDB Adapter       Spark Adapter
             │                   │
             └─────────┬─────────┘
                       ▼
┌─────────────────────────────────────────────┐
│            Telemetry / Observability        │
└──────────────────────┬──────────────────────┘
                       │
┌──────────────────────▼──────────────────────┐
│             Experience Repository           │
└──────────────────────┬──────────────────────┘
                       │
┌──────────────────────▼──────────────────────┐
│               Meta-Learning                 │
└─────────────────────────────────────────────┘
```

## Relationship to Adaptive Query Execution

SE3 is related to adaptive query execution systems but operates at a different level.

Adaptive Query Execution (AQE), such as the mechanism implemented in Apache Spark, primarily adapts a query plan using runtime information during the execution of a query.

SE3 is intended to learn across executions and workloads.

A simplified distinction is:

```text
AQE:

Query
  ↓
Plan
  ↓
Runtime observations
  ↓
Adapt current execution
```

Whereas:

```text
SE3:

Workloads
  ↓
Plans
  ↓
Executions
  ↓
Historical experience
  ↓
Learning
  ↓
New strategies
  ↓
Future executions
```

SE3 can therefore use an adaptive execution engine such as Spark/AQE as one of its execution backends rather than replacing it.

## Example

Consider a workload involving a large dataset and several joins.

SE3 may initially generate:

```text
Plan A:
DuckDB → local aggregation → merge

Plan B:
Spark → repartition → join → aggregation

Plan C:
DuckDB → Spark shuffle → aggregation

Plan D:
Spark → broadcast join → aggregation
```

The system executes selected candidates and observes their actual performance.

It may discover that for a particular workload family:

```text
Plan A: 1.8 s
Plan B: 4.7 s
Plan C: 2.9 s
Plan D: 3.6 s
```

Future workloads with similar characteristics can therefore favor Plan A.

Over time, SE3 may generate a new variant:

```text
Plan A'
DuckDB
→ local pre-aggregation
→ selective exchange
→ final aggregation
```

If A' consistently outperforms the existing strategies, it becomes part of the execution strategy population.

## Long-Term Objective

The long-term goal of SE3 is to create an **autonomous compute optimization layer** in which execution strategies are continuously discovered and improved from real-world observations.

The intended evolution is:

```text
Static Optimizer
       ↓
Cost-Based Optimizer
       ↓
Adaptive Optimizer
       ↓
Learning Optimizer
       ↓
Self-Evolving Execution Engine
```

SE3 therefore does not attempt to encode every optimal execution strategy manually.

Instead, it provides a controlled environment in which the system can **observe, experiment, learn, evolve, and execute**.

## Research Directions

Potential future research areas include:

* learned cardinality estimation;
* learned cost models;
* neural contextual bandits;
* reinforcement learning for multi-stage execution;
* evolutionary query optimization;
* learned data partitioning;
* automatic caching;
* autonomous materialization;
* workload clustering;
* latency prediction;
* tail-latency optimization;
* multi-engine execution;
* adaptive resource allocation;
* self-tuning distributed execution.

## Status

SE3 is envisioned as a research and engineering project exploring the convergence of:

* database query optimization;
* distributed systems;
* analytical execution engines;
* machine learning;
* contextual bandits;
* meta-learning;
* evolutionary optimization.

Its central hypothesis is that **execution optimization can become a continuously learning process rather than a static compilation step**.

> **SE3 — Self-Evolving Execution Engine**
> *Learn. Adapt. Evolve. Execute.*
to the SE3 wiki!
