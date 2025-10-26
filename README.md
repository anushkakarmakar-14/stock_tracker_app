# Signalist - Stock Market Tracker App

A modern, AI-powered stock market application built with Next.js that provides real-time market data, personalized watchlists, and automated email summaries.

## 🚀 Features

### Core Functionality
- **Real-time Stock Tracking**: Monitor live stock prices with interactive charts and historical data
- **Personalized Watchlists**: Create and manage custom stock watchlists
- **Smart Price Alerts**: Set custom price thresholds and receive notifications
- **Company Insights**: Detailed financial metrics, news, and analyst ratings

### AI-Powered Automation
- **Daily News Summaries**: Automated email digests with personalized market news
- **AI-Generated Content**: Gemini AI-powered email introductions and news summaries
- **Smart Notifications**: Event-driven alerts for price movements and market events

### User Experience
- **Modern UI**: Clean, responsive interface built with Shadcn/ui components
- **Secure Authentication**: Full-stack auth solution with Better Auth
- **Personalized Onboarding**: Custom welcome emails based on user preferences

## 🛠 Tech Stack

### Frontend
- **Next.js 15** - React framework with App Router
- **TypeScript** - Type-safe JavaScript
- **Tailwind CSS** - Utility-first CSS framework
- **Shadcn/ui** - Reusable UI components
- **Radix UI** - Headless UI primitives

### Backend & APIs
- **Next.js API Routes** - Full-stack implementation
- **Better Auth** - Authentication library
- **Inngest** - Background job processing and workflows
- **Finnhub API** - Real-time stock market data
- **Gemini AI** - AI content generation

### Database & Services
- **MongoDB** - NoSQL database with Mongoose ODM
- **Nodemailer** - Email sending service
- **Axios** - HTTP client for API calls

### Development Tools
- **ESLint** - Code linting
- **Tailwind CSS** - Styling
- **Lucide React** - Icon library

## 🔧 Key Integrations

- **Finnhub API** for real-time stock data and market news
- **Gemini AI** for generating personalized email content
- **Inngest** for cron jobs and event-driven workflows
- **Nodemailer** for transactional email delivery
- **MongoDB** for user data and watchlist storage

## 📧 Automated Workflows

- **Welcome Emails**: Triggered on user signup with personalized introductions
- **Daily News Digests**: Scheduled email summaries at 12:00 PM daily
- **AI Content Generation**: Automated news summarization and email personalization
- **Watchlist-based News**: Personalized news feeds based on user watchlists