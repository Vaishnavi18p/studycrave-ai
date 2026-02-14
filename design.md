# Design Document: StudyCrave AI

## Overview

StudyCrave AI is a full-stack web application that combines study session management with AI-powered food recommendations to help students maintain productive study habits. The system consists of a React frontend for user interaction, a Node.js/Express backend for business logic and data persistence, and integration with a Large Language Model API for generating personalized food recommendations.

The architecture follows a client-server model with clear separation between presentation (React), business logic (Express), and external AI services (LLM API). The system emphasizes real-time timer management, persistent state across sessions, and intelligent recommendation generation based on user context (time of day, craving type, study progress).

## Architecture

### System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     React Frontend                          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │   Profile    │  │    Study     │  │   Craving    │     │
│  │   Setup      │  │    Timer     │  │   Input      │     │
│  └──────────────┘  └──────────────┘  └──────────────┘     │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │  Study Plan  │  │   Reward     │  │    Food      │     │
│  │   Display    │  │   System     │  │    Recs      │     │
│  └──────────────┘  └──────────────┘  └──────────────┘     │
└─────────────────────────────────────────────────────────────┘
                            │
                    HTTP/REST API
                            │
┌─────────────────────────────────────────────────────────────┐
│                  Express Backend                            │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │   Profile    │  │    Study     │  │   Craving    │     │
│  │   Service    │  │   Service    │  │   Service    │     │
│  └──────────────┘  └──────────────┘  └──────────────┘     │
│  ┌──────────────┐  ┌──────────────┐                        │
│  │     LLM      │  │  Data Store  │                        │
│  │   Client     │  │   (JSON)     │                        │
│  └──────────────┘  └──────────────┘                        │
└─────────────────────────────────────────────────────────────┘
                            │
                      LLM API Call
                            │
                  ┌──────────────────┐
                  │   LLM Service    │
                  │  (External API)  │
                  └──────────────────┘
```

### Component Responsibilities

**Frontend (React)**:
- User interface rendering and interaction
- Client-side timer management with second-by-second updates
- Local storage for session state persistence
- API communication with backend
- Responsive layout for multiple device sizes

**Backend (Express)**:
- RESTful API endpoints for profile, study sessions, and cravings
- Business logic for study plan generation
- LLM API integration and prompt engineering
- Data persistence to JSON files
- Request validation and error handling

**LLM Service**:
- Natural language processing for craving interpretation
- Context-aware food recommendation generation
- Personalization based on time of day and user preferences

## Components and Interfaces

### Frontend Components

#### ProfileSetup Component
```javascript
interface ProfileSetupProps {
  onProfileComplete: (profile: UserProfile) => void;
}

interface UserProfile {
  userId: string;
  subjects: string[];
  availableHours: number;
  favoriteShows: string[];
}
```

Responsibilities:
- Collect user subjects, study hours, and favorite shows
- Validate input (positive hours, non-empty arrays)
- Submit profile to backend API
- Navigate to study plan view on success

#### StudyPlanDisplay Component
```javascript
interface StudyPlanDisplayProps {
  userId: string;
}

interface StudyPlan {
  sessions: StudySession[];
  totalDuration: number;
}

interface StudySession {
  sessionId: string;
  subject: string;
  duration: number; // minutes
  type: 'study' | 'break';
  completed: boolean;
}
```

Responsibilities:
- Fetch and display generated study plan
- Show session list with durations
- Provide "Start Session" buttons for each session
- Navigate to timer view when session starts

#### StudyTimer Component
```javascript
interface StudyTimerProps {
  session: StudySession;
  onComplete: () => void;
}

interface TimerState {
  remainingSeconds: number;
  isRunning: boolean;
  isPaused: boolean;
}
```

Responsibilities:
- Display countdown timer with minutes:seconds format
- Handle play/pause/stop controls
- Update every second using setInterval
- Persist timer state to localStorage
- Restore timer state on component mount
- Trigger completion callback when timer reaches zero
- Clear localStorage on completion

#### RewardDisplay Component
```javascript
interface RewardDisplayProps {
  favoriteShows: string[];
  onRewardSelected: (show: string) => void;
}
```

Responsibilities:
- Display list of favorite shows as reward options
- Handle show selection and external redirection
- Show congratulatory message if no shows configured
- Track reward claims

#### CravingInput Component
```javascript
interface CravingInputProps {
  userId: string;
  onRecommendationsReceived: (recs: FoodRecommendation[]) => void;
}

interface CravingRequest {
  userId: string;
  cravingType: string;
  timestamp: string;
  isNightMode: boolean;
}
```

Responsibilities:
- Provide input field for craving type
- Detect night mode based on current time (after 8 PM)
- Display night mode indicator when active
- Submit craving to backend API
- Handle loading state during API call
- Pass recommendations to parent component

#### FoodRecommendations Component
```javascript
interface FoodRecommendationsProps {
  recommendations: FoodRecommendation[];
}

interface FoodRecommendation {
  name: string;
  ingredients: string[];
  category: 'healthy' | 'balanced' | 'comfort';
  prepTime: string;
  description: string;
}
```

Responsibilities:
- Display food recommendations in categorized sections
- Show ingredients and prep time for each option
- Provide visual distinction between healthy/balanced/comfort options
- Allow users to save favorite recommendations

### Backend Services

#### ProfileService
```javascript
class ProfileService {
  createProfile(profile: UserProfile): Promise<UserProfile>
  getProfile(userId: string): Promise<UserProfile>
  updateProfile(userId: string, updates: Partial<UserProfile>): Promise<UserProfile>
}
```

Responsibilities:
- Validate profile data
- Persist profiles to JSON file
- Retrieve profiles by userId
- Handle concurrent updates safely

#### StudyService
```javascript
class StudyService {
  generateStudyPlan(userId: string, subjects: string[], hours: number): Promise<StudyPlan>
  getStudyPlan(userId: string): Promise<StudyPlan>
  markSessionComplete(userId: string, sessionId: string): Promise<void>
  getCompletedSessions(userId: string): Promise<StudySession[]>
}
```

Responsibilities:
- Generate study plans with time distribution algorithm
- Create break sessions for long study periods (>4 hours)
- Persist study plans and completion status
- Calculate session durations based on available hours

Study Plan Generation Algorithm:
1. If hours < 1: Create single session with all subjects combined
2. If hours >= 1 and <= 4: Distribute time evenly across subjects
3. If hours > 4: Add 10-minute breaks every 90 minutes of study
4. Round session durations to nearest 5 minutes for usability

#### CravingService
```javascript
class CravingService {
  processCraving(request: CravingRequest): Promise<FoodRecommendation[]>
  getCravingHistory(userId: string): Promise<CravingRequest[]>
}
```

Responsibilities:
- Validate craving requests
- Call LLM API with context-aware prompts
- Parse LLM responses into structured recommendations
- Store craving history for personalization
- Handle API errors and retries

#### LLMClient
```javascript
class LLMClient {
  generateFoodRecommendations(
    cravingType: string,
    isNightMode: boolean,
    userContext: UserContext
  ): Promise<string>
}

interface UserContext {
  completedSessions: number;
  studyStreak: number;
  previousCravings: string[];
}
```

Responsibilities:
- Construct prompts for LLM API
- Include context: craving type, time of day, user history
- Handle API authentication
- Implement timeout and retry logic
- Parse and validate LLM responses

LLM Prompt Structure:
```
You are a nutrition-aware food recommendation assistant for students.

User Context:
- Craving: {cravingType}
- Time: {isNightMode ? "Late night (after 8 PM)" : "Daytime"}
- Study sessions completed today: {completedSessions}

Generate 3 food recommendations in each category:
1. Healthy options (nutritious, energy-boosting)
2. Balanced options (moderate nutrition and satisfaction)
3. Comfort options (satisfying, mood-boosting)

{isNightMode ? "Prioritize lighter options suitable for late-night consumption." : ""}

Format each recommendation as:
Name: [food name]
Ingredients: [key ingredients]
Prep Time: [estimated time]
Description: [brief description]
```

### API Endpoints

#### Profile Endpoints
- `POST /api/profile` - Create new user profile
- `GET /api/profile/:userId` - Get user profile
- `PUT /api/profile/:userId` - Update user profile

#### Study Endpoints
- `POST /api/study/plan` - Generate study plan
- `GET /api/study/plan/:userId` - Get study plan
- `POST /api/study/session/complete` - Mark session complete
- `GET /api/study/history/:userId` - Get completion history

#### Craving Endpoints
- `POST /api/craving` - Submit craving and get recommendations
- `GET /api/craving/history/:userId` - Get craving history

## Data Models

### User Profile
```javascript
{
  userId: string,           // UUID v4
  subjects: string[],       // ["Math", "Physics", "Chemistry"]
  availableHours: number,   // 3.5
  favoriteShows: string[],  // ["Breaking Bad", "The Office"]
  createdAt: string,        // ISO 8601 timestamp
  updatedAt: string         // ISO 8601 timestamp
}
```

### Study Plan
```javascript
{
  planId: string,           // UUID v4
  userId: string,
  sessions: [
    {
      sessionId: string,    // UUID v4
      subject: string,
      duration: number,     // minutes
      type: 'study' | 'break',
      completed: boolean,
      completedAt: string | null  // ISO 8601 timestamp
    }
  ],
  totalDuration: number,    // minutes
  createdAt: string
}
```

### Craving Request
```javascript
{
  requestId: string,        // UUID v4
  userId: string,
  cravingType: string,      // "sweet", "spicy", "noodles", etc.
  timestamp: string,        // ISO 8601 timestamp
  isNightMode: boolean,
  recommendations: [
    {
      name: string,
      ingredients: string[],
      category: 'healthy' | 'balanced' | 'comfort',
      prepTime: string,
      description: string
    }
  ]
}
```

### Timer State (localStorage)
```javascript
{
  sessionId: string,
  startTime: number,        // Unix timestamp in milliseconds
  duration: number,         // Total duration in seconds
  remainingSeconds: number,
  isPaused: boolean,
  pausedAt: number | null   // Unix timestamp when paused
}
```

## Correctness Properties


A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.

### Property Reflection

After analyzing all acceptance criteria, I identified several areas of redundancy:

1. **Profile data persistence (1.2, 1.4, 1.5)**: These can be combined into a single round-trip property for profile data
2. **Night mode prompt inclusion (5.4, 7.4)**: These test the same behavior - that night mode affects LLM prompts
3. **Recommendation display properties (8.1, 8.2, 8.4)**: These can be combined into one property testing that all required fields are present
4. **Data persistence round-trips (9.1, 9.3)**: Both test profile persistence, can be unified
5. **Timer state persistence (12.1, 12.2)**: These test the same round-trip behavior

After consolidation, the following properties provide comprehensive, non-redundant coverage:

### User Profile Properties

**Property 1: Profile data round-trip**
*For any* valid user profile containing subjects, available hours, and favorite shows, saving the profile to the backend and then retrieving it should return an equivalent profile with all fields preserved.
**Validates: Requirements 1.2, 1.4, 1.5, 9.1, 9.3**

**Property 2: Study hours validation**
*For any* number input for available study hours, the system should reject zero and negative values and accept only positive numbers.
**Validates: Requirements 1.3**

### Study Plan Properties

**Property 3: Study plan time distribution**
*For any* list of subjects and positive number of hours, the generated study plan should include all subjects and the sum of all session durations should equal the input hours (within rounding tolerance of 5 minutes per session).
**Validates: Requirements 2.1, 2.2**

**Property 4: Study plan display completeness**
*For any* generated study plan, the displayed output should contain all session durations and subject names for every session in the plan.
**Validates: Requirements 2.5**

### Timer Management Properties

**Property 5: Timer initialization**
*For any* study session with a specified duration, starting a timer should initialize the countdown with exactly that duration in seconds.
**Validates: Requirements 3.1**

**Property 6: Timer pause preservation**
*For any* active timer state, pausing the timer and then immediately resuming it should preserve the exact remaining time.
**Validates: Requirements 3.4, 3.5**

**Property 7: Single active timer invariant**
*For any* system state, there should be at most one active (running or paused) timer at any given time.
**Validates: Requirements 3.6**

**Property 8: Timer state persistence round-trip**
*For any* active timer state, persisting it to localStorage and then restoring it should produce an equivalent timer state with correct remaining time accounting for elapsed time.
**Validates: Requirements 12.1, 12.2, 12.3**

**Property 9: Completed session cleanup**
*For any* study session, when it is marked as complete, the localStorage should not contain any timer state for that session.
**Validates: Requirements 12.5**

### Reward System Properties

**Property 10: Session completion marking**
*For any* study session, when its timer completes (reaches zero), the session's completed flag should be set to true.
**Validates: Requirements 4.1**

**Property 11: Reward display on completion**
*For any* completed study session where favorite shows are configured, the reward selection UI should be displayed.
**Validates: Requirements 4.2**

**Property 12: Reward redirection**
*For any* selected favorite show from the reward list, the system should navigate to that show's URL or search query.
**Validates: Requirements 4.3**

**Property 13: Completed session count accuracy**
*For any* user, the count of completed sessions should always equal the number of sessions in their study plan marked with completed=true.
**Validates: Requirements 4.5**

### Night Mode Properties

**Property 14: Night mode activation**
*For any* time value, night mode should be active if and only if the hour is greater than or equal to 20 (8 PM) or less than 6 (6 AM).
**Validates: Requirements 5.1, 5.2**

**Property 15: Night mode UI indicator**
*For any* system state where night mode is active, the UI should display a night mode indicator.
**Validates: Requirements 5.3**

**Property 16: Night mode LLM prompt inclusion**
*For any* food recommendation request when night mode is active, the LLM prompt should include instructions to prioritize lighter and healthier options.
**Validates: Requirements 5.4, 7.4**

### Craving Input Properties

**Property 17: Empty craving rejection**
*For any* craving input string that is empty or contains only whitespace, the system should reject the input and prevent submission.
**Validates: Requirements 6.2**

**Property 18: Craving storage round-trip**
*For any* valid craving type submitted by a user, storing the craving and then retrieving the craving history should include that craving type.
**Validates: Requirements 6.3**

**Property 19: Custom craving acceptance**
*For any* non-empty string input as a craving type, the system should accept and process it regardless of whether it matches predefined categories.
**Validates: Requirements 6.5**

### Food Recommendation Properties

**Property 20: LLM API invocation with craving data**
*For any* craving submission, the system should make an LLM API call that includes the craving type in the request payload.
**Validates: Requirements 7.1**

**Property 21: LLM request context inclusion**
*For any* food recommendation request, the LLM API call should include both the current time and night mode status in the prompt.
**Validates: Requirements 7.2**

**Property 22: LLM response parsing**
*For any* valid LLM API response, the system should parse it into structured FoodRecommendation objects containing name, ingredients, category, and prepTime fields.
**Validates: Requirements 7.3**

**Property 23: Three-category recommendation structure**
*For any* successful food recommendation response, the results should include recommendations from all three categories: healthy, balanced, and comfort.
**Validates: Requirements 7.6**

**Property 24: Minimum recommendation count**
*For any* craving request that receives a successful response, the system should return at least 3 food recommendations total.
**Validates: Requirements 8.5**

**Property 25: Recommendation display completeness**
*For any* food recommendation, the displayed output should contain the food name, ingredients list, category, and preparation time.
**Validates: Requirements 8.1, 8.2, 8.3, 8.4**

### Data Persistence Properties

**Property 26: Session completion persistence**
*For any* study session that is marked complete, persisting the completion to the backend and then retrieving the session should show completed=true.
**Validates: Requirements 9.2**

**Property 27: Study history persistence**
*For any* set of completed study sessions, all completed sessions should appear in the user's study history after persisting and retrieving.
**Validates: Requirements 9.4**

### API Integration Properties

**Property 28: API request validation**
*For any* API request with invalid parameters (missing required fields, wrong types), the backend should return a 400 error code with a descriptive error message.
**Validates: Requirements 10.2**

**Property 29: API error response format**
*For any* API error condition, the response should include an appropriate HTTP error code and a message field describing the error.
**Validates: Requirements 10.4**

### UI State Properties

**Property 30: Loading indicator display**
*For any* asynchronous operation (API call, LLM request), a loading indicator should be visible in the UI while the operation is in progress.
**Validates: Requirements 11.3**

**Property 31: Error message display**
*For any* error condition (API failure, validation error), the UI should display a user-friendly error message.
**Validates: Requirements 11.4**

## Error Handling

### Frontend Error Handling

**Network Errors**:
- Catch all API request failures
- Display user-friendly error messages
- Provide retry mechanisms for transient failures
- Maintain UI state during errors (don't lose user input)

**Validation Errors**:
- Validate inputs before submission
- Show inline validation messages
- Prevent form submission with invalid data
- Clear validation errors when user corrects input

**Timer Errors**:
- Handle localStorage quota exceeded
- Recover gracefully if timer state is corrupted
- Validate restored timer state before using
- Default to safe state if restoration fails

### Backend Error Handling

**LLM API Errors**:
- Implement exponential backoff for retries (3 attempts)
- Timeout after 30 seconds
- Return structured error responses to frontend
- Log all LLM API failures for monitoring

**Data Persistence Errors**:
- Handle file system errors (permissions, disk full)
- Implement atomic writes to prevent corruption
- Validate data before writing
- Return appropriate HTTP status codes

**Validation Errors**:
- Validate all request parameters
- Return 400 Bad Request with detailed error messages
- Use consistent error response format:
```javascript
{
  error: string,
  message: string,
  details?: object
}
```

**Concurrent Access**:
- Implement file locking for JSON data store
- Handle race conditions in session completion
- Use timestamps to detect stale data
- Return 409 Conflict for concurrent update failures

## Testing Strategy

### Dual Testing Approach

This project requires both unit tests and property-based tests to ensure comprehensive coverage:

**Unit Tests**: Focus on specific examples, edge cases, and integration points
- Specific craving types (sweet, spicy, noodles)
- Edge cases: hours < 1, hours > 4, empty favorite shows
- Error conditions: API failures, invalid inputs
- Component integration: timer + localStorage, API + LLM client

**Property-Based Tests**: Verify universal properties across all inputs
- Use **fast-check** library for JavaScript/TypeScript property testing
- Configure each property test to run minimum 100 iterations
- Tag each test with: `Feature: studycrave-ai, Property {number}: {property_text}`
- Each correctness property above must be implemented as a single property-based test

### Property-Based Testing Configuration

**Library**: fast-check (npm install --save-dev fast-check)

**Test Structure**:
```javascript
import fc from 'fast-check';

describe('Feature: studycrave-ai, Property 1: Profile data round-trip', () => {
  it('should preserve all profile fields after save and retrieve', () => {
    fc.assert(
      fc.property(
        fc.record({
          userId: fc.uuid(),
          subjects: fc.array(fc.string(), { minLength: 1 }),
          availableHours: fc.float({ min: 0.1, max: 12 }),
          favoriteShows: fc.array(fc.string())
        }),
        async (profile) => {
          await profileService.createProfile(profile);
          const retrieved = await profileService.getProfile(profile.userId);
          expect(retrieved).toEqual(profile);
        }
      ),
      { numRuns: 100 }
    );
  });
});
```

### Test Coverage Requirements

**Frontend Components** (Unit + Property Tests):
- ProfileSetup: validation, submission, navigation
- StudyTimer: initialization, pause/resume, completion, persistence
- CravingInput: validation, night mode detection, API calls
- FoodRecommendations: display, categorization, formatting

**Backend Services** (Unit + Property Tests):
- ProfileService: CRUD operations, validation, persistence
- StudyService: plan generation algorithm, session management
- CravingService: LLM integration, response parsing, error handling
- LLMClient: prompt construction, API calls, timeout handling

**Integration Tests** (Unit Tests):
- End-to-end study session flow
- Profile creation to study plan generation
- Craving submission to recommendation display
- Timer completion to reward display

**Property Tests** (Property-Based Tests):
- All 31 correctness properties listed above
- Each property implemented as a separate test
- Minimum 100 iterations per property
- Use generators for: profiles, study plans, timer states, cravings, recommendations

### Testing Tools

- **Jest**: Test runner and assertion library
- **React Testing Library**: Component testing
- **fast-check**: Property-based testing
- **MSW (Mock Service Worker)**: API mocking
- **supertest**: Backend API testing

### Test Execution

```bash
# Run all tests
npm test

# Run property tests only
npm test -- --testNamePattern="Property"

# Run with coverage
npm test -- --coverage

# Run specific test file
npm test ProfileService.test.js
```
