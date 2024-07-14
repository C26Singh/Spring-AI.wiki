fluent api
![image](https://github.com/user-attachments/assets/1a145c30-d8a3-4651-b975-18b465e08407)


Chat Client API
The ChatClient's fluent API allows for easy communication with AI Models, supporting both synchronous and reactive programming. It builds prompts composed of user and system messages, guiding the AI's output and behavior. These messages include placeholders for runtime customization based on user input. Additionally, prompt options like AI Model selection and temperature settings adjust the creativity of the responses.


Creating a ChatClient
Using an autoconfigured ChatClient.Builder
![image](https://github.com/user-attachments/assets/e43d05b6-6214-47c2-bf91-7e71ce432155)
![image](https://github.com/user-attachments/assets/94c260da-4e8d-4f81-b5be-7038507fab26)

Returning a ChatResponse

The AI model's response, defined by the ChatResponse type, includes metadata and can contain multiple responses (Generations). Metadata includes the number of tokens used, which is important for cost considerations since AI models charge based on token usage. To get the ChatResponse object with metadata, use chatResponse() after the call() method:
![image](https://github.com/user-attachments/assets/7d752307-ad90-45c2-bbf8-ebf122123d13)

![image](https://github.com/user-attachments/assets/cf9a88d8-5e10-477a-a266-1a05be351610)
![image](https://github.com/user-attachments/assets/0d693112-e84c-43f4-abea-52273b822a9d)
![image](https://github.com/user-attachments/assets/da03449c-e299-49ec-8911-4ec3dc887e6f)
![image](https://github.com/user-attachments/assets/e49c686c-8a9b-4f77-a3ed-2bc835377f27)
![image](https://github.com/user-attachments/assets/94561994-1f62-415e-88cd-b4734886d1a7)
![image](https://github.com/user-attachments/assets/ef894f84-5584-4e89-a9d3-22c539f38cf7)
![image](https://github.com/user-attachments/assets/03866796-0344-41ce-b961-9044940fc433)
![image](https://github.com/user-attachments/assets/1a07606c-6e99-48c3-88a2-5dfb8e8b1701)
![image](https://github.com/user-attachments/assets/4c7425fc-63cf-4512-9545-3ff3a1055ca9)


Default System Text with parameters
![image](https://github.com/user-attachments/assets/d8241afd-b175-404a-8e01-781b81b94e4a)
![image](https://github.com/user-attachments/assets/770fd72b-bd6b-471d-bde4-f4c6b2269d21)
![image](https://github.com/user-attachments/assets/7fe572cd-2493-4afb-b606-c6a742918a43)

![image](https://github.com/user-attachments/assets/09c3e796-8a13-48e2-9a62-0941b2707db2)
![image](https://github.com/user-attachments/assets/50014427-eab5-4b93-89c9-f7dab26f5681)


Advisors
![image](https://github.com/user-attachments/assets/80c77f41-a4c8-409c-84bb-6df95b33a4b4)

Retrieval Augmented Generation
![image](https://github.com/user-attachments/assets/32b57afa-337d-4ba2-9c77-8eef9f7188dc)
![image](https://github.com/user-attachments/assets/5d833cda-963e-4046-8bd8-909e3462590b)
![image](https://github.com/user-attachments/assets/b57bd5a1-b8b8-407d-b6ce-3fefa27f27af)
![image](https://github.com/user-attachments/assets/4da9a098-5fcf-4706-a012-9ca828bd3605)
![image](https://github.com/user-attachments/assets/2fea7131-d287-4313-8a05-76cfd9e0720e)
![image](https://github.com/user-attachments/assets/36295a24-98d9-4d10-9516-7a855b19a6f1)
![image](https://github.com/user-attachments/assets/4bf7871d-94ee-4c4c-9e67-4a062c095b31)
![image](https://github.com/user-attachments/assets/7dddcbc2-fbaf-40b3-b8d7-1ea7c847e5e7)



