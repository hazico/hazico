# Autonomous Mobile QA Agent

**An experimental, self-hosted AI agent architecture for Android UI testing.**

The goal is to transform a plain-language instruction such as *"test the account settings screen"* into three outputs:

- An exploratory defect report with supporting evidence.
- A replayable regression test.
- Pass/fail verdicts against written acceptance criteria.

The proposed system combines deterministic device automation with local language-model reasoning. It is designed to work with Android release builds, without requiring application source-code changes, and to support environments where application data must remain within a controlled infrastructure.

> **Status: Early implementation.** Two core modules have been implemented and tested. The device automation, planning, execution, and reporting pipeline remains under development. The architecture, technical research, and initial verification are the primary results so far.

*Screenshots have not been added yet.*

---

## The problem

Mobile UI automation presents a difficult trade-off.

**Scripted frameworks**, such as Appium, Espresso, Maestro, and Patrol, provide repeatable execution but require explicit test authoring and ongoing maintenance. Changes to UI structure can invalidate selectors or assertions.

**LLM-driven agents** offer a more flexible interface, but reliability becomes challenging under several constraints:

1. **Release builds without source access.** The automation system should inspect and interact with the application without relying on debug-only instrumentation.
2. **Self-hosted inference.** The system should support locally hosted models rather than depending on a specific cloud inference provider.
3. **Canvas-rendered interfaces.** Applications built with frameworks such as Flutter can expose different accessibility structures from traditional native Android views.

The project investigates how these constraints can be addressed together, with particular attention to predictable execution using relatively small models.

---

## Architectural thesis

**The language model should author the test plan and evaluate subjective outcomes. It should not control every low-level device action.**

The design is based on separating tasks according to where deterministic software and language models are most effective.

Long sequences of model-generated device actions introduce multiple opportunities for grounding and execution errors. A more constrained approach allows the model to reason over a compact representation of the screen and produce a structured plan.

A deterministic executor can then translate that plan into device interactions.

The proposed pipeline is:

```text
Natural-language instruction
            |
            v
     Resolve target
   (screen registry)
            |
            v
        Navigate
  (recorded navigation)
            |
            v
         Observe
  (accessibility hierarchy)
            |
            v
       Build screen
     representation
            |
            v
       LLM planner
   (validated test plan)
            |
            v
       Test executor
    (device automation)
            |
      +-----+------+
      |            |
      v            v
 Deterministic   LLM-based
   checks        evaluation
      |            |
      +-----+------+
            |
            v
      Test artifacts
   - Defect report
   - Regression test
   - Criteria verdicts
```

*This diagram represents the intended architecture, not a completed end-to-end implementation.*

### Deterministic navigation

Navigation is planned around recorded, reusable flows rather than unconstrained model exploration.

The objective is to reduce the number of decisions the model must make before reaching the screen under test.

Navigation flows would be recorded and validated, then replayed by the device automation layer.

### Schema-constrained planning

The proposed planner produces structured operations rather than conversational instructions.

For example:

```json
{
  "selector": "@e4",
  "action": "enter_text",
  "value": "example",
  "expectation": "input_updated"
}
```

The plan would be validated against a defined schema before execution.

Because the planned representation is compatible with the intended regression-test format, generating a reusable test becomes primarily a translation task.

---

## Key engineering challenges

### 1. Making release builds observable

Canvas-rendered interfaces can be challenging to inspect through conventional Android UI automation.

Research into Flutter's accessibility implementation identified an important mechanism: accessibility-node availability depends partly on runtime accessibility state and the interaction between the framework and Android's accessibility services.

This suggests that an appropriately configured automation connection may expose useful semantic information even in release builds.

**Important validation boundary:** The relevant behavior has been investigated through source-code analysis and public technical references, but has not yet been verified end-to-end with the selected automation driver on a physical device.

That validation is a prerequisite for the next implementation phase.

### 2. Selecting a device automation driver

The driver was selected through evaluation of alternative approaches rather than popularity alone.

The research focused on:

- Compatibility with release builds.
- Access to accessibility information.
- Preservation of text-field hints.
- Independence from proprietary cloud models.
- Support for persistent device connections.
- Suitability for replayable automated tests.

Two candidate approaches were rejected because their documented behavior or evaluated implementations did not satisfy these constraints.

The selected approach uses accessibility-based inspection and device control.

Its compatibility with the target application classes still requires physical-device verification.

### 3. Perception and replay symmetry

A central design requirement is that the agent observes elements through the same underlying automation interface used to execute generated regression tests.

Without this symmetry, a model could identify an element using one representation while the regression runner attempts to locate it using another.

Using a shared selector model is intended to reduce these inconsistencies.

### 4. Deterministic checks before model-based judgment

Many important application failures can be detected without a language model.

Examples include:

- Application crashes.
- Native crashes.
- Application-not-responding events.
- Unhandled framework exceptions.
- Layout-overflow diagnostics.

The implemented log-analysis module detects and classifies these categories using deterministic rules.

The proposed LLM-based evaluator is reserved for questions that require interpretation, such as whether a message is understandable or whether a screen satisfies a written acceptance criterion.

This division allows useful verification capabilities to exist independently of model inference.

### 5. Right-to-left and non-Latin interfaces

Multilingual applications introduce additional testing challenges.

Long translations, bidirectional text, dynamic labels, and right-to-left layouts can expose defects that are less visible in simpler interfaces.

The architecture therefore considers multilingual comprehension and layout validation as explicit requirements.

Small-model performance on these tasks has not yet been established.

A dedicated comprehension experiment is planned before implementing the language-model planner.

### 6. Hardware-constrained inference

The system is designed for environments where large, GPU-intensive inference models may not be practical.

The proposed approach favors a compact textual screen representation over continuous screenshot-based reasoning.

This reduces the amount of information passed to the model and avoids requiring visual grounding for every action.

Vision-based analysis remains a potential fallback for interface regions that do not expose sufficient semantic information.

The planned inference interface is OpenAI-compatible, allowing different self-hosted models to be evaluated without tightly coupling the architecture to a single provider.

---

## Technical architecture

| Layer | Responsibility | Status |
|---|---|---|
| Device driver | Device control, hierarchy capture, screenshots, lifecycle management | Designed |
| Perception | Convert hierarchy data into a compact screen representation | Implemented and unit-tested |
| Screen registry | Map instructions to destinations and recorded navigation flows | Designed |
| Agent planner | Generate schema-constrained test plans | Designed |
| Executor | Perform actions and capture evidence | Designed |
| Deterministic oracles | Detect failures from logs and other observable signals | Log-analysis module implemented |
| Model-based judge | Evaluate subjective acceptance criteria | Designed |
| Output generation | Produce regression tests and evidence-linked reports | Designed |

### Perception design

The implemented perception module converts accessibility hierarchy data into a compact textual representation.

Instead of requiring a model to reason directly about raw coordinates, elements receive short references such as `@e7`.

Each reference is associated with selector information that can later be used by an automation executor.

The extractor supports:

- Normalization of differing hierarchy attributes.
- Deduplication of overlapping or merged elements.
- Filtering of off-screen and invalid elements.
- Preservation of input-field hint text.
- Stable selector derivation.
- Token-budgeted rendering with explicit truncation.
- Graceful handling of unknown or malformed input.
- Identification of interactive elements without accessible labels.

Selector preference follows a stability-oriented order:

**Resource identifier → Accessibility label → Visible text → Hint → Coordinates**

Coordinates are treated as a fallback rather than the primary means of interaction.

### Example screen representation

```text
@e1 View label="Section title" at=540,160
@e2 View text="Tab one" tappable selected at=790,260
@e3 View text="Tab two" tappable at=290,260
@e4 EditText hint="Input label" tappable at=540,410
@e5 Button label="Submit" tappable disabled at=540,550
@e6 View tappable at=1000,160
```

This is a synthetic example used to illustrate the representation.

Two elements demonstrate important cases:

**`@e4` — Empty text field**

The field has no entered value, but its hint can provide a meaningful selector.

**`@e6` — Unlabelled interactive element**

The element is potentially actionable but lacks an accessible description.

The perception module can flag this as a possible accessibility issue and a limitation for reliable automated interaction.

---

## Technology stack

| Area | Technology |
|---|---|
| Core implementation | Python 3.11+ |
| Unit testing | Python `unittest` |
| Device communication | ADB and accessibility-based automation |
| Target platform | Android |
| Model inference | Planned self-hosted, OpenAI-compatible endpoint |
| Screen representation | Compact structured text |
| Planned regression output | Declarative YAML test flows |
| Planned validation | JSON Schema |
| Dependency strategy | Minimal core dependencies, optional integrations |

The implemented modules currently use the Python standard library without third-party dependencies.

Additional dependencies are planned for device integration, model communication, schema validation, and test generation.

---

## Implementation status

### Completed and tested

**1. Screen perception module**

Converts hierarchy data into a compact representation suitable for downstream automation and model reasoning.

Implemented capabilities include element extraction, normalization, deduplication, off-screen filtering, selector derivation, stable references, and bounded output rendering.

**2. Log-based defect detection**

Provides deterministic analysis of Android logs for several categories of application failure.

Implemented capabilities include severity classification, evidence extraction, and duplicate detection.

### Verification results

| Metric | Result |
|---|---:|
| Implemented modules | 2 |
| Implementation code | 396 lines |
| Test code | 240 lines |
| Automated tests | 34 |
| Passing tests | 34 |
| Third-party dependencies in implemented modules | 0 |

Latest documented test result:

```text
Ran 34 tests in 0.031s

OK
```

The tests cover hierarchy parsing, malformed input, duplicate handling, selector precedence, output truncation, failure detection, evidence capture, and deduplication.

These results verify the two implemented modules; they do not establish end-to-end agent functionality.

### Designed but not yet implemented

- Device driver integration and hierarchy capture.
- Screen registry and reusable navigation flows.
- Schema-constrained LLM planner.
- Test-step execution and snapshot capture.
- Model-based acceptance-criteria evaluation.
- Regression-test generation.
- Evidence-linked reporting.

A further planned enhancement is deterministic test-state setup through controlled backend responses.

---

## Known validation gaps

### Physical-device hierarchy validation

The current perception tests use synthetic hierarchy fixtures informed by technical research.

The next step is to validate the parser against real hierarchy captures from physical Android devices.

### Release-build accessibility

The accessibility mechanism has been investigated but not yet confirmed through the complete proposed automation stack.

The decisive experiment is to verify whether the selected driver exposes the semantic information required for reliable interaction.

### Local-model comprehension

The ability of smaller self-hosted models to interpret multilingual screen representations remains untested.

A targeted evaluation is planned before implementing the planner.

These experiments are intended to identify unsupported assumptions early, before additional implementation depends on them.

---

## What this project demonstrates

### Constraint-driven architecture

The architecture starts with practical constraints — release builds, self-hosted inference, and canvas-rendered interfaces — rather than selecting an agent framework first and adapting the requirements afterward.

### Research-led technical decisions

Driver selection and perception design were informed by framework source code, documentation, and investigation of alternative implementations.

### Appropriate use of AI

The design separates deterministic automation from language-model reasoning.

Models are intended to handle planning and subjective interpretation, while conventional software handles device control, execution, and objective failure detection.

### Testability from the beginning

The first implemented components include automated tests, structured interfaces, and explicit error handling.

### Transparent engineering progress

The portfolio distinguishes implemented functionality, architectural design, and assumptions that still require validation.

The objective is to build a reliable autonomous testing system incrementally, validating the highest-risk technical assumptions before expanding the implementation.

---

*This project is in active development. The current portfolio describes completed components, architectural research, and planned capabilities. It does not claim a finished autonomous QA agent.*
