# Brevite

A text summarization tool that uses both local (Ollama) and cloud (GROQ) AI models to generate summaries.

## Features

- Text summarization with different styles (TLDR, Bullet Points, ELI5)
- Support for multiple AI models (Llama 3, Gemma 2)
- User authentication with Google
- Usage limits for both guest and authenticated users
- Dark mode support

## Prerequisites

- Node.js
- Ollama (for local summarization)
- Supabase account
- GROQ API key

## Setup

1. Clone the repository
2. Copy `.env.example` to `.env.local` and fill in your environment variables
3. Install dependencies:
   ```bash
   npm install
