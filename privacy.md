# Privacy Policy for Restock Maps

**Last Updated: January 18, 2026**

## Introduction

Restock Maps ("we," "our," or "us") operates the Restock Maps mobile application (the "App"). This Privacy Policy explains how we collect, use, disclose, and safeguard your information when you use our App.

By using Restock Maps, you agree to the collection and use of information in accordance with this policy.

## Information We Collect

### 1. Personal Information You Provide

**Account Information:**
- Username (custom display name)
- Email address
- Password (encrypted and stored securely via AWS Cognito)

**User-Generated Content:**
- Product stock reports (product name, store location, stock status, quantity, price, notes)
- Photos of products you upload
- Community chat messages
- Reactions and interactions with other users' content
- Profile information and statistics

### 2. Information Collected Automatically

**Location Data:**
- **Real-time location**: We collect your device's precise location when you use the App to:
  - Show nearby stores on the map
  - Calculate distances to stores
  - Enable proximity-based report verification (when you're within 100 meters of a store)
  - Fetch relevant stores in your area
- **Location sharing**: Your location is used in real-time and is NOT continuously tracked in the background
- **Control**: You can disable location access in your device settings, but this will limit map and proximity features

**Device Information:**
- Device type and model
- Operating system version (iOS/Android)
- App version
- Push notification tokens (for sending alerts)
- Platform identifier

**Usage Data:**
- Reports you create, upvote, or downvote
- Stores you view and interact with
- Community channels you participate in
- Products you search for
- App features you use
- Time and date of your interactions

### 3. Photos and Camera Access

- We request camera access to allow you to take photos of products for stock reports
- We request photo library access to allow you to upload existing photos
- Photos are uploaded to our secure Amazon S3 storage and associated with your reports
- Photos may be visible to other users in stock reports

### 4. Push Notifications

- We collect push notification tokens to send you alerts about:
  - New stock reports at nearby stores
  - Upvotes on your reports
  - Giveaway updates
  - Important app announcements
- You can disable push notifications in your device settings

## How We Use Your Information

We use the collected information for:

1. **Core App Functionality:**
   - Display nearby stores and calculate distances
   - Enable report creation and verification
   - Show user profiles, statistics, and leaderboards
   - Facilitate community chat and interactions
   - Manage user accounts and authentication

2. **Gamification & Engagement:**
   - Track points, badges, and trust scores
   - Run giveaways and reward active users
   - Display rankings on leaderboards
   - Award verification points when near stores

3. **Notifications:**
   - Send push notifications about nearby stock reports
   - Notify you when others interact with your content
   - Announce giveaway winners and updates

4. **Improvement & Analytics:**
   - Understand how users interact with the App
   - Identify and fix bugs
   - Improve features and user experience
   - Analyze app performance

5. **Safety & Security:**
   - Prevent fraud and abuse
   - Enforce our Terms of Service
   - Protect user safety and data integrity
   - Moderate user-generated content

## How We Share Your Information

### Information Visible to Other Users

**Public Information:**
- Your username
- Your profile statistics (points, trust score, rank)
- Stock reports you create (including photos, store, product, timestamp)
- Community chat messages
- Your followers and following lists
- Badges you've earned

**Not Shared Publicly:**
- Your email address
- Your precise location (only used for proximity features)
- Your password
- Your device information
- Your push notification tokens

### Third-Party Service Providers

We use trusted third-party services to operate the App:

**AWS (Amazon Web Services):**
- Authentication (AWS Cognito)
- Data storage (DynamoDB)
- Photo storage (Amazon S3)
- API infrastructure (API Gateway, Lambda)
- **AWS Privacy Policy**: https://aws.amazon.com/privacy/

**Expo Push Notification Service:**
- Delivery of push notifications
- **Expo Privacy Policy**: https://expo.dev/privacy

**Apple/Google:**
- App distribution (App Store/Play Store)
- Push notification delivery (APNs/FCM)
- In-app purchases (if applicable)

### Legal Requirements

We may disclose your information if required to:
- Comply with legal obligations (court orders, subpoenas)
- Protect our rights and property
- Prevent fraud or illegal activity
- Protect the safety of users or the public

## Data Security

We implement industry-standard security measures:

- **Encryption**: All data transmitted between your device and our servers uses HTTPS/TLS encryption
- **Authentication**: Passwords are hashed and encrypted via AWS Cognito
- **Access Control**: User data is protected with authentication and authorization checks
- **Secure Storage**: Data stored in AWS services with enterprise-grade security

However, no method of transmission or storage is 100% secure. While we strive to protect your information, we cannot guarantee absolute security.

## Your Data Rights

You have the following rights regarding your data:

### Access & Export
- View your profile, reports, and activity in the App
- Contact us to request a copy of your data

### Correction
- Update your profile information in the App
- Edit or delete reports you've created
- Delete messages you've posted

### Deletion
- Delete your account by contacting us at support@restockmaps.com
- Upon deletion, we will remove your personal information within 30 days
- Some data may be retained for legal or legitimate business purposes (e.g., fraud prevention)

### Opt-Out
- Disable location services in device settings
- Disable push notifications in device settings
- Stop using the App to stop data collection

### Data Portability
- Request a machine-readable copy of your data by contacting us

## Children's Privacy

Restock Maps is not intended for users under 13 years of age. We do not knowingly collect personal information from children under 13. If we discover that a child under 13 has provided us with personal information, we will delete it immediately.

If you are a parent or guardian and believe your child has provided us with personal information, please contact us.

## Data Retention

We retain your information for as long as your account is active or as needed to provide services. Specifically:

- **Account data**: Retained until you delete your account
- **Reports & chat messages**: Retained indefinitely unless you delete them
- **Photos**: Retained in S3 until associated reports are deleted
- **Usage data**: Retained for up to 2 years for analytics
- **Deleted accounts**: Personal data removed within 30 days

## Location Data Details

**What we collect:**
- Latitude and longitude coordinates from your device GPS
- Collected only when the App is open and in use

**How we use it:**
- Display your location on the map (blue dot)
- Calculate distances to stores
- Fetch nearby stores within specified radius
- Enable proximity verification (100m radius detection)
- NOT used for tracking your movements or creating location history

**How to control:**
- Disable location permissions: Settings > Restock Maps > Location > Never
- The App will still work but with limited functionality (no map, no proximity features)

## Push Notification Details

**What we collect:**
- Push notification token from your device

**When we send notifications:**
- New stock reports posted at stores near you
- Someone upvotes or verifies your report
- Giveaway results and updates
- Critical app announcements (rare)

**How to control:**
- Disable all notifications: Settings > Restock Maps > Notifications > Off
- Customize notification types within the App (if available)

## International Data Transfers

Your data is stored on AWS servers located in the United States (US East region). By using the App, you consent to the transfer of your information to the United States.

## Changes to This Privacy Policy

We may update this Privacy Policy from time to time. We will notify you of significant changes by:
- Posting the new Privacy Policy in the App
- Updating the "Last Updated" date at the top
- Sending a push notification (for major changes)

Your continued use of the App after changes constitutes acceptance of the updated Privacy Policy.

## California Privacy Rights (CCPA)

If you are a California resident, you have additional rights:

- **Right to Know**: Request details about personal information we collect
- **Right to Delete**: Request deletion of your personal information
- **Right to Opt-Out**: Opt-out of sale of personal information (we do not sell personal information)
- **Right to Non-Discrimination**: We will not discriminate for exercising your rights

To exercise these rights, contact us at support@restockmaps.com.

## European Privacy Rights (GDPR)

If you are in the European Economic Area (EEA), you have rights under GDPR:

- **Legal basis for processing**: Consent, contract performance, legitimate interests
- **Right to access**: Request a copy of your data
- **Right to rectification**: Correct inaccurate data
- **Right to erasure**: Request deletion of your data
- **Right to restrict processing**: Limit how we use your data
- **Right to data portability**: Receive your data in machine-readable format
- **Right to object**: Object to processing based on legitimate interests
- **Right to withdraw consent**: Withdraw consent at any time

To exercise these rights, contact us at support@restockmaps.com.

## Contact Us

If you have questions about this Privacy Policy or our data practices, contact us:

**Email**: support@restockmaps.com

**Mailing Address**:
Restock Maps LLC
345 E WACKER DR
Chicago, IL 60601
United States

**Response Time**: We aim to respond to all inquiries within 7 business days.

---

## Summary (TL;DR)

**What we collect:**
- Email, username, photos, reports, chat messages
- Your location (only when app is open)
- Device info and usage data

**Why we collect it:**
- Show nearby stores and enable map features
- Let you create reports and chat with community
- Send you notifications about nearby stock
- Run giveaways and leaderboards

**What we share:**
- Your username, reports, and messages are public to other users
- We do NOT sell your data to third parties
- We use AWS and Expo for infrastructure

**Your rights:**
- Delete your account anytime
- Disable location or notifications in settings
- Request a copy of your data
- Contact us with questions

By using Restock Maps, you agree to this Privacy Policy.
