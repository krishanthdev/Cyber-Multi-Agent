# Cyber-Multi-Agent

A multi-agent system intended to be useful to a cybersecurity engineer **during** the work rather
than one that explains the work: writing scripts and code, building tooling for a given task, and
operating existing tools, with the agents coordinating through LangChain.

**Status: early. Design and corpus building.** The directory structure is scaffolded and the
current work is the retrieval corpus. Nothing here is finished and nothing here should be pointed
at a real system yet.

## Why there is a retrieval layer

Correctness, not convenience.

A generated command is only useful if the flag actually exists in the version that is installed.
An agent that writes plausible syntax from memory is worse than no agent at all, because in
security a confidently wrong command is not a weak answer. It is a broken system, or a false
sense of safety.

So one agent is a retrieval specialist over a curated corpus, answering from the documents and
citing them rather than from model memory. The corpus is the part that decides whether any of
this is worth running:

- definitions and concepts
- tooling per use case
- working commands and code
- Linux interface material
- release notes across the versions that matter, so version specific behaviour is grounded

## Planned structure

| Directory | Purpose |
|---|---|
| `agents/` | The agent definitions and their coordination |
| `tools/` | Tool implementations the agents can call |
| `app/` | The interface layer |
| `data/` | The corpus: sources and processed chunks |

## Tech stack

Python, LangChain, retrieval augmented generation, Linux

## Background

This follows on from an earlier multi-agent RAG system I worked on, where I built the hybrid
retrieval, combining FAISS for meaning with BM25 for exact terms, and the judge module that
verifies an answer against its retrieved sources before it is returned.

The question carried into this project is the same one: **can the output be trusted at the moment
it sounds most confident.**

## Author

Krishanth Dev Naresh Newton. MSc Artificial Intelligence Systems, EPITA Paris.
https://github.com/krishanthdev
