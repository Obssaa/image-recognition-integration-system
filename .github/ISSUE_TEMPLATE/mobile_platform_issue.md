---
name: Mobile Platform Issue
about: Report issues specific to mobile platforms (iOS/Android via Capacitor)
title: "[Mobile]: "
labels: ["mobile", "capacitor", "ios", "android"]
assignees: ''
---

## Mobile Issue Description

A clear and concise description of the mobile platform issue.

## Platform Information

**Target Platform:**
- [ ] iOS
- [ ] Android
- [ ] Both

**Device Type:**
- [ ] Physical Device
- [ ] Simulator/Emulator

**Device Details:**
- **Device Model:** _____
- **OS Version:** _____
- **IRIS App Version:** _____
- **Capacitor Version:** _____

## Issue Type

- [ ] Camera/Image Capture
- [ ] File System Access
- [ ] Network/API Communication
- [ ] UI/UX Rendering
- [ ] Performance
- [ ] Permissions
- [ ] Build/Deployment
- [ ] Plugin Integration
- [ ] Other: _____

## Steps to Reproduce

1. Build the app: `npm run build && npm run export`
2. Sync with Capacitor: `npx cap copy`
3. Open in native IDE: `npx cap open ios` or `npx cap open android`
4. Run on device/simulator
5. Perform the action that causes the issue

## Expected Behavior

A clear and concise description of what you expected to happen on mobile.

## Actual Behavior

A clear and concise description of what actually happened on mobile.

## Build Configuration

**Capacitor Config (`capacitor.config.ts`):**
```typescript
// Paste relevant configuration here
```

**Platform-specific Settings:**
- **iOS:** Any custom iOS settings?
- **Android:** Any custom Android settings?

## Native IDE Information

**iOS (Xcode):**
- Xcode Version: _____
- iOS Deployment Target: _____
- Any build errors or warnings?

**Android (Android Studio):**
- Android Studio Version: _____
- Target SDK: _____
- Minimum SDK: _____
- Any build errors or warnings?

## Permissions

**iOS Permissions:**
- [ ] Camera access granted
- [ ] Photo library access granted
- [ ] Network access allowed

**Android Permissions:**
- [ ] Camera permission granted
- [ ] Storage permission granted
- [ ] Internet permission granted

## Debug Information

**Console Logs:**
```
Paste relevant console logs from the mobile app
```

**Native Logs:**
- **iOS:** Xcode console logs
- **Android:** Android Studio logcat

**Network Requests:**
- Are API calls working on mobile?
- Any CORS or network issues?

## Comparison with Web

- Does this issue occur on web browsers?
- Is the behavior different between web and mobile?

## Screenshots/Videos

If applicable, add screenshots or videos showing the issue on mobile.

## Possible Solutions

- [ ] Check Capacitor plugin versions
- [ ] Verify platform-specific permissions
- [ ] Test on different device/OS version
- [ ] Check native build configuration
- [ ] Verify API endpoint accessibility from mobile

## Additional Context

Add any other context about the mobile platform issue here.