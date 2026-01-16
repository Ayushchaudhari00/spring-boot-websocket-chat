# Spring Boot WebSocket Chat Application

A basic real-time chat application built to learn WebSocket-based communication.

This project demonstrates how real-time messaging works using Spring Boot on the backend and React on the frontend.

---

## Tech Stack

### Backend
- Java
- Spring Boot
- WebSocket
- STOMP
- SockJS

### Frontend
- React
- Material UI (MUI)
- SockJS Client
- STOMP (react-stomp)

---

## Features

- Real-time messaging using WebSockets
- Multiple users (tested using multiple browser tabs)
- Simple and clean chat UI
- Message timestamps
- Backend–frontend real-time communication

---
## Project Structure
```
spring-boot-websocket-chat/
├── backend/ # Spring Boot backend
│ ├── src/
│ ├── pom.xml
│ └── target/ # ignored by git
│
├── frontend/ # React frontend
│ ├── src/
│ ├── package.json
│ └── node_modules/ # ignored by git
│
└── README.md
```

---

## How to Run the Project

### Prerequisites
- Java 17+
- Maven
- Node.js & npm

---

### Run Backend (Spring Boot)

```bash
cd backend
mvn spring-boot:run


