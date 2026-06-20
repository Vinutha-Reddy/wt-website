# WT Website – Mood Similarity Survey Platform

## Overview

WT Website is a full-stack SvelteKit application that allows users to complete a daily wellbeing survey and discover how many other users share similar emotional, social, and productivity states.

The application combines a modern interactive frontend with lightweight server-side APIs and file-based persistence. Responses are stored in a JSON datastore and aggregated in real time to calculate similarity statistics and generate personalized insights.

---

# Features

## User Experience

* Interactive 10-question wellbeing survey
* Clean and responsive user interface
* Dark / Light theme support
* Smooth transitions and modern design
* Instant result generation after submission
* Personalized wellbeing insights
* Community comparison statistics

## Analytics & Matching

* Exact match detection across all survey dimensions
* Partial similarity detection
* Similarity percentage calculation
* Community response analysis
* Dynamic result messaging

## Backend Features

* REST-style API endpoints
* JSON-based persistence layer
* Automatic datastore initialization
* Request validation
* Summary aggregation engine

---

# Survey Dimensions

The application collects responses across the following wellbeing categories:

1. Mood
2. Energy
3. Stress
4. Productivity
5. Sleep
6. Social Interaction
7. Physical Health
8. Motivation
9. Focus
10. Overall Day Rating

Survey definitions are maintained in:

```text
src/lib/questionData.js
```

---

# Technology Stack

## Frontend

* Svelte 4
* SvelteKit 2
* Vite 5
* CSS

## Backend

* SvelteKit Server Endpoints
* Node.js Runtime

## Storage

* JSON File Storage

---

# Project Structure

```text
wt-website/
│
├── data/
│   └── data.json
│
├── src/
│   ├── app.css
│   │
│   ├── lib/
│   │   ├── questionData.js
│   │   └── server/
│   │       └── dataStore.js
│   │
│   └── routes/
│       ├── +layout.svelte
│       ├── +page.svelte
│       │
│       └── api/
│           ├── responses/
│           │   └── +server.js
│           │
│           └── summary/
│               └── +server.js
│
├── package.json
├── svelte.config.js
└── vite.config.js
```

---

# Architecture

## High-Level Architecture

![High-Level Architecture](docs/architecture/high-level-architecture.png)

The application follows a simple layered architecture where the Svelte frontend communicates with SvelteKit API routes. The API layer processes survey responses, interacts with the data store layer, and persists data in a JSON file.

---

# Application Flow

![Application Flow](docs/architecture/application-flow.png)

Users answer a 10-question wellbeing survey. Responses are submitted to the backend, stored in the datastore, analyzed against existing responses, and used to generate similarity statistics and personalized insights that are displayed on the results dashboard.

---

# API Documentation

## GET /api/responses

Returns all stored survey responses.

### Example Response

```json
[
  {
    "id": "123",
    "mood": "Happy"
  }
]
```

---

## POST /api/responses

Stores a new survey response.

### Required Fields

```text
mood
energy
stress
productivity
sleep
social
health
motivation
focus
overall
```

### Success Response

```json
{
  "success": true
}
```

---

## GET /api/summary

Calculates similarity metrics and community statistics.

### Returns

* Total responses
* Exact matches
* Similar matches
* Similarity percentage
* Aggregated response statistics
* Personalized insights

---

# Data Persistence

Survey responses are stored in:

```text
data/data.json
```

Example:

```json
{
  "responses": []
}
```

The datastore is automatically created if it does not exist.

---

# Core Components

## +page.svelte

Main application page responsible for:

* Rendering survey questions
* Managing user responses
* Theme switching
* API communication
* Result dashboard rendering
* Similarity visualization
* Insight generation

---

## questionData.js

Contains:

* Survey questions
* Question categories
* Icons
* Available answer options

---

## dataStore.js

Handles:

* Data file initialization
* Reading stored responses
* Writing responses to disk

---

## API Routes

### responses/+server.js

Responsible for:

* Fetching stored responses
* Input validation
* Response persistence

### summary/+server.js

Responsible for:

* Similarity calculations
* Match detection
* Statistics aggregation
* Personalized result generation

---

# Similarity Algorithm

## Exact Match

A response is considered an exact match when all survey dimensions match another stored response.

```text
10 / 10 categories match
```

---

## Similar Match

A response is considered similar when a significant number of categories match another stored response.

```text
7 or more categories match
```

---

## Similarity Percentage

The application calculates similarity using the proportion of matching responses against the total dataset.

---

# Running Locally

## Install Dependencies

```bash
npm install
```

## Start Development Server

```bash
npm run dev
```

Application will be available at:

```text
http://localhost:5173
```

---

## Create Production Build

```bash
npm run build
```

---

## Preview Production Build

```bash
npm run preview
```

---

# Screenshots

## Folder Structure

```text
docs/
├── architecture/
│   ├── high-level-architecture.png
│   └── application-flow.png
│
└── screenshots/
    ├── 01-survey-screen-light.png
    ├── 02-survey-screen-dark.png
    ├── 03-results-dashboard-light.png
    ├── 04-results-dashboard-dark.png
    ├── 05-results-summary-cards.png
    └── 06-personalized-insights.png
```

---

## Survey Screen (Light Mode)

![Survey Screen Light](docs/screenshots/01-survey-screen-light.png)

---

## Survey Screen (Dark Mode)

![Survey Screen Dark](docs/screenshots/02-survey-screen-dark.png)

---

## Results Dashboard (Light Mode)

![Results Dashboard Light](docs/screenshots/03-results-dashboard-light.png)

---

## Results Dashboard (Dark Mode)

![Results Dashboard Dark](docs/screenshots/04-results-dashboard-dark.png)

---

## Results Summary Cards

Displays:

* Exact Matches
* Similar Matches
* Total Responses

![Results Summary Cards](docs/screenshots/05-results-summary-cards.png)

---

## Personalized Insights

Displays the personalized message generated based on the user's survey responses and community similarity analysis.

![Personalized Insights](docs/screenshots/06-personalized-insights.png)

---

# Future Enhancements

* Database integration (PostgreSQL / MongoDB)
* User authentication
* Historical wellbeing tracking
* Advanced analytics dashboard
* Admin panel
* Export reports
* AI-powered recommendations
* User profiles
* Interactive data visualizations

---

# License

This project is intended for educational and demonstration purposes.
