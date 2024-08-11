# Simple Circuit Examples

The quantum circuit performs a sequence of operations on two qubits:

1. RX Gate: The first qubit is rotated around the X-axis by an angle of 𝜋 radians, effectively flipping its state.
2. RY Gate: The second qubit is rotated around the Y-axis by 𝜋 radians, also flipping its state.
3. CNOT Gate: A controlled-NOT gate entangles the two qubits, flipping the second qubit only if the first qubit is in the |1⟩ state.
4. Hadamard Gate: The first qubit is then placed into a superposition of states.

The circuit concludes by returning the full quantum state of the system, which will be an entangled state reflecting the operations applied.

- [PennyLane Circuit on Dynex](https://github.com/dynexcoin/DynexSDK/blob/main/circuit_example_pennylane.ipynb)
- [OpenQASM Circuit on Dynex](https://github.com/dynexcoin/DynexSDK/blob/main/circuit_example_openqasm.ipynb)
- [Qiskit Circuit on Dynex](https://github.com/dynexcoin/DynexSDK/blob/main/circuit_example_qiskit.ipynb)

# Medium Sized Circuit Example

- [Medium Sized Circuit](https://github.com/dynexcoin/DynexSDK/blob/main/circuit_example_medium.ipynb)
- [Complex Circuit on Dynex (1)](https://github.com/dynexcoin/DynexSDK/blob/main/circuit_example_complex_1.ipynb)
- [Complex Circuit on Dynex (2)](https://github.com/dynexcoin/DynexSDK/blob/main/circuit_example_complex_2.ipynb)
- [13 Qubit nBit Full Adder on Dynex](https://github.com/dynexcoin/DynexSDK/blob/main/circuit_example_nbit_adder.ipynb)