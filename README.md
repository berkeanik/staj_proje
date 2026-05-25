# SecurePortal — Enterprise User Management & Identity Console

[![Framework](https://img.shields.io/badge/.NET%20Core-8.0-blueviolet?style=for-the-badge&logo=dotnet)](https://dotnet.microsoft.com/)
[![Database](https://img.shields.io/badge/SQL%20Server-Database-red?style=for-the-badge&logo=microsoft-sql-server)](https://www.microsoft.com/sql-server)
[![Security](https://img.shields.io/badge/Security-SHA--256%20%7C%20CSRF%20%7C%20Session-success?style=for-the-badge)](https://dotnet.microsoft.com/)

**SecurePortal** is a robust, highly secure, and elegant ASP.NET Core MVC web application designed for enterprise-grade user identity management. The project is engineered to enforce modern web security practices, featuring advanced session protection, cryptographic hashing, and clean database abstraction via Entity Framework Core.

---

## 🌟 Key Features

* **🔒 Secure Identity & Authentication:** High-security user registration and authentication flow with custom data validations.
* **🛡️ Cryptographic Security:** Absolute protection of user credentials utilizing robust SHA-256 password hashing before persistence.
* **⏳ Session Hardening:** Enterprise session management with a custom 30-minute slide-expiration window, strict HTTP-only flags, and secure essential cookies.
* **🛡️ Anti-CSRF Protection:** Full integration of ASP.NET Core Antiforgery tokens across all data-modifying HTTP POST operations.
* **🔄 Cache-Control Middleware:** Built-in middleware preventing unauthorized browser "Back Button" navigation to secure pages post-logout.
* **💻 Complete Admin Console (CRUD):** Intuitively designed interface to search, list, edit profiles, and safely delete user accounts.
* **🎨 Modern Responsive UI:** Premium styling featuring a custom theme layout powered by Bootstrap 5, customized vanilla CSS, and client-side validation scripts.

---

## 🛠️ Technology Stack

* **Core Framework:** ASP.NET Core MVC
* **Data Access Layer:** Entity Framework Core (EF Core)
* **Database Engine:** Microsoft SQL Server
* **Authentication Model:** Session-based Identity Management
* **Frontend Technologies:** Bootstrap 5, Vanilla CSS, jQuery, jQuery Validation Unobtrusive
* **Security Mechanics:** SHA-256 Hashing, Anti-Forgery Tokens, Cache-Control Headers

---

## 🚀 Architectural Code Highlights

### 1. Cryptographic Password Protection
The system ensures that plaintext passwords never touch the database. All user passwords are processed using a highly-optimized cryptographic helper:

```csharp
// staj_proje/Helpers/SecurityHelper.cs
using System.Security.Cryptography;
using System.Text;

public static class SecurityHelper
{
    public static string Sha256Hash(string rawData)
    {
        using (SHA256 sha256Hash = SHA256.Create())
        {
            byte[] bytes = sha256Hash.ComputeHash(Encoding.UTF8.GetBytes(rawData));
            StringBuilder builder = new StringBuilder();
            for (int i = 0; i < bytes.Length; i++)
            {
                builder.Append(bytes[i].ToString("x2"));
            }
            return builder.ToString();
        }
    }
}
```

### 2. Post-Logout History Cache Prevention Middleware
To maintain strict compliance and absolute user privacy on public terminals, a custom middleware is registered in `Program.cs` to prevent browsers from caching sensitive pages:

```csharp
// Program.cs
app.Use(async (context, next) =>
{
    context.Response.Headers["Cache-Control"] = "no-cache, no-store, must-revalidate";
    context.Response.Headers["Pragma"] = "no-cache";
    context.Response.Headers["Expires"] = "0";
    await next();
});
```

---

## 📦 Database Design (EF Core)

The application utilizes a code-first approach with EF Core. The relational schema is structured as follows:

```mermaid
erDiagram
    USERS {
        int Id PK
        string Username
        string Password
        DateTime CreatedDate
    }
```

* **Data Integrity:** The `Username` field is enforced as a unique index at the database level to prevent duplication.
* **Password Field:** The `Password` field is allocated 500 characters to comfortably store SHA-256 hashes.

---

## ⚙️ Installation & Setup

Follow these steps to configure and run the project locally:

### 1. Prerequisites
* [.NET 8.0 SDK](https://dotnet.microsoft.com/download)
* [SQL Server Express](https://www.microsoft.com/sql-server/sql-server-downloads) or LocalDB

### 2. Configure Connection String
Update the `appsettings.json` file in the project root with your SQL Server connection details:

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=YOUR_SERVER_NAME;Database=SecurePortalDb;Trusted_Connection=True;MultipleActiveResultSets=true;TrustServerCertificate=True"
  }
}
```

### 3. Run Database Migrations
Generate and apply the Entity Framework Core database schema:
```bash
# In the staj_proje project folder
dotnet ef database update
```

### 4. Build and Launch
Restore dependencies, build the project, and run the development server:
```bash
dotnet build
dotnet run
```
The application will launch on your configured local port (typically `https://localhost:7198` or `http://localhost:5258`).

---

## 👥 Authors
* **Berke Anık** — Bilkent University CTIS — [GitHub Profile](https://github.com/berkeanik)
