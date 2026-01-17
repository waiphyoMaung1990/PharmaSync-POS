# PharmaSync POS (Pharmacy Point of Sale System)

A robust, hybrid Point of Sale system designed specifically for Pharmacies. It supports both **Online** and **Offline** operations using a synchronized PostgreSQL architecture, ensuring seamless business continuity even without internet connectivity.

## 🚀 Key Features
* **Hybrid Operation:** Works offline with a local PostgreSQL database and syncs with the cloud server when online.
* **Inventory Management:** Track drug stocks, expiry dates, and categories (Western/Traditional).
* **Sales & Billing:** Fast checkout process with slip printing.
* **Reporting:** Daily sales, profit/loss, and stock reports.

## 🛠 Tech Stack
* **Backend:** ASP.NET Core Web API (.NET 8.0)
* **Database:** * **Cloud:** PostgreSQL (Primary)
    * **Local (Offline):** PostgreSQL (installed on client machine)
* **Frontend:** [To Be Decided]
* **Architecture:** RESTful API with Data Synchronization Logic.

## 📦 Getting Started

### Prerequisites
* .NET 8.0 SDK
* PostgreSQL Server (Must be installed locally for Offline mode)
* Visual Studio 2022 or VS Code

### Setup
1.  Clone the repository.
2.  Install PostgreSQL on your local machine.
3.  Update `appsettings.json` with your **Local** PostgreSQL connection string.
4.  Run database migrations:
    ```bash
    dotnet ef database update
    ```
5.  Start the API server.

## 🤝 Contributing
Pull requests are welcome. For major changes, please open an issue first to discuss what you would like to change.
