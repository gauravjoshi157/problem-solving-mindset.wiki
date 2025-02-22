# Meeting Scheduling Chatbot MVP - Minimum Viable Product

This document outlines the scope and functionality of the Minimum Viable Product (MVP) for the AI-Powered Meeting Scheduling Chatbot. The MVP will focus on the core features required for scheduling meetings, demonstrating the basic viability of the concept.

## MVP Goal

The primary goal of the MVP is to demonstrate the feasibility and value of the meeting scheduling chatbot concept.  This will be achieved by providing a simplified, but functional, version that allows users to schedule meetings via natural language and have them stored in a local SQLite database.  Google Calendar integration and sophisticated AI capabilities will be deferred to later iterations.

## Core Functionality (MVP Scope)

The MVP will include the following core functionalities:

1.  **Basic Natural Language Input:** The chatbot will accept simple natural language requests for scheduling meetings, such as:
    *   "Schedule a meeting with [Name] tomorrow at [Time]"
    *   "Meet [Name] [Day] at [Time]"
    *   The system will only be able to extract name, date and time. Description will be added later
2.  **Meeting Scheduling:**  The chatbot will schedule meetings based on the parsed user input.
3.  **SQLite Database Storage:** Meeting details (attendee, start time, end time, title - defaulting to "Meeting") will be stored in a local SQLite database.
4.  **Confirmation Message:** The chatbot will provide a confirmation message to the user after a meeting is successfully scheduled.
5.  **Simple Listing of Meetings:** The chatbot will be able to display a list of scheduled meetings (e.g., "Show me my meetings.").

## User's Perspective

From the user's point of view, the chatbot will act as a personal meeting assistant. They can interact with it using natural language commands, such as:

*   "Schedule a meeting with John Smith tomorrow at 2 PM for a project update."
*   "Reschedule my meeting with Jane Doe to next Wednesday at 10 AM."
*   "Cancel my appointment with the team on Friday."
*   "Suggest the best time to meet with Sarah next week."

The chatbot will understand these requests, check user availability (considering existing calendar events), and automatically schedule, reschedule, or cancel meetings. Users will receive confirmations and updates directly from the chatbot, and the changes will be reflected in their Google Calendar.

## Functionalities

The key functionalities of the AI-powered meeting scheduling chatbot include:

1.  **Natural Language Understanding:** Interprets user requests expressed in natural language using the LLaMA model and LangChain.
2.  **Meeting Scheduling:** Schedules new meetings based on user requests, considering participant availability.
3.  **Meeting Rescheduling:** Modifies existing meeting times based on user instructions and availability.
4.  **Meeting Cancellation:** Removes meetings from the schedule upon user request.
5.  **Availability Suggestion:** Suggests optimal meeting times based on user preferences and calendar data.
6.  **Conflict Detection:** Identifies and prevents scheduling conflicts by checking for overlapping events.
7.  **Google Calendar Integration:** Synchronizes meeting data with the user's Google Calendar, ensuring events are accurately reflected in both systems.
8.  **User Management:** Manages user accounts and preferences, allowing for personalized scheduling experiences.
9.  **Interaction Logging:** Logs user interactions to improve the AI model's performance and understanding of user needs.

## Libraries and Working Details

| Library       | Description                                                                                                                                                                                                                                                                                          | Working Details                                                                                                                                                                                                                                                          |
|---------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| FastAPI       | A modern, fast (high-performance), web framework for building APIs with Python.                                                                                                                                                                                                                  | Used as the core framework for building the API endpoints that handle user requests and interact with the other components. It provides routing, request handling, and response serialization (Pydantic).                                                                |
| Uvicorn       | An ASGI (Asynchronous Server Gateway Interface) server for running Python web applications.                                                                                                                                                                                                        | Serves as the web server to run the FastAPI application. It handles incoming HTTP requests and passes them to FastAPI for processing.                                                                                                                                   |
| LangChain      | A framework for developing applications powered by language models. Provides tools for parsing, chaining, and interacting with language models.                                                                                                                                                   | Used to structure and streamline interactions with the LLaMA model. This includes tasks like parsing user input, constructing prompts, and managing the flow of information between the chatbot and the language model.                                                     |
| LLaMA          | A large language model used for natural language understanding and generation.                                                                                                                                                                                                                   | Analyzes user input to understand the intent behind the request (e.g., scheduling a meeting, rescheduling, canceling). Also, generates human-like responses to communicate with the user and confirm actions.                                                           |
| SQLite        | A self-contained, high-reliability, embedded, full-featured, public-domain, SQL database engine.                                                                                                                                                                                                    | Used to store user data (usernames, emails), meeting details (title, description, start time, end time), and potentially interaction logs. Provides a persistent storage solution for the chatbot's data.                                                              |
| Google Calendar API | Allows programmatic access to Google Calendar for reading, creating, updating, and deleting events. Requires OAuth 2.0 authentication.                                                                                                                                                           | Used to synchronize meeting data with the user's Google Calendar. This ensures that scheduled meetings are added to the user's calendar and that any changes (reschedules, cancellations) are reflected in the calendar as well.                                            |
| Pydantic      | A data validation and settings management library using Python type annotations.                                                                                                                                                                                                                 |  Used for defining data models (like `UserCreate`, `EventCreate`, `UserResponse`, `EventResponse`) to validate incoming request data and serialize outgoing response data in a consistent and type-safe manner.  This helps ensure data quality and API consistency. |
| `sqlite3`     | The Python standard library module for interacting with SQLite databases.                                                                                                                                                                                                                            | Used directly to connect to and interact with the SQLite database, execute SQL queries (e.g., CREATE TABLE, INSERT, SELECT, UPDATE, DELETE), and manage database transactions.                                                                                              |
| `pytest` (Testing)       |  A testing framework that makes it easy to write and run tests.                                                                                                                                                                                                                            | Used for creating unit tests to verify the functionality of the chatbot's components (e.g., scheduling logic, database interactions, AI model responses). Helps ensure the chatbot's reliability and correctness.                                                               |

This expanded document provides a comprehensive overview of the project, including the user's perspective, key functionalities, and a detailed breakdown of the libraries used and their respective roles.



## Technologies Used

*   **Python:** Programming language
*   **FastAPI:** Web framework for building APIs
*   **Uvicorn:** ASGI server for running FastAPI applications
*   **LangChain:** Framework for developing applications powered by language models
*   **LLaMA:** Large Language Model for understanding user requests
*   **SQLite:** Lightweight database for storing user and event data
*   **Google Calendar API:** For synchronizing events with Google Calendar
*   **VS Code:** Integrated Development Environment

## Project Phases

### Phase 1: Foundation Setup (Days 1-4)

**Focus:** Set up the environment, FastAPI framework, and SQLite database.

**Day 1: Environment Setup**

*   **Tasks:**
    *   Install Python, VS Code, and essential libraries: FastAPI, Uvicorn, LangChain, sqlite3, and Google API libraries.
    *   Create a virtual environment using `python -m venv venv` and activate it.
*   **Folder Structure:**

    The project should be organized into the following directories and files. This is just a starting point; you may need to adjust it as your project grows.

    ```
    ├── main.py             # Entry point for the FastAPI application
    ├── database/
    │   ├── __init__.py      # Makes 'database' a Python package
    │   └── database.py      # Contains database connection logic and table definitions
    ├── services/
    │   ├── __init__.py      # Makes 'services' a Python package
    │   ├── chatbot.py       # Handles core chatbot logic (scheduling, etc.)
    │   └── google_calendar.py # Handles Google Calendar API interactions
    ├── ai/
    │   ├── __init__.py      # Makes 'ai' a Python package
    │   └── llama.py         # Contains LLaMA model loading and interaction logic
    └── tests/               # Optional, but recommended for unit tests.
        ├── __init__.py      # Makes 'tests' a Python package
        └── test_chatbot.py  # Contains unit tests for chatbot functions.
    ```

    *   **`main.py`:** This is the main entry point for your FastAPI application. It defines the API routes and integrates with the other modules.
    *   **`database/`:**  This directory contains all database-related code.
        *   **`database.py`:** This file contains the logic for connecting to the SQLite database and defining the database tables (User, Event).
        *   **`__init__.py`:** This empty file makes the `database` directory a Python package, allowing you to import modules from it.
    *   **`services/`:** This directory contains code related to the chatbot's core functionality and external service integrations.
        *   **`chatbot.py`:**  This file contains the core chatbot logic, such as scheduling events, rescheduling events, and checking for conflicts.
        *   **`google_calendar.py`:** This file handles the integration with the Google Calendar API, including adding, updating, and deleting events in the user's calendar.
        *   **`__init__.py`:** This empty file makes the `services` directory a Python package.
    *   **`ai/`:** This directory contains code related to the AI integration with LLaMA and LangChain.
        *   **`llama.py`:** This file contains the logic for loading the LLaMA model, generating responses, and suggesting meeting times.
        *   **`__init__.py`:** This empty file makes the `ai` directory a Python package.
    *   **`tests/`:** (Optional, but highly recommended) This directory contains unit tests for your code.
        *   **`test_chatbot.py`:** This file contains unit tests for the functions in `services/chatbot.py`.
        *   **`__init__.py`:** This empty file makes the `tests` directory a Python package.

**Day 2: FastAPI Basic Setup**

*   **Tasks:**
    *   Define `main.py` with a basic FastAPI app using `FastAPI()`.
    *   Add a root endpoint `/` using the method `get_root()` that returns a welcome message.
    *   Use `uvicorn.run()` to launch the app locally and test it in the browser.

**Day 3: SQLite Database Configuration**

*   **Tasks:**
    *   Create `database/database.py` to connect to SQLite using `sqlite3.connect()`.
    *   Define `User` and `Event` tables using SQL commands with attributes:
        *   `User`: `id`, `username`, `email`
        *   `Event`: `id`, `user_id`, `title`, `description`, `start_time`, `end_time`
    *   Store the database as `database.db` within the `database` folder.

**Day 4: API Routes for User Management**

*   **Tasks:**
    *   In `main.py`, define routes:
        *   `POST /users/` using `add_user()` to insert a new user into SQLite.
        *   `GET /users/{user_id}` using `get_user()` to fetch user details.
    *   Use Pydantic models named `UserCreate` and `UserResponse` for input and output validation.
    *   Test using Postman or FastAPI Swagger UI (`http://127.0.0.1:8000/docs`).

### Phase 2: Core Chatbot Development (Days 5-8)

**Focus:** Build chatbot logic to handle scheduling and rescheduling meetings.

**Day 5: Define Chatbot Functions**

*   **Tasks:**
    *   In `services/chatbot.py`, create methods:
        *   `schedule_event(user_id, title, description, start_time, end_time)` to add an event.
        *   `get_event(event_id)` to fetch event details.
    *   Store event data using `sqlite3.execute()` and commit changes.

**Day 6: API Routes for Events**

*   **Tasks:**
    *   Define FastAPI routes in `main.py`:
        *   `POST /events/` using `create_event()` to schedule an event.
        *   `GET /events/{event_id}` using `get_event()` to retrieve event details.
        *   `DELETE /events/{event_id}` using `delete_event()` to cancel an event.
    *   Validate inputs using Pydantic models named `EventCreate` and `EventResponse`.

**Day 7: Rescheduling Logic and Error Handling**

*   **Tasks:**
    *   In `services/chatbot.py`, add:
        *   `reschedule_event(event_id, new_start_time, new_end_time)` to update event timing.
    *   Use `check_event_conflict()` to prevent overlapping schedules.
    *   Handle errors using `HTTPException` from FastAPI for invalid event IDs or time conflicts.

**Day 8: Code Modularity and Testing**

*   **Tasks:**
    *   Refactor code into separate files for better maintainability.
    *   Add unit tests in `tests/test_chatbot.py` using `pytest` for methods like `schedule_event()`, `get_event()`, and `reschedule_event()`.
    *   Ensure tests cover valid inputs, conflicts, and edge cases.

### Phase 3: AI Integration with LLaMA and LangChain (Days 9-12)

**Focus:** Enhance the chatbot with AI capabilities to understand user requests and suggest optimal meeting times.

**Day 9: Install and Configure LLaMA**

*   **Tasks:**
    *   Download the LLaMA model and install LangChain using `pip install langchain`.
    *   In `ai/llama.py`, initialize LLaMA with `load_llama_model()` to load the model into memory.  (Specific instructions depend on the LLaMA model you are using).

**Day 10: Integrate AI-Driven Responses**

*   **Tasks:**
    *   Create `generate_response(user_input)` in `ai/llama.py` using LLaMA to analyze input text.
    *   Use LangChain to parse scheduling requests like "Book a meeting with John tomorrow at 10 AM".

**Day 11: Optimize Meeting Scheduling with AI**

*   **Tasks:**
    *   Define `suggest_meeting_time(user_id, preferred_start, preferred_end)` to suggest available slots.
    *   Let LLaMA prioritize back-to-back meetings by analyzing event data from SQLite.

**Day 12: Fine-Tune AI Behavior**

*   **Tasks:**
    *   Store user interaction logs using `log_interaction(user_id, input_text, response_text)`.
    *   Allow AI to improve its recommendations based on past scheduling patterns.

### Phase 4: Google Calendar Integration and Final Testing (Days 13-16)

**Focus:** Connect the chatbot with Google Calendar and ensure the system works end-to-end.

**Day 13: Google Calendar API Setup**

*   **Tasks:**
    *   Enable Google Calendar API via Google Cloud Console and download `credentials.json`.
    *   Store the file in the `services` folder and set up OAuth using `google.oauth2.credentials`.
    *   Authenticate users with `get_google_calendar_service()` that uses OAuth tokens.

**Day 14: Calendar Sync Functions**

*   **Tasks:**
    *   In `services/google_calendar.py`, create methods:
        *   `add_event_to_calendar(user_id, title, start_time, end_time)`
        *   `update_event_in_calendar(event_id, new_start_time, new_end_time)`
        *   `delete_event_from_calendar(event_id)`
    *   Use `build('calendar', 'v3', credentials=creds)` to interact with Google Calendar API.

**Day 15: End-to-End Testing**

*   **Tasks:**
    *   Test chatbot features using natural language requests like "Schedule a meeting with John tomorrow at 10 AM".
    *   Verify that events are correctly added to both SQLite and Google Calendar.
    *   Ensure the chatbot handles rescheduling and cancellations seamlessly.

**Day 16: Final Review and Documentation**

*   **Tasks:**
    *   Review code for best practices and modular design.
    *   Write a `README.md` with setup instructions, usage examples, and API routes.
    *   Ensure the SQLite database, LLaMA AI, and Google Calendar integration work together smoothly.