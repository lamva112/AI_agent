### Phase 1 — AI Foundation (Week 1–2)

You can use this file to master the core concepts in Phase 1.

---

## 1. What is an LLM?

**Short definition**

- **LLM (Large Language Model)** is a deep learning model trained on a huge amount of text data to:
  - Predict the **next token** in a sequence.
  - From that, it can **write**, **translate**, **summarize**, **answer questions**, **write code**, etc.

**Core idea**

- Everything an LLM does is essentially:  
  \(\text{Input tokens} \rightarrow \text{Predict the best next token}\)
- Repeating this thousands of times produces a long piece of text that looks “intelligent”.

---

## 2. What is LSTM?

**The problem before LSTM**

- Classic RNN models struggle with **long-term dependencies**:
  - Information at the beginning of a sequence is **easily forgotten** by the time we reach the end.
  - Gradients can **vanish** or **explode** when the sequence is long.

**What does LSTM solve?**

- **LSTM (Long Short-Term Memory)** is a type of RNN with a **memory cell (cell state)** that:
  - Keeps important information for a longer time.
  - Discards unimportant information.

**A simple LSTM pipeline**

- Input text  
- → Word embedding  
- → LSTM memory cell  
- → Hidden state  
- → Prediction (next token / label)

**What you need to know**

- Understand the **concept**:
  - LSTM has a **memory cell** and **gates** that decide:
    - Which information to **keep**.
    - Which information to **forget**.
- You do **not** need to go deep into the math formulas at this stage.

---

## 3. NLP Basics

### 3.1. Tokenization

**What is a token?**

- A **token** is the small unit that the model processes. It can be:
  - A character
  - A word
  - A subword (part of a word, e.g. `inter`, `nation`, `al`)

**Tokenization**

- The process of **converting text → a list of tokens**.
- Example:
  - Sentence: `"Today the weather is beautiful."`
  - Word-level tokens: `["Today", "the", "weather", "is", "beautiful", "."]`

**Why is this important?**

- Models do not work directly on **raw strings**, they work on **tokens**.

---

### 3.2. Embeddings

**Concept**

- An **embedding** is a way to represent a word / token as a **numeric vector** in a high-dimensional space (e.g. 256 or 768 dimensions).
- Semantically similar words → vectors close to each other.

**Intuitive example**

- A classic example: `king – man + woman ≈ queen`.
- For another intuition: words like “beautiful”, “pretty”, “gorgeous” should be close in the embedding space.

**Purpose**

- Turn text into **numbers** so the model can:
  - Perform numerical computation
  - Measure similarity / distance
  - Learn semantic relationships

---

### 3.3. Sequence Models

**What is a sequence?**

- Data with a **natural order**, for example:
  - Text (sequence of tokens)
  - Audio (sequence of samples)
  - Event logs over time

**Sequence models**

- Models that process data step by step in order:
  - RNN
  - LSTM
  - GRU
  - Transformer (modern architecture using attention instead of recurrence)

**Key idea to remember**

- In NLP, a sentence is a **sequence of tokens**.
- The model must:
  - Remember the **previous context**.
  - Use that context to predict the **next token**.

---

## 4. How does an LLM work? (High level)

**Basic pipeline**

1. **Text input** (your question or prompt)
2. **Tokenization** → convert text into a sequence of token IDs.
3. **Embedding** → map each token ID to a vector.
4. **Transformer layers**:
   - Attention layers look at the **entire sequence** to understand context.
5. **Next token prediction**:
   - The model predicts a **probability distribution** over all possible next tokens.
   - It selects one token (sampling / greedy / beam search).
6. Steps 4–5 are repeated to generate a full answer.

---

## 5. Fine-tuning vs RAG

### 5.1. Fine-tuning

**Idea**

- Take a pretrained model (e.g. Llama, a GPT-like model).
- Continue training it on **your own dataset**, such as:
  - Chat logs
  - Internal documents
  - Pairs of `input → desired output`

**Pros**

- The model can **learn a specific style** or behavior.
- Great for **repetitive tasks** with a fixed format (classification, specific style of summarization, etc.).

**Cons**

- Requires:
  - A good amount of high-quality data.
  - Compute resources (GPU) and training time.
- When your data changes significantly, you may need to fine-tune again.

---

### 5.2. RAG (Retrieval-Augmented Generation)

**Idea**

- Instead of encoding all knowledge inside the model:
  - Store your documents in a **vector database**.
  - At query time:
    1. Embed the user question.
    2. Retrieve **relevant documents** from the vector DB.
    3. Feed both the documents and the question into the LLM to generate an answer.

**Pros**

- Easy to **update knowledge**:
  - Just add or modify documents in the database.
- Easier to **show sources**: you can display the document snippets used to answer.

**Cons**

- You need to design:
  - How to **chunk** documents.
  - How many documents (`k`) to retrieve.
  - How to **prompt** the LLM with the retrieved context.

---

### 5.3. Quick comparison

- **Fine-tuning**
  - Learns **new patterns** inside the model weights.
  - Best for relatively **stable tasks** where the core behavior does not change often.
- **RAG**
  - Uses the model to **read and reason** over external documents.
  - Best for QA systems, knowledge search, and document chatbots.

---

## 6. Phase 1 Knowledge Checklist

Use this checklist to self-evaluate your understanding:

- **LLM**
  - [ ] Can explain what an LLM is in 2–3 sentences.
  - [ ] Can describe “next token prediction”.

- **NLP basics**
  - [ ] Know what a token is and what tokenization does, with a simple example.
  - [ ] Understand what an embedding is and why it is needed.
  - [ ] Know what a “sequence” and a “sequence model” are in NLP.

- **LSTM**
  - [ ] Can explain the long-term dependency problem in simple terms.
  - [ ] Can describe the pipeline: input → embedding → LSTM → output.
  - [ ] Know that LSTM has a **memory cell** that helps it remember information longer.

- **Fine-tuning vs RAG**
  - [ ] Can say when you would use fine-tuning vs RAG.
  - [ ] Understand that RAG uses **retrieval + LLM**, while fine-tuning means **continuing to train the model**.

