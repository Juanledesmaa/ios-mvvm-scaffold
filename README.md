# ios-mvvm-scaffold

A Claude Code skill that scaffolds iOS feature modules with clean MVVM architecture.

Generates: **Model → Service → ViewModel → View → Mock → Tests** — all in parallel for speed.

## Install

Add to your `~/.claude/settings.json`:

```json
{
  "permissions": {
    "allow": [
      "skill:ios-mvvm-scaffold"
    ]
  },
  "skills": [
    "github:YOUR_USERNAME/ios-mvvm-scaffold"
  ]
}
```

Or install locally by copying the `skills/` directory to `~/.claude/skills/`.

## Usage

In any Claude Code session:

```
/ios-mvvm-scaffold
```

Claude will ask for:
1. **Entity name** — e.g., `Post`
2. **Properties** — e.g., `userId: Int, title: String, body: String`
3. **API URL** — e.g., `https://jsonplaceholder.typicode.com/posts`
4. **Project name** — your Xcode module name

## What it generates

```
{ProjectName}/
├── Network/
│   ├── NetworkClient.swift      (shared, only if missing)
│   ├── NetworkError.swift       (shared, only if missing)
│   └── {Entity}sService.swift   (protocol + live impl)
├── {Entity}List/
│   ├── Model/{Entity}.swift
│   ├── ViewModel/{Entity}ListViewModel.swift
│   └── View/{Entity}ListView.swift
{ProjectName}Tests/
├── Mock{Entity}sService.swift
└── {Entity}ListViewModelTests.swift
```

## Architecture

- **NetworkClient** — Generic protocol with `fetch<T: Decodable>`, reused across features
- **Service** — Protocol + live implementation per feature, injected NetworkClient
- **ViewModel** — `@Observable @MainActor`, state enum (idle/loading/success/error)
- **View** — SwiftUI with `@State` viewModel, `.task` loading
- **Tests** — Swift Testing with `#expect`, mock service via `Result` type
