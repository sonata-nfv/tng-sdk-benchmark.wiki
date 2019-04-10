# Using Prometheus with tng-bench to collect time series monitoring data

This page assumes that you have already installed `tng-sdk-benchmark` and an execution machine running `vim-emu` as it is described [on this wikipage](https://github.com/sonata-nfv/tng-sdk-benchmark/wiki/Setup-execution-platform-(vim-emu)).

## Setup

We now extend the setup and use a Prometheus DB (running on Machine 1) instance to automatically collect monitoring data from the execution machine (Machine 2). On Machine 2 we run a [cAdvisor](https://github.com/google/cadvisor) as well as Prometheus' [NodeExporter](https://github.com/prometheus/node_exporter) to collect system statistics, like CPU usage etc.

All additional components will be deployed as Docker containers.
```
+-------------------------+      +----------------------------+
| +--------------------+  |      | +------------------------+ |
| |                    |  |      | |                        | |
| |     tng-bench      |  |      | |    tng-bench-emusrv    | |
| |(experiment control)|--+------+-> (vim-emu w. ctrl. API) | |
| |                    |  |      | |                        | |
| +--------------------+  |      | +------------------------+ |
|                         |      | +---------------+          |
|    +-----------------+  |  +---+-+   cAdvisor    |          |
|    |   Proemtheus    <--+--+   | +---------------+          |
|    |(time series DB) <--+--+   | +---------------+          |
|    +-----------------+  |  +---+-+ NodeExporter  |          |
|                         |      | +---------------+          |
|                         |      |                            |
|                         |      |     Machine 2: Target      |
|  Machine 1 (tng-bench)  |      |(vim-emu execution platform)|
+-------------------------+      +----------------------------+
```

## Installation

### Machine 2 (Executor)

### Machine 1 (tng-bench)

## Usage

