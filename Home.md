Welcome to the Spring-AI wiki!

Spring AI
incorporate artificial intelligence functionality without unnecessary complexity.
Spring AI provides abstractions that serve as the foundation for developing AI applications.
These abstractions have multiple implementations, enabling easy component swapping with minimal code changes.


Spring AI provides the following features:
Support for all major Model providers such as OpenAI, Microsoft, Amazon, Google, and Hugging Face.

Supported Model types are Chat, Text to Image, Audio Transcription, Text to Speech, and more on the way.

Portable API across AI providers for all models. Both synchronous and stream API options are supported. Dropping down to access model specific features is also supported.

Mapping of AI Model output to POJOs.

Support for all major Vector Database providers such as Apache Cassandra, Azure Vector Search, Chroma, Milvus, MongoDB Atlas, Neo4j, Oracle, PostgreSQL/PGVector, PineCone, Qdrant, Redis, and Weaviate.

Portable API across Vector Store providers, including a novel SQL-like metadata filter API that is also portable.

Function calling.

Spring Boot Auto Configuration and Starters for AI Models and Vector Stores.

ETL framework for Data Engineering.


-----------------------------------------------------------------------------------
Note:-GPT—Chat Generative Pre-trained Transformer
-------------------------------------------------------------------------------
AI Concepts

AI models are algorithms designed to process and generate information, often mimicking human cognitive functions

![image](https://github.com/user-attachments/assets/325cca62-5973-4b50-83af-38aa689c9d5a)

Spring AI currently supports models that process input and output as language, image, and audio. 
-------------------------------------------------------------------------------------------------
Prompts
inputs that guide an AI model to produce specific outputs.

Prompts are essential inputs that guide AI models like ChatGPT to produce outputs. They aren't just simple strings of text but have roles that instruct the AI on behavior and context. Creating effective prompts, known as "Prompt Engineering," is crucial for getting good results. This involves treating the AI interaction like a human conversation. Research shows that even small changes in prompt language, like using encouraging phrases, can significantly improve effectiveness.

------------------------------------------------------------------------------------------------
Prompt Templates
Creating effective prompts involves setting context and using user-specific values. Spring AI uses the StringTemplate library to manage prompts,
similar to how views work in Spring MVC. Prompts are generated from templates with placeholders filled in by a model object.

----------------------------------------------------------------------------------------------
Embeddings

![image](https://github.com/user-attachments/assets/78413678-e9ba-4d01-830c-fb1f67e108b4)

Embeddings convert text, images, and videos into numerical vectors that capture the meaning of the content. The proximity of these vectors in a multi-dimensional space indicates the similarity between the inputs. Java developers don't need to understand the complex math behind embeddings, just their role in AI systems. Embeddings are useful in applications like Retrieval Augmented Generation (RAG) for tasks such as text classification, semantic search, and product recommendations. This is because they allow AI to group related concepts based on their 'location' in a semantic space.
-----------------------------------------------------------------------------------------------
Tokens
Tokens are the building blocks of AI models, converting words into tokens on input and tokens back to words on output. In English, one token is about 75% of a word. Tokens are crucial because they determine the cost of using AI models and are subject to token limits, which restrict the amount of text processed in a single API call. To handle large texts, such as Shakespeare's works, you need strategies to divide the data to fit within these limits. The Spring AI project assists with this process.

---------------------------------------------------------------------------------------------
Structured Output
AI model outputs usually come as strings, even if they look like JSON. This necessitates creating specialized prompts to get the correct output and then converting it into a usable data structure. Structured output conversion involves using carefully crafted prompts and may require several interactions with the model to get the right format.

![image](https://github.com/user-attachments/assets/386c8c60-caf4-46e1-bdb0-ade37fbbdc87)

---------------------------------------------------------------------------------------------
Bringing Your Data & APIs to the AI Model

Note that the GPT 3.5/4.0 dataset extends only until September 2021
Three techniques exist for customizing the AI model to incorporate your data:

Fine-Tuning: Adjusts the model internally but is complex and resource-intensive.
Prompt Stuffing: Embeds data within the prompt using techniques to fit within token limits. Spring AI assists with this through Retrieval Augmented Generation (RAG).
Function Calling: Registers custom functions to connect the model to external APIs, with Spring AI simplifying the required code.

![image](https://github.com/user-attachments/assets/508378a3-d0b6-4958-ba93-f9181aa26f52)

--------------------------------------------------------------------------------------------------------------------
Retrieval Augmented Generation

Retrieval Augmented Generation (RAG) helps incorporate relevant data into AI prompts for accurate responses. It uses an ETL pipeline to read, transform, and load unstructured data into a vector database. This process involves splitting documents semantically and within the AI model’s token limits. When a user asks a question, similar document pieces are retrieved from the vector database and included in the prompt. Spring AI supports this with tools like the QuestionAnswerAdvisor to enable RAG capabilities in applications.

![image](https://github.com/user-attachments/assets/e16ec5c0-4fe9-4a54-b97f-ad8c61857c82)

--------------------------------------------------------------------------------------------------------------------
Function Calling

Large Language Models (LLMs) have outdated knowledge and can't access external data. The Function Calling mechanism connects LLMs to external APIs, providing real-time data and processing. Spring AI simplifies the code for function invocation, managing the conversation and dispatching function calls. You can define functions as @Bean and activate them in prompts. The model can make multiple function calls to gather information and generate a final response. Check the Function Calling documentation for more details on using this feature.

![image](https://github.com/user-attachments/assets/5289eeff-f084-4210-a978-b39671f2cca4)
----------------------------------------------------------------------------------------------------------------------
Evaluating AI responses