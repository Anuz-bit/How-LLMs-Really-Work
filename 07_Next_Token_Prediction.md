# 07. Next Token Prediction: Guessing the Future

**Pipeline Progress:**
Transformer → 👉 **Prediction** → Sampling → Output

---

You typed:
> "Explain Black Holes"

The prompt has been tokenized, embedded, contextualized via Attention, and heavily processed through 96 layers of a Transformer. 

The machine has performed trillions of mathematical operations in less than half a second.

And what exactly did it produce at the end of all that math?

A single list of percentages.

---

## Things You'll Learn

- The ultimate, surprisingly simple goal of an LLM.
- What a "Logit" is and how it becomes a probability.
- Why LLMs are often called "fancy autocorrect."

---

## Why Should You Care?

If you understand that an LLM only ever predicts *one word at a time*, you will instantly understand why it can't plan ahead, why it sometimes paints itself into a corner mid-sentence, and why long prompts help guide its predictions better than short prompts.

---

## Stop & Think

If I say: *"I went to the kitchen and opened the ___"*, what is the next word?

Probably "fridge" or "door". It's definitely not "elephant". 

How did you know that? You used your lifetime of experience (training) and the context of the sentence to calculate the probability of the next word.

That is exactly—and *only*—what an LLM does.

---

## The Core Idea

The entire purpose of the multi-billion parameter LLM is to do exactly one thing: **Predict the next token.**

When the highly processed data comes out of the final Transformer layer, it is passed into a final layer called the **Un-embedding Layer** (or LM Head).

Remember the Tokenizer from Chapter 3? It had a vocabulary of about 100,000 tokens. 

The Un-embedding Layer takes the final mathematical coordinate and scores it against *every single token in the vocabulary*. It generates 100,000 scores (called **Logits**).

These raw scores are then passed through a mathematical function called **Softmax**, which turns them into percentages that add up to 100%.

The result? A probability distribution for the next token.

---

## Build the Intuition

Imagine the output of the model is a giant scoreboard listing every word in the English language.

```text
Prompt: "Explain Black Holes"

Output Scoreboard (Probabilities for the next token):

1. "A"           -> 45.2%
2. "Black"       -> 30.1%
3. "In"          -> 12.4%
4. "Well"        ->  5.0%
...
99,999. "Banana" -> 0.0000001%
```

The model has done all this work just to say: *"Based on my training, there is a 45.2% chance the best next word is 'A'."*

---

## Real Example

Let's follow our prompt:
> "Explain Black Holes"

The model processes this and outputs probabilities. Let's say it selects `"A"`.

Now, the magic happens. The model takes `"A"`, attaches it to your prompt, and **starts the entire process over again.**

> "Explain Black Holes A"

It tokenizes, embeds, attends, transforms, and predicts again. 
The new scoreboard says the next most likely token is `"black"`.

> "Explain Black Holes A black"

It loops again. 
The scoreboard says the next token is `"hole"`.

It repeats this process, looping the entire prompt plus everything it has generated so far, back through the model, over and over, one single token at a time, until it predicts a special token called `<|endoftext|>`. 

When it predicts `<|endoftext|>`, it stops generating.

---

## Why This Matters

This "one word at a time" generation is called **Autoregressive Generation**.

This is why ChatGPT feels like it's typing to you! It literally hasn't calculated the end of the sentence yet. It is figuring out what to say one word at a time.

This is also why AI cannot "plan" a novel. If you ask it to write a mystery novel, it doesn't plan the twist ending first. It just writes word by word. Often, it forgets the plot halfway through because it's only looking at the previous words, not planning the future words.

---

## Common Questions

**Does it always pick the highest probability word?**
No! If it always picked the #1 word, its answers would be boring, robotic, and highly repetitive. To make it sound human, we force it to occasionally pick the #2 or #3 word. We will explain exactly how we do this in the next chapter.

**Is it really just a fancy autocorrect?**
Autocorrect uses a tiny dictionary and looks at the last 2-3 words. An LLM uses 175 billion parameters and looks at the last 100,000 words. So yes, mechanically, it predicts the next word. But intellectually, the "prediction" requires an incredibly deep understanding of logic, science, and human reasoning.

---

## Quick Summary

- The output of the Transformer layers is converted into probabilities (percentages) for every possible token in the vocabulary.
- The model only ever predicts **one token at a time**.
- Once a token is selected, it is appended to the input, and the entire process runs again.
- This loop continues until the model predicts a stop token.

---

## Mini Quiz

1. What mathematical function turns raw scores (logits) into percentages?
2. If ChatGPT generates a 500-word essay, how many times did the text pass through the entire LLM pipeline?
3. Why does ChatGPT stream text to your screen instead of showing it all at once?

---

## Interview Perspective

If asked, "Explain the role of the Softmax function in language modeling."

A great answer: "The Softmax function takes the unnormalized raw logits produced by the final linear layer of the model and converts them into a probability distribution. It squashes the values into a range between 0 and 1, ensuring that the sum of all probabilities across the entire vocabulary equals exactly 1.0, which allows us to sample the next token."

---

## Did You Know?

Because the model has to process the *entire* prompt over again for every single new word it generates, generating a 10-page essay takes significantly more computing power than generating a 1-page essay! (Though modern engines use a trick called KV Caching to speed this up, it still takes heavy computation).

---

## What's Next?

Our model has successfully output a probability list. "A" is 45%, "Black" is 30%. 

How does the computer actually make the final choice? If we always choose the highest number, ChatGPT will become a boring, predictable robot. 

How do we inject creativity? How do we make the AI write poetry instead of Wikipedia articles?

We use math to roll the dice. Let's look at **[Chapter 08: Sampling](08_Sampling.md)**.
