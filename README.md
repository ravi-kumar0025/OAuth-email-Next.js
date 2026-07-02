# Next.js Authentication System

A modern authentication application built with Next.js, Better Auth, and MongoDB Atlas. This project demonstrates secure user authentication using email/password credentials and Google OAuth, along with session management and protected routes.

## Features

* User Registration
* User Login
* Google OAuth Authentication
* Secure Session Management
* Protected Routes
* MongoDB Atlas Integration
* Responsive User Interface
* Next.js App Router
* Reusable UI Components with shadcn/ui

## Tech Stack

### Framework & Frontend

* Next.js
* React
* Tailwind CSS
* shadcn/ui

### Authentication

* Better Auth
* Google OAuth

### Database

* MongoDB Atlas
* MongoDB Driver

## Project Structure

```bash
app/
├── api/
│   └── auth/
├── login/
├── register/
├── welcome/
└── layout.js

components/
├── login-form.jsx
├── register-form.jsx
└── ui/

lib/
├── auth.js
└── utils.js

db/
└── mongodb.js
```

## Getting Started

### Clone the Repository

```bash
git clone <repository-url>
cd <project-name>
```

### Install Dependencies

```bash
npm install
```

### Environment Variables

Create a `.env.local` file in the root directory and add the following variables:

```env
MONGODB_URI=your_mongodb_atlas_connection_string

BETTER_AUTH_SECRET=your_secret_key
BETTER_AUTH_URL=http://localhost:3000

GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret
```

### Run the Development Server

```bash
npm run dev
```

Open:

```text
http://localhost:3000
```

## Authentication Flow

1. Users can register with an email and password.
2. User information is stored securely in MongoDB Atlas.
3. Better Auth handles authentication and session creation.
4. Users can also sign in using Google OAuth.
5. Authenticated users are redirected to protected pages.
6. Unauthenticated users are restricted from accessing protected routes.

## MongoDB Atlas Setup

1. Create a MongoDB Atlas cluster.
2. Create a database user.
3. Configure Network Access.
4. Copy the connection string.
5. Add it to the `MONGODB_URI` environment variable.

## Google OAuth Setup

1. Open Google Cloud Console.
2. Create a new project.
3. Configure the OAuth Consent Screen.
4. Create OAuth Credentials.
5. Add the following Authorized Redirect URI:

```text
http://localhost:3000/api/auth/callback/google
```

6. Copy the Client ID and Client Secret into `.env.local`.

## Available Scripts

### Start Development Server

```bash
npm run dev
```

### Create Production Build

```bash
npm run build
```

### Start Production Server

```bash
npm run start
```

### Run Linter

```bash
npm run lint
```

## Learning Outcomes

This project helped in understanding:

* Authentication and Authorization
* Better Auth Integration
* Session Management
* OAuth Authentication
* MongoDB Atlas Integration
* Next.js App Router
* API Route Handlers
* Modern React Development
* Component-Based Architecture

## Future Improvements

* Email Verification
* Password Reset Functionality
* User Profile Management
* Role-Based Access Control (RBAC)
* Multi-Factor Authentication
* Dashboard Integration
* Dark Mode Support

## Author

Ravi Kumar

Built with Next.js, Better Auth, MongoDB Atlas, and Tailwind CSS.
