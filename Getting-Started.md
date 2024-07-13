Spring CLI vs Spring Boot CLI

java 17
Spring cli
Currently, the Spring CLI only supports Maven projects.

Spring AI: Getting Started
Overview
Spring AI simplifies adding AI functionalities to Spring applications using tools like Spring CLI and Spring Initializr.

Key Tools
Spring CLI: Command-line tool for creating and managing Spring applications.
Spring Initializr: Web-based tool for generating Spring project templates.
Spring AI BOM: Ensures consistent dependency versions.
Steps to Create a Spring AI Application
Install Spring CLI

Download and install the latest Spring CLI release.
Create a New AI Application
spring boot new --from ai --name myai
Follow the README.md for API key setup and running the app.

Add AI to an Existing Maven Project
spring boot add ai

Using Spring Initializr
Generate a New Project
Visit [start.spring.io](https://start.spring.io/).
Select AI Models and Vector Stores.
Download the project.
Adding Dependencies Manually
Add Repositories

Maven: Add to pom.xml:
<repositories>
  <repository>
    <id>spring-milestones</id>
    <name>Spring Milestones</name>
    <url>https://repo.spring.io/milestone</url>
    <snapshots>
      <enabled>false</enabled>
    </snapshots>
  </repository>
  <repository>
    <id>spring-snapshots</id>
    <name>Spring Snapshots</name>
    <url>https://repo.spring.io/snapshot</url>
    <releases>
      <enabled>false</enabled>
    </releases>
  </repository>
</repositories>

Gradle: Add to build.gradle:
repositories {
  mavenCentral()
  maven { url 'https://repo.spring.io/milestone' }
  maven { url 'https://repo.spring.io/snapshot' }
}

Use Spring AI BOM

Maven: Add to pom.xml:


