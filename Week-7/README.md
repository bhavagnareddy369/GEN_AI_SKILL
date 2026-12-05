# Week 7: Exploring Language Models and Next-Token Prediction

## Objective
To understand how a language model predicts the next token using logits, softmax probabilities, and tokenization.

## Tools and Technologies
- Python
- PyTorch
- Hugging Face Transformers
- DistilGPT-2
- Google Colab

## Implementation

1. Installed the required libraries: Transformers and PyTorch.
2. Loaded the DistilGPT-2 pretrained language model and tokenizer.
3. Set the model to evaluation mode.
4. Implemented a function to inspect next-token predictions.
5. Performed a forward pass to obtain logits.
6. Applied the Softmax function to convert logits into probabilities.
7. Used Top-K selection to identify the most probable next tokens.
8. Displayed token rankings, token IDs, raw logits, and probabilities.

## Experiments
- Tested next-token prediction using the prompt: "The capital of France is".
- Tested a factual completion: "Water boils at 100 degrees".
- Tested an open-ended creative prompt: "Once upon a time, there was a".

## Key Concepts
- Tokenization
- Language Models
- Forward Pass
- Logits
- Softmax
- Probability Distribution
- Top-K Sampling

## Learning Outcome
Understood how pretrained language models process text and predict possible next tokens based on probability distributions.

## File
`week7_colab.ipynb`

