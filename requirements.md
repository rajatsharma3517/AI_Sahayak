# AI Sahayak - Requirements Document

## 1. Project Overview

AI Sahayak is a voice-first, multilingual AI companion designed to help rural and economically disadvantaged citizens in India access government welfare schemes without language barriers or dependency on middlemen.

## 2. Problem Statement

- **Information Gap**: Hundreds of welfare schemes exist but citizens cannot access them due to language barriers and complexity
- **Language Barrier**: Official portals use English or formal Hindi, inaccessible to rural populations
- **Complexity**: Eligibility determination requires reading lengthy PDFs and understanding complex criteria
- **Middlemen Dependency**: Citizens pay agents to fill forms and check eligibility due to system complexity

## 3. Target Users

### Primary Users
- Rural farmers and agricultural workers
- Daily wage laborers
- Elderly citizens seeking pension schemes
- Women seeking welfare benefits
- Low-income families in villages and small towns

### User Characteristics
- Limited or no English literacy
- Comfortable with regional languages and dialects
- Limited smartphone experience
- Access to 2G/3G networks primarily
- Low digital literacy

## 4. Functional Requirements

### 4.1 Voice Interaction
- **FR-1.1**: System shall accept voice input in multiple Indian languages and dialects
- **FR-1.2**: System shall provide voice output responses in the user's chosen language
- **FR-1.3**: System shall support tap-to-speak interface requiring minimal user interaction
- **FR-1.4**: System shall handle background noise typical in rural environments

### 4.2 Language Support
- **FR-2.1**: System shall support minimum 10 Indian languages (Hindi, Bengali, Telugu, Marathi, Tamil, Gujarati, Urdu, Kannada, Odia, Malayalam)
- **FR-2.2**: System shall handle regional dialects and variations
- **FR-2.3**: System shall allow users to switch languages mid-conversation

### 4.3 Scheme Information
- **FR-3.1**: System shall maintain updated database of central and state government schemes
- **FR-3.2**: System shall provide scheme details including:
  - Scheme name and purpose
  - Eligibility criteria
  - Required documents
  - Application process
  - Benefits provided
  - Contact information
- **FR-3.3**: System shall support queries about schemes by category (agriculture, health, education, pension, housing, etc.)

### 4.4 Eligibility Assessment
- **FR-4.1**: System shall check user eligibility based on:
  - Age
  - Income level
  - Land holding
  - Caste/category
  - Gender
  - Occupation
  - Family size
  - Geographic location (state/district)
- **FR-4.2**: System shall provide instant eligibility results
- **FR-4.3**: System shall explain why user is eligible or ineligible
- **FR-4.4**: System shall suggest alternative schemes if user is ineligible

### 4.5 Document Guidance
- **FR-5.1**: System shall list required documents in simple language
- **FR-5.2**: System shall explain how to obtain missing documents
- **FR-5.3**: System shall provide document checklist for application

### 4.6 Application Assistance
- **FR-6.1**: System shall guide users through application process step-by-step
- **FR-6.2**: System shall provide information on where to submit applications
- **FR-6.3**: System shall explain application timelines and processing duration

### 4.7 User Profile Management
- **FR-7.1**: System shall allow users to save their profile information
- **FR-7.2**: System shall use saved profile for faster eligibility checks
- **FR-7.3**: System shall maintain user privacy and data security

## 5. Non-Functional Requirements

### 5.1 Performance
- **NFR-1.1**: Voice transcription shall complete within 2 seconds
- **NFR-1.2**: Eligibility check shall return results within 3 seconds
- **NFR-1.3**: End-to-end response time shall not exceed 8 seconds
- **NFR-1.4**: System shall support 10,000 concurrent users

### 5.2 Availability
- **NFR-2.1**: System shall maintain 99.5% uptime
- **NFR-2.2**: System shall be accessible 24/7
- **NFR-2.3**: System shall handle AWS service outages gracefully

### 5.3 Scalability
- **NFR-3.1**: System shall scale automatically based on demand
- **NFR-3.2**: System shall handle seasonal spikes (scheme announcement periods)
- **NFR-3.3**: Architecture shall support expansion to 1 million users

### 5.4 Network Compatibility
- **NFR-4.1**: System shall work on 2G/3G networks
- **NFR-4.2**: Voice data shall be optimized for low bandwidth (< 50 kbps)
- **NFR-4.3**: System shall handle intermittent connectivity
- **NFR-4.4**: System shall provide offline fallback for critical information

### 5.5 Cost Efficiency
- **NFR-5.1**: System shall use serverless architecture to minimize costs
- **NFR-5.2**: Per-user cost shall not exceed ₹2 per month
- **NFR-5.3**: System shall optimize AWS service usage

### 5.6 Security
- **NFR-6.1**: System shall encrypt all data in transit and at rest
- **NFR-6.2**: System shall comply with Indian data protection regulations
- **NFR-6.3**: System shall not store sensitive personal information unnecessarily
- **NFR-6.4**: System shall implement authentication for profile access

### 5.7 Usability
- **NFR-7.1**: Interface shall require maximum 2 taps to start voice interaction
- **NFR-7.2**: System shall use simple, conversational language
- **NFR-7.3**: System shall provide audio feedback for all actions
- **NFR-7.4**: System shall work on devices with minimum 1GB RAM

### 5.8 Maintainability
- **NFR-8.1**: Scheme database shall be updatable without system downtime
- **NFR-8.2**: System shall log all interactions for improvement
- **NFR-8.3**: System shall provide admin dashboard for monitoring

## 6. AWS Technology Stack

### 6.1 Core Services
- **Amazon Transcribe**: Speech-to-text conversion for regional languages
- **Amazon Translate**: Multi-language translation
- **Amazon Bedrock (Claude 3)**: LLM for natural language understanding and eligibility analysis
- **Amazon Polly**: Text-to-speech conversion for voice responses
- **AWS Lambda**: Serverless compute for backend logic
- **Amazon DynamoDB**: NoSQL database for scheme data and user profiles
- **Amazon S3**: Storage for scheme documents and audio files
- **Amazon API Gateway**: RESTful API endpoints for mobile app

### 6.2 Supporting Services
- **Amazon CloudWatch**: Monitoring and logging
- **AWS IAM**: Access control and security
- **Amazon CloudFront**: Content delivery for low latency
- **AWS Secrets Manager**: Secure credential storage

## 7. Data Requirements

### 7.1 Scheme Database
- Scheme metadata (name, description, category, state/central)
- Eligibility criteria (structured format)
- Required documents list
- Application process details
- Benefit amounts and timelines
- Official links and contact information

### 7.2 User Data
- Basic profile (age, location, occupation, income bracket)
- Language preference
- Interaction history
- Saved schemes

### 7.3 Analytics Data
- Query patterns
- Popular schemes
- User demographics
- Success rates
- Drop-off points

## 8. Integration Requirements

- **INT-1**: Integration with government scheme portals for real-time updates
- **INT-2**: SMS gateway for sending application links and reminders
- **INT-3**: WhatsApp Business API for alternative access channel
- **INT-4**: Payment gateway for application fees (if applicable)

## 9. Compliance Requirements

- **COMP-1**: Compliance with IT Act 2000
- **COMP-2**: Adherence to Digital India guidelines
- **COMP-3**: Accessibility standards for persons with disabilities
- **COMP-4**: Data localization requirements

## 10. Success Metrics

- Number of active users
- Successful eligibility checks performed
- Applications submitted through guidance
- User satisfaction score
- Reduction in middlemen dependency
- Language coverage and usage
- Average response time
- Cost per interaction

## 11. Out of Scope (Phase 1)

- Direct application submission through the app
- Document upload and verification
- Application status tracking
- Payment processing
- Video-based guidance
- Offline mobile app
