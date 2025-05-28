<html>
<body>
<!--StartFragment--><h1 data-pm-slice="1 1 []"><span>HTTP 응답 구성 가이드</span></h1><h2><span>✅ 개요</span></h2><p><span>RESTful API에서 HTTP 응답의 구성은 클라이언트와의 원활한 통신을 위한 핵심 요소입니다. 이 문서는 HTTP 응답의 구조를 헤더와 바디로 구분하여 설명하며, 특히 예외 처리 시 어떤 방식으로 응답을 구성하는 것이 실무적으로 바람직한지를 중점적으로 다룹니다.</span></p><div><hr></div><h2><span>📦 HTTP 응답 기본 구조</span></h2><p><span>HTTP 응답은 다음의 세 가지 주요 구성 요소로 이루어집니다:</span></p><h3><span>1. </span><span><strong>상태 라인 (Status Line)</strong></span></h3><ul data-spread="false"><li><p><span>예: </span><code><span>HTTP/1.1 200 OK</span></code></p></li><li><p><span>상태 코드 (200, 201, 204, 400, 401, 403, 404, 500 등)와 상태 메시지 포함</span></p></li></ul><h3><span>2. </span><span><strong>헤더 (Headers)</strong></span></h3><ul data-spread="false"><li><p><code><span>Content-Type</span></code><span>: 응답 데이터 형식 (</span><code><span>application/json</span></code><span> 등)</span></p></li><li><p><code><span>Content-Length</span></code><span>: 응답 본문의 크기</span></p></li><li><p><code><span>WWW-Authenticate</span></code><span>: 인증 실패(401) 시 포함됨</span></p></li><li><p><span>캐시, CORS 관련 헤더 등도 여기에 포함됨</span></p></li></ul><h3><span>3. </span><span><strong>본문 (Body)</strong></span></h3><ul data-spread="false"><li><p><span>일반적으로 JSON 형식 사용</span></p></li><li><p><span>요청 결과나 에러 메시지를 포함</span></p></li></ul><div><hr></div><h2><span>✅ 성공 응답 시 구성 (실무 예시)</span></h2><h3><span>📌 자주 사용하는 HTTP 상태 코드</span></h3>
코드 | 의미 | 사용 예
-- | -- | --
200 OK | 일반적인 요청 성공 | GET, PUT 등 요청 결과 반환
201 Created | 리소스 생성 성공 | POST 요청으로 사용자, 게시글 등 생성 시
204 No Content | 응답 본문 없음 | DELETE 요청 등 성공하되 반환할 데이터 없을 때

<h3><span>📌 응답 예시</span></h3><h4><span>1. 사용자 등록 성공 (201 Created)</span></h4><pre><code><span>HTTP/1.1 201 Created
Content-Type: application/json

{
  "id": 101,
  "username": "newuser",
  "email": "user@example.com"
}</span></code></pre><h4><span>2. 삭제 성공 (204 No Content)</span></h4><pre><code><span>HTTP/1.1 204 No Content
Content-Length: 0</span></code></pre><blockquote><p><span>실무에서는 </span><code><span>POST</span></code><span> 요청 후에는 생성된 리소스를 URI로 Location 헤더에 담아주기도 합니다:</span></p></blockquote><pre><code><span>Location: /api/users/101</span></code></pre><div><hr></div><h2><span>🚨 예외 처리 시 HTTP 응답 구성</span></h2><p><span>실무에서는 예외 발생 시에도 클라이언트가 일관된 형식으로 응답을 받을 수 있도록 하기 위해 </span><span><strong>표준화된 에러 응답 포맷</strong></span><span>을 사용합니다.</span></p><h3><span>✅ 응답 예시 (Validation 실패, 인증 실패 등)</span></h3><pre><code><span>{
  "status": 401,
  "code": "1200",
  "message": "Invalid JWT token"
}</span></code></pre><h3><span>필드 설명</span></h3><ul data-spread="false"><li><p><code><span>status</span></code><span>: HTTP 상태 코드 (예: 400, 401, 403, 500 등)</span></p></li><li><p><code><span>code</span></code><span>: 비즈니스 에러 코드 (애플리케이션 내부에서 관리)</span></p></li><li><p><code><span>message</span></code><span>: 사용자에게 제공할 오류 설명</span></p></li></ul><blockquote><p><code><span>status</span></code><span>는 HTTP 헤더에도 존재하지만, JSON body 내에서도 중복 포함하는 것이 실무에서 일반적인 방식입니다. 이는 클라이언트가 JSON만 보고도 상태를 해석할 수 있게 하기 위함입니다.</span></p></blockquote><h3><span>✅ HTTP Header 예시</span></h3><ul data-spread="false"><li><p><code><span>Content-Type: application/json</span></code></p></li><li><p><code><span>Content-Length: 123</span></code></p></li><li><p><code><span>WWW-Authenticate: Bearer</span></code><span> (401 인증 실패 시)</span></p></li></ul><div><hr></div><h2><span>🎯 실무 권장 사항</span></h2><ul data-spread="false"><li><p><span>모든 예외는 공통 </span><code><span>ErrorResponse</span></code><span> 형태로 응답</span></p></li><li><p><code><span>@ControllerAdvice</span></code><span> + </span><code><span>@ExceptionHandler</span></code><span> 조합으로 처리 일관성 유지</span></p></li><li><p><code><span>ErrorCode</span></code><span>를 enum으로 관리하여 코드, 메시지, HTTP 상태를 통일</span></p></li><li><p><span>클라이언트는 </span><code><span>code</span></code><span> 기반으로 처리하고, 메시지는 사용자용으로 사용</span></p></li><li><p><span>성공 응답 시에도 적절한 상태 코드 (201, 204 등)를 명확히 설정</span></p></li></ul><div><hr></div><h2><span>✅ 결론</span></h2><p><span>HTTP 응답 구성은 API 설계의 핵심입니다. 특히 예외 응답은 단순한 오류 표시를 넘어서, 클라이언트와 명확하게 통신할 수 있도록 구조화되어야 합니다. 실무에서는 응답 헤더와 바디를 일관되게 설계하고, 예외 및 성공 응답 모두 의미 있는 상태 코드와 구조로 응답하는 것이 가장 바람직한 방식입니다.</span></p><p></p><!--EndFragment-->
</body>
</html>