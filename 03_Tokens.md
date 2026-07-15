# 03. Tokens: Chopping Text into Meaning

**Pipeline Progress:**
User Prompt → 👉 **Tokenizer** → Embeddings → Attention → Transformer → Prediction → Sampling → Output

---

You typed:
> "Explain Black Holes"

We learned in the last chapter that feeding this into the AI letter-by-letter (E-x-p-l-a-i-n...) is a terrible idea because letters don't contain meaning.

So, why not just feed it word-by-word? 

Instead of a dictionary of letters, let's just create a giant dictionary of every word in the English language and assign a number to each word.

`Explain = 1`
`Black = 2`
`Holes = 3`

Problem solved, right? 

Actually... no.

---

## Things You'll Learn

- Why we can't just use whole words as numbers.
- What a "Token" actually is.
- Why ChatGPT is terrible at spelling and counting letters.

---

## Why Should You Care?

Understanding tokens is the #1 most practical skill for using LLMs today. AI companies charge you money based on the number of "tokens" you use, not the number of words. Furthermore, if you understand tokens, you will instantly understand why ChatGPT sometimes completely fails at simple tasks like rhyming or writing an acronym.

---

## Stop & Think

If we assign a number to every word in the dictionary, what happens when someone makes a typo and types `"Explaain"`? 

Since `"Explaain"` isn't in the dictionary, does the AI just crash?

---

## The Core Idea

Using whole words is impossible because language is infinite. 
- What about typos? ("helo")
- What about capitalization? ("APPLE" vs "apple")
- What about punctuation attached to words? ("Hello!")
- What about new slang? ("Rizz")
- What about other languages, or code, or numbers?

If we mapped every possible word, typo, and punctuation combination, our dictionary would be infinitely large. The computer would run out of memory.

**The Solution: Sub-word Tokenization.**

Instead of letters (too small) and instead of words (too big), we chop text into **Tokens** (just right). 

A Token is simply a chunk of characters. 
- Common words are usually one single token (`Black`).
- Uncommon words or long words are chopped into multiple tokens (`Un` + `break` + `able`).
- Typos are just chopped into smaller pieces (`Expl` + `aain`).

---

## Build the Intuition

Imagine you have a Lego set. 
- Character-level: You only have 1x1 blocks. It takes forever to build anything.
- Word-level: Every possible toy comes pre-assembled. You have infinite toys, but they don't fit in your room.
- Token-level: You have various sized blocks (1x2, 2x4, wheels, doors). You can build *anything* efficiently.

Here is a visual example of how a Tokenizer might chop up a difficult sentence:

```text
Text:   "Unbelievably, he ate a cheeseburger."

Tokens: ["Un", "believ", "ably", ",", " he", " ate", " a", " cheese", "burger", "."]
```

Notice how spaces are often included at the beginning of the token (e.g., `" cheese"`).

---

## Real Example

Let's look at our prompt:
> "Explain Black Holes"

When you press Enter, the very first piece of software your text hits is the **Tokenizer**. It is a small, separate program that chops up your text and looks up the numbers in its predefined vocabulary dictionary (usually about 100,000 tokens long).

Here is exactly what the OpenAI `tiktoken` (GPT-4) tokenizer does to our prompt:

| Text | Token Chunk | Token ID (Number) |
|---|---|---|
| Explain | `Explain` | 44342 |
| Black | ` Black` | 13411 |
| Holes | ` Holes` | 44158 |

Our text has now been successfully converted into a list of exactly three numbers: `[44342, 13411, 44158]`.

Now, look what happens if we type the exact same thing, but in lowercase without spaces: `"explainblackholes"`

| Text | Token Chunk | Token ID (Number) |
|---|---|---|
| explain | `explain` | 9132 |
| black | `black` | 38550 |
| hol | `hol` | 8955 |
| es | `es` | 278 |

Because `"explainblackholes"` is not a common word, the tokenizer panicked and chopped it into four completely different tokens with completely different numbers!

---

## Why This Matters

This explains ChatGPT's biggest blind spot. 

**ChatGPT cannot see letters.** It only sees Token IDs.

If you ask ChatGPT, *"How many 'r's are in the word strawberry?"*, it often gets it wrong. Why? 

Because the tokenizer chops `"strawberry"` into a single token ID: `[49321]`. 

The AI model receives the number `49321`. It literally cannot see the letters s-t-r-a-w-b-e-r-r-y. It has to guess based on what it read during training.

---

## Common Questions

**Is a token equal to a word?**
A good rule of thumb for English is: 1 Token ≈ 0.75 Words. 

**Why does ChatGPT struggle with non-English languages?**
Because the Tokenizer was trained mostly on English! An English word might be 1 token, but a Hindi word might be chopped into 6 tiny tokens, making it much harder and more expensive for the AI to process.

---

## Quick Summary

- We cannot use character-level (too small) or word-level (too infinite) dictionaries.
- We use Sub-word Tokenization, which chops text into common chunks of characters.
- Common words are one token; rare words are chopped into multiple tokens.
- LLMs do not see letters; they only see Token IDs. This is why they struggle with spelling and counting letters.

---

## Mini Quiz

1. Why doesn't the tokenizer just assign one number to every word in the dictionary?
2. How many tokens will a common word like "apple" likely become?
3. Why does ChatGPT fail when you ask it to write an acronym or count letters?

---

## Interview Perspective

If asked, "Describe how Byte-Pair Encoding (BPE) or sub-word tokenization works."

A great answer: "Sub-word tokenizers like BPE start with a vocabulary of individual characters and iteratively merge the most frequently occurring pairs of characters into single tokens. This creates a vocabulary where common words are represented as single tokens, while rare words or out-of-vocabulary words are broken down into recognizable sub-word chunks, allowing the model to handle infinite vocabulary with a fixed-size dictionary."

---

## Did You Know?

Trailing spaces matter! To the tokenizer, `"Hello"` and `" Hello "` are completely different tokens with completely different numbers. 

---

## What's Next?

Our prompt `"Explain Black Holes"` is now a list of three numbers: `[44342, 13411, 44158]`.

But we still have a massive problem. The number `13411` (Black) and `44158` (Holes) are just random IDs. The computer still doesn't know what a black hole *is*. It doesn't know that "Black" is a color. 

How do we give these random numbers actual meaning? We need to map them into space. 

Let's dive into the most mind-bending part of AI in **[Chapter 04: Embeddings](04_Embeddings.md)**.
