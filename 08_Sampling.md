# 08. Sampling: Rolling the Dice

**Pipeline Progress:**
Prediction → 👉 **Sampling** → Output

---

You typed:
> "Explain Black Holes"

In the last chapter, the LLM did all its math and generated a scoreboard of probabilities for the very first word of its answer:

1. `"A"` -> 45%
2. `"Black"` -> 30%
3. `"In"` -> 12%
4. `"Well"` -> 5%

You might think the computer simply says: *"A is the highest number. I choose A."*

But if you ask ChatGPT the exact same question twice, you usually get two different answers! If computers are strictly mathematical, how can they give different answers to the same math problem?

---

## Things You'll Learn

- Why "Greedy Decoding" makes AI sound like a broken robot.
- How "Temperature" controls creativity.
- How "Top-k" and "Top-p" prevent the AI from saying gibberish.

---

## Why Should You Care?

If you use the API for OpenAI, Anthropic, or open-source models, you will see settings for `Temperature` and `Top-p`. If you don't know what they do, you are leaving the most powerful controls of the AI untouched. Adjusting these settings is the difference between an AI that writes dry, factual code and an AI that writes beautiful, creative stories.

---

## Stop & Think

If an AI writes a poem, and it *always* chooses the absolute most mathematically probable next word, will the poem be creative? 

No! By definition, the "most probable" word is the most average, typical, expected word. True creativity requires making unexpected, lower-probability choices that still make sense.

---

## The Core Idea

The process of picking the next token from the probability list is called **Sampling**. 

There are several ways to sample:

**1. Greedy Decoding (Zero Creativity)**
Always pick the #1 token.
- Result: Boring, repetitive text. If you set `Temperature = 0` in an API, it uses greedy decoding. It will give you the exact same answer every time. Great for coding, terrible for poetry.

**2. Random Sampling (Maximum Creativity)**
Roll a 100-sided die based on the percentages. 
- 45% chance to roll "A"
- 30% chance to roll "Black"
- 5% chance to roll "Well"
- Result: Highly creative, but risky. Sometimes it rolls a 0.001% chance word like "Banana", and the sentence instantly turns to gibberish.

We need a middle ground. We need to roll the dice, but we need to cheat the dice.

---

## Build the Intuition

We control the dice using three main knobs:

**Knob 1: Temperature**
Temperature changes the probabilities *before* we roll the dice.
- **High Temp (e.g., 0.9):** Flattens the scores. The 45% word drops to 30%, and the 1% word rises to 5%. It makes lower-probability words more likely to be picked. (More creative).
- **Low Temp (e.g., 0.2):** Sharpens the scores. The 45% word becomes 90%. The 1% word becomes 0.001%. (More robotic/predictable).

**Knob 2: Top-k**
Before rolling the dice, Top-k says: *"I will only look at the top K options. Throw the rest in the trash."*
If `Top-k = 50`, it deletes every word below the 50th rank. This guarantees the AI will never pick "Banana", preventing gibberish.

**Knob 3: Top-p (Nucleus Sampling)**
Instead of a fixed number of words, Top-p looks at the percentages. If `Top-p = 0.90`, it takes the top words until their probabilities add up to 90%, and trashes the rest. It's a dynamic, smarter version of Top-k.

---

## Real Example

Let's look at our prompt:
> "Explain Black Holes"

The probabilities are: `A (45%), Black (30%), In (12%), Well (5%), Banana (0.0001%)`

**Scenario A: Writing Code (Temperature = 0)**
We use Greedy Decoding. The model picks `"A"`. It will always pick `"A"`.

**Scenario B: Writing a Story (Temperature = 0.8, Top-p = 0.9)**
We want creativity. 
1. `Top-p = 0.9` removes "Banana", so we don't speak gibberish.
2. `Temperature = 0.8` bumps the probability of "Well" from 5% up to 15%.
3. We roll the dice!
4. The dice lands on `"Well"`.

The LLM begins its sentence: *"Well, imagine a star that..."* 
It sounds incredibly conversational and creative!

---

## Why This Matters

As an AI Engineer, you must tune these knobs based on your use case:
- **Extracting JSON data from text?** Temp = 0. You want mathematical precision.
- **Writing a blog post?** Temp = 0.7, Top-p = 0.9. You want human-like variance.
- **Brainstorming weird ideas?** Temp = 1.0. 

---

## Common Questions

**Why does ChatGPT sometimes stop mid-sentence?**
The model might have assigned a 5% probability to the `<|endoftext|>` token. If you rolled the dice and hit that 5%, the model simply stops generating, even if the sentence feels slightly unfinished to you!

**Should I change both Temperature and Top-p?**
OpenAI recommends changing one or the other, but usually not both, as they both try to solve the same problem (controlling randomness) and can conflict if pushed to extremes.

---

## Quick Summary

- The LLM does not always pick the most likely word. It uses "Sampling" to roll a weighted die.
- **Greedy Decoding (Temp=0):** Always picks the top word. Predictable, good for logic.
- **Temperature:** Adjusts how "flat" or "sharp" the probabilities are before rolling the dice.
- **Top-k / Top-p:** Cuts off the bottom of the probability list so the model doesn't generate gibberish.

---

## Mini Quiz

1. If you want ChatGPT to write Python code, should you use a high temperature or a low temperature?
2. What does Top-k do to the probability list?
3. Why does setting Temperature to 0 result in the exact same answer every time?

---

## Interview Perspective

If asked, "Explain the difference between Top-k and Nucleus (Top-p) sampling."

A great answer: "Top-k sampling restricts the next token selection to a fixed number *k* of the most probable tokens. This can be rigid because sometimes the top 50 tokens are all viable, and sometimes only the top 2 are. Nucleus or Top-p sampling dynamically selects the smallest set of tokens whose cumulative probability exceeds the threshold *p*. This adapts the pool of choices based on how confident the model is in that specific context."

---

## Did You Know?

There are other sampling methods too! One is called "Frequency Penalty," which physically lowers the probability of a word if the model has already used that word recently. This forces the model to use a wider vocabulary and stop repeating itself!

---

## What's Next?

We have done it. 

We took `"Explain Black Holes"`. We converted it to numbers. We mapped the meaning. We paid attention to context. We processed it through 96 neural network layers. We generated a probability list. We rolled the dice. 

We generated the first word. Then we looped it until we got a whole answer.

**The pipeline is complete.**

But wait. How did the model get so smart in the first place? How did it learn those 175 billion parameters? Why doesn't it learn from my chats?

To understand that, we need to zoom out and look at the big picture: **[Chapter 09: Training vs Inference](09_Training_vs_Inference.md)**.
