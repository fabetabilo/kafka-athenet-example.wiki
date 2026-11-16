# Bienvenido a Kafka Athenet Example :)

Esta maqueta reproduce el flujo del marcador en vivo de Athenet para estudiar Kafka. El delegado asigna puntos en `web-org`, `ms-competitions` publica cada cambio en Kafka, `ms-statistics` lo consume y lo guarda en MongoDB, y `web-public` muestra el marcador en tiempo real por WebSocket.

Se construyó en 9 fases. Cada fase es un commit con su tag (`fase-1` a `fase-9`), y en cada una el proyecto se puede levantar y probar.

**Requisitos:** Git y Docker Desktop. Los puertos 5000, 5173, 8080 a 8083, 9092 a 9094, 5432 y 27017 deben estar libres.

## Cómo recorrer una fase

```bash
docker compose down -v          # parte limpio
git switch --detach fase-N      # el proyecto tal como quedó en esa fase
git diff fase-(N-1) fase-N      # qué cambió respecto de la fase anterior
docker compose up -d --build
```

Luego sigue la sección de la fase en `GUIA.md`. Cada componente tiene además su propio `GUIA.md` con las líneas clave explicadas.

Para volver a la versión final:

```bash
docker compose down -v
git switch main
```

## Fases

| Tag | Qué agrega | Conceptos de Kafka | Links |
|---|---|---|---|
| `fase-1` | Kafka, ZooKeeper y Kafka UI | Broker, listeners | [Cambios](https://github.com/fabetabilo/kafka-athenet-example/compare/3509a56...fase-1) · [Guía](https://github.com/fabetabilo/kafka-athenet-example/blob/fase-1/GUIA.md#fase-1-infraestructura-kafka) |
| `fase-2` | `ms-competitions` y PostgreSQL | Topic, partición, offset, clave, productor | [Cambios](https://github.com/fabetabilo/kafka-athenet-example/compare/fase-1...fase-2) · [Guía](https://github.com/fabetabilo/kafka-athenet-example/blob/fase-2/GUIA.md#fase-2-ms-competitions-y-postgresql) |
| `fase-3` | `web-org`, panel del delegado | Un clic, un evento | [Cambios](https://github.com/fabetabilo/kafka-athenet-example/compare/fase-2...fase-3) · [Guía](https://github.com/fabetabilo/kafka-athenet-example/blob/fase-3/GUIA.md#fase-3-web-org) |
| `fase-4` | `ms-statistics` y MongoDB | Consumidor, consumer group, marca, `earliest` | [Cambios](https://github.com/fabetabilo/kafka-athenet-example/compare/fase-3...fase-4) · [Guía](https://github.com/fabetabilo/kafka-athenet-example/blob/fase-4/GUIA.md#fase-4-ms-statistics-y-mongodb) |
| `fase-5` | STOMP y `web-public` | Desacople de punta a punta | [Cambios](https://github.com/fabetabilo/kafka-athenet-example/compare/fase-4...fase-5) · [Guía](https://github.com/fabetabilo/kafka-athenet-example/blob/fase-5/GUIA.md#fase-5-tiempo-real-con-stomp-y-web-public) |
| `fase-6` | Hilos configurables y grupo `auditoria` | Escalamiento, un consumidor por partición, varios grupos | [Cambios](https://github.com/fabetabilo/kafka-athenet-example/compare/fase-5...fase-6) · [Guía](https://github.com/fabetabilo/kafka-athenet-example/blob/fase-6/GUIA.md#fase-6-escalamiento) |
| `fase-7` | Reconexión de `web-public` | Consumer lag | [Cambios](https://github.com/fabetabilo/kafka-athenet-example/compare/fase-6...fase-7) · [Guía](https://github.com/fabetabilo/kafka-athenet-example/blob/fase-7/GUIA.md#fase-7-consumer-lag) |
| `fase-8` | Retención del topic `marcador` | Retención, releer, compactación | [Cambios](https://github.com/fabetabilo/kafka-athenet-example/compare/fase-7...fase-8) · [Guía](https://github.com/fabetabilo/kafka-athenet-example/blob/fase-8/GUIA.md#fase-8-retención) |
| `fase-9` | Cluster de 3 brokers | Replicación, líder, ISR, `acks=all` | [Cambios](https://github.com/fabetabilo/kafka-athenet-example/compare/fase-8...fase-9) · [Guía](https://github.com/fabetabilo/kafka-athenet-example/blob/fase-9/GUIA.md#fase-9-replicación) |

## Tener en cuenta

- **`git switch --detach` es para revisar.** Si quieres experimentar en una fase, crea una rama: `git switch -c prueba-fase-N`.
- **No te saltes `docker compose down -v` entre fases.** Sin él, PostgreSQL no vuelve a cargar los partidos programados y el topic conserva la configuración de la fase anterior.

## Interfaces

| Servicio | URL | Desde |
|---|---|---|
| Kafka UI | http://localhost:8080 | fase 1 |
| ms-competitions | http://localhost:8081/encuentros | fase 2 |
| web-org (delegado) | http://localhost:5000 | fase 3 |
| mongo-express | http://localhost:8083 | fase 4 |
| web-public (marcador) | http://localhost:5173 | fase 5 |