# Stoic Server

A Node.js proxy server that provides a secure interface to OpenAI's API services, specifically designed for the Stoic Scribe project. This server acts as a middleware between your frontend application and OpenAI's APIs, handling chat completions and text-to-speech functionality.

## 🚀 Features

- **OpenAI API Proxy**: Secure proxy for OpenAI's chat completions API
- **Text-to-Speech Support**: Integration with OpenAI's TTS service
- **CORS Enabled**: Cross-origin resource sharing support for web applications
- **Static File Serving**: Serves the frontend application from the `public` directory
- **Environment Configuration**: Secure API key management using environment variables
- **Error Handling**: Comprehensive error handling and logging

## 📋 Prerequisites

- Node.js (version 14 or higher)
- npm or yarn package manager
- OpenAI API key

## 🛠️ Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd stoic-server
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables**
   Create a `.env` file in the root directory:
   ```env
   OPENAI_API_KEY=your_openai_api_key_here
   PORT=8080
   ```

4. **Start the server**
   ```bash
   npm start
   ```

The server will start running on `http://localhost:8080` (or the port specified in your environment variables).

## 🔧 Configuration

### Environment Variables

| Variable | Description | Default | Required |
|----------|-------------|---------|----------|
| `OPENAI_API_KEY` | Your OpenAI API key | - | Yes |
| `PORT` | Server port number | 8080 | No |

### Dependencies

- **express**: Web framework for Node.js
- **cors**: Cross-origin resource sharing middleware
- **dotenv**: Environment variable management
- **node-fetch**: HTTP client for making requests to OpenAI API

## 📡 API Endpoints

### 1. Chat Completions

**Endpoint:** `POST /api/ask`

**Description:** Proxy for OpenAI's chat completions API

**Request Body:**
```json
{
  "messages": [
    {
      "role": "user",
      "content": "Your message here"
    }
  ],
  "model": "gpt-4o",
  "max_tokens": 500,
  "temperature": 0.7
}
```

**Response:** Returns the OpenAI API response directly

**Example:**
```javascript
const response = await fetch('/api/ask', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
  },
  body: JSON.stringify({
    messages: [{ role: 'user', content: 'Hello, how are you?' }],
    model: 'gpt-4o',
    max_tokens: 500,
    temperature: 0.7
  })
});
```

### 2. Text-to-Speech

**Endpoint:** `POST /api/speech`

**Description:** Proxy for OpenAI's text-to-speech API

**Request Body:**
```json
{
  "input": "Text to convert to speech",
  "model": "tts-1",
  "voice": "alloy"
}
```

**Response:** Returns audio data stream

**Example:**
```javascript
const response = await fetch('/api/speech', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
  },
  body: JSON.stringify({
    input: "Hello, this is a test message.",
    model: "tts-1",
    voice: "alloy"
  })
});

// Handle audio response
const audioBlob = await response.blob();
const audioUrl = URL.createObjectURL(audioBlob);
```

## 🏗️ Project Structure

```
stoic-server/
├── package.json          # Project dependencies and scripts
├── package-lock.json     # Locked dependency versions
├── server.js            # Main server file
├── .env                 # Environment variables (create this)
├── public/              # Static files served by the server
│   ├── index.html       # Main HTML file
│   ├── assets/          # Compiled frontend assets
│   ├── favicon.ico      # Site favicon
│   └── robots.txt       # Search engine directives
└── README.md           # This file
```

## 🔒 Security Considerations

- **API Key Protection**: Never commit your `.env` file to version control
- **CORS Configuration**: The server is configured to allow cross-origin requests
- **Request Limits**: The server limits JSON payloads to 2MB
- **Error Handling**: Sensitive error information is logged server-side only

## 🚀 Deployment

### Local Development
```bash
npm start
```

### Production Deployment
1. Set up your environment variables on your hosting platform
2. Ensure your OpenAI API key has the necessary permissions
3. Deploy the application to your preferred hosting service (Heroku, Vercel, AWS, etc.)

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🆘 Support

If you encounter any issues or have questions:

1. Check the console logs for error messages
2. Verify your OpenAI API key is valid and has sufficient credits
3. Ensure all environment variables are properly set
4. Check that the required dependencies are installed

## 🔗 Related Projects

- **Stoic Scribe**: The frontend application that uses this server
- **OpenAI API**: The underlying AI services being proxied

---

**Note:** This server is specifically designed for the Stoic Scribe project and may need modifications for other use cases. 