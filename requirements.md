# TrustLens AI - Requirements Document

**Project Name:** TrustLens AI  
**Track:** Student Track – AI for Communities, Access & Public Impact  
**Date:** January 30, 2026

## Problem Overview

Local service ecosystems in India face significant trust transparency challenges that impact community safety and decision-making:

- **Fake Review Proliferation**: Online platforms are flooded with manipulated reviews, making it difficult to assess genuine service quality
- **Word-of-Mouth Dependency**: Communities rely heavily on informal networks for service recommendations, limiting access for newcomers and creating information silos
- **Lack of Explainability**: Existing rating systems provide numerical scores without clear reasoning, leaving users unable to understand why a service received a particular rating
- **Information Asymmetry**: Service seekers, particularly students and migrant workers, lack reliable mechanisms to evaluate local providers before engagement

These issues create barriers to safe service access and perpetuate information inequality within communities.

## Objectives

TrustLens AI aims to address trust transparency through the following objectives:

1. **Trust Score Generation**: Convert unstructured community feedback into quantifiable, reliable trust metrics
2. **Explainable AI Implementation**: Provide clear, understandable explanations for trust assessments in plain language
3. **Community Empowerment**: Enable informed decision-making for service selection through transparent insights
4. **Feedback Quality Assurance**: Detect and filter fake or low-quality feedback to maintain system integrity
5. **Accessibility Enhancement**: Support both text and voice input to accommodate diverse user preferences and literacy levels

## Target Users

### Primary Users
- **Citizens**: Local residents seeking reliable service providers for daily needs
- **Students**: University and college students new to local areas requiring trustworthy services
- **Migrant Workers**: Individuals relocating for work who lack established local networks
- **First-time Service Users**: People accessing specific service categories for the first time

### Secondary Users
- **Service Providers**: Local businesses seeking to understand community perception
- **Community Organizations**: Groups working to improve local service quality

## Functional Requirements

### Core System Functions

#### FR1: Feedback Input Processing
- System shall accept user feedback in text format
- System shall accept user feedback in voice format with speech-to-text conversion
- System shall support multiple Indian languages for voice input
- System shall validate and sanitize all input data

#### FR2: Data Cleaning and Normalization
- System shall clean raw feedback data by removing irrelevant content
- System shall normalize text data for consistent processing
- System shall handle spelling errors and colloquial language variations
- System shall extract structured information from unstructured feedback

#### FR3: Trust Signal Extraction
- System shall identify and extract trust-related signals including:
  - Pricing honesty and transparency
  - Safety and security aspects
  - Service quality indicators
  - Reliability and consistency metrics
- System shall categorize feedback sentiment and context
- System shall weight different trust signals based on relevance

#### FR4: Fake Feedback Detection
- System shall implement AI-based detection for fake or manipulated reviews
- System shall identify patterns indicating coordinated inauthentic behavior
- System shall flag low-quality feedback lacking substantive information
- System shall maintain a confidence score for feedback authenticity

#### FR5: Trust Score Calculation
- System shall generate numerical trust scores on a standardized scale (0-100)
- System shall aggregate multiple feedback sources for comprehensive scoring
- System shall update scores dynamically as new feedback is received
- System shall maintain historical score trends

#### FR6: Explainable Output Generation
- System shall provide plain-language explanations for trust scores
- System shall highlight key factors contributing to the final score
- System shall present explanations in user's preferred language
- System shall offer different explanation depths based on user needs

## Non-Functional Requirements

### NFR1: Usability
- System interface shall be intuitive for users with varying technical literacy
- Voice input shall have response time under 3 seconds for feedback submission
- System shall provide clear visual indicators for trust score confidence levels
- Mobile-responsive design shall accommodate smartphone usage patterns

### NFR2: Transparency
- System shall disclose AI decision-making processes in accessible language
- System shall provide visibility into data sources used for scoring
- System shall maintain audit trails for trust score calculations
- System shall clearly communicate system limitations and confidence levels

### NFR3: Scalability (Prototype Level)
- System shall handle concurrent feedback from up to 100 users
- System shall process up to 1,000 feedback entries per service provider
- System shall maintain response times under 5 seconds for score generation
- System shall support up to 50 service categories in initial deployment

### NFR4: Responsiveness
- Web interface shall load within 2 seconds on standard mobile connections
- Trust score updates shall reflect within 10 seconds of new feedback submission
- System shall provide real-time feedback on input validation
- Voice processing shall provide immediate confirmation of successful submission

## Assumptions & Constraints

### Assumptions
- Users will provide honest feedback when using the system
- Internet connectivity is available for voice processing and real-time updates
- Service providers operate within legal frameworks
- Community members are willing to share experiences for collective benefit

### Constraints
- **Prototype Scope**: Initial version focuses on core functionality demonstration rather than production deployment
- **Limited Service Categories**: System will initially support 5-10 service categories (food delivery, transportation, home services, healthcare, education)
- **Geographic Limitation**: Prototype will target specific urban areas for focused testing
- **AI Inference Limitation**: System provides AI-assisted insights, not legal advice or professional recommendations
- **Data Privacy**: System must comply with applicable data protection regulations
- **Resource Constraints**: Development limited to hackathon timeframe and available computational resources

## Success Criteria

### Technical Success Metrics
- **Trust Score Accuracy**: System generates meaningful trust scores that correlate with user expectations in 80% of test cases
- **Explainability Quality**: Users can understand score reasoning in plain language explanations
- **AI Integration**: System demonstrates meaningful AI usage beyond simple rule-based logic
- **Fake Detection Effectiveness**: System successfully identifies and filters obvious fake feedback with 70% accuracy

### User Experience Success Metrics
- **Feedback Submission**: Users can successfully submit feedback through both text and voice interfaces
- **Score Comprehension**: Users understand trust scores and explanations without additional clarification
- **Decision Support**: Users report increased confidence in service selection based on system insights

### Community Impact Success Metrics
- **Adoption Potential**: Demonstration shows clear value proposition for community adoption
- **Trust Enhancement**: System contributes to improved transparency in local service ecosystems
- **Accessibility Improvement**: Voice input successfully accommodates users with varying literacy levels

---

*This requirements document serves as the foundation for TrustLens AI development during the hackathon. All requirements are subject to refinement based on technical feasibility and user feedback during the development process.*