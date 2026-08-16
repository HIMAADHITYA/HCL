# AI-Powered Personalized Learning Path Recommender

An intelligent learning assistant that generates personalized learning paths using AI, RAG, and knowledge tracing.

## 🚀 Features

- **Conversational AI Interface**: Natural language interaction for goal setting
- **Advanced Learner Profiling**: Comprehensive profile building with skill assessment
- **RAG-Powered Recommendations**: Semantic course retrieval using embeddings
- **Knowledge Tracing**: Bayesian and Deep knowledge tracing for skill assessment
- **Dynamic Path Generation**: Personalized learning paths with milestones
- **Adaptive Learning**: Path adaptation based on progress and feedback
- **Progress Dashboard**: Visual analytics for learning journey

## 🛠️ Tech Stack

### Backend
- FastAPI (Python)
- PostgreSQL (Database)
- Redis (Cache)
- ChromaDB (Vector Store)
- OpenAI/Claude/Gemini (LLMs)
- Sentence Transformers (Embeddings)

### Frontend
- React.js
- Recharts (Visualization)
- Tailwind CSS (Styling)

### DevOps
- Docker & Docker Compose
- GitHub Actions (CI/CD)

## 📦 Installation

### Prerequisites
- Docker & Docker Compose
- Python 3.10+
- Node.js 18+
- API Keys (OpenAI/Claude/Gemini)

### Quick Start (Docker)
```bash
# Clone repository
git clone https://github.com/yourusername/learning-path-recommender.git
cd learning-path-recommender

# Set up environment variables
cp .env.example .env
# Edit .env with your API keys

# Start services
docker-compose up --build
