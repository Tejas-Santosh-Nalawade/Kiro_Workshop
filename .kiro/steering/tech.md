# Technology Stack

## Build System

Yarn workspaces monorepo with three packages: frontend, backend, infrastructure

## Frontend

- React 18 with TypeScript
- Vite for build tooling
- React Router for navigation
- ESLint for linting
- Playwright for E2E testing

### Frontend Commands
```bash
yarn start:frontend    # Start dev server
yarn build:frontend    # Build for production
yarn workspace frontend lint        # Run linter
yarn workspace frontend test:e2e    # Run E2E tests
```

## Backend

- Node.js 22.x Lambda functions
- AWS SDK v3 for DynamoDB and Cognito
- JavaScript (not TypeScript)
- UUID for ID generation

### Backend Commands
```bash
yarn build:backend     # Copy source to dist, remove .ts files
bash backend/scripts/prepare-lambda-packages.sh  # Package individual functions
```

## Infrastructure

- AWS CDK v2 with TypeScript
- Defines all AWS resources as code
- Single stack deployment

### Infrastructure Commands
```bash
yarn workspace infrastructure build   # Compile TypeScript
yarn workspace infrastructure deploy  # Deploy to AWS
yarn workspace infrastructure diff    # Show changes
```

## Deployment

```bash
yarn deploy            # Full deployment: build backend, deploy infra, deploy frontend, invalidate CDN
yarn deploy:frontend   # Deploy frontend only
yarn invalidate:cdn    # Invalidate CloudFront cache
```

## AWS Services

- API Gateway: REST API endpoints
- Lambda: Serverless functions (Node.js 22.x)
- DynamoDB: NoSQL database with GSIs
- Cognito: User authentication and identity management
- S3: Frontend static hosting
- CloudFront: CDN for frontend distribution
- IAM: Roles and permissions

## Development Tools

- TypeScript 5.x for frontend and infrastructure
- ESLint for code quality
- Playwright for testing
- AWS CLI for deployment scripts
