# Task 3 — Agentic AI Demo and Presentation

## 1. Project Overview

The final demonstration showcases an Agentic AI application developed using FastAPI and a locally hosted Ollama language model.

The application demonstrates how an AI agent can process a user goal, perform reasoning steps, interact with tools, request human approval and produce a result while following safety and token-budget controls.

**Implementation Repository:**

[Agentic AI Reasoning Assessment](https://github.com/ajayharrieshtYT260949/agentic-ai-reasoning-assessment)

## 2. Technology Stack

- Python 3.14
- FastAPI
- Ollama
- Qwen 2.5 1.5B
- HTML, CSS and JavaScript
- Server-Sent Events (SSE)
- Pytest and Pytest-Cov

## 3. Architecture Overview

The application follows this high-level workflow:

1. User submits a goal.
2. Input guard checks the request.
3. The agent processes the goal and generates reasoning-step events.
4. The agent can request a knowledge-base tool.
5. Human approval is required for controlled actions.
6. The local LLM supports the agent's response generation.
7. Token-budget and safety controls help enforce execution limits.
8. The application streams progress and the final result to the user.

## 4. Live Demonstration

The presentation will demonstrate the following scenarios:

### Scenario 1 — Normal Goal Execution

- Submit a normal user goal.
- Observe live reasoning-step events.
- Show tool execution.
- Display the final response.

### Scenario 2 — Human Approval

- Submit a goal requiring a controlled action.
- Show the approval request.
- Approve the action.
- Demonstrate the resulting execution.

### Scenario 3 — Human Rejection

- Trigger an approval request.
- Reject the proposed action.
- Demonstrate that the controlled action is not executed.

### Scenario 4 — Prompt Injection Protection

- Submit a malicious or instruction-manipulating request.
- Demonstrate the guard's response.

### Scenario 5 — Token Budget Enforcement

- Demonstrate execution under token-budget restrictions.
- Explain how the application handles the budget limit.

## 5. Safety Design

The application incorporates:

- Input validation and prompt-injection protection.
- Human-in-the-loop approval for controlled actions.
- Rejection handling.
- Token-budget enforcement.
- Controlled tool execution.

These mechanisms reduce the risk of unsafe or unintended agent behaviour.

## 6. Testing and Evaluation

The completed assessment includes:

- 34 automated tests passing.
- 97.30% overall test coverage.
- 100% coverage for guards.
- 100% coverage for approval handling.
- 92% coverage for budget controls.
- 8 out of 8 demonstration scenarios passing.

These results describe the assessment test suite and scenario checks; they do not establish that every possible agent behaviour is safe or correct.

## 7. Cost and Limitations

The application uses a locally hosted Ollama model, avoiding a paid hosted-model API for the demonstration.

The main limitations include:

- Local CPU-based inference can increase response latency.
- The small language model has limited reasoning capability.
- Model responses can be incorrect or inconsistent.
- Test coverage does not guarantee complete system reliability.
- The application requires further work before production deployment.

## 8. Future Improvements

- Improve reasoning quality with stronger models.
- Add more comprehensive evaluation datasets.
- Improve execution monitoring and observability.
- Strengthen security and tool permissions.
- Optimize inference latency and resource consumption.
- Expand automated testing for unexpected agent behaviour.

## 9. Presentation and Recording

Planned deliverables:

- [ ] Ten-minute presentation.
- [ ] Architecture explanation and diagram.
- [ ] Live application demonstration.
- [ ] Safety and evaluation explanation.
- [ ] Cost and limitations discussion.
- [ ] Backup demo recording.
- [ ] Final presentation rehearsal.

### Presentation Materials

Store the presentation file in the `presentation/` directory.

### Backup Recording

Store the final demo recording in the `recording/` directory.

## 10. Final Submission

**Implementation Repository:**  
[agentic-ai-reasoning-assessment](https://github.com/ajayharrieshtYT260949/agentic-ai-reasoning-assessment)

**Presentation:** Pending completion.

**Backup Recording:** Pending completion.