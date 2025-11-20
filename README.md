# Event Driven Microservices System

## Overview
Developed a producer consumer microservice system where the Order service publishes order events to Kafka and Stock and Email services consume them in separate consumer groups. System enforces strict partition ordering and supports parallel processing and scale. Integration tests and performance tests validate correctness and performance.
<img width="551" height="215" alt="EventDriven drawio" src="https://github.com/user-attachments/assets/5c5e53dc-6371-4815-93cb-a35aeca9c8d6" />


**Stack**  
Java 17, Spring Boot, Apache Kafka, JUnit, Testcontainers, JMeter, Micrometer, Docker Compose, Maven

## Repo layout
* order service  
* stock service  
* email service  
* common module for event models and utilities  
* load test folder with JMeter test plan



## Features
* Publish subscribe event flow using Kafka topics  
* Separate consumer groups for Stock and Email services enabling parallel processing  
* Idempotent consumer handling with retry and dead letter queue pattern  
* Integration tests validating schema payload ordering and delivery guarantees  
* Performance tests measuring latency throughput and consumer lag

## Quick setup for local testing

Prerequisites  
* Java 17 or above installed  
* Maven installed  
* Docker and Docker engine installed

Start all local dependencies (e.g., Kafka, databases) using Docker Compose:
```
docker compose up
```

### Build Services
Build all services using Maven:
```
mvn clean package
```


### Run Services Locally
Run each service using your IDE run configurations, or directly with the generated JAR files:
```
java -jar order-service/target/order-service.jar
java -jar stock-service/target/stock-service.jar
java -jar email-service/target/email-service.jar
```

Replace the JAR file names above with the actual artifact names generated for each module.
  
  ## Screenshots
<img width="1727" height="1047" alt="Screenshot 2025-11-20 200750" src="https://github.com/user-attachments/assets/aaddfcd2-4fa2-4a8c-a0ad-4963c4de48d7" />
  
<img width="1720" height="929" alt="Screenshot 2025-11-20 200943" src="https://github.com/user-attachments/assets/d6ee8421-60ed-43e8-8054-90f0e43c14a0" />

<img width="1728" height="1008" alt="Screenshot 2025-11-20 201024" src="https://github.com/user-attachments/assets/9da9e58e-1834-4a3b-8661-70ae94f0c7b9" />

<img width="1730" height="1042" alt="Screenshot 2025-11-20 201154" src="https://github.com/user-attachments/assets/6814a296-7c8a-4e69-9aad-b7947f8119dd" />


## Performance Test Plan

### API Load Testing

- Use JMeter for API load testing
- Virtual users: 500
- Ramp up: 20 seconds
- Duration: 5 minutes
- Endpoint: `POST /api/order` with representative payload
- Export raw sample latencies and compute the 95th percentile

### Kafka Throughput Test

- Produce a sustained stream of events
- Measure the number of events processed by consumers over a fixed window
- Compute throughput as: `processed_events / seconds_in_window`
- Monitor consumer group lag and verify stability over time

## Metrics Collection

- JMeter records request latencies and sample counts for percentile computation
- Micrometer exports Kafka producer and consumer metrics to Prometheus
- Grafana dashboards visualize consumer lag, throughput, and processing times
- Integration tests record per-event production-to-consumption time for summary statistics

## Contributing

- Fork the repository and open a pull request with your changes
- Add unit and integration tests for new behavior
- Update documentation and dashboards when introducing new metrics


