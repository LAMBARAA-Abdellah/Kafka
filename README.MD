# Spring Cloud Stream with Apache Kafka Demo

A professional demonstration of real-time data processing using **Spring Boot**, **Apache Kafka**, and **Spring Cloud Stream**.

---

## 👨‍💻 Author
**LAMBARAA Abdellah**  
*Master BDCC - ENSET*  
*Systèmes Distribués et DevOps*

---

## 🚀 Project Overview
This project illustrates the integration of Apache Kafka within a Spring Boot ecosystem using the Spring Cloud Stream abstraction. It covers both standard message processing (Kafka Binder) and functional stream processing (Kafka Streams).

### Key Features
- 📨 **Real-time Event Streaming**: Decoupled communication using Kafka topics.
- ⚙️ **Kafka Streams API**: Functional data processing (filter, map, aggregate) for real-time analytics.
- 🛠️ **Custom SerDes**: Specialized serialization and deserialization for complex object transfers.
- 🌐 **REST Integration**: Trigger events manually via RESTful endpoints.
- 📦 **Docker Support**: Containerized Kafka and Zookeeper environment.

---

## 🛠️ Tech Stack
- **Framework**: Spring Boot 2.7.7
- **Middleware**: Apache Kafka
- **Abstraction**: Spring Cloud Stream (Kafka Binder & Kafka Streams)
- **Language**: Java 11
- **Build Tool**: Maven
- **Utilities**: Project Lombok

---

## 🏗️ Project Structure
- `src/main/java`:
  - `entities`: Data models (e.g., `PageEvent`).
  - `service`: Core business logic and stream processors.
  - `web`: REST Controllers for event interaction.
  - `serializers`: Custom Kafka Serializers/Deserializers.
- `src/main/resources`:
  - `application.yml`: Kafka and Stream configurations.
- `docker-compose.yml`: Infrastructure setup (Kafka/Zookeeper).

---

## 🚥 How to Run

### 1. Start Infrastructure
Ensure you have Docker installed, then run:
```bash
docker-compose up -d
```

### 2. Build the Project
```bash
./mvnw clean install
```

### 3. Run the Application
```bash
./mvnw spring-boot:run
```

---

## 📝 Endpoints
- **GET** `/publish/{topic}/{name}`: Manually produce a message to a specific topic.

---

> [!NOTE]
> This project was developed as part of the Master BDCC program at ENSET.
