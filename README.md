# Kafka Microservices Lab

Complete implementation of a Service-Oriented Architecture using Apache Kafka, Spring Boot, and multiple database technologies.

## 🎯 Project Overview

This project demonstrates:

- **Event-driven microservices** architecture
- **Apache Kafka** for asynchronous communication
- **Multiple databases**: PostgreSQL, MongoDB, MariaDB
- **Docker** containerization
- **Advanced Kafka features**: partitioning, DLQ, error handling

## 🏗️ Architecture

```
┌─────────────────┐         ┌──────────────┐         ┌────────────────────┐
│  Order Service  │────────▶│    Kafka     │────────▶│ Inventory Service  │
│  (PostgreSQL)   │         │   (Topics)   │         │    (MongoDB)       │
└─────────────────┘         └──────────────┘         └────────────────────┘
    Port: 8081                     │                      Port: 8082
                                   │
                                   ▼
                          ┌────────────────────┐
                          │Notification Service│
                          │    (MariaDB)       │
                          └────────────────────┘
                              Port: 8083
```

## 🚀 Quick Start

### Prerequisites

- Java 17+
- Maven 3.8+
- Docker & Docker Compose
- cURL

### 1. Start Infrastructure

```bash
cd kafka-microservices
docker-compose -f docker-compose-infra.yml up -d
```

### 2. Build Services

```bash
chmod +x build-all.sh
./build-all.sh
```

### 3. Run Services (in 3 separate terminals)

```bash
# Terminal 1
cd order-service && mvn spring-boot:run

# Terminal 2
cd inventory-service && mvn spring-boot:run

# Terminal 3
cd notification-service && mvn spring-boot:run
```

### 4. Test the System

```bash
chmod +x test-orders.sh
./test-orders.sh
```

### 5. Verify Results

```bash
chmod +x verify-data.sh
./verify-data.sh
```

## 📊 Services

| Service              | Port | Database   | Purpose                          |
| -------------------- | ---- | ---------- | -------------------------------- |
| Order Service        | 8081 | PostgreSQL | Creates orders, publishes events |
| Inventory Service    | 8082 | MongoDB    | Reserves inventory               |
| Notification Service | 8083 | MariaDB    | Sends notifications              |
| Kafka UI             | 8080 | -          | Monitor Kafka topics             |

## 🧪 Testing

### Create an Order

```bash
curl -X POST http://localhost:8081/api/orders \
  -H "Content-Type: application/json" \
  -d '{
    "productName": "Laptop",
    "quantity": 2,
    "price": 999.99,
    "customerEmail": "customer@example.com"
  }'
```

### Check Health

```bash
chmod +x health-check.sh
./health-check.sh
```

### View Kafka Topics

Open http://localhost:8080 in your browser

## 📚 Key Features

### Part 1: Basic Producer-Consumer Pattern

- Kafka producer and consumer
- PostgreSQL and MongoDB integration
- Event-driven communication

### Part 2: Multiple Consumers

- Multiple services consuming same events
- Independent consumer groups
- MariaDB integration
- Parallel processing

### Part 3: Advanced Features

- **Partitioning**: Orders from same customer → same partition
- **Dead Letter Queue**: Failed messages → DLQ topic
- **Error Handling**: Automatic retry and DLQ routing
- **Health Checks**: Actuator endpoints
- **Monitoring**: Kafka UI

## 📖 Complete Documentation

See **[EXECUTION_GUIDE.md](EXECUTION_GUIDE.md)** for:

- Detailed step-by-step instructions
- Troubleshooting guide
- Testing checklist
- Learning objectives
- Architecture explanations

## 🛠️ Utilities

| Script            | Purpose                     |
| ----------------- | --------------------------- |
| `build-all.sh`    | Build all services          |
| `test-orders.sh`  | Create test orders          |
| `verify-data.sh`  | Check data in all databases |
| `health-check.sh` | Verify services health      |

## 🗄️ Database Access

### PostgreSQL (Orders)

```bash
docker exec -it postgres-order psql -U postgres -d orderdb
SELECT * FROM orders;
```

### MongoDB (Inventory)

```bash
docker exec -it mongodb-inventory mongosh -u admin -p admin
use inventorydb
db.inventory.find().pretty()
```

### MariaDB (Notifications)

```bash
docker exec -it mariadb-notification mysql -u notifuser -pnotifpass notificationdb
SELECT * FROM notifications;
```

## 🧹 Cleanup

```bash
# Stop all services (Ctrl+C in each terminal)

# Stop containers
docker-compose -f docker-compose-infra.yml down

# Remove volumes (deletes all data)
docker-compose -f docker-compose-infra.yml down -v
```

## 📝 Learning Objectives

✅ Service-Oriented Architecture (SOA)  
✅ Apache Kafka fundamentals  
✅ Event-driven microservices  
✅ Multiple database technologies  
✅ Docker containerization  
✅ Error handling and resilience  
✅ System monitoring

## 🔗 Links

- Order Service API: http://localhost:8081/api/orders
- Kafka UI: http://localhost:8080
- Health Endpoints:
  - http://localhost:8081/actuator/health
  - http://localhost:8082/actuator/health
  - http://localhost:8083/actuator/health

## 📄 License

This is an educational project for learning purposes.

---

**For complete instructions, see [EXECUTION_GUIDE.md](EXECUTION_GUIDE.md)**
