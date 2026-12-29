# AI Career Backend

A Node.js API that helps students find a career direction. A student answers questions in three steps, and the API uses OpenAI to write a personal result for each step.

## Features

- Three-step questionnaire, with an AI result for each step
- Sign up, login, Google login and password reset by email
- JWT authentication on private routes
- Progress status for each student

## Tech stack

Node.js, Express, MongoDB, Mongoose, OpenAI API, Google OAuth, Nodemailer, ImageKit, JWT

## Run it

Create a `.env` file with your own values for `PORT`, `HOST`, `NODE_ENV`, `MONGO_URL`, `JWT_SECRET`, `JWT_EXPIRE`, `COOKIE_EXPIRE`, `EXPRESS_SESSION_SECRET`, `OPENAI_API_KEY`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `EMAIL_USER`, `EMAIL_PASS`, `IMAGEKIT_PUBLIC_KEY`, `IMAGEKIT_PRIVATE_KEY` and `IMAGEKIT_ENDPOINT`, then:

```bash
npm install
node src/app.js
```
