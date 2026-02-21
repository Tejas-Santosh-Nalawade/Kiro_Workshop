# Product Overview

## Micro Blogging App

A social media platform for sharing short-form content with user authentication, profiles, posts, likes, and follow functionality.

## Core Features

- User authentication and registration via AWS Cognito
- User profiles with display names, bios, and follower counts
- Post creation with 280-character limit
- Feed with sorting options (recent, popular)
- Like/unlike posts
- Follow/unfollow users
- Profile pages showing user posts and stats

## Architecture

Full-stack serverless application deployed on AWS:
- Frontend: React SPA hosted on S3 + CloudFront
- Backend: Lambda functions behind API Gateway
- Database: DynamoDB tables for users, posts, likes, follows
- Auth: AWS Cognito User Pools and Identity Pools

## User Experience

Social media-inspired interface with purple accent colors, rounded elements, and clean white cards on light gray backgrounds. Mobile-first responsive design optimized for content discovery and engagement.
