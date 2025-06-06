# Redis 캐시 장애 시나리오 기반 장애 대응 보고서

---

## 개요

### 목적
Redis 캐시 장애 발생 시 예상되는 시나리오 분석과 사전 대응 체계를 구축하여 서비스 연속성을 보장합니다.

### 핵심 발견사항
현재 시스템에서 Redis는 상품 랭킹 캐시( `popular-products`) 및 일반 데이터 캐시에 사용되고 있으며, Redis 장애 시 모든 요청이 MySQL DB로 직접 조회되어 **DB 커넥션 풀 고갈 및 전체 서비스 장애**가 예상됩니다.

### 예상 비즈니스 임팩트
- **상품 조회 지연**: 캐시 미스로 인한 응답 시간 10배 증가 (25ms → 250ms+)
- **시스템 과부하**: DB 부하 급증으로 전체 서비스 불안정
- **고객 이탈**: 페이지 로딩 지연으로 인한 구매 전환율 감소 (응답 시간 1초당 7% 감소)

---

## 현재 Redis 캐시 아키텍처 분석

### 캐시 적용 현황
```java
// 현재 캐시 타입
public static final String PRODUCT = "product";
public static final String RANK_PRODUCT = "popular-products";
```

### 캐시 설정
- **TTL**: 1일 (86400초)
- **직렬화**: GenericJackson2JsonRedisSerializer
- **연결 풀**: 기본 설정 (50개 연결)
- **Fallback 메커니즘**: **없음** ❌

### 캐시 적용 지점
1. **상품 랭킹 조회** (`@Cacheable`)
   - 캐시 키: `date:{날짜}:limit:{개수}`
   - TTL: 1일
   
2. **인기 상품 목록** (`RankFacade`)
   - Redis에서 상품 ID 목록 조회
   - DB에서 상품 상세 정보 조회

---

## Redis 장애 시나리오 분석

### 시나리오 1: Redis 서버 완전 중단 (P0 장애)

#### 장애 발생 조건
- Redis 서버 프로세스 중단
- Redis 서버 메모리 부족으로 OOM Kill
- 네트워크 분할로 인한 Redis 접근 불가

#### 예상 장애 전파 과정
```
1. Redis 연결 실패 (Connection refused)
   ↓
2. 캐시 조회 실패 → DB 직접 조회로 Fallback
   ↓  
3. 모든 상품 조회 요청이 MySQL DB로 집중
   ↓
4. DB 커넥션 풀 고갈 (20개 연결 → 100% 사용)
   ↓
5. 새로운 요청 대기 큐 적재 (10초 타임아웃)
   ↓
6. 전체 서비스 응답 불가 상태
```

#### 예상 성능 영향
- **상품 랭킹 조회**: 25ms → 2,000ms (80배 증가)
- **DB 연결 사용률**: 20% → 100% (5배 증가)
- **에러율**: 0% → 80% (신규 요청 대부분 실패)

---

### 시나리오 2: Redis 연결 타임아웃 (P1 장애)

#### 장애 발생 조건
- Redis 서버 부하로 인한 응답 지연
- 네트워크 지연으로 연결 타임아웃 발생
- Redis 메모리 스와핑으로 인한 성능 저하

#### 예상 장애 증상
```java
// RedisCacheTemplate.java에서 발생할 예외
try {
    Object value = redisObjectTemplate.opsForValue().get(cacheKey);
    // 타임아웃 발생 시 예외 throw
} catch (Exception e) {
    log.error("캐시 조회 실패 - 타입: {}, 키: {}, 오류: {}", cacheType, key, e.getMessage());
    return Optional.empty(); // 빈 결과 반환 → DB 조회
}
```

#### 성능 저하 과정
1. Redis 응답 지연 (5초+ 타임아웃)
2. 캐시 조회 실패로 DB 조회 증가
3. DB 부하 점진적 증가
4. 전체 시스템 응답 속도 저하

---

### 시나리오 3: Redis 메모리 부족 (P1 장애)

#### 장애 발생 조건
- Redis 메모리 사용률 100% 도달
- 새로운 캐시 데이터 저장 실패
- 기존 캐시 데이터 무작위 삭제 (eviction)

#### 장애 증상
- 캐시 히트율 급격한 감소 (100% → 20%)
- 상품 랭킹 캐시 누락으로 DB 조회 증가
- 랜덤한 캐시 실패로 예측 불가능한 성능 저하

---

## 장애 감지 방법

### 모니터링 지표

#### Redis 모니터링
```yaml
# 주요 모니터링 메트릭
redis_connected_clients:        # 연결된 클라이언트 수
redis_memory_usage_bytes:       # 메모리 사용량
redis_commands_processed_total: # 처리된 명령어 수
redis_keyspace_hits_total:      # 캐시 히트 수
redis_keyspace_misses_total:    # 캐시 미스 수
redis_connected_clients_max:    # 최대 연결 수
```

#### 애플리케이션 모니터링
```yaml
# Spring Boot Actuator 메트릭
cache.gets{cache="best-products", result="hit"}     # 캐시 히트
cache.gets{cache="best-products", result="miss"}    # 캐시 미스
cache.puts{cache="best-products"}                   # 캐시 저장
cache.evictions{cache="best-products"}              # 캐시 제거
```

### 알림 임계치

| 지표 | Warning | Critical | 대응 시간 |
|------|---------|----------|-----------|
| Redis 연결 실패율 | > 5% | > 20% | 5분/즉시 |
| 캐시 히트율 | < 80% | < 50% | 10분/5분 |
| Redis 메모리 사용률 | > 80% | > 95% | 15분/5분 |
| 상품 조회 응답 시간 | > 500ms | > 2s | 10분/즉시 |
| DB 커넥션 사용률 | > 80% | > 95% | 5분/즉시 |

---

## 장애 대응 계획

### 즉시 대응 

#### 1. Redis 장애 확인
```bash
# Redis 서버 상태 확인
redis-cli ping
systemctl status redis

# Redis 로그 확인
tail -f /var/log/redis/redis-server.log

# 메모리 사용량 확인
redis-cli info memory
```

#### 2. 애플리케이션 대응
```java
// 긴급 Circuit Breaker 패턴 적용 (수동)
@Component
public class EmergencyFallback {
    
    @Value("${emergency.redis.disabled:false}")
    private boolean redisDisabled;
    
    public <T> Optional<T> safeRedisGet(String key, Class<T> clazz) {
        if (redisDisabled) {
            return Optional.empty(); // Redis 비활성화 시 즉시 DB 조회
        }
        return redisCacheTemplate.get(key, clazz);
    }
}
```

#### 3. DB 부하 완화
```yaml
# 긴급 DB 설정 변경
spring:
  datasource:
    hikari:
      maximum-pool-size: 50  # 20 → 50으로 증가
      connection-timeout: 5000  # 10s → 5s로 단축
      leak-detection-threshold: 10000  # 연결 누수 감지
```

### 단기 대응 
#### 1. Redis 서버 복구
```bash
# Redis 재시작
systemctl restart redis

# Redis 메모리 최적화
redis-cli config set maxmemory-policy allkeys-lru
redis-cli config set maxmemory 4gb

# 불필요한 키 정리
redis-cli --scan --pattern "cache:*" | head -1000 | xargs redis-cli del
```

#### 2. 애플리케이션 레벨 최적화
```java
// 캐시 TTL 단축으로 메모리 사용량 감소
@Bean
public CacheManager cacheManager(RedisConnectionFactory redisConnectionFactory) {
    RedisCacheConfiguration config = RedisCacheConfiguration.defaultCacheConfig()
            .entryTtl(Duration.ofHours(6)) // 24시간 → 6시간으로 단축
            .serializeKeysWith(RedisSerializationContext.SerializationPair.fromSerializer(new StringRedisSerializer()))
            .serializeValuesWith(RedisSerializationContext.SerializationPair.fromSerializer(serializer));
    
    return RedisCacheManager.builder(redisConnectionFactory)
            .cacheDefaults(config)
            .build();
}


### 중장기 대응 

#### 1. Circuit Breaker 패턴 구현
```java
@Component
public class SafeRedisCacheTemplate {
    
    private final RedisTemplate redisTemplate;
    private boolean redisEnabled = true; // Redis 상태 플래그
    
    public <T> Optional<T> get(String key, Class<T> clazz) {
        if (!redisEnabled) {
            return Optional.empty(); // Redis 비활성화 시 DB 조회
        }
        
        try {
            Object value = redisTemplate.opsForValue().get(key);
            return Optional.ofNullable(value).map(clazz::cast);
        } catch (Exception e) {
            log.error("Redis 연결 실패: {}", e.getMessage());
            redisEnabled = false; // Redis 비활성화
            return Optional.empty();
        }
    }
}
```

#### 2. Redis Cluster 구축
```yaml
# Redis Sentinel 구성
spring:
  data:
    redis:
      sentinel:
        master: mymaster
        nodes:
          - localhost:26379
          - localhost:26380  
          - localhost:26381
      timeout: 2000ms
      lettuce:
        pool:
          max-active: 100
          max-idle: 20
          min-idle: 5
```

#### 3. 다계층 캐시 전략 구현
```java
@Service
public class HybridCacheService {
    
    private final Map<String, Object> localCache = new ConcurrentHashMap<>(); // 로컬 캐시
    private final RedisCacheTemplate redisCache; // Redis 캐시
    
    public <T> Optional<T> get(String key, Class<T> clazz) {
        // 1단계: 로컬 캐시 확인
        Object localValue = localCache.get(key);
        if (localValue != null) {
            return Optional.of(clazz.cast(localValue));
        }
        
        // 2단계: Redis 캐시 확인
        Optional<T> redisValue = redisCache.get("product", key, clazz);
        if (redisValue.isPresent()) {
            localCache.put(key, redisValue.get()); // 로컬 캐시에 저장
            return redisValue;
        }
        
        return Optional.empty(); // 캐시 미스 - DB 조회 필요
    }
}
```

---

## 5Why 근본 원인 분석

### Redis 캐시 장애 발생 시나리오

**1. 왜 Redis 장애가 전체 시스템 장애로 확산되었는가?**
→ Redis 장애 시 모든 캐시 요청이 DB로 직접 우회되어 DB 커넥션 풀이 고갈되었습니다.

**2. 왜 모든 요청이 DB로 우회되었는가?**
→ Circuit Breaker나 Fallback 캐시 등의 장애 격리 메커니즘이 구현되지 않았습니다.

**3. 왜 장애 격리 메커니즘이 구현되지 않았는가?**
→ 설계 단계에서 Redis 의존성에 대한 위험 분석과 장애 시나리오 검토가 부족했습니다.

**4. 왜 장애 시나리오 검토가 부족했는가?**
→ 캐시 시스템의 단일 장애점(SPOF) 특성과 분산 시스템에서의 장애 전파 패턴을 충분히 고려하지 않았습니다.

**5. 왜 SPOF 위험성을 고려하지 않았는가?**
→ 초기 개발 시 기능 구현에 집중하여 시스템 안정성과 회복탄력성에 대한 설계 원칙이 부족했습니다.

**근본 원인:** 분산 시스템 설계 시 회복탄력성(Resilience) 원칙과 장애 격리 패턴에 대한 이해 및 적용 부족

---

## 학습 사항 및 개선 방향

### 기술적 개선점

#### 1. 장애 격리 메커니즘 도입
Redis 장애 시 전체 시스템이 마비되지 않도록 하는 방어 장치가 필요합니다.

**핵심 개선 사항:**
- Redis 연결 실패 시 자동으로 DB 조회로 전환
- 일정 시간 후 Redis 연결 재시도
- 장애 상황에서도 서비스 지속 가능

#### 2. 캐시 설정 최적화
현재 캐시 설정을 장애 상황에 맞게 최적화가 필요합니다.

**개선 방향:**
- 캐시 TTL 단축 (24시간 → 6시간)
- 메모리 사용량 모니터링 강화
- 불필요한 캐시 데이터 정리 자동화

### 프로세스 개선점

#### 1. 모니터링 체계 강화
장애를 빠르게 감지하고 대응할 수 있는 모니터링이 필요합니다.

**개선 항목:**
- Redis 서버 상태 실시간 모니터링
- 캐시 히트율 추이 분석
- DB 커넥션 사용률 임계치 알림
- 응답 시간 급증 감지

#### 2. 대응 절차 표준화
장애 발생 시 빠른 대응을 위한 표준 절차가 필요합니다.

**표준화 항목:**
- 장애 확인 체크리스트
- 단계별 복구 매뉴얼
- 커뮤니케이션 절차
- 사후 분석 프로세스

---

## 결론

Redis 캐시 장애는 적절한 설계와 대응 체계 구축을 통해 최소한의 영향으로 제어할 수 있습니다. 핵심은 **장애 격리**와 **다중 Fallback 전략**을 통한 회복탄력성 확보입니다.

### 즉시 실행 액션 아이템

1. **로컬 캐시 Fallback 구현**  
2. **Redis 모니터링 강화** 
3. **장애 대응 매뉴얼 작성** 

이러한 개선을 통해 Redis 캐시 장애 시에도 서비스 연속성을 보장하고, 고객 경험을 최소한으로 저하시킬 수 있는 안정적인 시스템을 구축할 수 있습니다.