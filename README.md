# Post-Quantum Cryptography Benchmark

A comparative benchmarking platform for evaluating post-quantum cryptographic algorithms against traditional public-key cryptography.

## Overview

This project provides an interactive environment to evaluate selected post-quantum algorithms and compare their performance with classical cryptographic approaches. It includes benchmark execution, result storage, correctness checks, and visual reporting through a Streamlit interface.

## Algorithms

The project includes post-quantum key encapsulation and digital-signature algorithms, alongside traditional RSA and elliptic-curve cryptography (ECC) baselines. Refer to the source modules and installed cryptography providers for the exact supported parameter sets.

## Features

- Benchmark execution and comparison across supported algorithms.
- Measurement of operation timings and key or signature sizes where supported.
- Correctness and self-tests for supported operations.
- Persistent benchmark result storage.
- Interactive Streamlit dashboard for exploring results.
- CSV and JSON result exports or sample result data.

## Technology Stack

- Python
- Streamlit
- Cryptography libraries and algorithm adapters
- Pandas and Matplotlib (where used by the dashboard)

## Installation

Clone the repository:

```bash
git clone https://github.com/NotAayush7/Post-Quantum-Cryptography-Benchmark.git
cd Post-Quantum-Cryptography-Benchmark
```

Create and activate a virtual environment (recommended):

```bash
python -m venv .venv
```

Windows CMD:

```cmd
.venv\\Scripts\\activate
```

macOS/Linux:

```bash
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

## Running the Application

Start the Streamlit dashboard:

```bash
streamlit run app.py
```

If the project entry point or instructions in the source differ, follow the relevant module's command and configuration.

## Running Tests

Run the available self-test module:

```bash
python selftest.py
```

Run the benchmark entry point, if required by your configuration:

```bash
python run.py
```

## Results

Benchmark outputs are stored under the `results/` directory. The repository may include CSV and JSON result files for inspection. Results depend on the local machine, Python environment, library versions, and algorithm parameter sets; benchmark timings should therefore be interpreted as environment-specific measurements.

## Security and Scope

This repository is an educational and experimental benchmarking project. It is not a production cryptographic system and should not be used to protect real-world sensitive data. Use vetted cryptographic libraries and follow current standards for production applications.

## Author

Aayush Kumar Karn

## Acknowledgement

Mentored by Dr. Sanjeev Kumar Dwivedi.
