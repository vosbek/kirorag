# Technology Stack

## Backend (Python)
- **Framework**: FastAPI 0.104.1 with Pydantic 2.5.0 for API development
- **AI/ML**: AWS Bedrock (Claude Sonnet 3.5v2, 3.7) for code analysis and entity extraction
- **Databases**: 
  - Neo4j 5.15.0 for graph storage and relationship queries
  - ChromaDB 0.4.18 for vector embeddings and semantic search
  - Redis 5.0.1 for caching and session management
- **Authentication**: python-jose with cryptography for JWT tokens
- **Repository Management**: GitPython 3.1.40 for Git operations
- **Testing**: pytest 7.4.3 with pytest-asyncio for async testing

## Frontend (Angular)
- **Framework**: Angular 19.2.0 with TypeScript 5.7.2
- **Styling**: SCSS with component-based architecture
- **Build System**: Angular CLI with Webpack
- **Testing**: Jasmine/Karma for unit testing

## Infrastructure
- **Containerization**: Ready for Docker deployment
- **Cloud**: AWS Bedrock integration with multiple auth methods
- **Development**: CORS enabled for localhost:4200 (Angular dev server)

## Common Commands

### Backend Development
```bash
# Install dependencies
pip install -r backend/requirements.txt

# Run development server
cd backend
python main.py
# or
uvicorn main:app --reload --host 0.0.0.0 --port 8000

# Run tests
cd backend
pytest
# or with verbose output
pytest -v

# Run specific test file
pytest tests/test_bedrock_client.py
```

### Frontend Development
```bash
# Install dependencies
cd frontend
npm install

# Run development server
npm start
# or
ng serve

# Build for production
npm run build
# or
ng build --configuration production

# Run tests
npm test
# or
ng test
```

### Environment Setup
- Create `.env` file in backend/ for configuration
- AWS credentials required for Bedrock integration
- Neo4j and Redis instances needed for full functionality