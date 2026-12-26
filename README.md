# GPT from Scratch

Documenting my journey building a GPT model from scratch, guided by:

- **Video:** [Let's build GPT: from scratch, in code, spelled out](https://www.youtube.com/watch?v=kCc8FmEb1nY) by Andrej Karpathy
- **Paper:** [Attention Is All You Need](https://arxiv.org/abs/1706.03762) (Vaswani et al., 2017)

---

## Journey Log

### Day 1: Reading and Exploring Data — December 26, 2026

**Overview & Objective**
- **GPT (Generative Pre-trained Transformer)** is a language model designed to complete sequences by predicting output tokens from a given input sequence.
- Its underlying neural network architecture—the **Transformer**—originates from *Attention Is All You Need* (2017) and serves as the core architecture behind systems like ChatGPT.
- Rather than replicating a production-scale assistant, the goal of this project is to build and train a **character-level Transformer** language model on the **Tiny Shakespeare** dataset (`input.txt`, a concatenation of Shakespeare's works).

**Work Completed**
1. **Environment Setup:** Configured Google Colab and linked it to this GitHub repository.
2. **Dataset Acquisition:** Downloaded and added the Tiny Shakespeare corpus (`input.txt`) to the repository.
3. **Vocabulary Extraction:** Extracted all unique characters appearing in the dataset in sorted order:
   ```python
   chars = sorted(list(set(text)))
   vocab_size = len(chars)
   ```
   - `set()` — removes duplicates and returns the unique characters as an unordered set (`{...}`).
   - `list()` — converts the set into a list.
   - `sorted()` — returns the elements sorted in ascending order (alphabetical / Unicode code point order).
4. **Vocabulary Size:** Computed `vocab_size` by taking the length of `chars`.
