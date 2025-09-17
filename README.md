# 🐾 Pet Food Information Website

A comprehensive web application that provides detailed information about cat and dog food products, including ingredients analysis, origin tracking, healthiness ratings, and nutritional data.

## 📋 Project Overview

This project aims to create an informative platform that helps pet owners make informed decisions about their pets' nutrition by providing:

- **Detailed Product Information**: Comprehensive data on pet food products
- **Ingredient Analysis**: Health ratings and nutritional breakdown
- **Origin Tracking**: Supply chain transparency
- **Health Scoring**: Algorithm-based healthiness ratings
- **Daily Data Updates**: Automated crawling from multiple sources

## 🏗️ Architecture

The project is divided into three main components:

- **[Frontend](./docs/frontend.md)** - React application with TypeScript and Tailwind CSS
- **[Backend](./docs/backend.md)** - Hono API server with PostgreSQL and Drizzle ORM
- **[Data Crawler](./docs/crawler.md)** - Automated data collection system

## 🛠️ Tech Stack

- **Frontend**: React, TypeScript, Tailwind CSS, Shadcn UI
- **Backend**: Hono, PostgreSQL, Drizzle ORM
- **Data Crawling**: Node.js, Puppeteer/Playwright
- **Deployment**: Vercel (frontend) + Railway/Render (backend)

## 📁 Project Structure

```
pet-food-info/
├── frontend/          # React application
├── backend/           # Hono API server
├── crawler/           # Data scraping service
├── shared/            # Shared types and utilities
└── docs/              # Documentation
    ├── frontend.md
    ├── backend.md
    └── crawler.md
```

## 🎯 Key Features

- **Product Catalog**: Browse and search pet food products
- **Health Analysis**: Comprehensive health scoring system
- **Ingredient Database**: Detailed ingredient information
- **Origin Tracking**: Supply chain transparency
- **Review System**: User-generated content and ratings
- **Daily Updates**: Automated data collection

## 📚 Documentation

- [Frontend Implementation](./docs/frontend.md)
- [Backend Implementation](./docs/backend.md)
- [Data Crawler System](./docs/crawler.md)

## 🤔 Questions & Clarifications

Before implementation, we need to clarify:

1. **Data Scope**: Which brands/retailers to prioritize?
2. **Health Rating**: Specific criteria for healthiness scoring?
3. **User Features**: Account system and personalization?
4. **Business Model**: Free service or premium features?
5. **Compliance**: Data privacy and legal requirements?

---

_This project is currently in the planning phase. Implementation will begin once requirements are finalized._
