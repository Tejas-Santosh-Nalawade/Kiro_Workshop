# Requirements Document

## Introduction

This document defines the requirements for adding comment functionality to posts in the micro blogging application. Users will be able to view comments on posts, add their own comments, and delete comments they have authored. This feature enhances user engagement by enabling conversations around posted content.

## Glossary

- **Comment_System**: The subsystem responsible for managing comments on posts
- **Comment**: A text-based response to a post, authored by an authenticated user
- **Post**: A short-form content item created by a user (existing system entity)
- **Comment_Author**: The authenticated user who created a comment
- **Post_Author**: The authenticated user who created the post being commented on
- **Feed**: The user interface displaying posts and their associated content
- **API**: The backend REST API Gateway endpoints
- **CommentsTable**: The DynamoDB table storing comment records
- **Comment_ID**: A unique identifier for each comment (UUID format)

## Requirements

### Requirement 1: View Comments on Posts

**User Story:** As a user, I want to view comments on posts in my feed, so that I can read conversations and responses to content.

#### Acceptance Criteria

1. WHEN a post is displayed in the Feed, THE Comment_System SHALL retrieve all comments associated with that post
2. THE Comment_System SHALL display comments in chronological order with oldest comments first
3. THE Comment_System SHALL display the Comment_Author username for each comment
4. THE Comment_System SHALL display the comment text content for each comment
5. THE Comment_System SHALL display the creation timestamp for each comment
6. WHEN a post has zero comments, THE Comment_System SHALL display an empty comments section

### Requirement 2: Add Comments to Posts

**User Story:** As an authenticated user, I want to add comments to posts, so that I can participate in conversations and respond to content.

#### Acceptance Criteria

1. WHEN an authenticated user submits a comment, THE API SHALL create a comment record in the CommentsTable
2. THE Comment_System SHALL associate each comment with the Post_ID of the target post
3. THE Comment_System SHALL associate each comment with the Comment_Author user ID
4. THE Comment_System SHALL generate a unique Comment_ID for each new comment
5. THE Comment_System SHALL record the creation timestamp for each comment
6. WHEN a comment is successfully created, THE Comment_System SHALL display the new comment in the post's comment section
7. THE Comment_System SHALL limit comment text to 500 characters maximum
8. IF comment text exceeds 500 characters, THEN THE API SHALL return a validation error
9. IF comment text is empty, THEN THE API SHALL return a validation error

### Requirement 3: Delete Own Comments

**User Story:** As a user, I want to delete my own comments, so that I can remove content I no longer want displayed.

#### Acceptance Criteria

1. WHEN a Comment_Author views their own comment, THE Comment_System SHALL display a delete option
2. WHEN a Comment_Author requests deletion of their comment, THE API SHALL remove the comment record from the CommentsTable
3. THE API SHALL verify the requesting user is the Comment_Author before deletion
4. IF the requesting user is not the Comment_Author, THEN THE API SHALL return an authorization error
5. WHEN a comment is successfully deleted, THE Comment_System SHALL remove the comment from the display
6. IF a comment does not exist, THEN THE API SHALL return a not found error

### Requirement 4: Comment Data Persistence

**User Story:** As a system administrator, I want comments stored reliably, so that user conversations are preserved.

#### Acceptance Criteria

1. THE API SHALL store each comment with the following attributes: Comment_ID, Post_ID, user ID, comment text, and creation timestamp
2. THE CommentsTable SHALL use Comment_ID as the primary key
3. THE CommentsTable SHALL maintain a Global Secondary Index on Post_ID for efficient comment retrieval by post
4. WHEN a post is deleted, THE API SHALL delete all associated comments from the CommentsTable
5. THE API SHALL ensure comment records are written durably to the CommentsTable before returning success

### Requirement 5: Comment API Endpoints

**User Story:** As a frontend developer, I want REST API endpoints for comment operations, so that I can integrate comment functionality into the user interface.

#### Acceptance Criteria

1. THE API SHALL provide a GET endpoint at `/posts/{postId}/comments` that returns all comments for a post
2. THE API SHALL provide a POST endpoint at `/posts/{postId}/comments` that creates a new comment
3. THE API SHALL provide a DELETE endpoint at `/comments/{commentId}` that deletes a specific comment
4. WHEN the GET endpoint is called, THE API SHALL return comments sorted by creation timestamp in ascending order
5. WHEN the POST endpoint is called, THE API SHALL require authentication
6. WHEN the DELETE endpoint is called, THE API SHALL require authentication
7. THE API SHALL return appropriate HTTP status codes for success and error conditions

### Requirement 6: Comment Count Display

**User Story:** As a user, I want to see the number of comments on each post, so that I can identify posts with active discussions.

#### Acceptance Criteria

1. WHEN a post is displayed, THE Comment_System SHALL display the total count of comments
2. WHEN a comment is added, THE Comment_System SHALL increment the displayed comment count
3. WHEN a comment is deleted, THE Comment_System SHALL decrement the displayed comment count
4. THE Comment_System SHALL display "0 comments" when a post has no comments
5. THE Comment_System SHALL display "1 comment" when a post has exactly one comment
6. THE Comment_System SHALL display "N comments" when a post has multiple comments

### Requirement 7: Authentication and Authorization

**User Story:** As a system administrator, I want comment operations properly secured, so that only authenticated users can interact with comments appropriately.

#### Acceptance Criteria

1. THE API SHALL require valid Cognito authentication tokens for POST and DELETE operations
2. THE API SHALL allow unauthenticated access to GET operations for viewing comments
3. WHEN an unauthenticated user attempts to create a comment, THE API SHALL return an authentication error
4. WHEN an unauthenticated user attempts to delete a comment, THE API SHALL return an authentication error
5. THE API SHALL extract the user ID from the authentication token for comment creation and deletion operations

### Requirement 8: Error Handling

**User Story:** As a user, I want clear error messages when comment operations fail, so that I understand what went wrong.

#### Acceptance Criteria

1. WHEN a comment operation fails due to validation, THE API SHALL return a descriptive error message
2. WHEN a comment operation fails due to authorization, THE API SHALL return a 403 status code
3. WHEN a comment operation fails due to authentication, THE API SHALL return a 401 status code
4. WHEN a requested comment does not exist, THE API SHALL return a 404 status code
5. WHEN a requested post does not exist, THE API SHALL return a 404 status code
6. IF the CommentsTable is unavailable, THEN THE API SHALL return a 503 status code with an appropriate error message
