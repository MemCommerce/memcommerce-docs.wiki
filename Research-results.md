---
# Return Workflow

## OpenAI SDK Agent - Impact of Context on Token Usage

I've been experimenting with an **OpenAI SDK agent** to understand how the amount of provided context affects token usage. My core task for the agent was consistent: to answer the question, "I see you offer AuraLite brand T-shirts, what are the warranty conditions?"

### Experiment 1: Minimal Relevant Context

In my first setup, the agent used a **tool call** that returned *only* the warranty conditions for the "AuraLite" brand as a single string.

* **Result:** The total token usage for this interaction was **2,535 tokens** with the `gpt-4o-2024-08-06` model.

### Experiment 2: Increased Irrelevant Context

For the second experiment, I modified the tool's output. It still returned a single string, but this time I **added warranty conditions for two more brands** in addition to "AuraLite."

* **Result:** Rerunning the experiment with this broader context led to a total token usage of **3,917 tokens** with the same model.

This clearly showed that **increasing the context size** (even when most of the added information was irrelevant to the specific question) directly resulted in a **higher token count**.

---

### Experiment 3: Targeted Context Retrieval for Token Optimization

Building on the previous findings, I aimed to optimize token usage by providing *only* the necessary information. I **refactored the agent's tool** to use a **Python dictionary**. Instead of returning a large string containing all warranty conditions, the tool now retrieves warranty conditions for a **specific brand** by using the brand name as a key. This means the AI receives precisely the data it needs, even if the underlying dictionary contains warranty details for many other brands.

* **Result:** With this refined, targeted approach, the total token usage for the exact same prompt was **2,501 tokens** using the `gpt-4o-2024-08-06` model.

This latest experiment highlights that **intelligently providing only the necessary context** via a highly targeted data retrieval method (like a dictionary lookup) can lead to a **substantial reduction in token consumption**. This is a significant improvement, moving from broad data dumps to precise, on-demand information delivery to the LLM.

## Applicability of RAG with pgvector for Warranty Use Case
While experimenting with pgvector for retrieval-augmented generation (RAG), I concluded that this approach is not optimal for the current product domain — clothing (e.g., AuraLite T-shirts). In such cases, warranty data is short and brand-specific, and simple key-based retrieval (e.g., a Python dictionary or direct database filtering by brand) is significantly more efficient, both computationally and in terms of token usage.

However, RAG using vector embeddings might become valuable in future cases where:

Warranty documents are long and unstructured (e.g., for electronics, appliances, or industrial machinery).

There’s a need to semantically search across multiple sections of rich, nuanced documentation.

For now, the overhead of vector search for simple lookups like T-shirt warranties is not justified.