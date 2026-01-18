# Docker Infrastructure Repository

This repository hosts Docker Compose configurations for running essential infrastructure services locally. It provides ready-to-use setups for **Apache Kafka** and **PostgreSQL**.

## 📂 Project Structure

- **[`kafka-docker/`](./kafka-docker)**: Contains the setup for a single-node Kafka cluster with Zookeeper and Kafka UI.
- **[`postgresql/`](./postgresql)**: Contains the setup for a PostgreSQL database instance.

## 🚀 Services Overview & Usage

### 1. Apache Kafka

A distributed event streaming platform, configured with Zookeeper for coordination and Kafka UI for easy management.

- **Stack**:
  - **Kafka** (`confluentinc/cp-kafka:7.5.0`)
  - **Zookeeper** (`confluentinc/cp-zookeeper:7.5.0`)
  - **Kafka UI** (`provectuslabs/kafka-ui:latest`)
- **Key Ports**:
  - `9092`: Kafka Broker (External/Host access)
  - `2181`: Zookeeper Client
  - `8080`: Kafka UI (Web Interface)

#### How to Run
```bash
cd kafka-docker
docker-compose up -d
```
Access Kafka UI at [http://localhost:8080](http://localhost:8080).

---

### 2. PostgreSQL

An advanced open-source relational database.

- **Stack**:
  - **PostgreSQL** (`postgres:17.2`)
- **Key Ports**:
  - `5433`: Database Port (Mapped to host, internal container port is `5432`)
- **Credentials**:
  - **User**: `postgres`
  - **Password**: `postgres123`
  - **Database**: `postgre`

#### How to Run
```bash
cd postgresql
docker-compose up -d
```
Connection URL: `postgres://postgres:postgres123@localhost:5433/postgre`

## 🛠 Prerequisites

- [Docker](https://docs.docker.com/get-docker/)
- [Docker Compose](https://docs.docker.com/compose/install/)

## 📝 Notes
- Ensure the required ports (`9092`, `2181`, `8080`, `5433`) are free on your host machine before starting the services.
- Data persistence is configured in the respective `docker-compose.yml` files. Check the `volumes` section therein for details on where data is stored.
