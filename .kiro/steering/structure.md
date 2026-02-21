# Project Structure

## Monorepo Organization

```
/
├── frontend/          # React application
├── backend/           # Lambda functions
├── infrastructure/    # AWS CDK stack
└── package.json       # Root workspace config
```

## Frontend Structure

```
frontend/
├── src/
│   ├── components/    # Reusable UI components
│   ├── contexts/      # React contexts (AuthContext)
│   ├── pages/         # Route components (Login, Register, Feed, Profile, CreatePost)
│   ├── services/      # API client (api.ts)
│   ├── types/         # TypeScript type definitions
│   ├── App.tsx        # Main app with routing
│   └── main.tsx       # Entry point
├── .env               # Environment variables (not committed)
├── .env.example       # Environment template
└── vite.config.ts     # Vite configuration
```

## Backend Structure

```
backend/
├── src/
│   ├── common/
│   │   └── middleware.js      # Auth middleware (withAuth)
│   └── functions/
│       ├── auth/              # login.js, register.js
│       ├── users/             # Profile and follow operations
│       ├── posts/             # Post CRUD operations
│       └── monitoring/        # Custom metrics
├── scripts/                   # Deployment scripts
└── dist/                      # Build output (not committed)
```

## Infrastructure Structure

```
infrastructure/
├── lib/
│   └── app-stack.ts          # Main CDK stack definition
├── bin/                      # CDK app entry point
└── cdk.json                  # CDK configuration
```

## Key Conventions

### Lambda Functions
- Each function is a separate file in `backend/src/functions/`
- Organized by domain (auth, users, posts)
- Export `handler` function wrapped with `withAuth` middleware for protected endpoints
- Use AWS SDK v3 modular imports
- Environment variables for table names and config

### API Routes
- `/auth/register` - POST - User registration
- `/auth/login` - POST - User login
- `/users/{userId}` - GET/PUT - User profile
- `/users/{userId}/follow` - POST - Follow user
- `/users/{userId}/unfollow` - POST - Unfollow user
- `/users/{userId}/following` - GET - Check following status
- `/posts` - GET/POST - List/create posts
- `/posts/{postId}` - DELETE - Delete post (owner only)
- `/posts/{postId}/like` - POST - Like/unlike post

### DynamoDB Tables
- UsersTable: User profiles with username GSI
- PostsTable: Posts with userId GSI
- LikesTable: User-post likes with postId GSI
- FollowsTable: Follower relationships with followee GSI
- CommentsTable: Post comments with postId GSI (not yet implemented)

### Frontend Patterns
- AuthContext provides authentication state and user info
- Protected routes redirect to login if not authenticated
- Layout component wraps authenticated pages with header/nav
- API service centralizes backend calls
- TypeScript interfaces in types/ folder

### Deployment Artifacts
- Lambda packages: Individual zip files per function in `backend/dist/lambda-packages/`
- Frontend build: Static files in `frontend/dist/`
- CDK synthesized templates in `infrastructure/cdk.out/`
