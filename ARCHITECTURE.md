# 🏗️ System Architecture

<div align="center">

**AI Resume Builder & Career Platform - Technical Architecture Documentation**

</div>

---

## 📋 Table of Contents

- [High-Level Architecture](#-high-level-architecture)
- [System Components](#-system-components)
- [Data Flow Diagrams](#-data-flow-diagrams)
- [AI/ML Pipeline](#-aiml-pipeline)
- [Database Schema](#-database-schema)
- [API Architecture](#-api-architecture)
- [Security Architecture](#-security-architecture)
- [Deployment Architecture](#-deployment-architecture)
- [Scalability Design](#-scalability-design)

---

## 🎯 High-Level Architecture

```mermaid
flowchart TB
    subgraph CLIENT["🖥️ CLIENT LAYER"]
        subgraph FE["React 19 Frontend (Vite)"]
            Auth[Auth Context]
            Dash[Dashboard Page]
            Resume[Resume Enhance]
            Jobs[Jobs Tracker]
            Community[Community Module]
            Socket[Socket.IO Client]
            Auth --- Socket
            Dash --- Socket
            Resume --- Socket
            Jobs --- Socket
            Community --- Socket
        end
    end

    subgraph GATEWAY["🚪 API GATEWAY LAYER"]
        subgraph EXPRESS["Express.js + Socket.IO Server"]
            CORS[CORS Middleware]
            Helmet[Helmet Security]
            Rate[Rate Limiter]
            JWT[JWT Auth]
            ErrH[Error Handler]
        end
    end

    subgraph SERVICE["⚙️ SERVICE LAYER"]
        ResumeSvc[Resume Service]
        JobFetcher[Job Fetcher]
        JobAlert[Job Alert]
        CommunitySvc[Community Service]
        MailSvc[Mail Service]

        subgraph QUEUE["BullMQ Job Queue (Redis)"]
            AlertProc[Alert Processing]
            EmailQ[Email Queue]
            CronSched[Cron Scheduler]
        end

        ResumeSvc --> QUEUE
        JobFetcher --> QUEUE
        JobAlert --> QUEUE
        CommunitySvc --> QUEUE
        MailSvc --> QUEUE
    end

    subgraph DATA["🗄️ DATA LAYER"]
        Mongo[("MongoDB<br/>Resumes, Job Alerts,<br/>Tracked Jobs, Notifications")]
        Firebase[("Firebase<br/>Firestore, Storage, Auth")]
        Redis[("Redis<br/>Job Queues, Rate Limits,<br/>Sessions")]
    end

    subgraph EXTERNAL["🌐 EXTERNAL SERVICES"]
        Gemini[Google Gemini<br/>AI Enhancement]
        RapidAPI[RapidAPI<br/>Job Search]
        SMTP[SMTP<br/>Email Service]
    end

    CLIENT -->|HTTPS / WSS| GATEWAY
    GATEWAY --> SERVICE
    SERVICE --> DATA
    DATA --> EXTERNAL
```

## 🧩 System Components

### 1. Frontend Application

| Component | Technology | Responsibility |
|-----------|------------|----------------|
| **UI Framework** | React 19 | Component-based user interface |
| **Build Tool** | Vite 7 | Fast HMR, optimized builds |
| **Styling** | TailwindCSS 4 | Utility-first responsive design |
| **State Management** | Zustand + Context | Global and component state |
| **Routing** | React Router 7 | Client-side navigation |
| **Forms** | React Hook Form | Form validation and handling |
| **Real-time** | Socket.IO Client | WebSocket communication |
| **Animations** | Framer Motion | Smooth UI transitions |

### 2. Backend Application

| Component | Technology | Responsibility |
|-----------|------------|----------------|
| **Runtime** | Node.js 18+ | JavaScript execution environment |
| **Framework** | Express.js | HTTP request handling |
| **WebSocket** | Socket.IO | Real-time bidirectional communication |
| **Authentication** | Firebase Admin | Token verification |
| **File Processing** | pdf-parse, PDFKit | PDF reading and generation |
| **Job Queue** | BullMQ | Background task processing |
| **Scheduler** | node-cron | Periodic task execution |
| **Email** | Nodemailer | SMTP email delivery |

### 3. Data Storage

| Store | Purpose | Data Types |
|-------|---------|------------|
| **MongoDB** | Primary database | Resumes, Alerts, Tracked Jobs, Notifications |
| **Firebase Firestore** | Real-time sync | Community messages, User presence |
| **Firebase Storage** | File storage | PDF resumes, Profile images |
| **Redis** | Caching & Queues | Job queues, Rate limiting, Sessions |

### 4. External Integrations

| Service | Provider | Usage |
|---------|----------|-------|
| **AI Enhancement** | Google Gemini 2.5 | Resume optimization, summaries |
| **Job Search** | RapidAPI JSearch | Job listing aggregation |
| **Email Delivery** | SMTP (Gmail/SendGrid) | Alert notifications |
| **Authentication** | Firebase Auth | User identity management |

---

## 🔄 Data Flow Diagrams

### Resume Enhancement Flow

```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant Backend as Backend API
    participant Gemini as Gemini AI
    participant MongoDB

    User->>Frontend: Upload PDF
    Frontend->>Backend: POST /upload
    Backend->>Backend: Parse PDF
    Backend-->>Frontend: Extracted Text

    User->>Frontend: Set Preferences
    Frontend->>Backend: POST /enhance
    Backend->>Gemini: Generate
    Gemini-->>Backend: Enhanced Resume
    Backend->>MongoDB: Save Resume
    Backend-->>Frontend: Enhanced Result
    Frontend-->>User: Display Result
```

### Job Alert Processing Flow

```mermaid
flowchart TD
    A["Cron Scheduler<br/>(Every 30 minutes)"]
    B["Fetch Active Job Alerts"]
    C["BullMQ Queue"]
    D["Alert Worker"]
    E["RapidAPI JSearch"]
    F["Deduplication Check"]
    G["Email Service"]
    H["Socket.IO Notification"]
    I["User Inbox"]
    J["User Dashboard"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    F --> H
    G --> I
    H --> J
```

### Real-time Community Flow

```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant Backend
    participant Clerk

    User->>Frontend: Click Sign In
    Frontend->>Clerk: Authenticate User
    Clerk-->>Frontend: JWT Token
    Frontend->>Backend: API Request + JWT
    Backend->>Backend: Verify JWT
    Backend-->>Frontend: Authorized Response
    Frontend-->>User: Access Protected Features
```
---

## 🤖 AI/ML Pipeline

### Resume Enhancement Architecture

```mermaid
flowchart TD
    subgraph INPUT["📥 Input Stage"]
        PDF["PDF Resume"]
        Role["Job Role Preferences"]
        Skills["Skills & Experience"]
        Custom["Custom Instructions"]
    end

    PDF --> Extract

    subgraph Extract["TEXT EXTRACTION"]
        direction TB
        ExtractDesc["pdf-parse library extracts:<br/>• Raw text content<br/>• Page count<br/>• Document metadata"]
    end

    Extract --> Prompt
    Role --> Prompt
    Skills --> Prompt
    Custom --> Prompt

    subgraph Prompt["PROMPT ENGINEERING"]
        direction TB
        PromptDesc["Build structured prompt with:<br/>• Target job role<br/>• Years of experience<br/>• Key skills to highlight<br/>• Industry context<br/>• Harvard template format rules<br/>• ATS optimization guidelines"]
    end

    Prompt --> Gemini

    subgraph Gemini["GOOGLE GEMINI 2.5"]
        direction TB
        GeminiDesc["Model: gemini-2.5-flash<br/><br/>Capabilities:<br/>• Content restructuring<br/>• Action verb enhancement<br/>• Quantification suggestions<br/>• ATS keyword optimization<br/>• Professional summary generation"]
    end

    Gemini --> Output

    subgraph Output["OUTPUT PROCESSING"]
        direction LR
        EnhancedResume["Enhanced Resume<br/>(Markdown)"]
        ATSScore["ATS Score<br/>Analysis"]
        Suggestions["Improvement<br/>Suggestions"]
        Summary["Professional<br/>Summary"]
    end
```

### AI Endpoints

| Endpoint | Function | Model Used |
|----------|----------|------------|
| `POST /api/enhance` | Full resume enhancement | gemini-2.5-flash |
| `POST /api/enhance/summary` | Professional summary only | gemini-2.5-flash |
| `POST /api/enhance/suggestions` | Improvement recommendations | gemini-2.5-flash |
| `POST /api/enhance/ats-analysis` | ATS compatibility score | gemini-2.5-flash |

---

## 🗃️ Database Schema

### MongoDB Collections

#### Resume Collection
```javascript
{
  _id: ObjectId,
  userId: String,              // Firebase UID
  originalText: String,        // Raw extracted text
  enhancedText: String,        // AI-enhanced version
  jobRole: String,             // Target job role
  preferences: {
    yearsOfExperience: Number,
    skills: [String],
    industry: String,
    customInstructions: String
  },
  title: String,               // User-defined title
  pdfUrl: String,              // Firebase Storage URL
  createdAt: Date,
  lastModified: Date
}

// Indexes
{ userId: 1, createdAt: -1 }
```

#### JobAlert Collection
```javascript
{
  _id: ObjectId,
  userId: String,              // Firebase UID
  userEmail: String,           // For notifications
  userName: String,            // Display name
  title: String,               // Alert name
  keywords: [String],          // Search keywords
  location: String,            // Job location filter
  remoteOnly: Boolean,         // Remote jobs only
  salaryMin: Number,           // Minimum salary
  salaryMax: Number,           // Maximum salary
  employmentType: [String],    // ['full-time', 'part-time', 'contract', 'internship']
  isActive: Boolean,           // Alert enabled/disabled
  lastCheckedAt: Date,         // Last processing time
  totalJobsFound: Number,      // Cumulative jobs found
  totalEmailsSent: Number,     // Cumulative emails sent
  createdAt: Date,
  updatedAt: Date
}

// Indexes
{ userId: 1, isActive: 1 }
{ isActive: 1, lastCheckedAt: 1 }
```

#### TrackedJob Collection
```javascript
{
  _id: ObjectId,
  userId: String,              // Firebase UID
  jobId: String,               // External job ID
  title: String,               // Job title
  company: String,             // Company name
  location: String,            // Job location
  jobType: String,             // Employment type
  salary: String,              // Salary range
  applyLink: String,           // Application URL
  description: String,         // Job description
  status: String,              // 'saved' | 'applied' | 'interviewing' | 'offered' | 'rejected'
  notes: [{
    text: String,
    createdAt: Date
  }],
  createdAt: Date,
  updatedAt: Date
}

// Indexes
{ userId: 1, jobId: 1 } // Unique compound
{ userId: 1, status: 1 }
```

#### NotificationLog Collection
```javascript
{
  _id: ObjectId,
  alertId: ObjectId,           // Reference to JobAlert
  userId: String,              // Firebase UID
  jobListingId: ObjectId,      // Reference to JobListing
  type: String,                // 'email' | 'push' | 'socket'
  status: String,              // 'sent' | 'failed' | 'pending'
  sentAt: Date,
  error: String                // Error message if failed
}

// Indexes
{ alertId: 1, jobListingId: 1 } // Prevent duplicates
{ userId: 1, sentAt: -1 }
```

### Firebase Firestore Collections

#### Users Collection
```javascript
/users/{uid}
{
  uid: String,
  email: String,
  displayName: String,
  photoURL: String,
  lastLogin: Timestamp,
  createdAt: Timestamp
}
```

#### Channels Collection
```javascript
/channels/{channelId}
{
  name: String,
  description: String,
  createdBy: String,           // User UID
  memberCount: Number,
  isDefault: Boolean,
  createdAt: Timestamp,
  lastMessage: {
    content: String,
    senderName: String,
    timestamp: Timestamp
  }
}

/channels/{channelId}/messages/{messageId}
{
  content: String,
  sender: {
    uid: String,
    name: String,
    photoURL: String
  },
  reactions: [{
    emoji: String,
    users: [{ uid: String, name: String }]
  }],
  edited: Boolean,
  createdAt: Timestamp
}
```

#### Posts Collection
```javascript
/posts/{postId}
{
  title: String,
  content: String,
  author: {
    uid: String,
    name: String,
    photoURL: String
  },
  likes: [String],             // User UIDs
  likeCount: Number,
  commentCount: Number,
  tags: [String],
  createdAt: Timestamp,
  updatedAt: Timestamp
}

/posts/{postId}/comments/{commentId}
{
  content: String,
  author: {
    uid: String,
    name: String,
    photoURL: String
  },
  likes: [String],
  createdAt: Timestamp
}
```

### Entity Relationship Diagram

```mermaid
flowchart TD

    User["👤 USER
    ---------------------
    PK: uid
    email
    displayName
    photoURL"]

    Resume["📄 RESUME
    ---------------------
    PK: _id
    FK: userId
    originalText
    enhancedText
    jobRole
    preferences
    title"]

    TrackedJob["💼 TRACKED JOB
    ---------------------
    PK: _id
    FK: userId
    jobId
    title
    company
    status
    notes[]"]

    JobAlert["🔔 JOB ALERT
    ---------------------
    PK: _id
    FK: userId
    userEmail
    keywords[]
    location
    employmentType[]
    isActive"]

    Notification["📧 NOTIFICATION LOG
    ---------------------
    PK: _id
    FK: alertId
    FK: userId
    jobListingId
    type
    status
    sentAt"]

    User -->|owns| Resume
    User -->|creates| JobAlert
    User -->|tracks| TrackedJob
    JobAlert -->|generates| Notification
```
---

## 🔌 API Architecture

### RESTful Design Principles

```mermaid
flowchart TB
    REST["RESTful API Design Principles"]

    %% HTTP Methods
    subgraph METHODS["HTTP Methods"]
        GET["GET<br/>Retrieve resources<br/>Safe • Idempotent"]
        POST["POST<br/>Create resource<br/>Not Idempotent"]
        PUT["PUT<br/>Replace resource<br/>Idempotent"]
        PATCH["PATCH<br/>Partial update<br/>Idempotent"]
        DELETE["DELETE<br/>Remove resource<br/>Idempotent"]
    end

    %% URL Structure
    subgraph URLS["URL Structure"]
        U1["/api/{resource}<br/>Collection<br/>GET • POST"]
        U2["/api/{resource}/{id}<br/>Single Resource<br/>GET • PUT • DELETE"]
        U3["/api/{resource}/{id}/{sub}<br/>Sub-resource"]
        U4["/api/{resource}?key=value<br/>Filtered Collection"]
    end

    %% Response Format
    subgraph RESPONSE["Response Format"]
        SUCCESS["✅ Success Response<br/><br/>success: true<br/>data: {...}<br/>message: '...'<br/>count: 10<br/>pagination: {...}"]

        ERROR["❌ Error Response<br/><br/>success: false<br/>error: 'Error message'<br/>code: ERROR_CODE<br/>details: {...}"]
    end

    REST --> METHODS
    REST --> URLS
    REST --> RESPONSE
```

### API Routes Organization

```mermaid
mindmap
  root((/api))
    auth
      "POST /verify"
      "GET /profile"

    upload
      "POST /"
      "POST /extract-text"

    resumes
      "GET /"
      "POST /"
      "GET /:id"
      "PUT /:id"
      "DELETE /:id"
      "GET /:id/download"

    enhance
      "POST /"
      "POST /summary"
      "POST /suggestions"
      "POST /ats-analysis"

    fetchjobs
      "GET /"

    job-alerts
      "GET /"
      "POST /"
      "GET /stats/summary"
      "GET /:id"
      "PUT /:id"
      "DELETE /:id"

    job-tracker
      "GET /"
      "POST /"
      "GET /stats"
      "PUT /:id"
      "DELETE /:id"

    community
      channels
        "GET /"
        "POST /"
        "GET /:id"
        "POST /:id/join"
        "POST /:id/leave"
        "GET /:id/messages"

      posts
        "GET /"
        "POST /"
        "GET /:id"
        "PUT /:id"
        "DELETE /:id"
        "POST /:id/like"
        "GET /:id/comments"
        "POST /:id/comments"

      conversations
        "GET /"
        "GET /:id/messages"

      "GET /online-users"

    admin
      "POST /sync-to-firebase"
      "POST /save-my-profile"
      "GET /stats"
```
> 📚 **Complete API Reference: [API_DOCS/README.md](./API_DOCS/README.md)**

---

## 🔐 Security Architecture

### Authentication Flow

```mermaid
flowchart TD
    FBAuth["Firebase Auth Server"]

    FBAuth --> EmailPwd["Email / Password"]
    FBAuth --> GoogleOAuth["Google OAuth"]
    FBAuth --> SocialLogin["Social Login"]

    EmailPwd --> IDToken["ID Token (JWT)"]
    GoogleOAuth --> IDToken
    SocialLogin --> IDToken

    IDToken --> REST["REST API Requests<br/>Authorization: Bearer token"]
    IDToken --> SocketConn["Socket.IO Connection<br/>auth: token"]

    REST --> VerifyMW["verifyToken Middleware"]
    SocketConn --> SocketMW["socketAuth Middleware"]

    VerifyMW -->|Firebase Admin SDK<br/>verifyIdToken| DecodedReq["Decoded User<br/>req.user"]
    SocketMW -->|Firebase Admin SDK<br/>verifyIdToken| DecodedSocket["Decoded User<br/>socket.user"]
```

### Security Layers

| Layer | Implementation | Purpose |
|-------|----------------|---------|
| **Transport** | HTTPS/WSS | Encrypted communication |
| **Authentication** | Firebase JWT | Identity verification |
| **Authorization** | Middleware checks | Resource access control |
| **Rate Limiting** | express-rate-limit | Prevent abuse |
| **Input Validation** | Schema validation | Prevent injection |
| **Headers** | Helmet.js | Security headers |
| **CORS** | cors middleware | Cross-origin protection |
| **Firestore Rules** | Security rules | Database access control |

### Security Middleware Stack

```mermaid
flowchart LR
    Request[Incoming Request] --> Helmet[helmet<br/>Security Headers]
    Helmet --> CORS[cors<br/>CORS Policy]
    CORS --> RateLimit[rateLimit<br/>Rate Limiting]
    RateLimit --> BodyParse[express.json<br/>Body Parsing]
    BodyParse --> VerifyToken[verifyToken<br/>Auth Verification]
    VerifyToken --> Route[Route Handler]
```

### Firebase Security Rules

```javascript
// Firestore Rules
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Users can only access their own data
    match /users/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
    
    // Channels accessible to authenticated users
    match /channels/{channelId} {
      allow read: if request.auth != null;
      allow create: if request.auth != null;
      allow update, delete: if request.auth != null && 
        resource.data.createdBy == request.auth.uid;
      
      match /messages/{messageId} {
        allow read: if request.auth != null;
        allow create: if request.auth != null;
        allow update, delete: if request.auth != null && 
          resource.data.sender.uid == request.auth.uid;
      }
    }
    
    // Posts accessible to all authenticated users
    match /posts/{postId} {
      allow read: if request.auth != null;
      allow create: if request.auth != null;
      allow update, delete: if request.auth != null && 
        resource.data.author.uid == request.auth.uid;
    }
  }
}
```

---

## 🚀 Deployment Architecture

### Production Environment

```mermaid
flowchart TD
    CDN[CloudFlare CDN] --> LB["Load Balancer<br/>(Nginx / Cloud LB)"]

    LB --> FE["FRONTEND (Vercel)"]
    LB --> BE["BACKEND (Railway)"]

    subgraph FE_DETAIL[" "]
        FEAssets[Static Assets<br/>React Build]
        FEEdge[Edge Functions<br/>Middleware]
    end
    FE --- FE_DETAIL

    subgraph BE_DETAIL[" "]
        BEExpress[Express Server<br/>Node.js 18+]
        BESocket[Socket.IO<br/>WebSocket]
    end
    BE --- BE_DETAIL

    BE --> MongoAtlas[("MongoDB Atlas<br/>Resumes, Job Alerts,<br/>Tracked Jobs, Notifications")]
    BE --> FirebaseCloud[("Firebase<br/>Auth, Firestore,<br/>Storage, Real-time")]
    BE --> RedisUpstash[("Redis (Upstash)<br/>Queue, Cache")]
```

### CI/CD Pipeline

```mermaid
flowchart LR
    Push[Code Push] --> Test["GitHub Actions<br/>(Test)"]
    Test --> Build["GitHub Actions<br/>(Build)"]
    Build --> Deploy[Deploy Target]

    Test --> Lint[Lint]
    Test --> UnitTest[Test]
    Test --> Audit[Audit]

    Build --> BuildStep[Build]
    Build --> Bundle[Bundle]
    Build --> Optimize[Optimize]

    Deploy --> Vercel[Vercel<br/>Frontend]
    Deploy --> Railway[Railway<br/>Backend]
```

### Environment Configuration

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        ENVIRONMENT MATRIX                                    │
└─────────────────────────────────────────────────────────────────────────────┘

┌──────────────┬────────────────┬────────────────┬────────────────┐
│  Variable    │  Development   │   Staging      │   Production   │
├──────────────┼────────────────┼────────────────┼────────────────┤
│ NODE_ENV     │ development    │ staging        │ production     │
│ API_URL      │ localhost:5000 │ staging.api.x  │ api.example.com│
│ DB_NAME      │ dev_db         │ staging_db     │ prod_db        │
│ LOG_LEVEL    │ debug          │ info           │ error          │
│ RATE_LIMIT   │ 1000/15min     │ 500/15min      │ 100/15min      │
└──────────────┴────────────────┴────────────────┴────────────────┘
```

---

## 📈 Scalability Design

### Horizontal Scaling Strategy

```mermaid
flowchart TD
    LB["Load Balancer<br/>(Round Robin)"]

    LB --> S1["API Server Instance 1<br/>Express + Socket.IO Adapter"]
    LB --> S2["API Server Instance 2<br/>Express + Socket.IO Adapter"]
    LB --> SN["API Server Instance N<br/>Express + Socket.IO Adapter"]

    S1 --> RedisPubSub[("Redis Pub/Sub Adapter")]
    S2 --> RedisPubSub
    SN --> RedisPubSub
```

### Scaling Components

| Component | Strategy | Implementation |
|-----------|----------|----------------|
| **API Servers** | Horizontal | Multiple stateless containers |
| **WebSockets** | Redis Adapter | Socket.IO with Redis pub/sub |
| **Database** | Replica Set | MongoDB Atlas auto-scaling |
| **Job Queue** | Distributed | BullMQ with multiple workers |
| **Cache** | Redis Cluster | Distributed caching layer |
| **CDN** | Edge Caching | CloudFlare/Vercel Edge |

### Performance Optimizations

```mermaid
flowchart TD
    subgraph L1["1. Caching Strategy"]
        ClientCache["Client Cache (Browser)<br/>Static assets, Service worker"]
        CDNCache["CDN Cache (Edge)<br/>API responses, Images/PDF"]
        RedisCache["Redis Cache (Application)<br/>Session data, User prefs"]
        DBCache["DB Query Cache (MongoDB)<br/>Frequent aggregations"]
    end

    subgraph L2["2. Database Optimization"]
        Idx[Compound indexes]
        Proj[Field projection]
        Agg[Aggregation pipelines]
        Pool[Connection pooling]
        Replica[Read replicas]
    end

    subgraph L3["3. Queue Optimization"]
        RateAPI[Rate limiting external APIs]
        Batch[Batch processing]
        Priority[Priority queues]
        DeadLetter[Dead letter queue]
        Backoff[Exponential backoff]
    end

    subgraph L4["4. Frontend Optimization"]
        CodeSplit[Code splitting - React.lazy]
        TreeShake[Tree shaking - Vite]
        ImgOpt[Image optimization]
        VirtualScroll[Virtual scrolling]
        Optimistic[Optimistic UI updates]
    end

    L1 --> L2 --> L3 --> L4
```

### Monitoring & Observability

```mermaid
flowchart TD
    Metrics["METRICS & LOGS"]

    Metrics --> AppLogs["Application Logs<br/>• Errors • Requests<br/>• Auth • Jobs"]
    Metrics --> SysMetrics["System Metrics<br/>• CPU • Memory<br/>• Disk • Network"]
    Metrics --> CustomMetrics["Custom Metrics<br/>• API latency<br/>• Queue depth"]

    AppLogs --> Alerting["ALERTING RULES"]
    SysMetrics --> Alerting
    CustomMetrics --> Alerting

    Alerting --> A1["Error rate > 1%"]
    Alerting --> A2["Response time > 2s"]
    Alerting --> A3["Queue depth > 1000"]
    Alerting --> A4["Memory usage > 80%"]
```

---

## 📚 Additional Resources

- **[Complete API Reference](./API_DOCS/README.md)** - Detailed endpoint documentation
- **[Real-World Use Cases](./Real_life_usecase.md)** - Success stories and applications
- **[Contributing Guide](./CONTRIBUTION.md)** - How to contribute to the project
- **[Main README](./README.md)** - Project overview and getting started

---

<div align="center">

**Built with scalability, security, and performance in mind.**

</div>
