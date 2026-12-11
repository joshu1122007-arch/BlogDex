# BlogDex – Social Blogging Platform

**BlogDex** is a modern, full-stack social blogging platform designed to bring content creation, social networking, and community interaction together in one place.

The platform allows users to express their thoughts, publish posts, discover content, connect with other users, and interact with a growing online community. It combines traditional blogging functionality with social networking features to create an engaging and interactive experience.

## Key Features

- **User Authentication:** Secure user registration, login, email verification, and password recovery.
- **Content Creation:** Publish text-based posts with optional image uploads.
- **Social Interactions:** Like, comment on, bookmark, and share posts.
- **Personalized Feeds:** Separate For You and Following feeds.
- **Explore & Discover:** Search for users, posts, and hashtags.
- **Multilingual Translation:** Translate posts into 80+ available languages using the MyMemory Translation API.
- **User Profiles:** Create and customize profiles with personal information and profile details.
- **Real-Time Notifications:** Stay updated about likes, comments, and new followers.
- **Collections:** Save and organize bookmarked posts.
- **Admin Dashboard:** Manage users, moderate content, review reports, and maintain community standards.
- **Responsive Interface:** Custom-designed interface with dark and light themes.

## Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React.js, JavaScript, JSX |
| Web Technologies | HTML5, CSS3 |
| Backend | Supabase |
| Database | PostgreSQL |
| Authentication | Supabase Auth |
| Storage | Supabase Storage |
| Real-Time | Supabase Realtime |
| Routing | React Router |
| Build Tool | Vite |
| External API | MyMemory Translation API |
| Deployment | Vercel |

## Architecture

BlogDex follows a client-server architecture using a Backend-as-a-Service (BaaS) approach.

The frontend is developed as a React Single Page Application (SPA), using reusable components, React Hooks, Context API, and client-side routing.

Supabase provides backend infrastructure, including authentication, database management, file storage, and real-time subscriptions.

PostgreSQL manages relational data through structured tables, primary and foreign keys, database views, functions, triggers, and Row Level Security (RLS) policies.

## Database Design

The application uses PostgreSQL with dedicated tables for:

- User Profiles
- Posts
- Likes
- Comments
- Follows
- Bookmarks
- Notifications
- Reports
- Administrative Activity Logs

Database views simplify frequently required queries, while triggers automate notification generation and other database operations.

## Security

- Supabase authentication and session management.
- PostgreSQL Row Level Security (RLS).
- User-specific data access policies.
- Private image storage with temporary signed URLs.
- Database-level authorization for administrative operations.

## Project Objective

The primary objective of BlogDex is to create an interactive blogging ecosystem where users can share ideas, communicate, discover content, and connect across language barriers.

The project demonstrates practical implementation of full-stack web development, relational database management, API integration, authentication, application architecture, and database-level security.

---

**BlogDex – A little less noise. A little more connection.**
