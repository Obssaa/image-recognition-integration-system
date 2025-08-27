---
name: API Integration Issue
about: Report issues with external API integrations or image recognition services
title: "[API]: "
labels: ["api", "integration", "needs-triage"]
assignees: ''
---

## API Information

**Which API/Service is affected?**
- [ ] Image recognition API endpoint
- [ ] Custom API integration
- [ ] File upload/processing API
- [ ] Other: [specify]

**API Endpoint:** [e.g., https://api.example.com/v1/recognize]

## Configuration Details

**setup.json Configuration:**
```json
{
  "apiUrl": "your-api-url-here",
  "apiKey": "redacted",
  "other-config": "values"
}
```

**Are you using:**
- [ ] Default IRIS API configuration
- [ ] Custom API endpoint
- [ ] Self-hosted API service
- [ ] Third-party service

## Issue Description

A clear description of the API integration issue you're experiencing.

## Request/Response Information

**Sample Request:**
```http
POST /api/endpoint HTTP/1.1
Content-Type: application/json

{
  "sample": "request data"
}
```

**Expected Response:**
```json
{
  "expected": "response format"
}
```

**Actual Response:**
```json
{
  "actual": "response received"
}
```

**HTTP Status Code:** [e.g., 200, 400, 500]

## Error Details

**Error Messages:**
```
Paste any error messages here
```

**Network Logs:**
```
Include relevant network logs or browser developer tools output
```

## Authentication

**Authentication Method:**
- [ ] API Key
- [ ] Bearer Token
- [ ] Basic Auth
- [ ] OAuth
- [ ] None
- [ ] Other: [specify]

**Is authentication working correctly?**
- [ ] Yes
- [ ] No
- [ ] Unsure

## Image Processing Details

**If this is related to image recognition:**

**Image Format:** [e.g., JPEG, PNG, WebP]
**Image Size:** [e.g., 1920x1080, file size in MB]
**Image Source:** 
- [ ] Camera capture
- [ ] File upload
- [ ] URL/link

**Does the issue occur with:**
- [ ] All images
- [ ] Specific image formats
- [ ] Large images only
- [ ] Small images only
- [ ] Certain image content

## Reproducibility

**How often does this issue occur?**
- [ ] Always
- [ ] Sometimes
- [ ] Rarely
- [ ] Only with specific conditions

**Steps to reproduce:**
1. Configure API with [settings]
2. Attempt to [action]
3. Observe [result]

## Environment

**IRIS Version:** [e.g., 1.3.0]
**Platform:** 
- [ ] Web
- [ ] iOS
- [ ] Android

**Network Conditions:**
- [ ] WiFi
- [ ] Mobile data
- [ ] Slow connection
- [ ] Normal connection

## API Documentation

**Link to API documentation:** [if available]

**API Version:** [if applicable]

## Workarounds

Have you found any workarounds for this API integration issue?

## Additional Context

Any other relevant information about the API integration:
- Rate limiting issues?
- CORS problems?
- Timeout settings?
- Payload size limits?