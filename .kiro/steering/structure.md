# Project Structure

## Repository Organization

```
├── backend/                    # Python FastAPI backend
│   ├── api/                   # API route definitions
│   │   └── routes/           # Route modules (analysis, repositories, query)
│   ├── core/                 # Core configuration and settings
│   ├── models/               # Pydantic data models and entities
│   ├── services/             # Business logic services
│   │   └── parsers/         # Language-specific code parsers
│   ├── tests/                # Unit tests (pytest)
│   ├── chroma_db/           # ChromaDB vector storage
│   ├── examples/            # Demo scripts and integration examples
│   ├── main.py              # FastAPI application entry point
│   └── requirements.txt     # Python dependencies
│
└── frontend/                  # Angular frontend application
    ├── src/                  # Angular source code
    ├── public/               # Static assets
    ├── node_modules/         # NPM dependencies
    ├── package.json          # NPM configuration
    └── angular.json          # Angular CLI configuration
```

## Backend Architecture Patterns

### Service Layer Pattern
- **Services**: Core business logic in `backend/services/`
- **Models**: Data structures in `backend/models/entities.py`
- **API Routes**: HTTP endpoints in `backend/api/routes/`
- **Configuration**: Centralized settings in `backend/core/config.py`

### Key Service Components
- `bedrock_client.py`: AWS Bedrock integration with authentication
- `entity_extractor.py`: AI-powered code analysis
- `knowledge_graph_builder.py`: Graph database operations
- `semantic_search_engine.py`: Vector search capabilities
- `repository_manager.py`: Git repository handling
- `parsers/`: Language-specific code parsing (Java, JavaScript, XML, CORBA)

### Testing Structure
- Tests mirror service structure: `tests/test_[service_name].py`
- Comprehensive unit tests with real code samples (no mocked data)
- pytest configuration in `pytest.ini`

## Frontend Architecture

### Angular Structure
- Component-based architecture with SCSS styling
- TypeScript with strict type checking
- Angular 19.2.0 with standalone components pattern
- Development server on port 4200

## Configuration Management

### Environment Variables
- Backend settings via Pydantic Settings in `core/config.py`
- Support for `.env` files
- AWS credentials through multiple methods (profile, keys, session tokens)
- Database connections (Neo4j, Redis, ChromaDB)

### Global Instances
- Singleton pattern for database clients
- Global Bedrock client with `get_bedrock_client()` factory
- Centralized error handling with custom exceptions

## File Naming Conventions
- Snake_case for Python files and variables
- PascalCase for Python classes
- Kebab-case for Angular components
- Test files prefixed with `test_`
- Service files suffixed with appropriate domain names