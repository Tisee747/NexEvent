# NexEvent

Campus event registration, approval, and management platform built as a monorepo with a Laravel 12 web administration portal and Sanctum REST API alongside a cross-platform Flutter mobile app for students.

## Repository Structure

```text
.
|-- nexevent_web/      # Laravel 12 + PHP 8.2 REST API (Sanctum) and Blade dashboards
`-- nexevent_mobile/   # Flutter + Dart mobile app for student event discovery and tickets
```

## Key Features

- **Authentication & Onboarding**: Login, organization registration, student registration with OTP verification (`/api/send-otp`, `/api/register-student`), and profile management.
- **Organization & Event Management**: Create, edit, and delete campus events, manage internal status and committee members, review registered participants, and mark attendance.
- **Superadmin Moderation**: Review and approve pending event proposals, manage registered organizations, and approve accounts.
- **Student Mobile Experience**: Browse the campus event feed, inspect event locations with interactive maps (`flutter_map`), submit proposals, register for events, and manage digital tickets.

## Tech Stack

- **Web & API (`nexevent_web`)**: PHP 8.2+, Laravel 12, Laravel Sanctum, Blade, Vite
- **Mobile (`nexevent_mobile`)**: Flutter, Dart 3.9+, `http`, `shared_preferences`, `flutter_map`, `image_picker`, `file_picker`

## Local Setup

### 1. Laravel Backend & Web Dashboard

```bash
cd nexevent_web
composer install
cp .env.example .env
php artisan key:generate
# Configure database settings in .env, then run:
php artisan migrate
npm install
npm run build
php artisan serve
```

### 2. Flutter Mobile Client

Update the API base URL in `nexevent_mobile/lib/core/api_constants.dart` to point to your running Laravel server, then run:

```bash
cd nexevent_mobile
flutter pub get
flutter run
```
