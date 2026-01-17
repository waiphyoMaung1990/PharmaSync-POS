# PharmaSync POS (Hybrid Pharmacy Management System)

A cross-platform, hybrid Point of Sale system designed specifically for pharmacies. It features an **Offline-First** architecture, allowing seamless operation on Tablets and PCs without continuous internet connectivity, and synchronizes data to a central Cloud server.

## 🚀 Key Features

* **Hybrid Operation (Offline-First):** Uses **SQLite** locally for instant transactions and syncs with **PostgreSQL** (Cloud) when online.
* **Cross-Platform Frontend:** Built with **.NET MAUI Blazor Hybrid**, running natively on Windows, Android, and iOS.
* **Inventory Management:** Track drug stocks, expiry dates, and categories (Western & Traditional Medicine).
* **Sales & Billing:** Fast POS interface with slip printing support.
* **Data Synchronization:** Background service to handle data sync between Local (SQLite) and Cloud (PostgreSQL) databases.

## 🏗 Architecture & Tech Stack

This project follows a Client-Server architecture with a synchronization layer.

| Component | Technology | Description |
| :--- | :--- | :--- |
| **Frontend (Client)** | **.NET MAUI Blazor Hybrid** | Runs on Tablets/Desktop. Shares UI logic via Razor Class Library (RCL). |
| **Local Database** | **SQLite** | Lightweight database installed on the client device for offline storage. |
| **Backend API** | **ASP.NET Core Web API** | Central RESTful API hosted on the cloud. |
| **Cloud Database** | **PostgreSQL** | Centralized database for aggregating data from all branches/terminals. |
| **ORM** | **Entity Framework Core** | Used for data access on both SQLite and PostgreSQL. |

## 📦 Getting Started

### Prerequisites

* .NET 8.0 SDK
* Visual Studio 2022 (with .NET MAUI workload installed)
* PostgreSQL Server (for Cloud Backend)

### Setup Instructions

#### 1. Backend (Cloud API)
1.  Navigate to the `PharmaSync.Server` folder.
2.  Update `appsettings.json` with your **PostgreSQL** connection string.
3.  Run migrations:
    ```bash
    dotnet ef database update --context PharmaCloudContext
    ```
4.  Start the API project.

#### 2. Client (POS App)
1.  Navigate to the `PharmaSync.Client` (.NET MAUI) folder.
2.  The application will automatically create the local **SQLite** database on first run.
3.  Configure the API Endpoint in `appsettings.json` or Settings page to point to your running Backend API.
4.  Select your target device (Windows Machine / Android Emulator) and Run.

## 🔄 Synchronization Logic
The system uses a `SyncService` that:
1.  Tracks changes locally using a `IsSynced` flag.
2.  Pushes unsynced records to the Cloud API when internet is available.
3.  Pulls updates (e.g., new prices/products) from the Cloud API to the local SQLite database.

## 🤝 Contributing
Pull requests are welcome. For major changes, please open an issue first to discuss what you would like to change.
