# 🌱 EcoSort – AI-Powered Waste Management & Sustainability Platform

**Making waste segregation smarter and environmental action more accessible.**

EcoSort is an AI-powered environmental platform designed to encourage responsible waste management through intelligent waste identification, community participation, and gamified sustainability initiatives.

The platform combines AI-based waste classification with community-driven environmental activities to make sustainable living easier, more engaging, and actionable.

---

## 🚀 Key Features

### 1. AI Waste Scanner
- Upload or capture an image of waste for identification.
- Uses Google Gemini Vision for AI-based waste classification.
- Identifies waste categories and recommends appropriate disposal bins.
- Provides recyclability information and classification confidence.
- Maintains scan history and supports reward points.

### 2. Eco Community
- Create and join environmental communities.
- Support public and private groups.
- Share discussions, announcements, and updates.
- Encourage collective environmental responsibility.

### 3. Community Cleaning Drives
- Create and participate in cleaning drives.
- Manage event registrations and attendance.
- Submit before-and-after evidence.
- Support organizer verification and reward distribution.

### 4. Gamification & Rewards
- Earn points through environmental activities.
- Participate in challenges.
- Unlock badges and achievements.
- View individual and community leaderboards.
- Explore available rewards.

### 5. Nearby Environmental Activities
- Discover nearby communities and cleaning events.
- Search using location or city.
- View activities based on geographical proximity.
- Map functionality depends on Google Maps API configuration.

### 6. Recycling Education
- Learn about waste segregation and recycling.
- Explore composting and e-waste awareness.
- Access educational guides and quizzes.

### 7. Admin Dashboard
- Manage users and communities.
- Review submitted activity evidence.
- Moderate platform content.
- Monitor points and platform statistics.

---

## 🛠️ Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | Next.js, React, TypeScript |
| Styling | Tailwind CSS |
| Backend | Next.js API Routes |
| Database | Supabase PostgreSQL |
| Authentication | Supabase Auth |
| AI Integration | Google Gemini Vision |
| Location Services | Google Maps API (optional) |
| Deployment | Vercel |

---

## 📋 Prerequisites

Before running EcoSort locally, ensure you have:

- **Node.js:** Version 20.6 or later (LTS recommended).
- **npm:** Installed with Node.js.
- **Git:** For cloning the repository.
- **Supabase account:** Required for authentication and database functionality.
- **Google AI Studio API key:** Required for AI waste scanning.

---

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/PayalChaurasia/Ecosort-v1.git
```

### 2. Navigate to the Project Directory

```bash
cd Ecosort-v1
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Configure Environment Variables

Create a file named `.env.local` in the root directory of the project.

Add the following environment variables:

```env
# Supabase Configuration
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=

# Google Gemini AI
GEMINI_API_KEY=

# Optional Configuration
NEXT_PUBLIC_GOOGLE_MAPS_API_KEY=
NEXT_PUBLIC_APP_URL=http://localhost:3000
NEXT_PUBLIC_FLAGSMITH_ENVIRONMENT_KEY=
```

Replace the empty values with your actual credentials.

### Environment Variable Reference

| Variable | Purpose | Requirement |
|---|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase project URL | Required |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase public/anonymous key | Required |
| `SUPABASE_SERVICE_ROLE_KEY` | Server-side privileged database operations | Required |
| `GEMINI_API_KEY` | AI-powered waste image analysis | Required |
| `NEXT_PUBLIC_GOOGLE_MAPS_API_KEY` | Google Maps integration | Optional |
| `NEXT_PUBLIC_APP_URL` | Application base URL | Optional |
| `NEXT_PUBLIC_FLAGSMITH_ENVIRONMENT_KEY` | Flagsmith environment configuration | Optional; implementation must be verified |

**Note:** Keep all secret keys private. Never expose the Supabase service-role key or Gemini API key in frontend code or commit them to GitHub.

### 5. Start the Development Server

```bash
npm run dev
```

Open your browser and visit:

```text
http://localhost:3000
```

---

## 🔐 Environment Configuration & Limitations

EcoSort may start in development mode without all environment variables configured. However, certain features will not function correctly.

| Missing Configuration | Expected Behaviour |
|---|---|
| Supabase URL or public key | Authentication and database features unavailable |
| Gemini API key | AI scanning API returns an error (HTTP 503) |
| Google Maps API key | Nearby activities can fall back to a list view |
| Flagsmith key | Flagsmith-dependent functionality, if implemented, cannot be configured |

For full functionality, configure the required environment variables before testing the application.

---

## 📁 Project Structure

```text
Ecosort-v1/
│
├── public/                 # Static assets
│
├── src/
│   ├── app/                # Next.js application routes
│   │   ├── api/            # Backend API routes
│   │   ├── auth/           # Authentication pages
│   │   └── dashboard/      # Main application dashboard
│   │
│   ├── components/         # Reusable UI components
│   ├── hooks/              # Custom React hooks
│   ├── lib/                # Utilities and integrations
│   └── middleware.ts       # Application middleware
│
├── .env.local              # Local environment variables
├── .gitignore
├── package.json
├── README.md
└── tsconfig.json
```

*The structure above is an overview; individual folders and files may vary.*

---

## 🛡️ Security

- Keep `.env.local` out of version control.
- Never commit private API keys or service-role credentials.
- Use environment variables for sensitive configuration.
- Protect privileged database operations on the server.
- Configure appropriate Supabase Row Level Security (RLS) policies.
- Validate user inputs and uploaded files.

---

## 🌍 Vision

EcoSort aims to transform waste management from an individual responsibility into a collaborative environmental movement.

By combining artificial intelligence, community engagement, and rewarding sustainability efforts, the platform encourages people to make environmentally responsible decisions in their everyday lives.

**Small actions. Smarter technology. A cleaner future.**

---

## 👩‍💻 Project Information

**Project:** EcoSort  
**Category:** AI & Sustainability  
**Repository:** [GitHub – EcoSort-v1](https://github.com/PayalChaurasia/Ecosort-v1)  
**Live Application:** [EcoSort](https://ecosort-v1.vercel.app/)

---

*Built with the goal of making sustainability smarter, simpler, and more collaborative.*
