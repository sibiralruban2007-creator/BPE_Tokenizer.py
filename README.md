from collections import Counter, defaultdict
import re

# -----------------------------
# Step 1: Create Corpus
# -----------------------------

corpus = [
    "artificial",
    "intelligence",
    "machine",
    "learning",
    "computer",
    "vision",
    "language",
    "processing",
    "python",
    "programming",
    "algorithm",
    "encoder",
    "decoder",
    "tokenization",
    "embedding",
    "attention",
    "transformer",
    "chatbot",
    "dataset",
    "prediction"
]

# Save corpus to a text file
with open("corpus.txt", "w") as file:
    for word in corpus:
        file.write(word + "\n")

print("Corpus created successfully!")

# -----------------------------
# Step 2: Read Corpus
# -----------------------------

with open("corpus.txt", "r") as file:
    words = [line.strip() for line in file]

print(words)

# -----------------------------
# Step 3: Preprocess
# -----------------------------

words = [word.lower() for word in words]

print(words)

# -----------------------------
# Step 4: Build Initial Vocabulary
# -----------------------------

vocab = Counter()

for word in words:
    chars = " ".join(list(word)) + " </w>"
    vocab[chars] += 1

print("\nInitial Vocabulary:\n")

for word, freq in vocab.items():
    print(f"{word} : {freq}")
