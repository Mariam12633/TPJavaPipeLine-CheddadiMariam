# Java CI Pipeline with Jenkins

## Project Overview

This project implements a Continuous Integration (CI) pipeline
for a Java application using Jenkins, Maven and GitHub Webhooks.

The pipeline automates source code retrieval, compilation,
unit testing and packaging whenever changes are pushed
to the GitHub repository.

## Technologies Used

- Java 21
- Maven
- Jenkins
- JUnit 5
- Git and GitHub
- GitHub Webhooks
- ngrok

## Pipeline Stages

| Stage | Description |
|-------|-------------|
| Checkout | Retrieve source code from GitHub |
| Build | Compile the Java application |
| Test | Execute automated JUnit tests |
| Package | Generate the application artifact |

## Configuration and Execution

### 1. GitHub Webhook Configuration

![Webhook Configuration](captures/webhook_config.png)

### 2. GitHub Webhook Verification

![Webhook Verification](captures/webhook.png)

### 3. Jenkins Multibranch Pipeline Configuration

![Pipeline Configuration](captures/pipeline-config.png)

![Pipeline Configuration Details](captures/pipeline-config2.png)

### 4. Pipeline Execution Results

![Pipeline Results](captures/result.png)


