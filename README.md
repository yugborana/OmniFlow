# 🎙️ AI Voice Search Agent
 
A multimodal Streamlit application that combines voice input, AI-powered search capabilities, and text-to-speech output. Built with LangChain, LangGraph, and the Groq API, this agent provides an intelligent interface for asking questions and getting answers through voice or text.
 
## 🌟 Features
 
### Multimodal Input/Output
- **Voice Input**: Record audio directly in the app and have it transcribed via Groq's Whisper API
- **Text Input**: Type queries directly into the interface
- **Voice Output**: Responses are automatically converted to speech using Edge TTS
- **Image Generation**: Generate images from text descriptions using Cloudflare Workers AI
 
### Intelligent Tool Use
The agent is powered by LangGraph and has access to three specialized tools:
 
1. **Web Search Tool** (`search_the_web`)
   - Uses SerpAPI to perform Google searches
   - Extracts answer boxes, titles, and snippets from search results
   - Ideal for current events, weather, and factual queries
 
2. **Web Scraping Tool** (`scrape_web_page`)
   - Retrieves full text content from web pages
   - Uses BeautifulSoup to parse HTML and extract clean text
   - Truncates large pages to avoid overwhelming the LLM context
   - Useful for extracting detailed information from specific URLs
 
3. **Image Generation Tool** (`generate_image`)
   - Creates images from text descriptions
   - Powered by Cloudflare Workers AI (DreamShaper-8-LCM model)
   - Saves generated images as JPG files for display
 
### Conversation Management
- **Multi-thread Conversations**: Maintain multiple independent conversation threads
- **SQLite-backed Memory**: All conversations are persisted using LangGraph's SQLiteSaver
- **Thread History**: Switch between past conversations, each with its own context
- **Session Tracking**: Each conversation has a unique thread ID for organization
 
### Intelligent Agent Architecture
- **Automatic Tool Routing**: The agent decides which tool to use based on the user's query
- **Context-Aware**: Remembers conversation history within each thread
- **Iterative Tool Loop**: Automatically loops between the agent and tools until it reaches a final answer
- **Error Handling**: Gracefully handles API failures and tool errors
 
## 🏗️ Architecture
 
### Core Components
 
#### `app.py` - Streamlit UI
The main interface that users interact with. Handles:
- Session state management for tracking conversations and audio
- Audio recording and transcription
- Text input and submission
- Conversation history display with multimedia (text, images, audio)
- Sidebar for creating new chats and switching between threads
- Integration with all backend modules
 
#### `llm.py` - LangGraph Agent Engine
The intelligence center of the application:
- Initializes ChatGroq LLM (llama-3.3-70b model)
- Sets up the LangGraph state machine with agent and tool nodes
- Defines the system prompt with tool instructions
- Manages SQLite memory for persistent conversations
- Provides functions to run the agent and retrieve conversation history
 
#### `search.py` - Web Search Tool
Uses SerpAPI to perform Google searches:
- Extracts direct answer boxes
- Retrieves top 3 organic search results with titles and snippets
- Returns formatted text suitable for LLM processing
 
#### `web_scraper.py` - Web Page Scraper
Extracts content from web pages:
- Uses requests with browser-like headers
- Parses HTML with BeautifulSoup
- Removes non-content elements (scripts, styles, navigation)
- Truncates large content to ~8000 characters
- Handles errors gracefully with descriptive messages
 
#### `image_gen.py` - Image Generation Tool
Creates images using Cloudflare Workers AI:
- Sends text prompts to the DreamShaper-8-LCM model
- Saves generated images as JPG files with timestamps
- Provides clear feedback on success or failure
- Includes safeguards against repeated generation attempts
 
#### `audio_transcribe.py` - Speech-to-Text
Converts audio to text using Groq's Whisper API:
- Accepts audio bytes in any format supported by Whisper
- Uses the large-v3 model for high accuracy
- Returns plain text transcription
- Includes error handling for API failures
 
#### `tts.py` - Text-to-Speech
Generates audio from text using Edge TTS:
- Converts text responses to natural-sounding speech
- Uses en-US-GuyNeural voice
- Runs async speech generation in a synchronous wrapper
- Returns file path to the generated MP3 audio
 
## 🚀 Getting Started
 
### Prerequisites
- Python 3.8+
- API Keys for:
  - **Groq** (for LLM and Whisper transcription)
  - **SerpAPI** (for web search)
  - **Cloudflare** (for image generation - Account ID and API Token)
  - OpenAI API key (optional, for edge-tts)
 
### Installation
 
1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd voice-search-agent
   ```
 
2. **Create a virtual environment**
   ```bash
   python -m venv .venv
   source .venv/bin/activate  # On Windows: .venv\Scripts\activate
   ```
 
3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```
   
   Key dependencies:
   - `streamlit` - Web UI framework
   - `langchain` & `langchain-groq` - LLM framework
   - `langgraph` - Agent orchestration
   - `groq` - Groq API client
   - `serpapi` - Web search API
   - `requests` & `beautifulsoup4` - Web scraping
   - `edge-tts` - Text-to-speech
   - `python-dotenv` - Environment variables
 
4. **Configure environment variables**
   
   Create a `.env` file in the project root:
   ```env
   # Groq API (for LLM and Whisper)
   GROQ_API_KEY=your_groq_api_key_here
   
   # SerpAPI (for web search)
   SERPAPI_API_KEY=your_serpapi_key_here
   
   # Cloudflare (for image generation)
   CLOUDFLARE_API_TOKEN=your_cloudflare_token_here
   CLOUDFLARE_ACCOUNT_ID=your_cloudflare_account_id_here
   ```
 
5. **Run the application**
   ```bash
   streamlit run components/app.py
   ```
   
   The app will open in your default browser at `http://localhost:8501`
 
## 📖 Usage Guide
 
### Voice Input
1. Navigate to the "Ask with your Voice" section
2. Click the microphone icon and record your question
3. Once you release the button, the audio is automatically transcribed
4. The agent processes your query and generates a response
5. Listen to the response via the audio player in the chat
 
### Text Input
1. Type your question in the "Type your Query" section
2. Click "Send" or press Enter
3. The agent will process your query and respond
4. Responses include text, and may include images or audio
 
### Conversation Management
- **New Chat**: Click "➕ New Chat" in the sidebar to start a fresh conversation
- **Switch Conversations**: Click on any past chat in the sidebar to load its history
- **Current Thread**: The green dot (🟢) indicates your current conversation
 
### Examples of Queries
 
**Web Search**
- "What is the weather in New York?"
- "Who is the CEO of Groq?"
- "What are the latest AI news?"
 
**Web Scraping**
- "Tell me about the content at https://example.com"
- "What does the homepage of TechCrunch say?"
 
**Image Generation**
- "Generate an image of a cyberpunk city"
- "Create a picture of a golden retriever playing in the snow"
 
**Conversational Memory**
- "My name is Alice" (first message)
- "What is my name?" (agent remembers "Alice")
 
## 🔄 How It Works
 
### Request Flow
```
User Input (Voice/Text)
    ↓
LangGraph Agent Node (decides what to do)
    ↓
Tool Decision (search, scrape, generate, or respond)
    ↓
Tool Node (executes the chosen tool)
    ↓
Agent Node (processes tool result)
    ↓
Generate Speech (TTS)
    ↓
Display Response (text + image + audio)
    ↓
Save to SQLite Memory
```
 
### Agent Decision Making
The system prompt instructs the agent:
1. For general knowledge → use `search_the_web`
2. For page content → use `scrape_web_page` (only with a URL)
3. For image creation → use `generate_image`
4. Otherwise → provide a direct answer
 
The agent automatically loops through tools until it reaches a final response.
 
## 📁 File Structure
```
voice-search-agent/
├── components/
│   ├── __init__.py           # Package initialization
│   ├── app.py                # Streamlit UI (main entry point)
│   ├── llm.py                # LangGraph agent engine
│   ├── search.py             # Web search tool
│   ├── web_scraper.py        # Web scraping tool
│   ├── image_gen.py          # Image generation tool
│   ├── audio_transcribe.py   # Speech-to-text
│   └── tts.py                # Text-to-speech
├── .env                       # Environment variables (not in git)
├── .gitignore                # Git ignore rules
├── memory.db                 # SQLite conversation database (auto-created)
└── generated_image_*.jpg     # Generated images (auto-created)
```
 
## 🔧 Configuration
 
### LLM Model
Default: `llama-3.3-70b-versatile`
 
To change the model, edit the `llm.py` file:
```python
llm = ChatGroq(
    model="different-model-name",
    temperature=0.0
)
```
 
### Image Generation Model
Default: `@cf/lykon/dreamshaper-8-lcm` (fast and quality)
 
Alternative in `image_gen.py`:
```python
# Slower but potentially higher quality:
IMAGE_MODEL_NAME = "@cf/runwayml/stable-diffusion-v1-5"
```
 
### Text-to-Speech Voice
Default: `en-US-GuyNeural` (fast, natural-sounding)
 
Available voices from edge-tts include various accents and genders. Edit `tts.py` to change.
 
### Web Scraping Limits
- Maximum content length: 8000 characters (adjust in `web_scraper.py` if needed)
- Timeout: 10 seconds per request
- User-agent: Browser-like header to avoid blocking
 
## 🐛 Troubleshooting
 
### API Key Issues
- **Error: GROQ_API_KEY not set**: Make sure your `.env` file includes `GROQ_API_KEY=...`
- **Error: SERPAPI_API_KEY not set**: Add `SERPAPI_API_KEY=...` to `.env`
- **Image generation fails**: Verify `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID` are set
 
### Audio Issues
- **Audio not playing**: Ensure the audio file path exists and browser permissions are granted
- **Transcription fails**: Check your Groq API quota and that audio quality is acceptable
- **TTS errors**: May occur if asyncio event loop is already running in certain environments
 
### Web Scraping Issues
- **404 errors**: Some websites may block automated requests
- **Truncated content**: Long pages are limited to ~8000 characters to preserve context
- **Empty content**: JavaScript-rendered pages may appear empty (consider adding Playwright)
 
### Memory/Database Issues
- **Database locked**: Close other instances of the app
- **Lost conversation history**: Check that `memory.db` file exists in the project directory
- **SQLite error**: Try deleting `memory.db` and restarting (creates fresh database)
 
## 📝 System Prompt
 
The agent operates under specific instructions defined in the system prompt:
 
```
You are a helpful and concise search assistant.
You have access to the following tools:
1. search_the_web - use this to find information or URLs.
2. scrape_web_page - use this to fetch webpage content.
3. generate_image - use this to create images.
CRITICAL RULES:
- If the user asks for general knowledge, use search_the_web.
- If the user asks for page content, use scrape_web_page (only after getting a URL).
- If the user asks to draw/create something, call generate_image.
IMAGE GENERATION PROTOCOL (IMPORTANT):
1. When you call 'generate_image', the tool will return a filename.
2. Once you receive this filename, your job is DONE.
3. You must reply to the user saying: 'I have generated the image: [filename]'.
4. DO NOT call the tool a second time to 'verify' it. STOP immediately.
```
 
## 🔐 Security Notes
 
- **API Keys**: Never commit `.env` to version control (already in `.gitignore`)
- **User-Agent**: The web scraper uses a browser-like user-agent to avoid blocking
- **Input Validation**: URLs are passed directly to requests; validate if allowing user input
- **Content Truncation**: Web scraping limits output to prevent context overflow
- **Token Limits**: Keep conversation history manageable by limiting message count if needed
 
## 🎯 Future Enhancements
 
Potential improvements:
- Add conversation summarization to manage token limits
- Implement rate limiting for API calls
- Add image/voice file upload capabilities
- Support for multiple languages
- Streaming responses for faster feedback
- Custom system prompts per conversation
- Export conversation history
- Integration with additional tools (calculator, weather API, etc.)
- Voice input language detection
- Custom voice options per user
 
## 📚 Dependencies
 
Key libraries and their purposes:
- **streamlit**: Web UI framework
- **langchain-groq**: Groq LLM integration
- **langgraph**: Agent orchestration and state management
- **groq**: Groq API client (Whisper transcription)
- **serpapi**: Google Search API
- **requests**: HTTP client
- **beautifulsoup4**: HTML parsing
- **edge-tts**: Text-to-speech conversion
- **python-dotenv**: Environment variable management
 
## 📄 License
 
This project is provided as-is for educational and commercial use.
 
## 🙋 Support
 
For issues or questions:
1. Check the Troubleshooting section above
2. Review individual module files for inline documentation
3. Verify all API keys are correctly set in `.env`
4. Check logs in the terminal where Streamlit is running
 
## 🙏 Acknowledgments
 
Built with:
- [Streamlit](https://streamlit.io/) - App framework
- [LangChain](https://python.langchain.com/) - LLM framework
- [LangGraph](https://langchain-ai.github.io/langgraph/) - Agent orchestration
- [Groq](https://groq.com/) - Fast LLM and Whisper API
- [SerpAPI](https://serpapi.com/) - Google Search API
- [Cloudflare Workers AI](https://developers.cloudflare.com/workers-ai/) - Image generation
- [Edge TTS](https://github.com/reuben/edge-tts) - Text-to-speech
