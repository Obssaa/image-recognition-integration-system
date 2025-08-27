---
name: API Integration Issue
about: Report issues related to image search API integration or backend communication
title: "[API]: "
labels: ["api", "integration", "backend"]
assignees: ''
---

## API Issue Description

A clear and concise description of the API integration problem.

## API Configuration

**Current API Endpoint:** (from `setup.json`)
```json
"imageApiUrl": "http://your-api-endpoint/search"
```

**API Backend Type:**
- [ ] Custom implementation
- [ ] Third-party service (e.g., Google Vision, AWS Rekognition)
- [ ] Open-source solution (e.g., TensorFlow Serving)
- [ ] Other: _____

## Issue Type

- [ ] Connection/Network Error
- [ ] Authentication/Authorization Error
- [ ] Request Format Error
- [ ] Response Parsing Error
- [ ] Performance/Slow Response
- [ ] Rate Limiting
- [ ] CORS Issues
- [ ] Other: _____

## Steps to Reproduce

1. Configure API endpoint in `setup.json`
2. Capture or upload an image
3. Submit for search
4. Observe the error

## Expected API Behavior

Describe what you expected the API to return or how it should behave.

## Actual API Behavior

Describe what actually happened, including any error messages.

## Request Details

**Request Method:** POST
**Request Headers:**
```
Content-Type: application/json
```

**Request Body Example:**
```json
{
  "image": "base64_encoded_image_data",
  "options": {}
}
```

## Response Details

**HTTP Status Code:** _____
**Response Headers:**
```
Content-Type: application/json
```

**Response Body:**
```json
{
  "error": "Error message here"
}
```

## Environment Information

**Platform:**
- [ ] Web (Browser)
- [ ] iOS (Capacitor)
- [ ] Android (Capacitor)

**Network Environment:**
- [ ] Local development
- [ ] Production
- [ ] Behind corporate firewall
- [ ] Mobile network

## Debugging Information

**Browser Network Tab (if applicable):**
- Request URL: _____
- Request Method: _____
- Status Code: _____
- Response Time: _____

**Console Logs:**
```
Paste relevant console logs here
```

## Test Data

**Test Image:**
- Format: _____
- Size: _____
- Content: _____ (describe what the image contains)

**API Credentials:**
- Are you using API keys or authentication tokens?
- Are the credentials properly configured?

## Possible Solutions

- [ ] Check API endpoint URL
- [ ] Verify API credentials
- [ ] Check network connectivity
- [ ] Validate request format
- [ ] Check CORS configuration
- [ ] Verify API service status

## Additional Context

Add any other context about the API integration issue here.