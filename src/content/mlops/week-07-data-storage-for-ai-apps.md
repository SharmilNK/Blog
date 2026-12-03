---
title: "Data Storage for AI Apps: PostgreSQL, pgvector, Redis and Object Storage"
track: "mlops"
week: 7
description: "The four data systems behind a production AI application: PostgreSQL for structured records, pgvector for embeddings and semantic search, RAG, Redis caching with TTL, and object storage (S3, GCS) for documents, and how they work together with access control, versioning, freshness, and graceful failure."
tagline: "four keepers, one answer"
icon: "🗄️"
characters: ["Queen Leela", "The Chief Engineer", "The Keeper of Records", "The Keeper of Meaning", "The Keeper of Speed", "The Keeper of Documents"]
publishDate: 2026-12-07
draft: false
socialSnippet: "Queen Leela's new AI assistant answers any general question but cannot find one citizen's permit. A story about the four keepers behind a real AI app: PostgreSQL, pgvector and RAG, Redis caching with TTL, and object storage."
quiz:
  - tier: "basic"
    question: "In an AI application's data layer, what is the main job of a relational database such as PostgreSQL?"
    options:
      - "Storing and querying structured records such as users, applications, and payments with reliable transactions"
      - "Running vector similarity search over document embeddings"
      - "Caching frequent responses in memory for low latency"
      - "Holding large binary files like PDFs and images"
    answer: 0
  - tier: "intermediate"
    question: "Why is a vector store like pgvector needed alongside a traditional database when building retrieval augmented generation (RAG)?"
    options:
      - "It permanently replaces the relational database for every query"
      - "It matches a query to documents by semantic meaning via embedding similarity, which exact keyword lookups in a relational table miss"
      - "It stores the original PDF and image files more cheaply than object storage"
      - "It guarantees the language model never hallucinates"
    answer: 1
  - tier: "expert"
    question: "A team caches generated answers in Redis with a TTL to cut cost and latency. What is the key risk this introduces, and the standard mitigation?"
    options:
      - "Redis cannot store text, so answers must be re-embedded on every request"
      - "Caching always lowers accuracy, so a cache should never be used for AI responses"
      - "Cached answers can go stale when the source data changes, so invalidate or refresh the cache when the underlying records update"
      - "A TTL makes cached entries live forever, so memory usage grows without bound"
    answer: 2
---

It is a grey morning in Aurelia, and the line outside the record office already curls around the courtyard.

*Queen Leela* watches it from her window. Somewhere in that line is Aarav, a baker whose business permit expires at the end of the month. He has come 3 times already, once because he forgot a document, once because the clerk had gone to lunch, and today just to ask one thing.

*"What do I need to renew my permit, and have I already paid the fee?"*

For centuries the kingdom answered such questions with clerks, ledgers, and patience. But the line never grows shorter, and Leela has decided it is time to try something new.

Pre-read: [Vector DB & RAG](https://www.orivale.com/concepts/week-03-vectordb-rag), *what is an embedding, and what is RAG?*

Her engineers had built her an assistant, a language model that could read and write like a scholar. Leela sat down to try it.

"What documents do I need to renew a business permit?" she asked.

The assistant answered well, clear and polite.

Then she asked the real question.

"What is the status of Aarav's permit application?"

The assistant paused.

"Your Majesty, I do not have access to that information."

Leela frowned. "We hold thousands of permit records. Why can it not find one baker's?"

*The Chief Engineer* stepped forward, a calm man who had wired half the palace himself.

"Because the model can understand your question, Majesty, but it has nowhere to look. It can speak. It cannot remember. For that it needs keepers."

He introduced four.

*The Keeper of Records* had kept the kingdom's ledgers for 30 years. Every citizen, every permit, every payment was a row in his books, each with its own number. He forgot nothing and misplaced nothing.

*The Keeper of Meaning* was younger, and a little strange. She did not care for exact words. She listened for what people meant, matching a worried "my permit is late" to a clause the law called a renewal grace period.

*The Keeper of Speed* was impatient and hated doing the same work twice. He kept a small box by the door with answers to the questions everyone asked, and handed them out before you had finished speaking.

*The Keeper of Documents* was a quiet giant with a warehouse behind him, full of scanned deeds, tax receipts, portraits, and thousands of heavy scrolls no ledger could ever hold.

Leela turned to the first keeper. "Aarav wants to know if his permit was approved."

*The Keeper of Records* opened a great book.

"I keep the official records in neat tables, one row for each application, linked to the citizen who filed it. I find Aarav by his number, read his row, and tell you the exact status."

"And when the permit is approved?" Leela asked.

"I change that one row, and everyone who looks afterward sees the new answer."

"That is called **PostgreSQL**," said *the Chief Engineer*. "Structured records the kingdom can trust."

Leela nodded. "So **PostgreSQL** is where our facts live."

Then she raised the harder case. "But the law is not a tidy table. Aarav spoke of a late renewal. Our statute never uses those words."

*The Keeper of Meaning* smiled.

"I do not search for words, Majesty. I cut each policy into small **chunks**, and for every chunk I write down its meaning as a list of numbers, an **embedding**. When a question arrives, I turn it into numbers too, and look for the chunks whose numbers point the same way."

"Point the same way?" Leela asked.

"**Cosine Similarity**. A late renewal and a renewal grace period sit close together even with no shared words. Searching by meaning instead of spelling is **semantic search**."

She kept those chunks and their numbers inside the Keeper of Records' own books, through an extension called **pgvector**.

"And when I hand the closest policy to the assistant before it answers," she added, "so it speaks from the law and not from guesswork, that is **RAG**."

Just then *the Keeper of Speed* groaned.

"Majesty, 1,000 citizens this morning asked the very same thing: what are the permit fees? Must the assistant work it out 1,000 times?"

"What would you do instead?" Leela asked.

He tapped his little box. "The first time, I keep the answer here. The next 999 times, I hand it straight over. Storing ready answers is **Caching**, and it works because people ask the same few questions again and again."

"And when the fee changes?"

"I throw the old answer away. I also set a timer on every answer, a **TTL**, so nothing stale lives in my box for long."

Leela looked last at the quiet giant. "And Aarav's original deed, the one with the royal seal?"

*The Keeper of Documents* lifted a heavy scroll.

"Files like this are too large and too varied for any ledger. I keep the originals in a great warehouse, **Object Storage**, the kind the outer kingdoms call Amazon S3 or Google Cloud Storage. I hold the file. *The Keeper of Records* holds a note of where it lives. *The Keeper of Meaning* holds the embedding of its words."

"So each of you guards a different thing," Leela said.

"The file, the record, and the meaning," he agreed. "The same document, in three different hands."

A few days later Leela tested all four together. She logged in as a sample citizen and asked:

*"My permit expires next month. What do I need to renew it, and have I paid the fee?"*

The assistant moved through the keepers in turn. It checked *the Keeper of Speed* for a ready answer. It asked *the Keeper of Records* for the citizen's permit date and payment. It asked *the Keeper of Meaning* for the right slice of the renewal policy. That slice pointed to a form in the warehouse, so it fetched the file from *the Keeper of Documents*. Only then did the model speak.

"Your permit expires on November 30. The renewal requires proof of business registration and a valid identification document. Your renewal fee has not yet been recorded. Here is the policy and the checklist."

Leela smiled. The answer was exact, grounded in real records, and true.

Then she asked the questions a ruler must.

"What if a keeper falls ill, and the records cannot be reached?"

"Then the assistant must not invent an answer," said *the Chief Engineer*. "It says plainly that it cannot verify the status, and asks the citizen to return shortly. A guess is worse than a delay."

"And when we change a law?"

"We keep the old policy and the new one in order, and mark which is current. Keeping that order is **versioning**, and serving the latest instead of the stale is **freshness**. When the words change, *the Keeper of Meaning* writes fresh **embeddings**."

"And if a stranger asks for Aarav's records?"

*The Keeper of Records* closed his book.

"No one reads a citizen's private records just because the model asked. I check who is asking first. That is **access control**."

Leela nodded slowly. "So storage alone is not enough. We also need guards, watchmen, copies, and a way to recover when something breaks."

"Exactly, Majesty. The four keepers are the foundation. The safety is in how we make them stand together."

That evening she wrote it down for the council, one line each:

*PostgreSQL remembers the kingdom's records.*

*pgvector retrieves knowledge by its meaning.*

*Redis makes the repeated work fast.*

*Object Storage preserves the original documents.*

She closed the notebook and smiled.

"The intelligence of our new assistant does not come from the model alone. It comes from knowing what to store, where to find it, and when to trust it."

*The Chief Engineer* bowed. "Exactly, Your Majesty."

The next morning Aarav asked his question once more. This time the answer came back before he had finished speaking.

## Terminology

**PostgreSQL**: A relational database that stores structured records and supports reliable transactions.

**pgvector**: A PostgreSQL extension that stores embeddings and performs vector similarity searches.

**Redis**: A fast in-memory data store commonly used for caching and temporary application state.

**Object Storage**: A storage service for files such as PDFs, images, audio, and scanned documents.

**Embedding**: A numerical representation of information that helps computers compare semantic meaning.

**Chunking**: Dividing large documents into smaller, meaningful sections for retrieval.

**Cosine Similarity**: A measure of how closely two vectors point in the same direction.

**Semantic Search**: Finding information based on meaning rather than exact keyword matches.

**RAG**: Retrieving relevant external information before generating an answer with a language model.

**Caching**: Temporarily storing reusable information to reduce repeated processing and improve speed.

**TTL (Time to Live)**: A rule that determines how long cached information remains valid before expiring.

**Cache Invalidation**: Removing or refreshing cached data when it becomes outdated.

**Metadata**: Additional information describing a record or document, such as its owner, date, category, or version.

**Data Persistence**: Keeping information available even after an application restarts.

**Access Control**: Ensuring users and services can access only the information they are authorized to use.

**Data Freshness**: How closely stored or retrieved information reflects the latest valid source data.

Suggested Reading: [Scaling RAG in Production](https://www.orivale.com/mlops/week-05-the-library-that-became-a-kingdom)
