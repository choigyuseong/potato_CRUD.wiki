# Location 헤더 정리

## 1. Location 헤더란?

* **역할**
  서버가 클라이언트에게 “이 요청으로 생성된(또는 이동된) 리소스의 URI”를 알려 주는 HTTP 응답 헤더입니다.

* **표현 예시**

  ```http
  Location: /users/gyu@example.com
  ```

---

## 2. 주요 사용 시나리오

### 2.1. 201 Created (리소스 생성)

* `POST` 요청으로 새 리소스를 만들 때
* 응답 상태 `201 Created` 와 함께 `Location` 헤더에 새 리소스 URI 포함

### 2.2. 3xx Redirect (리다이렉션)

* `301`, `302`, `307` 등 리다이렉션 상태 코드
* `Location` 헤더에 이동할 URL 안내 → 브라우저 또는 HTTP 클라이언트가 자동 이동

---

## 3. 장점 (Pros)

* **REST 관례 준수**
  클라이언트나 다른 서비스가 표준 방식으로 후속 URI를 인지 가능

* **런타임 유연성**
  URI 설계 변경이 생겨도 클라이언트는 헤더 값만 따르면 됨

* **HATEOAS 지원**
  “다음 가능한 액션”을 링크로 전달할 수 있어 유연한 API 설계 가능

* **테스트/자동화 편의**
  테스트나 자동화 툴에서 후속 리소스 URI를 헤더에서 바로 추출 가능

---

## 4. 단점 (Cons)

* **단순 웹앱에선 불필요**
  SPA나 SSR에서 프론트엔드가 흐름을 제어하므로 헤더는 필요 없음

* **코드 복잡도 증가**
  컨트롤러에서 `ResponseEntity.created(location)` 작성 필요

* **헤더 누락 가능성**
  개발자가 명시하지 않으면 실수로 빠질 수 있음

---

## 5. 사용하는 상황 (When to Use)

* 외부 또는 공용 REST API 제공 시
* 마이크로서비스 간 계약에서 리소스 URI 전달 필요할 때
* HATEOAS 스타일로 후속 작업 링크 제공할 때
* OpenAPI(Swagger) 문서에 `Location` 응답을 명시하고자 할 때

---

## 6. 사용하지 않는 상황 (When to Skip)

* 프론트엔드가 화면 흐름을 제어하는 SPA 또는 SSR 앱
* 빠른 개발이 필요한 학습·프로토타입 프로젝트
* 응답 본문만으로 충분하고 추가 GET 요청이 불필요할 때

---

## 7. 예시

### 7.1. 성공 응답 (201 Created + Location)

```http
POST /users HTTP/1.1
Content-Type: application/json

{
  "email": "foo@bar.com",
  "name": "Foo",
  "password": "pwd"
}

HTTP/1.1 201 Created
Location: /users/foo@bar.com
Content-Type: application/json

{
  "email": "foo@bar.com",
  "name": "Foo",
  "createdAt": "2025-05-12T14:30:00"
}
```

---

### 7.2. 오류 응답 (4xx + path)

```http
HTTP/1.1 409 Conflict
Content-Type: application/json

{
  "timestamp": "2025-05-12T13:45:00Z",
  "status": 409,
  "error": "Conflict",
  "message": "이미 등록된 이메일입니다.",
  "path": "/users"
}
```
