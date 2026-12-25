# Quantum Coin Flip – Random Bit Generator

## Project Overview
This project demonstrates quantum random bit generation using a quantum circuit. It uses the Hadamard gate to create superposition and measurement to generate random binary outcomes.

## Objectives
- Understand basic quantum computing concepts.
- Create a quantum coin flip using one qubit.
- Generate random binary outcomes using four qubits.
- Convert binary outcomes into decimal numbers.
- Analyse and visualise measurement results.

## Technologies Used
- Python
- Qiskit
- Qiskit Aer
- Google Colab
- Matplotlib

## Project Implementation
1. Created a one-qubit quantum circuit.
2. Applied a Hadamard gate.
3. Measured the qubit and simulated 1,024 shots.
4. Extended the circuit to four qubits.
5. Generated 16 possible binary outcomes.
6. Converted binary outcomes into decimal values from 0 to 15.
7. Visualised the results using graphs.

## Results
- One-qubit experiment: 524 zeros and 500 ones.
- Four-qubit experiment: 1,024 measurements.
- All 16 possible four-bit outcomes appeared.
- Observed frequency range: 50 to 77 occurrences.

## Conclusion
The project successfully demonstrates a quantum coin flip and a four-qubit random bit generator using Qiskit Aer simulation.

## Author
Chinmayee N

## Note
The experiments were performed using a simulator, not physical quantum hardware.
