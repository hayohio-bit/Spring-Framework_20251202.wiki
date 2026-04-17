# 🌐 RESTful API 설계

## 1. REST란?
REST(Representational State Transfer)는 웹의 기존 인프라(HTTP)를 그대로 활용하는 네트워크 아키텍처 스타일입니다. 자원(Resource)을 이름으로 구분하여 해당 자원의 상태를 주고받는 것을 의미합니다.

### REST의 3요소
1. **자원 (Resource)**: URI (예: `/users`)
2. **행위 (Verb)**: HTTP Method (GET, POST, PUT, DELETE)
3. **표현 (Representation)**: JSON, XML 등 (최근에는 JSON이 표준)

---

## 2. 설계 원칙
- **URI는 정보의 자원을 표현해야 합니다.** (동사보다는 명사 사용)
- **자원에 대한 행위는 HTTP Method로 표현합니다.**
  - `GET`: 자원 조회
  - `POST`: 자원 생성
  - `PUT`: 자원 전체 수정
  - `PATCH`: 자원 일부 수정
  - `DELETE`: 자원 삭제
- **슬래시 구분자(`/`)는 계층 관계를 나타내는 데 사용합니다.**
- **URI 마지막 문자로 슬래시(`/`)를 포함하지 않습니다.**

---

## 3. Spring에서 REST API 구현
- **@RestController**: `@Controller` + `@ResponseBody`. 모든 메서드의 반환 값이 JSON 형태로 전달됩니다.
- **ResponseEntity**: 응답 상태 코드(Status Code), 헤더(Header), 본문(Body)을 세밀하게 제어할 수 있는 객체입니다.

```java
@GetMapping("/{id}")
public ResponseEntity<UserResponse> getUser(@PathVariable Long id) {
    UserResponse response = userService.findById(id);
    return ResponseEntity.ok(response);
}
```

---

## 🔗 관련 링크
- [[Home]]
- [[Spring‐MVC]]
- [[Spring‐Security]]