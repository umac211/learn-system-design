# Systems Design Mastery Roadmap

## Difficulty Legend
- 🟢 **Beginner** (0-6 weeks): Single-domain, well-known patterns
- 🟡 **Intermediate** (6-18 weeks): Multiple components, real-world scale  
- 🔴 **Advanced** (18-36 weeks): Complex distributed systems, specialized domains
- 🟣 **Expert** (36+ weeks): Multi-system architecture, extreme scale

## Practice Systems by Domain & Difficulty

### Web & API Services
| System | Level | Key Concepts | Practice Focus |
|--------|-------|--------------|----------------|
| URL Shortener | 🟢 Beginner | API Design, Hashing, KV Stores | Basic 3-tier architecture |
| Pastebin | 🟢 Beginner | Data Expiration, Blob Storage, TTL | Simple read/write patterns |
| Counter Service | 🟢 Beginner | Atomic Operations, Cache Warm-up | Write-heavy optimization |
| Social Media API | 🟡 Intermediate | REST Design, Rate Limiting, Auth | API scalability |
| E-commerce API Gateway | 🔴 Advanced | API Composition, BFF, Circuit Breaker | Microservices coordination |

### Social & Communication
| System | Level | Key Concepts | Practice Focus |
|--------|-------|--------------|----------------|
| Chat System (1:1) | 🟡 Intermediate | WebSockets, Message Queues, Presence | Real-time delivery guarantees |
| Group Chat/Slack | 🔴 Advanced | Fan-out, Read Receipts, Search | Complex delivery semantics |
| News Feed (Twitter) | 🔴 Advanced | Write vs Read Fan-out, Feed Ranking | Timeline consistency |
| Social Graph | 🟣 Expert | Graph DB, Edge Ranking, Feed Generation | Graph traversal at scale |

### Media & Content
| System | Level | Key Concepts | Practice Focus |
|--------|-------|--------------|----------------|
| Photo Storage | 🟡 Intermediate | Blob Storage, CDN, Thumbnail Generation | Storage optimization |
| Music Streaming | 🔴 Advanced | Caching, Recommendation, Playlists | Personalization + streaming |
| Video Streaming | 🔴 Advanced | CDN, Transcoding, DASH/HLS | Large file distribution |

### E-commerce & Marketplace
| System | Level | Key Concepts | Practice Focus |
|--------|-------|--------------|----------------|
| Shopping Cart | 🟡 Intermediate | Session Management, Inventory Reserve | Stateful service design |
| Product Search | 🔴 Advanced | Search Index, Ranking, Faceted Search | Search relevance |
| Payment System | 🔴 Advanced | Idempotency, Saga Pattern, Fraud Detection | Financial transactions |
| Ride-Sharing | 🟣 Expert | Geolocation, Dispatch, ETA, Surge Pricing | Real-time spatial computing |

### Infrastructure & Platforms
| System | Level | Key Concepts | Practice Focus |
|--------|-------|--------------|----------------|
| Distributed Cache | 🔴 Advanced | Consistent Hashing, Eviction, Cluster Mgmt | Distributed memory |
| CDN | 🔴 Advanced | Edge Caching, POP Strategy, Invalidation | Content distribution |
| Cloud Storage | 🟣 Expert | Object Storage, Durability, Consistency | Storage fundamentals |

### Search & Analytics
| System | Level | Key Concepts | Practice Focus |
|--------|-------|--------------|----------------|
| Web Crawler | 🟡 Intermediate | URL Frontier, Deduplication, Politeness | Distributed crawling |
| Log Analytics | 🔴 Advanced | Log Ingestion, Indexing, Query Engine | Time-series search |
| Search Engine | 🟣 Expert | Inverted Index, PageRank, Distributed Aggregation | Information retrieval |

### Real-Time Streaming & ML Systems
| System | Level | Key Concepts | Practice Focus |
|--------|-------|--------------|----------------|
| Real-time Analytics | 🟡 Intermediate | Stream Processing, Windowing, Aggregation | Real-time ETL |
| Ad Serving System | 🔴 Advanced | Real-time Bidding, Budget Pacing, Targeting | Low-latency decisioning |
| Recommendation System | 🔴 Advanced | Feature Store, Model Serving, A/B Testing | ML system design |
| Real-time Fraud Detection | 🟣 Expert | Rule Engine, Graph Features, Model Explainability | Risk system design |
| Real-time Forecasting | 🟣 Expert | Online Learning, Model Drift Detection | Predictive systems |

### Monitoring & Observability
| System | Level | Key Concepts | Practice Focus |
|--------|-------|--------------|----------------|
| Metrics Collection | 🟡 Intermediate | Time-series DB, Retention, Downsampling | Monitoring pipeline |
| Distributed Tracing | 🔴 Advanced | Trace Collection, Storage, Query | Cross-service observability |
| Anomaly Detection Platform | 🟣 Expert | Baseline Calculation, Alert Correlation | ML-driven operations |

### Specialized Domains
| System | Level | Key Concepts | Practice Focus |
|--------|-------|--------------|----------------|
| IoT Data Platform | 🔴 Advanced | Device Management, Telemetry, Command/Control | High-volume telemetry |
| Multiplayer Game Backend | 🟣 Expert | Game State Sync, Anti-cheat, Matchmaking | Real-time simulation |
| Blockchain Node | 🟣 Expert | Consensus, P2P, Smart Contracts | Decentralized systems |

## Progressive Learning Path

### Phase 1: Foundation (Weeks 0-6)
**Focus:** Master fundamental patterns and basic scalability

* Week 1-2: Web Services Foundation

	- URL Shortener → Pastebin → Counter Service

	- Focus: API design, basic data modeling, caching

* Week 3-4: Data & Storage Patterns

	- Photo Storage → Metrics Collection

	- Focus: Storage strategies, time-series data

* Week 5-6: Real-time Basics

	- Chat System (1:1) → Real-time Analytics

	- Focus: Message queues, stream processing basics


### Phase 2: Intermediate Scaling (Weeks 6-18)

**Focus:** Multi-component systems and real-world constraints

* Week 7-9: Social & Media Systems

	- News Feed → Video Streaming → Product Search

	- Focus: Fan-out patterns, large data distribution

* Week 10-12: E-commerce & Transactions

	- Shopping Cart → Payment System → Ad Serving

	- Focus: Transactional systems, financial patterns

* Week 13-18: Infrastructure & Platforms

	- Distributed Cache → CDN → Web Crawler

	- Focus: Distributed systems fundamentals

### Phase 3: Advanced Architecture (Weeks 18-36)

**Focus:** Complex distributed systems and specialized domains

* Week 19-24: ML & Real-time Systems

	- Recommendation System → Real-time Fraud → Real-time Forecasting

	- Focus: ML system design, low-latency decisioning

* Week 25-30: Extreme Scale Systems

	- Search Engine → Ride-Sharing → Social Graph

	- Focus: Global scale, complex algorithms

* Week 31-36: Specialized Domains

	- Multiplayer Game → Blockchain → Anomaly Detection

	- Focus: Domain-specific challenges

### Phase 4: Expert Mastery (Weeks 36+)

**Focus:** Multi-system architecture and organizational impact

* Design platform ecosystems

* Create novel architectural patterns

* Solve unprecedented scale challenges

* Mentor and lead architecture decisions

## Specialized Learning Tracks

### Track A: Data & ML Systems

1. Foundation: Real-time Analytics → Recommendation System

2. Advanced: Real-time Fraud → Real-time Forecasting

3. Expert: Distributed ML Training → Anomaly Detection Platform

### Track B: Infrastructure & Platform

1. Foundation: Distributed Cache → CDN → Metrics Collection

2. Advanced: Cloud Storage → Distributed Tracing

3. Expert: Search Engine → Service Mesh Design

### Track C: Product & User-Facing Systems 

1. Foundation: Social Feed → Chat System → E-commerce Cart

2. Advanced: Video Streaming → Payment System → Marketplace

3. Expert: Multiplayer Game → Real-time Collaboration

## Practice Session Templates

### 30-Minute Quick Practice

```yaml
Time Allocation:
  - 5 min: Requirements & scope clarification
  - 15 min: High-level architecture design
  - 5 min: Identify single major bottleneck
  - 5 min: Propose mitigation strategy

Best For: 🟢 Beginner & 🟡 Intermediate systems
```

## Practice Session Templates

### 30-Minute Quick Practice

```yaml
Time Allocation:
  - 5 min: Requirements & scope clarification
  - 15 min: High-level architecture design
  - 5 min: Identify single major bottleneck
  - 5 min: Propose mitigation strategy

Best For: 🟢 Beginner & 🟡 Intermediate systems
```
### 60-Minute Quick Practice

```yaml
Time Allocation:
  - 10 min: Detailed requirements & constraints
  - 30 min: Comprehensive design with data flow
  - 10 min: Failure scenarios & mitigation plans
  - 10 min: Scaling strategy & trade-off analysis

Best For: 🔴 Advanced systems
```

### 90-Minute Expert Session

```yaml
Time Allocation:
  - 15 min: Business context & success metrics
  - 45 min: Multi-system architecture design
  - 15 min: Operational considerations & monitoring
  - 15 min: Cost analysis & optimization strategies

Best For: 🟣 Expert systems and cross-domain challenges
```

## Systems Design Self-Assessment Rubric

| Category | Level 1: Beginner | Level 2: Intermediate | Level 3: Advanced | Level 4: Expert |
|----------|-------------------|----------------------|-------------------|----------------|
| **Requirements Analysis** | Identifies basic functional requirements only | Identifies functional + some non-functional requirements (scale, latency) | Probes edge cases, clarifies ambiguities, defines SLAs | Defines business success metrics, considers regulatory/compliance requirements |
| **Architecture Design** | Basic 3-tier patterns, single database | Multiple coordinated components, appropriate technology choices | Distributed system patterns, data partitioning, redundancy | Novel optimized solutions, considers evolution path, anti-patterns avoidance |
| **Scalability Strategy** | Primarily vertical scaling, basic caching | Horizontal scaling, read/write separation, CDN usage | Advanced partitioning (sharding), replication strategies, load distribution | Global scale with multi-region deployment, cost-aware scaling, capacity planning |
| **Data Modeling** | Simple relational schema, basic normalization | Denormalization for performance, some NoSQL usage | Polyglot persistence, data lifecycle management, migration strategies | Data governance, lineage, compliance (GDPR, CCPA), archival strategies |
| **API Design** | Basic REST endpoints, simple error handling | Proper HTTP semantics, versioning, rate limiting | API composition, BFF pattern, circuit breakers, idempotency | API evolution strategies, backward compatibility, client SDK considerations |
| **Failure Handling** | Basic retry logic, simple error cases | Circuit breakers, timeout strategies, basic fallbacks | Graceful degradation, bulkheads, chaos engineering principles | Failure domain isolation, automated recovery, disaster recovery plans |
| **Operational Excellence** | Basic logging, simple monitoring | Comprehensive observability, alerting, dashboards | Self-healing systems, automated rollbacks, canary deployments | Predictive operations, automated remediation, cost optimization alerts |
| **Security Considerations** | Basic authentication, simple input validation | Authorization, encryption in transit, secure APIs | Defense in depth, secret management, security headers | Zero-trust architecture, compliance frameworks, security automation |
| **Trade-off Articulation** | Unaware of key trade-offs or states "it depends" | Identifies obvious trade-offs (consistency vs availability) | Articulates nuanced technical and business trade-offs with rationale | Quantifies trade-offs with data, connects to business impact, presents alternatives |
| **Communication & Documentation** | Basic diagrams, minimal documentation | Clear diagrams with data flow, basic documentation | Comprehensive documentation with rationale, decision records | Executive summaries, stakeholder-specific views, runbooks, onboarding guides |
| **Cost Awareness** | Considers basic infrastructure costs | Compares technology costs, estimates cloud spending | Optimizes for cost-performance trade-offs, reserved instances | Total cost of ownership analysis, business value justification |
| **Testing Strategy** | Basic unit/integration testing concepts | Performance testing, basic load testing | Chaos testing, failure injection, resilience testing | Production testing (canary, blue-green), automated regression suites |

### How to Use This Rubric:

**For Self-Assessment:**
- After each design session, rate yourself 1-4 in each category
- Identify 2-3 areas for improvement
- Track progress over time

**For Peer Review:**
- Use during mock interviews for structured feedback
- Compare self-assessment with peer assessment
- Focus on specific, actionable feedback

**Progress Tracking:**

| Date | System Designed | Overall Score | Strengths | Improvement Areas |
|------|-----------------|---------------|-----------|-------------------|
| 2024-01-15 | URL Shortener | 1.8 | Requirements, Basic Architecture | Failure Handling, Security |
| 2024-02-01 | Chat System | 2.4 | API Design, Data Modeling | Operational Excellence, Cost Awareness |
| 2024-03-15 | News Feed | 3.1 | Scalability, Trade-offs | Testing Strategy, Documentation |

#### Scoring Interpretation:

* **1.0-1.9**: Building foundation - focus on fundamental patterns

* **2.0-2.9**: Intermediate competence - practice complex systems

* **3.0-3.5**: Advanced skills - ready for senior design roles

* **3.6-4.0**: Expert level - capable of architecting novel systems

## Weekly Practice Schedule Example

### Week 1: Web Services & APIs
- Monday: URL Shortener (30 min)
- Wednesday: Pastebin (30 min)  
- Friday: Counter Service (60 min deep dive)

### Week 2: Real-time Systems
- Monday: Chat System (60 min)
- Wednesday: Real-time Analytics (60 min)
- Friday: Ad Serving System (90 min expert session)

### Week 3: Advanced Patterns
- Monday: Recommendation System (60 min)
- Wednesday: Payment System (90 min)
- Friday: Case Study Analysis (research)

## Success Metrics

* Beginner: Confidently design 🟢 systems in 30 minutes

* Intermediate: Handle 🟡 systems with multiple components

* Advanced: Design 🔴 systems considering failure modes and scaling

* Expert: Architect 🟣 systems and mentor others effectively

**Remember** : Progress is iterative. Revisit systems every 6 months to see how your designs evolve!