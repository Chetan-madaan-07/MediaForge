# MediaForge

<div align="center">

![MediaForge Logo](https://img.shields.io/badge/MediaForge-AI%20Content%20Decision%20Engine-blue?style=for-the-badge)
![License](https://img.shields.io/badge/license-MIT-green?style=for-the-badge)
![Status](https://img.shields.io/badge/status-MVP%20Development-orange?style=for-the-badge)

**An AI-Powered Content Decision & Strategy Engine for Bharat Creators**

[![Website](https://img.shields.io/badge/website-live-brightgreen?style=flat-square)](https://mediaforge.ai)
[![Documentation](https://img.shields.io/badge/docs-latest-blue?style=flat-square)](https://docs.mediaforge.ai)
[![Twitter](https://img.shields.io/badge/follow-%40mediaforge-blue?style=flat-square&logo=twitter)](https://twitter.com/mediaforge)

</div>

## 🎯 Overview

MediaForge is a **decision-first AI tool** that evaluates content ideas **BEFORE** creators invest time and resources. Unlike content generation tools, we provide data-driven verdicts (CREATE ✓, MODIFY ⚠, AVOID ✗) based on comprehensive scoring across saturation, relevance, momentum, and platform fit dimensions.

**Core Innovation**: Stop wasting time on content that won't perform. Get AI-powered verdicts in <3 seconds.

## ✨ Key Features

### 🤖 AI Content Verdict Engine
- **Real-time Analysis**: Get verdicts in under 3 seconds
- **4-Dimensional Scoring**: Saturation, Relevance, Momentum, Platform Fit
- **Transparent Reasoning**: Data-backed explanations for every verdict
- **Confidence Scoring**: 70-99% confidence levels with accuracy tracking

### 🌍 Regional Language Intelligence
- **6+ Indian Languages**: Hindi, Tamil, Telugu, Kannada, Marathi, Bengali
- **Cultural Context**: Understands regional festivals, trends, and nuances
- **Local Market Insights**: Region-specific trend analysis and recommendations

### 📱 Platform-Specific Strategy
- **Multi-Platform Support**: YouTube, Instagram, LinkedIn (TikTok coming soon)
- **Optimal Timing**: Best posting times based on platform and region
- **Format Recommendations**: Video length, style, and structure suggestions
- **Cross-Platform Intelligence**: Repurposing strategies for different platforms

### 📊 Strategy Recommendations
- **Content Hooks**: 3-5 attention-grabbing variations
- **Structure Guidance**: Opening, body, CTA recommendations
- **Tone & Style**: Cultural and platform-appropriate styling
- **Performance Prediction**: Expected engagement and reach estimates

## 🚀 Quick Start

### Prerequisites
- Node.js 18+ 
- Python 3.11+
- AWS Account (for deployment)
- OpenAI/Anthropic API key

### Installation

```bash
# Clone the repository
git clone https://github.com/yourusername/MediaForge.git
cd MediaForge

# Install frontend dependencies
cd frontend
npm install

# Install backend dependencies
cd ../backend
pip install -r requirements.txt

# Set up environment variables
cp .env.example .env
# Edit .env with your API keys
```

### Local Development

```bash
# Start frontend (Next.js)
cd frontend
npm run dev

# Start backend (FastAPI)
cd backend
uvicorn main:app --reload
```

### Docker Setup

```bash
# Build and run with Docker Compose
docker-compose up --build
```

## 🏗️ Architecture

### System Design
```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Frontend      │    │   API Gateway  │    │   Lambda       │
│   (Next.js)    │───▶│   (AWS)        │───▶│   Functions    │
└─────────────────┘    └─────────────────┘    └─────────────────┘
                                                       │
                              ┌─────────────────┐    ┌─────────────────┐
                              │  Amazon        │    │  Vector DB     │
                              │  Bedrock       │    │  (OpenSearch)  │
                              │  (Claude 3.5)  │    │  + FAISS       │
                              └─────────────────┘    └─────────────────┘
```

### Technology Stack

**Frontend**
- Next.js 14, React 18, TypeScript
- Tailwind CSS, shadcn/ui
- Framer Motion, Chart.js

**Backend**
- AWS Lambda, API Gateway
- Python 3.11, FastAPI
- Amazon Bedrock (Claude 3.5 Sonnet)

**Data & Storage**
- DynamoDB (Primary DB)
- OpenSearch + FAISS (Vector DB)
- S3 (Long-term storage)

**External APIs**
- Google Trends, YouTube Data API v3
- Instagram Graph API, LinkedIn API

## 📈 Scoring Algorithm

Our proprietary algorithm evaluates content ideas across four dimensions:

```python
Combined_Score = (
    Relevance_Score × 0.40 + 
    Momentum_Score × 0.30 + 
    Platform_Fit_Score × 0.20 - 
    Saturation_Score × 0.10
)

# Verdict Thresholds:
# CREATE: Combined_Score ≥ 70
# MODIFY: 50 ≤ Combined_Score < 70
# AVOID: Combined_Score < 50
```

### Dimension Breakdown

| Dimension | Weight | What It Measures |
|-----------|--------|-----------------|
| **Relevance** | 40% | Cultural & audience appropriateness |
| **Momentum** | 30% | Trend velocity and search interest |
| **Platform Fit** | 20% | Content-platform alignment |
| **Saturation** | -10% | Market competition and content volume |

## 💡 Use Cases

### For Content Creators
```bash
# Example: Evaluate a YouTube video idea
POST /api/v1/verdicts
{
  "content_idea": "Traditional Diwali sweets recipe",
  "platform": "youtube",
  "language": "hindi",
  "region": "maharashtra",
  "goal": "increase subscribers"
}
```

### For Digital Marketers
- **Campaign Validation**: Test content ideas before production
- **Budget Optimization**: Avoid wasting resources on low-potential content
- **Multi-Platform Strategy**: Get platform-specific recommendations

### For Agencies
- **Client Presentations**: Data-backed content recommendations
- **Team Collaboration**: Shared verdicts and strategy notes
- **Performance Tracking**: Monitor accuracy and ROI

## 📊 API Documentation

### Authentication
```bash
curl -X POST "https://api.mediaforge.ai/v1/verdicts" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"content_idea": "Your idea", "platform": "youtube"}'
```

### Response Format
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
    "hooks": ["Hook 1", "Hook 2", "Hook 3"],
    "structure": {...},
    "posting_time": "6-8 PM IST",
    "tone": "Warm, nostalgic"
  },
  "explanation": {...},
  "timestamp": "2024-01-15T14:30:00Z"
}
```

## 🧪 Testing

### Run Tests
```bash
# Frontend tests
cd frontend
npm test

# Backend tests
cd backend
pytest

# Integration tests
npm run test:e2e
```

### Test Coverage
- Unit Tests: 80%+ coverage
- Integration Tests: Core API flows
- Property-Based Tests: Scoring algorithm validation

## 📦 Deployment

### Production Deployment
```bash
# Deploy to AWS
npm run deploy:prod

# Deploy frontend only
npm run deploy:frontend

# Deploy backend only
npm run deploy:backend
```

### Environment Variables
```bash
# AWS Configuration
AWS_REGION=ap-south-1
AWS_ACCESS_KEY_ID=your_key
AWS_SECRET_ACCESS_KEY=your_secret

# AI Services
BEDROCK_MODEL_ID=anthropic.claude-3-5-sonnet-20241022-v2:0
OPENAI_API_KEY=your_openai_key

# External APIs
YOUTUBE_API_KEY=your_youtube_key
GOOGLE_TRENDS_API_KEY=your_trends_key

# Database
DYNAMODB_VERDICTS_TABLE=mediaforge-verdicts
OPENSEARCH_DOMAIN=mediaforge-search
```

## 🤝 Contributing

We welcome contributions! Please see our [Contributing Guide](CONTRIBUTING.md) for details.

### Development Workflow
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Code Standards
- TypeScript for frontend
- Python 3.11+ for backend
- Follow ESLint and Prettier configurations
- Write tests for new features
- Update documentation

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- **Anthropic** for Claude 3.5 Sonnet model
- **AWS** for cloud infrastructure and AI services
- **OpenAI** for embedding models
- **Our Beta Testers** for valuable feedback and insights

## 📞 Contact & Support

- **Website**: [mediaforge.ai](https://mediaforge.ai)
- **Documentation**: [docs.mediaforge.ai](https://docs.mediaforge.ai)
- **Support**: support@mediaforge.ai
- **Twitter**: [@mediaforge](https://twitter.com/mediaforge)
- **Discord**: [Join our community](https://discord.gg/mediaforge)

## 🗺️ Roadmap

### Phase 1: MVP (Current)
- [x] Core verdict engine
- [x] Basic scoring algorithm
- [x] Hindi and Tamil support
- [ ] YouTube integration
- [ ] Web interface

### Phase 2: Expansion (Q2 2024)
- [ ] All 6 Indian languages
- [ ] Instagram and LinkedIn integration
- [ ] Team collaboration features
- [ ] Mobile app

### Phase 3: Scale (Q3 2024)
- [ ] Enterprise features
- [ ] Advanced analytics
- [ ] API access program
- [ ] International expansion

---

<div align="center">

**⭐ Star this repo if it helped you!**

Made with ❤️ for Bharat's creators

</div> 
