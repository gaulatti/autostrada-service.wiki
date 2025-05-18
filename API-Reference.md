# Autostrada API Reference

This document provides a comprehensive reference for the Autostrada service API endpoints. The API serves as the backbone of the web performance monitoring platform, enabling the frontend, plugin, and other components to interact with the system.

## Overview

The Autostrada API is built on NestJS and exposes RESTful endpoints that follow standard HTTP conventions. The API is secured using JWT-based authentication via AWS Cognito and implements role-based access control.

## Base URL

In production: `https://api.autostrada.example.com/v1`
In development: `http://localhost:3000/v1`

## Authentication

All API endpoints (except for public health checks) require authentication. The API uses JWT tokens issued by AWS Cognito:

1. Obtain a JWT token by authenticating with Cognito
2. Include the token in the Authorization header of your requests:
   `Authorization: Bearer <token>`

## API Endpoints

### Performance Scans

#### GET `/scans`

Retrieves a paginated list of performance scans.

**Query Parameters:**
- `page` (optional): Page number (default: 1)
- `limit` (optional): Number of items per page (default: 20)
- `targetId` (optional): Filter by target ID
- `status` (optional): Filter by scan status (pending, running, completed, failed)
- `startDate` (optional): Filter scans after this date (ISO format)
- `endDate` (optional): Filter scans before this date (ISO format)

**Response:**
```json
{
  "items": [
    {
      "id": "scan-123",
      "targetId": "target-456",
      "status": "completed",
      "scheduledAt": "2025-04-15T08:00:00Z",
      "startedAt": "2025-04-15T08:00:05Z",
      "completedAt": "2025-04-15T08:00:45Z",
      "performance": {
        "mobile": 85,
        "desktop": 92
      },
      "metrics": {
        "firstContentfulPaint": 1.2,
        "speedIndex": 2.5,
        "largestContentfulPaint": 2.8,
        "timeToInteractive": 3.5,
        "totalBlockingTime": 0.2,
        "cumulativeLayoutShift": 0.05
      }
    }
    // More scan items...
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "totalItems": 45,
    "totalPages": 3
  }
}
```

#### GET `/scans/:id`

Retrieves detailed information about a specific scan.

**URL Parameters:**
- `id`: The ID of the scan to retrieve

**Response:**
```json
{
  "id": "scan-123",
  "targetId": "target-456",
  "status": "completed",
  "scheduledAt": "2025-04-15T08:00:00Z",
  "startedAt": "2025-04-15T08:00:05Z",
  "completedAt": "2025-04-15T08:00:45Z",
  "performance": {
    "mobile": 85,
    "desktop": 92
  },
  "metrics": {
    "firstContentfulPaint": 1.2,
    "speedIndex": 2.5,
    "largestContentfulPaint": 2.8,
    "timeToInteractive": 3.5,
    "totalBlockingTime": 0.2,
    "cumulativeLayoutShift": 0.05
  },
  "lighthouse": {
    "mobile": {
      "reportUrl": "https://s3.example.com/scans/scan-123/mobile-report.json"
    },
    "desktop": {
      "reportUrl": "https://s3.example.com/scans/scan-123/desktop-report.json"
    }
  },
  "recommendations": [
    {
      "id": "rec-789",
      "category": "performance",
      "impact": "high",
      "title": "Optimize images",
      "description": "Serve images in modern formats and optimize them to reduce payload size."
    }
    // More recommendations...
  ]
}
```

#### POST `/scans`

Creates a new on-demand scan.

**Request Body:**
```json
{
  "targetId": "target-456"
}
```

**Response:**
```json
{
  "id": "scan-789",
  "targetId": "target-456",
  "status": "pending",
  "scheduledAt": "2025-04-16T10:30:00Z"
}
```

### Website Targets

#### GET `/targets`

Retrieves a paginated list of website targets.

**Query Parameters:**
- `page` (optional): Page number (default: 1)
- `limit` (optional): Number of items per page (default: 20)
- `projectId` (optional): Filter by project ID
- `status` (optional): Filter by target status (active, archived)

**Response:**
```json
{
  "items": [
    {
      "id": "target-456",
      "projectId": "proj-123",
      "url": "https://example.com",
      "name": "Example Website",
      "status": "active",
      "createdAt": "2025-02-10T15:30:00Z",
      "updatedAt": "2025-03-01T09:45:00Z",
      "scanSchedule": {
        "frequency": "daily",
        "timeOfDay": "08:00",
        "timezone": "UTC"
      }
    }
    // More target items...
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "totalItems": 12,
    "totalPages": 1
  }
}
```

#### GET `/targets/:id`

Retrieves detailed information about a specific target.

**URL Parameters:**
- `id`: The ID of the target to retrieve

**Response:**
```json
{
  "id": "target-456",
  "projectId": "proj-123",
  "url": "https://example.com",
  "name": "Example Website",
  "status": "active",
  "createdAt": "2025-02-10T15:30:00Z",
  "updatedAt": "2025-03-01T09:45:00Z",
  "scanSchedule": {
    "frequency": "daily",
    "timeOfDay": "08:00",
    "timezone": "UTC"
  },
  "latestScan": {
    "id": "scan-123",
    "status": "completed",
    "completedAt": "2025-04-15T08:00:45Z",
    "performance": {
      "mobile": 85,
      "desktop": 92
    }
  },
  "tags": [
    "production",
    "e-commerce"
  ]
}
```

#### POST `/targets`

Creates a new website target.

**Request Body:**
```json
{
  "projectId": "proj-123",
  "url": "https://example.com",
  "name": "Example Website",
  "scanSchedule": {
    "frequency": "daily",
    "timeOfDay": "08:00",
    "timezone": "UTC"
  },
  "tags": [
    "production",
    "e-commerce"
  ]
}
```

**Response:**
```json
{
  "id": "target-789",
  "projectId": "proj-123",
  "url": "https://example.com",
  "name": "Example Website",
  "status": "active",
  "createdAt": "2025-04-16T10:45:00Z",
  "updatedAt": "2025-04-16T10:45:00Z",
  "scanSchedule": {
    "frequency": "daily",
    "timeOfDay": "08:00",
    "timezone": "UTC"
  },
  "tags": [
    "production",
    "e-commerce"
  ]
}
```

### Projects

#### GET `/projects`

Retrieves a paginated list of projects.

**Query Parameters:**
- `page` (optional): Page number (default: 1)
- `limit` (optional): Number of items per page (default: 20)
- `teamId` (optional): Filter by team ID

**Response:**
```json
{
  "items": [
    {
      "id": "proj-123",
      "teamId": "team-456",
      "name": "Main Website",
      "description": "Corporate website and blog",
      "createdAt": "2025-01-05T09:00:00Z",
      "updatedAt": "2025-03-10T14:30:00Z",
      "targetsCount": 3
    }
    // More project items...
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "totalItems": 5,
    "totalPages": 1
  }
}
```

### Teams

#### GET `/teams`

Retrieves a list of teams the authenticated user belongs to.

**Response:**
```json
{
  "items": [
    {
      "id": "team-456",
      "name": "Engineering",
      "ownerId": "user-123",
      "createdAt": "2024-12-01T10:00:00Z",
      "updatedAt": "2025-02-15T11:20:00Z",
      "projectsCount": 3,
      "membersCount": 8
    }
    // More team items...
  ]
}
```

### Users

#### GET `/users/me`

Retrieves information about the authenticated user.

**Response:**
```json
{
  "id": "user-123",
  "email": "john.doe@example.com",
  "firstName": "John",
  "lastName": "Doe",
  "createdAt": "2024-11-15T09:30:00Z",
  "updatedAt": "2025-03-20T15:45:00Z",
  "teams": [
    {
      "id": "team-456",
      "name": "Engineering",
      "role": "admin"
    },
    {
      "id": "team-789",
      "name": "Marketing",
      "role": "member"
    }
  ]
}
```

## Error Handling

The API returns standard HTTP status codes to indicate the success or failure of a request:

- `200 OK`: The request was successful
- `201 Created`: A new resource was successfully created
- `400 Bad Request`: The request was invalid or could not be understood
- `401 Unauthorized`: Authentication credentials are missing or invalid
- `403 Forbidden`: The authenticated user doesn't have permission to access the requested resource
- `404 Not Found`: The requested resource was not found
- `409 Conflict`: The request could not be completed due to a conflict with the current state of the resource
- `422 Unprocessable Entity`: The request was well-formed but could not be processed due to semantic errors
- `500 Internal Server Error`: An unexpected error occurred on the server

Error responses follow this format:

```json
{
  "statusCode": 400,
  "message": "Invalid input data",
  "errors": [
    {
      "field": "url",
      "message": "Must be a valid URL"
    }
  ]
}
```

## Rate Limiting

The API implements rate limiting to prevent abuse. The following headers are included in all responses:

- `X-RateLimit-Limit`: The maximum number of requests allowed in a time window
- `X-RateLimit-Remaining`: The number of requests remaining in the current time window
- `X-RateLimit-Reset`: The time at which the current rate limit window resets (Unix timestamp)

If you exceed the rate limit, you'll receive a `429 Too Many Requests` response.

## Versioning

The API uses versioning in the URL path (e.g., `/v1/scans`). When backwards-incompatible changes are necessary, a new API version will be introduced, and the previous version will be maintained for a deprecation period.

## Pagination

Paginated endpoints return a consistent pagination object with the following properties:

- `page`: The current page number
- `limit`: The number of items per page
- `totalItems`: The total number of items across all pages
- `totalPages`: The total number of pages

## Webhook Notifications

Autostrada can notify external systems about events via webhooks. To set up a webhook:

1. Navigate to the Webhooks section in the dashboard
2. Add a new webhook with a destination URL and select the events to subscribe to
3. Use the provided secret to verify webhook signatures

Webhook payloads include event type, timestamp, and relevant data about the event.
