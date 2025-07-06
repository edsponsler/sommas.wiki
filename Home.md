# Welcome to the SOMMAS Project Wiki

This wiki is the central hub for information about the Society of Mind Multi-Agent System (SOMMAS) project.

## Project Goal

The primary goal of the SOMMAS Project is to develop an indispensable AI-powered conversational partner for the implementation of the "Emergent Intelligence Framework". Its purpose is to bridge the profound, often philosophical, concepts of Marvin Minsky's "Society of Mind" with the practical, scalable realities of modern cloud computing and AI development. The SOMMAS functions as a subject matter expert, drawing from an extensive, curated corpus to facilitate the navigation of the immense challenges inherent in implementing the Framework.

## Current State

The project has successfully completed all three initial phases of development. The SOMMAS is currently a fully functional web application with the following capabilities:

* **Conversational Interface**: A user-friendly chat UI built with Streamlit.
* **Grounded Knowledge**: The agent's knowledge is strictly limited to a curated corpus indexed in a Vertex AI Search datastore.
* **Multi-Tool Reasoning**: The agent is equipped with two distinct tools and can autonomously choose the correct one based on the user's query:
    1.  A **simple search tool** for answering direct, factual questions.
    2.  An **advanced LangGraph-based tool** that performs multi-step reasoning to generate novel architectural proposals for complex, high-level requests.

## Future Development

The SOMMAS is a powerful foundation that can be extended in many ways:

* **Corpus Expansion**: The most impactful improvement would be to expand the knowledge base with more technical documentation (e.g., other cloud providers, different agentic frameworks), research papers, and internal best-practice documents.
* **Advanced Tool Development**: Building more specialized LangGraph tools, such as a tool to explicitly compare and contrast frameworks or a tool to design the "K-line" analogue using a graph database.
* **Deployment and Scalability**: Containerizing the application with Docker and deploying it on Google Cloud Run to make it available to a wider team.

## Getting Started

To get a local copy of the project up and running, please follow the comprehensive tutorials in the project's main **[README.md](https://github.com/edsponsler/sommas/blob/main/README.md)** file.

## Core Document

The central theoretical document that this project aims to help implement can be found here:

* **[Emergent Intelligence: A Framework for Multi-Agent Systems Inspired by Minsky's Society of Mind (PDF)](https://github.com/edsponsler/sommas/blob/main/docs/Emergent-Intelligence_A-Framework-for-Multi-Agent-Systems-Inspired-by-Minsky-Society-of-Mind.pdf)**

## System Architecture

The diagram below illustrates the high-level architecture of the SOMMAS application as it currently stands.

```mermaid
graph TD
    subgraph User Interface
        A[Streamlit Web App]
    end

    subgraph Agent Core
        A -- User Query --> B{ADK Agent Supervisor};
        B -- Chooses Tool --> C[Simple Search Tool];
        B -- Chooses Tool --> D[Advanced LangGraph Tool];
    end

    subgraph Tools
        subgraph Simple Factual Search
            C -- "Factual Question" --> E[Vertex AI Search];
        end
        subgraph Advanced Strategic Proposal
            D -- "Architectural Question" --> F[1 Survey Technologies];
            F -- Research Results --> G[2 Synthesize Proposal];
        end
    end

    subgraph Backend Services
        E -- Retrieves Chunks --> H[(Knowledge Base <br> GCS & Vertex AI)];
        F -- Retrieves Chunks --> H;
        G -- Generates Text --> I{{Google Gemini LLM}};
    end

    subgraph Final Output
       G -- Proposal --> B;
       E -- Factual Context --> B;
       B -- Synthesized Answer --> A;
    end
```

