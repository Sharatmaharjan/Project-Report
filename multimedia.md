# 1. Run Length Encoding (RLE)

**Given String:** `aaabbbcccddde`

## a. Run Length Encoded Version (2.5 Marks)

Run Length Encoding (RLE) is a lossless compression technique that replaces consecutive repeated characters with the character and its frequency (count).

### Frequency Table

| Character | Frequency |
|---|---:|
| a | 3 |
| b | 3 |
| c | 3 |
| d | 3 |
| e | 1 |

### RLE Output

Each character is represented by its count followed by the character.

**Encoded String:**

`3a3b3c3d1e`

---

## b. Compression Ratio (2.5 Marks)

**Formula:**

$$
\text{Compression Ratio} =
\frac{\text{Original Size}}{\text{Compressed Size}}
$$

- Original string size = **13 characters**
- Compressed string size = **10 characters** (5 count-character pairs)

Substituting the values:

$$
=\frac{13}{10}
$$

$$
=\boxed{1.3:1}
$$

### Final Answer

**Compression Ratio = 1.3 : 1**

**Note:** This calculation assumes each count and character occupies one character of storage (1 byte per character).

---

# 2. Huffman Encoding (2026)

**Given Message:** `AABBBBABBBCCCCDDDEEEECCCEEDDEEE`

## Step 1: Frequency Table

First, count the total number of characters and the frequency of each unique character in the message.

- **Total characters (N):** 31

| Character | Frequency (f) |
|---|---:|
| A | 3 |
| D | 5 |
| B | 7 |
| C | 7 |
| E | 9 |
| **Total** | **31** |

---

## a) Draw Huffman Graph (Tree) [4 Marks]

Combine the two smallest frequencies repeatedly until only one node remains.

1. Combine **A (3)** and **D (5)** to form an internal node **AD (8)**.
   - Remaining nodes: B (7), C (7), AD (8), E (9)

2. Combine **B (7)** and **C (7)** to form an internal node **BC (14)**.
   - Remaining nodes: AD (8), E (9), BC (14)

3. Combine **AD (8)** and **E (9)** to form an internal node **ADE (17)**.
   - Remaining nodes: BC (14), ADE (17)

4. Combine **BC (14)** and **ADE (17)** to form the root node **(31)**.

Assign **0** to left branches and **1** to right branches.

### Huffman Tree

```text
                [31]
               /    \
             0/      \1
             /        \
          [14]        [17]
          /  \        /  \
        0/    \1    0/    \1
        /      \    /      \
      B(7)    C(7) [8]     E(9)
                   / \
                 0/   \1
                 /     \
               A(3)    D(5)
```

---

## b) Number of Bits Required for Huffman Encoding [4 Marks]

From the Huffman tree above, determine the binary code and bit length for each character.

| Character | Frequency (f) | Huffman Code | Code Length (l) | Total Bits (f × l) |
|---|---:|---|---:|---:|
| A | 3 | `100` | 3 | 3 × 3 = 9 |
| B | 7 | `00` | 2 | 7 × 2 = 14 |
| C | 7 | `01` | 2 | 7 × 2 = 14 |
| D | 5 | `101` | 3 | 5 × 3 = 15 |
| E | 9 | `11` | 2 | 9 × 2 = 18 |
| **Total** | **31** | — | — | **70** |

**Total Bits:**

Total Bits = 9 + 14 + 14 + 15 + 18

**Answer: 70 bits**

---

## c) Average Bits Required to Represent a Character [2 Marks]

**Formula:**

Average Bits per Character = Total Bits Required / Total Number of Characters

Substituting the values:

Average Bits per Character = 70 / 31

Average Bits per Character ≈ 2.26 bits/character

**Answer: 2.26 bits per character**

---

## Final Answers

| Question | Answer |
|---|---|
| (a) Huffman Graph | Tree shown above |
| (b) Total bits required | **70 bits** |
| (c) Average bits per character | **2.26 bits/character** |
