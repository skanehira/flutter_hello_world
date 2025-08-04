# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Flutter application project (flutter_hello_world) built with Flutter SDK 3.32.8 and Dart 3.8.1. It's a basic Flutter counter app demonstrating stateful widget implementation.

## Development Commands

### Running the Application
```bash
# Run the app in debug mode
flutter run

# Run on a specific device
flutter run -d <device_id>

# Run in release mode
flutter run --release

# Hot reload (while app is running)
r

# Hot restart (while app is running) 
R
```

### Testing
```bash
# Run all tests
flutter test

# Run a specific test file
flutter test test/widget_test.dart

# Run tests with coverage
flutter test --coverage
```

### Code Analysis and Formatting
```bash
# Analyze code for issues
flutter analyze

# Format code
dart format .

# Fix auto-fixable issues
dart fix --apply
```

### Build Commands
```bash
# Build for Android
flutter build apk
flutter build appbundle

# Build for iOS (macOS only)
flutter build ios

# Build for web
flutter build web

# Build for macOS
flutter build macos

# Build for Windows
flutter build windows

# Build for Linux
flutter build linux
```

### Dependency Management
```bash
# Get dependencies
flutter pub get

# Upgrade dependencies
flutter pub upgrade

# Check outdated dependencies
flutter pub outdated
```

## Architecture

### Application Structure
- **Entry Point**: `lib/main.dart` contains the main() function and root widget
- **MyApp**: A StatelessWidget that serves as the application root, configuring theme and home page
- **MyHomePage**: A StatefulWidget demonstrating state management with a counter
- **_MyHomePageState**: Manages the counter state and UI updates through setState()

### State Management Pattern
The app uses Flutter's built-in setState() for state management. When the floating action button is pressed:
1. `_incrementCounter()` is called
2. setState() triggers a rebuild of the widget
3. The UI updates to show the new counter value

### Testing Approach
- Widget tests are located in `test/`
- Tests use `flutter_test` package with WidgetTester for UI interaction simulation
- Current test verifies counter functionality through tap simulation and text verification

### Code Quality
- Uses `flutter_lints` package for code analysis
- Follows Flutter's recommended linting rules configured in `analysis_options.yaml`
- Material Design is enabled in the Flutter configuration