# AI Property Search

**Siddhant Bharti** · Ziion Technology · AI/ML development

A real estate assistant that finds listings by location, budget and lifestyle.

## How can buyers search without knowing the listing vocabulary?

A buyer might ask for a quiet apartment near parks within a monthly budget. The system needs to retrieve relevant listings and answer follow-up questions using their details.

## My work

I generated embeddings for listings and stored them in a vector database. Semantic similarity search retrieves properties matching a buyer’s natural-language request.

I connected retrieval to LangChain and the OpenAI API so the assistant can ground its recommendations and answers in the retrieved listings.

## System overview

```text
Listing text --> Embeddings --> Vector database\nBuyer question --> Semantic search --> Relevant listings --> Grounded response
```

Retrieval supplies listing context to the language model. This separates the job of finding properties from the job of explaining why a property matches.

**Technologies** · Python, LangChain, RAG, Vector databases, OpenAI API

## Evaluation ideas

I would test location and price constraints separately from subjective preferences. A semantically similar listing can still exceed a hard budget.

---

This case study describes my contribution. It contains no source code, customer records or internal configurations.

[GitHub](https://github.com/2107-Siddhant) · [LinkedIn](https://www.linkedin.com/in/siddhant-bharti-50415b23b/)
