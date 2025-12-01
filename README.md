# Sensor Project

Welcome to the Sensor Project! This repository contains the source code for a comprehensive sensor application, featuring a robust backend and a modern frontend.

## Project Overview

The project is designed as a monorepo containing two main applications:

### 1. Backend API ([Back](./Back/README.md))

Built with **Node.js** and **Express**, utilizing **TypeScript** for type safety. It follows **Clean Architecture** principles to ensure separation of concerns and maintainability.

**Key Technologies:**

- **Runtime**: Node.js
- **Framework**: Express
- **Language**: TypeScript
- **Database**: PostgreSQL with TypeORM
- **Documentation**: Swagger
- **Testing**: Jest

### 2. Frontend Application ([Front](./Front/README.md))

A responsive web application built with **Angular**, designed to interact with the backend API.

**Key Technologies:**

- **Framework**: Angular
- **Styling**: Tailwind CSS
- **State/Async**: RxJS
- **Testing**: Jest

## Project Structure

```
.
├── Back/                 # Backend Application
│   ├── src/
│   │   ├── application/  # Business logic and services
│   │   ├── domain/       # Entities and repository interfaces
│   │   ├── infrastructure/ # External adapters, HTTP, persistence
│   │   └── shared/       # Shared utilities
│   └── ...
├── Front/                # Frontend Application
│   ├── src/
│   │   ├── app/          # Angular components and modules
│   │   └── ...
│   └── ...
├── LICENSE               # MIT License
└── README.md             # This file
```

## 🔗 Repositories

| Repository | Description | Link                                                         |
| ---------- | ----------- | ------------------------------------------------------------ |
| Front      | Front       | [Repo Link](https://github.com/luismab95/sensor-front.git)   |
| Backend    | Backend     | [Repo Link](https://github.com/luismab95/sensor-backend.git) |

## 📖 Getting Started

1. Clone the required repositories following the list above.
2. Follow each repository's setup instructions.

## License

This project is licensed under the MIT License - see the [LICENSE](./LICENSE) file for details.
