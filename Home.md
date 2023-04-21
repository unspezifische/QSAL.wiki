Welcome to the QSAL wiki!

QSAL stands for Quantum-Safe AI Linux.

One of the key features of this OS is its use of quantum-secure encryption by default.

Lattice-based cryptography is a promising approach for quantum-safe vector-based encryption. Lattice-based encryption schemes use mathematical structures called lattices to generate encryption keys and perform encryption and decryption operations.

Some specific tools and techniques for quantum-safe vector-based encryption that will be implemented include:

1. Lattice-based encryption schemes: Several lattice-based encryption schemes have been proposed for quantum-safe encryption, including the Learning With Errors (LWE) and Ring-LWE schemes. The HElib and Microsoft SEAL libraries are examples of software libraries that implement lattice-based cryptography.

2. Quantum-safe hashing: Hash functions are an important component of many cryptographic algorithms, and quantum-safe hash functions have been proposed to ensure that the hash function cannot be broken by a quantum computer. The SHA-3 algorithm is an example of a quantum-safe hash function.

3. Post-quantum encryption: Post-quantum encryption schemes are designed to be resistant to attacks from both classical and quantum computers. Examples include the NTRU and McEliece encryption schemes.

The following lattice-based encryption libraries are under consideration for use in this project:

1. Microsoft SEAL: Microsoft SEAL (Simple Encrypted Arithmetic Library) is a software library that provides a set of tools for performing homomorphic encryption using the BFV and CKKS lattice-based encryption schemes. It is written in C++ and provides a high-level interface for performing homomorphic encryption operations.

2. TFHE: TFHE (Fully Homomorphic Encryption over Torus) is a software library that implements fully homomorphic encryption using the GSW and LTV lattice-based encryption schemes. It is written in C++ and provides a low-level interface for performing homomorphic encryption operations.

3. liboqs: liboqs (Open Quantum Safe) is an open-source library that provides implementations of several post-quantum encryption and key exchange algorithms, including lattice-based encryption schemes like LWE and Ring-LWE. It is written in C and provides a high-level interface for performing encryption and decryption operations.

Each library provides different levels of abstraction and support different lattice-based encryption schemes. A prototype or test case may be developed to determine which library is best suited for the project.

The OS will also include a vector database integrated into the file system, locally-hosted of course, for providing context to LLMs or other types of AI models. While several vector databases are available, including Apache Cassandra, Faiss, and Milvus, a specific vector database has not yet been selected.

It is theoretically possible to implement an entire filesystem for an OS using vectors, but it would be a challenging task. While vectors can be used to represent and store data, they are not well-suited for some of the other tasks required by a filesystem. Therefore, while vectors can be used as one component of a filesystem, it is unlikely that they could be used to replace the entire filesystem. In which case, vector-based indexing of directories would be utilized instead.

The goal of this project is to create an open-source, quantum-safe operating system that is also AI-ready. The project will begin with a Debian "minimal installation" and the necessary software libraries will be added and configured as needed. Test cases and prototypes will be developed to determine which libraries are best suited for the project. A self-test and self-diagnostic tool will be included in the OS to allow users to verify that everything is running correctly.
