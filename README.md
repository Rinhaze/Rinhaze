# 조대성 · Rinhaze

**AI · 백엔드 개발자 (신입)** — 모델과 서버의 동작을 수치와 실패 사례까지 기록하며 만듭니다.

영상 추론 파이프라인과 LLM 설명 API를 실제 서버에서 검증했고, 동시성 제어가 필요한 백엔드를 Spring Boot와 FastAPI로 구현했습니다.
Codex·Claude Code 같은 AI 코딩 도구를 적극적으로 쓰되, 결과는 테스트·하네스·평가 동결로 직접 검증합니다.

📧 haze3121@naver.com

---

### Project

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/JinsuBae2/saferoute">SafeRoute</a></h3>
      <p><strong>Evacuation guidance that follows the fire.</strong></p>
      <p>화재 영상을 추론해 대피 유도등 방향을 바꾸는 제어 시스템.<br>팀 5명 중 AI 담당 — 추론 파이프라인, 평가 동결, Bedrock 설명 API.</p>
      <p><code>Python</code> <code>ONNX Runtime</code><br><code>AWS Bedrock</code> <code>FastAPI</code></p>
      <a href="https://github.com/JinsuBae2/saferoute">저장소 보기</a> · <a href="https://github.com/JinsuBae2/saferoute/commits/develop?author=Rinhaze">내 커밋</a>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Rinhaze/ai-incident-copilot">AI Incident Copilot</a></h3>
      <p><strong>Logs grouped, causes cited.</strong></p>
      <p>여러 서비스 로그를 같은 장애로 묶고 근거와 함께 보여주는 대시보드.<br>LLM 요약은 strict JSON 스키마와 log ID 인용을 통과해야 표시.</p>
      <p><code>Python</code> <code>FastAPI</code><br><code>SQLAlchemy</code> <code>React</code></p>
      <a href="https://github.com/Rinhaze/ai-incident-copilot">저장소 보기</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Rinhaze/seatsync-reservation">SeatSync</a></h3>
      <p><strong>One seat, one winner.</strong></p>
      <p>낙관적 락·Idempotency-Key·대기열 승급·transactional outbox.<br>100개 동시 선점 요청에 정확히 10건만 성공.</p>
      <p><code>Java 21</code> <code>Spring Boot 3.5</code><br><code>JPA</code> <code>PostgreSQL</code></p>
      <a href="https://github.com/Rinhaze/seatsync-reservation">저장소 보기</a>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/ync-capstone-desgin/hkagri-supplier">hkagri-supplier</a></h3>
      <p><strong>Built for a real company.</strong></p>
      <p>한국농산 협력업체 계약·인증 관리 시스템. 산학협력 캡스톤.<br>승인 대기 회원가입, 관리자 권한 반영, 자료·파일 관리.</p>
      <p><code>Spring Boot</code> <code>PostgreSQL</code><br><code>Flyway</code> <code>React</code></p>
      <a href="https://github.com/ync-capstone-desgin/hkagri-supplier">저장소 보기</a> · <a href="https://github.com/ync-capstone-desgin/hkagri-supplier/commits/develop?author=Rinhaze">내 커밋</a>
    </td>
  </tr>
</table>

### 기술

<img src="https://skillicons.dev/icons?i=python,fastapi,java,spring,postgresql,docker,react,ts,aws,githubactions&theme=dark" alt="Python, FastAPI, Java, Spring, PostgreSQL, Docker, React, TypeScript, AWS, GitHub Actions" />

- **주력**: Python · FastAPI · Java 21 · Spring Boot · JPA · PostgreSQL
- **AI**: ONNX Runtime 추론, 사건 단위 평가 지표(정밀도·재현율·지연), AWS Bedrock, LLM 출력 스키마 검증
- **경험**: React · TypeScript · Docker Compose · GitHub Actions · Android(Java, Retrofit, FCM)

---

<sub>영남이공대학교 소프트웨어융합과 · 2027년 2월 졸업 예정</sub>
