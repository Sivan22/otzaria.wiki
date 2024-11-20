# Otzaria - Architecture Documentation

## Overview

Otzaria is a Flutter application for managing and displaying Hebrew texts and books. The application follows a layered architecture with multiple data providers and state management solutions.

## Core Components

### 1. Screens (`lib/screens/`)
- **MainWindowScreen**: Central navigation hub with multiple views
  - Library Browser
  - Find References
  - Reading View
  - Full Text Search
  - Favorites
  - Settings
- **EmptyLibraryScreen**: Shown when no library is configured
- **FindRefScreen**: Reference search interface
- **LibraryBrowser**: Book browsing and navigation
- **PrintingScreen**: Print functionality
- **RefIndexingScreen**: Reference indexing interface
- **SettingsScreen**: Application configuration
- **Reading**: Book reading interface

### 2. Data Layer

#### Repository Pattern
`DataRepository` acts as a facade for multiple data providers:

#### Data Providers
1. **FileSystemDataProvider**
   - Manages file system operations
   - Handles book content retrieval
   - Manages library structure
   - Processes metadata
   - Handles external book sources (Otzar HaChochma, HebrewBooks)

2. **IsarDataProvider**
   - Manages structured data storage
   - Handles references (Refs)
   - Manages book lines
   - Provides fuzzy search capabilities
   - Handles book indexing

3. **TantivyDataProvider**
   - Full-text search engine integration
   - Text indexing for books
   - PDF text extraction and indexing
   - Search result streaming
   - Hash-based caching

### 3. Domain Models (`lib/models/`)

#### Core Entities
1. **Book Hierarchy**
   - `Book`: Abstract base class
   - `TextBook`: Text-based books
   - `PdfBook`: PDF format books
   - `ExternalBook`: External source books

2. **Library Structure**
   - `Library`: Top-level container
   - `Category`: Hierarchical organization
   - `TocEntry`: Table of contents

3. **Tab System**
   - `OpenedTab`: Base tab class
   - `TextBookTab`: Text viewing
   - `PdfBookTab`: PDF viewing
   - `SearchingTab`: Search interface

4. **Application State**
   - `AppModel`: Central state management
   - Manages:
     - Library state
     - Tab management
     - Settings
     - Navigation
     - Search state
     - Workspaces

### 4. State Management

#### App State
- Uses `ChangeNotifier` for app-wide state
- `ValueNotifier` for reactive updates
- Persistent storage with Hive

#### Features
1. **Tab Management**
   - Multiple book views
   - Tab persistence
   - Tab history
   - Workspace management

2. **Settings Management**
   - Theme configuration
   - Font settings
   - Library path
   - Search preferences

3. **Search Functionality**
   - Full-text search
   - Reference search
   - Fuzzy matching
   - Search result caching

## Data Flow

```mermaid
graph TD
    UI[User Interface] --> AppModel[App Model]
    AppModel --> DataRepository[Data Repository]
    DataRepository --> FSP[FileSystem Provider]
    DataRepository --> IP[Isar Provider]
    DataRepository --> TP[Tantivy Provider]
    FSP --> FS[File System]
    IP --> DB[Isar DB]
    TP --> SE[Search Engine]
```

## State Flow

```mermaid
graph LR
    A[User Action] --> B[Screen State]
    B --> C[App Model]
    C --> D[Data Repository]
    D --> E[Data Providers]
    C --> F[UI Update]
```

## Key Features

### 1. Book Management
- Multiple format support (Text, PDF)
- External source integration
- Metadata management
- Reference system

### 2. Search Capabilities
- Full-text search
- Reference search
- Fuzzy matching
- Search result streaming

### 3. Library Organization
- Hierarchical categories
- Book metadata
- External book integration
- Reference indexing

## Technical Implementation

### 1. Data Storage
- File system for books and metadata
- Isar DB for structured data
- Tantivy for full-text search
- Hive for app state persistence

### 2. Performance Optimizations
- Lazy loading
- Search result caching
- Content indexing
- Hash-based caching for indexed content

### 3. UI Components
- Responsive design
- Multi-window support
- Tab-based interface
- Custom widgets for Hebrew text

## Best Practices for Contributors

### 1. Code Organization
- Follow the established layer structure
- Maintain separation of concerns
- Use appropriate abstractions

### 2. State Management
- Use ValueNotifier for reactive state
- Implement proper state cleanup
- Follow the established patterns

### 3. Data Operations
- Use appropriate data provider
- Implement proper error handling
- Consider performance implications

### 4. UI Development
- Follow Flutter best practices
- Maintain consistency with existing UI
- Consider RTL support

## Future Considerations

### 1. Better State Management
- migrate to BLoC architecture
- Use BLoC also for state management
- Improve error handling

### 2. Features
- AI-powered search
- advanced search
- Improved reference system

### 3. Performance
- Move some of the structured data to Sqlite
- Use Tantivy for ref indexing as well as full-text search

### 4. Localization
- Add English localization

### 5. Test Coverage
- Add unit tests



## Directory Structure

```
lib/
├── data/
│   ├── repository/
│   │   └── data_repository.dart
│   └── data_providers/
│       ├── file_system_data_provider.dart
│       ├── isar_data_provider.dart
│       └── tantivy_data_provider.dart
├── models/
│   ├── app_model.dart
│   ├── books.dart
│   ├── library.dart
│   ├── tabs.dart
│   └── workspace.dart
├── screens/
│   ├── main_window_screen.dart
│   ├── library_browser.dart
│   ├── find_ref_screen.dart
│   ├── reading/
│   ├── full_text_search/
│   └── favorites/
├── utils/
└── widgets/
