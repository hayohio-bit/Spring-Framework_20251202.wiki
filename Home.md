# 🌱 Spring Framework Wiki

> 부트캠프(2025.12.02~) 학습 내용을 체계적으로 정리한 Spring Framework 지식 베이스입니다.  
> 개념 → 원리 → 코드 예시 순으로 구성되어 있으며, 필요한 내용을 빠르게 찾아볼 수 있습니다.

---

## 📚 목차 (Table of Contents)

| # | 주제 | 핵심 키워드 |
|---|------|------------|
| 01 | [[Spring‐Framework‐개요]] | 특징, 모듈 구조, 버전 히스토리 |
| 02 | [[IoC와‐DI‐(의존성‐주입)]] | IoC Container, DI 방식, @Autowired |
| 03 | [[Spring‐Bean과‐Container]] | Bean 등록, Scope, 생명주기 |
| 04 | [[AOP‐(관점‐지향‐프로그래밍)]] | Aspect, Pointcut, Advice, JoinPoint |
| 05 | [[Spring‐MVC]] | DispatcherServlet, Controller, View |
| 06 | [[Spring‐Boot]] | 자동설정, application.yml, Starter |
| 07 | [[Spring‐Data‐JPA]] | Entity, Repository, JPQL, QueryDSL |
| 08 | [[Spring‐Security]] | 인증, 인가, JWT, FilterChain |
| 09 | [[RESTful‐API‐설계]] | REST 원칙, @RestController, ResponseEntity |
| 10 | [[트랜잭션과‐예외처리]] | @Transactional, 전파속성, 롤백 |

---

## 🗂️ 학습 로드맵

```
[Spring Framework 기초]
        ↓
  IoC / DI 개념
        ↓
  Spring Bean & Container
        ↓
  Spring MVC (웹 계층)
        ↓
  Spring Boot (자동화)
        ↓
  Spring Data JPA (데이터 계층)
        ↓
  AOP / Transaction (횡단 관심사)
        ↓
  Spring Security (보안)
        ↓
  RESTful API 설계 (실전)
```

---

## 🔖 자주 쓰는 어노테이션 빠른 참조

| 어노테이션 | 용도 | 관련 페이지 |
|-----------|------|------------|
| `@SpringBootApplication` | 앱 시작점, 자동설정 활성화 | [[Spring‐Boot]] |
| `@Component` / `@Service` / `@Repository` | Bean 등록 | [[Spring‐Bean과‐Container]] |
| `@Controller` / `@RestController` | 웹 요청 처리 | [[Spring‐MVC]] |
| `@Autowired` / `@Qualifier` | 의존성 주입 | [[IoC와‐DI‐(의존성‐주입)]] |
| `@RequestMapping` / `@GetMapping` 등 | URL 매핑 | [[Spring‐MVC]] |
| `@Entity` / `@Id` / `@Column` | JPA 매핑 | [[Spring‐Data‐JPA]] |
| `@Transactional` | 트랜잭션 관리 | [[트랜잭션과‐예외처리]] |
| `@Aspect` / `@Around` | AOP 설정 | [[AOP‐(관점‐지향‐프로그래밍)]] |
| `@Configuration` / `@Bean` | Java Config | [[Spring‐Bean과‐Container]] |
| `@Value` / `@ConfigurationProperties` | 설정값 주입 | [[Spring‐Boot]] |

---

## 💡 핵심 개념 한눈에 보기

### Spring의 3대 핵심 원리
1. **IoC (Inversion of Control)** - 객체의 생성과 관리를 스프링 컨테이너에게 위임
2. **DI (Dependency Injection)** - 필요한 의존 객체를 외부(컨테이너)로부터 주입받음
3. **AOP (Aspect Oriented Programming)** - 공통 관심사를 분리하여 모듈화

### Spring 프로젝트 생태계
- **Spring Framework** - 핵심 프레임워크
- **Spring Boot** - 빠른 개발을 위한 자동 설정
- **Spring Data** - 데이터 접근 추상화
- **Spring Security** - 인증/인가 보안
- **Spring Cloud** - 마이크로서비스 지원

---

## 📝 업데이트 로그

| 날짜 | 내용 |
|------|------|
| 2025-12-02 | Wiki 초기 생성 |
| 2025-12-02 | 전체 챕터 구성 완료 |