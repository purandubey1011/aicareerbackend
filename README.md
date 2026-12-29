# AI Career Backend

A Node.js API that helps students find a career direction. A student answers questions in three steps, and the API uses OpenAI to write a personal result for each step.

## Features

- Three-step questionnaire, with an AI result for each step
- Sign up, login, Google login and password reset by email
- JWT authentication on private routes
- Progress status for each student

## How it works

```mermaid
flowchart LR
  A[Student signs in] --> B[Answers the form for this step]
  B --> C[(MongoDB)]
  B --> D[OpenAI writes a result]
  D --> E[Next step opens]
  E --> B
```

## Main routes

| Route | What it does |
|---|---|
| `/api/v1/user` | Sign up, sign in, Google login, password reset, progress |
| `/api/v1/form` | Saves the answers for steps 1, 2 and 3 |
| `/api/v1/ai` | Writes the AI result for each step, plus a deeper report |

## Tech stack

Node.js, Express, MongoDB, Mongoose, OpenAI API, Google OAuth, Nodemailer, ImageKit, JWT

## Run it

Copy `.env.example` to `.env` and add your own values, then:

```bash
npm install
node src/app.js
```
