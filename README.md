# QuizForge AI

## Overview

QuizForge AI is an AI-powered quiz generation platform that creates interactive educational assessments using Google's Gemini AI. The application follows a decoupled architecture with a Node.js/Express backend and a lightweight HTML/CSS/JavaScript frontend.

The platform allows users to generate quizzes on various topics, attempt assessments, track performance, and analyze results through an integrated analytics dashboard.

---

## Features

### AI-Powered Quiz Generation

* Generates quizzes dynamically using Google Gemini AI.
* Supports multiple topics and difficulty levels.
* Provides explanations for correct answers.

### In-Memory Database Fallback

* Automatically switches to an in-memory database when MongoDB is unavailable.
* Ensures uninterrupted application functionality.
* Simplifies local development and testing.

### Authentication & Security

* User registration and login system.
* OTP-based email verification.
* Custom SVG CAPTCHA implementation to prevent automated bot attacks.

### Anti-Cheat Monitoring

* Tracks window focus changes and tab switching events.
* Records potential cheating violations during assessments.
* Stores analytics for review.

### Analytics Dashboard

* Displays quiz scores and accuracy.
* Tracks completion time.
* Shows anti-cheat violation reports.
* Provides performance insights.

### Gemini Model Fallback

* Attempts quiz generation using:

  1. gemini-2.5-flash
  2. gemini-2.0-flash
  3. gemini-1.5-flash
* Improves reliability during API rate limits or model failures.

### Structured JSON Validation

* Enforces a predefined JSON schema.
* Guarantees consistent quiz format.
* Prevents parsing and rendering issues.

---

## Tech Stack

### Frontend

* HTML5
* CSS3
* JavaScript

### Backend

* Node.js
* Express.js

### Database

* MongoDB
* In-Memory Database Fallback

### AI Integration

* Google Gemini API
* Official Google GenAI SDK

---

## System Architecture

Frontend (HTML/CSS/JS)
↓
REST API
↓
Node.js + Express Backend
↓
Gemini AI + MongoDB

---

## Project Structure

```text
quizforge-ai/
│
├── backend/
│   ├── controllers/
│   ├── routes/
│   ├── middleware/
│   ├── services/
│   ├── models/
│   ├── utils/
│   ├── app.js
│   └── server.js
│
├── frontend/
│   ├── index.html
│   ├── login.html
│   ├── dashboard.html
│   ├── css/
│   ├── js/
│   └── assets/
│
└── README.md
```

---

## Installation

### Backend Setup

```bash
cd quizforge-ai/backend
npm install
npm run dev
```

### Frontend Setup

```bash
cd quizforge-ai/frontend
npx serve
```

Open the generated URL in your browser.

---

## Key Technical Highlights

### Resilient Database Design

Implemented automatic fallback from MongoDB to an in-memory storage mechanism using JavaScript Maps and Arrays, ensuring application availability even when the database is offline.

### AI Integration

Integrated Google Gemini through the official SDK with model fallback logic and structured JSON output validation.

### Security

Implemented custom SVG CAPTCHA generation and OTP-based user verification without relying on third-party CAPTCHA providers.

### Assessment Integrity

Developed anti-cheat monitoring by tracking browser focus events and recording suspicious behavior during examinations.

##
