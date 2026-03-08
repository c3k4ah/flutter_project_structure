# Project Architecture & Structure

This document outlines the architecture, directory structure, and core technologies used in this Flutter project. It is designed to be a reference for developers to ensure consistency across the codebase.

## Directory Structure

The project follows a **Feature-Driven Architecture**, separating cross-cutting concerns from specific business functionalities.

```text
lib/
├── core/               # Shared logic, utilities, and base components
│   ├── constants/      # Global constants (API keys, cache keys, etc.)
│   ├── entities/       # Domain models and common data classes
│   ├── routes/         # Navigation configuration (AutoRoute)
│   ├── sources/        # Data sources (HTTP clients, local storage services)
│   ├── themes/         # Design system, colors, and typography
│   ├── utils/          # Helper functions and extensions
│   └── widgets/        # Reusable UI components
├── features/           # Independent modules organized by functionality
│   ├── feature_name/
│       ├── data/       # API clients and repositories specific to the feature
│       ├── pages/      # UI components and screens
│       └── provider/   # State management (Riverpod Notifiers/Providers)
├── initialization.dart # Global bootstrap and service initialization
├── main.dart           # Application entry point
└── my_app.dart         # Root widget and global configuration
```

---

## Core Technologies & Coding Style

### 1. State Management & Dependency Injection: `flutter_riverpod`
We use Riverpod for reactive state management and as the primary dependency injection (DI) mechanism.

*   **Providers**: Used to expose services (e.g., `remoteClientProvider`).
*   **StateNotifier/Notifier**: Used for complex business logic and UI state transitions.
*   **AsyncValue**: Used to handle loading, error, and data states elegantly.

**Example Pattern:**
```dart
// Provider definition
final featureProvider = StateNotifierProvider<FeatureNotifier, AsyncValue<Data>>((ref) {
  final api = ref.watch(apiProvider);
  return FeatureNotifier(api);
});
```

### 2. Navigation: `auto_route`
Declarative routing system that allows for type-safe navigation and route guards.

*   **AppRouter**: Centralized route mapping.
*   **AutoRouteGenerator**: Automatically generates code for navigation based on annotations (`@RoutePage`).
*   **Guards**: Used for authentication and redirection (e.g., `AuthGuard`).

### 3. Data Modeling: `freezed`
Used for immutable data classes, unions, and pattern matching. It significantly reduces boilerplate for DTOs and App States.

*   **Generated Code**: Use `part 'filename.freezed.dart';` and `part 'filename.g.dart';`.
*   **Unions**: Ideal for representing mutually exclusive states (e.g., AuthResult.user vs AuthResult.error).

### 4. Network: `dio`
A powerful HTTP client for Dart.

*   **Interceptors**: Used for logging (`pretty_dio_logger`) and automatic token refreshing (JWT handling).
*   **BaseOptions**: Configured in `core/sources` with environment variables.

### 5. Service Locator: `get_it`
While Riverpod handles widget-related DI, `get_it` can be used for global singleton services that need to be accessed outside the widget tree (e.g., background tasks or low-level utilities).

### 6. Local Storage: `flutter_secure_storage`
Used for storing sensitive information like JWT tokens, ensuring they are encrypted at rest on both iOS and Android.

---

## Development Workflow

### Code Generation
Since we use `freezed` and `auto_route`, code generation is a key step.
Run the following command to generate the necessary files:

```bash
flutter pub run build_runner build --delete-conflicting-outputs
```

### Environment Configuration
Sensitive values are managed via `.env` files using `flutter_dotenv`.
*   Ensure `.env` is listed in `pubspec.yaml` assets.
*   Never commit the `.env` file to version control.

### Coding Principles
- **Immutability**: Favor `final` variables and `freezed` models.
- **Separation of Concerns**: Keep UI (pages) clean of business logic. Logic should reside in `Notifiers`.
- **DRY (Don't Repeat Yourself)**: Place common logic in `core/utils` or `core/sources`.
- **Naming Convention**: Use descriptive names (e.g., `AuthRepository`, `AuthNotifier`, `LoginPage`).

---

## Data Layer Abstraction

> [!IMPORTANT]
> To ensure scalability and maintainability, the **Data Layer** must remain neutral. Each data source (API, Firebase, local SQLite, etc.) should be accessed through an **Interface (Abstract Class)**.

By using this approach, we can swap the underlying implementation (e.g., changing from a REST API to Firebase, or from shared preferences to a local database) without affecting the rest of the application.

**Example Implementation Pattern:**
```dart
// The Interface (Contract)
abstract class AuthRepository {
  Future<User> login(String email, String password);
}

// Implementation (Specific Source)
class AuthApiRepository implements AuthRepository {
  @override
  Future<User> login(...) { /* ... */ }
}

// Switching to a different source is easy:
class AuthFirebaseRepository implements AuthRepository {
  @override
  Future<User> login(...) { /* ... */ }
}
```

---

## Error Handling & Logging

To maintain a robust application, we follow a centralized error handling strategy:
- **Exceptions**: Use custom exceptions (extending `AppException`) for business logic errors. Avoid using generic `Exception` where possible.
- **Logging**: Use the internal `Log` utility (or `Logger` package) instead of `print()`. Logs should be categorized (e.g., `Log.info`, `Log.warning`, `Log.error`).
- **UI Feedback**: Errors should be caught at the `Notifier` level and exposed to the UI via `AsyncValue.error` or specific state flags to show user-friendly messages (e.g., using `toastification`).

## Naming Conventions

Consistency in naming makes the codebase navigable:
- **Folders**: `snake_case` (e.g., `package_management`).
- **Files**: `snake_case` (e.g., `user_profile_provider.dart`).
- **Classes**: `PascalCase` with descriptive suffixes:
    - `...Page`: For full-screen UI components.
    - `...Widget`: For reusable UI components.
    - `...Provider`: For Riverpod providers.
    - `...Notifier`: For logic classes (StateNotifier/Notifier).
    - `...Service` / `...Repository`: For data fetching and logic isolation.

## UI & Design System

The project aims for a premium look with high consistency:
- **Global Widgets**: Any UI component used more than twice should be moved to `core/widgets`.
- **Theme**: Access colors and text styles via `Theme.of(context)` to support dynamic updates. Define global styles in `core/themes`.
- **Resources**: Use `flutter_svg` for icons to ensure sharpness across all resolutions.

## Localization

The application is prepared for multi-language support:
- **Intl**: We use the `intl` package for translations.
- **Rules**: Never hardcode user-facing strings in the UI. Always add them to the translation delegates.
- **Format**: Use the standard `S.of(context).key_name` pattern for retrieving translated strings.
