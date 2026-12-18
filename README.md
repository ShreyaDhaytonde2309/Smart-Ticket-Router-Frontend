# Smart Ticket Router Frontend

![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=next.js&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)

Web interface for **Smart Ticket Router**, an AI triage assistant for e-commerce customer support. Type a customer message, and see how it is split into tickets, which team each one goes to, how urgent it is and how confident the AI is.

The API lives in [Smart-Ticket-Router-Backend](https://github.com/ShreyaDhaytonde2309/Smart-Ticket-Router-Backend).

## Contents

- [Overview](#overview)
- [Features](#features)
- [Reading a ticket](#reading-a-ticket)
- [Tech stack](#tech-stack)
- [Getting started](#getting-started)
- [Configuration](#configuration)
- [How it works](#how-it-works)
- [Project structure](#project-structure)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)

## Overview

The page has two columns. On the left is a form where you describe the customer's issue. On the right are the tickets the AI created from it, along with a panel that compares how long the AI took against an estimate for a person doing the same job.

## Features

- **Single page, no sign-in**: paste a message, press **Submit ticket** and read the result
- **Multi-issue messages** are shown as separate numbered cards, such as "Issue 1 of 3"
- **Colour-coded badges** for priority and confidence
- **Human review flag** on every ticket, set when confidence is low or the message is not a support issue
- **Routing time statistics** in a collapsible panel: AI time, estimated manual time and the percentage difference
- **Clear states**: a loading label while the message is classified, an error message if the request fails and a friendly empty state
- **Input limit** of 2000 characters, matching the API

## Reading a ticket

Each ticket card shows:

| Part | Meaning |
|---|---|
| Original Issue | The customer's message the ticket came from |
| Reasoning | One sentence explaining the decision |
| Category | What kind of issue it is, such as Order & Shipping |
| Assigned Team | The team that should handle it |
| Priority | High (red), Medium (amber) or Low (green) |
| Confidence | How sure the AI is: High (green), Medium (amber) or Low (red) |
| Human Review | **Yes** when confidence is Low or the message is not a support issue, otherwise **No** |

Messages that are not support issues, such as jokes or empty text, are still shown so you can see that the AI saw and rejected them.

## Tech stack

| Area | Technology |
|---|---|
| Framework | Next.js 16 (App Router), React 19 |
| Language | TypeScript |
| Styling | Tailwind CSS 4 |
| Linting | ESLint with the Next.js core-web-vitals and TypeScript rules |

## Getting started

### Prerequisites

- Node.js 20.9 or newer
- The [backend](https://github.com/ShreyaDhaytonde2309/Smart-Ticket-Router-Backend) running locally with a valid OpenAI key

### Install and run

```bash
git clone https://github.com/ShreyaDhaytonde2309/Smart-Ticket-Router-Frontend.git
cd Smart-Ticket-Router-Frontend
npm install
cp .env.example .env.local
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

### Try it

Paste one of these into the form. Results come from a language model, so the exact wording varies, but you should typically see:

- `My order #4521 hasn't arrived in 2 weeks`: one shipping ticket, usually high priority
- `I'm not able to login and my order is delayed also tell me a joke`: two real tickets and one rejected message
- `Hi`: one low-priority general inquiry

### Production build

```bash
npm run build
npm start
```

## Configuration

| Variable | Required | Description |
|---|---|---|
| `NEXT_PUBLIC_API_URL` | yes | Base URL of the backend, for example `http://localhost:8000` |

Set it in `.env.local`. `NEXT_PUBLIC_` values are baked in at build time, so set it before `npm run build` for a production build.

### Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start the development server |
| `npm run build` | Create a production build |
| `npm start` | Serve the production build |
| `npm run lint` | Run ESLint |

## How it works

1. `TicketForm` sends the text to `createTicket` in `app/api/tickets.ts`, which posts `{ "issue": "..." }` to `${NEXT_PUBLIC_API_URL}/tickets/`.
2. The backend returns a list of tickets. A failed response is shown as an error message under the form.
3. The home page keeps the latest list in state and passes it to `TicketList`, which renders one `TicketCard` per ticket.
4. Each new submission replaces the previous result. Nothing is stored in the browser.

The `Ticket` type in `app/types/TicketTypes.ts` mirrors the backend's response. The badge colours live in `app/constants/ticket-ui.ts`.

## Project structure

```
app/
├── page.tsx                 Home page: form on the left, tickets on the right
├── layout.tsx               Root layout, fonts and metadata
├── globals.css              Tailwind import and base styles
├── api/
│   └── tickets.ts           createTicket: POST /tickets/
├── components/
│   ├── Header.tsx           Gradient title banner
│   ├── TicketForm.tsx       Issue form with loading and error states
│   ├── TicketList.tsx       Cards, empty state and routing time panel
│   └── TicketCard.tsx       One ticket
├── constants/
│   └── ticket-ui.ts         Priority and confidence badge styles
└── types/
    └── TicketTypes.ts       Ticket and component prop types
```

## Troubleshooting

| Problem | Fix |
|---|---|
| The request goes to `undefined/tickets/` | Set `NEXT_PUBLIC_API_URL` in `.env.local` and restart `npm run dev` |
| "Something went wrong while routing your ticket" | The backend is not running, is on another port, or returned an error. Check its console |
| Every ticket says Ambiguous/Needs Triage with Low confidence | The backend could not reach the model. Check its OpenAI key and model name |
| A CORS error appears in the browser console | The backend allows every origin by default. If you restricted it, add `http://localhost:3000` |
| The URL change has no effect after a build | `NEXT_PUBLIC_` variables are fixed at build time. Rebuild |
| `npm run build` fails to fetch fonts | The build downloads the Geist fonts from Google Fonts and needs internet access |

## Contributing

Work happens on short-lived branches named `feature/<area>` or `docs/<topic>` and lands on `main` through pull requests. Run `npm run lint` and `npm run build` before opening one.
