# 09. Training vs Inference: Building the Brain vs Using It

**Pipeline Progress:**
*(Zooming out from the pipeline)*

---

You typed:
> "Explain Black Holes"

You hit enter. The pipeline ran. The answer was perfect. 

Then you type a new prompt:
> "By the way, my dog's name is Barnaby."

ChatGPT replies, *"Nice to meet Barnaby!"*

You close your browser. A week later, you open ChatGPT on a new computer and ask, *"What is my dog's name?"*

ChatGPT replies: *"I don't know your dog's name."*

Wait. Didn't it *learn* that last week? It read it. It replied to it. Where did that information go?

---

## Things You'll Learn

- The massive difference between Training an LLM and Running an LLM (Inference).
- Why ChatGPT cannot remember you across different sessions.
- The difference between Pre-training and Fine-tuning.

---

## Why Should You Care?

One of the biggest misconceptions beginners have is thinking that prompts "train" the AI. If you understand the difference between Training and Inference, you will understand data privacy, why models have a "knowledge cutoff date," and why you can't just teach ChatGPT your company's proprietary codebase by pasting it in once.

---

## Stop & Think

If you read a book about history, your brain literally creates new neural connections. Your brain structure physically changes to store the new facts.

When ChatGPT reads your prompt, do you think the 175 billion parameters inside the server are actively changing their numbers? 

---

## The Core Idea

There are two completely separate phases in the lifecycle of an AI:

**1. Training (Building the Brain)**
This takes months, thousands of GPUs, and millions of dollars. The model reads a massive chunk of the internet. It predicts the next word, checks if it was right, and uses calculus (Backpropagation) to permanently adjust its 175 billion parameters. **The brain physically changes.**

**2. Inference (Using the Brain)**
This is what happens when you use ChatGPT. The parameters are completely frozen. They are "read-only." The model takes your prompt, runs it through the frozen numbers, and generates text. **The brain does NOT change.**

When you chat with ChatGPT, you are doing Inference. You are not Training the model. 

---

## Build the Intuition

Imagine you are studying for a massive test. 

**Training Phase:**
You sit in a library for 3 months reading every encyclopedia. You take practice tests. You correct your mistakes. Your brain is absorbing permanent knowledge. 

**Inference Phase:**
You are sitting in the exam room. The proctor hands you the test. You can read the questions on the paper (your Prompt), and you can use your memory to answer them. But you are no longer allowed to read new books. You are frozen in time based on what you learned in the library.

If the test asks, "What happened in the news yesterday?", you will fail, because you were locked in the library for the last 3 months. (This is why ChatGPT has a "Knowledge Cutoff Date"!)

---

## Real Example

Let's return to our prompt:
> "Explain Black Holes"

When ChatGPT answers this, it is pulling from the knowledge it baked into its parameters during the **Training Phase** back in 2023.

If you reply:
> "Actually, scientists discovered a new type of black hole yesterday called a Purple Hole."

ChatGPT will use the Attention mechanism (Chapter 5) to keep "Purple Hole" in its short-term memory (Context Window) for the duration of this specific conversation. It will gladly talk to you about Purple Holes.

But the moment you hit "New Chat", the Context Window is wiped clean. Because the underlying 175 billion parameters were never updated, the model completely forgets Purple Holes exist.

---

## Why This Matters

This is the entire reason RAG (Retrieval-Augmented Generation) was invented.

Because we cannot afford to "Train" a multi-million dollar model every time a company updates its HR handbook, we keep the model frozen. Instead, when a user asks an HR question, we fetch the relevant HR document from a database and paste it silently into the Prompt (Inference). The model uses its short-term Attention to read the document and answer the question without ever permanently learning it.

---

## Common Questions

**If my chats don't train the model in real-time, why do companies warn against pasting sensitive data?**
Because OpenAI (and others) save your chat logs to their servers! Months later, they might scrape those saved logs and use them as training data for their *next* model (e.g., GPT-5). So while it doesn't learn it today, it might learn it permanently next year.

**What is Fine-tuning?**
Fine-tuning is a mini-training session. After the massive "Pre-training" on the whole internet, you run a much smaller training phase on specific data (like medical records) to permanently tweak the parameters to be better at a specific task. 

---

## Quick Summary

- **Training:** The expensive, one-time process where the model reads data and permanently adjusts its billions of parameters to learn language and facts.
- **Inference:** The fast, read-only process where the model takes your prompt and generates a response using its frozen parameters.
- ChatGPT does not learn from your prompts in real-time. It only uses its short-term "Attention" context window, which is wiped clean when you start a new chat.

---

## Mini Quiz

1. Does the prompt you type permanently alter the parameters of the LLM?
2. Why does an LLM have a "knowledge cutoff date"?
3. What is the difference between Pre-training and Fine-tuning?

---

## Interview Perspective

If asked, "Why doesn't the model learn facts from the user's prompt permanently?"

A great answer: "During inference, the model weights are frozen. The forward pass of the neural network computes probabilities based on the pre-trained weights and the current context window via the attention mechanism. To permanently learn a fact, the model would need to undergo a backward pass (backpropagation) to update its weights, which is computationally expensive and disabled during inference to maintain stability and speed."

---

## Did You Know?

Training a massive model like GPT-4 takes thousands of high-end GPUs running at maximum power for several months. The electricity cost alone is enough to power a small town!

---

## What's Next?

We now know the model is a frozen mathematical engine predicting the next word based on billions of static parameters. 

But this engine has a fatal flaw. 

Because it is just predicting the most likely next word, it doesn't actually have a concept of "truth." It only knows what is "statistically likely."

What happens when a confident math engine guesses the wrong word? It lies to you. 

Let's explore the biggest problem in AI: **[Chapter 10: Why LLMs Hallucinate](10_Why_LLMs_Hallucinate.md)**.
