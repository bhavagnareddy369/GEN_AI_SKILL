# Week 8: Scaled Dot-Product Attention and Multi-Head Attention

## Objective
To implement and understand the working of Scaled Dot-Product Attention and Multi-Head Attention mechanisms used in Transformer architectures.

## Tools and Technologies
- Python
- PyTorch
- Google Colab

## Implementation

1. Imported the required Python libraries.
2. Implemented the Scaled Dot-Product Attention mechanism.
3. Calculated attention scores using Query (Q), Key (K), and Value (V) matrices.
4. Scaled the attention scores using the square root of the key dimension.
5. Applied Softmax to calculate attention weights.
6. Implemented the Multi-Head Attention module using PyTorch's `nn.Module`.
7. Created linear projection layers for Query, Key, Value, and Output.
8. Implemented split-head and combine-head operations.
9. Tested self-attention using randomly generated input embeddings.
10. Implemented causal masking using a lower-triangular matrix.

## Experiments
- Tested unmasked self-attention (Encoder-style).
- Observed attention weights and attention outputs.
- Tested causal masking (Decoder/GPT-style).
- Examined input and output tensor shapes.

## Key Concepts
- Scaled Dot-Product Attention
- Query, Key, and Value
- Attention Weights
- Multi-Head Attention
- Self-Attention
- Causal Masking
- Tensor Operations

## Learning Outcome
Understood how attention mechanisms calculate relationships between tokens, how multiple attention heads work in parallel, and how causal masking prevents a token from accessing future tokens.

## File
`week8_colab.ipynb`

