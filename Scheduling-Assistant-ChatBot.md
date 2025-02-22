**Important Pre-Requisites (Before Day 1)**

*   **Basic Python Knowledge:**  You *need* basic Python. Work through a beginner tutorial *now* (Codecademy, freeCodeCamp, Google's Python Class).  Understand variables, data types, loops, functions, and basic file handling. Aim for at least 8-10 hours of introductory Python before starting this project.

*   **Basic Command Line/Terminal Skills:** Learn how to navigate your file system using the command line.

*   **Code Editor:** Install a good code editor (VS Code, Sublime Text, Atom). VS Code is highly recommended.

*   **Google Account:** You'll need a Google account to access the Google Calendar API.

*   **Access to a LLaMA Model:** The process of gaining access to and using LLaMA model weights can be complex. It is important to adhere to the licensing and access requirements of the LLaMA model. For this MVP, it is best to begin with a *smaller, open-source* LLM like TinyLlama or smaller versions of Llama 2 that you can run locally.

*   **Git and GitHub Account:** Essential for version control. Learn the basics of Git (commit, push, pull) and create a GitHub account.

**System Instructions & Output Requirements:**

*   **System Instructions:**  The chatbot MUST:
    *   Accurately extract event details (title, date, time, duration, attendees, location) from user prompts in natural language.
    *   Validate the extracted data (e.g., check for valid date formats, reasonable time ranges).
    *   Confirm the event with the user before adding it to the calendar.
    *   Handle rescheduling requests intelligently (suggest alternative times if the original is unavailable).
    *   Provide helpful error messages if it can't understand the user's request or encounters problems with the calendar.
    *   Update the Google Calendar in real-time.

*   **Output:**
    *   A functional chatbot (initially command-line based, later possibly a basic web interface).
    *   Correct event creation, updating, and deletion in the user's Google Calendar.
    *   Clear user prompts and confirmations.
    *   Error handling and informative messages.
    *   Well-structured, commented code.

**1. Vision & Core Offering:**

*   **Vision:**  A smart scheduling assistant that simplifies event management by understanding natural language and seamlessly integrating with Google Calendar.
*   **Core Offering (MVP):**  The ability to create new events in Google Calendar via natural language input, with basic confirmation and error handling.  Rescheduling will be a Phase 2 feature.

**2. Key Features (MVP)**

*   **Natural Language Event Creation:**  User types in an event description ("Schedule a meeting with John on Friday at 2 PM for one hour").
*   **Event Detail Extraction:**  LLM extracts the event title, date, time, duration, attendees (initially just you), and location.
*   **Google Calendar Integration:**  Adds the event to the user's Google Calendar.
*   **Confirmation:**  The chatbot confirms the event details with the user before adding it.
*   **Error Handling:** Handles invalid date formats, missing information, and calendar API errors gracefully.

**3. Technical Setup:**

*   **Programming Language:** Python (essential).
*   **LLM Library:** `transformers` (Hugging Face). This library will help you load and use the LLaMA model
*   **Google Calendar API:**  `google-api-python-client`, `google-auth-httplib2`, `google-auth-oauthlib` (for interacting with Google Calendar).
*   **Virtual Environment:** `venv` (to isolate your project dependencies).
*   **Environment Variables:** `python-dotenv` (to store API keys and credentials securely).
*   **Framework:**  None initially. Start with a simple Python script. Later, consider Flask or FastAPI for a web interface.

**4. Development Phases (16 Days)**

**Phase 1: Project Setup & Google Calendar API (Days 1-3)**

*   **Day 1:**
    *   Create a new project directory.
    *   Set up a virtual environment: `python3 -m venv venv`  (or `python -m venv venv` on older systems).  Activate it: `source venv/bin/activate` (Linux/macOS) or `venv\Scripts\activate` (Windows).
    *   Install necessary packages: `pip install google-api-python-client google-auth-httplib2 google-auth-oauthlib python-dotenv transformers`
    *   Create a `.gitignore` file: Add `venv/`, `.env`, and any other files you don't want to commit to Git.
    *   Initialize a Git repository: `git init`
    *   Create a GitHub repository and link your local repository to it.
    *   **LEARN:** Google Calendar API basics.  Start with the official Google Calendar API Python Quickstart: [https://developers.google.com/calendar/api/quickstart/python](https://developers.google.com/calendar/api/quickstart/python)
    *   **GOAL:**  Successfully authenticate with the Google Calendar API and list your upcoming events.  Create a file called `google_calendar.py` and write the code there.
    *   **Commit your code to GitHub.**

*   **Day 2:**
    *   **CONTINUE** working through the Google Calendar API documentation.
    *   **LEARN:** How to create a new event using the API.  Focus on the `events().insert()` method.
    *   Modify your `google_calendar.py` file to include a function that creates a simple test event in your calendar (hardcoded values for now).
    *   **GOAL:**  Successfully create a test event in your Google Calendar programmatically.
    *   **Commit your code to GitHub.**

*   **Day 3:**
    *   **CLEANUP:**  Refactor your `google_calendar.py` code.  Separate the authentication logic from the event creation logic.  Make it more modular.
    *   **ERROR HANDLING:**  Add basic error handling to your Google Calendar API calls (try-except blocks).
    *   **ENVIRONMENT VARIABLES:**  Move your Google Calendar API credentials (client ID, client secret) to a `.env` file.  Use the `python-dotenv` library to load these credentials.  **DO NOT COMMIT YOUR `.env` FILE TO GITHUB!**
    *   **TESTING:**  Write simple tests to ensure your Google Calendar functions are working correctly.
    *   **GOAL:**  Have a well-structured, error-handling `google_calendar.py` file that can create events using credentials from a `.env` file.
    *   **Commit your code to GitHub.**

**Phase 2: LLM Integration and Event Extraction (Days 4-7)**

*   **Day 4:**
    *   **LLM Selection & Setup:**
        *   **Choose a smaller, open-source LLM.**  TinyLlama is a good starting point.  Look for models on Hugging Face: [https://huggingface.co/](https://huggingface.co/)  Focus on models with permissive licenses (e.g., Apache 2.0).
        *   **Install the `transformers` library:** You should have already done this on Day 1.
        *   **Download the model:**  Use the `transformers` library to download your chosen LLM model.  See the Hugging Face documentation for instructions.  Example (replace with the actual model name):
            ```python
            from transformers import AutoTokenizer, AutoModelForCausalLM

            tokenizer = AutoTokenizer.from_pretrained("TinyLlama/TinyLlama-1.1B-Chat-v1.0")
            model = AutoModelForCausalLM.from_pretrained("TinyLlama/TinyLlama-1.1B-Chat-v1.0")
            ```
        *   **GOAL:**  Download a small LLM and load it using the `transformers` library.  Make sure you understand how to load the tokenizer and the model.

*   **Day 5:**
    *   **Basic LLM Interaction:**
        *   Write a simple Python script to interact with the LLM.  Give it a basic prompt and see what it outputs.
        *   Experiment with different prompting strategies.
        *   **LEARN:** The basics of prompt engineering.
        *   **GOAL:**  Be able to send prompts to the LLM and receive responses.  Understand how to control the LLM's output using different prompts.

*   **Day 6:**
    *   **Event Extraction Prompt Design:**
        *   This is *crucial*. Design a prompt that instructs the LLM to extract event details from natural language.  Be very specific in your instructions.  For example:

            ```python
            prompt = """
            You are a scheduling assistant. Your task is to extract event details from user input.
            You MUST return the details in the following JSON format:
            {
                "title": "Event Title",
                "date": "YYYY-MM-DD",
                "time": "HH:MM",
                "duration": "Duration in hours (e.g., 1 for one hour, 0.5 for 30 minutes)",
                "attendees": ["List of attendees"],
                "location": "Event location"
            }

            User Input: Schedule a meeting with John on Friday at 2 PM for one hour at the coffee shop.

            JSON Output:
            """
            ```

            You'll need to complete the JSON output example to show the LLM the desired format.
        *   **TEST:**  Test your prompt with different user inputs.  See how well the LLM extracts the information.
        *   **ITERATE:**  Refine your prompt based on the results.  This is an iterative process.
        *   **GOAL:**  Create a prompt that reliably extracts event details in the desired JSON format.

*   **Day 7:**
    *   **JSON Parsing:**
        *   Modify your script to parse the JSON output from the LLM.  Use the `json` library in Python.
        *   **ERROR HANDLING:**  Add error handling to deal with cases where the LLM doesn't return valid JSON.
        *   **DATA VALIDATION:**  Validate the extracted data.  Check for valid date formats, reasonable time ranges, etc.
        *   **GOAL:**  Successfully extract event details from the LLM's JSON output and validate the data.

**Phase 3: Connecting the Pieces (Days 8-12)**

*   **Day 8:**
    *   **Integrate LLM with Google Calendar:**
        *   Connect your LLM-based event extraction code with your Google Calendar API code.
        *   Take the extracted event details and use them to create an event in Google Calendar.
        *   **GOAL:**  Successfully create a Google Calendar event from a user's natural language input using the LLM.

*   **Day 9:**
    *   **User Confirmation:**
        *   Before creating the event, confirm the details with the user.  For example:
            ```
            Chatbot: "Okay, I'm scheduling a meeting with John on Friday, 2024-01-26 at 2:00 PM for one hour at the coffee shop. Is that correct? (yes/no)"
            ```
        *   If the user says "no," allow them to correct the details.
        *   **GOAL:**  Implement a user confirmation step before creating the event.

*   **Day 10:**
    *   **Error Handling and Reporting:**
        *   Implement robust error handling throughout your code.  Handle cases where the LLM fails to extract information, the Google Calendar API returns an error, or the user provides invalid input.
        *   Provide informative error messages to the user.
        *   **GOAL:**  Provide a smooth user experience even when errors occur.

*   **Day 11:**
    *   **Refactoring and Code Quality:**
        *   Refactor your code to make it more readable, maintainable, and testable.
        *   Write comments to explain your code.
        *   **GOAL:**  Improve the overall quality of your codebase.

*   **Day 12:**
    *   **Testing and Bug Fixing:**
        *   Thoroughly test your chatbot with different user inputs and scenarios.
        *   Fix any bugs that you find.
        *   **GOAL:**  Ensure that your chatbot is working reliably and accurately.

**Phase 4:  Basic UI and Polish (Days 13-16)**

*   **Day 13:**
    *   **Basic Command-Line Interface:**
        *   Instead of running individual scripts, create a simple command-line interface (CLI) for your chatbot.
        *   Use a library like `argparse` to handle command-line arguments.
        *   **GOAL:**  Make it easier to interact with your chatbot.

*   **Day 14:**
    *   **User Experience Improvements:**
        *   Improve the user experience by adding features like:
            *   Clearer prompts and instructions.
            *   More informative error messages.
            *   The ability to cancel an event creation.
        *   **GOAL:**  Make your chatbot more user-friendly.

*   **Day 15:**
    *    **Optional:** Basic Web Interface (if time permits)
         *   Use Flask or FastAPI to create a very simple web interface for your chatbot. This is *optional* and only if you feel comfortable with basic web development.  Focus on functionality, not aesthetics.
         *   **GOAL:** A working web interface (even if very basic).

*   **Day 16:**
    *   **Final Testing and Documentation:**
        *   Perform final testing to ensure that everything is working correctly.
        *   Write clear and concise documentation for your chatbot.
        *   **Commit your code to GitHub.**
        *   **Celebrate!**  You've built an MVP.

**5. Business & Monetization Strategy (Future - Not for MVP)**

*   **Freemium Model:** Offer a free version with limited features (e.g., limited number of events per month) and a paid version with unlimited features.
*   **Subscription Model:** Charge a monthly or annual subscription fee for access to the chatbot.
*   **Integration with Other Services:** Integrate with other productivity tools and offer a bundled subscription.
*   **API Access:** Provide API access to developers who want to integrate the chatbot into their own applications.

**6. Future-Proofing & Adaptability:**

*   **Modular Design:** Design your code in a modular way so that it can be easily extended and adapted in the future.
*   **API Abstraction:** Abstract away the details of the Google Calendar API so that you can easily switch to a different calendar provider in the future.
*   **LLM Flexibility:** Design your code to be flexible enough to work with different LLMs.

**7. Timeline & Effort:**

*   **Total Time:** 16 working days.
*   **Daily Effort:**  Expect to dedicate at least 6-8 hours per day to this project, especially in the early stages. This assumes *significant* upfront effort in learning Python.

**Key Considerations & Challenges:**

*   **LLM Performance:** Smaller LLMs may not be as accurate or reliable as larger models. You'll need to experiment with different prompts and fine-tune your approach.
*   **API Rate Limits:** Be aware of the Google Calendar API rate limits. You may need to implement error handling and retry logic to deal with rate limiting.
*   **Security:**  Protect user data and API credentials.  Use environment variables and follow security best practices.
*   **Complexity:** This is a complex project, especially for beginners. Don't get discouraged if you encounter problems. Break down the problem into smaller, more manageable tasks.

**Important Notes:**

*   **Learn by Doing:**  Don't just copy and paste code.  Type it out yourself, understand what it does, and experiment with it.
*   **Ask for Help:**  If you get stuck, don't be afraid to ask for help.  There are many online resources available, such as Stack Overflow and Reddit.
*   **Iterate and Refine:**  Don't try to build the perfect solution right away.  Start with a simple solution and then iterate and refine it over time.
*   **Version Control:**  Use Git and GitHub to track your changes and collaborate with others.

This is a detailed roadmap to get you started. Remember, the most important thing is to start learning and experimenting. Good luck!
