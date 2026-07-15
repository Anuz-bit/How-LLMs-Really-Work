# LLM Cheat Sheet

A quick reference guide for the most important concepts, settings, and terminology in Large Language Models.

## The Architecture
- **Autoregressive Generation:** The process of predicting text exactly one token at a time, feeding the output back in as the new input.
- **Parameters (Weights):** The billions of numbers inside the neural network that store the model's "knowledge."
- **Context Window:** The maximum number of tokens a model can remember in a single conversation. If you exceed it, the model "forgets" the beginning of the chat.

## The Generation Settings (Knobs)
If you are using an AI API, you can control the output using these settings:

- **Temperature:** Controls creativity.
  - `0.0`: Completely predictable. Always picks the #1 word. Good for coding/data extraction.
  - `0.7`: Balanced. Good for writing and chatting.
  - `1.0+`: Highly creative, but risky. Can output gibberish.
- **Top-p (Nucleus Sampling):** Cuts off the bottom of the probability list. `0.9` means "only consider the top words whose probabilities add up to 90%."
- **Top-k:** Cuts off the bottom of the list by rank. `50` means "only ever look at the top 50 words, delete the rest."
- **Max Tokens:** A hard limit on how many tokens the model is allowed to generate before it stops.

## The Problems
- **Hallucinations (Confabulation):** When the model generates grammatically perfect but factually incorrect information because it is predicting probabilities, not looking up facts.
- **Tokenization Errors:** AI struggles with spelling, rhyming, and counting letters because it sees token IDs, not individual characters.
- **Knowledge Cutoff:** Because models are frozen after training, they do not know about current events.

## Prompting Tips (Based on Architecture)
- **Give Context:** Because of Attention, the more context you provide, the better the model understands your intent.
- **Ask it to "Think step-by-step":** Because it generates one word at a time, forcing it to write out its logic *first* gives it a better mathematical foundation to generate the final answer *second*.
- **Use RAG:** If you need factual accuracy, provide the facts in the prompt. Do not rely on the model's internal memory.
