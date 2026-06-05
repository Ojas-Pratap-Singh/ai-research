# InsightFlow – Research & Content Summarization Platform

InsightFlow is a Spring Boot-based application that generates concise summaries from selected web content using Google's Gemini API.

## Features

- Summarize selected webpage content
- AI-powered content processing using Gemini API
- REST APIs built with Spring Boot
- Browser extension integration
- Clean controller-service architecture
- JSON request/response handling

## Tech Stack

- Java
- Spring Boot
- Gemini API
- Spring WebClient
- REST APIs
- Maven
- Browser Extension

## Architecture

Browser Extension → Spring Boot API → Service Layer → Gemini API → Generated Summary

## How It Works

1. User selects content on a webpage.
2. Browser extension sends the content to the Spring Boot backend.
3. Backend creates a prompt and sends it to Gemini API.
4. Gemini generates a summary.
5. Summary is returned and displayed to the user.

## Future Enhancements

- User Authentication
- Summary History
- Multiple Summary Formats
- Database Integration
- Support for Multiple AI Providers

## Learning Outcomes

- Spring Boot REST API Development
- External API Integration
- Spring WebClient
- JSON Processing
- Browser Extension Integration
- Prompt Engineering Basics
