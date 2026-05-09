# Hola Mundo Kafka con Docker Compose

## Integrantes
- Tu nombre

## Tecnologías usadas
- Apache Kafka
- Docker Compose
- Zookeeper

## Ejecución

### 1. Levantar los servicios
```bash
docker compose up -d
```

### 2. Crear tópico
```bash
docker exec -it kafka kafka-topics --create --topic hola-mundo --bootstrap-server localhost:9092 --partitions 1 --replication-factor 1
```

### 3. Enviar mensaje (Productor)
```bash
docker exec -it kafka kafka-console-producer --topic hola-mundo --bootstrap-server localhost:9092
```
*Escribe tu mensaje (ej. "Hola Mundo Kafka") y presiona Enter.*

### 4. Consumir mensaje (Consumidor)
```bash
docker exec -it kafka kafka-console-consumer --topic hola-mundo --from-beginning --bootstrap-server localhost:9092
```

## Resultado esperado
Deberías ver el mensaje que enviaste en la terminal del consumidor.

---

## Links de Docker Hub
- [Kafka - Confluentinc](https://hub.docker.com/r/confluentinc/cp-kafka)
- [Zookeeper - Confluentinc](https://hub.docker.com/r/confluentinc/cp-zookeeper)
