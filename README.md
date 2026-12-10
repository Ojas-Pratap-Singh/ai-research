
# InsightFlow – AI-Powered Research Assistant

An intelligent research and content summarization application
powered by Google Gemini LLM API, Java, and Spring Boot.

## Overview

InsightFlow helps users process large amounts of web content
by generating concise, AI-powered summaries.

The application integrates a browser extension with a Spring Boot
backend and Google's Gemini API to automate content analysis
and improve research productivity.

## Key Features

- AI-powered content summarization
- Google Gemini LLM API integration
- Prompt construction and engineering
- Automated processing of selected web content
- Browser extension integration
- RESTful backend services
- JSON request and response processing
- Layered controller-service architecture

## Technology Stack

| Category | Technologies |
|---|---|
| Programming | Java |
| Backend | Spring Boot |
| Generative AI | Google Gemini API |
| AI Integration | LLM APIs, Prompt Engineering |
| API Communication | Spring WebClient, REST APIs |
| Client | Browser Extension |
| Build Tool | Maven |

## System Architecture

Browser Extension
        |
        v
Spring Boot REST API
        |
        v
Research Service
        |
        v
Prompt Construction
        |
        v
Google Gemini LLM API
        |
        v
AI-Generated Summary

## How It Works

1. The user selects content from a webpage.
2. The browser extension sends the selected text to the backend.
3. The backend constructs a prompt for the Gemini model.
4. Spring WebClient sends the request to the Gemini API.
5. The application processes the generated response.
6. The AI-generated summary is returned to the user.

## AI Engineering Concepts

- Large Language Model integration
- Prompt engineering
- Natural language content summarization
- AI-powered workflow automation
- External AI service integration
- Structured API response processing

## Use Cases

- Research assistance
- Web article summarization
- Information extraction
- Knowledge management
- Learning and productivity tools

## Future Enhancements

- Retrieval-Augmented Generation (RAG)
- Document and PDF summarization
- Vector database integration
- Semantic search using embeddings
- Multiple LLM provider support
- Summary history and persistence
- User authentication

## Author

Ojas Pratap Singh

Software Developer | Java | Spring Boot | Generative AI 
