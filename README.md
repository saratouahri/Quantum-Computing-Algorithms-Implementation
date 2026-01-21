# Quantum Computing Expertise Demonstration

## Overview
This project demonstrates hands-on quantum computing expertise through the implementation of fundamental quantum algorithms from scratch. Created for a PhD application at Leiden University (Exploring the Limits of Quantum Computation), it showcases practical quantum computing skills without relying on external quantum libraries.

## Features
- **Quantum State Simulator**: Custom implementation of quantum state representation and operations
- **Quantum Algorithms**:
  - Quantum Teleportation Protocol
  - Deutsch-Jozsa Algorithm (demonstrating quantum advantage)
  - Bell State Creation and Analysis
- **Quantum Gates**: Implementation of Hadamard, Pauli-X, Pauli-Z, and CNOT gates
- **Analysis Tools**:
  - Entanglement entropy calculation
  - Fidelity measurement
  - Quantum correlation analysis
- **Visualization**: 6 comprehensive plots of quantum phenomena

## Key Results
-  **Quantum Teleportation**: 98% fidelity achieved
-  **Entanglement**: Perfect Bell state correlations (1.0)
-  **Quantum Advantage**: Deutsch-Jozsa algorithm working correctly
-  **Superposition**: 50/50 measurement distribution from Hadamard gates
-  **All quantum gates**: Functioning as theoretically predicted
![](quantum_demo_visualization.png)
## Technical Implementation
The implementation avoids external quantum computing libraries, building everything from scratch:
- **State Representation**: Complex vector in 2^n-dimensional Hilbert space
- **Gate Operations**: Direct matrix multiplication on state vectors
- **Measurement**: Probabilistic sampling from probability distribution
- **Error Handling**: Robust implementation with fallback mechanisms

## Installation & Requirements
See `requirements.txt` for detailed dependencies.

### Quick Start:
```bash
git clone [your-repo-url]
cd quantum-computing-demo
pip install -r requirements.txt
python quantum_demo.py