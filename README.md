# Friendly Dev — Backend

> Headless CMS backend for the **Friendly Dev** portfolio & blog platform, built with [Strapi v5](https://strapi.io/) and TypeScript.

This repository contains the backend API for the Friendly Dev project. It provides a fully-managed REST/GraphQL API for **blog posts** and **portfolio projects**, with media uploads handled via Cloudinary and data stored in PostgreSQL.

The frontend part of the application lives in a separate repository and consumes this API.

---

## Tech Stack

| Technology | Purpose |
|---|---|
| [Strapi v5](https://strapi.io/) | Headless CMS & REST API |
| TypeScript | Type-safe configuration |
| PostgreSQL | Primary database |
| Cloudinary | Media / image storage |
| Node.js ≥ 20 | Runtime |

---

## Content Types

### 📝 Post (Blog)
Used for blog articles and news entries.

| Field | Type | Required | Notes |
|---|---|---|---|
| `title` | String | ✅ | — |
| `slug` | UID | — | Auto-generated from title |
| `excerpt` | Text | — | Short description |
| `body` | Rich Text | ✅ | Full article content |
| `date` | DateTime | — | Publication date |
| `image` | Media | — | Cover image |

> Draft & Publish is **enabled** for Posts.

---

### 🗂️ Project (Portfolio)
Used for showcasing portfolio projects.

| Field | Type | Required | Notes |
|---|---|---|---|
| `title` | String | ✅ | — |
| `description` | Text | — | Short overview |
| `image` | Media | — | Project screenshot / cover |
| `url` | String | — | Live project link |
| `date` | Date | — | Project date |
| `category` | Enum | — | `Frontend` / `Fullstack` / `Design` / `Mobile` |
| `featured` | Boolean | — | Highlight on the homepage |

> Draft & Publish is **disabled** for Projects — they go live immediately.

---

## Getting Started

### Prerequisites

- Node.js `>=20.0.0 <=24.x.x`
- npm `>=6.0.0`
- PostgreSQL database
- Cloudinary account (for media uploads)

### 1. Clone the repository

```bash
git clone https://github.com/your-username/friendly-dev-backend.git
cd friendly-dev-backend
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Copy the example file and fill in your values:

```bash
cp .env.example .env
```

Then edit `.env`:

```env
HOST=0.0.0.0
PORT=1337

# Security keys — generate with: node -e "console.log(require('crypto').randomBytes(32).toString('base64'))"
APP_KEYS="key1,key2"
API_TOKEN_SALT=your_salt
ADMIN_JWT_SECRET=your_secret
TRANSFER_TOKEN_SALT=your_salt
JWT_SECRET=your_secret
ENCRYPTION_KEY=your_key

# Database (PostgreSQL)
DATABASE_CLIENT=postgres
DATABASE_HOST=127.0.0.1
DATABASE_PORT=5432
DATABASE_NAME=friendly_dev
DATABASE_USERNAME=your_db_user
DATABASE_PASSWORD=your_db_password

# Cloudinary
CLOUDINARY_NAME=your_cloud_name
CLOUDINARY_KEY=your_api_key
CLOUDINARY_SECRET=your_api_secret
```

### 4. Run in development mode

```bash
npm run dev
```

The Strapi admin panel will be available at: **http://localhost:1337/admin**  
The REST API will be available at: **http://localhost:1337/api**

---

## Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start in development mode with auto-reload |
| `npm run build` | Build the admin panel for production |
| `npm run start` | Start in production mode (requires build first) |
| `npm run strapi` | Access the Strapi CLI directly |

---

## API Endpoints

Once running, the following REST endpoints are available (access depends on permissions configured in the Strapi admin panel):

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/posts` | List all published posts |
| `GET` | `/api/posts/:id` | Get a single post |
| `GET` | `/api/projects` | List all projects |
| `GET` | `/api/projects/:id` | Get a single project |

> Configure public permissions under **Settings → Users & Permissions → Roles → Public** in the Strapi admin panel.

---

## Project Structure

```
friendly-dev-backend/
├── config/             # Strapi configuration (server, database, plugins, middlewares)
├── src/
│   ├── api/
│   │   ├── post/       # Post content type (controllers, routes, services, schema)
│   │   └── project/    # Project content type (controllers, routes, services, schema)
│   └── index.ts        # Bootstrap & register hooks
├── public/             # Static files served by Strapi
├── .env.example        # Environment variables template
└── package.json
```

---

## Related

- **Frontend repository**: *(link to the frontend repo)*
- [Strapi Documentation](https://docs.strapi.io)
- [Cloudinary Strapi Provider](https://market.strapi.io/providers/@strapi-provider-upload-cloudinary)
