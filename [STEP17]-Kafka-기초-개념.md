# 📄 Kafka 기초 개념 및 보고서

## 🧭 개요
Kafka는 **LinkedIn이 개발하고 Apache Software Foundation이 관리하는 분산 메시지 스트리밍 플랫폼**입니다.  
대용량의 데이터를 빠르고 안정적으로 처리하고, 여러 시스템 간 **비동기 이벤트 기반 통신**을 가능하게 합니다.

---

## 🧱 Kafka 핵심 구성 요소

| 구성 요소 | 설명 |
|----------|------|
| **Producer** | 데이터를 Kafka로 전송하는 주체 (예: 주문 생성 이벤트 발행) |
| **Consumer** | Kafka에서 데이터를 읽는 주체 (예: 결제 처리 시스템) |
| **Broker** | Kafka 서버. Topic과 Partition을 관리 |
| **Topic** | 메시지의 분류 단위. 메시지는 Topic에 발행됨 |
| **Partition** | Topic의 물리적 분할. 병렬 처리와 순서 보장을 위해 사용 |
| **Consumer Group** | 여러 Consumer가 협력하여 메시지를 처리하는 단위 |

---

## 🔄 Kafka 메시지 흐름

1. **Producer가 Topic에 메시지 발행**
2. Kafka Broker는 메시지를 적절한 Partition에 저장
3. **Consumer는 Partition으로부터 메시지를 Pull 방식으로 가져감**
4. Consumer는 처리 후 **Offset(읽은 위치)**을 저장함

---

## ⚙️ Kafka Consumer 주요 설정

Kafka Consumer의 성능과 안정성에 영향을 주는 주요 설정 항목입니다.

| 설정 항목 | 설명 |
|-----------|------|
| `max.poll.records` | 한 번의 `poll()` 호출로 가져올 최대 레코드 수 <br>➡️ 값을 줄이면 처리 지연 감소, 값을 높이면 처리량 증가 |
| `fetch.min.bytes` | 최소 이만큼 데이터를 받아야 fetch 응답 전송 <br>➡️ 네트워크 비용 최적화 |
| `fetch.max.wait.ms` | 데이터를 못 모아도 이 시간 지나면 fetch 응답 <br>➡️ `fetch.min.bytes`와 함께 사용됨 |
| `session.timeout.ms` | 이 시간 동안 heartbeat가 없으면 group에서 제거됨 <br>➡️ 기본 10초, `heartbeat.interval.ms`보다 커야 함 |
| `heartbeat.interval.ms` | coordinator에게 heartbeat 전송 주기 <br>➡️ 세션 유지 목적 |
| `max.poll.interval.ms` | `poll()` 호출 간 최대 간격 <br>➡️ 초과 시 리밸런싱 발생. 병목 있는 처리 시 이 값을 늘려야 함 |

---

### ✅ Ack Mode 설정 (Spring Kafka)

```yaml
spring:
  kafka:
    listener:
      ack-mode: manual
```

- `ack-mode: manual`  
  ➤ 메시지 처리가 완료된 후 **`Acknowledgment.acknowledge()`** 호출 시 오프셋 커밋  
  ➤ 실패 시 재시도 또는 DLQ로 이동 처리 가능

---

### 📝 설정 요약 팁

- `max.poll.records`, `max.poll.interval.ms`: 처리량과 리밸런싱 민감도 조절
- `session.timeout.ms`, `heartbeat.interval.ms`: Consumer Group 안정성 조절
- `ack-mode: manual`: 오프셋 커밋 제어 → 재시도/보상 처리에 유리

---

## 🚨 Kafka 메시지 처리 시 고려사항

### ✅ 수동 커밋 (Manual Ack)

- Spring Kafka에서 `ack()` 호출해야 **정상 처리로 간주**
- 호출하지 않으면 **오프셋 커밋되지 않아 재처리됨**

### ✅ DLQ 적용 (Dead Letter Queue)

- 설정한 재시도 횟수 초과 시 메시지를 별도 DLQ Topic에 저장
- 운영자가 수동 보상 처리 가능

### ✅ Batch 처리

- 여러 메시지를 한 번에 처리하여 **성능 향상** 가능
- 예시:
  ```java
  @KafkaListener(topics = "order-topic", containerFactory = "kafkaListenerContainerFactory")
  ```

---

## Kafka (Zookeeper 기반 vs KRaft 모드)

Kafka는 2.8.0부터 Zookeeper 없이 동작 가능한 **KRaft 모드(Kafka Raft Metadata Mode)**를 도입했습니다.  
Kafka 3.3부터 안정화되었으며, 3.5 이상에서는 **Zookeeper 제거가 권장**됩니다.

### ✅ 구성 방식 비교

| 항목 | Zookeeper 기반 Kafka | KRaft 기반 Kafka (Bitnami 3.6+) |
|------|----------------------|--------------------------------|
| 메타데이터 관리 | 외부 Zookeeper 사용 | Kafka 내부 Raft 기반 |
| 설정 복잡도 | Kafka + ZK 구성 필요 | 단일 Kafka로 구성 단순화 |
| 운영 난이도 | ZK 유지보수 필요 | Kafka 단독 운영 |
| 컨트롤러 구조 | ZK가 브로커 선출 | Kafka 내 브로커가 역할 수행 |
| 포트 구성 | Kafka: 9092, ZK: 2181 | Kafka: 9092, Controller: 9093 등 |
| 시작 버전 | Kafka 0.x ~ 3.5 | Kafka 2.8+ (3.3~ 실사용 권장) |
| Bitnami 3.6 | ❌ Zookeeper 필요 | ✅ KRaft 모드 지원 |
| 고가용성 | ZK ensemble 구성 필요 | 브로커 간 Raft 기반 합의 |

---

### 🛠 Docker 설정 예시

#### 🔁 Zookeeper 기반 Kafka
```yaml
services:
  zookeeper:
    image: bitnami/zookeeper:3.8
    ports:
      - "2181:2181"

  kafka:
    image: bitnami/kafka:2.8
    environment:
      KAFKA_CFG_ZOOKEEPER_CONNECT: zookeeper:2181
      KAFKA_CFG_ADVERTISED_LISTENERS: PLAINTEXT://localhost:9092
```

#### ✅ KRaft 모드 Kafka (Bitnami Kafka 3.6+)
```yaml
services:
  kafka:
    image: bitnami/kafka:3.6
    ports:
      - "9092:9092"
    environment:
      KAFKA_KRAFT_CLUSTER_ID: "kraft-cluster-id"
      KAFKA_CFG_NODE_ID: 1
      KAFKA_CFG_PROCESS_ROLES: "broker,controller"
      KAFKA_CFG_CONTROLLER_LISTENER_NAMES: "CONTROLLER"
      KAFKA_CFG_LISTENERS: "PLAINTEXT://:9092,CONTROLLER://:9093"
      KAFKA_CFG_ADVERTISED_LISTENERS: "PLAINTEXT://localhost:9092"
```

---

### 📌 참고 사항

- Kafka 3.6+부터는 **KRaft 모드 사용 권장**
- 프로덕션에서는 KRaft 컨트롤러 브로커를 **3개 이상 구성 권장**
- Zookeeper 기반 클러스터는 향후 **deprecated 예정**

---

## 🧪 테스트 및 개발 팁

### ✅ Embedded Kafka

- 단위 또는 통합 테스트에서 Kafka를 메모리로 띄움

```java
@EmbeddedKafka(partitions = 1, topics = {"order-topic"})
```

### ✅ KafkaTemplate

- Kafka 메시지를 직접 전송하는 유틸

```java
kafkaTemplate.send("order-topic", "주문 메시지");
```


