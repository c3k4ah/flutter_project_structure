# Project Architecture & Structure (BLoC Clean Architecture)

This document outlines the architecture, directory structure, and core technologies used in this Flutter project following **Clean Architecture** principles with **BLoC** for state management.

## Directory Structure

The project follows a standard 3-layer Clean Architecture (Data, Domain, Presentation), partitioned by features.

```text
lib/
├── core/                       # Shared logic, utilities, and generic resources
│   ├── base/                   # Base classes for BLoC, entities, usecases
│   ├── constants/              # Global constants and API keys
│   ├── routes/                 # Navigation configuration (AutoRoute)
│   ├── themes/                 # Design system, colors, and typography
│   ├── utils/                  # Helper functions and extensions
│   └── error/                  # Domain-agnostic error handling
├── dependency_injection/       # Centralized service locator (GetIt) registration
├── features/                   # Independent modules organized by functionality
│   ├── feature_name/
│       ├── domain/             # Business Logic (Pure Dart)
│       │   ├── entities/       # Plain models used by the app logic
│       │   ├── repositories/   # Abstract repository definitions
│       │   └── usecases/       # Unique business actions
│       ├── data/               # Implementation specifics
│       │   ├── models/         # Data Transfer Objects (JSON/DB models)
│       │   ├── repositories/   # Implementation of domain repositories
│       │   └── sources/        # External sources (HTTP, local storage)
│       └── presentation/       # UI Layer
│           ├── manager/        # State management (BLoC, Events, States)
│           ├── pages/          # Screens and full-page layouts
│           └── widgets/        # Local reusable UI components
├── main.dart                   # Application entry point
└── myapp.dart                  # Root widget and global BlocProviders
```

---

## Core Technologies & Coding Style

### 1. State Management: `flutter_bloc`
We use the BLoC (Business Logic Component) pattern for reactive state management.

*   **Events**: Input actions from the UI.
*   **States**: Output snapshots representing the current UI status.
*   **Bloc**: Pure logic handler that maps Events to States.
*   **Cubits**: Simplified BLoCs (without events) can be used for very simple states.

**Coding Style:**
Avoid logic in the UI. Pages should only listen to states and add events.

### 2. Dependency Injection: `get_it`
Unlike provider-based DI, we use `GetIt` as a service locator.
*   Services, UseCases, and Block instances are registered in `dependency_injection/`.
*   BLoCs are often provided to the widget tree via `BlocProvider(create: (_) => sl<MyBloc>())`.

### 3. Data Modeling: `equatable`
Since we **no longer use Freezed**, we rely on `equatable` to handle object comparison and state changes efficiently.

**Example Pattern:**
```dart
class UserEntity extends Equatable {
  final String id;
  final String email;

  const UserEntity({required this.id, required this.email});

  @override
  List<Object?> get props => [id, email];
}
```

### 4. Navigation: `auto_route`
Declarative routing system that allows for type-safe navigation.
*   **AppRouter**: Map your pages to specific routes using `@RoutePage`.
*   Run `build_runner` to generate route definitions.

### 5. Network & API: `dio` & `dartz`
We use `dio` for HTTP requests and `dartz` to handle the result of operation using the `Either<Failure, Success>` pattern.
*   **Failure**: Custom domain errors.
*   **Either**: Forces handling of both error and success paths at the domain level.

---

## Clean Architecture Layers

### Domain Layer (Inner Layer)
**Absolutely no external dependencies (No Flutter, No Dio).**
*   Contains the core business rules.
*   **Usecases**: Single action classes (e.g., `LoginUser`).
*   **Entities**: The heart of the application models.

### Data Layer (Outer Layer)
**Interacts with external sources.**
*   **Models**: JSON mapping and persistence logic.
*   **RepositoriesImpl**: Where we decide if data comes from the cache or the server.
*   **Sources**: Low-level calls to APIs (Dio) or local storage (ObjectBox/SharedPrefs).

### Presentation Layer
**Where Flutter lives.**
*   **BLoC/Manager**: Manages the state.
*   **Pages**: Flutter Widgets with build methods.

---

## Error Handling & Logging

- **Failures**: Domain-specific error objects returned by Repositories.
- **Exceptions**: Technical errors (Network, Format) thrown by Data Sources and converted to Failures in the Repository.
- **Logging**: Categorized logs using `Logger` (e.g., `logger.e("Error", error)`).

## Naming Conventions

- **Bloc**: `feature_name_bloc.dart` -> `FeatureNameBloc`.
- **Event**: `feature_name_event.dart` -> `FeatureNameEvent`.
- **State**: `feature_name_state.dart` -> `FeatureNameState`.
- **Repository**: `IFeatureNameRepository` (Interface) and `FeatureNameRepositoryImpl` (Implementation).

## UI & Design System

The project aims for a premium look with high consistency:
- **Global Widgets**: Any UI component used more than twice should be moved to `core/widgets`.
- **Theme**: Access properties via `Theme.of(context)`.

```bash
flutter pub run build_runner build --delete-conflicting-outputs
```

---

## Dependency Registration (GetIt)

To maintain a clean `injection.dart`, we categorize registrations:
- **Factory**: Use `sl.registerFactory(() => MyBloc(sl()))` for Blocs, as they hold state and should be recreated.
- **LazySingleton**: Use `sl.registerLazySingleton(() => MyUseCase(sl()))` for UseCases and Repositories. These are stateless and can be shared.

## Functional Programming with Dartz

We use the `Either<Failure, Success>` type to handle errors gracefully.
Inside a Bloc, handle the result using `fold`:

```dart
final result = await loginUseCase(params);

result.fold(
  (failure) => emit(LoginError(message: failure.message)), // Map simple failure to state
  (user) => emit(LoginSuccess(user: user)),                // Map success to state
);
```

## UI Event Handling

- **`BlocBuilder`**: Use this for rebuilding the UI based on state changes (e.g., showing a list or a loading spinner).
- **`BlocListener`**: Use this for **one-time events** that should not trigger a rebuild, such as:
    - Navigating to a new page.
    - Showing a `SnackBar` or `Toast`.
    - Opening a `Dialog`.

## Testing Strategy

Clean Architecture makes the app highly testable:
1. **Unit Tests (Domain)**: Test UseCases by mocking the Repositories.
2. **Bloc Tests**: Use the `bloc_test` package to verify that specific Events lead to the expected sequence of States.
3. **Mocks**: Use `mocktail` to create mock implementations of abstract classes during testing.
    - *Example*: `class MockAuthRepository extends Mock implements IAuthRepository {}`
