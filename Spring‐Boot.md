# 🚀 Spring Boot

## 1. Spring Boot란?
Spring Boot는 스프링 기반 애플리케이션을 복잡한 설정 없이 쉽고 빠르게 만들 수 있게 도와주는 프레임워크입니다. "설정보다는 관례(Convention over Configuration)"라는 원칙을 따릅니다.

---

## 2. 주요 특징
- **Auto Configuration (자동 설정)**: 공통적으로 필요한 빈(Bean)들을 스프링 부트가 자동으로 설정해줍니다.
- **Starter Dependency**: 특정 기능을 위해 필요한 여러 라이브러리들을 묶어서 제공합니다 (예: `spring-boot-starter-web`).
- **Embedded Server**: Tomcat, Jetty 등을 내장하고 있어 별도의 서버 설치 없이 JAR 파일로 바로 실행 가능합니다.
- **Production-ready**: 모니터링(Actuator), 메트릭, 상태 체크 등을 지원합니다.

---

## 3. 핵심 구성 요소
### @SpringBootApplication
스프링 부트 애플리케이션의 시작점에 위치하며 다음 세 어노테이션의 기능을 합친 것입니다.
1. `@SpringBootConfiguration`: 스프링 부트의 설정을 나타냅니다.
2. `@EnableAutoConfiguration`: 자동 설정을 활성화합니다.
3. `@ComponentScan`: 컴포넌트 스캔을 수행합니다.

### 설정 파일 (application.properties / yml)
애플리케이션에서 사용하는 설정 값(DB 연결 정보, 포트 번호 등)을 관리합니다. 최근에는 계층 구조 표현이 쉬운 **YAML(.yml)** 형식을 선호합니다.

---

## 4. 실행 방식
1. IDE에서 `main()` 메서드 실행
2. 빌드 후 생성된 JAR 파일 실행: `java -jar application.jar`

---

## 🔗 관련 링크
- [[Home]]
- [[Spring-Framework-개요]]
- [[Spring-Data-JPA]]