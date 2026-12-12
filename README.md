# Nodify

<div align="center">
  <img src="logo.png" alt="Nodify" width="120">
  <p><strong>Visual AI-powered workflow automation.</strong></p>
</div>

Nodify is a visual workflow platform for building, running, and debugging automations. It combines a React Flow canvas, Firebase-backed data and authentication, custom nodes, and AI-powered workflows in a Next.js application.

[![TypeScript](https://img.shields.io/badge/TypeScript-5-blue.svg)](https://www.typescriptlang.org/)
[![Next.js](https://img.shields.io/badge/Next.js-15-black.svg)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-blue.svg)](https://reactjs.org/)
[![Firebase](https://img.shields.io/badge/Firebase-orange.svg)](https://firebase.google.com/)

## Features

- Drag-and-drop workflow editor with triggers, actions, logic, loops, and HTTP nodes
- AI Agent, text generation, memory, and custom AI tool nodes powered by Firebase Genkit
- Custom node builder with configurable properties, ports, appearance, and execution code
- Firebase Authentication, user-scoped Firestore data, credential storage, and security rules
- Custom tables, data transformation, execution history, and node-level debugging
- Webhook, scheduled, and manual workflow execution
- Community, settings, billing, and administration interfaces

## Technology

- Next.js 15 App Router and React 19
- TypeScript
- React Flow
- Tailwind CSS and shadcn/ui
- Firebase Authentication, Firestore, Storage, and Admin SDK
- Firebase Genkit and Google Gemini
- SQLite for local application data

## Getting Started

### Prerequisites

- Node.js 18 or later
- npm
- A Firebase project
- A Google Gemini API key for AI features

### Local Development

```bash
git clone https://github.com/Clvtch720/nodify-ai-workflow.git
cd nodify-ai-workflow
npm ci
cp .env.example .env.local
```

Fill in the required Firebase and Gemini values in `.env.local`, then start the application:

```bash
npm run dev
```

Open `http://localhost:9003`.

The `.env.example` file documents the available configuration, including optional email, payment, analytics, and monitoring services.

### Firebase Setup

Enable Authentication and Firestore in your Firebase project, deploy the included rules, and configure Firebase Storage if file storage is needed:

```bash
firebase deploy --only firestore:rules,storage
```

For Firebase Admin operations, set `FIREBASE_SERVICE_ACCOUNT_BASE64` to a base64-encoded service account JSON file. See `DEPLOYMENT.md` for the full setup process.

## Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the development server on port 9003 |
| `npm run build` | Create a production build |
| `npm start` | Run the production server |
| `npm run lint` | Run ESLint |
| `npm run typecheck` | Check TypeScript types |
| `npm run genkit:dev` | Start the Genkit development server |
| `npm run genkit:watch` | Start Genkit in watch mode |

## Docker

Copy the environment template and start the application:

```bash
cp .env.example .env.local
docker compose up -d --build
```

Open `http://localhost:9003`. Docker deployment details and operations are documented in `DOCKER.md`.

## Project Structure

```text
src/
  app/          Next.js routes and API endpoints
  ai/           Genkit configuration and AI flows
  components/   Application and workflow components
  firebase/     Firebase configuration and services
  hooks/        React hooks
  lib/          Shared utilities
  nodes/        Workflow node definitions
  schemas/      Data validation schemas
scripts/        Database and maintenance utilities
docs/           Additional project documentation
public/         Static assets
```

## Documentation

- `DEPLOYMENT.md` - Firebase and production deployment setup
- `DOCKER.md` - Docker and Docker Compose deployment
- `QUICK_START_NGROK.md` - Local webhook testing with ngrok
- `.env.example` - Environment variable reference
- `SECURITY.md` - Security policy

## Contributing

1. Fork the repository and create a feature branch.
2. Make focused changes and keep formatting consistent.
3. Run `npm run lint` and `npm run typecheck`.
4. Open a pull request with a clear description and testing notes.

Before submitting, update relevant documentation if setup, configuration, or behavior changes.

## License

This repository includes a commercial license in `LICENSE`. Review the terms before use or redistribution.
