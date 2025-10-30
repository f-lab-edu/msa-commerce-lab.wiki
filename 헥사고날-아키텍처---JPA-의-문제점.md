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

## JPA 영속성 컨텍스트 문제

### 현재 하이브리드 방식의 딜레마

```java
// 현재 구현 (하이브리드)
@Service
@Transactional
public class OrderService {
    public void updateOrder(UUID orderId) {
        Order order = orderRepository.findById(orderId); // Entity
        order.updateStatus(OrderStatus.CONFIRMED);
        // orderRepository.save() 불필요 (Dirty Checking)
    }
}
```

**문제점**:
- Service가 Entity를 직접 사용 → JPA에 종속
- 하지만 Entity/Domain 분리하면 → Dirty Checking, Lazy Loading 못 씀

### 대안: CQRS 경량 버전

**핵심 아이디어**: Command(쓰기)와 Query(읽기)를 다르게 처리

```java
// Command: 순수 Domain 사용
@Service
@Transactional
public class OrderCommandService {
    public void createOrder(CreateOrderCommand cmd) {
        Order domain = Order.create(cmd); // 순수 Domain
        orderRepository.save(domain);     // Repository가 Entity로 변환
    }

    public void updateOrder(UpdateOrderCommand cmd) {
        Order domain = orderRepository.findById(cmd.getOrderId());
        domain.update(cmd); // 비즈니스 로직
        orderRepository.save(domain); // 명시적 저장 (Dirty Checking 포기)
    }
}

// Query: Entity 또는 Projection 직접 사용
@Service
@Transactional(readOnly = true)
public class OrderQueryService {
    public OrderDetailDto getOrderDetail(UUID orderId) {
        // Projection으로 필요한 것만 조회
        return orderRepository.findOrderDetailById(orderId);
    }

    public List<OrderSummary> getOrderList() {
        // Entity 직접 사용도 가능 (읽기 전용)
        return orderRepository.findAll();
    }
}
```

**장점**:
- Command는 도메인 순수성 유지
- Query는 JPA 최적화 기능 활용
- 읽기/쓰기 성능 각각 최적화 가능

**단점**:
- Service 클래스 2배로 증가
- Dirty Checking 포기 (명시적 save 필요)

### 대안: Aggregate Root 패턴

**핵심 아이디어**: Entity 자체를 Aggregate Root로 활용

```java
// Entity = Domain Model
@Entity
@Table(name = "orders")
public class Order {
    @Id private UUID id;
    @OneToMany(cascade = ALL, orphanRemoval = true)
    private List<OrderItem> items = new ArrayList<>();

    // ✅ 비즈니스 로직을 Entity 안에
    public void addItem(Product product, int quantity) {
        // 도메인 규칙 검증
        if (this.status != OrderStatus.DRAFT) {
            throw new IllegalStateException("확정된 주문에는 추가 불가");
        }

        // Aggregate 내부 엔티티 직접 조작
        OrderItem item = OrderItem.create(product, quantity);
        this.items.add(item);
        this.recalculateTotalAmount();
    }

    // ✅ 불변식 유지
    private void recalculateTotalAmount() {
        this.totalAmount = items.stream()
            .map(OrderItem::getSubtotal)
            .reduce(BigDecimal.ZERO, BigDecimal::add);
    }

    // ❌ Getter로 컬렉션 직접 노출 금지
    // public List<OrderItem> getItems() { ... }
}

@Service
@Transactional
public class OrderService {
    public void addItemToOrder(UUID orderId, AddItemCommand cmd) {
        Order order = orderRepository.findById(orderId);
        order.addItem(cmd.getProduct(), cmd.getQuantity());
        // Dirty Checking으로 자동 저장
    }
}
```

**장점**:
- Dirty Checking, Lazy Loading 활용 가능
- Entity에 비즈니스 로직 집중 (Rich Domain Model)
- Service는 얇게 유지 (트랜잭션 조합만)

**단점**:
- Entity가 여전히 JPA에 종속
- Entity 테스트 시 JPA 필요할 수 있음

### 대안: Read/Write Model 완전 분리

**핵심 아이디어**: 읽기와 쓰기를 아예 다른 모델로

```java
// Write Model: 순수 Domain
public class Order {
    private UUID id;
    private OrderStatus status;

    public void confirm() {
        // 비즈니스 로직만
    }
}

// Read Model: JPA Entity (또는 DTO Projection)
@Entity
public class OrderEntity {
    @Id private UUID id;
    private String status;
    // 읽기 최적화 구조
}

// Command: Domain 사용
@Service
public class OrderCommandService {
    public void confirmOrder(UUID orderId) {
        Order order = orderRepository.findByIdForUpdate(orderId); // Domain
        order.confirm();
        orderRepository.save(order); // Entity로 변환 후 저장
    }
}

// Query: Entity 직접 사용
@Service
public class OrderQueryService {
    private final JpaOrderRepository jpaRepository;

    public OrderDetailDto getDetail(UUID orderId) {
        return jpaRepository.findById(orderId)
            .map(OrderDetailDto::from)
            .orElseThrow();
    }
}
```

**장점**:
- 완전한 관심사 분리
- 각각 독립적 최적화 가능
- 읽기 모델을 별도 DB로 분리 가능 (마이크로서비스)

**단점**:
- 가장 복잡한 구조
- 모델 동기화 필요
- 소규모 프로젝트에는 과함

### 대안 비교표

| 항목 | 현재 하이브리드 | CQRS 경량 | Aggregate Root | Read/Write 분리 |
|------|----------------|-----------|----------------|-----------------|
| **도메인 순수성** | ❌ 낮음 | ⚠️ Command만 | ❌ 낮음 | ✅ 높음 |
| **Dirty Checking** | ✅ 가능 | ❌ 포기 | ✅ 가능 | ❌ 포기 |
| **Lazy Loading** | ✅ 가능 | ⚠️ Query만 | ✅ 가능 | ⚠️ Query만 |
| **복잡도** | ✅ 낮음 | ⚠️ 중간 | ✅ 낮음 | ❌ 높음 |
| **테스트 용이성** | ⚠️ 중간 | ✅ Command 쉬움 | ⚠️ 중간 | ✅ 높음 |
| **프레임워크 독립성** | ❌ 낮음 | ⚠️ Command만 | ❌ 낮음 | ✅ 높음 |
| **학습 곡선** | ✅ 낮음 | ⚠️ 중간 | ⚠️ 중간 | ❌ 높음 |
| **실무 적용도** | ✅ 높음 | ✅ 높음 | ✅ 매우 높음 | ⚠️ 중/대규모 |

**개인적 추천**:
- **현재 프로젝트**: Aggregate Root 패턴 (실무에서 가장 많이 사용)
- **복잡한 비즈니스 로직**: CQRS 경량
- **마이크로서비스 전환 준비**: Read/Write 분리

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

### 1. 현재 하이브리드 방식의 문제
- Service Layer에서 Entity를 직접 사용하는 것이 괜찮은가?
- Entity/Domain 분리하면 Dirty Checking을 포기해야 하는데, 이 트레이드오프가 합리적인가?

### 2. JPA 영속성 컨텍스트 vs 도메인 순수성
- Dirty Checking, Lazy Loading을 포기하고 순수성을 택할 가치가 있는가?
- 아니면 JPA의 이점을 활용하되 비즈니스 로직을 Entity 안에 잘 구현하는게 현실적인가?

### 3. 대안 중 어떤게 적합한가?
- **CQRS 경량**: Command는 Domain, Query는 Entity/Projection
- **Aggregate Root**: Entity에 비즈니스 로직 집중 + Dirty Checking 활용
- **Read/Write 분리**: 완전히 다른 모델 사용

### 4. 프로젝트 규모에 따른 선택
- 현재 규모(학습 프로젝트)에는 어떤 방식이 적절한가?
- 실무 프로젝트에서는 어떤 기준으로 선택하는가?

### 5. 점진적 개선 전략
- 현재 하이브리드에서 시작해서 나중에 CQRS로 가는게 가능한가?
- 아니면 처음부터 명확한 방향을 정해야 하는가?

---

**작성일**: 2025-01-30
