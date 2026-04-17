# 🌐 Spring MVC

## 1. Spring MVC란?
Spring MVC는 Model-View-Controller 패턴을 기반으로 하는 웹 프레임워크입니다. 사용자 요청 처리, 비즈니스 로직 호출, 응답 뷰 매핑을 체계적으로 관리합니다.

---

## 2. 주요 구성 요소와 흐름
사용자의 요청부터 응답까지의 흐름은 다음과 같습니다.

1. **DispatcherServlet**: 모든 클라이언트 요청을 받는 프론트 컨트롤러입니다.
2. **HandlerMapping**: 요청 URL을 처리할 컨트롤러를 찾습니다.
3. **HandlerAdapter**: 찾은 컨트롤러를 실행합니다.
4. **Controller**: 비즈니스 로직을 수행하고 결과를 Model에 담아 View 이름을 반환합니다.
5. **ViewResolver**: 반환된 View 이름을 토대로 실제 View 객체를 찾습니다.
6. **View**: 최종 응답(HTML, JSON 등)을 렌더링합니다.

---

## 3. 핵심 어노테이션
- **@Controller**: 해당 클래스가 MVC 컨트롤러임을 명시합니다.
- **@RestController**: `@Controller` + `@ResponseBody`. REST API용 컨트롤러에 사용됩니다.
- **@RequestMapping**: 요청 URL을 특정 메서드에 매핑합니다.
- **@GetMapping / @PostMapping**: HTTP 메서드별 전용 매핑 어노테이션입니다.
- **@RequestParam**: 쿼리 파라미터를 추출합니다.
- **@PathVariable**: URL 경로의 변수 값을 추출합니다.
- **@RequestBody**: 요청 본문(JSON 등)을 자바 객체로 변환합니다.

---

## 4. 데이터 전달 방식
- **Model**: View에 데이터를 전달하기 위한 객체입니다.
- **ModelAndView**: 데이터(Model)와 이동할 페이지(View) 정보를 한꺼번에 담습니다.

---

## 🔗 관련 링크
- [[Home]]
- [[Spring‐Framework‐개요]]
- [[RESTful‐API‐설계]]