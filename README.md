# Binary Huffman Coding in MATLAB

This project is a MATLAB implementation of **binary Huffman coding**. It generates a variable-length binary code for a set of source symbols based on their probabilities.

The script takes a probability distribution as input, constructs the Huffman codewords, and displays a table matching each symbol probability with its corresponding binary code.

## How It Works

The implementation follows the main steps of the Huffman coding algorithm:

1. **Enter the probability distribution.** The user provides the probability of each source symbol in the `Probability_inputs` vector.
2. **Validate the probabilities.** The script checks that no probability is negative or greater than 1, and that the sum of all probabilities is equal to 1.
3. **Sort the probabilities.** The values are arranged in descending order.
4. **Build the Huffman tree.** The two smallest probabilities are combined into a single value. The resulting value is inserted back into the sorted distribution. This process is repeated until only two values remain.
5. **Assign binary codewords.** The final two entries are assigned `0` and `1`. The script then works backward through the combination steps to build the codeword for each original probability.
6. **Display the result.** MATLAB displays a table containing the symbol probabilities and their generated binary Huffman codes.

## Input

Edit the `Probability_inputs` vector near the beginning of `Binary_Huffman_code.m` to provide your own probability distribution.

The example included in the script is:

```matlab
Probability_inputs = [0.3, 0.35, 0.1, 0.2, 0.005, 0.04, 0.005];
```

Each vector element represents the probability of one source symbol. The example contains seven symbols, and the probabilities sum to 1.

The current implementation expects:
- Every probability to be between 0 and 1, inclusive.
- The sum of all probabilities to equal 1.
- A valid probability vector for the intended set of source symbols.

The script does not normalize the input probabilities automatically.

## Output

After a successful run, the MATLAB Command Window displays a table with two columns:

| Column | Description |
| --- | --- |
| `Symbol_probability` | The probability associated with each source symbol. |
| `Binary_Huffman_code` | The binary Huffman codeword generated for that probability. |

The probability values are used as the symbol identifiers in the displayed table because the script does not define separate character or symbol labels.

## How to Run

1. Download or clone this repository.
2. Open `Binary_Huffman_code.m` in MATLAB.
3. Edit `Probability_inputs` with the probabilities you want to use.
4. Run the script.
5. Check the generated table in the MATLAB Command Window.

## Requirements

- MATLAB with support for string arrays and the `table` data type.

No external toolbox is explicitly called by the script.

## Scope

This project focuses on **constructing binary Huffman codewords from symbol probabilities**. The current script does not take an input message, encode text into a bitstream, or decode a bitstream. It produces the code table that could be used as the basis for those operations.

## Repository File

- `Binary_Huffman_code.m` — MATLAB script for probability validation, Huffman code construction, and displaying the generated code table.
