# HappyLearn AI Buddy

An AI-powered learning platform designed for the Kenyan Competency-Based Curriculum (CBC). This application provides personalized tutoring through an interactive chat interface, helping students learn and track their progress across various subjects and grade levels.

## Features

- **AI-Powered Tutoring**: Interactive chat with an AI tutor that adapts to individual learning needs
- **CBC Curriculum Support**: Aligned with the Kenyan Competency-Based Curriculum
- **Progress Tracking**: Monitor learning progress, completed lessons, and competency mastery
- **Grade and Subject Selection**: Choose from different grade levels and subjects
- **Lesson Library**: Access curated lessons with completion tracking
- **User Authentication**: Secure user accounts with Supabase

## Technology Stack

- **Frontend**: React, TypeScript, Vite
- **UI Framework**: shadcn/ui, Tailwind CSS
- **Backend**: Supabase (Database, Authentication, Edge Functions)
- **AI Integration**: OpenAI API for conversational tutoring

## Getting Started

### Prerequisites

- Node.js (version 18 or higher)
- npm or yarn package manager

### Installation

1. Clone the repository:
   ```bash
   git clone <YOUR_GIT_URL>
   cd <PROJECT_NAME>
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Set up environment variables:
   - Copy `.env.example` to `.env.local`
   - Add your Supabase URL and API keys
   - Configure OpenAI API key for the AI tutor

4. Start the development server:
   ```bash
   npm run dev
   ```

## Project Structure

```
src/
├── components/          # Reusable UI components
├── contexts/           # React contexts for state management
├── data/              # Static data and configurations
├── hooks/             # Custom React hooks
├── integrations/      # External service integrations
├── lib/               # Utility functions and configurations
├── pages/             # Application pages/routes
└── utils/             # Helper functions
```

## Database Schema

The application uses Supabase with the following main tables:
- `users`: User authentication and profiles
- `progress`: Learning progress tracking
- `lessons`: Lesson content and metadata
- `chat_history`: Conversation history
- `user_progress`: Lesson completion tracking

## Deployment

The application can be deployed to platforms like Vercel, Netlify, or any static hosting service. Ensure environment variables are properly configured for production.

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

This project is licensed under the MIT License.
