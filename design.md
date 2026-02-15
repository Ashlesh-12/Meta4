# Design Document: Invisible Curriculum Platform

## Overview

The Invisible Curriculum Platform is a learning system that bridges the gap between formal education and expert intuition. The system analyzes expert content (lectures, papers, interviews) to extract implicit teaching strategies—the analogies, mental models, and thought processes that experts use but textbooks omit. It then delivers personalized explanations that help students develop expert-like intuition.

The platform consists of three main pipelines:
1. **Ingestion Pipeline**: Scrapes and processes expert content from multiple sources
2. **Analysis Pipeline**: Extracts mental models, analogies, and conceptual frameworks using LLMs
3. **Delivery Pipeline**: Generates personalized explanations using RAG and fine-tuned pedagogy prompts

Key innovation: Rather than explaining what concepts are, the platform teaches how experts think about concepts.

## Architecture

### High-Level Architecture

```mermaid
graph TB
    subgraph "Ingestion Layer"
        A[Content Scrapers] --> B[Content Parser]
        B --> C[Domain Tagger]
        C --> D[Vector Store]
    end
    
    subgraph "Analysis Layer"
        D --> E[Mental Model Extractor]
        E --> F[Conceptual Gap Detector]
        F --> G[Mental Model Database]
    end
    
    subgraph "Delivery Layer"
        H[Student Query] --> I[RAG System]
        G --> I
        D --> I
        I --> J[Pedagogy Engine]
        K[Learning Style Profile] --> J
        J --> L[Explanation Generator]
        L --> M[Student Interface]
    end
    
    subgraph "Feedback Layer"
        M --> N[Comprehension Tracker]
        M --> O[Aha Moment Tracker]
        N --> K
        O --> K
        N --> P[Analytics Engine]
        O --> P
    end
```

### Component Responsibilities

**Ingestion Layer**:
- Content Scrapers: Fetch content from MIT OCW, Stanford, ArXiv, YouTube, blogs
- Content Parser: Extract text, structure, and metadata from various formats
- Domain Tagger: Classify content by domain and topic using LLM
- Vector Store: Store embeddings for semantic search

**Analysis Layer**:
- Mental Model Extractor: Use GPT-4 to identify analogies, visualizations, thought processes
- Conceptual Gap Detector: Compare textbook vs expert explanations
- Mental Model Database: Structured storage of extracted insights with metadata

**Delivery Layer**:
- RAG System: Retrieve relevant expert content for student queries
- Pedagogy Engine: Orchestrate explanation generation with pedagogical principles
- Learning Style Profile: Track and adapt to individual student preferences
- Explanation Generator: Create personalized explanations with mental models

**Feedback Layer**:
- Comprehension Tracker: Assess understanding through questions and interactions
- Aha Moment Tracker: Record breakthrough moments and associated mental models
- Analytics Engine: Measure retention, transfer learning, and effectiveness

## Components and Interfaces

### 1. Content Scraper

**Purpose**: Fetch expert content from various sources

**Interface**:
```python
class ContentScraper:
    def scrape_mit_ocw(url: str) -> RawContent
    def scrape_stanford_lectures(url: str) -> RawContent
    def scrape_arxiv(url: str) -> RawContent
    def scrape_youtube_transcript(url: str) -> RawContent
    def scrape_blog_post(url: str) -> RawContent
```

**Implementation Notes**:
- Use BeautifulSoup for HTML parsing
- Use youtube-transcript-api for YouTube
- Use ArXiv API for papers
- Implement rate limiting and retry logic
- Handle authentication where needed

### 2. Content Parser

**Purpose**: Extract structured information from raw content

**Interface**:
```python
class ContentParser:
    def parse(raw_content: RawContent) -> ParsedContent
    def extract_metadata(raw_content: RawContent) -> Metadata
    def chunk_content(parsed_content: ParsedContent) -> List[ContentChunk]
```

**Data Structures**:
```python
@dataclass
class RawContent:
    url: str
    content_type: str  # 'lecture', 'paper', 'video', 'blog'
    raw_text: str
    html: Optional[str]
    metadata: Dict[str, Any]

@dataclass
class ParsedContent:
    content_id: str
    title: str
    author: str
    domain: str
    text: str
    structure: Dict[str, Any]  # sections, headings, etc.
    metadata: Metadata

@dataclass
class ContentChunk:
    chunk_id: str
    content_id: str
    text: str
    context: str  # surrounding context
    position: int
```

**Implementation Notes**:
- Chunk size: 500-1000 tokens with 100 token overlap
- Preserve semantic boundaries (paragraphs, sections)
- Extract citations and references

### 3. Domain Tagger

**Purpose**: Classify content by domain and topic

**Interface**:
```python
class DomainTagger:
    def tag_domain(content: ParsedContent) -> List[str]
    def tag_topics(content: ParsedContent) -> List[str]
    def tag_difficulty(content: ParsedContent) -> str
```

**Implementation Notes**:
- Use GPT-4 with few-shot prompts for classification
- Support multiple domains per content
- Difficulty levels: 'introductory', 'intermediate', 'advanced', 'expert'

### 4. Vector Store

**Purpose**: Store and retrieve content embeddings for semantic search

**Interface**:
```python
class VectorStore:
    def store_embedding(chunk: ContentChunk, embedding: np.ndarray) -> None
    def search(query_embedding: np.ndarray, top_k: int, filters: Dict) -> List[ContentChunk]
    def get_by_id(chunk_id: str) -> ContentChunk
```

**Implementation Notes**:
- Use Pinecone or Weaviate for vector storage
- Embedding model: text-embedding-3-large (OpenAI)
- Store metadata for filtering (domain, expert, difficulty)
- Index size: Start with 100K chunks, scale to millions

### 5. Mental Model Extractor

**Purpose**: Extract implicit teaching strategies from expert content

**Interface**:
```python
class MentalModelExtractor:
    def extract_analogies(content: ParsedContent) -> List[Analogy]
    def extract_visualizations(content: ParsedContent) -> List[Visualization]
    def extract_misconceptions(content: ParsedContent) -> List[Misconception]
    def extract_thought_processes(content: ParsedContent) -> List[ThoughtProcess]
```

**Data Structures**:
```python
@dataclass
class Analogy:
    analogy_id: str
    concept: str
    source_domain: str  # what it's compared to
    target_domain: str  # what it explains
    description: str
    expert: str
    source_content_id: str

@dataclass
class Visualization:
    visualization_id: str
    concept: str
    description: str
    visual_type: str  # 'diagram', 'graph', 'mental_image'
    expert: str
    source_content_id: str

@dataclass
class Misconception:
    misconception_id: str
    concept: str
    wrong_belief: str
    correct_understanding: str
    why_common: str
    expert: str
    source_content_id: str

@dataclass
class ThoughtProcess:
    process_id: str
    concept: str
    steps: List[str]
    reasoning_type: str  # 'deductive', 'inductive', 'analogical'
    expert: str
    source_content_id: str
```

**Implementation Notes**:
- Use GPT-4 with specialized extraction prompts
- Prompt engineering: Provide examples of each mental model type
- Validate extractions: Ensure they're pedagogically useful
- Batch processing for efficiency

**Extraction Prompts** (examples):
```
Analogy Extraction:
"Analyze this expert content and identify any analogies used to explain concepts.
For each analogy, extract:
- The concept being explained
- What it's being compared to
- How the comparison helps understanding
Format as JSON."

Misconception Extraction:
"Identify common misconceptions this expert warns about.
For each misconception, extract:
- The wrong belief students often have
- The correct understanding
- Why this misconception is common
Format as JSON."
```

### 6. Conceptual Gap Detector

**Purpose**: Identify differences between textbook and expert explanations

**Interface**:
```python
class ConceptualGapDetector:
    def detect_gaps(concept: str, textbook_explanation: str, expert_content: List[ParsedContent]) -> List[ConceptualGap]
    def quantify_gap(gap: ConceptualGap) -> float
    def prioritize_gaps(gaps: List[ConceptualGap]) -> List[ConceptualGap]
```

**Data Structures**:
```python
@dataclass
class ConceptualGap:
    gap_id: str
    concept: str
    textbook_approach: str
    expert_approach: str
    missing_elements: List[str]  # analogies, intuitions, etc.
    pedagogical_value: float
    frequency: int  # how many experts mention this
```

**Implementation Notes**:
- Compare formal definitions with expert explanations
- Use LLM to identify what's implicit in expert content but absent in textbooks
- Prioritize by frequency (how many experts mention it) and pedagogical value

### 7. Mental Model Database

**Purpose**: Structured storage of extracted mental models

**Schema**:
```sql
-- Mental Models table
CREATE TABLE mental_models (
    model_id VARCHAR PRIMARY KEY,
    model_type VARCHAR,  -- 'analogy', 'visualization', 'misconception', 'thought_process'
    concept VARCHAR,
    domain VARCHAR,
    description TEXT,
    expert_name VARCHAR,
    expert_credentials TEXT,
    source_content_id VARCHAR,
    pedagogical_value FLOAT,
    usage_count INT,
    effectiveness_score FLOAT,
    created_at TIMESTAMP
);

-- Conceptual Gaps table
CREATE TABLE conceptual_gaps (
    gap_id VARCHAR PRIMARY KEY,
    concept VARCHAR,
    domain VARCHAR,
    textbook_approach TEXT,
    expert_approach TEXT,
    missing_elements JSONB,
    pedagogical_value FLOAT,
    frequency INT,
    created_at TIMESTAMP
);

-- Mental Model Relationships
CREATE TABLE model_relationships (
    relationship_id VARCHAR PRIMARY KEY,
    model_id_1 VARCHAR,
    model_id_2 VARCHAR,
    relationship_type VARCHAR,  -- 'builds_on', 'contradicts', 'complements'
    strength FLOAT
);
```

**Interface**:
```python
class MentalModelDatabase:
    def store_mental_model(model: Union[Analogy, Visualization, Misconception, ThoughtProcess]) -> None
    def get_models_for_concept(concept: str, domain: str) -> List[MentalModel]
    def get_models_by_expert(expert: str) -> List[MentalModel]
    def update_effectiveness(model_id: str, score: float) -> None
```

### 8. RAG System

**Purpose**: Retrieve relevant expert content for student queries

**Interface**:
```python
class RAGSystem:
    def retrieve(query: str, domain: str, top_k: int, filters: Dict) -> List[RetrievedContent]
    def rerank(query: str, candidates: List[RetrievedContent]) -> List[RetrievedContent]
    def get_mental_models(concept: str, domain: str) -> List[MentalModel]
```

**Data Structures**:
```python
@dataclass
class RetrievedContent:
    chunk: ContentChunk
    relevance_score: float
    expert: str
    mental_models: List[MentalModel]
```

**Implementation Notes**:
- Two-stage retrieval: Vector search + reranking
- Reranking model: Cross-encoder for query-document relevance
- Combine content chunks with associated mental models
- Filter by student's knowledge level
- Response time target: < 2 seconds

**Retrieval Strategy**:
1. Embed student query using same model as content
2. Vector search in content chunks (top 50)
3. Rerank using cross-encoder (top 10)
4. Fetch associated mental models from database
5. Return combined results

### 9. Learning Style Profile

**Purpose**: Track and adapt to individual student preferences

**Interface**:
```python
class LearningStyleProfile:
    def initialize_profile(student_id: str) -> Profile
    def update_from_interaction(student_id: str, interaction: Interaction) -> None
    def get_preferences(student_id: str) -> Preferences
    def infer_style(student_id: str) -> LearningStyle
```

**Data Structures**:
```python
@dataclass
class Profile:
    student_id: str
    learning_style: LearningStyle
    preferences: Preferences
    interaction_history: List[Interaction]
    comprehension_scores: Dict[str, float]

@dataclass
class LearningStyle:
    visual_preference: float  # 0-1
    analogical_preference: float
    mathematical_preference: float
    narrative_preference: float
    
@dataclass
class Preferences:
    preferred_mental_model_types: List[str]
    preferred_experts: List[str]
    difficulty_level: str
    pace: str  # 'fast', 'moderate', 'slow'

@dataclass
class Interaction:
    timestamp: datetime
    query: str
    explanation_shown: str
    mental_models_used: List[str]
    engagement_time: int  # seconds
    aha_moment: bool
    comprehension_score: Optional[float]
```

**Implementation Notes**:
- Initial assessment: 5-10 questions about learning preferences
- Continuous learning: Update profile based on engagement patterns
- Track which mental model types lead to aha moments
- A/B test different explanation styles

### 10. Pedagogy Engine

**Purpose**: Orchestrate explanation generation with pedagogical principles

**Interface**:
```python
class PedagogyEngine:
    def generate_explanation(query: str, student_id: str, retrieved_content: List[RetrievedContent]) -> Explanation
    def structure_content(mental_models: List[MentalModel], style: LearningStyle) -> StructuredContent
    def select_mental_models(available: List[MentalModel], preferences: Preferences) -> List[MentalModel]
```

**Data Structures**:
```python
@dataclass
class Explanation:
    explanation_id: str
    query: str
    sections: List[ExplanationSection]
    mental_models_used: List[MentalModel]
    expert_citations: List[Citation]
    difficulty_level: str

@dataclass
class ExplanationSection:
    section_type: str  # 'intuition', 'analogy', 'visualization', 'formalism', 'misconception'
    content: str
    mental_model_id: Optional[str]
    expert: Optional[str]

@dataclass
class Citation:
    expert: str
    credentials: str
    source_url: str
    quote: Optional[str]
```

**Pedagogical Principles**:
1. **Intuition First**: Start with intuitive understanding before formalism
2. **Multiple Perspectives**: Show how different experts think about the same concept
3. **Misconception Awareness**: Address common mistakes early
4. **Progressive Formalization**: Move from analogy to precise definition
5. **Expert Attribution**: Always cite which expert provided each insight

**Explanation Structure**:
```
1. Hook: Why this concept matters (from expert perspective)
2. Intuition: Core idea in simple terms with analogy
3. Visualization: Mental image or diagram experts use
4. Common Misconceptions: What to avoid
5. Thought Process: How experts reason about it
6. Formalism: Precise definition and equations
7. Connections: Related concepts and transfer opportunities
```

### 11. Explanation Generator

**Purpose**: Create personalized explanations using LLM

**Interface**:
```python
class ExplanationGenerator:
    def generate(structured_content: StructuredContent, style: LearningStyle) -> str
    def format_with_citations(explanation: str, citations: List[Citation]) -> str
    def create_comparison(standard_explanation: str, invisible_curriculum_explanation: str) -> str
```

**Implementation Notes**:
- Use GPT-4 with fine-tuned pedagogy prompts
- Temperature: 0.7 for creativity in analogies
- Max tokens: 2000 for comprehensive explanations
- Include inline citations with expert names

**Prompt Template**:
```
You are an expert educator creating an explanation that reveals the "invisible curriculum" - 
the mental models and intuitions that experts use but textbooks omit.

Concept: {concept}
Student's Learning Style: {style}
Expert Mental Models: {mental_models}
Retrieved Expert Content: {content}

Create an explanation that:
1. Starts with intuition, not formalism
2. Uses the provided expert analogies and visualizations
3. Addresses common misconceptions
4. Shows how experts think about this concept
5. Cites which expert provided each insight
6. Progresses from intuition to formal understanding

Format with clear sections and expert attributions.
```

### 12. Comprehension Tracker

**Purpose**: Assess student understanding

**Interface**:
```python
class ComprehensionTracker:
    def generate_questions(concept: str, explanation: Explanation) -> List[Question]
    def evaluate_answer(question: Question, answer: str) -> ComprehensionScore
    def track_progress(student_id: str, concept: str, score: ComprehensionScore) -> None
    def suggest_next_steps(student_id: str, current_concept: str) -> List[str]
```

**Data Structures**:
```python
@dataclass
class Question:
    question_id: str
    concept: str
    question_text: str
    question_type: str  # 'conceptual', 'application', 'transfer'
    difficulty: str

@dataclass
class ComprehensionScore:
    score: float  # 0-1
    understanding_depth: str  # 'surface', 'developing', 'deep'
    gaps: List[str]
    strengths: List[str]
```

**Question Types**:
- **Conceptual**: Test understanding of mental models
- **Application**: Apply concept to new situations
- **Transfer**: Connect to related concepts

### 13. Aha Moment Tracker

**Purpose**: Record breakthrough moments and learn from them

**Interface**:
```python
class AhaMomentTracker:
    def record_aha_moment(student_id: str, explanation_id: str, mental_model_id: str, context: str) -> None
    def analyze_patterns(student_id: str) -> AhaPatterns
    def get_effective_models(concept: str) -> List[MentalModel]
```

**Data Structures**:
```python
@dataclass
class AhaMoment:
    moment_id: str
    student_id: str
    timestamp: datetime
    concept: str
    explanation_id: str
    mental_model_id: str
    context: str
    student_note: Optional[str]

@dataclass
class AhaPatterns:
    most_effective_model_types: List[str]
    most_effective_experts: List[str]
    common_triggers: List[str]
```

**Implementation Notes**:
- Aggregate aha moments across all students
- Update mental model effectiveness scores
- Use patterns to improve future explanations

### 14. Analytics Engine

**Purpose**: Measure learning outcomes and platform effectiveness

**Interface**:
```python
class AnalyticsEngine:
    def measure_retention(student_id: str, concept: str, time_period: int) -> float
    def measure_transfer_learning(student_id: str, source_concept: str, target_concept: str) -> float
    def compare_to_baseline(cohort: str, metric: str) -> ComparisonResult
    def generate_effectiveness_report(domain: str, time_period: int) -> Report
```

**Metrics**:
- **Retention Rate**: Comprehension score after N days
- **Transfer Learning**: Success applying concept to related problems
- **Aha Moment Frequency**: Breakthroughs per hour of learning
- **Engagement Time**: Time spent with explanations
- **Comparison to Baseline**: vs standard materials

## Data Models

### Core Entities

**Student**:
```python
@dataclass
class Student:
    student_id: str
    name: str
    email: str
    profile: Profile
    enrolled_domains: List[str]
    learning_history: List[LearningSession]
    created_at: datetime
```

**LearningSession**:
```python
@dataclass
class LearningSession:
    session_id: str
    student_id: str
    start_time: datetime
    end_time: datetime
    concepts_explored: List[str]
    explanations_viewed: List[str]
    aha_moments: List[AhaMoment]
    comprehension_scores: Dict[str, float]
```

**Expert**:
```python
@dataclass
class Expert:
    expert_id: str
    name: str
    credentials: str
    domains: List[str]
    content_count: int
    effectiveness_score: float
    bio: str
```

**Concept**:
```python
@dataclass
class Concept:
    concept_id: str
    name: str
    domain: str
    difficulty: str
    prerequisites: List[str]
    related_concepts: List[str]
    mental_models: List[str]  # IDs
    textbook_explanation: str
```

### Database Schema

```sql
-- Students
CREATE TABLE students (
    student_id VARCHAR PRIMARY KEY,
    name VARCHAR,
    email VARCHAR UNIQUE,
    created_at TIMESTAMP
);

-- Learning Profiles
CREATE TABLE learning_profiles (
    student_id VARCHAR PRIMARY KEY,
    visual_preference FLOAT,
    analogical_preference FLOAT,
    mathematical_preference FLOAT,
    narrative_preference FLOAT,
    difficulty_level VARCHAR,
    updated_at TIMESTAMP
);

-- Experts
CREATE TABLE experts (
    expert_id VARCHAR PRIMARY KEY,
    name VARCHAR,
    credentials TEXT,
    domains JSONB,
    content_count INT,
    effectiveness_score FLOAT,
    bio TEXT
);

-- Concepts
CREATE TABLE concepts (
    concept_id VARCHAR PRIMARY KEY,
    name VARCHAR,
    domain VARCHAR,
    difficulty VARCHAR,
    prerequisites JSONB,
    related_concepts JSONB,
    textbook_explanation TEXT
);

-- Learning Sessions
CREATE TABLE learning_sessions (
    session_id VARCHAR PRIMARY KEY,
    student_id VARCHAR,
    start_time TIMESTAMP,
    end_time TIMESTAMP,
    concepts_explored JSONB,
    FOREIGN KEY (student_id) REFERENCES students(student_id)
);

-- Explanations
CREATE TABLE explanations (
    explanation_id VARCHAR PRIMARY KEY,
    student_id VARCHAR,
    session_id VARCHAR,
    concept_id VARCHAR,
    content TEXT,
    mental_models_used JSONB,
    expert_citations JSONB,
    created_at TIMESTAMP,
    FOREIGN KEY (student_id) REFERENCES students(student_id),
    FOREIGN KEY (session_id) REFERENCES learning_sessions(session_id),
    FOREIGN KEY (concept_id) REFERENCES concepts(concept_id)
);

-- Aha Moments
CREATE TABLE aha_moments (
    moment_id VARCHAR PRIMARY KEY,
    student_id VARCHAR,
    explanation_id VARCHAR,
    mental_model_id VARCHAR,
    concept VARCHAR,
    timestamp TIMESTAMP,
    context TEXT,
    student_note TEXT,
    FOREIGN KEY (student_id) REFERENCES students(student_id),
    FOREIGN KEY (explanation_id) REFERENCES explanations(explanation_id)
);

-- Comprehension Assessments
CREATE TABLE comprehension_assessments (
    assessment_id VARCHAR PRIMARY KEY,
    student_id VARCHAR,
    concept_id VARCHAR,
    score FLOAT,
    understanding_depth VARCHAR,
    gaps JSONB,
    assessed_at TIMESTAMP,
    FOREIGN KEY (student_id) REFERENCES students(student_id),
    FOREIGN KEY (concept_id) REFERENCES concepts(concept_id)
);

-- Content Sources
CREATE TABLE content_sources (
    content_id VARCHAR PRIMARY KEY,
    url VARCHAR,
    content_type VARCHAR,
    title VARCHAR,
    author VARCHAR,
    domain VARCHAR,
    ingested_at TIMESTAMP,
    metadata JSONB
);
```

