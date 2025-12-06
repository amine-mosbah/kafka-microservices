# Kafka Microservices Lab - Complete Guide

## Architecture Overview

This project consists of three microservices:

- **Order Service** (Port 8081) - Produces events to Kafka, stores in PostgreSQL
- **Inventory Service** (Port 8082) - Consumes events, stores in MongoDB
- **Notification Service** (Port 8083) - Consumes events, stores in MariaDB

## Prerequisites

- Docker and Docker Compose installed
- Ports 8081, 8082, 8083, 5433, 27017, 3306, 9092 available
- Note: PostgreSQL uses port 5433 (not 5432) to avoid conflicts with local PostgreSQL

---

## Step-by-Step Execution

### Step 1: Start Infrastructure (Kafka + Databases)

Start Kafka, PostgreSQL, MongoDB, and MariaDB:

```bash
docker-compose -f docker-compose-infra.yml up -d
```

Verify all containers are running:

```bash
docker ps
```

You should see: kafka, postgres-order, mongodb-inventory, mariadb-notification

Wait 30 seconds for Kafka to fully initialize.

---

### Step 2: Build Docker Images for Services

Build all three microservices:

```bash
docker-compose build
```

This will:

- Build order-service image
- Build inventory-service image
- Build notification-service image

(Takes 2-5 minutes first time)

---

### Step 3: Start All Services

Start the three microservices:

```bash
docker-compose up -d
```

Check logs to ensure services started successfully:

```bash
docker-compose logs -f order-service
docker-compose logs -f inventory-service
docker-compose logs -f notification-service
```

Press Ctrl+C to stop following logs.

---

### Step 4: Test the System

Create an order:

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

You should get a response like:

```json
{
  "id": 1,
  "productName": "Laptop",
  "quantity": 2,
  "price": 999.99,
  "status": "CREATED",
  "customerEmail": "customer@example.com",
  "createdAt": "2025-12-06T..."
}
```

---

### Step 5: Verify Data in Databases

**Check PostgreSQL (Order Service):**

```bash
docker exec -it postgres-order psql -U postgres -d orderdb -c "SELECT * FROM orders;"
```

**Check MongoDB (Inventory Service):**

```bash
docker exec -it mongodb-inventory mongosh -u admin -p admin --authenticationDatabase admin
```

Then run:

```javascript
use inventorydb
db.inventory.find().pretty()
exit
```

**Check MariaDB (Notification Service):**

```bash
docker exec -it mariadb-notification mysql -u root -prootpassword -e "USE notificationdb; SELECT * FROM notifications;"
```

---

### Step 6: Create More Orders

Test with different products:

```bash
# Order 2
curl -X POST http://localhost:8081/api/orders \
  -H "Content-Type: application/json" \
  -d '{
    "productName": "Mouse",
    "quantity": 5,
    "price": 29.99,
    "customerEmail": "user@test.com"
  }'

# Order 3
curl -X POST http://localhost:8081/api/orders \
  -H "Content-Type: application/json" \
  -d '{
    "productName": "Keyboard",
    "quantity": 3,
    "price": 79.99,
    "customerEmail": "admin@test.com"
  }'
```

---

## Useful Commands

### View Logs

```bash
# All services
docker-compose logs -f

# Specific service
docker-compose logs -f order-service
docker-compose logs -f inventory-service
docker-compose logs -f notification-service
```

### Stop Everything

```bash
# Stop services
docker-compose down

# Stop infrastructure
docker-compose -f docker-compose-infra.yml down
```

### Stop and Remove All Data

```bash
docker-compose down -v
docker-compose -f docker-compose-infra.yml down -v
```

### Restart a Service

```bash
docker-compose restart order-service
docker-compose restart inventory-service
docker-compose restart notification-service
```

### Rebuild After Code Changes

```bash
# Rebuild specific service
docker-compose build order-service

# Rebuild and restart
docker-compose up -d --build order-service
```

---

## Troubleshooting

### Services won't start

Check if ports are available:

```bash
sudo lsof -i :8081
sudo lsof -i :8082
sudo lsof -i :8083
```

### Can't connect to Kafka

Wait longer for Kafka to initialize (can take 30-60 seconds):

```bash
docker-compose -f docker-compose-infra.yml logs kafka
```

### Database connection errors

Restart infrastructure:

```bash
docker-compose -f docker-compose-infra.yml restart
```

### View container status

```bash
docker ps -a
```

---

## Complete Cleanup

To remove everything and start fresh:

```bash
# Stop all containers
docker-compose down
docker-compose -f docker-compose-infra.yml down

# Remove volumes (data)
docker volume rm kafka-microservices_postgres-data
docker volume rm kafka-microservices_mongo-data
docker volume rm kafka-microservices_mariadb-data

# Remove images
docker rmi kafka-microservices-order-service
docker rmi kafka-microservices-inventory-service
docker rmi kafka-microservices-notification-service
```

---

## What's Happening Behind the Scenes

1. **Order Created** → Order Service saves to PostgreSQL
2. **Kafka Event Published** → Order Service sends event to `order-events` topic
3. **Inventory Service** → Consumes event, saves to MongoDB
4. **Notification Service** → Consumes event, saves to MariaDB

All three services work independently - if one fails, others continue working!
