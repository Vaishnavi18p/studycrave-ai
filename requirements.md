# Requirements Document: StudyCrave AI

## Introduction

StudyCrave AI is an intelligent study productivity assistant designed to help college students and self-learners maintain consistent study habits through personalized study sessions, reward-based motivation, and smart food recommendations. The system addresses common challenges students face: lack of motivation, distractions, and unhealthy late-night cravings by combining structured study time management with personalized rewards and AI-powered food suggestions.

## Glossary

- **System**: The StudyCrave AI application (frontend and backend combined)
- **User**: A college student or self-learner using the application
- **Study_Session**: A timed period dedicated to studying a specific subject
- **Study_Plan**: A collection of study sessions generated based on user input
- **Reward**: A favorite show or content the user can access after completing study sessions
- **Craving**: A user's desire for specific types of food (sweet, spicy, comfort, etc.)
- **Food_Recommendation**: AI-generated food suggestions based on user cravings and preferences
- **Night_Mode**: A system state active during late evening/night hours (after 8 PM)
- **LLM**: Large Language Model API used for generating personalized recommendations
- **Session_Timer**: A countdown mechanism tracking remaining study time

## Requirements

### Requirement 1: User Profile Setup

**User Story:** As a user, I want to set up my profile with subjects and favorite shows, so that the system can create personalized study plans and rewards.

#### Acceptance Criteria

1. WHEN a new user accesses the system, THE System SHALL prompt for profile setup
2. WHEN a user enters subjects to study, THE System SHALL store the subject list in the user profile
3. WHEN a user enters available study hours, THE System SHALL validate the input is a positive number
4. WHEN a user enters favorite shows, THE System SHALL store the show list in the user profile
5. THE System SHALL persist user profile data across sessions

### Requirement 2: Study Plan Generation

**User Story:** As a user, I want the system to generate a personalized study plan, so that I can organize my study time effectively across multiple subjects.

#### Acceptance Criteria

1. WHEN a user provides subjects and available hours, THE System SHALL generate a study plan distributing time across subjects
2. WHEN generating a study plan, THE System SHALL create individual study sessions for each subject
3. WHEN the total study time is less than 1 hour, THE System SHALL create a single study session
4. WHEN the total study time exceeds 4 hours, THE System SHALL include break sessions between study blocks
5. THE System SHALL display the generated study plan with session durations and subject names

### Requirement 3: Study Session Timer Management

**User Story:** As a user, I want to track my study time with a timer, so that I can stay focused and complete my planned sessions.

#### Acceptance Criteria

1. WHEN a user starts a study session, THE System SHALL initialize a countdown timer with the session duration
2. WHILE a timer is active, THE System SHALL update the displayed time every second
3. WHEN a timer reaches zero, THE System SHALL notify the user that the session is complete
4. WHEN a user pauses a timer, THE System SHALL preserve the remaining time
5. WHEN a user resumes a paused timer, THE System SHALL continue from the preserved time
6. THE System SHALL prevent users from starting multiple timers simultaneously

### Requirement 4: Reward System

**User Story:** As a user, I want to receive rewards after completing study sessions, so that I stay motivated to maintain consistent study habits.

#### Acceptance Criteria

1. WHEN a study session timer completes, THE System SHALL mark the session as completed
2. WHEN a session is marked complete, THE System SHALL display a reward option to the user
3. WHEN a user selects a reward, THE System SHALL redirect to the selected favorite show or content
4. WHEN no favorite shows are configured, THE System SHALL display a congratulatory message instead
5. THE System SHALL track the number of completed sessions for each user

### Requirement 5: Night Mode Detection

**User Story:** As a user, I want the system to detect when I'm studying late at night, so that it can provide appropriate food recommendations for late-night cravings.

#### Acceptance Criteria

1. WHEN the current time is after 8:00 PM, THE System SHALL activate night mode
2. WHEN the current time is before 8:00 PM, THE System SHALL deactivate night mode
3. WHILE night mode is active, THE System SHALL display a night mode indicator
4. WHEN night mode is active, THE System SHALL adjust food recommendations to prioritize lighter options
5. THE System SHALL check time continuously to update night mode status

### Requirement 6: Craving Input and Processing

**User Story:** As a user, I want to input my food cravings, so that the system can provide relevant food suggestions.

#### Acceptance Criteria

1. THE System SHALL provide an interface for users to input craving types
2. WHEN a user enters a craving type, THE System SHALL validate the input is not empty
3. WHEN a user submits a craving, THE System SHALL store the craving type for processing
4. THE System SHALL support common craving categories including sweet, spicy, salty, comfort, and noodles
5. WHEN a user enters custom craving text, THE System SHALL accept and process the custom input

### Requirement 7: AI-Powered Food Recommendations

**User Story:** As a user, I want to receive personalized food recommendations based on my cravings, so that I can make better food choices during study breaks.

#### Acceptance Criteria

1. WHEN a user submits a craving, THE System SHALL send a request to the LLM API with craving details
2. WHEN generating recommendations, THE System SHALL include the current time and night mode status in the LLM request
3. WHEN the LLM API returns recommendations, THE System SHALL parse and display the food suggestions
4. WHEN night mode is active, THE System SHALL request the LLM to prioritize healthier and lighter food options
5. WHEN the LLM API request fails, THE System SHALL display an error message and allow retry
6. THE System SHALL provide three categories of recommendations: healthy, balanced, and comfort food options

### Requirement 8: Food Recommendation Display

**User Story:** As a user, I want to see detailed food recommendations with ingredients, so that I can choose appropriate meals during my study breaks.

#### Acceptance Criteria

1. WHEN displaying food recommendations, THE System SHALL show the food name
2. WHEN displaying food recommendations, THE System SHALL show key ingredients for each suggestion
3. WHEN displaying food recommendations, THE System SHALL categorize suggestions as healthy, balanced, or comfort
4. WHEN displaying food recommendations, THE System SHALL show preparation difficulty or time estimates
5. THE System SHALL display at least 3 food recommendations per craving request

### Requirement 9: Data Persistence

**User Story:** As a user, I want my profile and study history to be saved, so that I can continue where I left off in future sessions.

#### Acceptance Criteria

1. WHEN a user creates or updates their profile, THE System SHALL persist the data to the backend
2. WHEN a user completes a study session, THE System SHALL persist the completion record
3. WHEN a user returns to the application, THE System SHALL retrieve and display their saved profile
4. WHEN a user returns to the application, THE System SHALL retrieve their study history
5. THE System SHALL maintain data integrity during concurrent updates

### Requirement 10: API Integration

**User Story:** As a system administrator, I want the frontend to communicate with the backend API, so that user data and AI recommendations are properly managed.

#### Acceptance Criteria

1. WHEN the frontend needs user data, THE System SHALL make HTTP requests to the backend API
2. WHEN the backend receives API requests, THE System SHALL validate request parameters
3. WHEN the backend processes LLM requests, THE System SHALL handle API authentication securely
4. WHEN API requests fail, THE System SHALL return appropriate error codes and messages
5. THE System SHALL implement request timeout handling for LLM API calls

### Requirement 11: User Interface Responsiveness

**User Story:** As a user, I want a responsive and intuitive interface, so that I can easily navigate and use the application on different devices.

#### Acceptance Criteria

1. WHEN a user accesses the application, THE System SHALL display a responsive layout adapting to screen size
2. WHEN a user interacts with buttons or inputs, THE System SHALL provide immediate visual feedback
3. WHEN the system is processing requests, THE System SHALL display loading indicators
4. WHEN errors occur, THE System SHALL display user-friendly error messages
5. THE System SHALL maintain usability on mobile, tablet, and desktop screen sizes

### Requirement 12: Session State Management

**User Story:** As a user, I want the system to remember my current study session state, so that I don't lose progress if I accidentally close the browser.

#### Acceptance Criteria

1. WHEN a study timer is active, THE System SHALL persist the timer state to browser storage
2. WHEN a user closes and reopens the browser, THE System SHALL restore the active timer state
3. WHEN restoring a timer, THE System SHALL calculate the correct remaining time based on elapsed time
4. WHEN a session completes while the browser is closed, THE System SHALL mark it complete upon return
5. THE System SHALL clear session state after a session is marked complete
