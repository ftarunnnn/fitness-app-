# Fitness App - Product Specification
## Phase 1: Discovery & Planning

---

## 1. Core Features

### 1.1 Workout Tracking
- **Exercise Library**: Pre-built database of exercises with categories (strength, cardio, flexibility, HIIT)
- **Custom Workouts**: Create and save custom workout routines
- **Workout Templates**: Ready-to-use workout programs (Beginner, Intermediate, Advanced)
- **Session Logging**: Track completed workouts with sets, reps, weights, and duration
- **Exercise History**: View past performance for each exercise
- **Rest Timer**: Built-in rest timers between sets
- **Video Demonstrations**: Embedded exercise instruction videos

### 1.2 AI Coaching
- **Conversational Coach**: Chat interface for real-time fitness advice
- **Workout Recommendations**: AI suggests workouts based on goals, fitness level, and equipment
- **Form Correction**: AI analyzes exercise form (future phase - computer vision)
- **Progress Adjustments**: AI modifies workout plans based on performance data
- **Motivation & Accountability**: Daily check-ins and encouragement
- **Q&A Support**: Answer fitness and nutrition questions

### 1.3 Nutrition Logging
- **Food Database**: Comprehensive database of foods with nutritional info
- **Meal Logging**: Track breakfast, lunch, dinner, and snacks
- **Calorie & Macro Tracking**: Monitor calories, protein, carbs, fats
- **Meal Planning**: AI generates meal plans based on fitness goals
- **Recipe Suggestions**: AI recommends recipes based on preferences
- **Hydration Tracking**: Daily water intake monitoring
- **Photo Food Logging**: Snap photos to log meals (future phase)

### 1.4 Progress Analytics
- **Dashboard**: Visual overview of fitness journey
- **Performance Charts**: Track strength gains, weight changes, body measurements
- **Progress Photos**: Upload and compare before/after photos
- **Streak Tracking**: Daily workout and nutrition streaks
- **Goal Progress**: Visual progress toward fitness goals
- **Weekly/Monthly Reports**: Summarized performance insights
- **Personal Records**: Track PRs for exercises

---

## 2. Target Platform

### Recommended: Mobile-First Web App
**Rationale:**
- **Cross-platform compatibility**: Works on iOS, Android, and desktop
- **Faster development**: Single codebase vs. maintaining native apps
- **Lower maintenance costs**: One codebase to update
- **Progressive Web App (PWA)**: Can be installed on devices for native-like experience
- **Easier AI integration**: Web APIs integrate seamlessly
- **Future flexibility**: Can port to React Native if native becomes necessary

### Technology Stack:
- **Frontend**: React + Next.js (mobile-first responsive design)
- **UI Library**: TailwindCSS + shadcn/ui components
- **State Management**: React Context + Zustand
- **Backend**: Next.js API routes or separate Node.js/Express server
- **Database**: PostgreSQL (via Supabase or self-hosted)
- **Authentication**: Supabase Auth or NextAuth.js
- **AI Integration**: Anthropic Claude API via backend

### Future Consideration:
- If user base grows significantly, consider React Native for better performance and native features

---

## 3. AI Model Selection

### Recommended: Anthropic Claude API (Claude 3.5 Sonnet)

**Rationale:**
- **Superior reasoning**: Better for complex fitness programming and coaching logic
- **Safety-focused**: Less likely to give harmful fitness advice
- **Longer context window**: Can analyze workout history and provide personalized recommendations
- **Natural conversation**: More human-like coaching experience
- **Cost-effective**: Competitive pricing for the quality provided

### Implementation Strategy:
- **Backend integration**: API calls through Next.js API routes (never expose API key to client)
- **Prompt engineering**: System prompts for fitness coaching expertise
- **Context management**: Send relevant workout history, goals, and preferences with each request
- **Rate limiting**: Implement usage limits to control costs
- **Fallback mechanism**: Have pre-programmed responses for common queries

### Alternative: OpenAI GPT-4
- Consider if specific OpenAI features (like vision for form analysis) become priority
- Can implement hybrid approach if needed

---

## 4. Data Model

### 4.1 Users
```typescript
User {
  id: string (UUID)
  email: string (unique)
  password_hash: string
  name: string
  avatar_url?: string
  created_at: timestamp
  updated_at: timestamp
  
  // Profile
  age?: number
  gender?: 'male' | 'female' | 'other'
  height_cm?: number
  weight_kg?: number
  activity_level?: 'sedentary' | 'light' | 'moderate' | 'active' | 'very_active'
  
  // Preferences
  units: 'metric' | 'imperial'
  timezone: string
  
  // Subscription
  subscription_tier: 'free' | 'premium'
  subscription_expires_at?: timestamp
}
```

### 4.2 Goals
```typescript
Goal {
  id: string (UUID)
  user_id: string (FK to Users)
  type: 'weight_loss' | 'muscle_gain' | 'endurance' | 'strength' | 'general_fitness'
  target_value?: number
  current_value?: number
  start_date: date
  target_date: date
  status: 'active' | 'completed' | 'paused'
  created_at: timestamp
  updated_at: timestamp
}
```

### 4.3 Exercises
```typescript
Exercise {
  id: string (UUID)
  name: string
  category: 'strength' | 'cardio' | 'flexibility' | 'hiit' | 'functional'
  muscle_groups: string[] (e.g., ['chest', 'triceps'])
  equipment_needed: string[] (e.g., ['dumbbells', 'bench'])
  difficulty: 'beginner' | 'intermediate' | 'advanced'
  description: text
  instructions: text[]
  video_url?: string
  is_compound: boolean
  created_at: timestamp
}
```

### 4.4 Workouts
```typescript
Workout {
  id: string (UUID)
  user_id: string (FK to Users)
  name: string
  description?: text
  duration_minutes?: number
  difficulty: 'beginner' | 'intermediate' | 'advanced'
  category: 'strength' | 'cardio' | 'mixed' | 'custom'
  is_template: boolean (if true, can be used by others)
  exercises: WorkoutExercise[] (relation)
  created_at: timestamp
  updated_at: timestamp
}
```

### 4.5 Workout Exercises (Join Table)
```typescript
WorkoutExercise {
  id: string (UUID)
  workout_id: string (FK to Workouts)
  exercise_id: string (FK to Exercises)
  order: number
  sets?: number
  reps?: number
  weight_kg?: number
  duration_seconds?: number
  rest_seconds?: number
  notes?: text
}
```

### 4.6 Workout Sessions
```typescript
WorkoutSession {
  id: string (UUID)
  user_id: string (FK to Users)
  workout_id: string (FK to Workouts)
  started_at: timestamp
  completed_at?: timestamp
  duration_seconds?: number
  notes?: text
  mood?: 'great' | 'good' | 'okay' | 'tired' | 'exhausted'
  completed_exercises: SessionExercise[] (relation)
}
```

### 4.7 Session Exercises
```typescript
SessionExercise {
  id: string (UUID)
  session_id: string (FK to WorkoutSessions)
  exercise_id: string (FK to Exercises)
  order: number
  sets_completed: number
  actual_sets: SetData[] (array of actual sets performed)
  notes?: text
}
```

### 4.8 Set Data
```typescript
SetData {
  set_number: number
  reps: number
  weight_kg?: number
  duration_seconds?: number
  rpe?: number (Rate of Perceived Exertion 1-10)
}
```

### 4.9 Nutrition
```typescript
Food {
  id: string (UUID)
  name: string
  brand?: string
  serving_size_g: number
  calories_per_100g: number
  protein_per_100g: number
  carbs_per_100g: number
  fat_per_100g: number
  fiber_per_100g?: number
  sugar_per_100g?: number
}

Meal {
  id: string (UUID)
  user_id: string (FK to Users)
  date: date
  meal_type: 'breakfast' | 'lunch' | 'dinner' | 'snack'
  foods: MealFood[] (relation)
  notes?: text
  created_at: timestamp
}

MealFood {
  id: string (UUID)
  meal_id: string (FK to Meals)
  food_id: string (FK to Foods)
  serving_size_g: number
  calories: number (calculated)
  protein: number (calculated)
  carbs: number (calculated)
  fat: number (calculated)
}
```

### 4.10 Hydration
```typescript
HydrationLog {
  id: string (UUID)
  user_id: string (FK to Users)
  date: date
  amount_ml: number
  created_at: timestamp
}
```

### 4.11 Body Measurements
```typescript
BodyMeasurement {
  id: string (UUID)
  user_id: string (FK to Users)
  date: date
  weight_kg?: number
  body_fat_percentage?: number
  chest_cm?: number
  waist_cm?: number
  hips_cm?: number
  biceps_cm?: number
  thighs_cm?: number
  photo_url?: string
  notes?: text
  created_at: timestamp
}
```

### 4.12 AI Conversations
```typescript
Conversation {
  id: string (UUID)
  user_id: string (FK to Users)
  started_at: timestamp
  updated_at: timestamp
  messages: Message[] (relation)
}

Message {
  id: string (UUID)
  conversation_id: string (FK to Conversations)
  role: 'user' | 'assistant'
  content: text
  created_at: timestamp
}
```

---

## 5. Product Requirements

### 5.1 MVP Features (Phase 1)
- User registration and authentication
- Basic workout tracking (log completed workouts)
- Exercise library (50-100 common exercises)
- Simple AI coaching (basic Q&A)
- Basic nutrition logging (manual entry)
- Simple progress dashboard

### 5.2 V1 Features (Phase 2)
- Custom workout creation
- Workout templates
- Advanced AI coaching (personalized recommendations)
- Food database integration
- Detailed analytics and charts
- Progress photos
- Goal setting and tracking

### 5.3 Future Features (Phase 3+)
- Social features (share workouts, leaderboards)
- Form correction (computer vision)
- Photo food logging
- Wearable device integration
- Community challenges
- Premium subscription tier

---

## 6. Technical Architecture

### 6.1 Frontend Structure
```
/src
  /app (Next.js App Router)
    /auth
    /dashboard
    /workouts
    /nutrition
    /analytics
    /coach
  /components
    /ui (shadcn/ui components)
    /workout
    /nutrition
    /analytics
  /lib
    /api (API client functions)
    /utils
  /hooks
  /types (TypeScript interfaces)
```

### 6.2 Backend Structure
```
/src/app/api
  /auth
  /workouts
  /nutrition
  /analytics
  /coach (AI integration)
```

### 6.3 Database Schema
- PostgreSQL with Supabase for managed backend
- Tables as defined in Data Model section
- Row Level Security (RLS) for data privacy
- Indexes on frequently queried fields

---

## 7. Success Metrics

### 7.1 User Engagement
- Daily Active Users (DAU)
- Weekly Active Users (WAU)
- Session duration
- Feature adoption rates

### 7.2 Fitness Outcomes
- Workout completion rate
- Goal achievement rate
- User-reported satisfaction
- Retention rate (30-day, 90-day)

### 7.3 AI Performance
- Response time
- User satisfaction with AI responses
- Resolution rate (questions answered without follow-up)

---

## 8. Timeline Estimate

### Phase 1: MVP (4-6 weeks)
- Week 1-2: Setup, authentication, basic UI
- Week 3-4: Workout tracking, exercise library
- Week 5-6: Basic AI integration, nutrition logging

### Phase 2: V1 (6-8 weeks)
- Advanced features, analytics, templates
- Enhanced AI coaching
- Food database integration

### Phase 3: Future (Ongoing)
- Social features, computer vision
- Wearable integration
- Premium features

---

## 9. Next Steps

1. **Set up development environment**
   - Initialize Next.js project with TypeScript
   - Configure TailwindCSS and shadcn/ui
   - Set up Supabase project
   - Configure environment variables

2. **Create database schema**
   - Implement data model in Supabase
   - Set up RLS policies
   - Seed initial exercise data

3. **Build authentication**
   - Implement user registration/login
   - Set up protected routes

4. **Develop core features**
   - Start with workout tracking
   - Add AI coaching integration
   - Build nutrition logging
   - Create analytics dashboard

5. **Testing and iteration**
   - User testing
   - Bug fixes
   - Performance optimization

---

*Document Version: 1.0*
*Last Updated: Phase 1 Planning*
