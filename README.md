# EU-Policy-Regulation-Intelligence-System
A Retrieval-Augmented Generation (RAG) system for grounded question answering over EU regulatory documents

Overview:

This project implements an end-to-end document intelligence system designed to help users query complex EU regulatory and policy documents such as GDPR, the EU AI Act, and EU energy and climate policies.

The system is built with a strong emphasis on correctness, traceability, and failure awareness. Instead of behaving like a generic chatbot, it answers questions only when supported by source documents, explicitly cites the relevant sections, and logs potential hallucinations for later inspection.

The target use case reflects real needs of Berlin-based startups, consultancies, legaltech, and policy-driven organizations operating under EU regulations.

Problem Statement:

EU regulations are long, complex, and frequently referenced by article, paragraph, and clause. Non-experts struggle to extract precise answers, while even experts lose time navigating PDFs and cross-references.

Naive LLM solutions hallucinate legal interpretations, which is unacceptable in compliance-sensitive environments.

This system addresses the problem by:

retrieving relevant regulatory text before answering,

constraining generation strictly to retrieved sources,

returning paragraph-level citations,

and surfacing uncertainty instead of fabricating answers.

Core Features:

The system ingests official EU regulatory PDFs and builds a searchable semantic index using Qdrant as the vector database. Users can ask natural-language questions and receive answers grounded in the original documents, along with citations pointing to the exact source sections.

To ensure production-like reliability, the system includes:

structured logging of retrieval and generation steps,

detection and logging of hallucination-prone responses,

and a lightweight dashboard for monitoring answer quality over time.

Supported Document Types

The initial scope focuses on three major regulatory domains:

General Data Protection Regulation (GDPR)

EU Artificial Intelligence Act (AI Act)

EU Energy and Climate Policy documents

All documents are sourced from official EU publications and processed in their original PDF form.

System Architecture:

The system is organized as a modular pipeline.

Documents are first ingested and parsed from PDF into structured text while preserving metadata such as document name, article number, section title, and page references.

Text is then chunked using structure-aware strategies rather than fixed character limits. For example, GDPR articles and AI Act sections are treated as atomic units to preserve legal context.

Each chunk is embedded and stored in Qdrant, alongside metadata stored in PostgreSQL. At query time, user questions are embedded, relevant chunks are retrieved from Qdrant, and filtered or reranked before being passed to the language model.

The language model generates answers only from retrieved context and produces citations referencing the original document and section identifiers.

All interactions are exposed via a FastAPI backend and containerized using Docker.

Hallucination Handling and Safety Design

A key design goal of this project is to minimize hallucinations and make failures visible.

The system explicitly detects and logs cases where:

retrieved context is insufficient to answer the question,

the model attempts to infer beyond provided sources,

or answers conflict across documents.

In such cases, the system responds with a controlled “insufficient information” message rather than speculative output.

Each query generates structured logs capturing:

retrieved document IDs and similarity scores,

answer length and citation coverage,

and hallucination risk indicators.

Logging and Monitoring Dashboard

All query interactions are logged to a structured store, enabling post-hoc analysis.

A simple analytics dashboard visualizes:

frequency of unanswered or low-confidence queries,

hallucination risk trends over time,

retrieval failures by document type,

and citation coverage per response.


Technology Stack

The system is implemented using:

Python for all backend and data processing logic

FastAPI for the API layer

Qdrant as the vector database

PostgreSQL for document metadata and logs

Docker for reproducible deployment

Open-source embedding and language models suitable for local development
