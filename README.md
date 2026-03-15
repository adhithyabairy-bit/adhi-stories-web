# Adhi Stories - AI Story & Art Weaver

A sophisticated AI-powered application that weaves user-provided elements into structured narratives and generates thematic illustrations using Gemini.

## Features
- **Story Generation:** Uses Gemini to create structured stories in multiple languages and genres.
- **AI Art Weaver:** Generates 5 thematic illustrations for each story in various styles (Cartoon, Realistic, etc.).
- **Text-to-Speech:** Listen to your stories with high-quality AI voices.
- **Multilingual Support:** Supports 20+ languages including Hindi, Tamil, Spanish, and more.

## Tech Stack
- **Frontend:** React 19, TypeScript, Tailwind CSS
- **AI Models:** 
  - Story: `gemini-3-flash-preview`
  - Images: `gemini-2.5-flash-image`
  - Speech: `gemini-2.5-flash-preview-tts`
- **Build Tool:** Vite

## Getting Started

### Prerequisites
- Node.js installed
- A Gemini API Key (from [Google AI Studio](https://aistudio.google.com/))

### Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/adhithyabairy-bit/adhi-stories-website.git
   cd adhi-stories-website
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Create a `.env` file in the root and add your API key:
   ```env
   GEMINI_API_KEY=your_api_key_here
   ```
4. Start the development server:
   ```bash
   npm run dev
   ```

## License
MIT
