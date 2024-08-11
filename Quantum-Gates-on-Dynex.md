# Pauli-X and RX Gate

The Pauli-X gate (also known as the NOT gate) flips the qubit state. This means X|0⟩ = |1⟩ and X|1⟩ = |0⟩.

# Pauli-Y and RY Gate

The Pauli-Y gate introduces a phase flip and then a bit flip. This means Y |0⟩ = i|1⟩ and Y |1⟩ = −i|0⟩.

# Pauli-Z and RZ Gate

The Pauli-Z gate flips the phase of the qubit. This means Z|0⟩ = |0⟩ and Z|1⟩ = −|1⟩.

# Controlled-NOT (CNOT) Gate

The CNOT gate negates the target qubit if and only if the control qubit is 1. 

The truth table for the CNOT gate is:
| Control | Target | Control (out) | Target (out) |
| ------- | ------ | ------------- | ------------ |
|0|0|0|0| 
|0|1|0|1| 
|1|0|1|1| 
|1|1|1|0|

# Toffoli Gate
The Toffoli gate (also known as the CCNOT gate) flips the third bit if and only if the first two bits are both 1. 

The truth table for the Toffoli gate is:
| Control 1 | Control 2 | Target | Control 1 (out) | Control 2 (out) | Target (out) |
| --------- | --------- | ------ | --------------- | --------------- | ------------ |
|0|0|0|0|0|0| 
|0|0|1|0|0|1| 
|0|1|0|0|1|0| 
|0|1|1|0|1|1| 
|1|0|0|1|0|0| 
|1|0|1|1|0|1| 
|1|1|0|1|1|1| 
|1|1|1|1|1|0|

# Fredkin (SWAP) Gate

The Fredkin gate swaps the last two bits if and only if the first bit is 1. 

The truth table for the Fredkin gate is:
| Control | Target 1 | Target 2 | Control (out) | Target 1 (out) | Target 2 (out) |
| ------- | -------- | -------- | ------------- | -------------- | -------------- |
|0|0|0|0|0|0| 
|0|0|1|0|0|1| 
|0|1|0|0|1|0| 
|0|1|1|0|1|1| 
|1|0|0|1|0|0| 
|1|0|1|1|1|0| 
|1|1|0|1|0|1| 
|1|1|1|1|1|1|

