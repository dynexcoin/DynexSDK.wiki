To enable quantum gate circuits in the Dynex SDK, the following imports are required:

```
import dynex
import dynex_circuit
```

The dynex_circuit class requires the [PennyLane](https://pypi.org/project/PennyLane/) package to be installed (`pip install pennylane`), if you are working with Qiskit, you need [Qiskit package](https://pypi.org/project/qiskit/) installed (`pip install qiskit`) and the [PennyLane Qiskit Plugin](https://pypi.org/project/PennyLane-qiskit/) (`pip install pennylane-qiskit`). Working with [OpenQASM](https://openqasm.com/) circuits does not require additional plugins to be installed because these are based on text file instructions.