# 🤖 Robots-AI: Multi-Agent AI Assistant Platform

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

A sophisticated multi-agent AI system built with React frontend and Python backend, featuring specialized AI agents for various tasks including coding, finance, news, real estate, travel, image generation, and shopping assistance.

## ✨ Features

### 🤖 Specialized AI Agents
- **Coding Agent**: Programming assistance, debugging, and code reviews
- **Finance Agent**: Investment advice, financial planning, and market analysis
- **News Agent**: Real-time news aggregation and analysis
- **Real Estate Agent**: Property search, market insights, and investment guidance
- **Travel Agent**: Trip planning, recommendations, and travel assistance
- **Image Generator**: AI-powered image creation and editing
- **Shopping Agent**: Product search, price comparison, and shopping assistance
- **Games Agent**: Interactive chess gameplay with strategy and analysis

### 🎨 Modern UI/UX
- **Responsive Design**: Works seamlessly on desktop
- **Real-time Chat**: Interactive chat interface with typing indicators
- **File Upload**: Support for images, documents, and various file types
- **Agent Avatars**: Dynamic pose animations for each agent
- **Personalization**: Agents address users by name for personalized experience

### 🔧 Technical Features
- **Multi-modal Support**: Text and image processing capabilities
- **File Processing**: OCR, PDF parsing, document analysis
- **Memory System**: Conversation history and context retention
- **Real-time Chat**: Interactive chat interface with typing indicators
- **Interactive Games**: Real-time chess gameplay with move validation
- **Service Worker**: Cached assets for faster loading

## ⚠️ Current Limitations

### Image Generation
- **Processing Time**: Image generation takes 2-10 minutes depending on the AI Horde queue and model selection
- **Queue-based System**: Processing time varies based on server load and model popularity

### Speech Features
- **Speech-to-Text**: Not yet integrated
- **Speech-to-Speech**: Not yet integrated
- **Voice Features**: Text-based communication only

### Real Estate Search
- **Geographic Coverage**: Real estate active listings search is limited to USA properties only

## 🚀 Quick Start

### Prerequisites
- Python 3.11
- Node.js 18+
- Conda (recommended)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/saaye218-sun/Multi-Agent-Assistant-RAG-LangChain.git
   cd Multi-Agent-Assistant-RAG-LangChain
   ```

2. **Create and activate conda environment**
   ```bash
   conda create -n robots_app python=3.11 nodejs
   conda activate robots_app
   ```

3. **Install backend dependencies**
   ```bash
   cd robots_backend
   pip install -r requirements.txt
   ```

4. **Install frontend dependencies**
   ```bash
   cd robots_frontend
   npm install
   ```

5. **Set up environment variables**
   ```bash
   # In robots_backend folder, create .env file
   cp .env.example .env
   # Edit .env with your API keys
   ```

6. **Set up Supabase database**
> See [How to Get Your Free Supabase Project URL and Anon Key (frontend README)](robots_frontend/README.md#-how-to-get-your-free-supabase-project-url-and-anon-key)
   - Create tables for conversations and messages
   - Enable Row Level Security (RLS)
   - Set up access policies

7. **Start the backend**
   ```bash
   cd robots_backend
   uvicorn main:app --reload --host 0.0.0.0 --port 8000 --log-level debug
   ```

8. **Start the frontend**
   ```bash
   cd robots_frontend
   npm run dev
   ```

9. **Open your browser**
   Navigate to `http://localhost:5173`

## 🔑 Environment Variables

Create a `.env` file in the `robots_backend` directory:

> **Need help finding and registering for free API keys?**
> See [How to Get Free API Keys (backend README)](robots_backend/README.md#-how-to-get-free-api-keys)

```env
# Google AI API (free with limited refreshable usage per day)
GOOGLE_API_KEY=your_google_api_key_here

# Composio MCP API (for search tools, free with limited refreshable usage per month)
COMPOSIO_API_KEY=your_composio_api_key_here
COMPOSIO_USER_ID='The email you signed up with on composio'

# LangSmith (if you want to observe for debugging)
LANGCHAIN_TRACING_V2=true
LANGCHAIN_ENDPOINT=https://api.smith.langchain.com
LANGCHAIN_API_KEY='your_langchain_api_key'
LANGCHAIN_PROJECT='your_project_name'

# image generation (100% free, but has queue depends on the model you use.)
AI_Horde_API_KEY='your_ai_horde_api_key'

# openrouteservice endpoints for maps tools(free with limited refreshable usage per day)
HeiGIT_API_KEY='your_heigit_api_key'

# RealtyUS API for real estate listings (USA only, free with limited usage)
RAPIDAPI_KEY='your_rapidapi_key'

# CORS Settings
CORS_ORIGINS=http://localhost:5173,http://127.0.0.1:5173
```

## 🏗️ Project Structure

```
robots-ai/
├── README.md                    # This file
├── robots_backend/              # Python FastAPI backend
│   ├── main.py                 # Main application entry point
│   ├── requirements.txt        # Python dependencies
│   ├── agent_*.py             # Individual agent implementations
│   ├── tools.py               # Shared tools and utilities
│   ├── RealtyUS_tools.py      # Real estate API tools
│   ├── file_processor.py      # File processing logic
│   ├── summarize.py           # Conversation summarization endpoint
│   └── uploaded_files/        # User uploaded files
├── robots_frontend/            # React TypeScript frontend
│   ├── package.json           # Node.js dependencies
│   ├── src/                   # Source code
│   │   ├── components/        # React components
│   │   ├── pages/            # Page components
│   │   ├── hooks/            # Custom React hooks
│   │   └── utils/            # Utility functions
│   └── public/               # Static assets
└── docs/                     # Documentation
```

## 🤖 Agent Capabilities

### Coding Agent
- Code generation and debugging
- Programming language support
- Code review and optimization
- Technical documentation

### Finance Agent
- Investment analysis
- Market research
- Financial planning
- Portfolio management

### News Agent
- Real-time news aggregation
- Topic-specific news filtering
- News analysis and summaries
- Trend identification

### Real Estate Agent
- Property search assistance (USA only)
- Real-time rental and sale listings via RealtyUS API
- Market analysis and investment guidance
- Location insights with interactive maps
- Points of interest search around properties
- Property type filtering (apartments, houses, condos, etc.)
- Display inline maps with property markers
- Display inline images of properties

### Travel Agent
- Trip planning
- Destination recommendations
- Flights and hotel search
- Itinerary creation
- Display inline maps for hotels or most interesting places
- Display inline images the hotels or places

### Image Generator
- AI-powered image creation
- Style transfer
- Image editing
- Creative design assistance

### Shopping Agent
- Product search
- Price comparison
- Shopping recommendations
- Deal hunting

### Games Agent
- Interactive chess gameplay with real-time board updates
- Move validation and legal move checking
- Strategy explanations and move analysis
- Natural language chess communication
- Game state tracking (checkmate, stalemate, draw detection)


## 🛠️ Development

### Quick Start (Using .bat file instead of running each terminal manually)
Create a `start_app.bat` file in the root directory:

```batch
@echo off
echo Starting backend...

CALL "%USERPROFILE%\anaconda3\Scripts\activate.bat" robots_app
start cmd /k "CALL %USERPROFILE%\anaconda3\Scripts\activate.bat robots_app && cd robots_backend && uvicorn main:app --reload --host 0.0.0.0 --port 8000 --log-level debug"

timeout /t 5
echo Starting frontend...

cd robots_frontend
start cmd /k "npm run dev"

timeout /t 5
start "" "http://localhost:5173/"
```

Then simply run: `start_app.bat`

### Manual Development

#### Backend Development
```bash
cd robots_backend
uvicorn main:app --reload --host 0.0.0.0 --port 8000 --log-level debug
```

#### Frontend Development
```bash
cd robots_frontend
npm run dev
```

### Building for Production
```bash
# Frontend
cd robots_frontend
npm run build

# Backend
cd robots_backend
pip install -r requirements.txt
```

## 📚 API Documentation

Once the backend is running, visit:
- **Swagger UI**: `http://localhost:8000/docs`
- **ReDoc**: `http://localhost:8000/redoc`


## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- [LangGraph](https://github.com/langchain-ai/langgraph) for the agent framework
- [LangChain](https://github.com/langchain-ai/langchain) for LLM integration
- [Google AI](https://ai.google.dev/) for the Gemini model
- [Composio](https://composio.dev/) for tool integrations
- [OpenStreetMap](https://www.openstreetmap.org/) for map data and routing services
- [HeiGIT](https://heigit.org/) for OpenRouteService API providing routing and geocoding
- [RealtyUS](https://rapidapi.com/ntd119/api/realty-us) for real estate listings data
- [AI Horde](https://aihorde.net/) for free AI image generation services
- [React](https://reactjs.org/) for the frontend framework
- [FastAPI](https://fastapi.tiangolo.com/) for the backend framework


## 🔄 Version History

- **v1.0.0** - Initial release with 7 specialized agents

*Transform your workflow with intelligent AI agents!* 
