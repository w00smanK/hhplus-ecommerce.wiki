# 📘 Kafka 기반 선착순 쿠폰 발급 시스템 설계 및 구현

## 🧩 개요

이 시스템은 대규모 트래픽 상황에서도 안정적으로 선착순 쿠폰을 발급하기 위해  
**Redis를 통한 쿠폰 관리 + Kafka 메시지 비동기 처리 구조**로 설계되었습니다.

---

## 🎯 목표

- 쿠폰 발급 요청 시 Kafka를 통해 비동기 처리
- Redis의 ZSet을 이용해 선착순 발급 및 재고 소진 처리
- DB는 Kafka Consumer에서만 접근 (발급 결과 저장)
- 과도한 트래픽에도 확장성과 안정성 확보

---

## 🛠️ 시스템 아키텍처

```
[Client] → [API 요청 (/coupon/issue/request)] 
         → [CouponService] → [Kafka 발행] 
         → [Kafka Consumer] → [Redis 수량 차감] → [DB 저장]
```

---

## 📝 핵심 기능

### 1. 쿠폰 발급 요청 API

- **엔드포인트**: `POST /coupon/issue/request`
- **역할**: 발급 요청을 Kafka로 발행

```java
@PostMapping("/issue/request")
public ResponseEntity<Void> requestCouponIssue(@RequestBody CouponCommand.Issue command) {
    couponService.requestIssueCoupon(command);
    return ResponseEntity.ok().build();
}
```

### 2. Kafka 발행기

```java
@Component
@RequiredArgsConstructor
public class CouponKafkaEventPublisher {
    private final KafkaTemplate<String, Object> kafkaTemplate;

    public void publish(CouponEvent.IssueCoupon event) {
        kafkaTemplate.send("coupon.v1.issue", String.valueOf(event.issuedCouponId()), event);
    }
}
```

---

### 3. Redis를 통한 선착순 발급 처리

```java
@Override
public boolean issueCoupon(Long userId, Long couponId) {
    String couponKey = getCouponKey(couponId);
    String issuedKey = getIssuedKey(couponId, userId);

    if (Boolean.TRUE.equals(redisTemplate.hasKey(issuedKey))) return false;

    Set<TypedTuple<String>> popped = redisTemplate.opsForZSet().popMin(couponKey, 1);
    if (popped == null || popped.isEmpty()) return false;

    return Boolean.TRUE.equals(redisTemplate.opsForValue().setIfAbsent(issuedKey, "1"));
}
```

---

### 4. Kafka Consumer – 실제 발급 처리

```java
@KafkaListener(topics = "coupon.v1.issue", groupId = "coupon-group")
public void consume(CouponEvent.IssueCoupon event) {
    if (couponApplyRepository.issueCoupon(event.userId(), event.couponId())) {
        issuedCouponRepository.save(new IssuedCoupon(event.userId(), event.couponId()));

        ack.acknowledge();
    } else {
        log.warn("쿠폰 발급 실패 - userId: {}", event.userId());
    }
}
```

---

## 🧪 통합 테스트

Kafka 메시지 송수신을 테스트하기 위한 `@EmbeddedKafka` 기반 테스트 구성.

```java
@EmbeddedKafka(partitions = 1, topics = "coupon.v1.issue")
@SpringBootTest
class CouponKafkaIntegrationTest {

    @Autowired
    KafkaTemplate<String, Object> kafkaTemplate;

    @Test
    void issue_request_test() {
        kafkaTemplate.send("coupon.v1.issue", "100", new CouponEvent.IssueCoupon(1L, 1L, 100L));
    }
}
```
---

## 🔄 비교: 기존 방식 vs 개선 방식

![image](https://github.com/user-attachments/assets/7a464ab9-889c-409c-853b-a197c8cab61d)

| 항목 | 기존 (Redis 단독 처리) | 개선 (Kafka 메시지 처리) |
|------|-------------------------|----------------------------|
| 사용자 요청 처리 | Redis에서 직접 발급 처리 | Kafka에 발급 요청 메시지 발행 |
| 동시성 처리 | Redis 단일 스레드 | Kafka + Redis 조합 |
| 구조 확장성 | 낮음 | 높음 (비동기 처리 및 분산 가능) |
| 장애 대응 | 복구 로직 직접 구현 필요 | Kafka 재시도 / DLQ 확장 가능 |
| 테스트 구성 | Redis 단위 테스트 | Kafka 통합 테스트 가능 |

![image](https://github.com/user-attachments/assets/feb1ea6f-aa3f-426e-bb22-ef18ff5e0bb2)


---


---

## ✅ 정리

| 구성 요소 | 역할 |
|-----------|------|
| API | Kafka 발급 이벤트 발행 |
| Kafka Producer | 쿠폰 발급 요청 전송 |
| Kafka Consumer | Redis 수량 차감 및 DB 저장 |
| Redis ZSet | 선착순 재고 관리 |
| DB | 발급 결과 영속화 |

---

## 🛑 제외된 항목

- DLQ / Retry 처리
- Kafka 메시지 재처리
- Kafka 메시지 복제 및 트레이싱

---


## 🔄 개선 사항

**Redis → Kafka로 전환**

- **기존**: Redis 기반 시스템  
- **개선**: Kafka 분산 메시징 시스템 도입

---

## ✅ 장점

### 📈 확장성 향상

- 높은 처리량과 수평 확장 가능  
- 서비스 규모 증가에도 안정적 처리 가능  

### ⚡ 실시간 처리

- 발급 대기 유저를 실시간으로 처리  
- 사용자 대기 시간 단축  

---

## ⚠️ 현재 문제점

### 🛠 Kafka 설정 최적화 필요

- 파티션: **1개** → 성능 제한  
- 복제본: **1개** → 장애 시 데이터 손실 위험  

### ❗ 메시지 처리 안정성 부족

- **DLQ(Dead Letter Queue)** 미구현 → 실패한 메시지 처리 불가  
- **Retry 로직 부재** → 일시적 오류 시 메시지 손실  
- **메시지 재처리 메커니즘 없음** → 처리 실패 시 복구 불가능  


## 📎 관련 설정

```yaml
spring:
  kafka:
    bootstrap-servers: localhost:9092
    consumer:
      group-id: coupon-group
      auto-offset-reset: earliest
      properties:
        spring.json.trusted.packages: "*"
    producer:
      key-serializer: org.apache.kafka.common.serialization.StringSerializer
      value-serializer: org.springframework.kafka.support.serializer.JsonSerializer
```