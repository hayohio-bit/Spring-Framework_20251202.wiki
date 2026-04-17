# 🌱 Spring Framework 개요

## 1. Spring Framework란?
Spring Framework는 자바 엔터프라이즈 애플리케이션 개발을 위한 포괄적인 인프라 지원을 제공하는 오픈소스 애플리케이션 프레임워크입니다.

### 🌟 주요 특징
- **경량 컨테이너**: 자바 객체를 직접 관리하며, 객체의 생성부터 소멸까지의 생명주기를 관리합니다.
- **POJO(Plain Old Java Object) 지향**: 특정 인터페이스나 클래스를 상속받지 않아도 되는 단순한 자바 객체를 지원합니다.
- **제어의 역전(IoC)**: 애플리케이션의 흐름을 사용자가 아닌 프레임워크가 관리합니다.
- **의존성 주입(DI)**: 계층 간 또는 객체 간의 의존 관계를 설정 정보(XML, Java Config)를 통해 자동으로 연결합니다.
- **관점 지향 프로그래밍(AOP)**: 핵심 로직과 공통 로직을 분리하여 관리할 수 있습니다.

---

## 2. Spring의 핵심 모듈 구조
Spring은 약 20여 개의 모듈로 구성되어 있으며, 필요한 모듈만 선택해서 사용할 수 있습니다.

### Core Container
- `spring-core`, `spring-beans`, `spring-context`, `spring-expression`
- 스프링의 근간이 되는 IoC와 DI 기능을 제공합니다.

### AOP & Aspects
- `spring-aop`, `spring-aspects`
- 공통 관심사(Logging, Transaction 등)를 분리하여 처리합니다.

### Data Access / Integration
- `spring-jdbc`, `spring-tx`, `spring-orm`, `spring-oxm`, `spring-jms`
- 데이터베이스 연결 및 트랜잭션 관리를 담당합니다.

### Web
- `spring-web`, `spring-webmvc`, `spring-websocket`
- 웹 애플리케이션 개발 및 MVC 패턴 구현을 지원합니다.

---

## 3. 왜 Spring을 사용하는가?
1. **생산성 향상**: 반복적인 코드를 줄여주고 핵심 비즈니스 로직에 집중하게 해줍니다.
2. **유연한 확장성**: 다양한 오픈소스 라이브러리와의 통합이 쉽습니다.
3. **테스트 용이성**: DI를 통해 모듈 간 결합도를 낮추어 단위 테스트가 편리합니다.
4. **검증된 안정성**: 전 세계 수많은 기업용 시스템에서 사용되며 성능과 안정성이 검증되었습니다.

---

## 🔗 관련 링크
- [[Home]]
- [[IoC와‐DI‐(의존성‐주입)]]
- [[Spring‐Bean과‐Container]]