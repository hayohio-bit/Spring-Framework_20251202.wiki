# 🫘 Spring Bean과 Container

## 1. Spring Container (IoC Container)
스프링에서 자바 객체(Bean)의 생성, 설정, 관리를 담당하는 핵심 요소입니다.

### 대표적인 Container 인터페이스
- **BeanFactory**: 스프링 설정 파일에 등록된 Bean을 관리하고 조회하는 기본 기능을 제공합니다.
- **ApplicationContext**: BeanFactory의 모든 기능을 포함하며, 국제화 지원, 이벤트 발행 등 기업용 애플리케이션 개발에 필요한 부가 기능을 제공합니다. (대부분 ApplicationContext를 사용)

---

## 2. Spring Bean
스프링 컨테이너에 의해 관리되는 자바 객체를 의미합니다.

### Bean 등록 방법
1. **컴포넌트 스캔 (Component Scan)**
   - `@Component` 어노테이션을 클래스에 붙이면 스프링이 자동으로 Bean으로 등록합니다.
   - `@Service`, `@Repository`, `@Controller`는 `@Component`를 포함하는 구체적인 용도의 어노테이션입니다.
2. **자바 설정 파일 (Java Config)**
   - `@Configuration` 클래스 내부에서 `@Bean` 어노테이션을 사용하여 메서드 단위로 직접 등록합니다.

---

## 3. Bean Scope (빈 범위)
Bean이 생성되고 관리되는 범위를 설정할 수 있습니다.

- **Singleton (기본값)**: 스프링 컨테이너당 단 하나의 객체만 생성하여 공유합니다.
- **Prototype**: 요청할 때마다 새로운 객체를 생성합니다.
- **Request/Session**: 웹 애플리케이션에서 요청(Request)이나 세션(Session) 단위로 관리됩니다.
Spring-Bean과-Container
---

## 4. Bean의 생명주기 (Lifecycle)
1. **스프링 컨테이너 생성**
2. **스프링 빈 생성**
3. **의존관계 주입**
4. **초기화 콜백** (초기화 메서드 호출)
5. **사용**
6. **소멸 전 콜백** (소멸 메서드 호출)
7. **스프링 종료**

---

## 🔗 관련 링크
- [[Home]]
- [[Spring‐Framework‐개요]]
- [[IoC와‐DI‐(의존성‐주입)]]