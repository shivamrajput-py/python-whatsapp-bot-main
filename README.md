# DTU EduBot

A Flask-based backend application acting as a WhatsApp chatbot (EduBot) designed specifically for students at DTU (Delhi Technological University).

## Features

Users can interact with the bot through WhatsApp to retrieve study materials. Available commands:
- `/pyq <SUBJECT_CODE>` - Get access to PYQ of that subject.
- `/available_pyq` - Get list of all available PYQ.
- `/notes <SUBJECT_CODE>` - Get access to all notes related to a subject.
- `/available_notes` - Get list of all available NOTES.
- `/assignments <SUBJECT_CODE>` - To access Assignments of that subject.
- `/available_assignment` - Get list of all available ASSIGNMENTS.
- `/books <SUBJECT_CODE>` - To access books of that subject.
- `/available_books` - Get list of all available BOOKS.
- `/playlists <SUBJECT_CODE>` - To access course playlists of that subject.
- `/available_playlist` - Get list of all available COURSE PLAYLISTS.
- `/dtu_events` - Latest info about Upcoming events in DTU.
- `/dtu_notices` - Latest Notices from DTU official website.
- `/help` - See all commands.

## Prerequisites

- Python 3.x
- WhatsApp Business Account / Meta Developer App
- Ngrok (or similar) to expose the local server to the internet for Webhooks.

## Setup Instructions

1. Clone the repository.
2. Create a virtual environment: `python -m venv venv` and activate it.
3. Install dependencies: `pip install -r requirements.txt`.
4. Configure your environment variables in `app/utils/data_files/env.py` (ensure you have this file with the required secrets).
   - `ACCESS_TOKEN`: Your Meta Graph API token.
   - `APP_SECRET`: Your Meta App Secret.
   - `VERIFY_TOKEN`: Your Webhook verify token.
   - `PHONE_NUMBER_ID`: Your sender phone number ID.
   - `VERSION`: Graph API version (e.g., `v18.0`).
5. Run the application: `python run.py`. It will start a Flask server on port `8000`.
6. Start Ngrok to expose the server: `ngrok http 8000`.
7. Configure the webhook URL in the Meta developer portal to point to `<your-ngrok-url>/webhook`.

## Project Structure
- `run.py`: The entry point for the Flask server.
- `app/`: Contains the core application logic.
  - `views.py`: Defines the webhook endpoints (`/webhook` GET and POST).
  - `decorators/`: Contains security decorators to verify incoming payload signatures.
  - `utils/whatsapp_utils.py`: Contains the logic for processing messages, routing commands, and sending messages to the WhatsApp API.
  - `utils/data_files/`: Contains the JSON database (`Data.json`) with the links, as well as greeting lists (`data.py`).
