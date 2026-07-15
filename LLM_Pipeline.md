# LLM Pipeline: The Complete Journey

This is a one-page visual summary of exactly what happens inside ChatGPT from the moment you press Enter to the moment it replies.

---

### User Prompt
You type your input into the chat interface.
> `"Explain Black Holes"`

↓

### 1. Tokenizer
The computer cannot read letters. The tokenizer chops your text into meaningful chunks (Tokens) and assigns each chunk a fixed ID number from its vocabulary dictionary.
> `[44342, 13411, 44158]`

↓

### 2. Embeddings
The numbers are mapped into a high-dimensional mathematical space. Each token becomes a long list of coordinates. Words with similar meanings are located near each other in this space.
> `"Black" -> [0.12, -0.54, 0.88...] (Location: near colors and space)`

↓

### 3. Attention
Tokens look at the other tokens in the sentence to gather context. They blend their mathematical coordinates together.
> `"Black"` sees `"Holes"`. It shifts its meaning away from "color" and toward "astrophysics".

↓

### 4. Transformer Layers (The Brain)
The contextualized tokens pass through dozens of neural network layers (Feed-Forward Networks). These layers activate pathways associated with the facts and logic the model learned during training.
> The math activates concepts of gravity, stars, and event horizons.

↓

### 5. Prediction (Logits & Softmax)
The highly processed data is scored against every single word in the dictionary. A mathematical function (Softmax) turns these scores into a probability percentage for what the *next single word* should be.
> `"A"` (45%), `"Black"` (30%), `"In"` (12%)

↓

### 6. Sampling (Rolling the Dice)
The model uses settings like **Temperature** and **Top-p** to adjust the probabilities and roll a weighted die to select the final word.
> The dice lands on `"A"`.

↓

### 7. Autoregressive Loop
The model takes the generated word, attaches it to the original prompt, and starts the entire process over again from Step 1 to generate the second word.
> `"Explain Black Holes A"` → (Loop runs) → `"black"`

↓

### Output
The model repeats the loop until it predicts a special `<|endoftext|>` token, at which point the final text is displayed to you.
> `"A black hole is a region of spacetime..."`

---

## Key Concepts to Remember

- **Training vs Inference:** Training is when the model permanently learns (adjusting its weights). Inference is when you use the model (the weights are frozen). Your chats are Inference.
- **Hallucinations:** LLMs do not verify facts. They only calculate statistical probability. They will invent convincing lies if the statistics demand it.
- **Tokens, not Words:** LLMs do not see letters. They only see token IDs. This is why they are bad at spelling and counting.
