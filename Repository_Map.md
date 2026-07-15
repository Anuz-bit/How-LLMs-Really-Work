# Repository Map

Welcome! Before you dive into the chapters, take a look at this map. 

It shows exactly how every piece of this repository connects. Our entire journey is structured around answering one question: **"What happens inside ChatGPT after I press Enter?"**

---

## The Learning Journey

```text
╭──────────────────────────────────────────────────────────╮
│ THE SETUP: Understanding the landscape                   │
╰──────────────────────────────────────────────────────────╯
       │
       ├─▶ 00_Introduction.md 
       │   (What are we building here?)
       │
       └─▶ 01_Why_AI_Feels_Like_a_Black_Box.md 
           (Why is this hard to understand in the first place?)

╭──────────────────────────────────────────────────────────╮
│ PHASE 1: Text to Math (Input Processing)                 │
╰──────────────────────────────────────────────────────────╯
       │
       ├─▶ 02_How_Computers_Read_Text.md
       │   (Why we can't just feed English to a microchip)
       │
       ├─▶ 03_Tokens.md
       │   (Chopping sentences into meaningful chunks)
       │
       └─▶ 04_Embeddings.md
           (Mapping those chunks to coordinate space)

╭──────────────────────────────────────────────────────────╮
│ PHASE 2: The Core Engine (Understanding Context)         │
╰──────────────────────────────────────────────────────────╯
       │
       ├─▶ 05_Attention.md
       │   (How words look around at neighboring words)
       │
       └─▶ 06_Transformer_Layers.md
           (The deep neural network that processes it all)

╭──────────────────────────────────────────────────────────╮
│ PHASE 3: Generation (Output)                             │
╰──────────────────────────────────────────────────────────╯
       │
       ├─▶ 07_Next_Token_Prediction.md
       │   (Calculating the probability of every possible next word)
       │
       └─▶ 08_Sampling.md
           (Rolling the dice: Temperature, Top-k, Top-p)

╭──────────────────────────────────────────────────────────╮
│ PHASE 4: The Big Picture (Perspective)                   │
╰──────────────────────────────────────────────────────────╯
       │
       ├─▶ 09_Training_vs_Inference.md
       │   (Why chatting isn't the same as learning)
       │
       ├─▶ 10_Why_LLMs_Hallucinate.md
       │   (Why math sometimes results in confident lies)
       │
       ├─▶ 11_Interpretability.md
       │   (Can researchers actually see what the AI is thinking?)
       │
       └─▶ 12_Common_Myths.md
           (Closing the loop: Is AI really a Black Box?)

╭──────────────────────────────────────────────────────────╮
│ QUICK REFERENCES                                         │
╰──────────────────────────────────────────────────────────╯
       │
       ├─▶ LLM_Pipeline.md (One-page visual cheat sheet)
       ├─▶ LLM_CheatSheet.md (Quick facts)
       ├─▶ Glossary.md (Beginner-friendly definitions)
       └─▶ Further_Reading.md (Where to go next)
```

## How to use this map

If you are a **beginner**, start at `00_Introduction.md` and read sequentially. Every chapter builds on the previous one.

If you are a **contributor**, use this map to ensure any new content respects the overarching narrative flow. Every concept must cleanly hand off to the next.
