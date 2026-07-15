# 02. How Computers Read Text

**Pipeline Progress:**
User Prompt 👉 **You are here** → Tokenizer → Embeddings → Attention → Transformer → Prediction → Sampling → Output

---

You typed:
> "Explain Black Holes"

You press Enter. 

Before ChatGPT can do any AI magic, before it can think or predict, it faces a fundamental hardware problem.

The processor inside the server is made of silicon. It only understands one thing: electricity turning on and off. 

So how does a spark of electricity understand the letter "E"?

---

## Things You'll Learn

- Why computers cannot natively understand human language.
- How we have historically converted letters into numbers.
- Why simple character-to-number translation is terrible for AI.

---

## Why Should You Care?

If you don't understand how text becomes numbers, you will never understand how an AI model "reads." The limitations of how we convert text to numbers directly create the limitations of what ChatGPT can understand. 

---

## Stop & Think

If I told you to assign a number to every letter in the alphabet (A=1, B=2, C=3...), how would you represent the word "CAB"? 

Now, how would a computer know if `312` meant "CAB" or just the number three-hundred and twelve?

---

## The Core Idea

Computers don't read text. They only read numbers. Specifically, binary numbers (0s and 1s). 

Decades ago, humans created a lookup table. We all agreed on a standard dictionary that maps every letter to a specific number. 

The most famous of these is ASCII (and later, Unicode). 

In ASCII:
- The letter `A` is the number 65.
- The letter `B` is the number 66.
- The letter `a` (lowercase) is the number 97.

When you type "A" on your keyboard, your computer just saves the number 65. When it needs to show it on the screen, it looks up 65, sees it should draw an "A", and lights up the pixels.

---

## Build the Intuition

Let's look at the pipeline of standard text processing:

```text
Human types:     "Hello"
                    │
Lookup Table:    H=72, e=101, l=108, l=108, o=111
                    │
Computer sees:   [72, 101, 108, 108, 111]
                    │
Binary:          [01001000, 01100101, 01101100, 01101100, 01101111]
```

To the computer, the word "Hello" does not exist. It is just a list of five numbers.

---

## Real Example

Let's look at our prompt:
> "Explain Black Holes"

If ChatGPT used a simple character lookup table, it would see:

| E | x | p | l | a | i | n |   | B | l | a | c | k |   | H | o | l | e | s |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|69 |120|112|108|97 |105|110|32 |66 |108|97 |99 |107|32 |72 |111|108|101|115|

The computer sees: `[69, 120, 112, 108, 97, 105, 110, 32, 66, 108, 97, 99, 107, 32, 72, 111, 108, 101, 115]`

---

## Why This Matters

You might be thinking: *Great! We converted the prompt to numbers. Can we feed these numbers into the LLM now?*

No! 

Imagine trying to learn Spanish, but instead of learning words, someone only taught you letters. 

If I teach you the letters `p`, `e`, `r`, `r`, `o`, you still don't know that "perro" means dog. 

Letters contain **zero meaning**. The letter "B" in "Black" has no connection to the letter "B" in "Banana". If we feed ChatGPT individual letters, it has to waste massive amounts of computing power just to figure out that `B-l-a-c-k` forms a single concept.

We need a better way to turn text into numbers—a way that preserves *meaning*.

---

## Common Questions

**Why does lowercase 'a' have a different number than uppercase 'A'?**
Because to a computer, they are completely different symbols that must be drawn differently on the screen. The computer doesn't know they are related in English grammar.

**Does ChatGPT read 1s and 0s?**
At the absolute lowest hardware level, yes. But for the sake of understanding AI, we can stop at the decimal numbers (like 65 or 108). The AI math operates on these decimal numbers.

---

## Quick Summary

- Computers only understand numbers.
- Text is historically converted to numbers using a character-by-character lookup table (like ASCII or Unicode).
- Processing text letter-by-letter is terrible for AI because individual letters do not contain semantic meaning.

---

## Mini Quiz

1. What number does a computer actually save when you type a letter?
2. Why is feeding individual characters into an AI inefficient?
3. Does the computer know that "A" and "a" are the same letter?

---

## Interview Perspective

If asked, "Why don't LLMs process text at the character level?"

A great answer: "While character-level models exist, they are highly inefficient for capturing semantic meaning. A character has no inherent meaning. If an LLM processes characters, it must spend computational resources just to learn how to assemble letters into words before it can even begin to learn the relationships between concepts."

---

## Did You Know?

Emojis are also just numbers! The 😂 emoji is actually the number `128514` in Unicode. To a computer, it is no different than a letter.

---

## What's Next?

If converting text character-by-character is terrible for AI, how do we solve this? 

We need to chop the text into bigger chunks. We need to chop it into chunks of *meaning*.

This process is the first true step of the LLM pipeline, and it's called **Tokenization**. Let's explore it in **[Chapter 03: Tokens](03_Tokens.md)**.
