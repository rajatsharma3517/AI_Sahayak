# AI Sahayak - Design Document

## 1. System Architecture

### 1.1 High-Level Architecture

```
┌─────────────────┐
│   Mobile App    │
│  (React Native) │
└────────┬────────┘
         │ HTTPS
         ▼
┌─────────────────────────────────────────┐
│        Amazon API Gateway               │
│  (REST API + WebSocket for streaming)   │
└────────┬────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────┐
│          AWS Lambda Functions           │
│  ┌──────────────────────────────────┐   │
│  │  Voice Processing Handler        │   │
│  │  Eligibility Check Handler       │   │
│  │  Scheme Query Handler            │   │
│  │  User Profile Handler            │   │
│  └──────────────────────────────────┘   │
└─────┬───────────────────────────────────┘
      │
      ├──────────────────┬──────────────────┬──────────────────┐
      ▼                  ▼                  ▼                  ▼
┌──────────┐      ┌──────────┐      ┌──────────┐      ┌──────────┐
│ Amazon   │      │ Amazon   │      │ Amazon   │      │ Amazon   │
│Transcribe│      │Translate │      │ Bedrock  │      │  Polly   │
│          │      │          │      │(Claude 3)│      │          │
└──────────┘      └──────────┘      └──────────┘      └──────────┘
      │
      ▼
┌─────────────────────────────────────────┐
│         Data Layer                      │
│  ┌──────────────┐    ┌──────────────┐   │
│  │  DynamoDB    │    │   Amazon S3  │   │
│  │  - Schemes   │    │  - Documents │   │
│  │  - Users     │    │  - Audio     │   │
│  │  - Sessions  │    │              │   │
│  └──────────────┘    └──────────────┘   │
└─────────────────────────────────────────┘
```

### 1.2 Component Architecture

#### Frontend Layer
- **Mobile Application**: React Native for cross-platform support
- **Voice Interface**: Native audio recording and playback
- **Offline Cache**: Local storage for frequently accessed schemes

#### API Layer
- **API Gateway**: RESTful endpoints and WebSocket for real-time streaming
- **Authentication**: JWT-based token authentication
- **Rate Limiting**: Throttling to prevent abuse

#### Business Logic Layer
- **Lambda Functions**: Serverless compute for each major function
- **State Management**: Step Functions for complex workflows
- **Caching**: ElastiCache for frequently accessed data

#### AI/ML Layer
- **Speech Processing Pipeline**: Transcribe → Translate → Bedrock → Polly
- **Intent Recognition**: Claude 3 for understanding user queries
- **Eligibility Engine**: Rule-based system powered by Bedrock

#### Data Layer
- **DynamoDB Tables**: NoSQL for flexible schema
- **S3 Buckets**: Object storage for documents and media
- **CloudFront**: CDN for fast content delivery

## 2. Detailed Component Design

### 2.1 Voice Processing Flow

```
User speaks → Mobile App records audio → API Gateway
                                            ↓
                                    Lambda: processVoice
                                            ↓
                                    Amazon Transcribe
                                    (Regional language → Text)
                                            ↓
                                    Amazon Translate
                                    (Regional → English for processing)
                                            ↓
                                    Amazon Bedrock (Claude 3)
                                    (Intent + Entity extraction)
                                            ↓
                                    Business Logic Processing
                                            ↓
                                    Amazon Translate
                                    (English → Regional language)
                                            ↓
                                    Amazon Polly
                                    (Text → Speech)
                                            ↓
                                    Return audio URL to app
```

### 2.2 Lambda Functions

#### 2.2.1 Voice Processing Handler
```javascript
// Pseudo-code structure
async function processVoiceHandler(event) {
  const audioData = event.audioData;
  const language = event.language;
  const userId = event.userId;
  
  // Step 1: Transcribe
  const transcribedText = await transcribe(audioData, language);
  
  // Step 2: Translate to English
  const englishText = await translate(transcribedText, language, 'en');
  
  // Step 3: Process with Bedrock
  const intent = await analyzeIntent(englishText, userId);
  
  // Step 4: Route to appropriate handler
  const response = await routeToHandler(intent);
  
  // Step 5: Translate response back
  const localizedResponse = await translate(response, 'en', language);
  
  // Step 6: Convert to speech
  const audioUrl = await synthesizeSpeech(localizedResponse, language);
  
  return {
    text: localizedResponse,
    audioUrl: audioUrl,
    intent: intent
  };
}
```

#### 2.2.2 Eligibility Check Handler
```javascript
async function checkEligibilityHandler(event) {
  const schemeId = event.schemeId;
  const userProfile = event.userProfile;
  
  // Fetch scheme criteria
  const scheme = await getScheme(schemeId);
  
  // Use Bedrock to evaluate eligibility
  const prompt = buildEligibilityPrompt(scheme, userProfile);
  const result = await invokeBedrockClaude(prompt);
  
  // Parse and structure response
  return {
    eligible: result.eligible,
    reasons: result.reasons,
    missingCriteria: result.missingCriteria,
    requiredDocuments: result.documents,
    alternativeSchemes: result.alternatives
  };
}
```

#### 2.2.3 Scheme Query Handler
```javascript
async function querySchemeHandler(event) {
  const query = event.query;
  const userContext = event.userContext;
  
  // Use Bedrock for semantic search
  const relevantSchemes = await semanticSchemeSearch(query, userContext);
  
  // Rank by relevance and eligibility likelihood
  const rankedSchemes = await rankSchemes(relevantSchemes, userContext);
  
  return {
    schemes: rankedSchemes,
    totalCount: rankedSchemes.length
  };
}
```

#### 2.2.4 User Profile Handler
```javascript
async function manageProfileHandler(event) {
  const action = event.action; // create, update, get
  const userId = event.userId;
  const profileData = event.profileData;
  
  switch(action) {
    case 'create':
      return await createUserProfile(userId, profileData);
    case 'update':
      return await updateUserProfile(userId, profileData);
    case 'get':
      return await getUserProfile(userId);
  }
}
```

### 2.3 DynamoDB Schema Design

#### Table 1: Schemes
```json
{
  "TableName": "Schemes",
  "KeySchema": [
    { "AttributeName": "schemeId", "KeyType": "HASH" },
    { "AttributeName": "state", "KeyType": "RANGE" }
  ],
  "Attributes": {
    "schemeId": "String (UUID)",
    "state": "String (ALL for central, state code for state schemes)",
    "schemeName": "Map (language → name)",
    "category": "String (agriculture, health, pension, etc.)",
    "description": "Map (language → description)",
    "eligibilityCriteria": {
      "age": { "min": "Number", "max": "Number" },
      "income": { "max": "Number" },
      "landHolding": { "max": "Number" },
      "gender": "String",
      "caste": "List",
      "occupation": "List"
    },
    "requiredDocuments": "List",
    "benefits": "Map",
    "applicationProcess": "Map (language → steps)",
    "officialLink": "String",
    "contactInfo": "Map",
    "lastUpdated": "String (ISO date)",
    "isActive": "Boolean"
  },
  "GSI": [
    {
      "IndexName": "CategoryIndex",
      "KeySchema": [
        { "AttributeName": "category", "KeyType": "HASH" },
        { "AttributeName": "state", "KeyType": "RANGE" }
      ]
    }
  ]
}
```

#### Table 2: Users
```json
{
  "TableName": "Users",
  "KeySchema": [
    { "AttributeName": "userId", "KeyType": "HASH" }
  ],
  "Attributes": {
    "userId": "String (UUID)",
    "phoneNumber": "String (hashed)",
    "preferredLanguage": "String",
    "profile": {
      "age": "Number",
      "state": "String",
      "district": "String",
      "occupation": "String",
      "incomeRange": "String",
      "landHolding": "Number",
      "gender": "String",
      "category": "String"
    },
    "savedSchemes": "List",
    "interactionCount": "Number",
    "createdAt": "String (ISO date)",
    "lastActive": "String (ISO date)"
  }
}
```

#### Table 3: Sessions
```json
{
  "TableName": "Sessions",
  "KeySchema": [
    { "AttributeName": "sessionId", "KeyType": "HASH" }
  ],
  "Attributes": {
    "sessionId": "String (UUID)",
    "userId": "String",
    "startTime": "String (ISO date)",
    "endTime": "String (ISO date)",
    "interactions": [
      {
        "timestamp": "String",
        "userQuery": "String",
        "intent": "String",
        "response": "String",
        "language": "String"
      }
    ],
    "schemesQueried": "List",
    "eligibilityChecks": "List"
  },
  "TTL": "30 days"
}
```

### 2.4 Amazon Bedrock Integration

#### Prompt Engineering for Claude 3

```python
# Eligibility Check Prompt Template
ELIGIBILITY_PROMPT = """
You are an AI assistant helping Indian citizens understand government welfare schemes.

Scheme Details:
Name: {scheme_name}
Category: {category}
Eligibility Criteria:
{criteria}

User Profile:
Age: {age}
Income: {income}
State: {state}
Occupation: {occupation}
Land Holding: {land_holding}
Gender: {gender}
Category: {caste_category}

Task: Determine if the user is eligible for this scheme. Provide:
1. Eligibility status (Yes/No)
2. Clear reasons in simple language
3. Missing criteria if not eligible
4. Required documents list
5. Alternative schemes if not eligible

Respond in JSON format:
{
  "eligible": boolean,
  "reasons": ["reason1", "reason2"],
  "missingCriteria": ["criteria1"],
  "documents": ["doc1", "doc2"],
  "alternatives": ["scheme1", "scheme2"]
}
"""

# Intent Recognition Prompt
INTENT_PROMPT = """
You are analyzing a user query about government schemes in India.

User Query: {query}
User Context: {context}

Identify:
1. Intent (search_scheme, check_eligibility, get_documents, application_help, general_query)
2. Entities (scheme_name, category, location, etc.)
3. Required information to fulfill the request

Respond in JSON format:
{
  "intent": "string",
  "entities": {},
  "confidence": float,
  "missingInfo": []
}
"""
```

### 2.5 Mobile App Design

#### Screen Flow
```
Splash Screen
    ↓
Language Selection (First time only)
    ↓
Home Screen
    ├── Voice Button (Primary CTA)
    ├── Browse Schemes
    ├── My Profile
    └── Saved Schemes
    
Voice Interaction Screen
    ├── Listening indicator
    ├── Transcribed text display
    ├── AI response (text + audio)
    └── Follow-up options

Scheme Details Screen
    ├── Scheme name
    ├── Eligibility status
    ├── Required documents
    ├── Application steps
    └── Save/Share options
```

#### Key UI Components
```javascript
// Voice Button Component
<VoiceButton
  onPress={startRecording}
  onRelease={stopRecording}
  isListening={isListening}
  isProcessing={isProcessing}
/>

// Response Display Component
<ResponseCard
  text={responseText}
  audioUrl={audioUrl}
  onPlayAudio={playAudio}
  onRepeat={repeatQuery}
/>

// Scheme Card Component
<SchemeCard
  scheme={schemeData}
  eligibilityStatus={status}
  onCheckEligibility={checkEligibility}
  onViewDetails={viewDetails}
/>
```

## 3. AI/ML Pipeline Design

### 3.1 Speech-to-Text (Amazon Transcribe)

```javascript
const transcribeConfig = {
  LanguageCode: languageCode, // hi-IN, bn-IN, te-IN, etc.
  MediaFormat: 'wav',
  MediaSampleRateHertz: 16000,
  Settings: {
    ShowSpeakerLabels: false,
    MaxSpeakerLabels: 1,
    VocabularyName: 'GovernmentSchemeVocabulary' // Custom vocabulary
  }
};
```

**Custom Vocabulary**: Include scheme names, government terms, regional variations

### 3.2 Translation (Amazon Translate)

```javascript
const translateConfig = {
  SourceLanguageCode: sourceLanguage,
  TargetLanguageCode: targetLanguage,
  Text: inputText,
  TerminologyNames: ['GovernmentTerms'] // Custom terminology
};
```

**Custom Terminology**: Preserve scheme names, technical terms, proper nouns

### 3.3 LLM Processing (Amazon Bedrock - Claude 3)

```javascript
const bedrockConfig = {
  modelId: 'anthropic.claude-3-sonnet-20240229-v1:0',
  contentType: 'application/json',
  accept: 'application/json',
  body: JSON.stringify({
    anthropic_version: 'bedrock-2023-05-31',
    max_tokens: 1000,
    temperature: 0.3, // Lower for consistent eligibility checks
    messages: [
      {
        role: 'user',
        content: prompt
      }
    ]
  })
};
```

### 3.4 Text-to-Speech (Amazon Polly)

```javascript
const pollyConfig = {
  Engine: 'neural',
  LanguageCode: languageCode,
  VoiceId: getVoiceForLanguage(languageCode),
  OutputFormat: 'mp3',
  Text: responseText,
  TextType: 'text'
};

// Voice mapping
const voiceMapping = {
  'hi-IN': 'Kajal',
  'ta-IN': 'Kajal',
  'te-IN': 'Kajal',
  // Add more language-voice mappings
};
```

## 4. Security Design

### 4.1 Authentication & Authorization
- JWT tokens for API authentication
- Phone number-based OTP for user verification
- IAM roles with least privilege principle
- API Gateway authorizers

### 4.2 Data Protection
- Encryption at rest (DynamoDB, S3)
- Encryption in transit (TLS 1.3)
- PII data hashing (phone numbers)
- Data retention policies (30-day session TTL)

### 4.3 API Security
- Rate limiting (100 requests/minute per user)
- Input validation and sanitization
- CORS configuration
- WAF rules for common attacks

## 5. Performance Optimization

### 5.1 Caching Strategy
- CloudFront for static content
- ElastiCache for scheme data (1-hour TTL)
- Client-side caching for user profile
- Pre-generated audio for common responses

### 5.2 Lambda Optimization
- Provisioned concurrency for critical functions
- Memory allocation: 512MB-1024MB
- Timeout: 30 seconds max
- Connection pooling for DynamoDB

### 5.3 Audio Optimization
- 16kHz sample rate for voice input
- Opus codec for compression
- Streaming for long responses
- Adaptive bitrate based on network

## 6. Monitoring & Logging

### 6.1 CloudWatch Metrics
- API Gateway request count and latency
- Lambda invocation count, duration, errors
- DynamoDB read/write capacity
- Transcribe/Translate/Bedrock/Polly usage

### 6.2 Custom Metrics
- User engagement (sessions per day)
- Query success rate
- Average response time
- Language distribution
- Popular schemes

### 6.3 Logging Strategy
```javascript
const logStructure = {
  timestamp: 'ISO string',
  userId: 'string',
  sessionId: 'string',
  action: 'string',
  language: 'string',
  duration: 'number',
  success: 'boolean',
  errorMessage: 'string (if applicable)'
};
```

## 7. Deployment Architecture

### 7.1 Environment Strategy
- **Dev**: Development and testing
- **Staging**: Pre-production validation
- **Production**: Live environment

### 7.2 CI/CD Pipeline
```
Code Commit → GitHub
    ↓
GitHub Actions
    ↓
Build & Test
    ↓
AWS CodeBuild
    ↓
Deploy to Dev
    ↓
Integration Tests
    ↓
Deploy to Staging
    ↓
Manual Approval
    ↓
Deploy to Production
```

### 7.3 Infrastructure as Code
- AWS CDK or Terraform for infrastructure
- Version-controlled configurations
- Automated rollback on failure

## 8. Cost Optimization

### 8.1 Estimated Monthly Costs (10,000 users)
- **Lambda**: $50 (1M requests)
- **DynamoDB**: $25 (On-demand pricing)
- **Transcribe**: $200 (20,000 minutes)
- **Translate**: $150 (3M characters)
- **Bedrock**: $300 (Claude 3 Sonnet)
- **Polly**: $80 (2M characters)
- **S3 + CloudFront**: $30
- **API Gateway**: $35
- **Total**: ~$870/month (~₹0.87 per user)

### 8.2 Cost Reduction Strategies
- Cache frequently accessed schemes
- Batch translation requests
- Use Polly SSML for efficient synthesis
- Implement request deduplication
- Reserved capacity for predictable workloads

## 9. Disaster Recovery

### 9.1 Backup Strategy
- DynamoDB point-in-time recovery (enabled)
- S3 versioning for documents
- Cross-region replication for critical data
- Daily automated backups

### 9.2 Recovery Procedures
- RTO (Recovery Time Objective): 1 hour
- RPO (Recovery Point Objective): 15 minutes
- Automated failover for Lambda
- Multi-AZ deployment

## 10. Future Enhancements

### Phase 2
- WhatsApp integration
- SMS-based interaction
- Document upload and OCR
- Application status tracking

### Phase 3
- Video guidance in sign language
- Offline mobile app
- Direct application submission
- Integration with DigiLocker

### Phase 4
- Predictive scheme recommendations
- Community forums
- Success story sharing
- Gamification for engagement
