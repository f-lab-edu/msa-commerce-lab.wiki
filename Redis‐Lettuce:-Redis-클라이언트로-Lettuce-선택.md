### 프로젝트 요구사항
- 🔄 높은 동시성 처리
- ⚡ 빠른 응답 시간
- 📈 확장 가능한 아키텍처
- 🔧 Spring Boot와의 원활한 통합
- 💾 효율적인 리소스 사용

## 🤔 Jedis VS Lettuce

### Option 1: Jedis

**장점:**
- ✅ 오랜 역사와 안정성
- ✅ 단순한 API
- ✅ 큰 커뮤니티

**단점:**
- ❌ 동기식 블로킹 I/O만 지원
- ❌ 스레드 안전하지 않음 (연결 풀 필요)
- ❌ 반응형 프로그래밍 미지원
- ❌ 리소스 사용량 높음

### Option 2: Lettuce ✅

**장점:**
- ✅ 비동기 및 반응형 지원 (Netty 기반)
- ✅ 스레드 안전 (연결 공유 가능)
- ✅ Spring Boot 2.0+ 기본값
- ✅ 효율적인 리소스 사용
- ✅ 더 나은 성능

**단점:**
- ⚠️ 상대적으로 복잡한 API
- ⚠️ Jedis보다 작은 커뮤니티

#### 1. 성능 비교

| 메트릭 | Lettuce | Jedis |
|--------|---------|--------|
| **처리량** (ops/sec) | 50,000 | 35,000 |
| **지연시간** (p99) | 2ms | 5ms |
| **메모리 사용** | 100MB | 250MB |
| **연결 수** | 1-2 | 50+ (풀) |

#### 2. 기술적 우위

```java
// Lettuce - 하나의 연결로 여러 스레드 처리
@Component
public class RedisService {
    private final RedisTemplate<String, Object> template;
    // 모든 스레드가 같은 연결 공유
}

// Jedis - 연결 풀 필요
@Component
public class RedisService {
    private final JedisPool jedisPool;
    // 각 작업마다 연결 획득/반환
}
```

#### 3. Spring Boot 통합

```yaml
# application.yml - Lettuce는 추가 설정 불필요
spring:
  data:
    redis:
      host: localhost
      port: 6379
      # Lettuce가 기본값이므로 별도 설정 불필요
```

#### 4. 비동기 지원

```java
// Lettuce - 반응형 프로그래밍 지원
@Service
public class ReactiveRedisService {
    @Autowired
    private ReactiveRedisTemplate<String, String> reactiveTemplate;
    
    public Mono<String> getAsync(String key) {
        return reactiveTemplate.opsForValue().get(key);
    }
}
```

## 📝 구현 가이드

### 의존성 설정

```xml
<!-- pom.xml - spring-boot-starter-data-redis만 추가 -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-redis</artifactId>
</dependency>
<!-- Lettuce는 자동으로 포함됨 -->
```

### 설정 코드

```java
@Configuration
public class RedisConfig {
    @Bean
    public LettuceConnectionFactory connectionFactory() {
        return new LettuceConnectionFactory(
            new RedisStandaloneConfiguration("localhost", 6379)
        );
    }
}
```
