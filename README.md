# KerjaChain — On-Demand Service Marketplace Platform

> A full-stack on-demand service marketplace MVP connecting service providers with customers. Built by **KerjaChainTeam** — a freelance development studio specializing in Web3-integrated enterprise solutions.

## 🎯 Project Overview

KerjaChain is a scalable platform designed to disrupt the traditional service marketplace by integrating modern Web3 concepts with a user-friendly mobile-first experience. The platform enables real-time service booking, provider matching, and secure payment processing.

## ⚙️ Tech Stack

| Layer | Technology |
|-------|-----------|
| **Frontend** | Next.js 15, React 19, TypeScript |
| **Mobile** | React Native / PWA |
| **Backend** | NestJS, TypeScript |
| **Database** | PostgreSQL, Prisma ORM |
| **Auth** | JWT + OAuth 2.0 (Google, Apple) |
| **Payments** | Midtrans / Xendit Integration |
| **Maps** | Google Maps API, Geolocation |
| **Realtime** | WebSocket (Socket.io) |
| **Infra** | Docker, Nginx, PM2 |

## 🧩 Core Features

### 👥 Multi-Role System
- **Customer** — Browse services, book providers, track orders, rate & review
- **Provider** — Manage availability, accept/reject orders, earnings dashboard
- **Admin** — User management, analytics, dispute resolution, commission settings

### 📍 Smart Provider Matching
- Geolocation-based nearest provider search
- Rating & availability weighted algorithm
- Real-time provider tracking on map
- Service category filtering with dynamic pricing

### 💳 Payment & Escrow
- Secure payment gateway integration
- Escrow system — funds held until service completion
- Provider payout management with commission deduction
- Transaction history & invoicing

### 🔔 Real-Time Features
- WebSocket-powered live notifications
- Order status tracking (Requested → Accepted → In Progress → Completed)
- In-app chat between customer & provider
- Push notifications (FCM)

### 📊 Analytics Dashboard
- Revenue & transaction reports
- Provider performance metrics
- Customer acquisition analytics
- Service category popularity trends

### 🔐 Security
- JWT authentication with refresh tokens
- Rate limiting & DDoS protection
- Input sanitization & SQL injection prevention
- GDPR-compliant data handling
- Helmet.js security headers

## 📐 Architecture

```
┌─────────────────┐     ┌──────────────────┐     ┌──────────────┐
│  Next.js 15     │────▶│   NestJS API     │────▶│  PostgreSQL  │
│  React Native   │     │   Prisma ORM     │     │              │
│  PWA            │     │   JWT + OAuth    │     │  Redis Cache │
│  Google Maps    │     │   WebSocket      │     │              │
└─────────────────┘     │   Payment GW     │     └──────────────┘
                        └──────────────────┘
```

## 🚀 Roadmap

| Phase | Milestone | Status |
|-------|-----------|--------|
| Phase 1 | Core marketplace MVP | ✅ Complete |
| Phase 2 | Payment integration | ✅ Complete |
| Phase 3 | Real-time tracking | 🔄 In Progress |
| Phase 4 | Mobile app (React Native) | 📋 Planned |
| Phase 5 | Web3 loyalty token system | 📋 Planned |

## 💼 About KerjaChainTeam

We are a freelance development studio building modern, scalable applications with a focus on:

- 🏢 **Enterprise ERP/HRIS Systems** — Full-stack NestJS + Next.js
- 🌐 **Web3 Integration** — Smart contracts, DeFi, tokenomics
- 📱 **Mobile-First Platforms** — PWA & React Native
- 🤖 **AI-Powered Features** — Face recognition, OCR, LLM integration

### Our Work
- **Enterprise ERP System** — HRIS serving 200+ employees with AI face recognition & GPS forensics
- **AI Trading Agents** — Autonomous DeFi liquidity management bots
- **On-Demand Platforms** — Service marketplace with real-time tracking

---

*Next.js · NestJS · React · TypeScript · PostgreSQL · Prisma · WebSocket · Docker · PWA · Web3*
