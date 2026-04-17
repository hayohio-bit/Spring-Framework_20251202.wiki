# 🔐 Spring Security

## 1. Spring Security란?
Spring Security는 스프링 기반 애플리케이션의 보안(인증, 인가)을 담당하는 프레임워크입니다. 서블릿 필터(Filter) 기반으로 동작하며, 매우 강력하고 유연한 보안 기능을 제공합니다.

---

## 2. 핵심 개념
- **인증 (Authentication)**: 사용자가 누구인지 확인하는 절차 (로그인)
- **인가 (Authorization)**: 인증된 사용자가 특정 리소스에 접근할 권한이 있는지 확인하는 절차 (권한 부여)
- **접근 제어 (Access Control)**: 인증과 인가를 통해 리소스 접근을 제한하는 것

---

## 3. 주요 구성 요소
- **SecurityFilterChain**: 여러 보안 필터들이 체인 형태로 구성되어 요청을 처리합니다.
- **AuthenticationManager**: 인증을 처리하는 핵심 인터페이스입니다.
- **UserDetails / UserDetailsService**: 사용자 정보를 로드하고 담는 역할을 합니다.
- **GrantedAuthority**: 사용자에게 부여된 권한 정보입니다.

---

## 4. JWT (JSON Web Token) 기반 인증
최근 REST API 서버에서는 세션 방식 대신 JWT 방식을 많이 사용합니다.

1. 사용자가 로그인을 시도합니다.
2. 서버에서 사용자 확인 후 **Access Token**과 **Refresh Token**을 발급합니다.
3. 클라이언트는 이후 요청 시 헤더에 Access Token을 담아 보냅니다.
4. 서버는 토큰의 유효성을 검증하여 인증을 처리합니다.

---

## 🔗 관련 링크
- [[Home]]
- [[RESTful-API-설계]]
- [[트랜잭션과-예외처리]]