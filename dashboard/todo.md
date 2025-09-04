# Learning Management System (LMS) - MVP Implementation Plan

## Core Features to Implement (Simplified for MVP):

### 1. Authentication System
- **auth.js** - Simple JWT-based authentication with localStorage
- **AuthContext.jsx** - React context for user state management
- **LoginForm.jsx** - Login component with role selection (Admin, Instructor, Student)

### 2. User Dashboard
- **Dashboard.jsx** - Modified main dashboard showing role-based content
- **UserProfile.jsx** - Basic user profile component

### 3. Course Management
- **CourseList.jsx** - Display available courses
- **CourseCard.jsx** - Individual course display component
- **CourseDetail.jsx** - Course content view with lessons
- **CreateCourse.jsx** - Form for instructors to create courses (Admin/Instructor only)

### 4. Progress Tracking
- **ProgressTracker.jsx** - Visual progress bars and completion status
- **LessonProgress.jsx** - Individual lesson progress component

### 5. Discussion Forum (Simplified)
- **DiscussionForum.jsx** - Basic Q&A interface
- **MessageList.jsx** - Display messages/questions

### 6. Mock Data & State Management
- **mockData.js** - Enhanced with courses, users, progress data
- **authUtils.js** - Authentication helper functions

### 7. Analytics (Basic)
- **AnalyticsChart.jsx** - Simple progress charts using existing chart components

## File Structure:
```
src/
├── components/
│   ├── auth/
│   │   ├── LoginForm.jsx
│   │   └── AuthContext.jsx
│   ├── courses/
│   │   ├── CourseList.jsx
│   │   ├── CourseCard.jsx
│   │   ├── CourseDetail.jsx
│   │   └── CreateCourse.jsx
│   ├── progress/
│   │   ├── ProgressTracker.jsx
│   │   └── LessonProgress.jsx
│   ├── forum/
│   │   ├── DiscussionForum.jsx
│   │   └── MessageList.jsx
│   └── analytics/
│       └── AnalyticsChart.jsx
├── data/
│   └── mockData.js (enhanced)
├── utils/
│   └── authUtils.js
└── App.jsx (modified)
```

## Implementation Notes:
- Using localStorage for authentication (no backend)
- Mock real-time updates with setTimeout/setInterval
- Simplified role-based access control
- Responsive design with Tailwind CSS
- Reuse existing chart components for analytics