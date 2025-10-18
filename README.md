# Bus Stop Kafka Demo

A practical Kafka demonstration solving a real-world problem: coordinating parent pickups at bus stops.

## Problem Statement

Companies mandate return-to-office. Parents face coordination challenges when meetings run over and they can't pick up their kids at the bus stop. This project demonstrates how Kafka provides a reliable messaging system for neighborhood coordination.

## Prerequisites

- Docker (to run Kafka)
- Python 3.x
- Homebrew (for macOS users, to install librdkafka)

## Quick Start

### 1. Clone and Navigate

```bash
git clone https://github.com/sprider/bus-stop-kafka.git
cd bus-stop-kafka
```

### 2. Set Up Virtual Environment

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies

```bash
# Install librdkafka (required C library)
brew install librdkafka

# Install Python packages
pip install --upgrade pip
pip install confluent-kafka
```

### 4. Start Kafka

```bash
docker-compose up -d
sleep 30  # Wait for Kafka to initialize
```

### 5. Run the Demo

**Terminal 1 - Start Consumer (Neighbor waiting for alerts):**
```bash
python consumer.py
```

**Terminal 2 - Send Alert (Parent running late):**
```bash
python producer.py
```

## Project Structure

```
bus-stop-kafka/
├── docker-compose.yml  # Kafka setup
├── producer.py         # Send alerts
├── consumer.py         # Receive alerts
├── .gitignore          # Git ignore file
└── README.md           # Project documentation
```

## What You'll Learn

- Kafka fundamentals (topics, producers, consumers)
- Event-driven architecture
- Message persistence and reliability
- Consumer groups and load balancing
- Decoupled microservices communication

## Key Concepts Demonstrated

### Topics
Message categories (e.g., `bus-stop-alerts`)

### Producers
Services that send messages to Kafka topics

### Consumers
Services that read messages from Kafka topics

### Consumer Groups
Multiple consumers sharing message processing load

## Try These Experiments

### Message Persistence
1. Start consumer, then stop it (Ctrl+C)
2. Send 3 alerts using producer
3. Restart consumer - it will receive all missed messages!

### Load Balancing
1. Open 3 terminals
2. Run consumer in each terminal
3. Send multiple alerts from a 4th terminal
4. Watch how messages are distributed across consumers

## Cleanup

Stop Kafka:
```bash
docker-compose down
```

Remove volumes:
```bash
docker-compose down -v
```

Deactivate virtual environment:
```bash
deactivate
```

## Resources

- [Apache Kafka Documentation](https://kafka.apache.org/documentation/)
- [Confluent Python Client](https://docs.confluent.io/kafka-clients/python/current/overview.html)
- [Full Tutorial Blog Post](https://github.com/sprider/bus-stop-kafka)

## License

MIT
