# Patota Web

A web app for organizing sports groups, managing participants and planning events.

## Overview

Patota brings group information together in one place so organizers can spend less time searching through messages and spreadsheets. Users can sign in, create and edit groups, browse the group list and view details on desktop or mobile.

The [Patota API](https://github.com/andredalsochio/patota-api) handles the backend.

## Features

- Create and edit sports groups.
- Browse groups and view individual group details.
- Get visual feedback on actions and changes in application state.

## Tech stack

- React 19, TypeScript and Vite
- Material UI and Tailwind CSS
- React Router and date-fns

## Getting started

Install dependencies and start the development server.

```bash
npm install
npm run dev
```

Create a production build.

```bash
npm run build
```

## Project structure

```text
src/
├── components/   # Shared UI components
├── dto/          # Data transfer objects
├── helpers/      # Utility functions
├── pages/        # Screens and user flows
└── assets/       # Visual assets
```

## Design notes

Pages define each user flow. Shared React components keep the interface consistent across screens, while TypeScript data transfer objects describe the data exchanged with the API.
