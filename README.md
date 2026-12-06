<div align="center">

# 🧶 HandiMaker API

### Social & Marketplace Platform for Handmade Crafts — Backend

A feature-rich REST API that connects handmade creators with customers through posts, products, real-time chat, and live notifications.

![.NET](https://img.shields.io/badge/.NET-8.0-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=csharp&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)
![SignalR](https://img.shields.io/badge/SignalR-Real--Time-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-Auth-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)
![Swagger](https://img.shields.io/badge/Swagger-OpenAPI-85EA2D?style=for-the-badge&logo=swagger&logoColor=black)

</div>

---

## 📑 Table of Contents

- [✨ Features](#-features)
- [🌟 Key Highlights](#-key-highlights)
- [🛠️ Tech Stack](#️-tech-stack)
- [🏗️ Architecture](#️-architecture)
- [🗃️ Database Design](#️-database-design)
- [🔌 API Overview](#-api-overview)
- [⚡ Real-Time (SignalR)](#-real-time-signalr)
- [🚀 Getting Started](#-getting-started)
- [⚙️ Configuration](#️-configuration)
- [📂 Project Structure](#-project-structure)

---

## ✨ Features

| | Feature | Description |
|---|---|---|
| 🔐 | **Authentication & Authorization** | ASP.NET Core Identity with JWT Bearer tokens and role-based access (`Customer`, `HandiMaker`, `Admin`, `Blocked`) |
| 📧 | **Password Reset via OTP** | Email OTP delivered with MailKit, stored in a cache with expiry, and consumed on verification |
| 📝 | **Posts** | Create, edit, and delete posts with multiple images; personalized home feed |
| 💬 | **Comments** | Nested comments and replies with reply counters |
| ❤️ | **Reactions** | Like / unlike posts and list reacting users |
| 👥 | **Follow System** | Follow and unfollow users, list followers and following |
| 🛍️ | **Products** | Product CRUD for makers (multiple images and colors), plus a favorites list for customers |
| 🗨️ | **Real-Time Chat** | One-to-one messaging with file attachments and seen status |
| 🔔 | **Live Notifications** | Pushed instantly via SignalR for new followers, comments, likes, and messages |
| 📄 | **Pagination** | Server-side pagination across list endpoints |
| 🧱 | **Validation & Error Handling** | FluentValidation pipeline behavior and a global exception-handling middleware |

---

## 🌟 Key Highlights

What makes this project more than a basic CRUD API:

### 🧠 Personalized Home Feed
The feed is ranked in a single EF Core projection query (no N+1 loading): posts the user has not reacted to come first, then posts from followed users, then the newest. Like counts, comment counts, and the "liked / following" flags are all computed in the database and returned page by page.

### 📡 Multi-Device Real-Time Delivery
Every SignalR connection is stored per user on connect and removed on disconnect. A new message is pushed to **all active connections** of both sender and receiver, so chats stay in sync across phone and web. If the receiver is **offline**, the system automatically persists a notification instead, so nothing is lost.

### 🌳 Nested Comments
Comments are self-referencing (`ParentId`) with a stored `NumOfChildren` counter. Clients get a lightweight top-level list with reply counts and load replies on demand through `ShowCommentReplay`, which keeps large threads fast.

### 🔐 Secure, Layered Access Control
- JWT Bearer authentication on top of ASP.NET Core Identity
- Role-based endpoints (product creation and editing are restricted to the `HandiMaker` role)
- Ownership checks inside handlers, so users can only modify their own account, posts, and products
- Password reset through a **single-use OTP** that expires after 5 minutes

### 🧩 Feature-Based CQRS
Each use case lives in its own file with its request model, validator, and handler, grouped by feature (`Feature/Post/Command/CreatePost.cs`). A MediatR **pipeline behavior** runs every validator automatically before the handler, so controllers stay thin and validation is never forgotten.

### 📦 Consistent API Responses
All endpoints return the same envelope through a shared `BaseResponseHandler` (`Success`, `Created`, `Updated`, `Deleted`, `Failed`), which makes the API predictable for frontend and mobile clients:

```json
{
  "isSuccess": true,
  "status": 200,
  "processMessage": "Created Successfully",
  "data": { }
}
```

### 🔄 Two-Step Registration
Users sign up quickly with credentials, then complete their profile (name, phone with Egyptian-number validation, birth date, gender, location, profile picture) in a second step, which reduces friction at sign-up.

### ⚡ Developer Experience
- Database is **created and migrated automatically** on startup
- Pagination is normalized server-side (page size clamped between 3 and 20) to protect the database
- Swagger UI is enabled for instant API exploration

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| **Framework** | ASP.NET Core 8 Web API |
| **Language** | C# |
| **ORM / Database** | Entity Framework Core 8 (Code-First, Migrations), SQL Server |
| **Patterns** | CQRS, Mediator, Dependency Injection |
| **Libraries** | MediatR, FluentValidation, AutoMapper |
| **Auth** | ASP.NET Core Identity, JWT Bearer |
| **Real-Time** | SignalR |
| **Email** | MailKit (SMTP) |
| **Docs** | Swagger / Swashbuckle |

---

## 🏗️ Architecture

The solution is split into focused projects, with business logic organized by feature using **CQRS** (commands and queries handled by MediatR).

```mermaid
flowchart TD
    Client["📱 Client (Web / Mobile)"] -->|HTTP + JWT| API
    Client <-->|WebSocket| Hub

    subgraph Solution
        API["🌐 HandiMaker.Api<br/>Controllers · Program.cs"]
        Core["🧠 HandiMaker.Core<br/>MediatR Handlers · Validators · Behaviors · Mapping"]
        Services["⚙️ HandiMaker.Services<br/>Auth · Email · OTP · Chat · Notifications · Cache"]
        Infra["🗄️ HandiMaker.Infrastructure<br/>DbContext · Configurations · Migrations"]
        Hub["📡 SignalR Hub<br/>/MyHub"]
        Data["📦 HandiMaker.Data<br/>Entities · Enums"]
    end

    API --> Core
    API --> Hub
    Core --> Services
    Core --> Infra
    Services --> Infra
    Infra --> Data
    Infra --> DB[("🛢️ SQL Server")]
    Services --> SMTP["📨 SMTP"]
```

### 🔄 Request Flow

```mermaid
sequenceDiagram
    participant C as Client
    participant Ctrl as Controller
    participant M as MediatR
    participant V as Validation Behavior
    participant H as Handler
    participant DB as SQL Server

    C->>Ctrl: HTTP Request (JWT)
    Ctrl->>M: Send(Command / Query)
    M->>V: Pipeline
    V-->>C: 400 if validation fails
    V->>H: Valid request
    H->>DB: EF Core
    DB-->>H: Data
    H-->>Ctrl: Response
    Ctrl-->>C: JSON
```

---

## 🗃️ Database Design

```mermaid
erDiagram
    AppUser ||--o{ Post : creates
    AppUser ||--o{ Comment : writes
    AppUser ||--o{ Product : owns
    AppUser }o--o{ Post : reacts
    AppUser }o--o{ Product : favorites
    AppUser ||--o{ UserFollow : "follows / followed by"
    AppUser ||--o{ Notification : receives
    AppUser ||--o{ Connection : "SignalR connections"
    AppUser ||--o{ Message : sends
    Post ||--o{ PostPicture : has
    Post ||--o{ Comment : has
    Comment ||--o{ Comment : "replies"
    Product ||--o{ ProductPicture : has
    Product ||--o{ ProductColor : has
    Chat ||--o{ Message : contains
```

---

## 🔌 API Overview

All routes follow `api/{Controller}/{Action}`. 🔒 means a valid JWT is required.

### 👤 Account

| Method | Endpoint | Auth | Description |
|---|---|:---:|---|
| `POST` | `/api/Account/Register` | | Register a new user |
| `PATCH` | `/api/Account/RegisterSecondStep` | 🔒 | Complete profile registration |
| `POST` | `/api/Account/Login` | | Login and receive a JWT |
| `PUT` | `/api/Account/EditProfile` | 🔒 | Edit profile |
| `GET` | `/api/Account/GetUserById` | | Get a user by id |
| `GET` | `/api/Account/GetCurUser` | 🔒 | Get the current user |
| `POST` | `/api/Account/RequestResetPass` | | Send an OTP to email |
| `POST` | `/api/Account/CheckOTPCode` | | Verify the OTP |
| `POST` | `/api/Account/ResetPassword` | | Set a new password |
| `PUT` | `/api/Account/ChangePassword` | 🔒 | Change password |

### 📝 Posts

| Method | Endpoint | Auth | Description |
|---|---|:---:|---|
| `POST` | `/api/Post/CreatePost` | 🔒 | Create a post with images |
| `PUT` | `/api/Post/EditPost` | 🔒 | Edit a post |
| `DELETE` | `/api/Post/DeletePost` | 🔒 | Delete a post |
| `GET` | `/api/Post/GetPostById` | | Get a post |
| `GET` | `/api/Post/GetAllUserPosts` | | Get a user's posts |
| `GET` | `/api/Post/GetHomePosts` | | Personalized, paginated home feed |

### 💬 Comments & ❤️ Reactions

| Method | Endpoint | Auth | Description |
|---|---|:---:|---|
| `POST` | `/api/Comment/CommentAtPost` | 🔒 | Add a comment or reply |
| `DELETE` | `/api/Comment/DeleteComment` | 🔒 | Delete a comment |
| `GET` | `/api/Comment/GetAllPostComments` | | List post comments |
| `GET` | `/api/Comment/ShowCommentReplay` | | List replies of a comment |
| `POST` | `/api/Reactions/AddReaction` | 🔒 | React to a post |
| `DELETE` | `/api/Reactions/DeleteReaction` | 🔒 | Remove a reaction |
| `GET` | `/api/Reactions/GetAllReactions` | | List reactions |

### 👥 Following

| Method | Endpoint | Auth | Description |
|---|---|:---:|---|
| `POST` | `/api/Following/FollowUser` | 🔒 | Follow a user |
| `DELETE` | `/api/Following/UnFollowUser` | 🔒 | Unfollow a user |
| `GET` | `/api/Following/GetUSerFollowers` | | List followers |
| `GET` | `/api/Following/GetUSerFollowing` | | List following |

### 🛍️ Products

| Method | Endpoint | Auth | Description |
|---|---|:---:|---|
| `POST` | `/api/Product/CreateProduct` | 🔒 `HandiMaker` | Create a product |
| `PUT` | `/api/Product/EditProduct` | 🔒 `HandiMaker` | Edit a product |
| `GET` | `/api/Product/GetProductById` | | Get a product |
| `GET` | `/api/Product/GetAllUserProducts` | | List a maker's products |
| `POST` | `/api/Product/AddProductToFav` | 🔒 | Add to favorites |
| `DELETE` | `/api/Product/RemoveProductFromFav` | 🔒 | Remove from favorites |
| `GET` | `/api/Product/GetFavList` | 🔒 | List favorites |

### 🗨️ Chat & 🔔 Notifications

| Method | Endpoint | Auth | Description |
|---|---|:---:|---|
| `POST` | `/api/Chat/SendMessage` | 🔒 | Send a message (text and/or file) |
| `GET` | `/api/Chat/GetAllChats` | 🔒 | List the user's chats |
| `GET` | `/api/Chat/GetChatMessages` | 🔒 | List messages of a chat |
| `PUT` | `/api/Chat/MarkSeen` | 🔒 | Mark messages as seen |
| `GET` | `/api/Notification/GetUserNotifications` | 🔒 | List notifications |
| `PUT` | `/api/Notification/MakeNotifiAsRead` | 🔒 | Mark a notification as read |

> 📖 Full request and response schemas are available in **Swagger UI** at `/swagger`.

---

## ⚡ Real-Time (SignalR)

| | |
|---|---|
| **Hub URL** | `/MyHub` |
| **Auth** | JWT required |

| Event | Direction | Triggered when |
|---|---|---|
| `ReceiveMessage` | Server → Client | A new chat message is sent (delivered to all of the sender's and receiver's active connections) |
| `ReceiveNotification` | Server → Client | A new follower, comment, like, or message occurs |

Each user's connections are tracked in the database on connect and removed on disconnect, which enables **multi-device** delivery. When the receiver is offline, a notification is stored so they see it on their next visit.

---

## 🚀 Getting Started

### ✅ Prerequisites

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- [SQL Server](https://www.microsoft.com/sql-server) (LocalDB or full)
- An SMTP account (e.g. Gmail app password) for OTP emails

### 📥 Installation

```bash
# 1. Clone the repository
git clone https://github.com/EslamAymann22/HandiMaker.Api.git
cd HandiMaker.Api

# 2. Restore dependencies
dotnet restore

# 3. Configure secrets (see the Configuration section)

# 4. Run the API (migrations are applied automatically on startup)
dotnet run --project HandiMaker.Api --launch-profile https
```

Then open:

- 🌐 API: `https://localhost:7243`
- 📖 Swagger: `https://localhost:7243/swagger`

> 💡 The database is created and migrated automatically on startup through `Database.MigrateAsync()`.

---

## ⚙️ Configuration

Never commit real credentials. Use **.NET User Secrets** for local development:

```bash
cd HandiMaker.Api
dotnet user-secrets init

dotnet user-secrets set "JWT:Key" "<a-long-random-secret-at-least-32-chars>"
dotnet user-secrets set "EmailSettings:Username" "<your-email>"
dotnet user-secrets set "EmailSettings:FromEmail" "<your-email>"
dotnet user-secrets set "EmailSettings:Password" "<your-app-password>"
```

Reference `appsettings.json` structure:

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=.;Database=HandiMaker.Api;Trusted_Connection=True;MultipleActiveResultSets=true;TrustServerCertificate=True"
  },
  "JWT": {
    "Key": "<secret>",
    "ValidIssuer": "https://localhost:7243",
    "ValidAudience": "<audience>",
    "DurationInDays": "30"
  },
  "EmailSettings": {
    "FromEmail": "<email>",
    "SmtpServer": "smtp.gmail.com",
    "SmtpPort": 587,
    "Username": "<email>",
    "Password": "<app-password>"
  },
  "BaseUrl": "https://localhost:7243"
}
```

---

## 📂 Project Structure

```
HandiMaker
├── 🌐 HandiMaker.Api              # Entry point: controllers, Program.cs, Swagger
├── 🧠 HandiMaker.Core             # Application logic
│   ├── Feature/                   #   CQRS by feature (Account, Post, Comments, Chat,
│   │                              #   Products, Reacts, Followers, Notification, Email)
│   ├── Behaviors/                 #   MediatR validation pipeline
│   ├── Mapping/                   #   AutoMapper profiles
│   ├── MiddleWare/                #   Global error handler
│   └── ResponseBase/              #   Base responses and pagination
├── ⚙️ HandiMaker.Services         # Auth, Email, OTP, Chat, Notifications, Cache
├── 🗄️ HandiMaker.Infrastructure   # DbContext, EF configurations, migrations, SignalR hub
└── 📦 HandiMaker.Data             # Entities, enums, settings models
```

---
