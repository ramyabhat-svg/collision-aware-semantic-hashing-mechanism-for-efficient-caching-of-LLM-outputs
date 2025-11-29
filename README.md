This project simulates a lightweight, collision-aware semantic hashing system designed to improve the efficiency of LLM-based applications. It demonstrates how semantic embeddings, PCA-based hashing, and collision detection can reduce redundant computation.
Each input text is converted into:

Sentence Embedding (using MiniLM)

Reduced Vector (using PCA)

Binary Semantic Hash (sign-based 16-bit hash)

This hash acts as a compact representation of meaning.
Sentences with similar semantics generate similar hashes.

If two different inputs generate the same hash (collision), the system checks cosine similarity to detect whether they truly mean the same thing or not. Different meanings are stored separately — making the system collision-aware.
