# Basic Chatbot

A simple chatbot application with a Python backend and a Streamlit frontend.

## Features
- Python backend for handling chat logic
- Streamlit frontend for user interaction
- Easy to set up and run locally

## Requirements
- Python 3.8+
- pip (Python package manager)

## Setup

1. **Clone the repository**
   ```sh
   git clone <repo-url>
   cd "Basic Chatbot"
   ```

2. **Create and activate a virtual environment**
   ```sh
   python -m venv venv
   # On Windows:
   venv\Scripts\activate
   # On macOS/Linux:
   source venv/bin/activate
   ```

3. **Install dependencies**
   ```sh
   pip install -r requirements.txt
   ```

## Running the Application

1. **Start the backend (if required):**
   ```sh
   python langgraph_backend.py
   ```

2. **Start the frontend:**
   ```sh
   streamlit run langgraph_frontend.py
   ```

3. **Open your browser** and go to the URL provided by Streamlit (usually http://localhost:8501).

## Project Structure
```
Basic Chatbot/
├── langgraph_backend.py      # Backend logic
├── langgraph_frontend.py    # Streamlit frontend
├── requirements.txt         # Python dependencies
├── .gitignore
└── venv/                    # Virtual environment (not tracked by git)
```

## License
This project is licensed under the MIT License.
