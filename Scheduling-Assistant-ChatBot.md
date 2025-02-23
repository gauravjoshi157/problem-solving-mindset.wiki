# **MVP: AI-Enhanced Smart Scheduling Assistant**

## 1. Vision and Core Offering

*   **Vision:** A smart scheduling assistant that significantly simplifies event management by understanding natural language, recognizing user intent, proactively suggesting optimal meeting times, and seamlessly integrating with Google Calendar.
*   **Core Offering (MVP+):** The ability to create, reschedule, and *intelligently find* new events in Google Calendar via natural language input. This includes intent recognition, smart suggestions, and fuzzy matching for a more conversational user experience.

## 2. Key Features (MVP+)

*   **Natural Language Understanding (NLU) and Intent Recognition:** The LLM classifies user intent (Create, Reschedule, Delete, Check Availability, Find Meeting Time, Show Calendar).
*   **Natural Language Event Creation, Rescheduling, and Deletion:** User types in event descriptions ("Schedule a meeting with John on Friday at 2 PM for one hour," "Reschedule my meeting with John to next Tuesday," "Cancel the meeting with Sarah tomorrow").
*   **Event Detail Extraction:** LLM extracts the event title, date, time, duration, attendees, and location.
*   **Smart Suggestions and Contextual Awareness:**
    *   Suggests alternative times if the original is unavailable, considering existing calendar events.
    *   Understands context from previous interactions (e.g., "No, make it later" refers to the previous event and adjusts the time).
    *   Answers questions about the user's calendar (e.g., "What meetings do I have tomorrow?").
*   **Fuzzy Matching and Error Correction:**
    *   Handles ambiguous dates/times ("next Tuesday," "around lunchtime").
    *   Suggests spelling corrections.
    *   Asks clarifying questions for incomplete information.
*   **Meeting Time Finder:** The user provides a list of attendees and a desired date range. The chatbot finds the optimal meeting time that minimizes conflicts, considering attendee availability and (optionally) their working hours.
*   **Google Calendar Integration:** Adds, updates, and deletes events in the user's Google Calendar.
*   **Confirmation:** The chatbot confirms event details with the user before making changes.
*   **Error Handling:** Handles invalid date formats, missing information, calendar API errors, and LLM output errors gracefully.

## 3. Technical Setup

*   **Programming Language:** Python (essential).
*   **LLM:** LLaMA (Meta AI). *Important*: Accessing and using LLaMA requires careful adherence to Meta's licensing terms and access procedures. Ensure you comply with all requirements.
*   **LLM Library:** `transformers` (Hugging Face) - for loading and interacting with LLaMA.
*   **Backend Framework:** FastAPI (for creating the API endpoints and handling requests).
*   **Google Calendar API:** `google-api-python-client`, `google-auth-httplib2`, `google-auth-oauthlib`.
*   **Virtual Environment:** `venv`.
*   **Environment Variables:** `python-dotenv`.
*   **Asynchronous Operations:** `asyncio` (FastAPI is designed for asynchronous operations, which are important for handling LLM inference efficiently).
*   **Pydantic:** For data validation and serialization in FastAPI.

## 4. System Instructions

The chatbot MUST:

1.  **Accurately Extract Event Details:** Extract event details (title, date, time, duration, attendees, location) from user prompts in natural language.
2.  **Recognize User Intent:** Classify the user's intent (Create, Reschedule, Delete, Check Availability, Find Meeting Time, Show Calendar) from their natural language input.
3.  **Validate Data:** Validate extracted data (e.g., check for valid date formats, reasonable time ranges, valid email addresses).
4.  **Confirm with User:** Confirm event details with the user before adding, updating, or deleting the event.
5.  **Handle Rescheduling Intelligently:** Suggest alternative times if the original is unavailable, considering the user's calendar and context.
6.  **Find Optimal Meeting Times:** When requested, find the optimal meeting time for a group of attendees, considering their availability and (optionally) their working hours.
7.  **Provide Smart Suggestions:** Offer helpful suggestions based on the user's input and the current context (e.g., suggesting alternative times, correcting spelling errors, asking clarifying questions).
8.  **Maintain Context:** "Remember" previous interactions to understand references like "it," "later," or "tomorrow." Use a simple session memory to store the conversation history and include it in prompts to the LLM.
9.  **Answer Calendar Questions:** Answer questions about the user's calendar (e.g., "What meetings do I have tomorrow?").
10. **Handle Errors Gracefully:** Provide helpful error messages if it can't understand the user's request or encounters problems with the calendar or LLM.
11. **Update Google Calendar in Real-Time:** Accurately update the Google Calendar with created, updated, or deleted events.
12. **Use Fuzzy Matching:** Interpret ambiguous date/time references.
13. **Adhere to Formatting:** Follow the JSON format requested in the prompt.
14.  **Enforce Attendee Validation:** The list of attendees should be checked against the contact list or a predefined set of valid email addresses or usernames.
15.  **Implement Working Hours:** Utilize the working hours of the user and the attendees to make the scheduler more accurate and avoid scheduling the meeting in non working hours.

## Output

*   A functional chatbot accessible through a FastAPI API.
*   Correct event creation, updating, and deletion in the user's Google Calendar.
*   Intelligent meeting time finding.
*   Clear user prompts and confirmations delivered through the API.
*   Error handling and informative messages returned as API responses.
*   Well-structured, commented code adhering to FastAPI conventions.

## 5. Development Phases (16 Days - Adjusted): Detailed Implementation Days (with Method & Parameter Hints)

*   **Phase 1: Project Setup and Google Calendar API (Days 1-3)**

    *   **Overall Goal:** Establish the development environment, gain proficiency in interacting with the Google Calendar API, and set up the basic FastAPI structure.

    *   **Day 1: Environment Setup and Authentication**
        *   *Tasks:*
            *   Create project directory and initialize a Git repository.
            *   Set up and activate a virtual environment.
            *   Install required Python packages (`google-api-python-client`, `google-auth-httplib2`, `google-auth-oauthlib`, `python-dotenv`, `transformers`, `fastapi`, `uvicorn`, `pydantic`).
            *   Create a `.gitignore` file and add sensitive files.
            *   Create a GitHub repository and link it to your local repository.
            *   Configure authentication with the Google Calendar API using the Google Cloud Console.
        *   *Deliverables:*
            *   A working virtual environment with all necessary packages installed.
            *   A `.gitignore` file configured to prevent sensitive data from being committed.
            *   Successfully authenticated connection to the Google Calendar API.
            *   A basic FastAPI application structure.

    *   **Day 2: Basic Calendar Operations (Read/Write) and FastAPI Integration**
        *   *Tasks:*
            *   Explore the Google Calendar API documentation.
            *   Implement `list_events(calendar_id="primary")` to list upcoming events. Consider adding parameters for `max_results` and `time_min`.
            *   Implement `create_event(calendar_id="primary", event_data: dict)` to create a basic test event. The `event_data` dict should contain the event title, start time, end time, and description.
            *   Create FastAPI endpoints using `app.get("/events")` to expose `list_events` and `app.post("/events")` to expose `create_event`.
        *   *Deliverables:*
            *   Functionality to list upcoming events in your Google Calendar (accessible via a FastAPI endpoint).
            *   Functionality to create a test event programmatically (accessible via a FastAPI endpoint).

    *   **Day 3: Code Refactoring, Error Handling, and Pydantic Models**
        *   *Tasks:*
            *   Refactor code for better organization and readability.
            *   Implement `try...except` blocks.
            *   Move API credentials to a `.env` file.
            *   Define Pydantic models for request and response data:
                *   `EventCreateRequest(title: str, start_time: datetime, end_time: datetime, description: str = None)`
                *   `EventResponse(id: str, title: str, start_time: datetime, end_time: datetime, description: str = None)`
        *   *Deliverables:*
            *   Well-structured and modular code.
            *   Robust error handling.
            *   Secure credentials.
            *   Pydantic models for data validation and API interactions.

*   **Phase 2: LLaMA Integration and Intent Recognition (Days 4-6)**

    *   **Overall Goal:** Integrate LLaMA and implement intent recognition to understand user requests.

    *   **Day 4: LLaMA Setup and Basic Interaction**
        *   *Tasks:*
            *   Obtain access to LLaMA.
            *   Load the LLaMA model and tokenizer.
            *   Implement `generate_text(prompt: str)` to interact with LLaMA.
        *   *Deliverables:*
            *   Loaded LLaMA model and tokenizer.
            *   `generate_text` function to send prompts and receive responses.

    *   **Day 5: Intent Recognition - Prompt Engineering and Data Collection**
        *   *Tasks:*
            *   Design prompts for intent classification. The prompt should include the user input and ask LLaMA to classify the intent into a predefined category.
            *   Create a dataset of sample user inputs and their corresponding intents (e.g., "Create", "Reschedule", "Delete").
        *   *Deliverables:*
            *   Effective intent recognition prompts.
            *   Intent classification dataset.

    *   **Day 6: Advanced Prompt Engineering and FastAPI Integration**
        *   *Tasks:*
            *   Experiment with prompts for fuzzy matching and incomplete information.
            *   Implement a FastAPI endpoint `app.post("/intent")` that receives user input and returns the recognized intent using `generate_text` function.
            *   Define Pydantic models for request and response data:
                *   `IntentRequest(text: str)`
                *   `IntentResponse(intent: str)`
        *   *Deliverables:*
            *   Fuzzy matching and incomplete information prompts.
            *   FastAPI endpoint for intent recognition.

*   **Phase 3: Event Extraction and Smart Suggestions (Days 7-9)**

    *   **Overall Goal:** Extract event details from user input and implement smart suggestions.

    *   **Day 7: Event Extraction - JSON Format and Data Validation**
        *   *Tasks:*
            *   Design a prompt to extract event details in JSON format.
            *   Implement `extract_event_details(text: str) -> dict` to parse the JSON and return a dictionary containing the event title, date, time, duration, attendees, and location.
            *   Use Pydantic models (e.g., `EventDetails`) for data validation.
        *   *Deliverables:*
            *   JSON extraction prompt.
            *   `extract_event_details` function.
            *   Pydantic models for data validation.

    *   **Day 8: Smart Suggestions (Part 1) - Availability Checking**
        *   *Tasks:*
            *   Implement `get_availability(calendar_id: str, start_time: datetime, end_time: datetime) -> list` to query the Google Calendar API for availability.
            *   Implement `is_time_available(calendar_id: str, start_time: datetime, end_time: datetime) -> bool`.
        *   *Deliverables:*
            *   `get_availability` function.
            *   `is_time_available` function.

    *   **Day 9: Smart Suggestions (Part 2) - LLaMA Integration and FastAPI**
        *   *Tasks:*
            *   Integrate availability checking with LLaMA.
            *   Design prompts to have LLaMA generate natural language suggestions for alternative meeting times.
            *   Create a FastAPI endpoint `app.post("/suggestions")` to expose the smart suggestion functionality.
        *   *Deliverables:*
            *   LLaMA-powered suggestions.
            *   FastAPI endpoint for smart suggestions.

*   **Phase 4: Connecting the Pieces (Days 10-12)**

    *   **Overall Goal:** Integrate all components into a functional chatbot API.

    *   **Day 10: System Integration - LLaMA, Calendar, Intent Recognition, FastAPI**
        *   *Tasks:*
            *   Connect all components within the FastAPI application.
            *   Create a workflow that processes user input, identifies intent, extracts event details, checks availability, generates suggestions, and updates the calendar.  The main function is to define a route in fastAPI.
        *   *Deliverables:*
            *   A fully integrated system accessible through the FastAPI API.

    *   **Day 11: User Confirmation and Context Awareness**
        *   *Tasks:*
            *   Implement a user confirmation step using FastAPI to handle responses.
            *   Implement context awareness by storing conversation history (e.g., in a dictionary) and including it in prompts to LLaMA.  Create `ConversationState` class with properties like: `user_id: str`, `last_intent: str = None`, `last_event_details: dict = None`, `conversation_history: List[str] = []`
        *   *Deliverables:*
            *   User confirmation step.
            *   Context-aware chatbot.

    *   **Day 12: Refactoring and Code Quality**
        *   *Tasks:*
            *   Refactor code.
            *   Add comments.
            *   Write unit tests.
        *   *Deliverables:*
            *   Maintainable codebase.

*   **Phase 5: Meeting Time Finder (Days 13-14)**

    *   **Overall Goal:** Implement the Meeting Time Finder feature within the FastAPI application.

    *   **Day 13: Meeting Time Finder - Algorithm Design**
        *   *Tasks:*
            *   Design `find_optimal_meeting_time(attendees: List[str], date_range: Tuple[datetime, datetime], duration: timedelta)` algorithm.
            *   Consider factors such as attendee availability, meeting duration, and working hours (you might need to add a parameter for working hours).
        *   *Deliverables:*
            *   Meeting Time Finder algorithm.

    *   **Day 14: Meeting Time Finder - LLaMA Integration and FastAPI Endpoint**
        *   *Tasks:*
            *   Integrate the Meeting Time Finder algorithm with LLaMA.
            *   Design prompts to have LLaMA present the top meeting time options.
            *   Create a FastAPI endpoint `app.post("/find_meeting")` to expose this functionality.
        *   *Deliverables:*
            *   LLaMA-powered presentation of meeting time options.
            *   FastAPI endpoint for the Meeting Time Finder.

*   **Phase 6: Testing, Deployment, and Documentation (Days 15-16)**

    *   **Overall Goal:** Finalize the chatbot API, test it thoroughly, and deploy it.

    *   **Day 15: Testing and Optimization**
        *   *Tasks:*
            *   Conduct comprehensive testing of all FastAPI endpoints and core logic.
            *   Identify and fix any bugs or performance bottlenecks.
            *   Optimize LLaMA inference for faster response times (consider techniques like caching or quantization).
        *   *Deliverables:*
            *   Fully tested and optimized chatbot API.

    *   **Day 16: Documentation and Deployment**
        *   *Tasks:*
            *   Write comprehensive documentation for the FastAPI API (using tools like Swagger or ReDoc).
            *   Deploy the FastAPI application to a cloud platform (e.g., Heroku, AWS, Google Cloud).
        *   *Deliverables:*
            *   Comprehensive API documentation.
            *   Deployed and accessible chatbot API.

## 6. Business and Monetization Strategy (Future - Not for MVP+)

*   Freemium Model
*   Subscription Model
*   Integration with Other Services
*   API Access

## 7. Future-Proofing and Adaptability

*   **Modular Design:** Maintain a modular design to easily swap out components.
*   **API Abstraction:** Abstract away the details of the Google Calendar API.
*   **LLM Flexibility:** Design your code to be flexible enough to work with different LLMs (even though you're using LLaMA now). Consider using an abstract class or interface for LLM interaction.
*   **FastAPI Structure:** Adhere to FastAPI best practices for scalability and maintainability.

## 8. Timeline and Effort

*   Total Time: 16 working days (likely requires significant extension due to the complexity of LLaMA and FastAPI).
*   Daily Effort: Expect to dedicate at least 10-12 hours per day. This requires substantial expertise in Python, APIs, LLMs, and web development.

## Proposed Folder Structure

```
smart_scheduler/
├── .env                  # Stores API keys and sensitive information
├── .gitignore
├── README.md
├── requirements.txt      # Lists all dependencies
├── smart_scheduler/
│   ├── __init__.py
│   ├── main.py           # FastAPI application entry point
│   ├── api/              # Define API enpoints
│   │   ├── __init__.py
│   │   ├── calendar_api.py   # API routes related to calendar operations
│   │   ├── intent_api.py     # API routes related to intent recognition
│   │   ├── suggestion_api.py # API routes related to suggestions
│   │   ├── meeting_api.py    # API routes related to meeting time finder
│   ├── models/           # Pydantic models for data validation
│   │   ├── __init__.py
│   │   ├── event.py          # Pydantic models for events
│   │   ├── intent.py         # Pydantic models for intent recognition
│   │   ├── suggestions.py    # Pydantic models for suggestions
│   ├── services/          # Business logic and external API interactions
│   │   ├── __init__.py
│   │   ├── calendar_service.py # Google Calendar API interaction logic
│   │   ├── llama_service.py    # LLaMA model interaction logic
│   │   ├── intent_service.py   # Intent recognition logic
│   │   ├── suggestion_service.py  #Smart suggestion logic
│   │   ├── meeting_time_finder.py # Meeting Time Finding algorithm Logic
│   ├── utils/
│   │   ├── __init__.py
│   │   ├── context_manager.py  # context awareness
│   │   ├── data_validation.py  # data validation
│   └── tests/           # Unit tests (optional for MVP but recommended)
│       ├── __init__.py
│       ├── test_calendar_service.py
│       ├── test_llama_service.py
│       └── test_intent_service.py
```

## Explanation of Folder Structure

*   **`smart_scheduler/` (Top-Level):** The root directory for your project.
*   **`.env`:** Stores sensitive information like API keys. *Never* commit this file to version control.
*   **`.gitignore`:** Specifies intentionally untracked files that Git should ignore (e.g., `.env`, `__pycache__`).
*   **`requirements.txt`:** Lists all the Python packages your project depends on, making it easy to recreate the environment.
*   **`smart_scheduler/` (Inner Directory):** A Python package containing the source code for your application.
*   **`main.py`:** The entry point for your FastAPI application. This file will initialize the FastAPI app, define the API endpoints, and start the server.
*   **`api/`:** This directory contains modules that define the API routes and handle requests. Each file within this folder groups related endpoints.
    *   **`calendar_api.py`:** API routes related to creating, reading, updating, and deleting calendar events.
    *   **`intent_api.py`:** API route for receiving user input and determining the user's intent using the LLM.
    *   **`suggestion_api.py`:** API route for getting smart suggestions for meeting times.
    *   **`meeting_api.py`:** API route for the meeting time finder.
*   **`models/`:** Contains Pydantic models, which define the structure of your data and provide validation. This helps ensure data consistency throughout your application.
    *   **`event.py`:** Pydantic models for representing calendar events (e.g., `EventCreate`, `EventRead`).
    *   **`intent.py`:** Pydantic models for intent requests and responses (e.g., `IntentRequest`, `IntentResponse`).
    *   **`suggestions.py`:** Pydantic models for representing meeting time suggestions.
*   **`services/`:** Contains modules that encapsulate the business logic of your application. This is where you'll interact with external APIs (like the Google Calendar API) and the LLM.
    *   **`calendar_service.py`:** Handles interactions with the Google Calendar API (e.g., creating events, reading availability).
    *   **`llama_service.py`:** Handles interactions with the LLaMA model (e.g., generating text, classifying intent).
    *   `intent_service.py`: contain all intent related logic.
    *   `suggestion_service.py`: contain Smart Suggestion Logic.
    *   `meeting_time_finder.py`: meeting time finding algorithm and logic.
*   **`utils/`:** contains utility function such as context management and data validation.
*   **`tests/`:** (Optional for the MVP, but highly recommended) Contains unit tests to ensure your code is working correctly.

This structure promotes modularity, testability, and maintainability. You can adapt it based on your project's specific needs.

## Key Considerations and Challenges

*   **LLaMA Access and Resources:** Obtaining access to LLaMA and having the computational resources to run it are major challenges. Consider starting with a smaller, more accessible LLM first.
*   **LLaMA Optimization:** LLaMA is a large model and can be slow to run. Optimizing inference for speed and efficiency will be crucial.
*   **FastAPI Learning Curve:** Learning FastAPI and building a well-structured API takes time.
*   **Asynchronous Programming:** Understanding asynchronous programming in Python is essential for FastAPI.
*   **Overall Complexity:** This is a very complex project. Break it down into smaller, manageable tasks and focus on one component at a time.

This is the definitive, comprehensive guide to building your AI-Enhanced Smart Scheduling Assistant with FastAPI and LLaMA.
