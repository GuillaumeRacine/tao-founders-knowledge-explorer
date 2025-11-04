# Tao of Founders Knowledge Explorer
Video Explanation: https://www.loom.com/share/d152b74c4f71

> AI-powered knowledge exploration and synthesis system for Tao of Founders Substack. Query thousands of markdown files and generate daily content.

**Status**: 🚧 Prototype Phase
**Documentation**: See [product.md](./product.md) for complete product specification

---

## Quick Start

### Prerequisites

- Python 3.11+
- Docker (for Qdrant vector database)
- Anthropic API key (for Claude)
- OpenAI API key (for embeddings)

### Installation

```bash
# Clone the repository
git clone https://github.com/GuillaumeRacine/tao-founders-knowledge-explorer.git
cd tao-founders-knowledge-explorer

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Copy environment variables template
cp .env.example .env
# Edit .env and add your API keys

# Start Qdrant vector database (local Docker)
docker run -p 6333:6333 qdrant/qdrant

# Run the Streamlit app
streamlit run src/app.py
```

---

## What This Is

**Problem**: Managing thousands of markdown files on entrepreneurial psychology for daily Substack content is impossible manually. Valuable insights are buried, connections are missed, and finding relevant notes takes hours.

**Solution**: This tool ingests your entire knowledge base, creates semantic search capabilities, and uses AI to surface insights and generate draft posts that maintain your unique voice.

**For Complete Context** including:
- Customer research and problem validation
- Market analysis and competitive landscape
- Product specification and testable assumptions
- Technical architecture and decisions
- Week-by-week implementation roadmap

**See [product.md](./product.md)** - This is the complete consolidated documentation from our research and planning phase.

---

## Project Structure

```
tao-founders-knowledge-explorer/
├── product.md              ← START HERE - Complete product documentation
├── README.md               ← This file - Quick start guide
├── CLAUDE.md               ← Instructions for Claude Code (optional)
├── .env.example            ← Environment variables template
├── requirements.txt        ← Python dependencies
├── src/
│   ├── app.py             ← Streamlit web interface (main entry point)
│   ├── ingestion/         ← Markdown file processing & chunking
│   │   ├── parser.py      ← File parsing logic
│   │   └── chunker.py     ← Semantic chunking strategy
│   ├── retrieval/         ← Vector search & semantic retrieval
│   │   ├── embeddings.py  ← OpenAI embedding generation
│   │   ├── vector_db.py   ← Qdrant client & operations
│   │   └── search.py      ← Hybrid search (vector + keyword)
│   ├── synthesis/         ← LLM-based draft generation
│   │   ├── prompts.py     ← Prompt templates for Claude
│   │   ├── generator.py   ← Draft generation logic
│   │   └── citations.py   ← Source citation formatting
│   └── utils/             ← Shared utilities
│       ├── config.py      ← Configuration management
│       └── logger.py      ← Logging setup
└── tests/                  ← Testing scripts
    ├── test_ingestion.py  ← Test file parsing & chunking
    ├── test_retrieval.py  ← Test search quality
    └── test_synthesis.py  ← Test draft generation
```

---

## Development

### Week 1: Validate Semantic Search Quality

**Goal**: Test if RAG can surface relevant insights from 100 representative files

```bash
# Ingest sample files
python src/ingestion/ingest.py --path /path/to/100-sample-files

# Test queries
python tests/test_retrieval.py --queries "founder decision-making" "risk psychology" "building habits"

# Evaluate results manually
# Success: 80%+ of top-10 results are relevant
```

### Week 2: Validate Draft Quality

**Goal**: Test if Claude can generate drafts that maintain your voice

```bash
# Generate 5 test drafts
python tests/test_synthesis.py --themes "decision-making" "founder-psychology" "mental-models" "resilience" "risk-taking"

# Manually evaluate:
# - Editing time vs. writing from scratch
# - Voice authenticity
# - Citation quality
```

### Week 3-4: Build MVP

**Goal**: Complete Streamlit UI for daily use

```bash
# Run Streamlit app
streamlit run src/app.py

# Features:
# - File upload/ingestion
# - Daily suggestion mode
# - Query mode
# - Draft generation mode
```

### Week 5-8: Quality Iteration

**Goal**: Daily usage testing and refinement

```bash
# Use daily for 2 weeks, track:
# - Days used (goal: 12+ of 14)
# - Time saved (goal: 30+ min/day)
# - Post quality (maintain or improve)
```

---

## Testing

### Assumption Tests (Critical for Go/No-Go)

1. **Semantic Search Quality** (Week 1)
   - Success: 80%+ relevance on top-10 results
   - Kill: <50% relevance after iteration

2. **Draft Quality & Voice** (Week 2)
   - Success: <50% editing time, authentic voice
   - Kill: Complete rewrites needed

3. **Daily Value** (Week 7-8)
   - Success: Used 12+ of 14 days, saves 30+ min/day
   - Kill: Used <7 of 14 days

See [product.md](./product.md) Section 2 for complete assumption testing methodology.

---

## Success Metrics

**North Star**: Daily time saved on content creation (from 60+ min to <15 min)

We're tracking:
- **Consistency**: Publish daily for 30+ consecutive days
- **Quality**: Maintain/improve Substack engagement (opens, likes, comments)
- **Discovery**: Number of "forgotten" insights surfaced monthly
- **Efficiency**: Tool usage ROI > 5x

See [product.md](./product.md) Section 2 for full success criteria and kill conditions.

---

## Technology Stack

- **Backend**: Python 3.11+ with LangChain
- **Vector DB**: Qdrant (local Docker for dev, cloud for production)
- **Embeddings**: OpenAI text-embedding-3-large
- **LLM**: Claude 3.5 Sonnet (200K context, prompt caching)
- **Frontend**: Streamlit
- **Chunking**: Semantic, 512 tokens, 50 token overlap

See [product.md](./product.md) Section 3 for complete technical analysis and rationale.

---

## Cost Estimates

**Monthly Operating Costs**:
- Claude API: $20-50/mo (depends on usage, prompt caching reduces costs 90%)
- Qdrant Cloud (optional): $25/mo or $0 for local Docker
- OpenAI Embeddings: $5-10/mo (mostly one-time ingestion)
- **Total**: $25-85/mo

**ROI**: If saves 30 min/day, value = ~$2000/mo (at $100/hr rate) for $25-85/mo cost = 20-80x ROI

---

## Links

- **Research & Planning**: [GitHub Issue #10](https://github.com/GuillaumeRacine/ensemble_prototypes/issues/10)
- **Product Documentation**: [product.md](./product.md)
- **Tao of Founders Substack**: [taofounders.substack.com](https://taofounders.substack.com/)

---

## License

Private repository for personal use.
