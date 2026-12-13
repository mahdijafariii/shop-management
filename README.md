<p align="center">
  <img src="./assets/banner.svg" width="100%" alt="Shop Management" />
</p>

<div align="center">

[![ASP.NET Core](https://img.shields.io/badge/ASP.NET_Core-Web_API-512BD4?style=flat&logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
[![MongoDB](https://img.shields.io/badge/Database-MongoDB-47A248?style=flat&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Redis](https://img.shields.io/badge/Cache-Redis-DC382D?style=flat&logo=redis&logoColor=white)](https://redis.io/)
[![Zarinpal](https://img.shields.io/badge/Payments-Zarinpal-FFC107?style=flat)](#features)

</div>

A multi-vendor **e-commerce backend platform** built with **ASP.NET Core**, **MongoDB**, and **Redis**, featuring role-based access control, vendor/product/order management, and **Zarinpal** payment gateway integration.

---

## Features

- **Multi-Vendor Architecture:** Supports multiple independent vendors managing their own inventories and product listings.
- **Catalog & Category Management:** Hierarchical categories and subcategories with full product CRUD for admins and vendors.
- **User & Role Management:** Registration, authentication, and role-based authorization.
- **Reviews & Personal Notes:** Customer product comments/reviews with admin moderation, plus personal user notes on products.
- **Order & Payment Processing:** Full order lifecycle tracking integrated with **Zarinpal** for online payment verification.
- **Redis Caching:** Improves read performance and session/state handling alongside MongoDB persistence.

---

## Tech Stack

- **Framework:** ASP.NET Core Web API (`C#`)
- **Primary Database:** MongoDB
- **Caching Layer:** Redis
- **Payment Gateway:** Zarinpal

---

## Project Structure

```text
shop-management/
└── online shop/
    ├── online shop.sln
    └── online shop/
        ├── Controller/         # API endpoints
        ├── Services/           # Business logic & Zarinpal integration
        ├── Repositories/       # MongoDB & Redis data access
        ├── Model/              # Domain models
        ├── DTO/                # Request/response contracts
        ├── Middleware/         # Custom request pipeline middleware
        ├── Validator/          # Input validation rules
        ├── Exception/          # Custom exception handling
        ├── Program.cs
        └── Startup.cs
```

---

## Getting Started

### Prerequisites
- [.NET SDK](https://dotnet.microsoft.com/download/dotnet)
- [MongoDB](https://www.mongodb.com/try/download/community)
- [Redis](https://redis.io/download)
- [Zarinpal Merchant Account](https://www.zarinpal.com/)

### Setup & Run

```bash
git clone https://github.com/mahdijafariii/shop-management.git
cd "shop-management/online shop/online shop"
dotnet restore
```

Update `appsettings.json` with your MongoDB, Redis, and Zarinpal credentials:

```json
{
  "MongoDbSettings": {
    "ConnectionString": "mongodb://localhost:27017",
    "DatabaseName": "StoreDb"
  },
  "RedisSettings": {
    "ConnectionString": "localhost"
  },
  "ZarinpalSettings": {
    "MerchantId": "your-zarinpal-merchant-id",
    "CallbackUrl": "your-callback-url"
  }
}
```

Run the application:

```bash
dotnet run
```
