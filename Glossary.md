# Glossary

A beginner-friendly dictionary for all the AI terms used in this repository.

### A
- **Attention (Self-Attention):** The mechanism that allows tokens to look at surrounding tokens in a sentence to understand context (e.g., distinguishing "bank" as money vs water).
- **Autoregressive:** Generating output one step at a time, using the previous output as the input for the next step.
- **Autoencoder:** A secondary neural network used in Interpretability research to map internal patterns.

### E
- **Embedding:** A long list of numbers (vector coordinates) that represents the mathematical "meaning" of a token in high-dimensional space.
- **Event Horizon:** (In astrophysics) The boundary of a black hole. (Used in our ongoing example!).

### F
- **Feature:** A distinct, human-understandable concept (like "Golden Gate Bridge" or "Deception") represented by a specific pattern of activating neurons inside the AI.
- **Feed-Forward Network (FFN):** The part of the Transformer layer that processes logic and stores the facts learned during training.
- **Fine-Tuning:** A smaller, secondary training phase used to teach a pre-trained model a specific skill or tone.

### G
- **Greedy Decoding:** A sampling method where the model always picks the single most probable next token. Results in robotic, repetitive text. (Equivalent to Temperature = 0).

### H
- **Hallucination:** When an AI generates false or invented information with high confidence because it is statistically probable, not factually true.

### I
- **Inference:** The act of *using* the AI. The model takes your prompt and generates a response using its frozen, pre-trained weights. It does not learn during this phase.
- **Interpretability (Mechanistic):** The field of science dedicated to looking inside the "Black Box" of an AI to understand exactly how it makes decisions.

### L
- **LLM (Large Language Model):** An AI model trained on vast amounts of text, designed to predict the next token.
- **Logits:** The raw, un-normalized scores the model produces for every possible next token before they are turned into percentages.

### P
- **Parameter (Weight):** The billions of numbers inside the neural network that are adjusted during training. This is the model's "brain tissue."
- **Pre-Training:** The massive, expensive, months-long phase where the model reads the internet to learn language and facts.

### R
- **RAG (Retrieval-Augmented Generation):** A technique to stop hallucinations by fetching verified documents (like PDFs) and pasting them into the prompt so the AI can read them.

### S
- **Sampling:** The process of rolling a weighted mathematical die to choose the next token based on its probabilities.
- **Softmax:** A mathematical function that converts raw scores (logits) into a probability distribution (percentages that add up to 100%).

### T
- **Temperature:** A setting that controls creativity. High temperature flattens probabilities (more creative/random). Low temperature sharpens them (more robotic/predictable).
- **Token:** A chunk of characters (usually parts of a word) that acts as the fundamental building block of text for an AI.
- **Tokenizer:** The software that chops text into tokens and assigns them ID numbers.
- **Transformer:** The deep neural network architecture invented in 2017 that powers almost all modern AI, relying heavily on the Attention mechanism.
