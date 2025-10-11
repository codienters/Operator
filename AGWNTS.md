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
-   **Note on Sandbox**: If you see `sandbox-1 exited with code 0`, this is normal and indicates the image was successfully pulled.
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

OpenRouter a general-purpose AI Agent system that supports running various tools and operations in a sandbox environment.

Computer use
Build a computer-using agent that can perform tasks on your behalf.

These are the high-level steps you need to follow to integrate the computer use tool in your application:

Send a request to the model: Include the computer tool as part of the available tools, specifying the display size and environment. You can also include in the first request a screenshot of the initial state of the environment.

Receive a response from the model: Check if the response has any computer_call items. This tool call contains a suggested action to take to progress towards the specified goal. These actions could be clicking at a given position, typing in text, scrolling, or even waiting.

Execute the requested action: Execute through code the corresponding action on your computer or browser environment.

Capture the updated state: After executing the action, capture the updated state of the environment as a screenshot.

Repeat: Send a new request with the updated state as a computer_call_output, and repeat this loop until the model stops requesting actions or you decide to stop.

FROM ubuntu:22.04
ENV DEBIAN_FRONTEND=noninteractive

# 1) Install Xfce, x11vnc, Xvfb, xdotool, etc., but remove any screen lockers or power managers
RUN apt-get update && apt-get install -y \
    xfce4 \
    xfce4-goodies \
    x11vnc \
    xvfb \
    xdotool \
    imagemagick \
    x11-apps \
    sudo \
    software-properties-common \
    imagemagick \
 && apt-get remove -y light-locker xfce4-screensaver xfce4-power-manager || true \
 && apt-get clean && rm -rf /var/lib/apt/lists/*

# 2) Add the mozillateam PPA and install Firefox ESR
RUN add-apt-repository ppa:mozillateam/ppa \
 && apt-get update \
 && apt-get install -y --no-install-recommends firefox-esr \
 && update-alternatives --set x-www-browser /usr/bin/firefox-esr \
 && apt-get clean && rm -rf /var/lib/apt/lists/*

# 3) Create non-root user
RUN useradd -ms /bin/bash myuser \
    && echo "myuser ALL=(ALL) NOPASSWD:ALL" >> /etc/sudoers
USER myuser
WORKDIR /home/myuser

# 4) Set x11vnc password ("secret")
RUN x11vnc -storepasswd secret /home/myuser/.vncpass

# 5) Expose port 5900 and run Xvfb, x11vnc, Xfce (no login manager)
EXPOSE 5900
CMD ["/bin/sh", "-c", "\
    Xvfb :99 -screen 0 1280x800x24 >/dev/null 2>&1 & \
    x11vnc -display :99 -forever -rfbauth /home/myuser/.vncpass -listen 0.0.0.0 -rfbport 5900 >/dev/null 2>&1 & \
    export DISPLAY=:99 && \
    startxfce4 >/dev/null 2>&1 & \
    sleep 2 && echo 'Container running!' && \
    tail -f /dev/null \
"]


Deployment: Minimal deployment requires only an LLM service, with no dependency on other external services.
Tools: Supports Terminal, Browser, File, Web Search, and messaging tools with real-time viewing and takeover capabilities, supports external MCP tool integration.
Sandbox: Each task is allocated a separate sandbox that runs in a local Docker environment.
Task Sessions: Session history is managed through MongoDB/Redis, supporting background tasks.
Conversations: Supports stopping and interrupting, file upload and download.
Multilingual: Supports both Chinese and English.
Authentication: User login and authentication.


Project Structure
This project consists of three independent sub-projects:

frontend: frontend
backend:  backend
sandbox:  sandbox


All services will run in reload mode, and code changes will be automatically reloaded. The exposed ports are as follows:

5173: Web frontend port
8000: Server API service port
8080: Sandbox API service port
5900: Sandbox VNC port
9222: Sandbox Chrome browser CDP port
Note: In Debug mode, only one sandbox will be started globally

docker compose up -d
Note: If you see sandbox-1 exited with code 0, this is normal, as it ensures the sandbox image is successfully pulled locally.

Open your browser and visit http://localhost:5173 to access 


Sandbox is an isolated execution environment based on Docker containers, providing AI Agents with secure Shell command execution, file operations, and browser automation capabilities. The service offers API interfaces through FastAPI and supports interaction with backend services.

Technical Architecture
The sandbox service integrates multiple technologies to provide an operational environment for AI Agents:

sandbox/
├── app/                   # Main application directory
│   ├── api/               # API interface definitions
│   │   └── v1/            # API version v1
│   │       ├── shell.py   # Shell command execution interface
│   │       ├── file.py    # File operation interface
│   │       └── supervisor.py # Process management interface
│   ├── services/          # Service implementations
│   ├── schemas/           # FastAPI interface models
│   ├── models/            # Data models
│   ├── core/              # Core configurations
│   └── main.py            # Application entry point
├── Dockerfile             # Docker build file
├── requirements.txt       # Python dependencies
├── supervisord.conf       # Supervisor configuration
└── README.md              # Documentation
Core Features
The sandbox environment provides the following core features:

Shell Command Execution: Securely execute Shell commands with session management support
File Operations: Read, write, search, and manipulate the file system
Browser Environment:
Built-in Google Chrome browser
Chrome DevTools Protocol support
Remote debugging interface
VNC Remote Access:
VNC remote desktop service
WebSocket interface
Process Management: Manage component processes through Supervisor
System Requirements
Python 3.9+
Docker 20.10+

Port Information
8080: FastAPI service port
9222: Chrome remote debugging port
5900: VNC service port
5901: VNC WebSocket port

intelligent conversation agent system based on FastAPI and OpenAI API. The backend adopts Domain-Driven Design (DDD) architecture, supporting intelligent dialogue, file operations, Shell command execution, and browser automation.

Project Architecture
The project adopts Domain-Driven Design (DDD) architecture, clearly separating the responsibilities of each layer:

backend/
├── app/
│   ├── domain/          # Domain layer: contains core business logic
│   │   ├── models/      # Domain model definitions
│   │   ├── services/    # Domain services
│   │   ├── external/    # External service interfaces
│   │   └── prompts/     # Prompt templates
│   ├── application/     # Application layer: orchestrates business processes
│   │   ├── services/    # Application services
│   │   └── schemas/     # Data schema definitions
│   ├── interfaces/      # Interface layer: defines external system interfaces
│   │   └── api/
│   │       └── routes.py # API route definitions
│   ├── infrastructure/  # Infrastructure layer: provides technical implementation
│   └── main.py          # Application entry
├── Dockerfile           # Docker configuration file
├── run.sh               # Production environment startup script
├── dev.sh               # Development environment startup script
├── requirements.txt     # Project dependencies
└── README.md            # Project documentation
Core Features
Session Management: Create and manage conversation session instances
Real-time Conversation: Implement real-time conversation through Server-Sent Events (SSE)
Tool Invocation: Support for various tool calls, including:
Browser automation operations (using Playwright)
Shell command execution and viewing
File read/write operations
Web search integration
Sandbox Environment: Use Docker containers to provide isolated execution environments
VNC Visualization: Support remote viewing of the sandbox environment via WebSocket connection
Requirements
Python 3.9+
Docker 20.10+
MongoDB 4.4+
Redis 6.0+

API Documentation
Base URL: /api/v1

1. Create Session
Endpoint: PUT /api/v1/sessions
Description: Create a new conversation session
Request Body: None
Response:
{
  "code": 0,
  "msg": "success",
  "data": {
    "session_id": "string"
  }
}
2. Get Session
Endpoint: GET /api/v1/sessions/{session_id}
Description: Get session information including conversation history
Path Parameters:
session_id: Session ID
Response:
{
  "code": 0,
  "msg": "success",
  "data": {
    "session_id": "string",
    "title": "string",
    "events": []
  }
}
3. List All Sessions
Endpoint: GET /api/v1/sessions
Description: Get list of all sessions
Response:
{
  "code": 0,
  "msg": "success",
  "data": {
    "sessions": [
      {
        "session_id": "string",
        "title": "string",
        "latest_message": "string",
        "latest_message_at": 1234567890,
        "status": "string",
        "unread_message_count": 0
      }
    ]
  }
}
4. Delete Session
Endpoint: DELETE /api/v1/sessions/{session_id}
Description: Delete a session
Path Parameters:
session_id: Session ID
Response:
{
  "code": 0,
  "msg": "success",
  "data": null
}
5. Stop Session
Endpoint: POST /api/v1/sessions/{session_id}/stop
Description: Stop an active session
Path Parameters:
session_id: Session ID
Response:
{
  "code": 0,
  "msg": "success",
  "data": null
}
6. Chat with Session
Endpoint: POST /api/v1/sessions/{session_id}/chat
Description: Send a message to the session and receive streaming response
Path Parameters:
session_id: Session ID
Request Body:
{
  "message": "User message content",
  "timestamp": 1234567890,
  "event_id": "optional event ID"
}
Response: Server-Sent Events (SSE) stream
Event Types:
message: Text message from assistant
title: Session title update
plan: Execution plan with steps
step: Step status update
tool: Tool invocation information
error: Error information
done: Conversation completion
7. View Shell Session Content
Endpoint: POST /api/v1/sessions/{session_id}/shell
Description: View shell session output in the sandbox environment
Path Parameters:
session_id: Session ID
Request Body:
{
  "session_id": "shell session ID"
}
Response:
{
  "code": 0,
  "msg": "success",
  "data": {
    "output": "shell output content",
    "session_id": "shell session ID",
    "console": [
      {
        "ps1": "prompt string",
        "command": "executed command",
        "output": "command output"
      }
    ]
  }
}
8. View File Content
Endpoint: POST /api/v1/sessions/{session_id}/file
Description: View file content in the sandbox environment
Path Parameters:
session_id: Session ID
Request Body:
{
  "file": "file path"
}
Response:
{
  "code": 0,
  "msg": "success",
  "data": {
    "content": "file content",
    "file": "file path"
  }
}
9. VNC Connection
Endpoint: WebSocket /api/v1/sessions/{session_id}/vnc
Description: Establish a VNC WebSocket connection to the session's sandbox environment
Path Parameters:
session_id: Session ID
Protocol: WebSocket (binary mode)
Subprotocol: binary
Error Handling
All APIs return responses in a unified format when errors occur:

{
  "code": 400,
  "msg": "Error description",
  "data": null
}
Common error codes:

400: Request parameter error
404: Resource not found
500: Server internal error
Development Guide
Adding New Tools
Define the tool interface in the domain/external directory
Implement the tool functionality in the infrastructure layer
Integrate the tool in application/services


 AI chatbot application built with Vue 3 + TypeScript + Vite. This project is ported from the React version, maintaining the same functionality and interface design.

Project Structure
src/
├── assets/          # Static resources and CSS files
├── components/      # Reusable components
│   ├── ChatInput.vue    # Chat input component
│   ├── ChatMessage.vue  # Chat message component
│   ├── Sidebar.vue      # Sidebar component
│   ├── ToolPanel.vue    # Tool panel component
│   └── ui/              # UI components
├── pages/           # Page components
│   ├── ChatPage.vue     # Chat page
│   └── HomePage.vue     # Home page
├── App.vue          # Root component
├── main.ts          # Entry file
└── index.css        # Global styles

When a user initiates a conversation:

Web sends a request to create an Agent to the Server, which creates a Sandbox through /var/run/docker.sock and returns a session ID.
The Sandbox is an Ubuntu Docker environment that starts Chrome browser and API services for tools like File/Shell.
Web sends user messages to the session ID, and when the Server receives user messages, it forwards them to the PlanAct Agent for processing.
During processing, the PlanAct Agent calls relevant tools to complete tasks.
All events generated during Agent processing are sent back to Web via SSE.
When users browse tools:

Browser:
The Sandbox's headless browser starts a VNC service through xvfb and x11vnc, and converts VNC to websocket through websockify.
Web's NoVNC component connects to the Sandbox through the Server's Websocket Forward, enabling browser viewing.
Other tools: Other tools work on similar principles.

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

Please copy it now and write it down somewhere safe. You will not be able to see it again.

OpenRouter provides a unified API that gives you access to hundreds of AI models through a single endpoint, while automatically handling fallbacks and selecting the most cost-effective options. Get started with just a few lines of code using your preferred SDK or framework.

Looking for information about free models and rate limits? Please see the FAQ

In the examples below, the OpenRouter-specific headers are optional. Setting them allows your app to appear on the OpenRouter leaderboards. For detailed information about app attribution, see our App Attribution guide.

Using the OpenAI SDK

Python

TypeScript

from openai import OpenAI
client = OpenAI(
  base_url="https://openrouter.ai/api/v1",
  api_key="<OPENROUTER_API_KEY>",
)
completion = client.chat.completions.create(
  extra_headers={
    "HTTP-Referer": "<YOUR_SITE_URL>", # Optional. Site URL for rankings on openrouter.ai.
    "X-Title": "<YOUR_SITE_NAME>", # Optional. Site title for rankings on openrouter.ai.
  },
  model="openai/gpt-4o",
  messages=[
    {
      "role": "user",
      "content": "What is the meaning of life?"
    }
  ]
)
print(completion.choices[0].message.content)
Using the OpenRouter API directly
You can use the interactive Request Builder to generate OpenRouter API requests in the language of your choice.


Python

TypeScript

Shell

import requests
import json
response = requests.post(
  url="https://openrouter.ai/api/v1/chat/completions",
  headers={
    "Authorization": "Bearer <OPENROUTER_API_KEY>",
    "HTTP-Referer": "<YOUR_SITE_URL>", # Optional. Site URL for rankings on openrouter.ai.
    "X-Title": "<YOUR_SITE_NAME>", # Optional. Site title for rankings on openrouter.ai.
  },
  data=json.dumps({
    "model": "openai/gpt-4o", # Optional
    "messages": [
      {
        "role": "user",
        "content": "What is the meaning of life?"
      }
    ]
  })
)
The API also supports streaming. 

Gemini models are accessible using the OpenAI libraries (Python and TypeScript / Javascript) along with the REST API, by updating three lines of code and using your Gemini API key. If you aren't already using the OpenAI libraries, we recommend that you call the Gemini API directly.

Python
JavaScript
REST

from openai import OpenAI

client = OpenAI(
    api_key="GEMINI_API_KEY",
    base_url="https://generativelanguage.googleapis.com/v1beta/openai/"
)

response = client.chat.completions.create(
    model="gemini-2.5-flash",
    messages=[
        {"role": "system", "content": "You are a helpful assistant."},
        {
            "role": "user",
            "content": "Explain to me how AI works"
        }
    ]
)

print(response.choices[0].message)
What changed? Just three lines!

api_key="GEMINI_API_KEY": Replace "GEMINI_API_KEY" with your actual Gemini API key, which you can get in Google AI Studio.

base_url="https://generativelanguage.googleapis.com/v1beta/openai/": This tells the OpenAI library to send requests to the Gemini API endpoint instead of the default URL.

model="gemini-2.0-flash": Choose a compatible Gemini model

Thinking
Gemini 2.5 models are trained to think through complex problems, leading to significantly improved reasoning. The Gemini API comes with a "thinking budget" parameter which gives fine grain control over how much the model will think.

Unlike the Gemini API, the OpenAI API offers three levels of thinking control: "low", "medium", and "high", which map to 1,024, 8,192, and 24,576 tokens, respectively.

If you want to disable thinking, you can set reasoning_effort to "none" (note that reasoning cannot be turned off for 2.5 Pro models).

Python
JavaScript
REST

from openai import OpenAI

client = OpenAI(
    api_key="GEMINI_API_KEY",
    base_url="https://generativelanguage.googleapis.com/v1beta/openai/"
)

response = client.chat.completions.create(
    model="gemini-2.5-flash",
    reasoning_effort="low",
    messages=[
        {"role": "system", "content": "You are a helpful assistant."},
        {
            "role": "user",
            "content": "Explain to me how AI works"
        }
    ]
)

print(response.choices[0].message)
Gemini thinking models also produce thought summaries and can use exact thinking budgets. You can use the extra_body field to include these fields in your request.

Note that reasoning_effort and thinking_budget overlap functionality, so they can't be used at the same time.

Python
JavaScript
REST

from openai import OpenAI

client = OpenAI(
    api_key="GEMINI_API_KEY",
    base_url="https://generativelanguage.googleapis.com/v1beta/openai/"
)

response = client.chat.completions.create(
    model="gemini-2.5-flash",
    messages=[{"role": "user", "content": "Explain to me how AI works"}],
    extra_body={
      'extra_body': {
        "google": {
          "thinking_config": {
            "thinking_budget": 800,
            "include_thoughts": True
          }
        }
      }
    }
)

print(response.choices[0].message)
Streaming
The Gemini API supports streaming responses.

Python
JavaScript
REST

from openai import OpenAI

client = OpenAI(
    api_key="GEMINI_API_KEY",
    base_url="https://generativelanguage.googleapis.com/v1beta/openai/"
)

response = client.chat.completions.create(
  model="gemini-2.0-flash",
  messages=[
    {"role": "system", "content": "You are a helpful assistant."},
    {"role": "user", "content": "Hello!"}
  ],
  stream=True
)

for chunk in response:
    print(chunk.choices[0].delta)
Function calling
Function calling makes it easier for you to get structured data outputs from generative models and is supported in the Gemini API.

Python
JavaScript
REST

from openai import OpenAI

client = OpenAI(
    api_key="GEMINI_API_KEY",
    base_url="https://generativelanguage.googleapis.com/v1beta/openai/"
)

tools = [
  {
    "type": "function",
    "function": {
      "name": "get_weather",
      "description": "Get the weather in a given location",
      "parameters": {
        "type": "object",
        "properties": {
          "location": {
            "type": "string",
            "description": "The city and state, e.g. Chicago, IL",
          },
          "unit": {"type": "string", "enum": ["celsius", "fahrenheit"]},
        },
        "required": ["location"],
      },
    }
  }
]

messages = [{"role": "user", "content": "What's the weather like in Chicago today?"}]
response = client.chat.completions.create(
  model="gemini-2.0-flash",
  messages=messages,
  tools=tools,
  tool_choice="auto"
)

print(response)
Image understanding
Gemini models are natively multimodal and provide best in class performance on many common vision tasks.

Python
JavaScript
REST

import base64
from openai import OpenAI

client = OpenAI(
    api_key="GEMINI_API_KEY",
    base_url="https://generativelanguage.googleapis.com/v1beta/openai/"
)

# Function to encode the image
def encode_image(image_path):
  with open(image_path, "rb") as image_file:
    return base64.b64encode(image_file.read()).decode('utf-8')

# Getting the base64 string
base64_image = encode_image("Path/to/agi/image.jpeg")

response = client.chat.completions.create(
  model="gemini-2.0-flash",
  messages=[
    {
      "role": "user",
      "content": [
        {
          "type": "text",
          "text": "What is in this image?",
        },
        {
          "type": "image_url",
          "image_url": {
            "url":  f"data:image/jpeg;base64,{base64_image}"
          },
        },
      ],
    }
  ],
)

print(response.choices[0])
Generate an image
Note: Image generation is only available in the paid tier.
Generate an image:

Python
JavaScript
REST

import base64
from openai import OpenAI
from PIL import Image
from io import BytesIO

client = OpenAI(
    api_key="GEMINI_API_KEY",
    base_url="https://generativelanguage.googleapis.com/v1beta/openai/",
)

response = client.images.generate(
    model="imagen-3.0-generate-002",
    prompt="a portrait of a sheepadoodle wearing a cape",
    response_format='b64_json',
    n=1,
)

for image_data in response.data:
  image = Image.open(BytesIO(base64.b64decode(image_data.b64_json)))
  image.show()
Audio understanding
Analyze audio input:

Python
JavaScript
REST

import base64
from openai import OpenAI

client = OpenAI(
    api_key="GEMINI_API_KEY",
    base_url="https://generativelanguage.googleapis.com/v1beta/openai/"
)

with open("/path/to/your/audio/file.wav", "rb") as audio_file:
  base64_audio = base64.b64encode(audio_file.read()).decode('utf-8')

response = client.chat.completions.create(
    model="gemini-2.0-flash",
    messages=[
    {
      "role": "user",
      "content": [
        {
          "type": "text",
          "text": "Transcribe this audio",
        },
        {
              "type": "input_audio",
              "input_audio": {
                "data": base64_audio,
                "format": "wav"
          }
        }
      ],
    }
  ],
)

print(response.choices[0].message.content)
Structured output
Gemini models can output JSON objects in any structure you define.

Python
JavaScript

from pydantic import BaseModel
from openai import OpenAI

client = OpenAI(
    api_key="GEMINI_API_KEY",
    base_url="https://generativelanguage.googleapis.com/v1beta/openai/"
)

class CalendarEvent(BaseModel):
    name: str
    date: str
    participants: list[str]

completion = client.beta.chat.completions.parse(
    model="gemini-2.0-flash",
    messages=[
        {"role": "system", "content": "Extract the event information."},
        {"role": "user", "content": "John and Susan are going to an AI conference on Friday."},
    ],
    response_format=CalendarEvent,
)

print(completion.choices[0].message.parsed)
Embeddings
Text embeddings measure the relatedness of text strings and can be generated using the Gemini API.

Python
JavaScript
REST

from openai import OpenAI

client = OpenAI(
    api_key="GEMINI_API_KEY",
    base_url="https://generativelanguage.googleapis.com/v1beta/openai/"
)

response = client.embeddings.create(
    input="Your text string goes here",
    model="gemini-embedding-001"
)

print(response.data[0].embedding)
Batch API
You can create batch jobs, submit them, and check their status using the OpenAI library.

You'll need to prepare the JSONL file in OpenAI input format. For example:


{"custom_id": "request-1", "method": "POST", "url": "/v1/chat/completions", "body": {"model": "gemini-2.5-flash", "messages": [{"role": "user", "content": "Tell me a one-sentence joke."}]}}
{"custom_id": "request-2", "method": "POST", "url": "/v1/chat/completions", "body": {"model": "gemini-2.5-flash", "messages": [{"role": "user", "content": "Why is the sky blue?"}]}}
OpenAI compatibility for Batch supports creating a batch, monitoring job status, and viewing batch results.

Compatibility for upload and download is currently not supported. Instead, the following example uses the genai client for uploading and downloading files, the same as when using the Gemini Batch API.

Python

from openai import OpenAI

# Regular genai client for uploads & downloads
from google import genai
client = genai.Client()

openai_client = OpenAI(
    api_key="GEMINI_API_KEY",
    base_url="https://generativelanguage.googleapis.com/v1beta/openai/"
)

# Upload the JSONL file in OpenAI input format, using regular genai SDK
uploaded_file = client.files.upload(
    file='my-batch-requests.jsonl',
    config=types.UploadFileConfig(display_name='my-batch-requests', mime_type='jsonl')
)

# Create batch
batch = openai_client.batches.create(
    input_file_id=batch_input_file_id,
    endpoint="/v1/chat/completions",
    completion_window="24h"
)

# Wait for batch to finish (up to 24h)
while True:
    batch = client.batches.retrieve(batch.id)
    if batch.status in ('completed', 'failed', 'cancelled', 'expired'):
        break
    print(f"Batch not finished. Current state: {batch.status}. Waiting 30 seconds...")
    time.sleep(30)
print(f"Batch finished: {batch}")

# Download results in OpenAI output format, using regular genai SDK
file_content = genai_client.files.download(file=batch.output_file_id).decode('utf-8')

# See batch_output JSONL in OpenAI output format
for line in file_content.splitlines():
    print(line)    
The OpenAI SDK also supports generating embeddings with the Batch API. To do so, switch out the create method's endpoint field for an embeddings endpoint, as well as the url and model keys in the JSONL file:


# JSONL file using embeddings model and endpoint
# {"custom_id": "request-1", "method": "POST", "url": "/v1/embeddings", "body": {"model": "ggemini-embedding-001", "messages": [{"role": "user", "content": "Tell me a one-sentence joke."}]}}
# {"custom_id": "request-2", "method": "POST", "url": "/v1/embeddings", "body": {"model": "gemini-embedding-001", "messages": [{"role": "user", "content": "Why is the sky blue?"}]}}

# ...

# Create batch step with embeddings endpoint
batch = openai_client.batches.create(
    input_file_id=batch_input_file_id,
    endpoint="/v1/embeddings",
    completion_window="24h"
)
See the Batch embedding generation section of the OpenAI compatibility cookbook for a complete example.

extra_body
There are several features supported by Gemini that are not available in OpenAI models but can be enabled using the extra_body field.

extra_body features

cached_content	Corresponds to Gemini's GenerateContentRequest.cached_content.
thinking_config	Corresponds to Gemini's ThinkingConfig.
cached_content
Here's an example of using extra_body to set cached_content:

Python

from openai import OpenAI

client = OpenAI(
    api_key=MY_API_KEY,
    base_url="https://generativelanguage.googleapis.com/v1beta/"
)

stream = client.chat.completions.create(
    model="gemini-2.5-pro",
    n=1,
    messages=[
        {
            "role": "user",
            "content": "Summarize the video"
        }
    ],
    stream=True,
    stream_options={'include_usage': True},
    extra_body={
        'extra_body':
        {
            'google': {
              'cached_content': "cachedContents/0000aaaa1111bbbb2222cccc3333dddd4444eeee"
          }
        }
    }
)

for chunk in stream:
    print(chunk)
    print(chunk.usage.to_dict())
List models
Get a list of available Gemini models:

Python
JavaScript
REST

from openai import OpenAI

client = OpenAI(
  api_key="GEMINI_API_KEY",
  base_url="https://generativelanguage.googleapis.com/v1beta/openai/"
)

models = client.models.list()
for model in models:
  print(model.id)
Retrieve a model
Retrieve a Gemini model:

Python
JavaScript
REST

from openai import OpenAI

client = OpenAI(
  api_key="GEMINI_API_KEY",
  base_url="https://generativelanguage.googleapis.com/v1beta/openai/"
)

model = client.models.retrieve("gemini-2.0-flash")
print(model.id)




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

## Testing Instructions

-   **Test Runner**: Use the project's configured test runner (likely `pytest` for `backend`/`sandbox` and `vitest` for `frontend`).
-   **Execution**: Run tests within the specific sub-project directory.
-   **Coverage**: Add or update tests for any code you change, even if the change is minor. All tests must pass before a commit is considered complete.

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
