# ✂️ AOP (Aspect Oriented Programming)

## 1. AOP란?
AOP는 **관점 지향 프로그래밍**으로, 애플리케이션의 핵심 비즈니스 로직과 공통적으로 사용되는 부가 기능(로깅, 트랜잭션, 보안 등)을 분리하여 모듈화하는 프로그래밍 패러다임입니다.

### 핵심 개념
- **핵심 관심사 (Core Concerns)**: 비즈니스 로직 (예: 계좌 이체, 상품 주문)
- **횡단 관심사 (Cross-cutting Concerns)**: 여러 모듈에 공통적으로 적용되는 기능 (예: 로깅, 보안, 트랜잭션 관리)

---

## 2. AOP 주요 용어
1. **Aspect**: 횡단 관심사를 모듈화한 것 (Advice + Pointcut)
2. **Target**: Aspect를 적용하는 대상 (클래스, 메서드 등)
3. **Advice**: 실질적으로 수행할 부가 기능 로직
4. **JoinPoint**: Advice가 적용될 수 있는 지점 (메서드 실행, 필드 값 변경 등)
5. **Pointcut**: JoinPoint 중에서 실제로 Advice가 적용될 지점을 선정한 것

---

## 3. Advice의 종류
- **@Before**: 대상 메서드 실행 전
- **@After**: 대상 메서드 실행 후 (결과 상관없이)
- **@AfterReturning**: 대상 메서드가 정상적으로 반환된 후
- **@AfterThrowing**: 대상 메서드에서 예외가 발생한 후
- **@Around**: 대상 메서드 실행 전후, 예외 발생 시점 등 모든 시점에서 동작 (가장 강력함)

---

## 4. AOP 사용 예시
```java
@Aspect
@Component
public class LoggingAspect {
    @Around("execution(* com.example.service.*.*(..))")
    public Object logExecutionTime(ProceedingJoinPoint joinPoint) throws Throwable {
        long start = System.currentTimeMillis();
        Object proceed = joinPoint.proceed();
        long executionTime = System.currentTimeMillis() - start;
        System.out.println(joinPoint.getSignature() + " executed in " + executionTime + "ms");
        return proceed;
    }
}
```

---

## 🔗 관련 링크
- [[Home]]
- [[Spring‐Framework‐개요]]
- [[트랜잭션과‐예외처리]]