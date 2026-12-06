Step 1: Frequency Table

First, count the total number of characters and the frequency of each unique character in the message:
• Total characters (\(N\)): \(31\)

Character	Frequency (\(f\))
A	3
D	5
B	7
C	7
E	9


a) Draw Huffman Graph (Tree) [4 Marks]

1. Combine the two smallest frequencies: Combine A (3) and D (5) to form an internal node AD (8).
	• Remaining nodes: B (7), C (7), AD (8), E (9)
2. Combine the next two smallest frequencies: Combine B (7) and C (7) to form an internal node BC (14).
	• Remaining nodes: AD (8), E (9), BC (14)
3. Combine the next two smallest frequencies: Combine AD (8) and E (9) to form an internal node ADE (17).
	• Remaining nodes: BC (14), ADE (17)
4. Combine the final two nodes: Combine BC (14) and ADE (17) to form the root node (31).
Assign 0 to left branches and 1 to right branches:
text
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
Use code with caution.

b) Number of Bits Required for Huffman Encoding [4 Marks]

From the Huffman tree above, determine the binary code and bit length for each character:

Character	Frequency (\(f\))	Huffman Code	Code Length (\(l\))	Total Bits (\(f \times l\))
A	3	100	3	\(3 \times 3 = 9\)
B	7	00	2	\(7 \times 2 = 14\)
C	7	01	2	\(7 \times 2 = 14\)
D	5	101	3	\(5 \times 3 = 15\)
E	9	11	2	\(9 \times 2 = 18\)
Total	31	—	—	70

\(\text{Total\ Bits}=9+14+14+15+18=70\text{\ bits}\)
✅ Answer: 70 bits are required to encode the message.

c) Average Bits Required to Represent a Character [2 Marks]

\(\text{Average\ Bits\ per\ Character}=\frac{\text{Total\ Bits\ Required}}{\text{Total\ Number\ of\ Characters}}\)
\(\text{Average\ Bits\ per\ Character}=\frac{70}{31}\approx 2.26\text{\ bits/character}\)
✅ Answer: 2.26 bits (or \(\frac{70}{31}\) bits) are required on average to represent a character.

