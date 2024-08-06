# All About Qubits

## The Notion of Qubit

Quantum computers are a groundbreaking technology with the potential to tackle problems that even the most powerful supercomputers of today cannot solve. Traditional computers, known as classical computers, store and process information in the form of bits. Each bit is a binary unit, capable of being either 0 or 1. This binary system is linked to physical states; for instance, the presence of a voltage in an electronic component can represent these bits. By setting a threshold voltage, any value above the threshold can be interpreted as a bit in state 1, while any value below it represents a bit in state 0.

The power of quantum computers lies in their unique method of representing and manipulating information. Instead of regular bits, quantum computers use quantum bits, or qubits. Like bits, qubits are associated with physical entities, but our focus here will be on their theoretical aspects from a software and algorithms standpoint.

Quantum computing involves manipulating qubits to solve complex problems. To understand quantum computation, we need a framework to describe qubits and the operations we can perform on them. In this section, you will learn about the mathematical foundations of quantum computing. The essential elements we need are:

- A mathematical representation of a qubit's state
- A method to measure a qubit to determine its state
- Techniques to manipulate the qubit's state for computation

### Mathematical Representation of Qubits

Under the hood, the mathematical framework of quantum computing is linear algebra. A qubit is represented by a state, which is a column vector of two elements. The two most basic ones are the analogues of a bit's "0" and "1" state, which are represented by the following two vectors:

![](https://github.com/dynexcoin/DynexSDK/blob/main/img/eq1.png)

This is tedious to write, though, so in quantum computing (and more generally, in quantum mechanics) we use a type of shorthand notation called Dirac notation, or bra-ket notation. The state vector of a qubit is called a ket, the notation for which is |.> What goes in between the | and > is a label to denote particular state. The two states above, in bra-ket notation, are expressed like so:

![](https://github.com/dynexcoin/DynexSDK/blob/main/img/eq2.png)

Quite often, we will see the notation |ψ> which represents a qubit in some arbitrary state labelled by ψ.

Bra-ket notation gets its name for a reason: for every ket, there is an associated bra. A bra is like a ket turned on its side. It is a row vector, where each element in the vector is the complex conjugate of the corresponding element in the ket. (More formally, a bra is the conjugate transpose of a ket.) The notation for bras is the reverse of the notation for kets:

![](https://github.com/dynexcoin/DynexSDK/blob/main/img/eq3.png)

These two states, |0> and |1> are particularly important because they form a basis. In linear algebra, a basis is a set of vectors that spans a vector space; you can write anything else in that space as a linear combination of those basis vectors. Bases must consist of linearly independent vectors. A special case of this is when the basis vectors are orthogonal. Orthogonality can be checked by taking the inner product between two vectors, which is defined by the dot product. The same holds true for qubit states (with a bit of a twist).

The inner product between two qubit states is computed by taking the dot product between the bra of one, and the ket of the other (they combine to form a "bra-ket" expression). We can do so to check that |0> and |1> are orthogonal:

![](https://github.com/dynexcoin/DynexSDK/blob/main/img/eq4.png)

Notice how we simplify the notation when combining a bra and a ket by eliminating one of the vertical lines. Thus, |0> and |1> are orthogonal, and form a basis. This is a special basis called the computational basis, and it is the most commonly-used basis in which to express quantum states.

Another feature of the computational basis is that its states are normalized to have length 1. You can compute the length of a qubit state vector just like you compute the length of a regular 2-dimensional vector; by computing its inner product with itself, and then taking the square root. For example,

![](https://github.com/dynexcoin/DynexSDK/blob/main/img/eq5.png)

When a basis consists of two normalized, orthogonal vectors, is it called an orthonormal basis.

### Superposition

Of course, |0> and |1> are not the only possible states for a qubit (otherwise, they wouldn't be any different than bits!). What makes qubits so special is that they can exist in a superposition state somewhere "between"  and  Mathematically, the state of a qubit in superposition is a linear combination of the basis states,

# Quantum Circuits

# Unitary Matrices

# Quantum Annealing

### References

[1] C. Albornoz, G. Alonso, M. Andrenkov, P. Angara, A. Asadi, A. Ballon, S. Bapat, L. Botelho, I. De Vlugt, O. Di Matteo, P. Downing, P. Finlay, A. Fumagalli, A. Gardhouse, N. Girard, A. Hayes, J. Izaac, R. Janik, T. Kalajdzievski, A. Kanwar Singh, A. Khomchenko, N. Killoran, I. Kurečić, O. Landon-Cardinal, A. Martin, D. Nino, A. Otto, C. Pere, J. Pickering, J. Soni, D. Wakeham, L. Young. PennyLane Codebook. 2024. https://pennylane.ai/codebook