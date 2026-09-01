# WebSocket Client (NestJS Real-Time Chat)

<p align="center">
  <img src="https://raw.githubusercontent.com/vitejs/vite/main/docs/public/logo.svg" alt="Vite" width="60" height="60" />
  &nbsp;&nbsp;&nbsp;
  <img src="https://raw.githubusercontent.com/microsoft/TypeScript-Website/v2/packages/typescriptlang-org/static/branding/ts-logo-128.png" alt="TypeScript" width="60" height="60" />
  &nbsp;&nbsp;&nbsp;
  <img src="https://socket.io/images/logo.svg" alt="Socket.IO" width="60" height="60" />
</p>

A lightweight **TypeScript + Vite** front-end client that connects to a real-time WebSocket gateway, authenticates with a **JWT**, and exchanges chat messages via **Socket.IO**. It was built as the companion client for a NestJS backend, demonstrating end-to-end real-time communication between a browser client and a Node.js API.

## Live Demo

- **Client (this app):** [https://zingy-basbousa-5768b1.netlify.app/](https://zingy-basbousa-5768b1.netlify.app/)
- **Backend API (NestJS):** [https://nestjs-e-shop-api.onrender.com](https://nestjs-e-shop-api.onrender.com)

> This client is a companion front-end for the NestJS backend above, which exposes the authenticated Socket.IO gateway it connects to. The backend may take a few seconds to wake up on the first request (Render free tier).

## Overview

- Users provide a **JSON Web Token** to authenticate the WebSocket handshake.
- On connection, the client displays the live connection status (`connected` / `disconnected`).
- Connected clients are listed in real time as they join or leave.
- Users can send messages that are broadcast to all connected clients through the server.

## Tech Stack

- [Vite](https://vitejs.dev/) — build tool and dev server
- [TypeScript](https://www.typescriptlang.org/) — type-safe client logic
- [Socket.IO Client](https://socket.io/docs/v4/client-api/) — WebSocket communication with the NestJS gateway
- Deployed on [Netlify](https://www.netlify.com/)

## Getting Started

### Prerequisites

- Node.js
- Yarn

### Installation

```bash
yarn install
```

### Development

```bash
yarn dev
```

### Production Build

```bash
yarn build
```

### Preview Production Build

```bash
yarn preview
```

## Usage

1. Open the app.
2. Paste a valid JWT (issued by the NestJS backend) into the **JSON Web Token** field.
3. Click **Connect** to establish the WebSocket connection.
4. Send messages and see them broadcast in real time to all connected clients.

## Related Project

- **Backend:** NestJS API providing authentication and the Socket.IO gateway this client consumes, deployed at [nestjs-e-shop-api.onrender.com](https://nestjs-e-shop-api.onrender.com).
