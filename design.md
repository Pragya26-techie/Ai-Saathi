# Design Document: AI Saathi – Vernacular AI Student Opportunity Navigator

## Overview

AI Saathi is a cloud-native, mobile-first platform designed to provide vernacular AI-powered educational opportunity navigation for Indian students. The system employs a microservices architecture with offline-first mobile clients, multilingual NLP capabilities, and intelligent recommendation engines to deliver personalized scholarship discovery, exam guidance, and career planning.

### Design Principles

1. **Mobile-First, Offline-Capable**: Core features work offline with background sync
2. **Vernacular-Native**: All features designed for multilingual interaction from the ground up
3. **Low-Bandwidth Optimized**: Efficient data transfer for 2G/3G networks
4. **Privacy-Preserving**: Minimal data collection with strong encryption
5. **Scalable and Resilient**: Horizontally scalable microservices with graceful degradation
6. **AI-Augmented**: Machine learning enhances but doesn't replace deterministic logic

## Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        Client Layer                              │
├──────────────────┬──────────────────┬──────────────────────────┤
│  Web App         │  Android App     │  iOS App                  │
│  (React/Next.js) │  (Kotlin)        │  (Swift)                  │
│  Progressive Web │  Offline-First   │  Offline-First            │
└──────────────────┴──────────────────┴──────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│                     API Gateway Layer                            │
│  - Authentication & Authorization                                │
│  - Rate Limiting & Throttling                                    │
│  - Request Routing                                               │
│  - Response Caching                                              │
└─────────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│                   Microservices Layer                            │
├──────────────┬──────────────┬──────────────┬───────────────────┤
│ User Service │ Opportunity  │ Recommendation│ Chat Service      │
│              │ Service      │ Service       │                   │
├──────────────┼──────────────┼──────────────┼───────────────────┤
│ Notification │ Content      │ Analytics     │ Document Service  │
│ Service      │ Service      │ Service       │                   │
└──────────────┴──────────────┴──────────────┴───────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│                      Data Layer                                  │
├──────────────┬──────────────┬──────────────┬───────────────────┤
│ PostgreSQL   │ MongoDB      │ Redis Cache  │ S3 Object Storage │
│ (Relational) │ (Documents)  │ (Sessions)   │ (Files)           │
└──────────────┴──────────────┴──────────────┴───────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│                    AI/ML Layer                                   │
├──────────────┬──────────────┬──────────────────────────────────┤
│ NLP Engine   │ Recommendation│ Content Moderation               │
│ (Multilingual│ Engine        │ Engine                           │
│  Transformers)│ (Collaborative│                                 │
│              │  Filtering)   │                                  │
└──────────────┴──────────────┴──────────────────────────────────┘
```

### Technology Stack

**Frontend:**
- Web: React 18 with Next.js 14 (SSR/SSG for SEO)
- Mobile: Native apps (Kotlin for Android, Swift for iOS)
- State Management: Redux Toolkit with RTK Query
- Offline Storage: IndexedDB (web), SQLite (mobile)
- UI Framework: Material-UI with custom theming for Indian aesthetics

**Backend:**
- API Gateway: Kong or AWS API Gateway
- Microservices: Node.js with Express (for I/O-bound services), Python with FastAPI (for ML services)
- Authentication: JWT with refresh tokens, OAuth 2.0
- Message Queue: RabbitMQ or AWS SQS for async processing
- Service Mesh: Istio for service-to-service communication

**Data Storage:**
- Primary Database: PostgreSQL 15 (user profiles, opportunities)
- Document Store: MongoDB (chat logs, analytics events)
- Cache: Redis 7 (session management, frequently accessed data)
- Object Storage: AWS S3 or MinIO (documents, images)
- Search Engine: Elasticsearch for full-text search

**AI/ML:**
- NLP: Hugging Face Transformers (IndicBERT, mBERT for multilingual)
- Recommendation: Python with scikit-learn, TensorFlow
- Model Serving: TensorFlow Serving or TorchServe
- Training Pipeline: Apache Airflow for orchestration

**Infrastructure:**
- Cloud Provider: AWS or Google Cloud Platform
- Container Orchestration: Kubernetes
- CI/CD: GitHub Actions or GitLab CI
- Monitoring: Prometheus + Grafana, ELK Stack
- CDN: CloudFront or Cloudflare for static assets


## Components and Interfaces

### 1. User Service

**Responsibilities:**
- User registration and authentication
- Profile management (academic, personal, socioeconomic data)
- User preferences and settings
- Session management

**Key Interfaces:**

```typescript
interface UserProfile {
  userId: string;
  personalInfo: {
    name: string;
    dateOfBirth: Date;
    gender: string;
    category: 'General' | 'SC' | 'ST' | 'OBC' | 'EWS';
    languagePreference: SupportedLanguage;
  };
  academicInfo: {
    currentClass: string;
    stream: string;
    board: string;
    marks: Record<string, number>;
    schoolName: string;
  };
  locationInfo: {
    state: string;
    district: string;
    pincode: string;
    areaType: 'Rural' | 'Urban' | 'Semi-Urban';
  };
  socioeconomicInfo: {
    familyIncome: 'Below 1L' | '1-3L' | '3-5L' | '5-8L' | 'Above 8L';
    parentEducation: string;
    isFirstGenLearner: boolean;
  };
  careerInterests: string[];
  createdAt: Date;
  updatedAt: Date;
}

interface AuthenticationRequest {
  phoneNumber: string;
  otp?: string;
}

interface AuthenticationResponse {
  accessToken: string;
  refreshToken: string;
  user: UserProfile;
}
```

**API Endpoints:**
- `POST /api/v1/auth/register` - Register new user
- `POST /api/v1/auth/login` - Login with phone/OTP
- `POST /api/v1/auth/refresh` - Refresh access token
- `GET /api/v1/users/:userId/profile` - Get user profile
- `PUT /api/v1/users/:userId/profile` - Update user profile
- `DELETE /api/v1/users/:userId` - Delete user account

### 2. Opportunity Service

**Responsibilities:**
- Manage scholarship, exam, and program data
- Search and filter opportunities
- Track opportunity deadlines
- Verify and update opportunity information

**Key Interfaces:**

```typescript
interface Opportunity {
  opportunityId: string;
  type: 'Scholarship' | 'Exam' | 'Course' | 'Program';
  title: Record<SupportedLanguage, string>;
  description: Record<SupportedLanguage, string>;
  provider: string;
  amount?: number;
  eligibility: {
    minClass: number;
    maxClass: number;
    streams?: string[];
    categories?: string[];
    states?: string[];
    genderRestriction?: 'Male' | 'Female' | 'Other';
    incomeLimit?: number;
    minMarks?: number;
  };
  applicationInfo: {
    startDate: Date;
    deadline: Date;
    applicationUrl: string;
    requiredDocuments: string[];
  };
  tags: string[];
  verificationStatus: 'Verified' | 'Pending' | 'Outdated';
  lastVerifiedAt: Date;
  createdAt: Date;
  updatedAt: Date;
}

interface OpportunitySearchRequest {
  query?: string;
  type?: string[];
  eligibilityFilter?: Partial<Opportunity['eligibility']>;
  deadlineRange?: { start: Date; end: Date };
  sortBy?: 'relevance' | 'deadline' | 'amount';
  page: number;
  limit: number;
}

interface OpportunitySearchResponse {
  opportunities: Opportunity[];
  total: number;
  page: number;
  hasMore: boolean;
}
```

**API Endpoints:**
- `GET /api/v1/opportunities` - Search opportunities
- `GET /api/v1/opportunities/:id` - Get opportunity details
- `POST /api/v1/opportunities` - Create opportunity (admin)
- `PUT /api/v1/opportunities/:id` - Update opportunity (admin)
- `GET /api/v1/opportunities/:id/eligibility/:userId` - Check user eligibility

### 3. Recommendation Service

**Responsibilities:**
- Generate personalized opportunity recommendations
- Track user interactions for model improvement
- A/B test recommendation algorithms
- Explain recommendation reasoning

**Key Interfaces:**

```typescript
interface RecommendationRequest {
  userId: string;
  context?: {
    currentPage?: string;
    recentActivity?: string[];
  };
  limit: number;
}

interface RecommendationResponse {
  recommendations: Array<{
    opportunity: Opportunity;
    score: number;
    reasoning: Record<SupportedLanguage, string>;
    matchedCriteria: string[];
  }>;
  generatedAt: Date;
}

interface FeedbackRequest {
  userId: string;
  opportunityId: string;
  action: 'view' | 'bookmark' | 'apply' | 'dismiss' | 'share';
  timestamp: Date;
}
```

**API Endpoints:**
- `GET /api/v1/recommendations/:userId` - Get personalized recommendations
- `POST /api/v1/recommendations/feedback` - Record user feedback
- `GET /api/v1/recommendations/:userId/explain/:opportunityId` - Explain recommendation

**Recommendation Algorithm:**

The system uses a hybrid recommendation approach:

1. **Content-Based Filtering:**
   - Match opportunity eligibility criteria with user profile
   - Calculate similarity score based on academic performance, location, category
   - Boost opportunities with approaching deadlines

2. **Collaborative Filtering:**
   - Find similar users based on profile clustering
   - Recommend opportunities that similar users engaged with
   - Use matrix factorization for scalability

3. **Hybrid Score Calculation:**
   ```
   final_score = (0.6 × content_score) + (0.3 × collaborative_score) + (0.1 × popularity_score)
   
   Adjustments:
   - Boost by 20% if deadline within 30 days
   - Boost by 15% if from user's state
   - Boost by 10% if matches career interests
   ```

### 4. Chat Service (Vernacular AI Assistant)

**Responsibilities:**
- Process natural language queries in 11 Indian languages
- Provide contextual responses based on user profile
- Maintain conversation context
- Route complex queries to human support

**Key Interfaces:**

```typescript
interface ChatMessage {
  messageId: string;
  sessionId: string;
  userId: string;
  role: 'user' | 'assistant' | 'system';
  content: string;
  language: SupportedLanguage;
  timestamp: Date;
  metadata?: {
    intent?: string;
    entities?: Record<string, any>;
    confidence?: number;
  };
}

interface ChatRequest {
  userId: string;
  sessionId?: string;
  message: string;
  language: SupportedLanguage;
}

interface ChatResponse {
  sessionId: string;
  message: string;
  suggestedActions?: Array<{
    label: string;
    action: string;
    data?: any;
  }>;
  relatedOpportunities?: Opportunity[];
}
```

**API Endpoints:**
- `POST /api/v1/chat/message` - Send chat message
- `GET /api/v1/chat/sessions/:userId` - Get user's chat sessions
- `GET /api/v1/chat/sessions/:sessionId/history` - Get conversation history

**NLP Pipeline:**

1. **Language Detection:** Identify input language (if not specified)
2. **Intent Classification:** Categorize query intent
   - scholarship_search
   - exam_information
   - career_guidance
   - application_help
   - general_query
3. **Entity Extraction:** Extract relevant entities
   - exam_name, scholarship_type, career_field, deadline, location
4. **Context Management:** Maintain conversation state
5. **Response Generation:** Generate contextual response
6. **Translation:** Translate response to user's language if needed

### 5. Notification Service

**Responsibilities:**
- Send deadline reminders
- Notify about new opportunities
- Deliver system announcements
- Support multiple channels (push, SMS, email)

**Key Interfaces:**

```typescript
interface Notification {
  notificationId: string;
  userId: string;
  type: 'deadline_reminder' | 'new_opportunity' | 'announcement' | 'milestone';
  priority: 'low' | 'medium' | 'high' | 'urgent';
  title: Record<SupportedLanguage, string>;
  body: Record<SupportedLanguage, string>;
  data?: any;
  channels: ('push' | 'sms' | 'email')[];
  scheduledFor: Date;
  sentAt?: Date;
  status: 'pending' | 'sent' | 'failed' | 'cancelled';
}

interface NotificationPreferences {
  userId: string;
  enablePush: boolean;
  enableSMS: boolean;
  enableEmail: boolean;
  deadlineReminders: {
    enabled: boolean;
    daysBeforeDeadline: number[];
  };
  newOpportunities: boolean;
  communityUpdates: boolean;
  quietHours?: {
    start: string; // HH:mm format
    end: string;
  };
}
```

**API Endpoints:**
- `GET /api/v1/notifications/:userId` - Get user notifications
- `PUT /api/v1/notifications/:notificationId/read` - Mark as read
- `GET /api/v1/notifications/:userId/preferences` - Get notification preferences
- `PUT /api/v1/notifications/:userId/preferences` - Update preferences

### 6. Content Service

**Responsibilities:**
- Manage exam information and study materials
- Provide career pathway data
- Store and serve success stories
- Handle content localization

**Key Interfaces:**

```typescript
interface ExamInfo {
  examId: string;
  name: Record<SupportedLanguage, string>;
  type: 'Engineering' | 'Medical' | 'Civil Services' | 'Banking' | 'State' | 'University';
  conductedBy: string;
  pattern: {
    sections: Array<{
      name: string;
      subjects: string[];
      marks: number;
      duration: number;
    }>;
    totalMarks: number;
    totalDuration: number;
  };
  syllabus: Record<SupportedLanguage, string>;
  importantDates: Array<{
    event: string;
    date: Date;
  }>;
  eligibility: {
    minAge?: number;
    maxAge?: number;
    minQualification: string;
    attempts?: number;
  };
  preparationResources: Array<{
    type: 'book' | 'website' | 'video' | 'app';
    title: string;
    url?: string;
    isFree: boolean;
  }>;
}

interface CareerPath {
  careerId: string;
  title: Record<SupportedLanguage, string>;
  description: Record<SupportedLanguage, string>;
  category: string;
  requiredEducation: string[];
  entranceExams: string[];
  averageDuration: number; // in years
  estimatedCost: {
    min: number;
    max: number;
  };
  roadmap: Array<{
    stage: string;
    description: string;
    duration: string;
    milestones: string[];
  }>;
  careerProspects: {
    averageSalary: { min: number; max: number };
    jobRoles: string[];
    topRecruiters: string[];
  };
}
```

**API Endpoints:**
- `GET /api/v1/exams` - List all exams
- `GET /api/v1/exams/:examId` - Get exam details
- `GET /api/v1/careers` - List career paths
- `GET /api/v1/careers/:careedId` - Get career details
- `GET /api/v1/careers/recommend/:userId` - Get recommended careers

### 7. Analytics Service

**Responsibilities:**
- Track user engagement metrics
- Generate student progress reports
- Provide platform health metrics
- Support A/B testing

**Key Interfaces:**

```typescript
interface AnalyticsEvent {
  eventId: string;
  userId: string;
  eventType: string;
  eventData: Record<string, any>;
  timestamp: Date;
  sessionId: string;
  platform: 'web' | 'android' | 'ios';
}

interface StudentAnalytics {
  userId: string;
  period: { start: Date; end: Date };
  metrics: {
    opportunitiesViewed: number;
    opportunitiesBookmarked: number;
    opportunitiesApplied: number;
    chatInteractions: number;
    timeSpent: number; // in minutes
    loginDays: number;
  };
  milestones: Array<{
    type: string;
    achievedAt: Date;
    description: string;
  }>;
}
```

**API Endpoints:**
- `POST /api/v1/analytics/events` - Track analytics event
- `GET /api/v1/analytics/users/:userId/dashboard` - Get user analytics dashboard
- `GET /api/v1/analytics/users/:userId/report` - Generate progress report

### 8. Document Service

**Responsibilities:**
- Handle document uploads (certificates, ID proofs)
- Scan for malware
- Generate thumbnails and previews
- Manage document lifecycle

**Key Interfaces:**

```typescript
interface Document {
  documentId: string;
  userId: string;
  type: 'id_proof' | 'income_certificate' | 'caste_certificate' | 'marksheet' | 'other';
  fileName: string;
  fileSize: number;
  mimeType: string;
  storageUrl: string;
  thumbnailUrl?: string;
  uploadedAt: Date;
  expiresAt?: Date;
  verificationStatus: 'pending' | 'verified' | 'rejected';
}

interface DocumentUploadRequest {
  userId: string;
  type: string;
  file: File;
}

interface DocumentUploadResponse {
  document: Document;
  uploadUrl: string; // Pre-signed URL for direct upload
}
```

**API Endpoints:**
- `POST /api/v1/documents/upload` - Initiate document upload
- `GET /api/v1/documents/:userId` - List user documents
- `GET /api/v1/documents/:documentId` - Get document details
- `DELETE /api/v1/documents/:documentId` - Delete document


## Data Models

### Core Database Schema (PostgreSQL)

**users table:**
```sql
CREATE TABLE users (
  user_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  phone_number VARCHAR(15) UNIQUE NOT NULL,
  email VARCHAR(255),
  name VARCHAR(255) NOT NULL,
  date_of_birth DATE,
  gender VARCHAR(20),
  category VARCHAR(10),
  language_preference VARCHAR(10) DEFAULT 'hi',
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  last_login_at TIMESTAMP,
  is_active BOOLEAN DEFAULT true,
  is_verified BOOLEAN DEFAULT false
);

CREATE INDEX idx_users_phone ON users(phone_number);
CREATE INDEX idx_users_created_at ON users(created_at);
```

**user_profiles table:**
```sql
CREATE TABLE user_profiles (
  profile_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(user_id) ON DELETE CASCADE,
  current_class VARCHAR(50),
  stream VARCHAR(50),
  board VARCHAR(50),
  school_name VARCHAR(255),
  state VARCHAR(100),
  district VARCHAR(100),
  pincode VARCHAR(10),
  area_type VARCHAR(20),
  family_income VARCHAR(20),
  parent_education VARCHAR(100),
  is_first_gen_learner BOOLEAN DEFAULT false,
  career_interests TEXT[], -- Array of career interest IDs
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_user_profiles_user_id ON user_profiles(user_id);
CREATE INDEX idx_user_profiles_state ON user_profiles(state);
CREATE INDEX idx_user_profiles_area_type ON user_profiles(area_type);
```

**opportunities table:**
```sql
CREATE TABLE opportunities (
  opportunity_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  type VARCHAR(50) NOT NULL,
  provider VARCHAR(255) NOT NULL,
  amount DECIMAL(10, 2),
  application_start_date DATE,
  application_deadline DATE NOT NULL,
  application_url TEXT,
  min_class INTEGER,
  max_class INTEGER,
  eligible_streams TEXT[],
  eligible_categories TEXT[],
  eligible_states TEXT[],
  gender_restriction VARCHAR(20),
  income_limit DECIMAL(10, 2),
  min_marks DECIMAL(5, 2),
  required_documents TEXT[],
  tags TEXT[],
  verification_status VARCHAR(20) DEFAULT 'Pending',
  last_verified_at TIMESTAMP,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  is_active BOOLEAN DEFAULT true
);

CREATE INDEX idx_opportunities_type ON opportunities(type);
CREATE INDEX idx_opportunities_deadline ON opportunities(application_deadline);
CREATE INDEX idx_opportunities_verification ON opportunities(verification_status);
CREATE INDEX idx_opportunities_tags ON opportunities USING GIN(tags);
```

**opportunity_translations table:**
```sql
CREATE TABLE opportunity_translations (
  translation_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  opportunity_id UUID REFERENCES opportunities(opportunity_id) ON DELETE CASCADE,
  language VARCHAR(10) NOT NULL,
  title TEXT NOT NULL,
  description TEXT NOT NULL,
  UNIQUE(opportunity_id, language)
);

CREATE INDEX idx_opportunity_translations_opp_id ON opportunity_translations(opportunity_id);
CREATE INDEX idx_opportunity_translations_lang ON opportunity_translations(language);
```

**user_bookmarks table:**
```sql
CREATE TABLE user_bookmarks (
  bookmark_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(user_id) ON DELETE CASCADE,
  opportunity_id UUID REFERENCES opportunities(opportunity_id) ON DELETE CASCADE,
  status VARCHAR(20) DEFAULT 'bookmarked', -- bookmarked, applied, dismissed
  bookmarked_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  applied_at TIMESTAMP,
  notes TEXT,
  UNIQUE(user_id, opportunity_id)
);

CREATE INDEX idx_user_bookmarks_user_id ON user_bookmarks(user_id);
CREATE INDEX idx_user_bookmarks_status ON user_bookmarks(status);
```

**user_interactions table:**
```sql
CREATE TABLE user_interactions (
  interaction_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(user_id) ON DELETE CASCADE,
  opportunity_id UUID REFERENCES opportunities(opportunity_id) ON DELETE SET NULL,
  action VARCHAR(50) NOT NULL, -- view, bookmark, apply, dismiss, share
  timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  session_id UUID,
  platform VARCHAR(20)
);

CREATE INDEX idx_user_interactions_user_id ON user_interactions(user_id);
CREATE INDEX idx_user_interactions_opportunity_id ON user_interactions(opportunity_id);
CREATE INDEX idx_user_interactions_timestamp ON user_interactions(timestamp);
```

**notifications table:**
```sql
CREATE TABLE notifications (
  notification_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(user_id) ON DELETE CASCADE,
  type VARCHAR(50) NOT NULL,
  priority VARCHAR(20) DEFAULT 'medium',
  data JSONB,
  channels TEXT[],
  scheduled_for TIMESTAMP NOT NULL,
  sent_at TIMESTAMP,
  read_at TIMESTAMP,
  status VARCHAR(20) DEFAULT 'pending',
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_notifications_user_id ON notifications(user_id);
CREATE INDEX idx_notifications_scheduled_for ON notifications(scheduled_for);
CREATE INDEX idx_notifications_status ON notifications(status);
```

### Document Store Schema (MongoDB)

**chat_sessions collection:**
```javascript
{
  _id: ObjectId,
  sessionId: UUID,
  userId: UUID,
  language: String,
  startedAt: ISODate,
  lastMessageAt: ISODate,
  messages: [
    {
      messageId: UUID,
      role: String, // 'user' | 'assistant' | 'system'
      content: String,
      timestamp: ISODate,
      metadata: {
        intent: String,
        entities: Object,
        confidence: Number
      }
    }
  ],
  context: {
    currentTopic: String,
    mentionedOpportunities: [UUID],
    userGoals: [String]
  }
}
```

**analytics_events collection:**
```javascript
{
  _id: ObjectId,
  eventId: UUID,
  userId: UUID,
  eventType: String,
  eventData: Object,
  timestamp: ISODate,
  sessionId: UUID,
  platform: String,
  deviceInfo: {
    os: String,
    browser: String,
    screenSize: String
  }
}
```

**content_cache collection:**
```javascript
{
  _id: ObjectId,
  cacheKey: String,
  contentType: String,
  language: String,
  data: Object,
  createdAt: ISODate,
  expiresAt: ISODate,
  accessCount: Number,
  lastAccessedAt: ISODate
}
```

### Cache Schema (Redis)

**Session Cache:**
```
Key: session:{sessionId}
Value: JSON {
  userId: UUID,
  accessToken: String,
  refreshToken: String,
  expiresAt: Timestamp,
  deviceInfo: Object
}
TTL: 24 hours
```

**User Profile Cache:**
```
Key: user:profile:{userId}
Value: JSON (UserProfile object)
TTL: 1 hour
```

**Recommendation Cache:**
```
Key: recommendations:{userId}:{timestamp}
Value: JSON (Array of recommendations)
TTL: 6 hours
```

**Opportunity Cache:**
```
Key: opportunity:{opportunityId}:{language}
Value: JSON (Opportunity object with translations)
TTL: 12 hours
```

### Data Relationships

```
users (1) ──── (1) user_profiles
  │
  ├── (1) ──── (N) user_bookmarks ──── (N) opportunities
  │
  ├── (1) ──── (N) user_interactions ──── (N) opportunities
  │
  ├── (1) ──── (N) notifications
  │
  ├── (1) ──── (N) documents
  │
  └── (1) ──── (N) chat_sessions (MongoDB)

opportunities (1) ──── (N) opportunity_translations
```

## Offline-First Architecture

### Mobile App Offline Strategy

**Local Database (SQLite):**
- Store user profile
- Cache viewed opportunities (last 100)
- Store bookmarked opportunities
- Cache exam information
- Store career roadmaps

**Sync Strategy:**

1. **On App Launch:**
   - Check for connectivity
   - If online: sync profile changes, fetch new opportunities
   - If offline: load from local cache

2. **Background Sync:**
   - Sync every 6 hours when connected to WiFi
   - Sync critical data (deadlines) every hour on any connection
   - Upload pending actions (bookmarks, applications) when online

3. **Conflict Resolution:**
   - Server timestamp wins for profile updates
   - Merge bookmark lists (union of local and server)
   - Queue failed uploads for retry

**Offline Features:**
- Browse cached opportunities
- View saved career roadmaps
- Read exam information
- Access bookmarked content
- Create notes (sync later)

**Online-Only Features:**
- Chat with AI assistant
- Real-time recommendations
- Community forum
- Document uploads
- Live notifications

### Progressive Web App (PWA) Strategy

**Service Worker:**
```javascript
// Cache-first strategy for static assets
// Network-first strategy for API calls with fallback to cache
// Background sync for offline actions

const CACHE_NAME = 'ai-saathi-v1';
const OFFLINE_URLS = [
  '/',
  '/opportunities',
  '/profile',
  '/offline.html'
];

// Cache static assets
self.addEventListener('install', (event) => {
  event.waitUntil(
    caches.open(CACHE_NAME).then((cache) => {
      return cache.addAll(OFFLINE_URLS);
    })
  );
});

// Network-first with cache fallback
self.addEventListener('fetch', (event) => {
  if (event.request.url.includes('/api/')) {
    event.respondWith(
      fetch(event.request)
        .then((response) => {
          const responseClone = response.clone();
          caches.open(CACHE_NAME).then((cache) => {
            cache.put(event.request, responseClone);
          });
          return response;
        })
        .catch(() => {
          return caches.match(event.request);
        })
    );
  }
});

// Background sync for offline actions
self.addEventListener('sync', (event) => {
  if (event.tag === 'sync-bookmarks') {
    event.waitUntil(syncBookmarks());
  }
});
```

## Low-Bandwidth Optimization

### Data Compression

1. **API Response Compression:**
   - Enable gzip/brotli compression on all API responses
   - Reduce JSON payload size by removing null fields
   - Use shorter field names in API responses

2. **Image Optimization:**
   - Serve WebP format with JPEG fallback
   - Generate multiple sizes (thumbnail, small, medium, large)
   - Lazy load images below the fold
   - Use blur-up technique for progressive loading

3. **Adaptive Quality:**
   - Detect connection speed on client
   - Serve lower quality images on slow connections
   - Reduce API response page size on 2G/3G

### Request Optimization

1. **Pagination:**
   - Default page size: 10 items on mobile, 20 on web
   - Infinite scroll with virtual scrolling for large lists

2. **Selective Field Loading:**
   - Allow clients to specify required fields
   - Example: `GET /api/v1/opportunities?fields=id,title,deadline`

3. **Batch Requests:**
   - Support batching multiple API calls into one request
   - Reduce HTTP overhead

4. **Delta Sync:**
   - Send only changed data since last sync
   - Use `If-Modified-Since` headers
   - Implement incremental updates

### Frontend Optimization

1. **Code Splitting:**
   - Lazy load routes and components
   - Split vendor bundles
   - Tree-shake unused code

2. **Asset Optimization:**
   - Minify JavaScript and CSS
   - Use CDN for static assets
   - Implement HTTP/2 server push

3. **Rendering Strategy:**
   - Server-side rendering for initial page load
   - Client-side hydration for interactivity
   - Static generation for content pages


## Correctness Properties

A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.

### Property 1: Profile Data Collection Completeness
*For any* student registration or profile update, all required fields (academic details, location, family income, language preference) must be collected and validated, and any missing required fields must be identified and reported to the student with specific field names.
**Validates: Requirements 1.2, 1.4**

### Property 2: Data Encryption at Rest and in Transit
*For any* personal or sensitive data (user profiles, documents, chat logs), the data must be encrypted using AES-256 when stored and TLS 1.3+ when transmitted, with no plaintext storage or transmission of sensitive information.
**Validates: Requirements 1.5, 10.5, 14.1, 14.2**

### Property 3: Language Consistency Across Interface
*For any* selected language preference, all interface elements, content, and system responses must be displayed in that language, with no mixing of languages within a single view.
**Validates: Requirements 2.2**

### Property 4: Chat Language Matching
*For any* chat interaction, the AI assistant's response language must match the student's input language or selected preference, maintaining language consistency throughout the conversation.
**Validates: Requirements 2.3, 6.1**

### Property 5: Session State Preservation Across Language Changes
*For any* active session with user data (bookmarks, form inputs, navigation state), switching the language preference must preserve all session state without data loss.
**Validates: Requirements 2.5**

### Property 6: Eligibility-Based Opportunity Filtering
*For any* student profile and opportunity search, all displayed opportunities must match the student's eligibility criteria (class, stream, category, location, income), with no ineligible opportunities shown.
**Validates: Requirements 3.1**

### Property 7: Search Result Completeness
*For any* opportunity search result, each displayed opportunity must include all required fields: name, amount (if applicable), eligibility criteria, deadline, and application link.
**Validates: Requirements 3.3**

### Property 8: Urgent Deadline Classification
*For any* opportunity with a deadline within 30 days from the current date, the opportunity must be marked and displayed as urgent with appropriate visual indicators.
**Validates: Requirements 3.4**

### Property 9: Minimum Recommendation Count
*For any* student profile with complete information, the recommendation engine must generate at least 5 relevant opportunities, unless fewer than 5 eligible opportunities exist in the database.
**Validates: Requirements 4.1**

### Property 10: Recommendation Input Sensitivity
*For any* two student profiles that differ in academic performance, location, family income, category, or career interests, the generated recommendations must differ, demonstrating that the algorithm considers all specified inputs.
**Validates: Requirements 4.2**

### Property 11: Interaction Tracking
*For any* student interaction with a recommendation (view, bookmark, apply, dismiss), an interaction record must be created and stored with timestamp, user ID, opportunity ID, and action type.
**Validates: Requirements 4.4**

### Property 12: Deadline-Based Recommendation Prioritization
*For any* set of recommended opportunities with different deadlines, opportunities with closer deadlines must appear earlier in the recommendation list than those with later deadlines, all else being equal.
**Validates: Requirements 4.5**

### Property 13: Exam Information Completeness
*For any* exam in the system, the displayed information must include exam pattern, syllabus, important dates, eligibility criteria, and preparation timeline.
**Validates: Requirements 5.2**

### Property 14: Preparation Guidance Completeness
*For any* exam preparation request, the response must include subject-wise study plans, recommended resources, and previous year question papers (if available).
**Validates: Requirements 5.3**

### Property 15: Chat Response Personalization
*For any* chat query about opportunities or guidance, the response must incorporate the student's profile data (location, class, interests) to provide personalized recommendations rather than generic information.
**Validates: Requirements 6.2**

### Property 16: Chat Response Structure for Application Queries
*For any* chat query about application processes, the response must include structured step-by-step guidance and at least one relevant link to forms or resources.
**Validates: Requirements 6.4**

### Property 17: Conversation Context Preservation
*For any* multi-turn conversation within a session, references to entities mentioned in earlier messages (opportunities, exams, careers) must be correctly resolved in later messages without requiring the student to repeat information.
**Validates: Requirements 6.5**

### Property 18: Career Pathway Minimum Options
*For any* completed career interest assessment, the system must generate at least 3 career pathway options that align with the student's interests and academic profile.
**Validates: Requirements 7.1**

### Property 19: Career Roadmap Completeness
*For any* selected career pathway, the roadmap must include required education, entrance exams, estimated costs, scholarship opportunities, and timeline information.
**Validates: Requirements 7.2**

### Property 20: Success Story Inclusion
*For any* displayed career pathway, at least one success story from a student with similar background (same state or category or area type) must be included, if such stories exist in the database.
**Validates: Requirements 7.3**

### Property 21: Roadmap Progress Tracking Activation
*For any* saved career roadmap, progress tracking must be enabled and milestone reminders must be scheduled for future dates.
**Validates: Requirements 7.4**

### Property 22: Roadmap Dynamic Updates
*For any* career roadmap associated with a student profile, when the student's academic information (class, stream, marks) changes, the roadmap must be recalculated to reflect the updated profile.
**Validates: Requirements 7.5**

### Property 23: Automatic Calendar Entry Creation
*For any* bookmarked opportunity that has a deadline, a calendar entry must be automatically created in the student's tracking calendar with the deadline date.
**Validates: Requirements 8.1**

### Property 24: Deadline Reminder Scheduling
*For any* opportunity deadline, reminder notifications must be scheduled at 30 days, 7 days, and 1 day before the deadline, with appropriate priority levels (medium, high, urgent respectively).
**Validates: Requirements 8.2, 8.3, 8.4**

### Property 25: Opportunity Status Management
*For any* opportunity in a student's tracking list, the student must be able to update its status to "applied", "not interested", or "bookmarked", and the status must persist across sessions.
**Validates: Requirements 8.5**

### Property 26: Content Caching for Offline Access
*For any* content (opportunity, exam info, career roadmap) viewed by a student while online, that content must be cached locally and accessible when the device is offline.
**Validates: Requirements 9.1**

### Property 27: Low-Bandwidth Image Compression
*For any* image served in low-bandwidth mode, the image must be compressed and the file size must be smaller than the original, with format conversion to WebP where supported.
**Validates: Requirements 9.2**

### Property 28: Offline Content Accessibility
*For any* student using the platform in offline mode, previously loaded opportunities, saved roadmaps, and bookmarked content must be browsable without network requests.
**Validates: Requirements 9.3**

### Property 29: Offline Data Synchronization
*For any* data modifications made while offline (bookmarks, notes, profile updates), when connectivity is restored, those changes must be synchronized to the server without data loss.
**Validates: Requirements 9.4**

### Property 30: Connection Status Visibility
*For any* platform state (online or offline), the UI must display a clear indicator of the current connection status and the timestamp of the last successful data sync.
**Validates: Requirements 9.5**

### Property 31: Document Upload Validation
*For any* document upload attempt, the system must validate that the file format is PDF, JPG, or PNG, the file size is under 5MB, and reject uploads that don't meet these criteria with specific error messages.
**Validates: Requirements 10.1**

### Property 32: Document Processing Pipeline
*For any* uploaded document, the system must perform file type validation, size validation, and malware scanning before storing the document, rejecting any document that fails any check.
**Validates: Requirements 10.2**

### Property 33: Document Requirement Matching
*For any* opportunity with specific document requirements, the system must compare the student's uploaded documents against the requirements and indicate which requirements are satisfied and which are missing.
**Validates: Requirements 10.3**

### Property 34: Missing Document Notification
*For any* opportunity application where required documents are missing or expired, the system must generate a notification to the student identifying the specific missing or expired documents.
**Validates: Requirements 10.4**

### Property 35: Community Post Notification Routing
*For any* new community forum post, notifications must be sent only to users whose interests or expertise tags match the post's topic tags.
**Validates: Requirements 11.2**

### Property 36: Content Moderation Flagging
*For any* community post that contains inappropriate content (profanity, spam, harassment), the system must automatically flag it for moderator review with a flagged status.
**Validates: Requirements 11.3**

### Property 37: Mentor Matching Algorithm
*For any* mentorship request, the system must match the student with mentors who share at least two of three criteria: career interests, location (state), and language preference.
**Validates: Requirements 11.5**

### Property 38: Success Story Completeness
*For any* displayed success story, the content must include student background, challenges faced, opportunities utilized, and current status.
**Validates: Requirements 12.2**

### Property 39: Success Story Opportunity Recommendations
*For any* viewed success story, the system must recommend at least one opportunity that was mentioned in the success story as having been utilized by the featured student.
**Validates: Requirements 12.3**

### Property 40: Success Story Filtering
*For any* success story filter applied (location, category, career field, exam), the returned stories must match all applied filter criteria.
**Validates: Requirements 12.4**

### Property 41: Cross-Device Data Synchronization
*For any* student logging in from multiple devices, profile data, bookmarks, and preferences must be synchronized across all devices, with the most recent update taking precedence.
**Validates: Requirements 13.3**

### Property 42: Push Notification Delivery
*For any* deadline reminder or new opportunity notification on mobile apps, a push notification must be delivered to the device when the app has notification permissions enabled.
**Validates: Requirements 13.4**

### Property 43: Analytics Dashboard Metrics Display
*For any* student accessing their analytics dashboard, the display must show counts for opportunities viewed, bookmarked, and applied to, calculated from the user's interaction history.
**Validates: Requirements 15.1**

### Property 44: Analytics Computed Metrics
*For any* student analytics view, the system must calculate and display application success rate (applied/bookmarked ratio) and list all pending deadlines sorted by date.
**Validates: Requirements 15.2**

### Property 45: Progress Report Generation
*For any* monthly progress report request, the system must generate a report highlighting achievements (milestones completed, applications submitted) and upcoming opportunities (deadlines in next 30 days).
**Validates: Requirements 15.3**

### Property 46: Milestone Achievement Celebration
*For any* completed milestone in a career roadmap (exam registered, application submitted, course completed), the system must display a visual celebration indicator (badge, animation, or notification).
**Validates: Requirements 15.4**

### Property 47: Activity Data Export
*For any* student requesting data export, the system must generate a PDF file containing their complete activity history (opportunities viewed, bookmarked, applied, chat history, roadmap progress).
**Validates: Requirements 15.5**

### Property 48: Screen Reader Compatibility
*For any* interactive element in the platform, proper ARIA labels and semantic HTML must be present to ensure screen reader compatibility.
**Validates: Requirements 16.2**

### Property 49: Text-to-Speech Availability
*For any* text content in the platform, a text-to-speech function must be available that reads the content in the student's selected language.
**Validates: Requirements 16.3**

### Property 50: Keyboard Navigation Support
*For any* interactive element (buttons, links, form fields, modals), the element must be reachable and operable using only keyboard navigation (Tab, Enter, Escape, Arrow keys).
**Validates: Requirements 16.4**

### Property 51: Accessibility Feature Availability
*For any* platform view, high-contrast mode and font size adjustment controls must be available and functional, with settings persisting across sessions.
**Validates: Requirements 16.5**

### Property 52: Opportunity Verification Status Tracking
*For any* opportunity in the database, a verification status (Verified, Pending, Outdated) and last verification date must be stored and maintained.
**Validates: Requirements 17.1**

### Property 53: Verification Date Display
*For any* displayed opportunity, the last verification date must be visible to students, allowing them to assess information freshness.
**Validates: Requirements 17.2**

### Property 54: Outdated Opportunity Flagging
*For any* opportunity where the last verification date is more than 90 days old, the opportunity must be flagged as "outdated" and displayed with a warning indicator.
**Validates: Requirements 17.4**

### Property 55: Content Change Audit Logging
*For any* modification to opportunity data, exam information, or career content, an audit log entry must be created recording the change timestamp, changed fields, old values, new values, and user who made the change.
**Validates: Requirements 17.5**

### Property 56: Recommendation Feedback Storage
*For any* student feedback on recommendations (thumbs up/down, relevance rating), the feedback must be stored with user ID, opportunity ID, feedback type, and timestamp for future model training.
**Validates: Requirements 19.2**

### Property 57: Privacy-Preserving Data Usage
*For any* data used in ML model training, personally identifiable information (name, phone number, email) must be removed or anonymized before inclusion in training datasets.
**Validates: Requirements 19.3**

### Property 58: Admin Opportunity Validation
*For any* opportunity created or updated by administrators, all required fields (title, type, deadline, eligibility criteria) must be validated, and the opportunity must not be published if validation fails.
**Validates: Requirements 20.2**

### Property 59: System Health Metrics Display
*For any* administrator accessing the admin dashboard, system health metrics (current uptime, average response time, error rate) must be displayed with real-time or near-real-time data.
**Validates: Requirements 20.3**

### Property 60: Support Ticket Creation
*For any* student-reported issue, a support ticket must be created with ticket ID, student ID, issue description, timestamp, and status set to "open", accessible to administrators.
**Validates: Requirements 20.4**

### Property 61: Targeted Announcement Filtering
*For any* administrator sending a targeted announcement with profile criteria filters (state, class, category), the announcement must be delivered only to students whose profiles match all specified criteria.
**Validates: Requirements 20.5**


## Error Handling

### Error Categories

**1. User Input Errors (4xx)**
- Invalid registration data
- Incomplete profile information
- Invalid search parameters
- Malformed file uploads
- Authentication failures

**Error Response Format:**
```json
{
  "error": {
    "code": "INVALID_INPUT",
    "message": "Validation failed",
    "details": [
      {
        "field": "dateOfBirth",
        "message": "Date of birth is required",
        "messageTranslations": {
          "hi": "जन्म तिथि आवश्यक है",
          "ta": "பிறந்த தேதி தேவை"
        }
      }
    ],
    "timestamp": "2024-01-15T10:30:00Z",
    "requestId": "req_abc123"
  }
}
```

**2. System Errors (5xx)**
- Database connection failures
- External API timeouts
- ML model inference errors
- File storage failures

**Error Response Format:**
```json
{
  "error": {
    "code": "INTERNAL_ERROR",
    "message": "An unexpected error occurred. Please try again.",
    "messageTranslations": {
      "hi": "एक अप्रत्याशित त्रुटि हुई। कृपया पुनः प्रयास करें।",
      "ta": "எதிர்பாராத பிழை ஏற்பட்டது. மீண்டும் முயற்சிக்கவும்."
    },
    "timestamp": "2024-01-15T10:30:00Z",
    "requestId": "req_abc123",
    "supportContact": "support@aisaathi.in"
  }
}
```

**3. Business Logic Errors**
- Ineligible for opportunity
- Deadline passed
- Document requirements not met
- Duplicate application

**Error Response Format:**
```json
{
  "error": {
    "code": "ELIGIBILITY_NOT_MET",
    "message": "You are not eligible for this opportunity",
    "messageTranslations": {
      "hi": "आप इस अवसर के लिए पात्र नहीं हैं",
      "ta": "இந்த வாய்ப்புக்கு நீங்கள் தகுதியற்றவர்"
    },
    "details": {
      "reasons": [
        "Minimum class requirement: 10th, Your class: 9th",
        "Required category: SC/ST, Your category: General"
      ]
    },
    "timestamp": "2024-01-15T10:30:00Z",
    "requestId": "req_abc123"
  }
}
```

### Error Handling Strategies

**1. Graceful Degradation**
- If recommendation engine fails, fall back to rule-based filtering
- If chat service is unavailable, show FAQ and search functionality
- If image CDN fails, serve lower quality images from origin
- If notification service fails, queue notifications for retry

**2. Retry Logic**
- Exponential backoff for transient failures
- Maximum 3 retry attempts for API calls
- Circuit breaker pattern for external services
- Dead letter queue for failed async operations

**3. User-Friendly Error Messages**
- All error messages translated to user's language
- Specific, actionable guidance (not generic "error occurred")
- Suggest next steps or alternatives
- Provide support contact for unresolvable errors

**4. Error Monitoring and Alerting**
- Log all errors with context (user ID, request ID, stack trace)
- Alert on error rate thresholds (>1% for 5xx errors)
- Track error patterns for proactive fixes
- Weekly error analysis reports

### Offline Error Handling

**Network Unavailable:**
```javascript
{
  "error": {
    "code": "NETWORK_UNAVAILABLE",
    "message": "You are currently offline. Some features are limited.",
    "messageTranslations": {
      "hi": "आप वर्तमान में ऑफ़लाइन हैं। कुछ सुविधाएं सीमित हैं।"
    },
    "offlineCapabilities": [
      "Browse cached opportunities",
      "View saved roadmaps",
      "Access bookmarked content"
    ],
    "lastSyncTime": "2024-01-15T09:00:00Z"
  }
}
```

**Sync Conflict:**
```javascript
{
  "error": {
    "code": "SYNC_CONFLICT",
    "message": "Your profile was updated on another device. Which version would you like to keep?",
    "conflictingFields": ["currentClass", "stream"],
    "localVersion": { "currentClass": "11th", "stream": "Science" },
    "serverVersion": { "currentClass": "12th", "stream": "Science" },
    "options": ["Keep local", "Keep server", "Merge"]
  }
}
```

## Testing Strategy

### Dual Testing Approach

The AI Saathi platform requires both unit testing and property-based testing to ensure comprehensive coverage:

- **Unit tests**: Verify specific examples, edge cases, and error conditions
- **Property tests**: Verify universal properties across all inputs

Both testing approaches are complementary and necessary. Unit tests catch concrete bugs in specific scenarios, while property tests verify general correctness across a wide range of inputs.

### Unit Testing

**Focus Areas:**
- Specific examples demonstrating correct behavior
- Integration points between microservices
- Edge cases (empty inputs, boundary values, special characters)
- Error conditions and exception handling
- Authentication and authorization flows
- Database transactions and rollbacks

**Testing Framework:**
- Backend: Jest (Node.js), pytest (Python)
- Frontend: Jest + React Testing Library
- Mobile: JUnit (Android), XCTest (iOS)

**Coverage Target:** 80% code coverage for all services

**Example Unit Tests:**
```typescript
describe('OpportunityService', () => {
  it('should filter opportunities by eligibility', async () => {
    const student = createTestStudent({ class: '10th', category: 'SC' });
    const opportunities = await opportunityService.getEligible(student);
    
    opportunities.forEach(opp => {
      expect(opp.minClass).toBeLessThanOrEqual(10);
      expect(opp.eligibleCategories).toContain('SC');
    });
  });

  it('should handle empty search results gracefully', async () => {
    const result = await opportunityService.search({ query: 'nonexistent' });
    
    expect(result.opportunities).toEqual([]);
    expect(result.total).toBe(0);
    expect(result.hasMore).toBe(false);
  });

  it('should reject opportunities with past deadlines', async () => {
    const pastDeadline = new Date('2020-01-01');
    
    await expect(
      opportunityService.create({ deadline: pastDeadline })
    ).rejects.toThrow('Deadline must be in the future');
  });
});
```

### Property-Based Testing

**Property Testing Library:** fast-check (JavaScript/TypeScript), Hypothesis (Python)

**Configuration:** Minimum 100 iterations per property test (due to randomization)

**Property Test Tagging:** Each property test must reference its design document property using this format:
```typescript
// Feature: ai-saathi, Property 1: Profile Data Collection Completeness
```

**Focus Areas:**
- Universal properties that hold for all valid inputs
- Data invariants that must be preserved
- Round-trip properties (serialize/deserialize, encode/decode)
- Idempotent operations
- Metamorphic properties (relationships between inputs and outputs)

**Example Property Tests:**

```typescript
import fc from 'fast-check';

// Feature: ai-saathi, Property 6: Eligibility-Based Opportunity Filtering
describe('Property: Eligibility-Based Opportunity Filtering', () => {
  it('should only return eligible opportunities for any student profile', () => {
    fc.assert(
      fc.property(
        studentProfileArbitrary(),
        opportunityListArbitrary(),
        (student, opportunities) => {
          const filtered = filterEligibleOpportunities(student, opportunities);
          
          // All returned opportunities must match eligibility
          filtered.forEach(opp => {
            expect(isEligible(student, opp)).toBe(true);
          });
          
          // No eligible opportunities should be excluded
          const eligibleCount = opportunities.filter(opp => 
            isEligible(student, opp)
          ).length;
          expect(filtered.length).toBe(eligibleCount);
        }
      ),
      { numRuns: 100 }
    );
  });
});

// Feature: ai-saathi, Property 17: Conversation Context Preservation
describe('Property: Conversation Context Preservation', () => {
  it('should preserve context across conversation turns', () => {
    fc.assert(
      fc.property(
        conversationArbitrary(),
        (conversation) => {
          const session = createChatSession();
          
          conversation.forEach((message, index) => {
            const response = session.processMessage(message);
            
            // Later messages should reference earlier entities
            if (index > 0) {
              const earlierEntities = extractEntities(
                conversation.slice(0, index)
              );
              const referencedEntities = extractReferences(response);
              
              // If response references an entity, it must be from earlier context
              referencedEntities.forEach(ref => {
                expect(earlierEntities).toContainEqual(ref);
              });
            }
          });
        }
      ),
      { numRuns: 100 }
    );
  });
});

// Feature: ai-saathi, Property 29: Offline Data Synchronization
describe('Property: Offline Data Synchronization', () => {
  it('should sync offline changes without data loss', () => {
    fc.assert(
      fc.property(
        offlineActionsArbitrary(),
        (offlineActions) => {
          const localState = createLocalState();
          const serverState = createServerState();
          
          // Apply actions offline
          offlineActions.forEach(action => {
            localState.apply(action);
          });
          
          // Sync to server
          const syncResult = syncToServer(localState, serverState);
          
          // All offline actions must be reflected in server state
          offlineActions.forEach(action => {
            expect(serverState.contains(action)).toBe(true);
          });
          
          // No data loss
          expect(syncResult.lostData).toEqual([]);
        }
      ),
      { numRuns: 100 }
    );
  });
});

// Arbitrary generators for property tests
function studentProfileArbitrary() {
  return fc.record({
    userId: fc.uuid(),
    currentClass: fc.constantFrom('9th', '10th', '11th', '12th'),
    category: fc.constantFrom('General', 'SC', 'ST', 'OBC', 'EWS'),
    state: fc.constantFrom('Maharashtra', 'Tamil Nadu', 'Karnataka', 'UP'),
    familyIncome: fc.constantFrom('Below 1L', '1-3L', '3-5L', '5-8L'),
    languagePreference: fc.constantFrom('hi', 'en', 'ta', 'te', 'bn')
  });
}

function opportunityListArbitrary() {
  return fc.array(
    fc.record({
      opportunityId: fc.uuid(),
      type: fc.constantFrom('Scholarship', 'Exam', 'Course'),
      minClass: fc.integer({ min: 9, max: 12 }),
      maxClass: fc.integer({ min: 9, max: 12 }),
      eligibleCategories: fc.array(
        fc.constantFrom('General', 'SC', 'ST', 'OBC', 'EWS'),
        { minLength: 1 }
      ),
      eligibleStates: fc.option(
        fc.array(fc.constantFrom('Maharashtra', 'Tamil Nadu', 'Karnataka', 'UP'))
      ),
      incomeLimit: fc.option(fc.integer({ min: 100000, max: 800000 }))
    }),
    { minLength: 0, maxLength: 50 }
  );
}
```

### Integration Testing

**Focus Areas:**
- End-to-end user flows (registration → profile → search → bookmark → apply)
- Microservice communication
- Database transactions across services
- External API integrations (SMS, email, payment gateways)
- Authentication and authorization flows

**Tools:** Cypress (web), Detox (mobile), Postman/Newman (API)

### Performance Testing

**Load Testing:**
- Simulate 10,000 concurrent users
- Test API response times under load
- Identify bottlenecks and resource constraints
- Tools: Apache JMeter, k6

**Stress Testing:**
- Push system beyond normal capacity
- Test graceful degradation
- Verify auto-scaling behavior

**Endurance Testing:**
- Run system under normal load for extended periods (24-48 hours)
- Detect memory leaks and resource exhaustion

### Security Testing

**Vulnerability Scanning:**
- OWASP Top 10 checks
- SQL injection, XSS, CSRF testing
- Dependency vulnerability scanning
- Tools: OWASP ZAP, Snyk

**Penetration Testing:**
- Quarterly penetration tests by security experts
- Test authentication, authorization, data encryption
- Verify secure document upload and storage

### Accessibility Testing

**Automated Testing:**
- WCAG 2.1 Level AA compliance checks
- Tools: axe-core, Lighthouse, Pa11y

**Manual Testing:**
- Screen reader testing (NVDA, JAWS, VoiceOver)
- Keyboard navigation testing
- Color contrast verification
- Testing with users with disabilities

### Multilingual Testing

**Translation Verification:**
- Verify all UI strings are translated
- Check for missing translation keys
- Verify text doesn't overflow in different languages
- Test right-to-left language support (if applicable)

**Cultural Appropriateness:**
- Review translations with native speakers
- Verify examples and content are culturally appropriate
- Test date, time, and number formatting for different locales

### Continuous Integration/Continuous Deployment (CI/CD)

**CI Pipeline:**
1. Code commit triggers build
2. Run linting and code quality checks
3. Run unit tests (must pass 100%)
4. Run property tests (must pass 100%)
5. Run integration tests
6. Generate code coverage report (must be ≥80%)
7. Build Docker images
8. Push to container registry

**CD Pipeline:**
1. Deploy to staging environment
2. Run smoke tests
3. Run E2E tests
4. Manual QA approval
5. Deploy to production (blue-green deployment)
6. Run health checks
7. Monitor error rates and performance
8. Automatic rollback if error rate exceeds threshold

### Monitoring and Observability

**Metrics to Track:**
- API response times (p50, p95, p99)
- Error rates by service and endpoint
- Database query performance
- Cache hit rates
- ML model inference latency
- User engagement metrics (DAU, MAU, session duration)

**Logging:**
- Structured logging (JSON format)
- Centralized log aggregation (ELK stack)
- Log levels: DEBUG, INFO, WARN, ERROR, FATAL
- Include request ID for tracing across services

**Alerting:**
- Error rate > 1% for 5 minutes
- API response time p95 > 3 seconds
- Database connection pool exhaustion
- Disk space > 80% usage
- SSL certificate expiration within 30 days

**Dashboards:**
- Real-time system health dashboard
- User analytics dashboard
- Business metrics dashboard (registrations, applications, engagement)
- ML model performance dashboard (accuracy, latency, drift)

## Deployment Architecture

### Infrastructure

**Cloud Provider:** AWS (primary), with multi-region support for disaster recovery

**Regions:**
- Primary: ap-south-1 (Mumbai)
- Secondary: ap-southeast-1 (Singapore)

**Kubernetes Cluster:**
- EKS (Elastic Kubernetes Service)
- 3 availability zones for high availability
- Auto-scaling node groups (min: 3, max: 20 nodes)
- Node types: t3.large (general), c5.xlarge (compute-intensive ML)

**Database:**
- Amazon RDS PostgreSQL (Multi-AZ deployment)
- Read replicas for scaling read operations
- Automated backups with 7-day retention
- Point-in-time recovery enabled

**Cache:**
- Amazon ElastiCache for Redis (cluster mode)
- 3 shards with replication for high availability

**Object Storage:**
- Amazon S3 for documents and static assets
- CloudFront CDN for global content delivery
- Lifecycle policies for cost optimization

**Message Queue:**
- Amazon SQS for async processing
- Dead letter queues for failed messages

### Security

**Network Security:**
- VPC with private and public subnets
- Security groups restricting inbound/outbound traffic
- WAF (Web Application Firewall) for DDoS protection
- VPN for administrative access

**Secrets Management:**
- AWS Secrets Manager for API keys, database credentials
- Automatic secret rotation
- IAM roles for service-to-service authentication

**Compliance:**
- Data residency in India for Indian users
- Regular security audits
- Compliance with Indian data protection regulations
- GDPR compliance for international users

## Conclusion

The AI Saathi platform is designed as a scalable, resilient, and accessible system that addresses the unique challenges faced by Indian students in Tier-2/3 cities and rural areas. The architecture prioritizes offline-first functionality, low-bandwidth optimization, and vernacular language support to ensure that the platform is usable by students with limited resources and connectivity.

The comprehensive testing strategy, combining unit tests and property-based tests, ensures that the platform maintains high quality and correctness across all features. The focus on accessibility, security, and privacy demonstrates a commitment to serving all students equitably and responsibly.

By leveraging modern cloud infrastructure, microservices architecture, and AI/ML capabilities, AI Saathi is positioned to scale to millions of users while maintaining performance and reliability. The platform's design enables continuous improvement through data-driven insights and iterative enhancements based on user feedback.
