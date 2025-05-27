# 🔐 Spring Security + JWT 인증 구조 및 CustomUserDetails 설계 정리

---

## ✅ 전체 인증 흐름 요약

1. **회원가입**
    - `/signup` 요청은 `SecurityConfig`의 화이트리스트에 포함되어 있음
    - JWT 인증 필터에 의해 필터링되지 않음
    - 사용자 정보가 DB(User 엔티티)에 저장됨

2. **로그인**
    - 사용자가 이메일/비밀번호 입력
    - DB에서 사용자 조회 후, 비밀번호 일치 시 로그인 성공
    - `CustomUserDetails` 생성 → Spring Security가 내부적으로 사용
    - AccessToken / RefreshToken 발급
    - RefreshToken은 DB에 저장

3. **로그인 이후 요청**
    - 클라이언트가 JWT AccessToken을 Authorization 헤더에 담아 요청
    - `JwtAuthenticationFilter`가 요청을 가로채고 JWT 파싱
    - JWT 안의 이메일로 사용자 정보 재조회 (`UserDetailsService`)
    - `CustomUserDetails` 재생성 → `SecurityContextHolder`에 저장
    - 컨트롤러에서 `@AuthenticationPrincipal User user`로 현재 로그인 유저 사용 가능

---

## ✅ SecurityContext 란?

| 항목 | 설명 |
|------|------|
| 개념 | 인증된 사용자 정보를 저장하는 Spring Security의 저장소 |
| 저장 위치 | `SecurityContextHolder` (ThreadLocal 기반) |
| 저장 내용 | `Authentication` 객체 (→ principal에 `CustomUserDetails`) |
| 지속 시간 | 요청 단위 (Stateless 환경에서는 요청마다 다시 설정됨) |
| 클라이언트 접근 | ❌ 직접 접근 불가능, 서버 내부에서만 사용 |

---

## ✅ CustomUserDetails는 DB에 저장되나요?

- ❌ 아니요. `CustomUserDetails`는 DB에 저장되지 않습니다.
- 로그인 시 또는 JWT 인증 시점에 **일시적으로 메모리에서 생성**됩니다.
- 이 객체는 `Authentication`의 `principal`로 저장되어 인증 상태를 나타냅니다.

---

## ✅ 왜 CustomUserDetails에 User 엔티티를 저장했는가?

| 이유 | 설명 |
|------|------|
| 코드 간결성 | `@AuthenticationPrincipal User user`로 바로 사용 가능 |
| 성능 | 사용자 정보를 매 요청마다 DB에서 조회하지 않아도 됨 |
| 테스트 | Mocking이 간단함 |
| 도메인 처리 | 주문, 잔액, 수익률 등 `User` 정보가 필요한 도메인 로직에 유리 |

---

## ❗ 대안: 최소 정보만 저장하고 매번 DB 조회?

### 장점
- 항상 최신 사용자 정보 사용 가능
- 민감 정보 노출 최소화
- SecurityContext가 가벼움

### 단점
- 매 요청마다 DB 조회 → 성능 부담
- 코드 중복 (`userRepository.findByEmail()` 등)
- 테스트 복잡도 증가

### 정리
- 실무에서도 두 방식 모두 사용됨
- 지금 프로젝트처럼 도메인과 연동이 많은 경우에는 **User를 저장하는 방식이 더 실용적**

---

## ✅ 프론트엔드는 SecurityContext를 다룰 수 있나?

- ❌ 아님. `SecurityContext`는 **서버 내부 전용 인증 저장소**
- 프론트는 AccessToken만 저장하고, 요청 시 Authorization 헤더로 전달
- 서버는 매 요청마다 JWT 파싱 → 사용자 복원 → SecurityContext에 인증 정보 저장

---

## ✅ 결론 요약

> CustomUserDetails는 사용자 인증 상태를 나타내는 일시적 객체이며,  
> DB에는 저장되지 않고 요청 처리 중에만 사용됩니다.  
> 도메인 중심 서비스에서는 `User` 객체를 담는 방식이 더 실용적이고 효율적입니다.
