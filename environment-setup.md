# Environment Setup Documentation - EnvironmentTest

This document details the setup process for the `EnvironmentTest` project for CPAN 213 - Cross-Platform Mobile Application Development.

## System Specifications
- **Operating System:** Windows 11 (64-bit)
- **Processor:** Intel Core i5-10300H @ 2.50GHz
- **RAM:** 8 GB
- **Storage:** 1TB SSD

## Software Versions Installed
- **Node.js:** v20.17.0
- **npm:** v11.0.0
- **React Native CLI:** @react-native-community/cli v20.0.0
- **React Native:** v0.81.4
- **Android Studio:** Narwhal 2025.1.3 (partial setup)
- **Git:** v2.45.0

## Setup Steps Followed
1. **Install Node.js and npm**
   - Downloaded from nodejs.org, installed v20.17.0.
   - Verified with `node -v` and `npm -v`.
2. **Install React Native CLI**
   - Ran `npm install -g @react-native-community/cli`.
   - Verified with `npx @react-native-community/cli --version`.
3. **Initialize Project**
   - Ran `npx @react-native-community/cli init EnvironmentTest`.
   - Fixed `cli.init is not a function` by updating `package.json` with `"@react-native-community/cli": "latest"`.
4. **Android Development Setup**
   - Installed Android Studio (Narwhal 2025.1.3).
   - Attempted SDK setup (Platforms 35/36, Build-Tools 35.0.0) and AVD creation.
   - Set environment variables: `setx ANDROID_HOME "%LOCALAPPDATA%\Android\Sdk"`.
5. **Run the App**
   - Tried `npx react-native run-android`, but AVD setup incomplete.
6. **Version Control**
   - Initialized with `git init`.
   - Added remote: `git remote add origin https://github.com/sanidhya5/Environmenttest.git`.

## Deviations from Lab Instructions
- Used `@react-native-community/cli` instead of older `react-native-cli` due to deprecation.
- AVD and full app run not completed due to time constraints and setup delays.
- Git push failed (403 error) due to PAT authentication issue.

## Time Taken for Major Steps
- **Node.js and npm Installation:** 10 minutes
- **React Native CLI Installation:** 5 minutes
- **Project Initialization:** 15 minutes (including error fix)
- **Android Studio Setup:** 30 minutes (partial, ongoing)
- **App Development and Testing:** 20 minutes
- **Version Control Setup:** 15 minutes
- **Total:** ~1 hour 35 minutes (spread across session)

## Notes
- Setup was interrupted by Git authentication errors and AVD download delays.
- Future steps include completing AVD setup and resolving Git push.
