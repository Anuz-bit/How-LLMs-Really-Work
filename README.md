<p align="center">
  <img src="assets/banner.svg" alt="How LLMs Really Work Banner">
</p>

# How LLMs Really Work

> "What actually happens inside ChatGPT after I press Enter?"

Welcome to the journey.

This is not documentation. These are not lecture notes. This is a beginner-friendly mini-book designed to demystify one of the most powerful technologies of our generation: Large Language Models (LLMs).

---

## Why read this instead of watching a YouTube video?

You can watch a 10-minute video explaining that "AI predicts the next word." But knowing a fact is not the same as *understanding* it. 

Most resources ask you to memorize definitions: *What is a Transformer? What is Attention? What is an Embedding?*

This repository takes a different approach. We teach **intuition first, implementation second**.

If you spend two hours reading this repository, you will not just know *what* these components are—you will intuitively understand *why* they must exist. You will watch a single prompt travel from the moment you hit Enter, all the way down into the math, and back out as a generated response. 

No heavy math. No academic jargon. Just clear, visual, step-by-step explanations.

---

## The Pipeline (Our Journey)

This entire repository follows one prompt: `"Explain Black Holes"`.

Here is the path we will take together:

```text
User Prompt: "Explain Black Holes"
       ↓
   Characters    (Computers can't read text)
       ↓
     Tokens      (Chopping text into meaningful chunks)
       ↓
    Token IDs    (Assigning numbers to chunks)
       ↓
   Embeddings    (Mapping numbers to concepts in space)
       ↓
   Attention     (Words looking at other words for context)
       ↓
  Transformers   (The engine processing relationships)
       ↓
 Probabilities   (Guessing the next word)
       ↓
    Sampling     (Choosing the next word)
       ↓
     Output      (ChatGPT replies to you)
```

---

## The Roadmap

1. [Introduction](00_Introduction.md)
2. [Why AI Feels Like a Black Box](01_Why_AI_Feels_Like_a_Black_Box.md)
3. [How Computers Read Text](02_How_Computers_Read_Text.md)
4. [Tokens](03_Tokens.md)
5. [Embeddings](04_Embeddings.md)
6. [Attention](05_Attention.md)
7. [Transformer Layers](06_Transformer_Layers.md)
8. [Next Token Prediction](07_Next_Token_Prediction.md)
9. [Sampling](08_Sampling.md)
10. [Training vs Inference](09_Training_vs_Inference.md)
11. [Why LLMs Hallucinate](10_Why_LLMs_Hallucinate.md)
12. [Interpretability](11_Interpretability.md)
13. [Common Myths](12_Common_Myths.md)

**Reference Materials:**
- [Repository Map](Repository_Map.md) - How everything connects.
- [LLM Pipeline](LLM_Pipeline.md) - A one-page visual cheat sheet.
- [Glossary](Glossary.md) - Plain-English definitions.
- [Further Reading](Further_Reading.md) - Where to go next.

---

## Contribution Guide

Found a typo? Think an explanation could be clearer? We welcome contributions!
1. Keep the tone conversational, humble, and accessible.
2. Stick to the established chapter structure.
3. Ensure new examples use the `"Explain Black Holes"` prompt for consistency.

---
