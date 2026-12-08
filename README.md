# Smart Email Assistant

An AI-powered email reply generator that helps users create professional email responses based on the original email content and selected tone.

## Features

- Generate email replies using AI.
- Select different tones such as Professional, Friendly, Formal, Casual, and Polite.
- Simple and user-friendly React interface.
- Copy generated replies to the clipboard.
- Spring Boot REST API integration.

## Tech Stack

**Frontend**
- React.js
- Vite
- Material UI (MUI)
- Axios

**Backend**
- Java
- Spring Boot
- Spring WebClient
- REST API

**AI Integration**
- Google Gemini API

## Project Structure

```text
AutoEmailProject/
├── email-writer-sb/
│   ├── src/
│   ├── pom.xml
│   └── frontend/
│       ├── src/
│       ├── public/
│       ├── package.json
│       └── vite.config.js
```

## Setup Instructions

### 1. Clone the Repository

```bash
git clone https://github.com/dhananjaykadam827-cell/Email-Writer-using-SpringBoot-and-AI-.git
```

### 2. Backend Setup

- Open the backend project in IntelliJ IDEA.
- Configure your Gemini API credentials using environment variables:

```text
GEMINI_API_URL=https://generativelanguage.googleapis.com
GEMINI_API_KEY=your_api_key
```

- Run the Spring Boot application.

Backend runs on:

`http://localhost:8080`

### 3. Frontend Setup

Open the frontend folder:

```bash
cd frontend
npm install
npm run dev
```

Frontend runs on:

`http://localhost:5173`

## API Endpoint

**Generate Email Reply**

```http
POST /api/email/generate
```

Request body:

```json
{
  "emailContent": "Original email content",
  "tone": "professional"
}
```

## Future Improvements

- Gmail integration.
- Browser extension support.
- Email history management.
- Deployment to cloud platforms.

## Author

**Dhananjay Kadam**

B.Tech Computer Science and Engineering
