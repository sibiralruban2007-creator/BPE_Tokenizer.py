# -----------------------------
# Step 5: Get Pair Frequencies
# -----------------------------

def get_pair_frequencies(vocab):
    pairs = defaultdict(int)

    for word, freq in vocab.items():
        symbols = word.split()

        for i in range(len(symbols) - 1):
            pair = (symbols[i], symbols[i + 1])
            pairs[pair] += freq

    return pairs


pairs = get_pair_frequencies(vocab)

print("\nPair Frequencies:\n")

for pair, freq in sorted(pairs.items(), key=lambda x: x[1], reverse=True):
    print(pair, ":", freq)

# -----------------------------
# Step 6: Find Most Frequent Pair
# -----------------------------

best_pair = max(pairs, key=pairs.get)

print("\nMost Frequent Pair:")
print(best_pair)
print("Frequency:", pairs[best_pair])

# -----------------------------
# Step 7: Merge Function
# -----------------------------

def merge_pair(pair, vocab):
    new_vocab = {}

    pattern = re.escape(" ".join(pair))
    pattern = re.compile(r'(?<!\S)' + pattern + r'(?!\S)')

    for word in vocab:
        new_word = pattern.sub("".join(pair), word)
        new_vocab[new_word] = vocab[word]

    return new_vocab

# Merge once
vocab = merge_pair(best_pair, vocab)

print("\nVocabulary After Merge:\n")

for word, freq in vocab.items():
    print(f"{word} : {freq}")
