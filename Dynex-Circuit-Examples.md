# Simple Circuit Examples

The quantum circuit performs a sequence of operations on two qubits:

![](https://github.com/dynexcoin/DynexSDK/blob/main/img/c_simple.png)

1. **RX Gate**: The first qubit is rotated around the X-axis by an angle of 𝜋 radians, effectively flipping its state.
2. **RY Gate**: The second qubit is rotated around the Y-axis by 𝜋 radians, also flipping its state.
3. **CNOT Gate**: A controlled-NOT gate entangles the two qubits, flipping the second qubit only if the first qubit is in the |1⟩ state.
4. **Hadamard Gate**: The first qubit is then placed into a superposition of states.

The circuit concludes by returning the full quantum state of the system, which will be an entangled state reflecting the operations applied.

- [PennyLane Circuit on Dynex](https://github.com/dynexcoin/DynexSDK/blob/main/circuit_example_pennylane.ipynb)
- [OpenQASM Circuit on Dynex](https://github.com/dynexcoin/DynexSDK/blob/main/circuit_example_openqasm.ipynb)
- [Qiskit Circuit on Dynex](https://github.com/dynexcoin/DynexSDK/blob/main/circuit_example_qiskit.ipynb)

# Medium Sized Circuit Example

This quantum circuit involves three qubits and performs a sequence of operations designed to create an entangled state and manipulate the qubits in various ways:

![](https://github.com/dynexcoin/DynexSDK/blob/main/img/c_medium.png)

1. **Hadamard Gate**: The first qubit is placed into a superposition.
2. **CNOT Gate**: Entangles the first and second qubits.
3. **RX Gate**: Rotates the second qubit around the X-axis by 0.3 radians.
4. **CRZ Gate**: Applies a controlled-Z rotation between the first and second qubits by 0.1 radians.
5. **T Gate**: Applies a π/8 phase shift to the second qubit.
6. **Toffoli Gate**: A controlled-controlled-NOT gate that flips the third qubit if both the first and second qubits are in the |1⟩ state.
7. **SWAP Gate**: Swaps the states of the second and third qubits.

The circuit concludes by returning the final quantum state, reflecting the complex interactions and entanglement between the qubits.

- [Medium Sized Circuit](https://github.com/dynexcoin/DynexSDK/blob/main/circuit_example_medium.ipynb)

# Complex Circuit Example (1)

This quantum circuit operates on four qubits and applies a series of complex operations to create an entangled and manipulated quantum state:

![](https://github.com/dynexcoin/DynexSDK/blob/main/img/c_complex1.png)

1. **Hadamard Gates**: Each qubit is placed in a superposition state.
2. **CNOT Gates**: These gates entangle the qubits sequentially from qubit 0 to qubit 3.
3. **Single-Qubit Rotations**: RX, RY, and RZ gates rotate the qubits by specific angles given in params.
4. **Controlled-Z Gate**: Introduces phase entanglement between qubits 0 and 2.
5. **Controlled-RZ Gate**: Adds a phase rotation to qubit 3, controlled by qubit 1.
6. **Toffoli Gate**: A controlled-controlled-NOT that flips qubit 3 based on the states of qubits 0 and 2.
7. **SWAP Gates**: Swap the states of qubits 0 with 3 and 1 with 2.
8. **Additional Controlled-RZ and CRY Gates**: These gates introduce further controlled rotations between qubits.

The circuit concludes by returning the final quantum state, which is highly entangled and complex due to the sequence of operations applied.

- [Complex Circuit on Dynex (1)](https://github.com/dynexcoin/DynexSDK/blob/main/circuit_example_complex_1.ipynb)

# Complex Circuit Example (2)

This complex quantum circuit operates on 12 qubits, executing a series of operations designed to create intricate entanglements and rotations:

![](https://github.com/dynexcoin/DynexSDK/blob/main/img/c_complex2.png)

1. **Hadamard Gates**: Each qubit is placed in superposition.
2. **CNOT Gates**: Pairs of qubits are entangled across the register.
3. **Single-Qubit Rotations**: RX, RY, and RZ gates are applied to each qubit according to the specified parameters.
4. **Controlled Operations**: CZ and CRZ gates add phase entanglements, while Toffoli gates introduce more complex three-qubit interactions.
5. **SWAP Gates**: Several pairs of qubits are swapped to redistribute their states.

The circuit culminates in a highly entangled quantum state with complex interdependencies among the qubits, returned by `qml.state()`.

- [Complex Circuit on Dynex (2)](https://github.com/dynexcoin/DynexSDK/blob/main/circuit_example_complex_2.ipynb)

# 13 Qubit Full Adder Example

This quantum circuit implements a 13-bit full adder using quantum gates. The circuit operates as follows:

![](https://github.com/dynexcoin/DynexSDK/blob/main/img/c_fulladder.png)

1. **BasisEmbedding**: The integer a is encoded into the quantum states of the qubits.
2. **Quantum Fourier Transform (QFT)**: The QFT is applied to transform the quantum state into the Fourier basis, preparing the qubits for the addition operation.
3. **Kfourier Function**: This function applies a phase shift to each qubit based on the integer b, effectively adding `b` to `a` in the Fourier domain.
4. **Inverse QFT (Adjoint QFT)**: The inverse QFT is applied to bring the qubits back to the computational basis, where the result of the addition is now encoded.

The circuit can return either the full quantum state or a sampled measurement result, depending on the `state` parameter. This implementation efficiently adds two large binary numbers using the principles of quantum computing, leveraging the Fourier transform for phase encoding and addition.

- [13 Qubit nBit Full Adder on Dynex](https://github.com/dynexcoin/DynexSDK/blob/main/circuit_example_nbit_adder.ipynb)

# Simple Grover Integer Factorisation Circuit

This quantum circuit implements [Grover's algorithm](https://en.wikipedia.org/wiki/Grover%27s_algorithm) for integer factorization using quantum gates. The circuit involves several qubit registers: `wires_p` and `wires_q` represent the prime factors, while `wires_solution` stores the product. Here's a breakdown of the operations:

![](https://github.com/dynexcoin/DynexSDK/blob/main/img/c_grover.png)

1. **Hadamard Gates**: Apply superposition to all qubits in `wires_p` and `wires_q`.
2. **Multiplication Function**: This function uses the Quantum Fourier Transform (QFT) and controlled rotations (Kfourier) to multiply the values in `wires_p` and `wires_q`, storing the result in `wires_solution`.
3. **FlipSign and Grover's Operator**: These operations perform the amplitude amplification, essential for Grover's search algorithm, to iteratively enhance the probability of measuring the correct factors.

The circuit returns the probabilities of each possible combination of factors after the Grover iterations. This process leverages the power of quantum parallelism and Grover's algorithm to factorize the integer `n`.

- [Simple Grover Integer Factorisation Circuit](https://github.com/dynexcoin/DynexSDK/blob/main/circuit_example_grover.ipynb)

# Simple Shor Integer Factorisation Circuit

This [Shor’s algorithm](https://en.wikipedia.org/wiki/Shor%27s_algorithm) circuit is designed to factorize an integer 𝑁 using quantum computation, particularly by finding the period (or order) of a modular function. Here's how it works:

![](https://github.com/dynexcoin/DynexSDK/blob/main/img/c_shor.png)

1. **Quantum State Preparation**: The circuit prepares a superposition of states using Hadamard gates on the qubits responsible for estimating the period (estimate qubits). The last target qubit is initialized in the |1⟩ state using a Pauli-X gate.

2. **Controlled Unitaries**: Controlled operations apply powers of a unitary matrix 𝑈𝑁𝐴 (constructed from the integers 𝑎 and 𝑁) to the target qubits, controlled by the estimate qubits. These operations encode the modular exponentiation function into the quantum state.

3. **Inverse Quantum Fourier Transform (QFT)**: The inverse QFT is applied to the estimate qubits to extract the phase information, which is related to the period of the function.

4. **Measurement**: The circuit samples the final state, which provides information about the period.

5. **Post-Processing**: The sampled result is used to calculate the period, from which the factors of 𝑁 are derived.

Shor’s algorithm leverages quantum parallelism and the QFT to efficiently factorize large integers, a problem that is classically hard but feasible with quantum computing. This circuit is a practical implementation of Shor’s algorithm, targeting specific numbers like 𝑁=35 with a randomly chosen base 𝑎=12. The algorithm iteratively searches for the period 𝑟, and once found, uses it to derive the prime factors of 𝑁.

- [Simple Shor Integer Factorisation Circuit](https://github.com/dynexcoin/DynexSDK/blob/main/circuit_example_shor.ipynb)

# Quantum Self-Attention Transformer

The Quantum Self-Attention Transformer leverages the principles of quantum computing to perform tasks typically handled by classical transformers, particularly in the domain of NLP and LLM. Classical transformers rely heavily on the self-attention mechanism, which allows the model to weigh the importance of different words in a sentence when making predictions or generating new text.

![](https://github.com/dynexcoin/DynexSDK/blob/main/img/c_transformer.png)

The quantum self-attention transformer circuit is designed to process word embeddings derived from sentences and generate new sentences based on quantum operations. The circuit begins by embedding the binary representation of input vectors into quantum states, followed by multiple layers of rotation and controlled gates to capture complex relationships between the inputs. After applying the Quantum Fourier Transform (QFT) and Grover's operator, the circuit uses a combination of Hadamard, T, and rotation gates to further process the information. The final output is a set of expectation values, which are processed with softmax to generate attention-weighted outputs. These outputs are then used to generate a new sentence by combining the embeddings with word vectors similar to the quantum-generated outputs, ensuring a coherent and contextually relevant sentence.

1. **Tokenization and Embedding**: The sentences are tokenized into individual words and converted to lower case. Each word is then converted into an 8-dimensional vector using the Word2Vec model.

2. **Quantum Circuit Initialization**: The circuit initializes 8 qubits, corresponding to the 8 dimensions of the word embeddings.
The binary representation of each embedding vector (depending on whether each component is positive or negative) is encoded into the quantum state using qml.BasisEmbedding.

3. **Quantum Self-Attention Layers**:
**Rotation Layers**: For three layers, RX, RY, and RZ rotations are applied to each qubit based on the input embedding values. This step manipulates the quantum state to capture complex relationships between different features of the word embeddings.
**Entanglement**: Controlled rotations (CRZ) and CNOT gates are applied between pairs of qubits, further entangling them and allowing for the quantum circuit to process interactions between different components of the input vectors.

4. **Fourier Transform and Grover's Operator**: The **Quantum Fourier Transform (QFT)** is applied, followed by its adjoint to shift the quantum states into a frequency domain and back. **Grover's Operator** is used to amplify the correct quantum states, which helps in focusing on the most relevant features or aspects of the inputs.

5. **Final Quantum Operations**: A combination of Hadamard gates, T gates, and RZ rotations is applied to each qubit to further manipulate the quantum state, making it ready for measurement.

6. **Measurement and Attention Weights**: The circuit outputs the expectation values of each qubit in the Z-basis. These values are processed through a softmax function to obtain attention weights, which indicate the importance of each word in the context of the sentence.

7. **Sentence Generation**: The attention-weighted outputs are combined with the original word embeddings to generate a new sentence. The algorithm selects words with the highest similarity to the quantum-processed embeddings, resulting in a contextually relevant sentence generated based on the original input sentence.

This circuit essentially uses quantum computation to perform the role of attention in a transformer model, which is crucial for tasks like natural language processing, where understanding the importance of different words in a sentence is key to generating meaningful text. The quantum approach aims to leverage the potential speedups and parallelism inherent in quantum computing to perform these tasks more efficiently.

- [Quantum Self-Attention Transformer](https://github.com/dynexcoin/DynexSDK/blob/main/circuit_example_quantum_transformer.ipynb)