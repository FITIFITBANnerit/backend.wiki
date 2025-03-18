### 1. 커밋 메시지 기본 구조
<p>✅ <strong>커밋 메시지 형식:</strong></p>
<pre><code>&lt;타입&gt;(&lt;범위&gt;): &lt;변경 내용&gt;

설명 (선택)
</code></pre>
<hr>
<h3><strong>2. 커밋 타입 정의</strong></h3>

타입 | 설명
-- | --
feat | 새로운 기능 추가
fix | 버그 수정
refactor | 코드 리팩토링 (기능 변화 없음)
style | 코드 스타일 변경 (포맷팅, 주석 등)
docs | 문서 추가/수정 (README, API 문서 등)
test | 테스트 코드 추가/수정
chore | 빌드 설정, 패키지 변경 등
perf | 성능 개선
ci | CI/CD 관련 설정 변경
revert | 이전 커밋을 되돌림


<hr>
<h3><strong>3. 커밋 메시지 작성 규칙</strong></h3>
<p>✅ <strong>제목(첫 줄) 규칙:</strong></p>
<ol>
<li>동사 원형 사용 (<code>추가함</code> ❌ → <code>추가</code> ⭕)</li>
<li>첫 글자는 소문자 (<code>Fix</code> ❌ → <code>fix</code> ⭕)</li>
<li>문장 끝에 마침표(<code>.</code>) 쓰지 않기 (<code>추가.</code> ❌ → <code>추가</code> ⭕)</li>
<li>한글 또는 영어 사용 가능 (<code>feat: 로그인 기능 추가</code> 또는 <code>feat: add login feature</code>)</li>
<li>범위(Scope)는 선택사항</li>
</ol>
<p>✅ <strong>본문(설명) 규칙:</strong></p>
<ul>
<li><strong>어떤 변경을 했는지 한 줄씩 bullet point (-)로 정리</strong></li>
<li><strong>&quot;왜&quot; 변경했는지도 추가하면 좋음</strong></li>
<li><strong>본문은 한 줄 띄워서 작성</strong></li>
</ul>
<p>✅ <strong>예제:</strong></p>
<pre><code>fix(user): 프로필 이미지 업로드 시 발생하는 NPE 수정

- MultipartFile이 null일 경우 기본 이미지 적용
- 관련 예외 처리를 추가하여 안정성 강화
- 기존 코드에서 발생했던 edge case 해결
</code></pre>
<!-- notionvc: 127cd853-2b67-4dfa-ac05-6c9581c21113 --><!--EndFragment-->
</body>
</html>
