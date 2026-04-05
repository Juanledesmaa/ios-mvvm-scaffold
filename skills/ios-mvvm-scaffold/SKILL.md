---
name: ios-mvvm-scaffold
description: Use when scaffolding a new iOS feature module with MVVM architecture, creating model/service/viewmodel/view layers with tests, or bootstrapping a new screen in a SwiftUI project
---

# iOS MVVM Feature Scaffold

Generate a complete MVVM feature module for SwiftUI with protocol-based dependency injection, Observable viewmodel, and Swift Testing tests.

## Architecture

```
Network Layer (generic, shared) → Service (per-feature) → ViewModel → View
```

## Quick Reference

| Layer | File | Key Patterns |
|-------|------|-------------|
| Network | `NetworkClient.swift`, `NetworkError.swift` | Protocol + Live impl, `nonisolated`, generic `fetch<T: Decodable & Sendable>` |
| Model | `{Entity}.swift` | `Codable, Equatable, Hashable, Sendable, Identifiable` |
| Service | `{Entity}sService.swift` | Protocol + Live impl, injected `NetworkClient` |
| ViewModel | `{Entity}ListViewModel.swift` | `@Observable @MainActor`, state enum (idle/loading/success/error) |
| View | `{Entity}ListView.swift` | `@State viewModel`, `.task { await }`, `Group { switch }` |
| Mock | `Mock{Entity}sService.swift` | `Result<[{Entity}], Error>` based |
| Tests | `{Entity}ListViewModelTests.swift` | Swift Testing, `#expect`, 4 standard cases |

## Execution — SPEED IS CRITICAL

### Step 1: Gather input

Ask the user for:
1. **Entity name** — singular, PascalCase (e.g., `Post`)
2. **Properties** — `name: Type` pairs (always includes `id: Int`)
3. **API URL** — REST endpoint
4. **Project name** — Xcode project/module name (for `@testable import`)

### Step 2: Detect existing network layer

Check if `NetworkClient.swift` and `NetworkError.swift` already exist in the project. If not, include them in generation.

### Step 3: Create all directories in ONE command

```bash
mkdir -p {ProjectName}/{Entity}List/Model {ProjectName}/{Entity}List/View {ProjectName}/{Entity}List/ViewModel {ProjectName}/Network {ProjectName}Tests
```

### Step 4: Write ALL files in PARALLEL

Issue all Write tool calls in a **single message**. Every file is independent — no sequential dependencies.

**DO NOT read reference files first — generate directly from templates below.**
**DO NOT use agents or subagents — direct parallel Write calls are faster.**

## Templates

### NetworkClient.swift (only if missing)

Path: `{ProjectName}/Network/NetworkClient.swift`

```swift
import Foundation

protocol NetworkClient: Sendable {
    func fetch<T: Decodable & Sendable>(_ type: T.Type, from url: URL) async throws -> T
}

nonisolated
struct LiveNetworkClient: NetworkClient {
    func fetch<T: Decodable & Sendable>(
        _ type: T.Type, from url: URL
    ) async throws -> T {
        let (data, response) = try await URLSession.shared.data(from: url)

        guard let http = response as? HTTPURLResponse else {
            throw NetworkError.invalidResponse
        }

        guard (200...299).contains(http.statusCode) else {
            throw NetworkError.statusCode(http.statusCode)
        }

        return try JSONDecoder().decode(T.self, from: data)
    }
}
```

### NetworkError.swift (only if missing)

Path: `{ProjectName}/Network/NetworkError.swift`

```swift
import Foundation

enum NetworkError: LocalizedError {
    case invalidResponse
    case statusCode(Int)
    case decodingError
    case transport(Error)
}
```

### Model

Path: `{ProjectName}/{Entity}List/Model/{Entity}.swift`

```swift
import Foundation

struct {Entity}: Codable, Equatable, Hashable, Sendable, Identifiable {
    let id: Int
    // remaining properties as let constants
}
```

### Service

Path: `{ProjectName}/Network/{Entity}sService.swift`

Handle plurals naturally: Post→Posts, Company→Companies, Person→People.

```swift
import Foundation

protocol {Entity}sService {
    func fetch{Entities}() async throws -> [{Entity}]
}

final class Live{Entity}sService: {Entity}sService {
    private static let url = URL(string: "{api_url}")!
    private let client: NetworkClient

    init(client: NetworkClient) {
        self.client = client
    }

    func fetch{Entities}() async throws -> [{Entity}] {
        return try await client.fetch([{Entity}].self, from: Self.url)
    }
}
```

### ViewModel

Path: `{ProjectName}/{Entity}List/ViewModel/{Entity}ListViewModel.swift`

```swift
import Foundation
import Observation

enum {Entity}ListViewModelState: Equatable {
    case idle
    case loading
    case success({entities}: [{Entity}])
    case error(message: String)
}

@MainActor
@Observable
final class {Entity}ListViewModel {
    private let service: {Entity}sService
    var state: {Entity}ListViewModelState = .idle

    init(service: {Entity}sService) {
        self.service = service
    }

    func load{Entities}() async {
        state = .loading
        do {
            let {entities} = try await service.fetch{Entities}()
            state = .success({entities}: {entities})
        } catch {
            state = .error(message: error.localizedDescription)
        }
    }
}
```

### View

Path: `{ProjectName}/{Entity}List/View/{Entity}ListView.swift`

```swift
import SwiftUI

struct {Entity}ListView: View {
    @State private var viewModel: {Entity}ListViewModel

    init(viewModel: {Entity}ListViewModel) {
        self.viewModel = viewModel
    }

    var body: some View {
        Group {
            switch viewModel.state {
            case .idle, .loading:
                ProgressView()
            case .success(let {entities}):
                List({entities}) { {entity} in
                    {Entity}ListCellView({entity}: {entity})
                }
            case .error(let message):
                ContentUnavailableView(
                    "Error",
                    systemImage: "exclamationmark.triangle.fill",
                    description: Text(message)
                )
            }
        }
        .task {
            await viewModel.load{Entities}()
        }
    }
}

struct {Entity}ListCellView: View {
    let {entity}: {Entity}

    var body: some View {
        VStack(alignment: .leading) {
            // 2-3 prominent properties from the model
        }
    }
}
```

### Mock Service

Path: `{ProjectName}Tests/Mock{Entity}sService.swift`

```swift
@testable import {ProjectName}

struct Mock{Entity}sService: {Entity}sService {
    var result: Result<[{Entity}], Error>

    func fetch{Entities}() async throws -> [{Entity}] {
        try result.get()
    }
}
```

### ViewModel Tests

Path: `{ProjectName}Tests/{Entity}ListViewModelTests.swift`

```swift
import Foundation
import Testing
@testable import {ProjectName}

@MainActor
struct {Entity}ListViewModelTests {

    private static let sample{Entities}: [{Entity}] = [
        // 2 instances with realistic data matching the entity properties
    ]

    @Test func load{Entities}_initialState_isIdle() async {
        let sut = {Entity}ListViewModel(
            service: Mock{Entity}sService(result: .success([]))
        )
        #expect(sut.state == .idle)
    }

    @Test func load{Entities}_onSuccessWithEmpty_stateIsSuccessEmpty() async {
        let sut = {Entity}ListViewModel(
            service: Mock{Entity}sService(result: .success([]))
        )
        await sut.load{Entities}()
        #expect(sut.state == .success({entities}: []))
    }

    @Test func load{Entities}_onSuccessWithData_stateIsSuccessWithData() async {
        let sut = {Entity}ListViewModel(
            service: Mock{Entity}sService(result: .success(Self.sample{Entities}))
        )
        await sut.load{Entities}()
        #expect(sut.state == .success({entities}: Self.sample{Entities}))
    }

    @Test func load{Entities}_onError_stateIsErrorWithMessage() async {
        let sut = {Entity}ListViewModel(
            service: Mock{Entity}sService(
                result: .failure(NSError(domain: "Expected Error", code: -1))
            )
        )
        await sut.load{Entities}()
        #expect(sut.state == .error(message: "The operation couldn\u{2019}t be completed. (Expected Error error -1.)"))
    }
}
```

## After Generation

Tell the user:
1. Add new files to the Xcode project (drag into correct groups)
2. Wire up the view in the App entry point:
```swift
{Entity}ListView(
    viewModel: {Entity}ListViewModel(
        service: Live{Entity}sService(client: LiveNetworkClient())
    )
)
```

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Generating NetworkClient when it exists | Check first with a quick glob |
| Sequential file writes | ALL Write calls in one message |
| Reading existing files for "style reference" | Templates ARE the reference — skip reads |
| Using agents for parallel writes | Direct Write calls are faster |
| Wrong plurals (Companys) | Handle English plurals: -y→-ies, -s→-ses, etc. |
