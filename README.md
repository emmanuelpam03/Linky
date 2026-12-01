# Linky — Real-Time Messaging App

Linky is a messaging app I built to learn how real-time communication works beyond a basic chat interface. It brings together WebSockets, authentication, database-backed conversations, and voice/video calls.

## Features
- Direct and group conversations with live messaging
- Online presence and typing indicators
- Unread counts, message editing, search, pinned messages, and mentions
- Friend requests, in-app alerts, and media uploads
- Direct calls and small-group calls using WebRTC

## Tech stack
Next.js, React, TypeScript, Tailwind CSS, Better Auth, Prisma, PostgreSQL/Neon, WebSockets (`ws`), WebRTC, and ImageKit.

## Run locally
```bash
git clone https://github.com/emmanuelpam03/Linky.git
cd Linky
pnpm install
cp .env.example .env
```
Set your own database, authentication, SMTP, image upload, and WebSocket values in `.env`. Never commit secrets.

Apply database migrations:
```bash
pnpm exec prisma migrate deploy
```

Start the web app and WebSocket server in **two separate terminals**:
```bash
pnpm dev
```
```bash
pnpm dev:ws
```
The web app runs at **http://localhost:3000**. The example WebSocket server uses port **3001**.

## Calls
Voice and video calls require browser microphone/camera permission. The app uses WebRTC peer-to-peer connections; some networks may require a TURN relay. The documented group-call mesh supports up to six participants.

## What I learned
Linky helped me understand persistent connections, synchronising messages between users, presence updates, and how real-time features interact with stored data.

[Source code](https://github.com/emmanuelpam03/Linky) · [Portfolio](https://emmanuelpam.work)
