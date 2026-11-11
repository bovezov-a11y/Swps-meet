# Meet SWPS

[![CI](https://github.com/bovezov-a11y/Swps-meet/actions/workflows/ci.yml/badge.svg)](https://github.com/bovezov-a11y/Swps-meet/actions/workflows/ci.yml)
![Java 21](https://img.shields.io/badge/Java-21-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot 4](https://img.shields.io/badge/Spring_Boot-4-6DB33F?logo=springboot&logoColor=white)
![React Native](https://img.shields.io/badge/React_Native-Expo-000020?logo=expo&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)

**A mobile app where SWPS University students meet each other:** to find an internship contact, make friends or go
out together. Only people with a verified SWPS email can join, and you only find out someone wants to meet you when
you want to meet them too.

> Unofficial student project. Not affiliated with or endorsed by SWPS University.

<table>
  <tr>
    <td><img src="docs/screenshots/welcome.jpg" alt="Welcome screen" width="180"></td>
    <td><img src="docs/screenshots/discover.jpg" alt="Discover students in the Internships section" width="180"></td>
    <td><img src="docs/screenshots/person.jpg" alt="A matched student's profile" width="180"></td>
    <td><img src="docs/screenshots/matches.jpg" alt="Matches list" width="180"></td>
    <td><img src="docs/screenshots/chat.jpg" alt="Chat with a match" width="180"></td>
  </tr>
  <tr>
    <td align="center"><sub>Sign up with an SWPS email</sub></td>
    <td align="center"><sub>Browse a section</sub></td>
    <td align="center"><sub>It's a match</sub></td>
    <td align="center"><sub>Your matches</sub></td>
    <td align="center"><sub>Chat</sub></td>
  </tr>
</table>

<sub>Screenshots from the Expo web preview with made-up students. On a phone the tab bar sits at the bottom.</sub>

## Highlights

- **Full-stack mobile app:** Spring Boot 4 REST API and an Expo (React Native) client for iOS and Android, sharing
  one TypeScript code base for both platforms.
- **Mutual opt-in by design:** a "want to meet" is invisible until it is returned, so nobody gets unwanted
  messages; Instagram and chat unlock only after a match.
- **Privacy and GDPR built in:** no surname, email or birth date is shown to others, no sensitive data is asked
  for, and students can download all their data or delete their account from the app.
- **Push notifications done safely:** matches and messages publish domain events, and notifications go out through
  Expo's push service only after the database transaction commits.
- **Safety and moderation:** block and report, auto-hiding after 3 reports, and moderator actions that restore a
  profile or suspend an account and log it out immediately.
- **Tested and automated:** 37 backend tests run against PostgreSQL in Testcontainers; CI lints, type-checks and
  bundles the app on every push, and a separate workflow builds an installable Android APK.

## How it works

1. **Sign up with an SWPS email** (`@st.swps.edu.pl` or `@swps.edu.pl`) and type in the 6-digit code from the email.
2. **Create a profile:** first name, date of birth (18+), campus, program, year, and what you are looking for.
   Optional: photos (up to 3), bio, interests, languages and Instagram.
3. **Pick your sections:** 💼 Internships, 🤝 Friends and 🎉 Socialising. Each one is its own list of
   students, and you can be in several.
4. **Say you want to meet someone.** They only find out if they want to meet you too. Then it is a match: you can
   chat and see each other's Instagram.
5. **Get notified** on your phone about new matches and messages; tapping the notification opens the chat.

### Privacy and safety

- Others see your first name and age, never your surname, email or date of birth.
- You only appear in sections you chose, to students who chose them too.
- The app asks for no sensitive data (no gender or orientation). Internship answers are deleted when you leave that
  section.
- Instagram is shown to matches only.
- Block or report anyone. Reporting also blocks. A profile reported by 3 students is hidden until a moderator
  reviews it; moderators can restore it or suspend the account (which logs it out immediately).
- Download a copy of all your data (GDPR right of access) or delete your account in the app; deleting removes
  everything.

## Architecture

```mermaid
flowchart LR
    App["Expo app (React Native)<br/>iOS · Android · web preview<br/>Expo Router, TanStack Query"]
    subgraph API["Spring Boot 4 API"]
        Auth["auth · account<br/>JWT, email codes"]
        Core["profile · discovery ·<br/>connection · safety"]
        Push["notification<br/>after-commit listener"]
    end
    DB[("PostgreSQL<br/>Flyway migrations")]
    Photos[("Photo storage")]
    Mail["SMTP<br/>Mailpit locally"]
    Expo["Expo push service"]

    App -- "REST / JSON" --> Auth
    App -- "REST / JSON" --> Core
    Core -- JPA --> DB
    Core --> Photos
    Auth -- "6-digit codes" --> Mail
    Core -- "MatchCreated, MessageSent" --> Push
    Push --> Expo -- "notifications" --> App
```

### Design decisions

- **Packages by feature:** `auth`, `account`, `profile`, `discovery`, `connection`, `safety`, `notification`,
  `admin`, each with its own controller, service and repository.
- **Visibility rules in one place:** an `Audience` class decides which sections two students share, so discovery,
  profiles and photos all apply the same rule.
- **Events instead of direct calls:** the connection code doesn't know notifications exist; it publishes
  `MatchCreated` and `MessageSent`, and a transactional listener sends pushes in the background only once the data
  is saved.
- **Chat over polling for now:** TanStack Query refreshes an open chat every few seconds, which keeps the backend
  stateless; WebSockets are on the roadmap.
- **Secure token storage:** the session token lives in the device's secure storage (Keychain / Keystore), and in
  `localStorage` only for the web preview.

## Project layout

| Folder      | What it is                                                                 |
|-------------|----------------------------------------------------------------------------|
| `backend/`  | Spring Boot 4 API (Java 21), PostgreSQL, Flyway, JWT auth                   |
| `mobile/`   | Expo (React Native) app for iOS and Android, Expo Router, TanStack Query    |

The backend reuses the registration, email verification and moderation approach of
[SWPS Hub](https://github.com/bovezov-a11y/swps-hub).

## Running it locally

You need Java 21, Node 22, Docker, and the **Expo Go** app on your phone.

```bash
# 1. Backend (starts PostgreSQL and Mailpit in Docker automatically)
cd backend
./mvnw spring-boot:run
# API on http://localhost:8080, API docs on http://localhost:8080/swagger-ui.html
# Verification emails land in Mailpit: http://localhost:8025

# 2. Mobile app
cd mobile
npm install
cp .env.example .env.local    # put your computer's Wi-Fi IP address in EXPO_PUBLIC_API_URL
npx expo start                # scan the QR code with Expo Go
```

To try the moderator tools, start the backend with `ADMIN_EMAILS=you@swps.edu.pl`; that account can appoint
moderators through `POST /api/admin/moderators`.

### Android APK without an Expo account

The **Android APK** workflow builds an installable APK for an emulator or phone. Run it from the Actions tab
(optionally with the backend URL to bake in) and download the APK from the run's artifacts.

### Push notifications

Push notifications do not work in Expo Go; they need a *development build* of the app (your own version of Expo
Go with Meet SWPS inside). One-time setup:

1. Create a free account at [expo.dev](https://expo.dev/signup).
2. In `mobile/`: `npx eas-cli@latest login`, then `npx eas-cli@latest init`. This adds the project id to `app.json`.
3. Android: `npx eas-cli@latest build --profile development --platform android`, then open the link it prints on
   your phone and install the app. (Push on Android also needs Firebase credentials; EAS walks you through it, see
   [FCM credentials](https://docs.expo.dev/push-notifications/fcm-credentials/).)
   iPhone: the same with `--platform ios`, which needs a paid Apple Developer account.
4. Start the bundler with `npx expo start --dev-client` and open it from the installed app.

Everything else keeps working in Expo Go; the app simply skips notifications there.

### Tests

```bash
cd backend && ./mvnw verify            # API tests on PostgreSQL in Docker (Testcontainers)
cd mobile && npm run lint && npm run typecheck
```

Without Docker, point the backend tests at any empty PostgreSQL database with `SPRING_DATASOURCE_URL`,
`SPRING_DATASOURCE_USERNAME` and `SPRING_DATASOURCE_PASSWORD`.

## Configuration (backend)

| Variable               | Purpose                                                        |
|------------------------|----------------------------------------------------------------|
| `JWT_SECRET`           | Base64 key for signing sessions (`openssl rand -base64 32`). Required in production. |
| `SPRING_DATASOURCE_*`  | PostgreSQL connection                                          |
| `MAIL_HOST`, `MAIL_PORT`, `MAIL_USERNAME`, `MAIL_PASSWORD`, `MAIL_FROM` | SMTP server for verification codes |
| `STORAGE_DIR`          | Where profile photos are stored (mount a volume in production) |
| `ADMIN_EMAILS`         | Comma-separated accounts that get the admin role               |
| `EXPO_ACCESS_TOKEN`    | Only if "enhanced push security" is turned on in the Expo project |
| `CORS_ALLOWED_ORIGINS` | Browser origins allowed to call the API (only the Expo web preview needs it) |

## API overview

| Endpoint | Purpose |
|----------|---------|
| `POST /api/auth/register`, `/verify-email`, `/resend-verification`, `/login` | Sign-up with emailed code, login |
| `GET /api/account`, `DELETE /api/account` | Current account; delete account (password required) |
| `GET /api/account/export` | Everything stored about the student, as a JSON download (GDPR right of access) |
| `GET/PUT /api/profile`, `POST/DELETE /api/profile/photos`, `PUT /api/profile/photos/order` | Own profile and photos |
| `GET /api/discover?intent=FRIENDS&campus=&program=&interest=&page=` | Students in a section |
| `GET /api/profiles/{id}`, `GET /api/photos/{id}` | Another student, as you are allowed to see them |
| `PUT/DELETE /api/likes/{id}?intent=` | Want to meet / take it back |
| `GET /api/matches`, `DELETE /api/matches/{id}`, `GET/POST /api/matches/{id}/messages` | Matches and chat |
| `PUT/DELETE /api/push-tokens` | Register this phone for notifications / stop (on logout) |
| `PUT/DELETE /api/blocks/{id}`, `GET /api/blocks`, `POST /api/reports` | Safety |
| `GET /api/moderation/reports`, `POST /api/moderation/users/{id}/restore` or `/ban` | Moderators |

## Roadmap

- Real-time chat over WebSockets instead of polling
- Group chats or events per section
- Polish and Turkish translations
- Moderator screens in the app, photo moderation, S3 storage for photos
- App Store / Google Play release with EAS Build
