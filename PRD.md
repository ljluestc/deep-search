# Product Requirements Document: Hacker News Deep Research AI Agent

## 1. Executive Summary

### 1.1 Product Vision
Build a reliable, autonomous AI agent that performs deep research on any topic by searching and analyzing Hacker News content, generating follow-up queries, and synthesizing comprehensive research reports.

### 1.2 Product Goals
- Enable autonomous, multi-step research workflows with minimal human intervention
- Provide reliable, durable execution with automatic error recovery
- Generate comprehensive, well-structured research reports from Hacker News data
- Demonstrate production-ready AI agent architecture using DBOS workflow orchestration

### 1.3 Success Metrics
- Successful completion rate of research workflows (target: >95%)
- Quality of insights extracted (measured by relevance scores)
- Research depth (number of iterative queries executed)
- Time to complete research cycles
- System reliability and error recovery rate

---

## 2. Product Overview

### 2.1 Problem Statement
Traditional research processes on platforms like Hacker News are manual, time-consuming, and lack systematic exploration. Researchers need to manually search, read through discussions, identify relevant insights, and decide on follow-up questions. This is inefficient and often misses valuable information.

### 2.2 Solution
An AI-powered research agent that:
- Autonomously explores research topics
- Systematically searches Hacker News for relevant content
- Analyzes stories and comments for technical insights
- Makes intelligent decisions about research direction
- Synthesizes findings into comprehensive reports

### 2.3 Target Users
- Technical researchers and analysts
- Product managers researching technical trends
- Developers exploring new technologies
- Data scientists gathering domain insights
- Content creators researching technical topics

---

## 3. Core Features & Requirements

### 3.1 Main Research Workflow

#### 3.1.1 Autonomous Research Orchestration
**Priority:** P0 (Must Have)

**Requirements:**
- Accept initial research topic as input
- Orchestrate multi-step research process
- Execute iterative search and analysis cycles
- Make autonomous decisions about continuing/stopping research
- Generate final comprehensive report

**User Story:**
*As a researcher, I want to provide a topic and receive a comprehensive research report, so that I can quickly understand the landscape without manual searching.*

**Acceptance Criteria:**
- System accepts topic string as input
- Executes minimum 1 research iteration
- Produces structured final report
- Handles workflow completion gracefully

#### 3.1.2 Iterative Research Loop
**Priority:** P0 (Must Have)

**Requirements:**
- Generate initial search query from topic
- Execute search workflow for each query
- Evaluate results and generate follow-up queries
- Continue until natural stopping point (relevance threshold met or max iterations)
- Accumulate insights across iterations

**Acceptance Criteria:**
- Executes 1-N iterations based on results
- Each iteration builds on previous findings
- Loop terminates with clear stopping criteria
- All insights are preserved and accessible

---

### 3.2 Research Query Workflow

#### 3.2.1 Hacker News Search
**Priority:** P0 (Must Have)

**Requirements:**
- Search Hacker News by keyword query
- Retrieve top N stories (configurable, default: 10)
- Extract story metadata (title, URL, points, author, date)
- Fetch and parse story comments
- Limit comment retrieval (configurable, default: top 20)

**Acceptance Criteria:**
- Successfully queries Hacker News API/search
- Returns structured story data
- Retrieves relevant comments
- Handles API errors gracefully

#### 3.2.2 Content Analysis & Evaluation
**Priority:** P0 (Must Have)

**Requirements:**
- Analyze search results using LLM
- Extract specific technical insights
- Generate relevance scores (0-1 scale)
- Produce structured JSON output containing:
  - Key insights (list)
  - Relevance score (float)
  - Summary (text)
  - Key points (list)

**User Story:**
*As a researcher, I want the system to identify the most relevant technical insights from search results, so that I can focus on valuable information.*

**Acceptance Criteria:**
- LLM processes all retrieved content
- Outputs valid JSON structure
- Relevance scores are normalized (0-1)
- Insights are specific and actionable

#### 3.2.3 Follow-up Query Generation
**Priority:** P0 (Must Have)

**Requirements:**
- Analyze evaluation results to identify knowledge gaps
- Generate 2-4 keyword-based search queries
- Ensure query diversity (different research angles)
- Follow query generation rules:
  - Use specific keywords, not full questions
  - Focus on technical aspects
  - Avoid redundancy with previous queries
  - Target unexplored angles

**Acceptance Criteria:**
- Generates 2-4 unique queries per iteration
- Queries are keyword-based (not questions)
- No duplicate queries across iterations
- Queries explore different facets of topic

---

### 3.3 LLM Integration

#### 3.3.1 Structured Output Generation
**Priority:** P0 (Must Have)

**Requirements:**
- Integrate with LLM API (OpenAI, Anthropic, etc.)
- Enforce structured JSON output format
- Handle LLM API errors and rate limits
- Implement retry logic for failed calls
- Parse and validate LLM responses

**Acceptance Criteria:**
- Successfully calls LLM API
- Receives valid JSON responses
- Handles malformed outputs gracefully
- Retries on transient failures

#### 3.3.2 Prompt Engineering
**Priority:** P0 (Must Have)

**Requirements:**
- Design prompts for evaluation step
- Design prompts for query generation step
- Design prompts for final synthesis step
- Include clear instructions and output format requirements
- Provide context from previous iterations

**Acceptance Criteria:**
- Prompts produce consistent, high-quality outputs
- Output format is strictly followed
- Context is properly included
- Instructions are clear and unambiguous

---

### 3.4 DBOS Workflow Engine Integration

#### 3.4.1 Durable Workflow Execution
**Priority:** P0 (Must Have)

**Requirements:**
- Implement workflows using DBOS decorators
- Define main research workflow
- Define research query workflow
- Ensure workflow state persistence
- Enable workflow recovery after failures

**Technical Specifications:**
```python
@DBOS.workflow()
def research_workflow(topic: str) -> ResearchReport:
    # Workflow implementation
    pass

@DBOS.workflow()
def research_query_workflow(query: str) -> QueryResults:
    # Workflow implementation
    pass
```

**Acceptance Criteria:**
- Workflows are decorated properly
- State is persisted to database
- Recovery works after interruption
- Workflows complete successfully

#### 3.4.2 Workflow Steps Definition
**Priority:** P0 (Must Have)

**Requirements:**
- Define evaluation step as DBOS step
- Define query generation step as DBOS step
- Define search step as DBOS step
- Ensure step idempotency
- Handle step failures with retries

**Technical Specifications:**
```python
@DBOS.step()
def evaluate_results(results: List[Story]) -> Evaluation:
    # Evaluation logic
    pass

@DBOS.step()
def generate_queries(evaluation: Evaluation) -> List[str]:
    # Query generation logic
    pass
```

**Acceptance Criteria:**
- Steps are properly decorated
- Steps are idempotent (can be retried)
- Step outputs are serializable
- Error handling is implemented

#### 3.4.3 Error Recovery & Reliability
**Priority:** P0 (Must Have)

**Requirements:**
- Automatic retry on transient failures
- Workflow state checkpointing
- Resume from last successful step
- Timeout handling
- Dead letter queue for persistent failures

**Acceptance Criteria:**
- Failed steps are retried automatically
- Workflows resume correctly after crashes
- Timeouts don't cause data loss
- Failed workflows are logged and traceable

---

### 3.5 Data Management

#### 3.5.1 Result Storage
**Priority:** P0 (Must Have)

**Requirements:**
- Store search results persistently
- Store evaluation outputs
- Store generated queries
- Store final research reports
- Support workflow state queries

**Acceptance Criteria:**
- All data is persisted to database
- Data can be queried during workflow
- Historical data is accessible
- Storage is efficient and scalable

#### 3.5.2 Data Structures
**Priority:** P0 (Must Have)

**Requirements:**
Define core data models:
- **Story**: id, title, url, points, author, created_at, comments[]
- **Comment**: id, author, text, created_at
- **Evaluation**: insights[], relevance_score, summary, key_points[]
- **ResearchReport**: topic, iterations[], final_insights[], summary

**Acceptance Criteria:**
- All models are properly typed
- Models are serializable
- Models support validation
- Models are documented

---

### 3.6 Observability & Monitoring

#### 3.6.1 Workflow Tracing
**Priority:** P1 (Should Have)

**Requirements:**
- Log workflow execution start/end
- Log each step execution
- Track workflow duration
- Capture step-level metrics
- Provide workflow visualization dashboard

**Acceptance Criteria:**
- All workflows are traced
- Execution timeline is visible
- Performance bottlenecks are identifiable
- Dashboard shows real-time status

#### 3.6.2 Error Logging
**Priority:** P1 (Should Have)

**Requirements:**
- Log all errors with context
- Capture stack traces
- Record error frequency
- Alert on critical failures
- Provide error analytics

**Acceptance Criteria:**
- Errors are logged with full context
- Logs are searchable and filterable
- Alerts fire for critical issues
- Error trends are visible

---

## 4. Technical Architecture

### 4.1 System Components

#### 4.1.1 Core Components
1. **Workflow Orchestrator (DBOS)**
   - Manages workflow execution
   - Handles state persistence
   - Provides durability guarantees

2. **LLM Service**
   - Interfaces with LLM API
   - Manages prompt execution
   - Parses and validates responses

3. **Hacker News Connector**
   - Searches HN content
   - Retrieves stories and comments
   - Handles API rate limits

4. **Data Store**
   - PostgreSQL database for DBOS
   - Stores workflow state
   - Persists research results

#### 4.1.2 Technology Stack
- **Language:** Python 3.9+
- **Workflow Engine:** DBOS
- **Database:** PostgreSQL
- **LLM API:** OpenAI/Anthropic
- **Search:** Hacker News API/Algolia HN Search
- **Deployment:** Docker/Kubernetes

### 4.2 Data Flow

```
1. User provides research topic
   ↓
2. Main workflow starts
   ↓
3. Generate initial query
   ↓
4. Execute research query workflow
   ↓
5. Search Hacker News
   ↓
6. Evaluate results (LLM)
   ↓
7. Generate follow-up queries (LLM)
   ↓
8. Repeat steps 4-7 until complete
   ↓
9. Synthesize final report (LLM)
   ↓
10. Return research report to user
```

### 4.3 Error Handling Strategy

#### 4.3.1 Retry Logic
- **LLM API Failures:** Exponential backoff, max 3 retries
- **HN API Failures:** Exponential backoff, max 5 retries
- **Database Failures:** Immediate retry, max 3 attempts

#### 4.3.2 Failure Modes
- **Timeout:** 5 minutes per workflow, 30 seconds per step
- **Max Iterations:** 10 research iterations maximum
- **Malformed Output:** Retry with clarified prompt

---

## 5. User Interface & Experience

### 5.1 Input Interface
**Priority:** P0 (Must Have)

**Requirements:**
- CLI interface for topic submission
- Optional: Web API endpoint
- Support for configuration parameters:
  - Max iterations
  - Max stories per query
  - Max comments per story
  - LLM model selection

**Example:**
```bash
python research_agent.py "database performance optimization"
```

### 5.2 Output Format
**Priority:** P0 (Must Have)

**Requirements:**
- Structured JSON report
- Markdown-formatted summary
- Section breakdown:
  - Executive summary
  - Key insights
  - Technical details
  - Recommended follow-up topics
  - Source references (HN story links)

**Example Output Structure:**
```json
{
  "topic": "database performance optimization",
  "iterations": 5,
  "total_sources": 47,
  "final_report": {
    "summary": "...",
    "key_insights": ["...", "..."],
    "technical_details": ["...", "..."],
    "recommended_follow_ups": ["...", "..."],
    "sources": ["https://news.ycombinator.com/..."]
  }
}
```

### 5.3 Progress Tracking
**Priority:** P1 (Should Have)

**Requirements:**
- Real-time workflow status updates
- Iteration counter display
- Current query being processed
- ETA to completion

---

## 6. Performance Requirements

### 6.1 Latency
- **Single research query:** < 30 seconds
- **Complete research workflow:** < 10 minutes (depends on iterations)
- **LLM API calls:** < 10 seconds per call

### 6.2 Throughput
- Support 10 concurrent research workflows
- Handle 100 queries per minute to Hacker News
- Process 1000 LLM requests per hour

### 6.3 Reliability
- **Workflow completion rate:** >95%
- **Error recovery rate:** >99%
- **System uptime:** >99.9%

---

## 7. Security & Privacy

### 7.1 API Key Management
**Priority:** P0 (Must Have)

**Requirements:**
- Secure storage of LLM API keys
- Environment variable configuration
- No hardcoded credentials
- Key rotation support

### 7.2 Data Privacy
**Priority:** P1 (Should Have)

**Requirements:**
- No PII collection from Hacker News
- Anonymize user queries in logs
- Secure database access
- Data retention policies

---

## 8. Testing Requirements

### 8.1 Unit Tests
**Priority:** P0 (Must Have)

**Requirements:**
- Test each workflow step in isolation
- Mock LLM API responses
- Mock Hacker News API responses
- Test error handling paths
- Coverage >80%

### 8.2 Integration Tests
**Priority:** P0 (Must Have)

**Requirements:**
- Test end-to-end workflow execution
- Test DBOS state persistence
- Test workflow recovery scenarios
- Test with real APIs (in staging)

### 8.3 Performance Tests
**Priority:** P1 (Should Have)

**Requirements:**
- Load test with concurrent workflows
- Stress test LLM API limits
- Benchmark workflow execution time
- Memory leak detection

---

## 9. Deployment & Operations

### 9.1 Deployment Strategy
**Priority:** P0 (Must Have)

**Requirements:**
- Docker containerization
- Kubernetes deployment manifests
- Environment-based configuration
- Database migration scripts
- Health check endpoints

### 9.2 Monitoring & Alerting
**Priority:** P1 (Should Have)

**Requirements:**
- Prometheus metrics export
- Grafana dashboards
- Alert rules for:
  - High error rate
  - Slow workflow execution
  - LLM API quota exhaustion
  - Database connection issues

### 9.3 Scaling Strategy
**Priority:** P2 (Nice to Have)

**Requirements:**
- Horizontal pod autoscaling
- Database connection pooling
- LLM API rate limit management
- Queue-based workflow distribution

---

## 10. Future Enhancements

### 10.1 Phase 2 Features
- Support for multiple data sources (Reddit, Stack Overflow, GitHub)
- Multi-language support
- Custom evaluation criteria
- User feedback integration
- Research template library

### 10.2 Phase 3 Features
- Real-time collaborative research
- Research workflow marketplace
- Advanced visualization of research paths
- ML-based relevance scoring
- Automatic fact-checking

---

## 11. Dependencies & Constraints

### 11.1 External Dependencies
- **DBOS:** Workflow orchestration platform
- **OpenAI/Anthropic API:** LLM services
- **Hacker News API/Algolia:** Data source
- **PostgreSQL:** Data persistence

### 11.2 Constraints
- LLM API rate limits (e.g., 10,000 requests/day)
- Hacker News API rate limits
- Maximum workflow execution time (10 minutes)
- Database storage limits

### 11.3 Assumptions
- Hacker News API remains accessible and free
- LLM APIs maintain current pricing
- DBOS platform is stable and supported
- Research topics are in English

---

## 12. Risks & Mitigation

| Risk | Impact | Probability | Mitigation |
|------|--------|-------------|------------|
| LLM API service outage | High | Medium | Implement fallback LLM providers |
| HN API rate limiting | Medium | High | Implement caching and request throttling |
| Workflow execution failures | High | Low | Robust error handling and recovery via DBOS |
| Poor quality LLM outputs | Medium | Medium | Prompt engineering and output validation |
| Database performance issues | High | Low | Indexing, query optimization, connection pooling |
| Cost overruns (LLM API) | Medium | Medium | Set usage quotas and budget alerts |

---

## 13. Success Criteria & KPIs

### 13.1 Launch Criteria
- [ ] All P0 features implemented and tested
- [ ] >90% test coverage
- [ ] Documentation complete
- [ ] Security review passed
- [ ] Performance benchmarks met

### 13.2 Key Performance Indicators
1. **Research Quality Score:** Average relevance score >0.7
2. **User Satisfaction:** NPS >50
3. **System Reliability:** 99.9% uptime
4. **Research Depth:** Average 5+ iterations per topic
5. **Cost Efficiency:** <$0.50 per research report

---

## 14. Timeline & Milestones

### Phase 1: MVP (Weeks 1-4)
- Week 1: Core workflow implementation
- Week 2: LLM integration and prompt engineering
- Week 3: HN connector and data processing
- Week 4: Testing and bug fixes

### Phase 2: Production Ready (Weeks 5-6)
- Week 5: Observability, monitoring, deployment
- Week 6: Documentation, performance optimization

### Phase 3: Enhancements (Weeks 7-8)
- Week 7: UI improvements, advanced features
- Week 8: User testing and iteration

---

## 15. Appendix

### 15.1 Code Examples

#### Main Research Workflow
```python
@DBOS.workflow()
def research_workflow(topic: str, max_iterations: int = 10) -> ResearchReport:
    query = topic
    all_insights = []

    for i in range(max_iterations):
        # Execute research query
        results = research_query_workflow(query)

        # Evaluate results
        evaluation = evaluate_results(results)
        all_insights.extend(evaluation.insights)

        # Check if we should continue
        if evaluation.relevance_score < 0.3:
            break

        # Generate follow-up queries
        follow_ups = generate_follow_up_queries(evaluation)
        if not follow_ups:
            break

        query = follow_ups[0]  # Pick best query

    # Synthesize final report
    report = synthesize_report(topic, all_insights)
    return report
```

#### Research Query Workflow
```python
@DBOS.workflow()
def research_query_workflow(query: str) -> QueryResults:
    # Search Hacker News
    stories = search_hacker_news(query, limit=10)

    # Fetch comments for each story
    for story in stories:
        story.comments = fetch_comments(story.id, limit=20)

    return QueryResults(query=query, stories=stories)
```

### 15.2 References
- DBOS Documentation: https://docs.dbos.dev
- Hacker News API: https://github.com/HackerNews/API
- OpenAI API: https://platform.openai.com/docs
- Original Article: https://dev.to/dbos/build-a-reliable-hacker-news-deep-research-ai-agent-365a

---

**Document Version:** 1.0
**Last Updated:** 2025-10-02
**Author:** AI Agent Development Team
**Status:** Draft