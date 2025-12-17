# LOE Mini Trading Engine

## Purpose

This project is a **technical assignment** designed to evaluate **Full Stack development skills** with Laravel API and Vue.js, focusing on financial systems development. The assignment tests competency in:

- **Financial Data Integrity** - Precise balance and asset management with transaction safety
- **Concurrency Safety** - Thread-safe order processing and matching operations
- **Scalable Balance Management** - Multi-asset portfolio handling with locked funds
- **Real-time Systems** - Live order matching and instant UI updates via WebSocket

## Project Overview

A complete **Mini Trading Engine** implementation that simulates a cryptocurrency exchange platform with:

### 🔧 **Backend** (Laravel API)

- User authentication and asset portfolio management
- Order creation, cancellation, and real-time matching engine
- WebSocket broadcasting for instant trade notifications
- Comprehensive test suite covering all trading scenarios
- RESTful API with proper validation and security

### 🎨 **Frontend** (Vue.js)

- Interactive trading interface with real-time updates
- Order book visualization and trade execution
- Asset balance tracking and transaction history
- Responsive design with modern UI components

## Architecture Highlights

- **Event-Driven Architecture**: Real-time notifications via Laravel Reverb
- **Transaction Safety**: Database locks and atomic operations for fund integrity
- **Matching Engine**: Full order matching with price/time priority
- **Commission System**: Automated fee calculation and deduction
- **Decimal Precision**: Financial-grade arithmetic for accurate calculations

## Tech Stack

**Backend:**

- Laravel 12 with PHP 8.5+
- Laravel Sanctum (Authentication)
- Laravel Reverb (WebSocket Broadcasting)
- MySQL/PostgreSQL with precise decimal handling

**Frontend:**

- Vue.js 3 with TypeScript
- Vite build tool
- Tailwind CSS for styling
- Real-time WebSocket integration

## Quick Start

### Backend Setup

```bash
cd backend
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate:fresh --seed
php artisan serve
```

### Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

### Start Real-time Services

```bash
cd backend
php artisan reverb:start --port=8080
php artisan queue:work
```

## Testing & Validation

The project includes comprehensive test coverage for:

- ✅ Order processing and validation
- ✅ Matching engine logic with edge cases
- ✅ Balance management and fund locking
- ✅ Real-time event broadcasting
- ✅ API security and authentication

Run tests with:

```bash
cd backend
php artisan test
```

---
