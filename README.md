# Baking with the Gemini API

This project is a simple web demonstration showing how to use the Gemini API (`gemini-1.5-flash`) via LangChain to generate recipes based on an image of a baked good.

## Getting Started

1. **Set your API Key**: You must provide a valid Gemini API key.
   Create a `.env` file in the root of the project:
   ```env
   GOOGLE_API_KEY=your_api_key_here
   ```
   *You can get a Gemini API key at [https://g.co/ai/idxGetGeminiKey](https://g.co/ai/idxGetGeminiKey).*

2. **Install Dependencies**:
   ```bash
   npm install
   ```

3. **Run Locally**: 
   Start the local development server using Vite:
   ```bash
   npm run dev
   ```
   Then visit the URL provided in the terminal (usually `http://localhost:5173`).

## Tech Stack
- **Frontend**: HTML, CSS, JavaScript
- **Build Tool**: Vite
- **AI Integration**: `@google/generative-ai`, `@langchain/google-genai`
