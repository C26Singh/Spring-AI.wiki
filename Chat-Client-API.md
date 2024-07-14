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


