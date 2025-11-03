# Claude Code Instructions

## Project Context

This is the **Tao of Founders Knowledge Explorer** prototype - an AI-powered RAG system for exploring a massive knowledge base and generating daily Substack content.

All product research, specifications, and technical decisions are documented in **[product.md](./product.md)**.

---

## Important Files

- **[product.md](./product.md)** - ALWAYS READ THIS FIRST. Contains:
  - Complete customer research and problem framing
  - Product specification with testable assumptions
  - Technical architecture decisions and stack rationale
  - Week-by-week implementation roadmap
  - Success metrics and kill criteria

- **[README.md](./README.md)** - Setup and quick start guide

---

## When Working on This Project

### 1. Read product.md First

Before implementing any feature, read [product.md](./product.md) to understand:
- **What problem we're solving**: Managing thousands of markdown files for daily content
- **Who the user is**: Creator of Tao of Founders Substack
- **What assumptions we're testing**: Semantic search quality, draft voice, daily usage
- **Technical stack decisions**: Why we chose LangChain + Qdrant + Claude + Streamlit
- **Success criteria**: 80%+ relevance, <50% editing time, used 12+ of 14 days

### 2. Reference Assumptions from product.md

When implementing features, always check:
- **Section 2**: Testable Assumptions (Desirability/Viability/Feasibility)
- **Section 3**: Technical Analysis (complexity, risks, tradeoffs)
- **Section 4**: Implementation Roadmap (what to build when)

### 3. Track Metrics Defined in product.md

Ensure code enables tracking:
- **Section 2**: PMF Success Metrics (North Star, secondary markers)
- **Section 4**: Critical Success Factors (technical, usage, ROI)

### 4. Follow Technical Guidance from product.md

All technical decisions are documented in Section 3:
- **Chunking strategy**: Semantic, 512 tokens, 50 token overlap
- **Vector DB**: Qdrant (local Docker → cloud)
- **Embeddings**: OpenAI text-embedding-3-large
- **LLM**: Claude 3.5 Sonnet with prompt caching
- **Retrieval**: Hybrid search (vector + BM25 keyword)

---

## Current Phase

**Phase**: Week 1 - Validate Semantic Search Quality

**Building**:
- Basic ingestion pipeline (parse 100 markdown files)
- Vector embedding generation (OpenAI text-embedding-3-large)
- Qdrant setup (local Docker)
- Simple query interface (CLI or minimal Streamlit)
- Semantic chunking implementation (512 tokens, 50 overlap)

**Testing**:
- Assumption 1: Semantic search quality (FEASIBILITY - Highest Risk)
- Goal: 80%+ relevance on top-10 results from 10 real queries
- Kill criteria: <50% relevance after iteration

**Success criteria** (from [product.md](./product.md) Section 2):
- 80%+ of top-10 results are relevant (you'd actually use them in a post)
- Query response time <2 seconds
- No obvious missing connections

---

## Development Guidelines

### File Organization

Follow the structure in README.md:
```
src/
├── app.py              # Streamlit entry point
├── ingestion/          # File parsing & chunking
├── retrieval/          # Vector search
├── synthesis/          # LLM draft generation
└── utils/              # Shared utilities
```

### Key Design Principles

From [product.md](./product.md) Section 3:

1. **Semantic search quality is paramount**: If retrieval returns irrelevant results, entire tool fails
   - Use hybrid search (vector + BM25)
   - Implement reranking with cross-encoder
   - Iterate on chunk size and overlap

2. **Cost management matters**: Daily usage could be expensive
   - Use Claude prompt caching (90% cost reduction)
   - Retrieve only top 10-20 chunks, not hundreds
   - Cache embeddings, don't re-compute

3. **Voice preservation is critical**: Generic AI output defeats the purpose
   - Include writing style examples in prompts
   - Use Claude (better at maintaining voice)
   - Iterate on prompt templates

### Testing Strategy

Each implementation phase has clear success/kill criteria (see [product.md](./product.md) Section 4):

**Week 1**: Semantic search quality
- Test with 100 files, 10 queries
- Success: 80%+ relevance
- Kill: <50% relevance

**Week 2**: Draft quality & voice
- Generate 5 drafts
- Success: <50% editing time, authentic voice
- Kill: Complete rewrites needed

**Week 3-4**: MVP with Streamlit
- All three modes work (daily suggestion, query, draft)
- Handles full knowledge base (thousands of files)

**Week 5-8**: Daily usage validation
- Success: Used 12+ of 14 days, saves 30+ min/day
- Kill: Used <7 of 14 days

---

## Common Tasks

### Adding a New Feature

1. Check if feature is in [product.md](./product.md) Section 4 (Implementation Roadmap)
2. Verify it aligns with current phase
3. Ensure it helps test one of the three key assumptions
4. Implement with metrics/logging for validation

### Debugging Retrieval Quality

1. Check chunk size and overlap (should be 512 tokens, 50 overlap per [product.md](./product.md))
2. Verify embedding model (should be OpenAI text-embedding-3-large)
3. Test hybrid search (vector + BM25) as recommended in Section 3
4. Consider reranking if relevance <80%

### Optimizing Costs

1. Enable Claude prompt caching (reduces costs 90%)
2. Limit retrieved chunks to top 10-20
3. Cache embeddings, don't regenerate
4. Monitor costs: should be $20-50/mo per [product.md](./product.md) Section 4

---

## Architecture Decisions (from product.md Section 3)

### Why LangChain over LlamaIndex?
- Flexibility for multi-agent orchestration (exploration, synthesis, drafting)
- Better for complex workflows vs. simple RAG

### Why Qdrant over Chroma or Pinecone?
- Fast enough for thousands of docs (4x RPS vs competitors)
- Can start local (Docker), migrate to cloud seamlessly
- Open-source, no lock-in

### Why Claude over GPT-4?
- 200K context window (vs 128K for GPT-4)
- Better at maintaining voice and synthesis
- Prompt caching available (90% cost reduction)

### Why Streamlit over Next.js?
- Fastest Python web UI (no frontend expertise needed)
- Good enough for personal tool
- Can iterate quickly on UX

---

## Critical Risks (from product.md Section 3)

### High Risk
1. **Semantic search quality insufficient** - Tool is useless if retrieval bad
   - Mitigation: Test Week 1 with 100 docs, iterate on chunking/embeddings
2. **LLM costs spiral** - Could cost $100-300/mo if not managed
   - Mitigation: Use prompt caching, limit retrieved chunks, cache embeddings

### Medium Risk
1. **Chunk size optimization is iterative** - Wrong size = poor quality
   - Mitigation: Start 512 tokens + 50 overlap, A/B test
2. **Voice authenticity requires iteration** - Generic output defeats purpose
   - Mitigation: Include writing examples, use Claude, iterate prompts

---

## Success Metrics to Track

From [product.md](./product.md) Section 2:

**North Star**: Daily time saved (from 60+ min to <15 min)

**Secondary**:
- Consistency: Publish daily for 30+ days
- Quality: Maintain/improve Substack engagement
- Discovery: Forgotten insights surfaced monthly
- Efficiency: Tool usage ROI > 5x

---

## When to Pivot or Kill

From [product.md](./product.md) Section 2:

**Kill Week 1** if semantic search <50% relevance after iteration
→ Alternative: Use NotebookLM or Obsidian Smart Connections

**Kill Week 2** if drafts require complete rewrites (no time savings)
→ Alternative: Use tool for research only, not draft generation

**Kill Week 7-8** if used <7 of 14 days (not valuable enough)
→ Alternative: Re-evaluate assumptions or consider alternatives

---

## Resources

- **Original Planning**: [GitHub Issue #10](https://github.com/GuillaumeRacine/ensemble_prototypes/issues/10)
- **Complete Product Spec**: [product.md](./product.md)
- **Quick Start**: [README.md](./README.md)
- **Tao of Founders**: [taofounders.substack.com](https://taofounders.substack.com/)

---

*Always reference [product.md](./product.md) as the single source of truth for product direction, technical decisions, and success criteria.*
