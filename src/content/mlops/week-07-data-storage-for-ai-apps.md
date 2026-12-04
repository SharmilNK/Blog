---
title: "Data Storage for AI Apps"
track: "mlops"
week: 7
description: " PostgreSQL, VectorDB, Redis and Object storage (S3, GCS)."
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

It is a grey morning in Aurelia. The line outside the record office already curls around the courtyard.

*Queen Leela* watches it from her window. Somewhere in that line is Aarav, a baker whose business permit expires at the end of the month. He has come twice already but was sent back, once because he forgot a document and once because the clerk had gone to lunch. Today he was here again, just to ask one thing.

*"What do I need to renew my permit, and have are there any pending charges I need to pay?"*

For centuries the kingdom has answered such questions through clerks, ledgers, and patience. But Queen Leela wanted her reign to be efficient, convinient and faster. She decided it was time to try something new.

Pre-read: [Vector DB & RAG](https://www.orivale.com/concepts/week-03-vectordb-rag), *what is an embedding, and what is RAG?*

Queen Leela sat down and asked the Royal Counciler, "What documents do I need to renew a business permit?" she asked.

The Royal Counciler answered verbatim, in a clear tone. 

Then she asked the real question, "What is the status of Aarav's permit application?"

The Royal Counciler paused : "Your Majesty, I do not have access to that information."

Queen Leela frowned. "We hold thousands of permit records. Why can't you find one baker's?"

*The Chief Engineer* stepped forward, " If I may, Majesty, our Royal Counciler needs keepers who can remember answers of individual records. 
Let me introduce them to you - 

*The Keeper of Records*, who has kept the kingdom's ledgers for 30 years. Every citizen, every permit, every payment was a row in his books, each with its own number. He forgot nothing and misplaced nothing.

*The Keeper of Meaning* is a little different. She does not care for exact words. She listened for what people meant and matched their meaning. For example, matching a worried "my permit is late" to a clause the law called a renewal grace period.

*The Keeper of Speed* , can be quiet impatient and hates doing the same work twice. He keeps a small box by the door with answers to the questions everyone asked, and hands them out before you have finished speaking.

*The Keeper of Documents* is a quiet giant with a warehouse behind him, full of scanned deeds, tax receipts, portraits, and thousands of heavy scrolls no ledger could ever hold.

![Queen Leela asks to build an AI assistant, and meets her four keepers: PostgreSQL for records, a vector database for meaning, Redis for speed, and object storage for documents](/images/mlops/week-02/DB_systems.png)

Queen Leela turned to the first keeper. "Alright. Aarav wants to know if his permit was approved."

*The Keeper of Records* opened a great book.

"I keep the official records in neat tables, one row for each application, linked to the citizen who filed it. I find Aarav by his number, read his row, and tell you the exact status: Pending Approval"

"That is called **PostgreSQL**," said *the Chief Engineer*. "Structured records the kingdom can trust."

Queen Leela nodded. "So **PostgreSQL** is where our facts live."

Then she raised the harder case. "But the law is not a tidy table. Aarav spoke of a late renewal. Our statute never uses those words."

*The Keeper of Meaning* smiled, "I do not search for words, Majesty. I cut each policy into small **chunks**, and for every chunk I write down its meaning as a list of numbers, an **embedding**. When a question arrives, I turn it into numbers too, and look for the chunks whose numbers point the same way. I am a **vector database**."

"Point the same way?" Queen Leela asked.

"**Cosine Similarity**. A late renewal and a renewal grace period sit close together even with no shared words. Searching by meaning instead of spelling is **semantic search**."

Queen Leela smiled, "That is different and smart. "

Just then *the Keeper of Speed* groaned, "Majesty, 1,000 citizens this morning asked the very same thing: what are the permit fees? Must the assistant work it out 1,000 times?"

"I hope not. We need to avoid the rework. What would you do instead?" Queen Leela asked.

He tapped his little box. "The first time, I keep the answer here. The next 999 times, I hand it straight over. Storing ready answers is **Caching**, and it works because people ask the same few questions again and again. This is **redis**"

Queen Leela nodded and looked at the last keeper, "Do you have Aarav's original deed, the one with the royal seal?"

*The Keeper of Documents* lifted a heavy scroll.

"Files like this are too large and too varied for any ledger. I keep the originals in a great warehouse, **Object Storage**, the kind the outer kingdoms call Amazon S3 or Google Cloud Storage. I hold the file. *The Keeper of Records* holds a note of where it lives. *The Keeper of Meaning* holds the embedding of its words."

"So each of you guards a different thing," Queen Leela said, "The original file, the record, and the meaning. Same document, in three different hands."

Queen Leela, "Well then, lets test this out. I pick the eleventh person standing in line. Tell me when their permit expires and what they need to do to renew it?"

The Royal Counciler moved through the keepers in turn. 

He checked *the Keeper of Speed* for a ready answer. 

Then asked *the Keeper of Records* for the citizen's permit date and payment. 

and asked *the Keeper of Meaning* for the right slice of the renewal policy. That slice pointed to a form in the warehouse, so he fetched the file from 

*the Keeper of Documents*. 

He then answered, "The permit expires on November 30. The renewal requires proof of business registration and a valid identification document. The renewal fee has not yet been recorded. Here is the policy and the checklist."

Queen Leela smiled. The answer was exact, grounded in real records, and true. 

Then she asked the questions a ruler must, "What if a keeper falls ill, and the records cannot be reached?"

"Then we must not invent an answer," said *the Chief Engineer*. "It says plainly that it cannot verify the status, and asks the citizen to return shortly. A guess is worse than a delay."

Leela nodded slowly. "So storage alone is not enough. We also need guards, watchmen, copies, and a way to recover when something breaks."

"Exactly, Majesty. The four keepers are the foundation. The safety is in how we make them stand together."

That evening she wrote it down for the council, one line each:

*PostgreSQL remembers the kingdom's records.*

*VectorDB retrieves knowledge by its meaning.*

*Redis makes the repeated work fast.*

*Object Storage preserves the original documents.*

She closed the notebook and smiled.



That afternoon, when it was Aarav turn at the Registry Office, he asked his question once more. 
This time the answer came back before he had finished speaking.


## Terminology

**PostgreSQL**: A relational database that stores structured records and supports reliable transactions.

**VectorDB**: A DB that stores embeddings and performs vector similarity searches.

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
