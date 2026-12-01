# AI Chatbot 🤖

## About
An AI-powered chatbot built using JavaScript, Node.js, and Groq API. It interacts with users, understands their questions, and generates intelligent responses in real time.

## Features
- Interactive AI chatbot
- Real-time responses
- User-friendly terminal interface
- Continuous conversation until exit
- Error handling

## Technologies Used
- JavaScript
- Node.js
- Groq API
- dotenv
- Readline

## Installation

1. Clone the repository:
   ```bash
   git clone YOUR_GITHUB_REPOSITORY_URL
   ```

2. Open the project folder:
   ```bash
   cd AI-Chatbot
   ```

3. Install dependencies:
   ```bash
   npm install groq-sdk dotenv
   ```

4. Create a `.env` file:
   ```env
   GROQ_API_KEY=your_api_key
   ```

5. Run the chatbot:
   ```bash
   node index.js
   ```

## Usage

- Enter your question in the terminal.
- The chatbot generates an AI response.
- Type `exit` to stop the chatbot.

## API Model
`openai/gpt-oss-20b` (via Groq)

## Author
Vidyashree Khot

## Note
Keep your API key private. Never upload your `.env` file to GitHub.
