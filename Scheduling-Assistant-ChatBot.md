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

## 5. Development Phases (23 Days - Adjusted): Detailed Implementation Days (with Method & Parameter Hints)

*   **Phase 1: Project Setup and Google Calendar API (Days 1-5)**

    *   **Day 1-2: Environment Setup and Authentication**
        *   *Tasks:* Project directory creation, Git initialization, virtual environment setup and activation, installation of required Python packages (`google-api-python-client`, `google-auth-httplib2`, `google-auth-oauthlib`, `python-dotenv`, `transformers`, `fastapi`, `uvicorn`, `pydantic`), `.gitignore` file configuration, GitHub repository linking, and Google Calendar API authentication configuration through the Google Cloud Console.
        *   *Deliverables:* A working virtual environment with all necessary packages installed, a `.gitignore` file configured, a successfully authenticated connection to the Google Calendar API, and a basic FastAPI application structure.

    *   **Day 3-4: Basic Calendar Operations (Read/Write) and FastAPI Integration**
        *   *Tasks:* Exploration of the Google Calendar API documentation, implementation of `list_events(calendar_id="primary")` for listing upcoming events, implementation of `create_event(calendar_id="primary", event_data: dict)` for creating a basic test event, and creation of FastAPI endpoints using `app.get("/events")` and `app.post("/events")` to expose the `list_events` and `create_event` functionalities, respectively.
        *   *Deliverables:* Functionality to list upcoming events in the Google Calendar (accessible via a FastAPI endpoint) and functionality to create a test event programmatically (accessible via a FastAPI endpoint).

    *   **Day 5: Code Refactoring, Error Handling, and Pydantic Models**
        *   *Tasks:* Code refactoring for improved organization and readability, implementation of `try...except` blocks for error handling, secure storage of API credentials in a `.env` file, and definition of Pydantic models for request and response data (`EventCreateRequest`, `EventResponse`).
        *   *Deliverables:* Well-structured and modular code, robust error handling, secure credentials, and Pydantic models for data validation and API interactions.

*   **Phase 2: LLaMA Integration and Intent Recognition (Days 6-9)**

    *   **Day 6-7: LLaMA Setup and Basic Interaction**
        *   *Tasks:* Obtain access to the LLaMA model, load the LLaMA model and tokenizer, and implement the `generate_text(prompt: str)` function for interacting with LLaMA.
        *   *Deliverables:* Successfully loaded LLaMA model and tokenizer and a `generate_text` function for sending prompts and receiving responses from LLaMA.

    *   **Day 8: Intent Recognition - Prompt Engineering and Data Collection**
        *   *Tasks:* Design effective prompts for intent classification by clearly defining the user input and instructing LLaMA to categorize the intent into predefined categories. Create a dataset of sample user inputs with their corresponding intents for training and evaluation purposes.
        *   *Deliverables:* Effective intent recognition prompts and a comprehensive intent classification dataset.

    *   **Day 9: Advanced Prompt Engineering and FastAPI Integration**
        *   *Tasks:* Experiment with prompts tailored for fuzzy matching and handling incomplete information to enhance the LLM's ability to understand ambiguous or partial user inputs. Implement a FastAPI endpoint `app.post("/intent")` to receive user input and return the recognized intent using the `generate_text` function. Define Pydantic models for request and response data (`IntentRequest`, `IntentResponse`).
        *   *Deliverables:* Fuzzy matching and incomplete information prompts and a FastAPI endpoint for intent recognition.

*   **Phase 3: Event Extraction and Smart Suggestions (Days 10-14)**

    *   **Day 10-11: Event Extraction - JSON Format and Data Validation**
        *   *Tasks:* Design a structured prompt to extract event details in JSON format. Implement the `extract_event_details(text: str) -> dict` function to parse the JSON and return a dictionary containing the event's title, date, time, duration, attendees, and location. Use Pydantic models for data validation to ensure the integrity and correctness of extracted event details.
        *   *Deliverables:* A well-defined JSON extraction prompt, a functional `extract_event_details` function, and Pydantic models for robust data validation.

    *   **Day 12-13: Smart Suggestions (Part 1) - Availability Checking**
        *   *Tasks:* Implement the `get_availability(calendar_id: str, start_time: datetime, end_time: datetime) -> list` function to query the Google Calendar API for availability, and implement the `is_time_available(calendar_id: str, start_time: datetime, end_time: datetime) -> bool` function to determine whether a specific time slot is available.
        *   *Deliverables:* Fully functional `get_availability` and `is_time_available` functions for checking calendar availability.

    *   **Day 14: Smart Suggestions (Part 2) - LLaMA Integration and FastAPI**
        *   *Tasks:* Integrate the availability checking functionality with the LLaMA model to enable smart suggestions for alternative meeting times. Design prompts to guide LLaMA in generating natural language suggestions for meeting times. Create a FastAPI endpoint `app.post("/suggestions")` to expose the smart suggestion functionality.
        *   *Deliverables:* Seamless integration of LLaMA with availability checking, LLaMA-powered generation of smart suggestions, and a FastAPI endpoint for accessing the smart suggestion functionality.

*   **Phase 4: Connecting the Pieces (Days 15-18)**

    *   **Day 15-16: System Integration - LLaMA, Calendar, Intent Recognition, FastAPI**
        *   *Tasks:* Connect all components within the FastAPI application to create a unified system. Create a workflow that processes user input, identifies intent, extracts event details, checks availability, generates suggestions, and updates the calendar accordingly.
        *   *Deliverables:* A fully integrated system accessible through the FastAPI API.

    *   **Day 17: User Confirmation and Context Awareness**
        *   *Tasks:* Implement a user confirmation step within the FastAPI application to ensure that users review and approve event details before changes are made. Implement context awareness by storing conversation history and including it in prompts to LLaMA to enable more natural and coherent conversations.
        *   *Deliverables:* A functional user confirmation step and a context-aware chatbot.

    *   **Day 18: Refactoring and Code Quality**
        *   *Tasks:* Refactor the codebase to improve code quality, readability, and maintainability. Add comprehensive comments to explain the purpose and functionality of various code sections. Begin writing unit tests to ensure the reliability and correctness of the code.
        *   *Deliverables:* A maintainable codebase with high code quality, comprehensive comments, and a set of initial unit tests.

*   **Phase 5: Meeting Time Finder (Days 19-21)**

    *   **Day 19-20: Meeting Time Finder - Algorithm Design**
        *   *Tasks:* Design the `find_optimal_meeting_time(attendees: List[str], date_range: Tuple[datetime, datetime], duration: timedelta)` algorithm to identify the best meeting time considering factors such as attendee availability, meeting duration, and working hours.
        *   *Deliverables:* A well-defined and efficient Meeting Time Finder algorithm.

    *   **Day 21: Meeting Time Finder - LLaMA Integration and FastAPI Endpoint**
        *   *Tasks:* Integrate the Meeting Time Finder algorithm with the LLaMA model to provide a user-friendly interface for presenting meeting time options. Design prompts to guide LLaMA in presenting the top meeting time options to the user. Create a FastAPI endpoint `app.post("/find_meeting")` to expose the Meeting Time Finder functionality through the API.
        *   *Deliverables:* Seamless integration of LLaMA with the Meeting Time Finder algorithm, a user-friendly presentation of meeting time options, and a FastAPI endpoint for accessing the Meeting Time Finder functionality.

*   **Phase 6: Testing, Deployment, and Documentation (Days 22-23)**

    *   **Day 22: Testing and Optimization**
        *   *Tasks:* Conduct comprehensive testing of all FastAPI endpoints and core logic to identify and fix bugs or performance bottlenecks. Begin optimizing LLaMA inference for faster response times using techniques like caching or quantization.
        *   *Deliverables:* A fully tested and partially optimized chatbot API.

    *   **Day 23: Documentation and Deployment**
        *   *Tasks:* Write comprehensive documentation for the FastAPI API using tools like Swagger or ReDoc to provide clear instructions for API usage. Deploy the FastAPI application to a cloud platform such as Heroku, AWS, or Google Cloud.
        *   *Deliverables:* Comprehensive API documentation and a deployed and accessible chatbot API.


## 6. Business and Monetization Strategy 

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

*   Total Time: 23 working days (likely requires significant extension due to the complexity of LLaMA and FastAPI).
*   Daily Effort: Expect to dedicate at least 7 hours per day. This requires substantial expertise in Python, APIs, LLMs, and web development.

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
