# **bolajiVerse-api**

bolajiVerse-api is the backend service for **BolajiVerse**, a modern fashion e-commerce platform.
This repository contains the server-side logic, REST API endpoints, authentication handling, and database operations that power the BolajiVerse storefront.

---

## Project Overview 🚀 

The backend provides all core functionality required for the BolajiVerse platform, including:

* User authentication and session handling
* Product, category, and inventory management
* Cart and order processing
* Secure communication with the frontend (`bolajiVerse-web`)
* Database operations and data persistence
* Cloudinary integration for media uploads

The goal of this backend is to deliver a **secure**, **scalable**, and **maintainable** API that supports a smooth shopping experience.

---

## Tech Stack 🧰 

### **Backend Framework**

* **Node.js** – Runtime environment
* **Express.js** – REST API framework

### **Database**

* **PostgreSQL** – Relational database for structured data
* **Prisma ORM** *(if used)* – Querying, migrations, schema management

### **Authentication**

* **NextAuth-compatible endpoints** *(if needed)*
* **JWT / Session handling** for secure user auth

### **File & Image Handling**

* **Cloudinary** – Image uploads and optimization

### **Testing**

* **Jest** – Unit and integration tests

### **Additional Tooling**

* **ESLint + Prettier** – Formatting & linting
* **Dotenv** – Environment variable management
* **Nodemon** – Development auto-restart

---

## Project Structure (high-level) 📁 

```bash
bolajiVerse-api/
│
├── src/
│   ├── controllers/   # Route controllers
│   ├── routes/        # API endpoints
│   ├── services/      # Business logic
│   ├── db/            # DB connection, Prisma/SQL files
│   ├── middlewares/   # Auth, validation, error handling
│   └── utils/         # Helpers, config
│
├── tests/             # Jest tests
├── prisma/            # Schema + migrations (if using Prisma)
└── server.js          # App entry point
```

---

## Getting Started 🔧 

### **Clone the repo**

```bash
git clone https://github.com/Omobolajiolanrewaju/bolajiVerse-api.git
```

```
cd bolajiVerse-api
```

### **Install dependencies**

```bash
npm install
```

### **Run the development server**

```bash
npm run dev
```

---

## Environment Variables 🔐 

Create a `.env` file with:

```
DATABASE_URL=
CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=
JWT_SECRET=
```

(Adjust based on your setup.)

---

## 📜 License

This project is for educational and portfolio purposes.
You may modify or adapt it for your own learning projects.

---

## ✨ Author

**Omobolaji Olanrewaju**
Creator & Developer of **BolajiVerse**

---

