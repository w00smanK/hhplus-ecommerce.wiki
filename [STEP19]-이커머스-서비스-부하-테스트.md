# ✅ 부하 테스트 결과

## ✅ 테스트 개요

- **웹서버 사양**: AWS EC2 `t3.medium` / RAM `4GB` 사양 기준으로 테스트 수행  
- 해당 사양은 **최소 기준(Min Spec)** 으로 설정하여 시스템 한계를 평가하기 위함


- **도구**: [k6](https://k6.io)
- **목표**: 점진적인 사용자 증가에 따른 시스템의 성능과 안정성 검증
- **환경**: Docker 기반 로컬 환경 (아래 `docker-compose` 참조)
- **대상 시스템**: 자사 이커머스 백엔드 서버
- **테스트 시나리오**: 동시 사용자 수를 단계적으로 증가시키며 `/api/v1/rank/products` API 요청

---

## 🧱 테스트 환경 구성 (Docker)

```yaml
app:
  build:
    context: .
    dockerfile: Dockerfile
  container_name: myapp
  ports:
    - "8080:8080"
  depends_on:
    - mysql
    - redis
    - kafka
  mem_limit: 4g
  cpus: 2.0
```

- **메모리 제한**: `4GB`
- **CPU 제한**: `2코어`
- **연결 서비스**: `MySQL`, `Redis`, `Kafka`
- 병목 시 리소스 부족 문제를 미리 차단하고 실제 운영 조건을 유사하게 구성

---

## 🧪 테스트 스크립트 (k6)

```javascript
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
    thresholds: {
        http_req_duration: ['p(99)<1000'], // p99 응답시간 1초 미만
        http_req_failed: ['rate<0.01'],    // 에러율 1% 미만
    },
    scenarios: {
        load_test: {
            executor: 'ramping-vus',
            stages: [
                { duration: '1m', target: 50 },
                { duration: '3m', target: 50 },
                { duration: '1m', target: 100 },
                { duration: '3m', target: 100 },
                { duration: '1m', target: 150 },
                { duration: '3m', target: 150 },
                { duration: '1m', target: 200 },
                { duration: '3m', target: 200 },
                { duration: '1m', target: 250 },
                { duration: '3m', target: 250 },
            ],
        },
    }
};

export default function () {
    const res = http.get('http://host.docker.internal:8080/api/v1/rank/products?top=5&days=1');
    check(res, {
        'status is 200': (r) => r.status === 200,
    });
    sleep(1); // 1초 대기 (과도한 요청 방지)
}
```

```javascript
import http from 'k6/http';
import { check, sleep } from 'k6';

const couponId = 1;

export const options = {
    thresholds: {
        http_req_duration: ['p(99)<1000'],
        http_req_failed: ['rate<0.01'],
    },
    stages: [
        { duration: '10s', target: 100 },
        { duration: '20s', target: 100 },
        { duration: '10s', target: 200 },
        { duration: '20s', target: 200 },
        { duration: '10s', target: 300 },
        { duration: '20s', target: 300 },
        { duration: '10s', target: 0 },
    ]
};

export default function () {
    const userId = __VU;

    const payload = JSON.stringify({
        userId: userId,
        couponId: couponId,
    });

    const params = {
        headers: { 'Content-Type': 'application/json' },
        tags: { name: 'coupon_issue' },
        timeout: '60s',
    };

    sleep(Math.random() * 0.1); // 요청 시점을 약간씩 분산

    const res = http.post('http://host.docker.internal:8080/api/v1/coupons/kafka', payload, params);

    check(res, {
        'status is 200': (r) => r.status === 200,
    });

    console.log(`사용자 ${userId} 응답 - 상태: ${res.status}`);
}

```



- **테스트 대상**: 인기 상품 조회 API , 선착순 쿠폰 API
- **단계별 부하 증가**: 최대 250 VUs까지 점진적 증가
- **응답 유효성 검사**: HTTP status `200` 확인
- **sleep 사용**: 과도한 트래픽 방지 목적

---
![랭킹](https://github.com/user-attachments/assets/f789156a-ed09-4955-a591-4867a8789897)

## ✅ 주요 성능 지표

| 지표                    | 값                |
|------------------------|-------------------|
| 평균 응답 시간 (avg)   | `66.92 ms`        |
| 최대 응답 시간 (max)   | `9.36 s`          |
| 최소 응답 시간         | `15.73 ms`        |
| 중간값 (Median)        | `35.86 ms`        |
| 90퍼센타일 (p90)       | `86.59 ms`        |
| 95퍼센타일 (p95)       | `163.83 ms`       |
| 최대 동시 사용자 수    | `250 VUs`         |
| 평균 RPS               | `669`             |
| 최대 RPS               | `1.21 K RPS`      |
| 성공 응답 수           | `161,167건`       |
| 에러율                 | `0%` (정상 처리)  |

> 💡 **p90, p95, p99, p99.9, max, avg**는 성능 모니터링 시 **특히 중요하게 분석해야 할 지표**입니다.  
> - `p90`: 전체 요청 중 90%가 이 시간 이내에 처리됨  
> - `p95`: 95% 요청의 처리 기준  
> - `max`: 최악의 상황 (성능 병목 식별)  
> - `avg`: 전체 평균으로, p95/p99과의 차이가 크면 지연 문제 있음

---

## ✅ 인사이트 요약

- 전체 요청의 95%가 약 `164ms` 이내에 응답 → **양호한 성능**
- 일부 요청은 `9초 이상` 지연 발생 → **스파이크 분석 필요**
- 리소스 여유가 확보된 조건에서 **250명 동시 접속까지 안정적**

---

## ✅ 개선 포인트

- 지연 응답 (`max`) 시점의 로그 상세 분석 필요
- 데이터베이스 조회 병목, GC, 네트워크 I/O 원인 가능성 검토


---


## ✅ 스케일 업 / 서버 증설

### ✅ 서버 증설

- 본 테스트 결과에 따라 단일 서버(t3.medium, 4GB RAM) 기준으로는 약 100~150 VUs 수준까지 안정적인 처리가 가능하였습니다.
- 그러나 200~300 VUs 이상의 트래픽이 유입될 경우 p(99.9) 응답시간이 350ms를 초과하며, 지연 및 실패 요청이 발생하였습니다.
- 이를 통해 특정 VUs 수치 이상에서는 서버의 수평적 확장이 반드시 필요하다는 결론을 도출할 수 있습니다.
- 예를 들어, 목표 트래픽이 600 VUs일 경우 3대의 동일 스펙 서버로 나누어 각각 200 VUs를 처리하도록 분산하면,
  단일 서버 과부하 없이 안정적으로 처리할 수 있습니다.

### ✅ 로드 밸런싱

- 다수의 서버에 부하를 고르게 분배하기 위해 **로드 밸런서(LB)** 를 구성합니다.
- 로드 밸런서는 각 사용자 요청을 여러 서버로 분산시켜 단일 서버에 부하가 집중되지 않도록 합니다.
- 이와 같은 구조는 트래픽이 급증하거나 특정 구간에 사용자가 몰리는 상황에서도 시스템이 안정적으로 작동하게 해 줍니다.
- AWS Application Load Balancer(ALB), Nginx 등 다양한 선택지를 사용할 수 있으며, 무중단 배포 및 Auto Scaling 환경에도 적합합니다.

### ✅ 결론

- 쿠폰 발급 서비스와 같이 높은 트래픽이 몰릴 수 있는 기능에서는 단일 서버만으로는 충분한 성능을 보장하기 어렵습니다.
- 본 테스트를 통해 단일 서버 기준 최대 150 VUs 수준까지는 p(99.9) 응답시간 350ms 미만으로 양호한 성능을 보였지만,
  그 이상에서는 처리 지연 및 실패율 증가가 확인되었습니다.
- 따라서 향후 실제 운영환경에서는 트래픽 규모에 맞추어 서버를 증설하고 로드 밸런서를 활용한 분산 처리 구조를 도입해야 합니다.
- 이를 통해 서비스 안정성과 처리량을 모두 확보할 수 있습니다.