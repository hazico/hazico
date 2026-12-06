# API Mocking & Flow-Capture Workbench

**A self-hosted API mocking, traffic recording, and scenario simulation tool for mobile applications.**

A development and testing workbench that sits between a mobile application and its backend, captures API traffic, and transforms recorded responses into reusable mocks.

It supports user-specific scenarios, configurable network failures, response sequences, and automated test execution — without requiring changes to the mobile application's source code.

| | |
|---|---|
| **Project type** | Developer tooling |
| **Source code** | Private |
| **Platforms** | Android, iOS, macOS, Windows |
| **Technologies** | Python, mitmproxy, WireMock, Node.js, JavaScript |

*Screenshots have not been added yet.*

---

## The problem

Mobile application development frequently depends on backend APIs that may be unavailable, incomplete, unstable, or difficult to configure for specific test cases.

Common challenges include:

- **Unavailable APIs:** Frontend development needs to progress before an endpoint is ready.
- **Unstable dependencies:** Backend outages interrupt development and automated testing.
- **Difficult edge cases:** Empty responses, server errors, timeouts, and unusual data states are difficult to reproduce consistently.
- **Shared state:** Tests that modify backend data can interfere with subsequent executions.
- **Different user scenarios:** The same endpoint may need to return different responses depending on the active test identity.

Traditional mock servers require manually maintained responses, while application-level mocking often requires code changes or special builds.

This workbench addresses these limitations through network-level interception, response capture, and configurable scenario management.

---

## What it does

### 1. Traffic capture and mock generation

- **Live traffic monitoring:** Displays API activity, response status, timing, and whether a response originated from a mock or the configured backend.
- **One-click mock creation:** Converts captured responses into reusable, editable mock definitions.
- **Manual response creation:** Supports defining mock responses before an endpoint becomes available.
- **Flow recording:** Captures API interactions across a user flow and converts them into reusable scenarios.
- **Response sequences:** Replays different responses across consecutive requests.

### 2. User-aware scenarios

The workbench supports scenarios that associate test identities with API responses.

- Different test identities can receive different responses from the same endpoint.
- Shared rules can apply to all test identities.
- Specific rules can override shared behavior.
- Multiple devices can execute different scenarios simultaneously.
- Endpoint definitions can be reused across test identities.

This makes it possible to reproduce complex application states without requiring separate backend environments.

### 3. Response and network simulation

Mock rules can simulate:

- Custom HTTP status codes and response bodies
- Empty responses and server errors
- Network delays and timeouts
- Connection failures
- Query-parameter-specific responses
- Sequential responses across repeated requests
- Custom response headers

These capabilities support testing loading states, retry logic, error handling, concurrency, and recovery behavior.

### 4. Automation integration

A control API and command-line interface allow automated tests to manage the mocking environment.

Supported operations include:

- Activating and switching scenarios
- Enabling and disabling mocking
- Resetting response sequences
- Configuring delays and failures
- Checking scenario completeness
- Identifying requests without matching mock rules

**Strict mode** can prevent unmatched requests from reaching configured backend services, helping ensure that automated tests execute against controlled responses.

### 5. Developer experience

- Export and import reusable scenario bundles
- Filter irrelevant traffic from the monitoring interface
- Run environment diagnostics
- Validate mock-serving functionality
- Launch the workbench using platform-specific scripts
- Manage scenarios through a browser-based interface

---

## Architecture

The system consists of three cooperating components.

```mermaid
flowchart LR
    A[Mobile Application] -->|HTTP/S| B[Intercepting Proxy]
    B --> C[Mock Engine]
    C --> B
    B --> D[Configured Backend]
    B --> E[Management Interface]
    E --> C
    F[CLI / Automated Tests] --> E
```

| Component | Responsibility |
|---|---|
| **Intercepting proxy** | Routes requests, applies network conditions, and observes traffic |
| **Mock engine** | Matches requests and serves configured responses |
| **Management interface** | Manages recorded responses, scenarios, configuration, and automation controls |

### Key design decisions

**Separation of responsibilities**

Request matching is delegated to the mock engine, while the proxy handles traffic interception and network behavior.

This avoids duplicating matching logic across components.

**Scenario compilation**

Scenario definitions are translated into mock-engine rules, allowing complex configurations to be activated consistently.

**Independent network simulation**

Network delays and failures are applied independently from response matching, providing predictable behavior for timeout and connection-failure testing.

**Minimal dependencies**

The management service uses the Node.js standard library, reducing installation complexity and simplifying distribution.

**Separation of captured data and source code**

Recorded traffic and scenario data are stored separately from application source code. Sensitive data is not included in the public portfolio.

---

## Technology stack

| Area | Technology |
|---|---|
| Traffic interception | Python, mitmproxy |
| Mock serving | WireMock 3 |
| Management backend | Node.js |
| Management UI | Vanilla JavaScript, CSS |
| Storage | JSON-based configuration |
| Automation | HTTP control API, Node.js CLI |
| Packaging | Shell scripts, PowerShell, Python |
| Testing | Automated integration and UI test suites |
| Supported clients | Android and iOS applications |

---

## Interesting engineering challenges

### 1. Switching scenarios without interrupting mock coverage

An early implementation temporarily removed active mock rules while applying a new scenario.

This created a brief period during which requests could bypass the intended mock configuration.

**Solution:** Redesigned scenario updates to preserve existing rules until replacement rules were ready.

Continuous-traffic regression tests now verify that scenario changes do not introduce gaps in mock coverage.

### 2. Mocking unavailable backend services

A proxy may attempt to establish an upstream connection before evaluating whether a request can be answered locally.

This can prevent mocks from serving requests when the original backend is unreachable.

**Solution:** Adjusted the connection strategy so eligible requests can be handled locally without requiring an available upstream service.

Automated tests verify behavior against deliberately unavailable test hosts.

### 3. Reliable network-delay simulation

Applying artificial delays in the mock engine initially conflicted with timeout behavior elsewhere in the request pipeline.

**Solution:** Moved delay execution into the proxy layer while keeping response selection in the mock engine.

Regression tests verify that configured delays and timeouts behave as expected.

### 4. Resetting stateful response sequences

Sequential mock responses require state management.

An early implementation could retain sequence progress when a scenario was reactivated, producing unexpected results in subsequent test runs.

**Solution:** Introduced explicit sequence-state reset behavior during scenario activation.

Automated tests verify that each activation starts from the intended state.

### 5. Supporting different API URL structures

API endpoints can represent resource and user identifiers in different URL positions.

Hard-coded matching rules become difficult to maintain across varied endpoint structures.

**Solution:** Designed a configurable endpoint-normalization approach that supports reusable API definitions and test-specific identities.

The management interface allows ambiguous configurations to be resolved explicitly.

### 6. Making unexpected behavior observable

One of the most challenging aspects of API mocking is detecting when an expected mock was not used.

A request can return a valid response even when the intended mock configuration was bypassed.

**Solution:** Added explicit mock-hit detection, unmatched-request reporting, strict execution modes, and environment diagnostics.

These features make test failures easier to identify and reproduce.

### 7. Safe handling of response headers

Mocking systems must support custom HTTP response headers without allowing internal control information to interfere with client responses.

**Solution:** Separated internal control metadata from application-facing headers and added validation for malformed header values.

### 8. Cross-platform packaging

The workbench was developed and packaged for use across Windows and macOS.

Differences in archive formats, file paths, and executable permissions introduced deployment challenges.

**Solution:** Added platform-aware packaging and automated archive verification to ensure consistent distribution.

---

## Quality and verification

**11 automated test suites, with more than 200 checks in the last full run.**

Coverage includes:

- UI rendering and management controls
- Command-line operations
- Scenario switching under concurrent traffic
- Network faults and artificial delays
- Strict mode and unmatched-request detection
- Response headers
- Stateful sequences
- Flow recording
- Test identity handling
- Cross-platform packaging

### End-to-end verification

Most suites exercise the complete request-processing pipeline using isolated test environments.

Rather than validating only individual functions, the tests verify the responses actually received by simulated clients.

### Regression testing

Previously identified defects are covered by automated regression tests.

Selected tests were also validated against earlier implementations to confirm that they would detect the original failure.

### Repeatability

Test suites clean up their resources and support repeated execution without manual environment resets.

---

## Project status

**Functional and actively maintained.**

The implemented capabilities include traffic capture, mock generation, scenario management, network simulation, automation controls, and flow recording.

### Known limitations

- Applications using TLS certificate pinning may require additional configuration or may not support interception.
- Authentication is handled separately from API response simulation.
- Request matching currently uses HTTP method, path, host, and query parameters.

### Planned improvements

- Conditional response sequences triggered by previous API operations
- Automatic recording of response headers
- Additional test-identity matching strategies
- Request-header matching
- Scenario previews before activation
- Performance optimizations for state persistence and complex URL structures

---

## How it was built

This project was developed iteratively with the assistance of an **AI coding agent**.

I defined the product requirements, architecture, expected behavior, and acceptance criteria. The AI agent assisted with implementation, debugging, refactoring, and automated verification.

The development process emphasized:

- **Requirement-driven implementation:** Features were defined through explicit behavioral expectations.
- **Incremental delivery:** Capabilities were implemented and verified in manageable iterations.
- **Automated verification:** Features were accompanied by tests exercising the complete request-processing pipeline.
- **Regression prevention:** Previously discovered issues were converted into repeatable automated tests.
- **Controlled changes:** Version-control checkpoints supported safe experimentation and rollback.
- **Engineering ownership:** Architectural decisions, trade-offs, and acceptance criteria remained human-directed.

The project demonstrates how AI-assisted development can be used to build complex developer tooling while maintaining an emphasis on predictable behavior, testability, and reliability.

---

*Source code and captured traffic are not publicly available. This portfolio describes the system's general capabilities, architecture, and engineering challenges.*
