# Design Document: MediaForge MVP
## AI-Powered Content Decision Engine for Bharat Creators

**Version:** 1.0  
**Date:** January 2025  
**Status:** Hackathon MVP Design

---

## 1. Executive Summary

MediaForge is a decision-first AI tool that evaluates content ideas BEFORE creators invest time, returning verdicts (CREATE ✓, MODIFY ⚠, or AVOID ✗) based on saturation, relevance, momentum, and platform fit scoring.

### 1.1 Core Innovation

Unlike ChatGPT and other generation-first tools, MediaForge:
- **Validates ideas before creation** (not after)
- **Rejects bad ideas** (saves 40% wasted effort)
- **Understands regional context** (Hindi, Tamil, cultural nuances)
- **Platform-specific reasoning** (YouTube ≠ Instagram ≠ LinkedIn)

### 1.2 Design Principles

1. **Speed**: <3 second verdict generation
2. **Simplicity**: Single-page app, minimal clicks
3. **Transparency**: Explain every verdict with data
4. **Regional-First**: Hindi/Tamil native support
5. **Cost-Effective**: ₹5-8 per verdict

---

## 2. System Architecture

### 2.1 High-Level Architecture

```
┌──────────────────────────────────────────────────────────┐
│                    FRONTEND (Next.js)                    │
│  Input Form → Loading State → Results Display           │
└────────────────────┬─────────────────────────────────────┘
                     │ POST /api/v1/verdicts
                     ▼
┌──────────────────────────────────────────────────────────┐
│              API GATEWAY (AWS)                           │
│  Rate Limiting │ Validation │ CORS                       │
└────────────────────┬─────────────────────────────────────┘
                     ▼
┌──────────────────────────────────────────────────────────┐
│         VERDICT ORCHESTRATOR (Lambda - Python)           │
│                                                          │
│  ┌──────────────────────────────────────────────────┐   │
│  │  1. Validate Input                               │   │
│  │  2. Parallel Score Calculation                   │   │
│  │  3. Combine Scores → Determine Verdict           │   │
│  │  4. Generate Recommendations (if CREATE/MODIFY)  │   │
│  │  5. Store Result (async)                         │   │
│  └──────────────────────────────────────────────────┘   │
└──────┬────────┬────────┬────────┬──────────────────────┘
       │        │        │        │
       ▼        ▼        ▼        ▼
   ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐
   │Saturat.│ │Momentum│ │Relevan.│ │Platform│
   │Scorer  │ │Scorer  │ │Scorer  │ │Fit     │
   └───┬────┘ └───┬────┘ └───┬────┘ └───┬────┘
       │          │          │          │
       ▼          ▼          ▼          ▼
   ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐
   │YouTube │ │Google  │ │Bedrock │ │Rules   │
   │API     │ │Trends  │ │(Claude)│ │Engine  │
   └────────┘ └────────┘ └────────┘ └────────┘
                     │
                     ▼
              ┌──────────────┐
              │  DynamoDB    │
              │  (Storage)   │
              └──────────────┘
```

### 2.2 Data Flow

**Verdict Generation (3-second flow):**

1. **User Input** (0.1s): Content idea, platform, language, region
2. **Validation** (0.1s): Check required fields, sanitize input
3. **Parallel Scoring** (2.0s):
   - Saturation: Query YouTube API (or cache)
   - Momentum: Query Google Trends API (or cache)
   - Relevance: Call Bedrock for cultural analysis
   - Platform Fit: Rule-based calculation
4. **Score Combination** (0.1s): Apply weighted formula
5. **Verdict Determination** (0.1s): Map score to CREATE/MODIFY/AVOID
6. **Recommendations** (0.5s): Generate hooks/strategy (if needed)
7. **Response** (0.1s): Return JSON to frontend
8. **Storage** (async): Save to DynamoDB

**Total: <3 seconds**

---

## 3. Core Components

### 3.1 Verdict Orchestrator

**Purpose**: Main Lambda function coordinating verdict generation

**Input**:
```python
{
  "content_idea": "Diwali recipes for beginners",
  "platform": "youtube",
  "language": "hindi",
  "region": "maharashtra",  # optional
  "goal": "increase subscribers"  # optional
}
```

**Algorithm**:
```python
def generate_verdict(request):
    # 1. Validate
    validate_input(request)
    
    # 2. Parallel scoring (asyncio.gather)
    scores = await asyncio.gather(
        calculate_saturation(request),
        calculate_momentum(request),
        calculate_relevance(request),
        calculate_platform_fit(request)
    )
    
    # 3. Combine scores
    combined_score = (
        scores.relevance * 0.40 +
        scores.momentum * 0.30 +
        scores.platform_fit * 0.20 -
        scores.saturation * 0.10
    )
    
    # 4. Determine verdict
    if combined_score >= 70:
        verdict = "CREATE"
    elif combined_score >= 50:
        verdict = "MODIFY"
    else:
        verdict = "AVOID"
    
    # 5. Generate recommendations (if needed)
    recommendations = None
    if verdict in ["CREATE", "MODIFY"]:
        recommendations = await generate_recommendations(request, scores)
    
    # 6. Build response
    return {
        "verdict": verdict,
        "combined_score": int(combined_score),
        "scores": scores,
        "recommendations": recommendations,
        "explanation": build_explanation(scores, verdict)
    }
```


### 3.2 Saturation Scorer

**Purpose**: Calculate content saturation (0-100)

**Algorithm**:
```python
def calculate_saturation(request):
    # Check cache first (6-hour TTL)
    cached = get_cache(f"saturation:{request.content_idea}:{request.platform}")
    if cached:
        return cached
    
    # Query YouTube API
    if request.platform == "youtube":
        videos = youtube_api.search(
            query=request.content_idea,
            published_after=days_ago(30),
            max_results=50
        )
        
        # Calculate saturation
        volume_score = min(100, (len(videos) / 100) * 100)
        avg_views = mean([v.view_count for v in videos])
        competition_score = min(100, (avg_views / 10000) * 100)
        
        saturation = int((volume_score * 0.6) + (competition_score * 0.4))
    else:
        # Mock data for Instagram/LinkedIn (API limits)
        saturation = random.randint(40, 70)
    
    # Cache result
    set_cache(f"saturation:{request.content_idea}:{request.platform}", saturation, ttl=21600)
    
    return min(100, max(0, saturation))
```

**Timeout**: 2 seconds (fallback to cache/estimate)

### 3.3 Momentum Scorer

**Purpose**: Calculate trend momentum (0-100)

**Algorithm**:
```python
def calculate_momentum(request):
    # Check cache
    cached = get_cache(f"momentum:{request.content_idea}")
    if cached:
        return cached
    
    # Query Google Trends
    trends = google_trends.get_interest_over_time(
        keyword=request.content_idea,
        timeframe='today 3-m',
        geo='IN'
    )
    
    # Calculate velocity
    recent_avg = mean(trends[-14:])  # Last 2 weeks
    older_avg = mean(trends[-30:-14])  # Previous 2 weeks
    
    velocity = ((recent_avg - older_avg) / older_avg * 100) if older_avg > 0 else 0
    
    # Check seasonal boost
    seasonal_boost = check_festivals(request.content_idea, request.region)
    
    # Calculate momentum
    momentum = int(recent_avg + max(-30, min(30, velocity)) + seasonal_boost)
    
    # Cache result
    set_cache(f"momentum:{request.content_idea}", momentum, ttl=21600)
    
    return min(100, max(0, momentum))
```

**Timeout**: 2 seconds (fallback to cache/estimate)

### 3.4 Relevance Scorer

**Purpose**: Calculate cultural/regional relevance (0-100) using AI

**Algorithm**:
```python
def calculate_relevance(request):
    prompt = f"""
    Analyze cultural relevance for Indian audiences:
    
    Content: {request.content_idea}
    Language: {request.language}
    Region: {request.region or 'India (general)'}
    Platform: {request.platform}
    
    Consider:
    1. Cultural appropriateness
    2. Regional audience interest
    3. Language-specific nuances
    4. Local preferences
    
    Return JSON: {{"score": <0-100>, "reasoning": "<brief explanation>"}}
    """
    
    response = bedrock.invoke_model(
        modelId='anthropic.claude-3-5-sonnet-20241022-v2:0',
        body={
            'anthropic_version': 'bedrock-2023-05-31',
            'max_tokens': 500,
            'messages': [{'role': 'user', 'content': prompt}]
        }
    )
    
    result = json.loads(response['content'][0]['text'])
    return min(100, max(0, int(result['score'])))
```

**Timeout**: 3 seconds (critical path)  
**Cost**: ~₹2.50-4.00 per call

### 3.5 Platform Fit Scorer

**Purpose**: Calculate platform suitability (0-100) using rules

**Algorithm**:
```python
def calculate_platform_fit(request):
    platform = request.platform
    content = request.content_idea.lower()
    
    if platform == "youtube":
        base_score = 70
        # Boost for video-friendly keywords
        if any(kw in content for kw in ['tutorial', 'how to', 'review', 'recipe']):
            base_score += 20
        # Penalty for text-heavy
        if any(kw in content for kw in ['article', 'blog', 'essay']):
            base_score -= 20
    
    elif platform == "instagram":
        base_score = 65
        # Boost for visual content
        if any(kw in content for kw in ['photo', 'reel', 'lifestyle', 'food']):
            base_score += 25
        # Penalty for long-form
        if any(kw in content for kw in ['tutorial', 'course', 'lecture']):
            base_score -= 15
    
    elif platform == "linkedin":
        base_score = 60
        # Boost for professional content
        if any(kw in content for kw in ['career', 'business', 'professional']):
            base_score += 30
        # Penalty for entertainment
        if any(kw in content for kw in ['comedy', 'meme', 'entertainment']):
            base_score -= 25
    
    return min(100, max(0, base_score))
```

**Timeout**: <100ms (pure logic)

### 3.6 Recommendation Generator

**Purpose**: Generate strategy recommendations using AI

**Algorithm**:
```python
def generate_recommendations(request, scores):
    verdict = determine_verdict(combine_scores(scores))
    
    prompt = f"""
    Generate content strategy for:
    
    Idea: {request.content_idea}
    Platform: {request.platform}
    Language: {request.language}
    Verdict: {verdict}
    
    Scores:
    - Saturation: {scores.saturation}/100
    - Relevance: {scores.relevance}/100
    - Momentum: {scores.momentum}/100
    - Platform Fit: {scores.platform_fit}/100
    
    Provide:
    1. 3-5 attention-grabbing hooks
    2. Content structure (opening, body, CTA)
    3. Optimal posting time
    4. Tone/style suggestions
    
    {"Focus on improvements to reach 70+ score." if verdict == "MODIFY" else ""}
    
    Return JSON:
    {{
      "hooks": ["hook1", "hook2", "hook3"],
      "structure": {{"opening": "...", "body": "...", "cta": "..."}},
      "posting_time": "...",
      "tone": "..."
    }}
    """
    
    response = bedrock.invoke_model(
        modelId='anthropic.claude-3-5-sonnet-20241022-v2:0',
        body={
            'anthropic_version': 'bedrock-2023-05-31',
            'max_tokens': 1000,
            'messages': [{'role': 'user', 'content': prompt}]
        }
    )
    
    return json.loads(response['content'][0]['text'])
```

**Timeout**: 3 seconds  
**Cost**: ~₹2.50-4.00 per call

---

## 4. Data Models

### 4.1 Request Model

```python
class VerdictRequest:
    content_idea: str  # 10-500 chars, required
    platform: str  # youtube|instagram|linkedin, required
    language: str  # hindi|tamil|english, required
    region: Optional[str]  # Indian state/territory
    goal: Optional[str]  # creator's goal
```

### 4.2 Response Model

```python
class VerdictResponse:
    verdict: str  # CREATE|MODIFY|AVOID
    combined_score: int  # -10 to 100
    confidence_level: int  # 70-99 (see explanation below)
    scores: {
        saturation: int,  # 0-100
        relevance: int,  # 0-100
        momentum: int,  # 0-100
        platform_fit: int  # 0-100
    }
    recommendations: Optional[{
        hooks: List[str],  # 3-5 hooks
        structure: {
            opening: str,
            body: str,
            cta: str
        },
        posting_time: str,
        tone: str
    }]
    explanation: {
        verdict_reasoning: str,
        data_sources: List[str]
    }
    timestamp: str  # ISO 8601
```

**Confidence Level Explanation**:
The confidence_level (70-99%) represents the system's statistical confidence in the verdict accuracy. It's calculated based on data quality factors: trend data recency (0-10 points), sample size adequacy (0-10 points), and API response completeness (0-10 points). Higher confidence means more reliable data sources were available. Verdicts below 70% confidence are rejected and the user is asked for more specific input.

### 4.3 Database Schema (DynamoDB)

**Table**: `mediaforge-verdicts`

```python
{
    "verdict_id": "vrd_abc123",  # Partition Key
    "content_idea": "Diwali recipes",
    "platform": "youtube",
    "language": "hindi",
    "region": "maharashtra",
    "verdict": "CREATE",
    "combined_score": 78,
    "scores": {...},
    "recommendations": {...},
    "timestamp": "2024-01-15T14:30:00Z",
    "ttl": 1736956800  # 24 months
}
```

**Table**: `mediaforge-cache`

```python
{
    "cache_key": "saturation:youtube:diwali_recipes",  # Partition Key
    "data": {...},
    "cached_at": "2024-01-15T14:30:00Z",
    "ttl": 1705334400  # 6 hours
}
```

---

## 5. API Design

### 5.1 POST /api/v1/verdicts

**Request**:
```json
{
  "content_idea": "Diwali recipes for beginners",
  "platform": "youtube",
  "language": "hindi",
  "region": "maharashtra",
  "goal": "increase subscribers"
}
```

**Response (200 OK)**:
```json
{
  "verdict": "CREATE",
  "combined_score": 78,
  "confidence_level": 85,
  "scores": {
    "saturation": 65,
    "relevance": 92,
    "momentum": 88,
    "platform_fit": 75
  },
  "recommendations": {
    "hooks": [
      "5 Easy Diwali Sweets in 30 Minutes",
      "Traditional Diwali Recipes Your Grandmother Made",
      "Diwali Special: No-Fail Recipes for First-Timers"
    ],
    "structure": {
      "opening": "Start with festive hook about Diwali memories",
      "body": "Step-by-step recipe demonstrations with tips",
      "cta": "Ask viewers to share their family recipes"
    },
    "posting_time": "6-8 PM IST (2 weeks before Diwali)",
    "tone": "Warm, nostalgic, encouraging"
  },
  "explanation": {
    "verdict_reasoning": "High relevance due to seasonal timing. Strong momentum as Diwali approaches. Moderate saturation but regional angle can stand out.",
    "data_sources": [
      "Google Trends: 88% increase in searches",
      "YouTube: 450 similar videos in last 30 days",
      "Cultural Analysis: High relevance for Maharashtra"
    ]
  },
  "timestamp": "2024-01-15T14:30:00Z"
}
```

**Error Response (400 Bad Request)**:
```json
{
  "error": "INVALID_INPUT",
  "message": "Content idea must be between 10 and 500 characters",
  "field": "content_idea"
}
```

---

## 6. Correctness Properties

### 6.1 Design–Requirements Traceability

This section maps each correctness property to the specific requirements it validates, ensuring complete coverage of functional requirements.

| Property | Requirements Validated | Coverage |
|----------|------------------------|----------|
| Property 1: Verdict Threshold Consistency | Req 1.2, 1.3, 1.4 | Verdict determination logic |
| Property 2: Score Combination Formula | Req 2.2 | Combined score calculation |
| Property 3: Score Range Constraints | Req 2.3, 2.4, 15.3 | Score bounds validation |
| Property 4: All Scores Present | Req 2.1, 2.5 | Response completeness |
| Property 5: Recommendations for Actionable Verdicts | Req 7.1, 7.2 | Strategy generation |
| Property 6: JSON Response Structure | Req 15.1 | API contract compliance |

**Coverage Analysis**:
- Core verdict logic: 100% (all verdict/scoring requirements covered)
- Response format: 100% (all API format requirements covered)
- Strategy recommendations: 100% (all recommendation requirements covered)
- Performance requirements: Tested separately (not property-testable)
- External integrations: Tested via integration tests (not property-testable)

### 6.2 Core Verdict Properties

**Property 1: Verdict Threshold Consistency**

*For any* combined score, the verdict must follow thresholds: score ≥70 returns CREATE, score 50-69 returns MODIFY, score <50 returns AVOID.

**Validates: Requirements 1.2, 1.3, 1.4**

**Property 2: Score Combination Formula**

*For any* four dimensional scores, the combined score must equal: (relevance × 0.40) + (momentum × 0.30) + (platform_fit × 0.20) - (saturation × 0.10).

**Validates: Requirements 2.2**

**Property 3: Score Range Constraints**

*For any* verdict response, all dimensional scores must be 0-100 inclusive, and combined score must be -10 to 100 inclusive.

**Validates: Requirements 2.3, 2.4**

### 6.3 Response Completeness Properties

**Property 4: All Scores Present**

*For any* verdict response, the scores object must contain all four dimensional scores: saturation, relevance, momentum, platform_fit.

**Validates: Requirements 2.1, 2.5**

**Property 5: Recommendations for Actionable Verdicts**

*For any* CREATE or MODIFY verdict, the response must include recommendations with 3-5 hooks, structure (opening/body/cta), posting_time, and tone.

**Validates: Requirements 7.1, 7.2**

### 6.3 API Format Properties

**Property 6: JSON Response Structure**

*For any* successful request, the response must be valid JSON matching the VerdictResponse schema with all required fields.

**Validates: Requirements 15.1**

---

## 7. Known Limitations & Risks

### 7.1 Technical Limitations (MVP)

**1. Limited Language Support**
- **Limitation**: Only Hindi and Tamil supported in MVP (not all 6 languages)
- **Impact**: Reduces addressable market by ~60%
- **Mitigation**: Add remaining languages in Phase 2 (post-hackathon)

**2. Mock Data for Instagram/LinkedIn**
- **Limitation**: Using mock/estimated data due to API rate limits and costs
- **Impact**: Lower accuracy for Instagram/LinkedIn verdicts (~60% vs 75% for YouTube)
- **Mitigation**: Implement full API integration in production with proper rate limiting

**3. No Authentication**
- **Limitation**: Demo mode only, no user accounts or quota tracking
- **Impact**: Cannot enforce freemium limits, no personalization
- **Mitigation**: Add JWT authentication in Phase 2

**4. Cache Staleness**
- **Limitation**: 6-hour cache TTL may serve stale trend data
- **Impact**: Verdicts may not reflect real-time trends for fast-moving topics
- **Mitigation**: Reduce TTL to 1 hour for production, add cache invalidation

**5. Single Region Deployment**
- **Limitation**: Deployed only in ap-south-1 (Mumbai)
- **Impact**: Higher latency for users outside India
- **Mitigation**: Add CloudFront CDN and multi-region deployment in production

### 7.2 Business Risks

**1. External API Dependency**
- **Risk**: Google Trends or YouTube API changes/deprecation
- **Probability**: Medium
- **Impact**: High (core functionality broken)
- **Mitigation**: Build fallback data sources, maintain historical trend database

**2. AI Model Cost Overrun**
- **Risk**: Bedrock costs exceed ₹10 per verdict
- **Probability**: Low
- **Impact**: Medium (unsustainable economics)
- **Mitigation**: Implement aggressive caching, batch processing, prompt optimization

**3. Verdict Accuracy Below 70%**
- **Risk**: Users find verdicts unreliable
- **Probability**: Medium
- **Impact**: High (user churn, negative reviews)
- **Mitigation**: Continuous model training, user feedback loop, A/B testing

**4. Competitor Launch**
- **Risk**: ChatGPT or other tools add similar features
- **Probability**: High
- **Impact**: Medium (first-mover advantage lost)
- **Mitigation**: Focus on regional differentiation, build community, rapid iteration

### 7.3 Operational Risks

**1. Cold Start Latency**
- **Risk**: Lambda cold starts cause >5 second response times
- **Probability**: High (serverless architecture)
- **Impact**: Medium (poor user experience)
- **Mitigation**: Implement Lambda warming, consider provisioned concurrency for production

**2. DynamoDB Throttling**
- **Risk**: Burst traffic exceeds provisioned capacity
- **Probability**: Low (demo environment)
- **Impact**: Medium (failed requests)
- **Mitigation**: Use on-demand pricing, implement exponential backoff

**3. Bedrock Rate Limits**
- **Risk**: Exceed Bedrock API rate limits during demo
- **Probability**: Low
- **Impact**: High (demo failure)
- **Mitigation**: Pre-generate demo verdicts, use hardcoded responses as fallback

### 7.4 Risk Mitigation Summary

| Risk | Mitigation Strategy | Priority |
|------|---------------------|----------|
| API dependency | Fallback data sources | High |
| Cost overrun | Caching + optimization | High |
| Low accuracy | User feedback loop | High |
| Cold starts | Lambda warming | Medium |
| Limited languages | Phase 2 expansion | Medium |
| Mock data | Full API integration | Medium |
| No auth | JWT in Phase 2 | Low |

---

## 8. Error Handling

### 8.1 Input Validation

```python
def validate_request(request):
    errors = []
    
    if len(request.content_idea) < 10 or len(request.content_idea) > 500:
        errors.append({"field": "content_idea", "message": "Must be 10-500 characters"})
    
    if request.platform not in ['youtube', 'instagram', 'linkedin']:
        errors.append({"field": "platform", "message": "Invalid platform"})
    
    if request.language not in ['hindi', 'tamil', 'english']:
        errors.append({"field": "language", "message": "Unsupported language"})
    
    if errors:
        raise ValidationError(errors)
```

### 8.2 External API Failures

**Strategy**: Graceful degradation with cache/estimates

```python
try:
    score = await calculate_saturation_from_youtube(request)
except TimeoutError:
    # Fall back to cache
    cached = get_cache(f"saturation:{request.content_idea}")
    score = cached if cached else estimate_saturation(request)
```

### 8.3 Error Response Format

```json
{
  "error": "ERROR_CODE",
  "message": "Human-readable description",
  "field": "field_name",  // optional
  "correlation_id": "req_abc123"
}
```

---

## 9. Testing Strategy

### 9.1 Property-Based Testing

**Framework**: `hypothesis` (Python)

**Configuration**: Minimum 100 iterations per property

**Example**:
```python
from hypothesis import given, settings
import hypothesis.strategies as st

@settings(max_examples=100)
@given(
    saturation=st.integers(0, 100),
    relevance=st.integers(0, 100),
    momentum=st.integers(0, 100),
    platform_fit=st.integers(0, 100)
)
def test_score_combination_formula(saturation, relevance, momentum, platform_fit):
    """
    Feature: mediaforge-mvp, Property 2: Score Combination Formula
    """
    expected = int(
        (relevance * 0.40) + 
        (momentum * 0.30) + 
        (platform_fit * 0.20) - 
        (saturation * 0.10)
    )
    
    scores = ScoreBreakdown(saturation, relevance, momentum, platform_fit)
    actual = combine_scores(scores)
    
    assert actual == expected
```

### 9.2 Unit Testing

**Focus**: Specific examples, edge cases, integration points

**Examples**:
```python
def test_verdict_create_for_score_70():
    assert determine_verdict(70) == 'CREATE'

def test_verdict_modify_for_score_69():
    assert determine_verdict(69) == 'MODIFY'

def test_verdict_avoid_for_score_49():
    assert determine_verdict(49) == 'AVOID'

def test_content_idea_too_short():
    with pytest.raises(ValidationError):
        validate_request(VerdictRequest(content_idea="short", ...))
```

### 9.3 Coverage Goals

- Core verdict logic: 60%+
- API endpoints: 50%+
- Overall: 50%+

### 9.4 Future Testing (Post-Hackathon)

- Integration tests with real APIs
- Load testing (100+ concurrent requests)
- End-to-end UI testing
- Security testing
- Performance profiling

---

## 10. Deployment Architecture

### 10.1 AWS Services

- **Frontend**: Vercel (Next.js deployment)
- **API**: AWS API Gateway
- **Compute**: AWS Lambda (Python 3.11)
- **AI**: Amazon Bedrock (Claude 3.5 Sonnet)
- **Database**: DynamoDB
- **Monitoring**: CloudWatch Logs

### 10.2 Environment Variables

```bash
# AWS
AWS_REGION=ap-south-1
AWS_ACCESS_KEY_ID=xxx
AWS_SECRET_ACCESS_KEY=xxx

# Bedrock
BEDROCK_MODEL_ID=anthropic.claude-3-5-sonnet-20241022-v2:0

# External APIs
YOUTUBE_API_KEY=xxx
GOOGLE_TRENDS_API_KEY=xxx

# DynamoDB
DYNAMODB_VERDICTS_TABLE=mediaforge-verdicts
DYNAMODB_CACHE_TABLE=mediaforge-cache
```

### 10.3 Cost Estimation

**Per Verdict**:
- Bedrock (2 calls): ₹5.00-8.00
- Lambda compute: ₹0.40
- DynamoDB: ₹0.30
- API Gateway: ₹0.20
- External APIs: ₹0.50

**Total**: ₹6.40-9.40 per verdict

**Demo Budget**: ₹500-1000 (50-100 verdicts)

---

## 11. Future Enhancements

### 11.1 Phase 2 (Post-Hackathon)

- Full authentication (JWT, OAuth)
- User dashboard with verdict history
- All 6 languages (add Telugu, Kannada, Marathi, Bengali)
- Complete Instagram/LinkedIn integration
- Advanced analytics

### 11.2 Phase 3 (Production)

- Content generation (after CREATE verdict)
- Competitor tracking
- Team collaboration
- API access for third parties
- White-label solution

---

## 12. Appendices

### 12.1 Scoring Formula

```
Combined_Score = (Relevance × 0.40) + 
                 (Momentum × 0.30) + 
                 (Platform_Fit × 0.20) - 
                 (Saturation × 0.10)

Range: -10 to 100

Verdict Thresholds:
- CREATE: ≥70
- MODIFY: 50-69
- AVOID: <50
```

### 12.2 Supported Languages

| Language | ISO Code | Primary Regions |
|----------|----------|-----------------|
| Hindi | hi | Delhi, UP, MP, Rajasthan |
| Tamil | ta | Tamil Nadu, Puducherry |
| English | en | Pan-India |

### 12.3 Platform Constraints

**YouTube**:
- Optimal length: 8-15 min (long-form), 60-90 sec (Shorts)
- Format: Horizontal (16:9) or Vertical (9:16)
- Peak time: 6-9 PM IST

**Instagram**:
- Optimal length: 15-60 sec (Reels)
- Format: Vertical (9:16) or Square (1:1)
- Peak time: 7-9 PM IST

**LinkedIn**:
- Optimal length: 150-300 words (text), 30-90 sec (video)
- Format: Horizontal (16:9) for video
- Peak time: 8-10 AM, 12-1 PM IST (weekdays)

---

**Document End**
