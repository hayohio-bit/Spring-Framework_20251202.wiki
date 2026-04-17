# 🗄️ Spring Data JPA

## 1. JPA와 Spring Data JPA
- **JPA (Java Persistence API)**: 자바 객체와 데이터베이스 테이블 간의 매핑을 처리하는 ORM(Object-Relational Mapping) 표준 기술입니다.
- **Spring Data JPA**: JPA를 더 쉽고 편리하게 사용할 수 있도록 추상화한 스프링 모듈입니다. 인터페이스만 작성하면 구현체(Proxy)를 자동으로 생성해줍니다.

---

## 2. 주요 어노테이션
- **@Entity**: 클래스를 DB 테이블과 매핑합니다.
- **@Id**: 기본키(PK)를 설정합니다.
- **@GeneratedValue**: PK 생성 전략을 설정합니다 (예: IDENTITY).
- **@Column**: 필드를 테이블 컬럼과 매핑합니다 (이름, 길이, Null 여부 등).
- **@ManyToOne / @OneToMany**: 연관관계를 설정합니다.

---

## 3. Repository 인터페이스
`JpaRepository<Entity, ID>`를 상속받는 것만으로도 기본적인 CRUD 메서드를 사용할 수 있습니다.

- `save(T entity)`: 저장 및 수정
- `findById(ID id)`: ID로 조회
- `findAll()`: 전체 조회
- `delete(T entity)`: 삭제

### 쿼리 메서드 기능
메서드 이름만으로 쿼리를 생성할 수 있습니다.
- 예: `findByUsername(String username)` → `select m from Member m where m.username = ?`

---

## 4. @Query와 JPQL
복잡한 쿼리는 `@Query` 어노테이션을 사용하여 직접 작성할 수 있습니다. 엔터티 객체를 대상으로 쿼리를 작성하는 **JPQL**을 사용합니다.

```java
@Query("select m from Member m where m.username = :username")
Member findMember(@Param("username") String username);
```

---

## 🔗 관련 링크
- [[Home]]
- [[Spring‐Boot]]
- [[트랜잭션과‐예외처리]]