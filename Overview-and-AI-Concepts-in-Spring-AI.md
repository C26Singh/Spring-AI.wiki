# Welcome to the Spring-AI Wiki!

## Spring AI Overview

Spring AI enables the integration of artificial intelligence functionalities with simplicity and versatility. It provides foundational abstractions that facilitate the development of AI applications. These abstractions support multiple implementations, allowing for easy component swapping with minimal code changes.

## Key Features of Spring AI

- **Model Support:** Spring AI supports major model providers such as OpenAI, Microsoft, Amazon, Google, and Hugging Face. It covers diverse model types including Chat, Text to Image, Audio Transcription, Text to Speech, and more.
  
- **Portable API:** Offers a unified API across AI providers for synchronous and stream operations. It allows access to model-specific features seamlessly.
  
- **Integration Capabilities:** Facilitates mapping AI model outputs to POJOs (Plain Old Java Objects) for streamlined application integration.
  
- **Vector Database Support:** Compatible with leading vector database providers like Apache Cassandra, Azure Vector Search, MongoDB Atlas, Neo4j, PostgreSQL/PGVector, and others. It includes a versatile SQL-like metadata filter API for enhanced data retrieval.

- **Function Calling:** Enables registration of custom functions connecting AI models to external APIs. Spring AI manages function invocation and supports defining multiple functions within a single prompt.
  
- **Spring Boot Integration:** Provides auto-configuration and starters for integrating AI models and vector stores into Spring Boot applications.

- **ETL Framework:** Includes robust support for Data Engineering through an ETL (Extract, Transform, Load) framework.

## AI Concepts

AI models are algorithms designed to process and generate information, akin to human cognitive functions. Spring AI currently supports models for processing language, image, and audio inputs and outputs.

## Prompts

Prompts are structured inputs that guide AI models like ChatGPT to generate specific outputs. Effective prompt engineering is crucial for optimizing AI responses, focusing on context and user-specific values.

## Prompt Templates

Spring AI leverages the StringTemplate library to manage prompt templates, akin to Spring MVC views. These templates facilitate dynamic prompt generation by replacing placeholders with model-specific data.

## Embeddings

![Embeddings](https://github.com/user-attachments/assets/78413678-e9ba-4d01-830c-fb1f67e108b4)

Embeddings convert textual, visual, and auditory inputs into numerical vectors, capturing their semantic meaning. These vectors facilitate tasks such as text classification and semantic search by representing similarities between inputs in multi-dimensional space.

## Tokens

Tokens are fundamental units processed by AI models, converting words into manageable units for computation. Understanding tokenization helps in optimizing AI model performance and managing token limits during processing.

## Structured Output

![Structured Output](https://github.com/user-attachments/assets/386c8c60-caf4-46e1-bdb0-ade37fbbdc87)

AI model outputs, often presented as strings resembling JSON, are structured through specialized prompts for usability. Crafting these prompts ensures the output aligns with desired data structures, enhancing application integration and usability.

## Bringing Your Data & APIs to the AI Model

To customize AI models with external data:
- **Fine-Tuning:** Adjusts internal model parameters but is resource-intensive.
- **Prompt Stuffing:** Embeds data within prompts to fit token limits, supported by Spring AI’s RAG (Retrieval Augmented Generation).
- **Function Calling:** Registers and invokes custom functions linking AI models with external APIs, managed efficiently by Spring AI.

## Retrieval Augmented Generation (RAG)

![Retrieval Augmented Generation](https://github.com/user-attachments/assets/e16ec5c0-4fe9-4a54-b97f-ad8c61857c82)

RAG incorporates relevant data into AI prompts, leveraging an ETL pipeline to transform and load unstructured data into a vector database. This enhances response accuracy by retrieving similar data pieces based on user queries.

## Function Calling

![Function Calling](https://github.com/user-attachments/assets/5289eeff-f084-4210-a978-b39671f2cca4)

Function Calling connects LLMs (Large Language Models) with external APIs, enabling real-time data access and processing. Spring AI simplifies integration through managed function invocation and supports multiple function calls within a single prompt.

## Evaluating AI Responses

Effective evaluation ensures AI responses meet user expectations:
- **Metrics:** Assess relevance, coherence, and factual correctness of responses.
- **Techniques:** Query models directly with input-output pairs and utilize vector database data for comparative analysis.
- **Spring AI Support:** Provides basic examples for response evaluation using prompts in JUnit tests, ensuring robust testing and validation of AI applications.
