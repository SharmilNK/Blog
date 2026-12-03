---
title: "Data Storage for AI Apps: PostgreSQL, pgvector, Redis and Object Storage"
track: "mlops"
week: 7
description: "Queen Leela wants an AI assistant for her citizens, but a language model alone cannot track permits or retrieve policies. This mlops story introduces the four data systems behind a production AI application: PostgreSQL for structured records, pgvector for semantic search and RAG, Redis for caching with TTL, and object storage (S3, GCS) for documents, and shows how they work together with permissions, versioning, freshness, and graceful failure."
tagline: "four keepers, four kinds of storage"
icon: "🗄️"
characters: ["Queen Leela", "The Chief Engineer", "The Keeper of Records", "The Keeper of Meaning", "The Keeper of Speed", "The Keeper of Documents"]
publishDate: 2026-12-07
draft: false
socialSnippet: "An AI chatbot that can't look up your permit status isn't an app. A kingdom story on the data layer behind real AI systems: PostgreSQL for records, pgvector for meaning, Redis for speed, and object storage for documents, all working together."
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

Queen Leela had decided to modernize Aurelia's public services. Every day, thousands of citizens visited government offices to ask about land records, tax payments, business permits, and public policies. Some waited hours just to find out whether their application had been approved. Others returned several times because they had forgotten a document or misunderstood a regulation.

The Queen wanted to build an AI assistant that could answer these questions, retrieve government documents, and help citizens track their applications without visiting the offices.

Her engineers had already selected a language model and built a simple chatbot. During the first demonstration, Leela asked, "What documents do I need to renew my business permit?"

The chatbot gave a reasonable answer.

She then asked, "What is the status of my permit application?"

The chatbot hesitated.

"Your Majesty, I don't have access to that information."

Leela frowned. "But we have thousands of permit records. Why can't it find mine?"

The Chief Engineer explained that the language model could understand questions, but it needed access to the kingdom's actual data. It also needed somewhere to store documents, remember conversations, and retrieve relevant information.

"So we need a database?" Leela asked.

"Not exactly, Your Majesty. We need different ways of storing and retrieving information. Not all information should be treated the same way."

He introduced four keepers who would manage the kingdom's information.

## The Keeper of Records — PostgreSQL

The first keeper maintained the kingdom's official records. Every citizen, application, and payment had a unique ID.

"This is **PostgreSQL**, Your Majesty. It stores structured information in tables and connects related records."

Leela asked, "So if a citizen wants to know whether their permit was approved?"

"We search the Applications table using their application ID, verify their identity, and retrieve the exact status."

"And when the permit is approved?"

"The record is updated so everyone sees the latest information."

Leela smiled. "So PostgreSQL is where we store and manage our official records."

## The Keeper of Meaning — pgvector

The second keeper managed thousands of government policies and regulations.

"A citizen may ask about a late permit renewal, while our policy calls it a renewal grace period. How do we find the right document?"

The keeper smiled. "We use **pgvector**. We divide documents into smaller chunks, convert them into embeddings, and store them in PostgreSQL."

"When a question arrives, we compare its meaning with those embeddings using **Cosine Similarity** and retrieve the closest matches."

Leela nodded. "So we search by meaning, not just exact words."

"Exactly. And when we give those documents to the AI before it answers, that's **RAG**."

## The Keeper of Speed — Redis

The third keeper noticed that citizens repeatedly asked the same questions about office hours, permit fees, and application procedures.

"Your Majesty, why make the AI search and generate the same answer every time?"

He introduced **Redis**, a fast in-memory data store.

"We use **Caching** to temporarily store frequently requested information. When another citizen asks the same question, we can reuse a valid cached answer instead of repeating the entire process."

Leela smiled. "That saves time and money."

"Exactly. We also use a **Time to Live (TTL)** so cached information expires, and refresh it when the original information changes."

## The Keeper of Documents — Object Storage

The fourth keeper arrived carrying scanned land deeds, tax receipts, photographs, and thousands of PDF documents.

"Your Majesty, these files are too large and varied to manage like ordinary records. We keep them in **Object Storage**, such as Amazon S3 or Google Cloud Storage."

Leela asked, "But how will the AI search them?"

"We store the original files in object storage, their details and locations in PostgreSQL, and their searchable text embeddings in pgvector."

"So each system has a different responsibility?"

"Exactly. Object Storage preserves the files, PostgreSQL manages their records, and pgvector helps retrieve their meaning."

## The Four Keepers Work Together

A few days later, Leela decided to test the complete system.

She entered a sample citizen account and asked:

"My business permit expires next month. What documents do I need to renew it, and have I already paid the renewal fee?"

The AI assistant received the question and first verified the citizen's identity and permissions.

It checked Redis for any valid cached information that could be reused.

Next, it queried PostgreSQL to retrieve the citizen's application details, permit expiry date, and payment status.

It then searched pgvector for the most relevant sections of the kingdom's business permit renewal policy.

The policy referred to a supporting document stored in Object Storage, so the application retrieved the authorized document.

Finally, the language model combined the verified application details with the relevant policy information and prepared a response.

"Your permit expires on November 30. The renewal policy requires proof of business registration and a valid identification document. Your renewal payment has not yet been recorded. Here is the relevant policy section and the document checklist."

Leela smiled. The answer was specific, supported by evidence, and connected to the citizen's actual records.

"But what if the database is unavailable?" she asked.

The engineer replied, "Then the system must not invent an answer. It should explain that the application status cannot be verified and ask the citizen to try again later."

"And if the policy documents are outdated?"

"We track document versions, update the embeddings when policies change, and ensure outdated information is not presented as current."

"And if another citizen asks for this person's records?"

"The system checks permissions before retrieving any private information. No keeper should reveal information simply because the language model asks for it."

Leela nodded. "Then storage alone isn't enough. We also need security, monitoring, backups, and reliable ways to recover from failure."

"Exactly, Your Majesty. The four keepers provide the foundation, but the entire system must be designed to work safely together."

That evening, the Queen reviewed the architecture one last time.

PostgreSQL remembered the kingdom's official records.

pgvector helped retrieve knowledge by meaning.

Redis made repeated work faster.

Object Storage preserved the original documents.

And the AI assistant brought the information together to help citizens.

Leela closed her notebook and smiled.

"The intelligence of our system does not come from the language model alone. It comes from knowing what information to store, where to find it, and when to trust it."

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
