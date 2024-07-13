Spring CLI vs Spring Boot CLI

java 17
Spring cli
Currently, the Spring CLI only supports Maven projects.

Create a new Spring AI application:

Install Spring CLI.
Run spring boot new --from ai --name myai.
Follow the README for setup.
Integrate AI into an existing Maven project:

Run spring boot add ai.
Ensure dependencies are added.
Using Spring Initializr:

Visit [start.spring.io](https://start.spring.io/).
Select AI models and vector stores.
Generate and download the project.
Manual dependency addition:

Add milestone and snapshot repositories.
Use Spring AI BOM for dependency management.


