# 🚀 RESTful API in Rust with Axum

[![Rust](https://img.shields.io/badge/Rust-🦀-orange?style=for-the-badge)](https://www.rust-lang.org/) [![Axum](https://img.shields.io/badge/Axum-Framework-blueviolet?style=for-the-badge)](https://github.com/tokio-rs/axum) [![License](https://img.shields.io/badge/license-MIT-green?style=for-the-badge)](LICENSE)

---

## 📝 Overview

A modern, blazing-fast, and beginner-friendly RESTful API built with [Rust](https://www.rust-lang.org/) and the [Axum](https://github.com/tokio-rs/axum) web framework. This project demonstrates a simple **CRUD** (Create, Read, Update, Delete) API for managing Todo items, using an in-memory database and following best practices for API design.

---

## ✨ Features

- ⚡ **Ultra-fast**: Powered by Rust and Tokio async runtime
- 🦀 **Modern Rust**: Uses 2021 edition, async/await, and popular crates
- 🔒 **CORS enabled**: Ready for frontend integration
- 📦 **In-memory DB**: No setup required, perfect for learning and prototyping
- 🧪 **Postman Collection**: Provided for easy API testing
- 📚 **Well-structured**: Modular codebase for easy extension

---

## 📂 Project Structure

```
├── src/
│   ├── handler.rs      # Route handlers (CRUD logic)
│   ├── main.rs         # App entrypoint
│   ├── model.rs        # Data models & DB
│   ├── response.rs     # API response structs
│   └── route.rs        # Route definitions
├── Cargo.toml          # Rust dependencies
├── Makefile            # Common dev commands
├── Todo.postman_collection.json # Postman API tests
└── README.md           # This file
```

---

## 🚦 Quick Start

### 1. Prerequisites

- [Rust](https://www.rust-lang.org/tools/install) (stable)

### 2. Clone & Run

```bash
git clone https://github.com/Sillar-codes/todolist-axum.git
cd todolist-axum
cargo run
```

The server will start at [http://localhost:8000](http://localhost:8000)

### 3. Test the API

- Import `Todo.postman_collection.json` into [Postman](https://www.postman.com/) and try the endpoints!

---

## 🛠️ API Endpoints

| Method | Endpoint             | Description       |
| ------ | -------------------- | ----------------- |
| GET    | `/api/healthchecker` | Health check      |
| GET    | `/api/todos`         | List all todos    |
| POST   | `/api/todos`         | Create a new todo |
| GET    | `/api/todos/:id`     | Get a todo by ID  |
| PATCH  | `/api/todos/:id`     | Update a todo     |
| DELETE | `/api/todos/:id`     | Delete a todo     |

---

## 🧩 Example Todo Object

```json
{
  "title": "Learn Rust",
  "content": "Build a CRUD API with Axum"
}
```

---

## 🏗️ Development

- **Hot reload:**
  ```bash
  cargo install cargo-watch
  make start-server
  ```
- **Add dependencies:**
  ```bash
  make install-packages
  ```

---

## 📚 Resources

- [Axum Documentation](https://docs.rs/axum)
- [Tokio Async Runtime](https://tokio.rs/)
- [Rust Book](https://doc.rust-lang.org/book/)
- [Original Tutorial](https://codevoweb.com/create-a-simple-api-in-rust-using-the-axum-framework/)

---

## 📝 License

MIT
