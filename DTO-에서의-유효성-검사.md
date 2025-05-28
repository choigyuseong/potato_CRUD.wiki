<html>
<body>
<!--StartFragment--><h1 data-pm-slice="1 1 []"><span>DTO 기반 입력값 검증 가이드</span></h1><h2><span>✅ 개요</span></h2><p><span>Spring Boot 백엔드 프로젝트에서 사용자로부터 전달받는 입력값은 </span><code><span>DTO</span></code><span> 클래스에서 검증하는 것이 일반적인 패턴입니다. 이 문서는 그 이유와 장점, 그리고 실무 적용 방식에 대해 설명합니다.</span></p><div><hr></div><h2><span>📌 DTO에서 검증하는 이유</span></h2><h3><span>1. </span><span><strong>단일 책임 원칙(SRP) 준수</strong></span></h3><ul data-spread="false"><li><p><span>각 계층이 자신의 책임에만 집중할 수 있도록 검증 로직을 명확히 분리합니다.</span></p><ul data-spread="false"><li><p><code><span>Controller</span></code><span>: 요청과 응답 처리 전담</span></p></li><li><p><code><span>DTO</span></code><span>: 입력값의 형식 및 구조적 유효성 검증 담당</span></p></li><li><p><code><span>Service</span></code><span>: 도메인과 관련된 비즈니스 검증 수행</span></p></li></ul></li><li><p><span>예를 들어 비밀번호 형식이나 이메일의 문법 검사는 DTO에서 처리하고, 중복 여부나 계좌 상태 등 도메인 관련 검증은 Service에서 처리함으로써 역할이 분리됩니다.</span></p></li><li><p><span>이로 인해 구조적 일관성과 테스트 용이성이 높아지며, 각 계층의 변경이 서로에게 영향을 덜 주게 됩니다.</span></p></li></ul><h3><span>2. </span><span><strong>코드의 가독성 및 유지보수성 향상</strong></span></h3><ul data-spread="false"><li><p><span>유효성 검사가 분산되지 않고 DTO에 모여 있어, 전체 규칙을 한눈에 파악 가능</span></p></li><li><p><span>조건 변경 시 DTO만 수정하면 됨</span></p></li></ul><h3><span>3. </span><span><strong>자동화된 오류 응답 처리</strong></span></h3><ul data-spread="false"><li><p><code><span>@Valid</span></code><span>, </span><code><span>@Validated</span></code><span> 사용 시 Spring이 자동으로 검증 수행</span></p></li><li><p><span>실패 시 </span><code><span>MethodArgumentNotValidException</span></code><span> 발생 → 예외 핸들링 구조와 연동 가능</span></p></li></ul><div><hr></div><h2><span>🚀 사용 예시</span></h2><pre><code><span>@Getter
@NoArgsConstructor
@AllArgsConstructor
@Builder
public class UserCreateRequestDto {

    @NotBlank
    @Size(min = 4, max = 10, message = "최소 4글자, 최대 10글자 제한입니다.")
    private String username;

    @NotBlank
    @ValidPassword
    @Size(min = 8, max = 20, message = "최소 8글자, 최대 20글자 제한입니다.")
    private String password;

    @NotBlank
    @Email(message = "올바른 이메일 형식이 아닙니다.")
    private String email;

    @NotBlank
    @Pattern(regexp = "^010-\\d{4}-\\d{4}$", message = "전화번호는 010-XXXX-XXXX 형식이어야 합니다.")
    private String phoneNumber;
}</span></code></pre><div><hr></div><h2><span>✅ 실무에서의 적용 방식</span></h2><h3><span>프론트엔드 vs 백엔드 검증 분담</span></h3>
항목 | 프론트 | 백엔드 DTO 검증
-- | -- | --
필수 입력 | ✔️ | ✔️
형식 제한 (@Pattern, @Email) | ✔️ | ✔️
길이 제한 (@Size) | ✔️ | ✔️
비밀번호 복잡성 | ✔️ | ✔️ (@ValidPassword)
DB 중복 검사 | ❌ | ✔️ (Service에서 처리)

<div><hr></div><h2><span>🛠 예외 처리 방식</span></h2><p><span>Spring에서는 </span><code><span>@Valid</span></code><span>를 통해 발생하는 유효성 검사 실패를 </span><code><span>@ControllerAdvice</span></code><span>로 통합 처리하는 것이 일반적입니다.</span></p><h3><span>📌 예시 코드</span></h3><pre><code><span>@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity&lt;Map&lt;String, String&gt;&gt; handleValidationExceptions(MethodArgumentNotValidException ex) {
        Map&lt;String, String&gt; errors = new HashMap&lt;&gt;();
        ex.getBindingResult().getFieldErrors().forEach(error -&gt;
            errors.put(error.getField(), error.getDefaultMessage())
        );
        return ResponseEntity.badRequest().body(errors);
    }

    @ExceptionHandler(CustomBusinessException.class)
    public ResponseEntity&lt;String&gt; handleCustomBusinessException(CustomBusinessException ex) {
        return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(ex.getMessage());
    }
}</span></code></pre><h3><span>📎 설명</span></h3><ul data-spread="false"><li><p><span>DTO 검증 실패는 </span><code><span>MethodArgumentNotValidException</span></code><span>으로 처리</span></p></li><li><p><span>서비스 계층의 도메인/비즈니스 예외는 </span><code><span>CustomBusinessException</span></code><span>과 같은 커스텀 예외 처리</span></p></li></ul><div><hr></div><h2><span>📎 참고 사항</span></h2><ul data-spread="false"><li><p><span>DTO 검증은 보안 목적이 아닌 </span><span><strong>데이터 유효성</strong></span><span>을 보장하는 수단입니다.</span></p></li><li><p><span>최종적인 보안/무결성 검사는 반드시 </span><code><span>Service</span></code><span> 계층에서 이중 검증이 필요합니다.</span></p></li></ul><div><hr></div><h2><span>✅ 결론</span></h2><p><span>DTO 기반 입력값 검증은 구조적이고 일관된 백엔드 설계를 가능하게 합니다. 이는 유지보수, 확장성, 협업에 있어 매우 중요한 이점입니다.</span></p><blockquote><p><span>백엔드에서 유효성 검사는 </span><span><strong>선택이 아닌 필수</strong></span><span>입니다.</span></p></blockquote><p></p><!--EndFragment-->
</body>
</html>