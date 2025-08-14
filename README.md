# TalentScout AI Interviewer Chatbot

## Project Overview

This project features an intelligent Hiring Assistant chatbot named "Nova," built using Python and the Gradio framework. The chatbot is designed to streamline the initial screening of job candidates for a fictional recruitment agency, TalentScout. It efficiently gathers essential candidate information and then proceeds to ask in-depth technical questions tailored to the candidate's declared tech stack. The core of its intelligence is powered by the Cohere Command Large Language Model, enabling a coherent and context-aware conversational experience. This project demonstrates practical application of LLMs, robust conversation management, and adherence to data handling best practices.

## Key Features

*   **Conversational Information Gathering:** Collects candidate name, email, phone, experience, desired position, location, and primary tech stack.
*   **Dynamic Technical Question Generation:** Leverages the Cohere Command model to generate 5-7 high-quality, in-depth technical interview questions based on the candidate's specific tech stack. Questions are designed to assess problem-solving, algorithms, data structures, system design, and practical application.
*   **Robust Input Validation:** Ensures collected information meets basic formatting and length requirements (e.g., valid email, numeric experience).
*   **Flexible Interview Flow:** Allows candidates to indicate when they don't understand a question or to skip a question, preventing premature session termination.
*   **Simulated Data Storage:** Candidate data and technical responses are saved to local JSON files, simulating backend data storage for review.
*   **Modern UI:** A clean and responsive user interface built with Gradio's theming and custom CSS.

## Installation Instructions

To set up and run this application locally, follow these steps:

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/your-username/HiringAssistantChatbot.git # Replace with your actual repo URL
    cd HiringAssistantChatbot
    ```

2.  **Ensure Python is installed:**
    This project requires Python 3.8 or higher. You can download it from [python.org](https://www.python.org/downloads/).

3.  **Create and activate a Virtual Environment (Recommended):**
    ```bash
    python -m venv venv
    # On Windows:
    .\venv\Scripts\activate
    # On macOS/Linux:
    source venv/bin/activate
    ```

4.  **Install dependencies:**
    This project requires `gradio`, `google-generativeai`, and `cohere`. With your virtual environment activated, run:
    ```bash
    pip install -r requirements.txt
    ```

5.  **Obtain a Cohere API Key:**
    You will need an API key from Cohere. Sign up and generate one at [Cohere Dashboard](https://dashboard.cohere.com/api-keys).

6.  **Configure API Key:**
    Open `app.py` and replace `"7fVleXnOmqzXuvoKoM4jH6dMCm5Wh8RbC5Y2dA51"` (or whatever placeholder is there) with your actual Cohere API key around line 10:
    ```python
    API_KEY = "YOUR_COHERE_API_KEY" # Replace with your actual Cohere API Key
    co = cohere.Client(API_KEY)
    ```

7.  **Add Avatar Image Files (Optional but Recommended for UI):**
    For the chatbot and user avatars to display correctly, place two small image files (e.g., `.png` or `.jpg`) directly into the `HiringAssistantChatbot` project root directory:
    *   `user_avatar.png` (for the user's avatar)
    *   `bot_avatar.png` (for the bot's avatar)
    If these files are not present, Gradio will show missing image icons.

## Usage Guide

To run the chatbot, ensure your terminal is in the `HiringAssistantChatbot` directory and your virtual environment is activated (if you created one). Then, execute the following command:

```bash
python app.py
```

This will launch the Gradio application in your web browser, typically at `http://localhost:7861`. Follow the prompts to interact with the chatbot.

**During the technical interview phase:**
*   You can type your answers directly.
*   If you don't understand a question, you can type phrases like "I don't understand" or "can you explain" to ask for clarification, and the chatbot will re-present the question with guidance.
*   To skip a question, type "skip question".

The chatbot will transition to a "done" state once all technical questions are completed or skipped.

## Technical Details

*   **Programming Language:** Python
*   **Frontend Framework:** Gradio (for creating the interactive web UI)
*   **Large Language Model (LLM):** Cohere Command (`command` model) via the `cohere` Python library.
*   **Conversation Management:** The `chat_flow` function manages the conversational state (`state` dictionary) and dynamically updates chat history. This ensures context is maintained across user interactions.
*   **Data Storage:** Candidate information and their technical responses are securely saved as individual JSON files within a `simulated_data/` directory. This simulates a local data persistence layer.
*   **Styling:** Utilizes Gradio's built-in themes (`gr.themes.Soft`) combined with extensive custom CSS (`modern_css`) for a modern and visually appealing user experience.
*   **Question Extraction:** The `extract_questions` function employs regular expressions to robustly parse and extract individual questions from the LLM's raw text output, handling various formatting possibilities.

## Prompt Design

Prompts sent to the Cohere Command LLM are meticulously crafted to ensure the chatbot's effectiveness:

*   **Information Gathering Prompts:** These are straightforward and integrated directly into the `candidate_steps` list, guiding the initial interaction to collect candidate details efficiently.
*   **Technical Question Generation Prompt:** The `generate_comprehensive_tech_questions` function uses a detailed prompt that explicitly instructs the LLM to:
    *   Act as a "senior technical interviewer."
    *   Generate 5-7 "high-quality, in-depth technical interview questions."
    *   Focus on assessing "Problem-solving skills, Deep knowledge of algorithms and data structures, Practical system design principles, and Hands-on application."
    *   Strictly output *only* the numbered list of questions, avoiding any introductory or concluding remarks. This strict formatting greatly aids the `extract_questions` function.

## Data Handling & Privacy

*   **Simulated Data:** For demonstration purposes, candidate information and technical responses are stored as anonymized JSON files in the `simulated_data` directory. In a production environment, this data would be sent to a secure, compliant database.
*   **Data Privacy (GDPR Compliance Consideration):** While this is a simulated environment, the design considers data privacy principles.
    *   **Minimization:** Only necessary candidate information is collected.
    *   **Storage:** Data is stored locally as JSON files. In a real system, this would involve encrypted storage and access controls.
    *   **Consent:** (Conceptual) In a live application, explicit candidate consent for data collection and processing would be a mandatory part of the initial interaction.
    *   **Right to Erasure/Access:** A production system would include mechanisms for candidates to request their data or its deletion. This current simulated setup provides the raw data for such processes.

## Challenges & Solutions

Throughout the development, several challenges were encountered and addressed:

*   **Challenge 1: `ModuleNotFoundError` for Gradio/Cohere.**
    *   **Solution:** Ensured `requirements.txt` was accurate and explicitly instructed users to run `pip install -r requirements.txt` within their activated virtual environment. Verified installation paths.
*   **Challenge 2: Chatbot not asking "technical" questions / LLM output quality.**
    *   **Solution:** Iteratively refined the prompt for `generate_comprehensive_tech_questions` to be highly specific. This involved explicitly detailing the type of technical skills to assess (problem-solving, algorithms, system design) and demanding a strict output format (numbered list only, no extraneous text).
*   **Challenge 3: `IndexError: list index out of range` when generating/displaying questions.**
    *   **Solution:** Implemented robust checks within the `chat_flow` function to verify that the `tech_questions` list is not empty and that the `current_q` index is valid before attempting to access elements. A graceful fallback message was added if no technical questions could be generated.
*   **Challenge 4: Gradio server port already in use (`OSError`).**
    *   **Solution:** Modified `app.py` to attempt launching the Gradio application on an alternative port (`7861`) if the default (`7860`) is already in use.
*   **Challenge 5: Invisible typed text in the chat input box.**
    *   **Solution:** Added a specific CSS rule (`color: #333 !important;`) to the `input[type="text"], textarea` styles within `modern_css` to ensure typed text has sufficient contrast against the input field background.
*   **Challenge 6: Chatbot/User avatar icons not displaying.**
    *   **Solution:** Switched from Unicode emoji avatars to local image file paths (`user_avatar.png`, `bot_avatar.png`) in the `gr.Chatbot` configuration, as local images are more consistently rendered across environments. Manual instruction to place these files in the root directory was added.
*   **Challenge 7: Chatbot ending session abruptly on "I don't understand" or similar non-answer inputs.**
    *   **Solution:** Enhanced the `chat_flow` logic in the "tech" mode to detect non-answer phrases (e.g., "i don't understand") and provide helpful guidance while re-presenting the current question, instead of prematurely ending the interview. Added a "skip question" command for explicit skipping.

---
