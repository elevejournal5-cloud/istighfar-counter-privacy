# Privacy Policy for Istighfar Counter

**Last Updated: February 2026**

## Introduction

Welcome to Istighfar Counter (\"we\", \"our\", \"the app\"). We respect your privacy and are committed to protecting your personal data. This privacy policy explains how we handle information when you use our mobile application.

**Simple Summary**: We don't sell your data. We don't track you. We don't show ads. We only store what's needed to make the app work for you.

## Information We Collect

### 1. Dhikr Count Data
- Your daily dhikr counts per dhikr type
- Goals you set
- Streak information
- Dates of activity

**Purpose**: To track your progress and provide statistics.
**Storage**: Stored on our secure servers (MongoDB) tied to an anonymous user ID generated on your device.

### 2. App Preferences
- Theme color choice
- Selected dhikr
- Reminder notification settings
- Premium status

**Purpose**: To remember your preferences across app sessions.
**Storage**: Local device storage + our servers.

### 3. Purchase Information
- Premium upgrade purchase status ($2.99 one-time)
- Transaction ID (from Apple/Google/RevenueCat)

**Purpose**: To validate your premium access.
**Storage**: Processed by RevenueCat and Apple/Google Pay. We only receive confirmation that you purchased, not your payment details.

### 4. Device Permissions
- **Notifications** (optional): Only if you enable daily reminders
- **No camera access**
- **No microphone access**
- **No location access**
- **No contacts access**

## Information We DO NOT Collect

❌ Your name, email, or phone number (unless you contact support)
❌ Your location or address
❌ Your contacts or social media data
❌ Your browsing history or other apps used
❌ Any advertising identifiers (IDFA, AAID)
❌ Personal identifiable information

## Third-Party Services

We use the following services to operate the app:

### RevenueCat
**Purpose**: Process in-app purchases for premium features.
**Data shared**: Anonymous user ID, purchase events.
**Privacy Policy**: https://www.revenuecat.com/privacy

### Apple App Store / Google Play Store
**Purpose**: Payment processing for the $2.99 premium upgrade.
**Data shared**: Payment details (handled entirely by Apple/Google - we never see them).
**Privacy Policies**:
- Apple: https://www.apple.com/legal/privacy
- Google: https://policies.google.com/privacy

## How We Use Your Data

- ✅ To provide the counter functionality
- ✅ To track your streaks and statistics
- ✅ To save your preferences
- ✅ To send daily reminders (only if you enable them)
- ✅ To validate your premium purchase

We **do not**:
- ❌ Sell your data
- ❌ Share with advertisers
- ❌ Use for marketing
- ❌ Build behavioral profiles

## Data Security

- 🔒 All data transmitted over HTTPS encryption
- 🔒 Server-side data stored in secure MongoDB databases
- 🔒 Industry-standard security practices
- 🔒 Regular security audits

## Data Retention

- **Active users**: We keep your data as long as you use the app.
- **Deletion**: To delete your data, contact us (see below). We'll delete within 30 days.
- **Account inactivity**: After 2 years of no activity, we may anonymize your data.

## Children's Privacy

Istighfar Counter is suitable for all ages. We do not knowingly collect personal information from children under 13. If you're a parent and believe your child has provided data, please contact us.

## Your Rights

Under GDPR and other privacy laws, you have the right to:
- 📄 Request a copy of your data
- ✏️ Correct inaccurate information
- 🗑️ Request deletion of your data
- 🛑 Withdraw consent for data processing
- 📤 Export your data

To exercise these rights, contact: **elevejournal5@gmail.com**

## Changes to This Policy

We may update this privacy policy occasionally. We'll notify you of significant changes through the app. The \"Last Updated\" date at the top reflects the latest version.

## Contact Us

For privacy questions or concerns:
- 📧 Email: **elevejournal5@gmail.com**

## Islamic Consideration

As an Islamic app, we are particularly committed to:
- Respecting the sacred nature of your spiritual practice
- Ensuring no haram (forbidden) content or advertising
- Protecting the privacy of your worship and dhikr

May Allah bless your efforts in remembrance. 🤲

---

**This policy was last updated on February 2026.**
**Istighfar Counter is an independent app not affiliated with any mosque, organization, or religious authority.**
"
Observation: Create successful: /app/store_assets/privacy_policy.md

Fetching debug logs for expo

==> /var/log/supervisor/expo.err.log <==
  'premium',
  'settings',
  'stats',
  'components/DhikrHeader',
  'components/RamadanCard',
  'components/SpiritualBanner',
  'components/StreakCard'
] 
λ  WARN  [Layout children]: No route named "context/DhikrContext" exists in nested children: [
  'dhikr',
  'index',
  'premium',
  'settings',
  'stats',
  'components/DhikrHeader',
  'components/RamadanCard',
  'components/SpiritualBanner',
  'components/StreakCard'
] 
λ  WARN  props.pointerEvents is deprecated. Use style.pointerEvents 

==> /var/log/supervisor/expo.out.log <==
env: export EXPO_TUNNEL_SUBDOMAIN EXPO_PACKAGER_HOSTNAME EXPO_PUBLIC_BACKEND_URL EXPO_USE_FAST_RESOLVER METRO_CACHE_ROOT EXPO_PUBLIC_REVENUECAT_API_KEY
Starting project at /app/frontend
Fast resolver is enabled.
Metro is running in CI mode, reloads are disabled. Remove CI=true to enable watch mode.
Starting Metro Bundler
Tunnel connected.
Tunnel ready.
Waiting on http://localhost:3000
Logs for your project will appear below.
Web node_modules/expo-router/entry.js ░░░░░░░░░░░░░░░░  0.0% (0/1)
λ Bundled 3290ms node_modules/expo-router/node/render.js (1109 modules)
Web node_modules/expo-router/entry.js ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓░ 94.3% (1116/1149)
Web Bundled 5292ms node_modules/expo-router/entry.js (1149 modules)
Web node_modules/expo-router/entry.js ░░░░░░░░░░░░░░░░  0.0% (0/1)
λ Bundled 30ms node_modules/expo-router/node/render.js (1 module)
Web Bundled 953ms node_modules/expo-router/entry.js (1 module)
λ Bundled 24ms node_modules/expo-router/node/render.js (1 module)
Web Bundled 405ms node_modules/expo-router/entry.js (1 module)
Web Bundled 1334ms node_modules/expo-router/entry.js (1062 modules)
 LOG  [web] Logs will appear in the browser console


Fetching debug logs for backend

==> /var/log/supervisor/backend.err.log <==
WARNING:  WatchFiles detected changes in 'server.py'. Reloading...
INFO:     Shutting down
INFO:     Waiting for application shutdown.
INFO:     Application shutdown complete.
INFO:     Finished server process [850]
INFO:     Started server process [1794]
INFO:     Waiting for application startup.
INFO:     Application startup complete.
INFO:     Will watch for changes in these directories: ['/app/backend']
INFO:     Uvicorn running on http://0.0.0.0:8001 (Press CTRL+C to quit)
INFO:     Started reloader process [145] using WatchFiles
INFO:     Started server process [176]
INFO:     Waiting for application startup.
INFO:     Application startup complete.
INFO:     Will watch for changes in these directories: ['/app/backend']
INFO:     Uvicorn running on http://0.0.0.0:8001 (Press CTRL+C to quit)
INFO:     Started reloader process [122] using WatchFiles
INFO:     Started server process [158]
INFO:     Waiting for application startup.
INFO:     Application startup complete.

==> /var/log/supervisor/backend.out.log <==
INFO:     10.227.1.66:53088 - "GET /api/count/today?dhikr_id=subhanallah HTTP/1.1" 200 OK
INFO:     10.227.2.194:55062 - "GET /api/settings HTTP/1.1" 200 OK
INFO:     10.227.1.66:53088 - "GET /api/count/streak?dhikr_id=subhanallah HTTP/1.1" 200 OK
INFO:     10.227.1.66:53088 - "GET /api/count/streak?dhikr_id=subhanallah HTTP/1.1" 200 OK
INFO:     10.227.2.194:32860 - "GET /api/premium/status HTTP/1.1" 200 OK
INFO:     10.227.1.66:42372 - "GET /api/count/today?dhikr_id=istighfar HTTP/1.1" 200 OK
INFO:     10.227.2.194:32860 - "GET /api/settings HTTP/1.1" 200 OK
INFO:     10.227.1.66:42372 - "GET /api/settings HTTP/1.1" 200 OK
INFO:     10.227.2.194:32860 - "GET /api/count/streak?dhikr_id=subhanallah HTTP/1.1" 200 OK
INFO:     10.227.1.66:42372 - "GET /api/count/today?dhikr_id=subhanallah HTTP/1.1" 200 OK
INFO:     10.227.2.194:32860 - "GET /api/count/streak?dhikr_id=subhanallah HTTP/1.1" 200 OK
INFO:     10.227.2.194:32860 - "GET /api/count/streak?dhikr_id=subhanallah HTTP/1.1" 200 OK
INFO:     10.227.2.194:44208 - "GET /api/count/today?dhikr_id=istighfar HTTP/1.1" 200 OK
INFO:     10.227.2.194:44208 - "GET /api/premium/status HTTP/1.1" 200 OK
INFO:     10.227.2.194:44208 - "GET /api/settings HTTP/1.1" 200 OK
INFO:     10.227.2.194:44208 - "GET /api/settings HTTP/1.1" 200 OK
INFO:     10.227.1.66:40496 - "GET /api/count/today?dhikr_id=subhanallah HTTP/1.1" 200 OK
INFO:     10.227.1.66:40496 - "GET /api/count/streak?dhikr_id=subhanallah HTTP/1.1" 200 OK
INFO:     10.227.1.66:40496 - "GET /api/count/streak?dhikr_id=subhanallah HTTP/1.1" 200 OK
INFO:     10.227.1.66:40496 - "GET /api/count/streak?dhikr_id=subhanallah HTTP/1.1" 200 OK


Fetching debug logs for mongodb

tail: cannot open '/var/log/supervisor/mongodb*.log' for reading: No such file or directory
