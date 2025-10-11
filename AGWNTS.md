This file provides context and instructions for AI coding agents working on the OpenRouter Agent System project.

## Project Overview

The OpenRouter Agent System is a general-purpose AI Agent platform composed of three independent services:
1.  **`frontend`**: A Vue 3 + TypeScript + Vite application for the user interface.
2.  **`backend`**: A FastAPI service using Domain-Driven Design (DDD) for session management, tool orchestration, and API routing.
3.  **`sandbox`**: An isolated Docker environment (Ubuntu/Xfce) providing secure execution for Shell, File, and Browser tools, accessible via VNC and CDP.

The core logic is driven by a PlanAct Agent that uses an iterative loop of tool calls and state updates to complete user tasks.

## Setup Commands

The primary way to start the entire project is via Docker Compose.

-   **Start all services**: `docker compose up -d`
-   **Install dependencies (per sub-project)**: `pnpm install` (run in `frontend`, `backend`, and `sandbox` directories as needed).

## Code Style

-   **TypeScript**: Strict mode must be enabled and pass checks.
-   **Quotes**: Use single quotes (`'`) for strings.
-   **Semicolons**: Do not use semicolons (`;`).
-   **Patterns**: Favor functional programming patterns where possible.
-   **Architecture**: Adhere to the Domain-Driven Design (DDD) structure in the `backend` service.

## Project Structure & Ports

The three sub-projects run in reload mode and expose the following ports:

| Service | Directory | Primary Port | Description |
| :--- | :--- | :--- | :--- |
| `frontend` | `frontend/` | `5173` | Web UI (Vue 3) |
| `backend` | `backend/` | `8000` | Server API Service (FastAPI) |
| `sandbox` | `sandbox/` | `8080` | Sandbox API Service (FastAPI) |
| `sandbox` | `sandbox/` | `5900` | VNC Remote Desktop |
| `sandbox` | `sandbox/` | `9222` | Chrome DevTools Protocol (CDP) | 

## Agent Instructions: Computer Use & Tooling

The agent system is designed to perform tasks by interacting with a virtual computer environment.

### Computer Use Loop

When implementing or debugging the agent's core logic (`backend/app/application/services`), ensure the following loop is maintained for computer-based tasks:

1.  **Send Request**: Include the `computer` tool, display size, and the current environment screenshot.
2.  **Receive Action**: Process the model's response for a `computer_call` item (e.g., `click`, `type`, `scroll`, `wait`).
3.  **Execute Action**: Execute the requested action in the `sandbox` environment.
4.  **Capture State**: Capture a new screenshot of the updated environment.
5.  **Repeat**: Send a new request with the updated state as `computer_call_output`.

### Tool Context

-   **Browser Automation**: Use the built-in Playwright integration in the `backend` for controlled browser actions. The sandbox also offers raw CDP on port `9222` for advanced debugging.
-   **Shell/File**: All Shell commands and File operations must be routed through the `sandbox` API (`8080`) to ensure isolation and security.
-   **VNC Visualization**: The `backend` uses a WebSocket forward (`/api/v1/sessions/{session_id}/vnc`) to connect the `frontend`'s NoVNC component to the `sandbox`'s VNC service (`5900`).

### LLM Integration

The system uses an OpenAI-compatible API (OpenRouter/Gemini) for the PlanAct Agent.

-   **Complex Reasoning**: For tasks requiring deeper thought, use the `reasoning_effort` parameter with values like `"low"`, `"medium"`, or `"high"`, or use the `extra_body` field to set a specific `thinking_budget`.
-   **Multimodal Input**: When processing user requests that include images or audio, use the multimodal capabilities of the LLM by formatting the input as a list of text and `image_url` or `input_audio` objects.
-   **Structured Output**: Use the `client.beta.chat.completions.parse` method with a Pydantic `BaseModel` to ensure reliable JSON output for internal state management.

## API Context (Backend)

The `backend` service manages session state and communication. Key endpoints for agent-related logic are:

-   **Create Session**: `PUT /api/v1/sessions`
-   **Chat**: `POST /api/v1/sessions/{session_id}/chat` (This is the primary endpoint for the agent's interaction loop, which uses Server-Sent Events (SSE) for real-time updates: `message`, `plan`, `step`, `tool`, `error`, `done`).
-   **View Shell**: `POST /api/v1/sessions/{session_id}/shell`
-   **View File**: `POST /api/v1/sessions/{session_id}/file`

## External Tool Integration

-   **Hugging Face MCP**: The system supports external tool integration via the MCP protocol. The configured server is:
    ```json
    {
      "servers": {
        "hf-mcp-server": {
          "url": "https://huggingface.co/mcp?login"
        }
      }
    }
    ```
    Ensure any new tool integration respects the `backend/app/domain/external` interface definitions.

## Credits

*   **Likhon Sheikh** - [https://t.me/likhonsheikh](https://t.me/likhonsheikh)