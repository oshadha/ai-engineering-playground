# Architecture

## Initial Structure

The project follows a simple layered architecture.

## Projects

### AiPlayground.Api

Responsible for HTTP endpoints and API configuration.

### AiPlayground.Application

Responsible for use cases, commands, queries, handlers, and abstractions.

### AiPlayground.Domain

Responsible for core business models.

### AiPlayground.Infrastructure

Responsible for external integrations such as AI providers, databases, vector stores, and file storage.

## Current Flow

Client → API → Application → Infrastructure → AI Provider

## Future Flow

Client → API → Application → RAG Pipeline → Vector Store → AI Model → Response