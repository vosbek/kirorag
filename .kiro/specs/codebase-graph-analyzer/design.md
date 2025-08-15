# Design Document

## Overview

The Codebase Graph Analyzer is a GraphRAG-based system that transforms large, complex legacy codebases into queryable knowledge graphs. The system combines graph database technology with retrieval-augmented generation (RAG) to enable natural language interactions with enterprise codebases. Built specifically for Fortune 50 migration teams, it addresses the challenge of understanding and modernizing legacy Struts/Java/CORBA/Angular/Spring/Oracle applications across 100+ repositories.

The system follows a three-tier architecture: a code ingestion and analysis layer, a knowledge graph storage and retrieval layer, and a user interaction layer with both web interface and API access.

## Architecture

### High-Level Architecture

```mermaid
graph TB
    subgraph "User Interface Layer"
        UI[Angular Frontend]
        API[FastAPI Backend]
        Chat[Interactive Chat Interface]
    end
    
    subgraph "Processing Layer"
        Ingest[Code Ingestion Service]
        Analyzer[Code Analysis Engine]
        GraphBuilder[Knowledge Graph Builder]
        QueryEngine[GraphRAG Query Engine]
    end
    
    subgraph "Storage Layer"
        GraphDB[Neo4j Graph Database]
        VectorDB[Vector Database]
        FileStore[Code Repository Cache]
    end
    
    subgraph "External Services"
        Bedrock[AWS Bedrock - Sonnet 3.5v2/3.7]
        Strands[AWS Strands SDK]
        Repos[Git Repositories]
    end
    
    UI --> API
    Chat --> API
    API --> QueryEngine
    API --> Ingest
    
    Ingest --> Repos
    Ingest --> Analyzer
    Analyzer --> Bedrock
    Analyzer --> Strands
    Analyzer --> GraphBuilder
    
    GraphBuilder --> GraphDB
    GraphBuilder --> VectorDB
    QueryEngine --> GraphDB
    QueryEngine --> VectorDB
    QueryEngine --> Bedrock
    
    GraphDB --> FileStore
```

### Component Architecture

The system is organized into distinct microservices that can be deployed independently:

**Frontend Services:**
- Angular web application for visualization and interaction
- Real-time chat interface for natural language queries
- Diagram generation and export capabilities

**Backend Services:**
- FastAPI application server for REST endpoints
- WebSocket server for real-time chat functionality
- Background processing services for code analysis

**Core Processing Services:**
- Code ingestion service for repository management
- Analysis engine for code parsing and entity extraction
- Knowledge graph builder for relationship mapping
- Query engine for GraphRAG operations

## Components and Interfaces

### Code Ingestion Service

**Purpose**: Manages repository access, cloning, and incremental updates across 100+ repositories.

**Key Interfaces:**
```python
class CodeIngestionService:
    def ingest_repositories(self, repo_configs: List[RepoConfig]) -> IngestionResult
    def update_repository(self, repo_id: str) -> UpdateResult
    def get_repository_status(self, repo_id: str) -> RepoStatus
    def schedule_incremental_updates(self, schedule: UpdateSchedule) -> None
```

**Responsibilities:**
- Git repository cloning and management
- File system organization and caching
- Incremental update detection
- Repository metadata tracking

### Code Analysis Engine

**Purpose**: Extracts entities, relationships, and patterns from source code using AWS Bedrock and Strands SDK.

**Key Interfaces:**
```python
class CodeAnalysisEngine:
    def analyze_codebase(self, repo_path: str) -> AnalysisResult
    def extract_entities(self, file_content: str, file_type: str) -> List[CodeEntity]
    def identify_relationships(self, entities: List[CodeEntity]) -> List[Relationship]
    def extract_business_rules(self, code_content: str) -> List[BusinessRule]
    def detect_patterns(self, codebase: CodebaseSnapshot) -> List[ArchitecturalPattern]
```

**Technology Integration:**
- AWS Bedrock Sonnet 3.5v2/3.7 for entity extraction and relationship identification
- AWS Strands SDK for enhanced code understanding
- Custom parsers for Struts, CORBA IDL, Spring configurations
- Oracle schema analysis for database relationships

### Knowledge Graph Builder

**Purpose**: Constructs and maintains the graph database from analyzed code entities and relationships.

**Key Interfaces:**
```python
class KnowledgeGraphBuilder:
    def build_graph(self, analysis_results: List[AnalysisResult]) -> GraphBuildResult
    def update_graph_incrementally(self, changes: List[CodeChange]) -> UpdateResult
    def create_embeddings(self, entities: List[CodeEntity]) -> EmbeddingResult
    def optimize_graph_structure(self) -> OptimizationResult
```

**Graph Schema:**
- **Nodes**: Classes, Methods, Components, Tables, Services, Screens
- **Relationships**: CALLS, EXTENDS, IMPLEMENTS, USES, CONTAINS, DEPENDS_ON
- **Properties**: File paths, line numbers, complexity metrics, business rules

### GraphRAG Query Engine

**Purpose**: Processes natural language queries using graph traversal and LLM reasoning.

**Key Interfaces:**
```python
class GraphRAGQueryEngine:
    def process_query(self, query: str, context: QueryContext) -> QueryResult
    def trace_dependencies(self, entity_id: str, depth: int) -> DependencyTrace
    def find_strangler_candidates(self, criteria: StranglerCriteria) -> List[StranglerCandidate]
    def analyze_impact(self, change_request: ChangeRequest) -> ImpactAnalysis
```

**Query Processing Pipeline:**
1. Natural language query parsing and intent recognition
2. Graph traversal to identify relevant entities
3. Vector similarity search for contextual information
4. LLM reasoning for complex analysis and recommendations
5. Result formatting and visualization preparation

## Data Models

### Core Entity Models

```python
@dataclass
class CodeEntity:
    id: str
    type: EntityType  # CLASS, METHOD, COMPONENT, TABLE, etc.
    name: str
    file_path: str
    line_number: int
    repository: str
    properties: Dict[str, Any]
    embedding: Optional[List[float]]

@dataclass
class Relationship:
    source_id: str
    target_id: str
    type: RelationshipType  # CALLS, EXTENDS, USES, etc.
    properties: Dict[str, Any]
    confidence: float

@dataclass
class BusinessRule:
    id: str
    description: str
    entities: List[str]  # Related entity IDs
    rule_type: BusinessRuleType  # VALIDATION, WORKFLOW, DECISION
    code_location: CodeLocation
    natural_language: str
```

### Migration-Specific Models

```python
@dataclass
class StranglerCandidate:
    entity_id: str
    migration_complexity: ComplexityScore
    business_risk: RiskLevel
    dependencies: List[Dependency]
    recommended_approach: StranglerStrategy
    implementation_sequence: List[MigrationStep]

@dataclass
class ImpactAnalysis:
    target_entity: str
    affected_entities: List[ImpactedEntity]
    risk_assessment: RiskAssessment
    recommended_changes: List[ChangeRecommendation]
    testing_requirements: List[TestRequirement]
```

### Graph Database Schema

**Neo4j Node Labels:**
- `:Class`, `:Method`, `:Component`, `:Table`, `:Service`, `:Screen`
- `:Repository`, `:Package`, `:Module`

**Relationship Types:**
- `(:Class)-[:EXTENDS]->(:Class)`
- `(:Method)-[:CALLS]->(:Method)`
- `(:Component)-[:USES]->(:Service)`
- `(:Screen)-[:DISPLAYS]->(:Data)`
- `(:Service)-[:ACCESSES]->(:Table)`

## Error Handling

### Graceful Degradation Strategy

**Repository Access Failures:**
- Continue processing available repositories
- Log failed repositories for retry
- Provide partial analysis results with clear indicators

**AWS Service Failures:**
- Implement exponential backoff for Bedrock API calls
- Cache analysis results to reduce re-processing
- Fallback to local parsing for basic entity extraction

**Graph Database Issues:**
- Transaction rollback for failed graph updates
- Automatic graph consistency checks
- Backup and recovery procedures

### Error Recovery Mechanisms

```python
class ErrorRecoveryManager:
    def handle_bedrock_failure(self, request: BedrockRequest) -> RecoveryAction
    def recover_from_graph_corruption(self, corruption_report: CorruptionReport) -> RecoveryPlan
    def retry_failed_analysis(self, failed_items: List[AnalysisItem]) -> RetryResult
```

## Testing Strategy

### Unit Testing
- **Code Analysis Engine**: Mock AWS services, test entity extraction accuracy
- **Knowledge Graph Builder**: Test graph construction and relationship mapping
- **Query Engine**: Test query parsing and result generation

### Integration Testing
- **End-to-End Repository Processing**: Test complete ingestion pipeline
- **AWS Service Integration**: Test Bedrock and Strands SDK integration
- **Graph Database Operations**: Test Neo4j operations and performance

### Performance Testing
- **Large Repository Handling**: Test with 100+ repository simulation
- **Query Response Times**: Ensure sub-second response for common queries
- **Memory Usage**: Monitor memory consumption during large codebase processing

### Migration-Specific Testing
- **Strangler Pattern Detection**: Validate candidate identification accuracy
- **Impact Analysis**: Test dependency tracing completeness
- **Business Rule Extraction**: Verify rule identification and natural language conversion

### Test Data Strategy
```python
class TestDataManager:
    def create_synthetic_legacy_codebase(self) -> TestCodebase
    def generate_struts_test_patterns(self) -> List[StrutsPattern]
    def create_corba_idl_samples(self) -> List[CorbaInterface]
    def build_spring_configuration_tests(self) -> List[SpringConfig]
```

The testing strategy emphasizes validation of migration-specific features and ensures the system can handle the complexity and scale of enterprise legacy applications.