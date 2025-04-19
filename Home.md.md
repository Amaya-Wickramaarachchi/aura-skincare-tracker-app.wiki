# AURA Skincare Tracker Wiki
Welcome to the AURA Skincare Tracker wiki. This app helps users log and track skincare routines with fields for Product, Condition, Skin Mood, and AM/PM timing, stored in LocalStorage.

## Contents
- [Getting Started](#getting-started)
- [Features](#features)
- [Architecture](#architecture)
- [Development Workflow](#development-workflow)
- [Deployment](#deployment)

# Getting Started
## Prerequisites
- Node.js 20
- Git
- Vercel CLI (`npm install -g vercel`)

# Features
- **Log Routine**: Record skincare products with Product, Condition, Skin Mood (Great/Good/Okay/Bad), and AM/PM timing.
- **View History**: See past logs with timestamps.
- **LocalStorage**: Data persists in the browser.
- **Responsive UI**: Built with Tailwind CSS.

# Architecture
## C4 Model
- **Context**: Users access AURA via browser, hosted on Vercel.
- **Container**: Next.js app with LocalStorage, deployed on Vercel.
- **Component**: Homepage, Log Form, History Page.

## Technology
- **Next.js**: React framework for static and server-side rendering.
- **Tailwind CSS**: Utility-first CSS framework.
- **LocalStorage**: Client-side storage for MVP.
- **Vercel**: Deployment platform with CI/CD.

## Diagram
![Context Diagram](../docs/diagrams/context.png)

# Development Workflow
- **Commits**: Use Conventional Commits via Commitizen (`git cz`).
- **PRs**: All changes via pull requests with reviews.
- **CI/CD**: GitHub Actions for linting/building, Vercel for deployment.
- **Issues**: Track tasks in GitHub Issues and Projects.

## Setup
1. Clone: `git clone https://github.com/Amaya-Wickramaarachchi/aura-skincare-tracker-app.git`
2. Install: `cd aura-skincare-tracker && npm install`
3. Run: `npm run dev`
4. Open [http://localhost:3000](http://localhost:3000)

# Deployment
- **Vercel**: Automatic deployments on push to `main`.
- **Monitoring**: Vercel Analytics for performance, GitHub Issues for bugs.
- **URL**: https://aura-skincare-tracker-o8a1c0pmi-amaya-wickramaarahchis-projects.vercel.app/