## 문제의 핵심

**헥사고날 아키텍처**: 도메인 모델은 순수해야 함 (POJO, 프레임워크 독립)
**JPA 현실**: `@Entity`, `@Id` 어노테이션 필요 → 프레임워크 종속

→ **이 둘을 어떻게 함께 쓸 것인가?**

## 3가지 접근법

### 방법 1: 완전 분리 (도메인 모델 + JPA 엔티티 별도)

```java
// 도메인: 순수 POJO
public class Order {
    private UUID id;
    private OrderStatus status;

    public void cancel() {
        // 비즈니스 로직만
    }
}

// 인프라: JPA 엔티티
@Entity
public class OrderEntity {
    @Id private UUID id;
    @Enumerated(EnumType.STRING) private OrderStatus status;
}

// 매핑 필요 (MapStruct)
OrderEntity entity = mapper.toEntity(order);
```

**장점**: 완벽한 분리, 테스트 쉬움
**단점**: 매핑 코드 필요, 클래스 중복, 복잡도 증가

---

### 방법 2: JPA 어노테이션 허용 (현재 PR #58 방식)

```java
// 도메인에 JPA 어노테이션 포함
@Entity
@Table(name = "orders")
public class Order {
    @Id private UUID id;
    @Enumerated(EnumType.STRING) private OrderStatus status;

    public void cancel() {
        // 비즈니스 로직
    }
}
```

**장점**: 간단함, 매핑 불필요
**단점**: JPA 종속, 도메인이 순수하지 않음

---

### 방법 3: 최소 침투 (타협안)

```java
@Entity // 필수 어노테이션만 허용
public class Order {
    @Id private UUID id;
    private OrderStatus status; // @Column 생략

    public void cancel() {
        // 순수한 비즈니스 로직
    }
}
```

**원칙**:
- JPA 표준 어노테이션만 허용 (`@Entity`, `@Id`)
- Hibernate 특화 기능 금지
- 비즈니스 로직은 순수하게 유지

**장점**: 실용적, 적당한 균형
**단점**: 여전히 JPA 의존

## 추가로 고려해야 할 문제들

### 1. LazyInitializationException 문제

```java
// ❌ 문제 상황
Order order = orderRepository.findById(id);
// 트랜잭션 종료 후...
order.getItems(); // LazyInitializationException!
```

**해결 방법**:
- EntityGraph 사용: `@EntityGraph(attributePaths = {"items"})`
- 트랜잭션 내에서 DTO 변환
- Open Session in View (안티패턴, 비추천)

### 2. N+1 쿼리 문제

```java
// ❌ N+1 발생
orders.forEach(order -> order.getItems().size()); // N번 쿼리

// ✅ 해결
@EntityGraph(attributePaths = {"items"})
List<Order> findAllWithItems(); // 1번 JOIN 쿼리
```

## PR #58에서 선택한 방식

**현재 구현**: 방법 2 (JPA 어노테이션 허용)

```java
@Entity
@Table(name = "orders")
public class Order {
    @Id private UUID id;
    @Enumerated(EnumType.STRING) private OrderStatus status;

    public void cancel() {
        // 비즈니스 로직
    }
}
```

**선택 이유**:
- 간단하고 실용적
- 매핑 계층 없어서 개발 속도 빠름
- JPA는 사실상 Java 표준 (Jakarta Persistence)

**우려사항**:
- 도메인이 JPA에 종속
- 나중에 MyBatis로 바꾸려면 어려움
- 테스트 시 JPA 필요

## 멘토님께 논의하고 싶은 점

### 1. 현재 방식이 실무적으로 적절한가?
- 완전 분리까지는 과한가?
- JPA 어노테이션 정도는 허용 가능한가?

### 2. 어디까지 타협해야 하나?
- `@Entity`, `@Id` 정도는 OK?
- `@OneToMany(cascade = ...)` 같은 것도 OK?
- Hibernate 특화 기능(`@Formula`, `@Type`)은 금지?

### 3. 실무에서는 어떻게 하나?
- 대부분의 프로젝트가 방법 2를 쓰는지?
- 금융/의료 같은 도메인에선 방법 1을 쓰는지?
- 언제 방법 1로 가야 하는지?

### 4. 성능 vs 설계
- EntityGraph 사용이 아키텍처를 해치는가?
- N+1 문제 해결을 위해 어디까지 타협 가능한가?

### 5. 앞으로의 방향
- 현재 방식을 유지할 것인지?
- 점진적으로 방법 1로 개선할 것인지?
- 아니면 방법 3 (최소 침투)으로 절충할 것인지?

---