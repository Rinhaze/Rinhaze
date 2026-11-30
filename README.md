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
      <h3>🔥 <a href="https://github.com/JinsuBae2/saferoute">SafeRoute</a></h3>
      <img src="https://img.shields.io/badge/%ED%8C%80%205%EB%AA%85%20%C2%B7%20AI%20%EB%8B%B4%EB%8B%B9-c0a5f5?style=flat-square&labelColor=161b22" alt="팀 5명 · AI 담당" />
      <p><em>Evacuation guidance that follows the fire.</em></p>
      <p>화재 영상을 추론해 대피 유도등 방향을 바꾸는 제어 시스템.<br>실제 영상 추론 파이프라인, 모델·정답 동결 후 평가,<br>설명이 실패해도 제어가 멈추지 않는 Bedrock 설명 API.</p>
      <p><img src="https://img.shields.io/badge/Python-161b22?style=flat-square&logo=python&logoColor=white" alt="Python" /> <img src="https://img.shields.io/badge/ONNX%20Runtime-161b22?style=flat-square&logo=onnx&logoColor=white" alt="ONNX Runtime" /> <img src="https://img.shields.io/badge/AWS%20Bedrock-161b22?style=flat-square&logo=amazonwebservices&logoColor=white" alt="AWS Bedrock" /> <img src="https://img.shields.io/badge/FastAPI-161b22?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" /></p>
      <a href="https://github.com/JinsuBae2/saferoute"><img src="https://img.shields.io/badge/%EC%A0%80%EC%9E%A5%EC%86%8C%20%E2%86%92-c0a5f5?style=flat-square&labelColor=161b22" alt="저장소 →" /></a>&nbsp;<a href="https://github.com/JinsuBae2/saferoute/commits/develop?author=Rinhaze"><img src="https://img.shields.io/badge/%EB%82%B4%20%EC%BB%A4%EB%B0%8B%20%E2%86%92-c0a5f5?style=flat-square&labelColor=161b22" alt="내 커밋 →" /></a>
    </td>
    <td width="50%" valign="top">
      <h3>🧭 <a href="https://github.com/Rinhaze/ai-incident-copilot">AI Incident Copilot</a></h3>
      <img src="https://img.shields.io/badge/%EA%B0%9C%EC%9D%B8%20%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-c0a5f5?style=flat-square&labelColor=161b22" alt="개인 프로젝트" />
      <p><em>Logs grouped, causes cited.</em></p>
      <p>여러 서비스 로그를 정규화·fingerprint로 같은 장애로 묶고<br>근거와 함께 보여주는 대시보드. LLM 요약은 strict JSON<br>스키마와 log ID 인용을 모두 통과해야 표시.</p>
      <p><img src="https://img.shields.io/badge/Python-161b22?style=flat-square&logo=python&logoColor=white" alt="Python" /> <img src="https://img.shields.io/badge/FastAPI-161b22?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" /> <img src="https://img.shields.io/badge/SQLAlchemy-161b22?style=flat-square&logo=sqlalchemy&logoColor=white" alt="SQLAlchemy" /> <img src="https://img.shields.io/badge/React-161b22?style=flat-square&logo=react&logoColor=white" alt="React" /></p>
      <a href="https://github.com/Rinhaze/ai-incident-copilot"><img src="https://img.shields.io/badge/%EC%A0%80%EC%9E%A5%EC%86%8C%20%E2%86%92-c0a5f5?style=flat-square&labelColor=161b22" alt="저장소 →" /></a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🎟️ <a href="https://github.com/Rinhaze/seatsync-reservation">SeatSync</a></h3>
      <img src="https://img.shields.io/badge/%EA%B0%9C%EC%9D%B8%20%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-c0a5f5?style=flat-square&labelColor=161b22" alt="개인 프로젝트" />
      <p><em>One seat, one winner.</em></p>
      <p>낙관적 락·Idempotency-Key·대기열 승급·transactional outbox로<br>중복 예약을 막는 좌석 예약 시스템.<br>100개 동시 선점 요청에 정확히 10건만 성공.</p>
      <p><img src="https://img.shields.io/badge/Java%2021-161b22?style=flat-square&logo=openjdk&logoColor=white" alt="Java 21" /> <img src="https://img.shields.io/badge/Spring%20Boot-161b22?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot" /> <img src="https://img.shields.io/badge/JPA-161b22?style=flat-square&logo=hibernate&logoColor=white" alt="JPA" /> <img src="https://img.shields.io/badge/PostgreSQL-161b22?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" /></p>
      <a href="https://github.com/Rinhaze/seatsync-reservation"><img src="https://img.shields.io/badge/%EC%A0%80%EC%9E%A5%EC%86%8C%20%E2%86%92-c0a5f5?style=flat-square&labelColor=161b22" alt="저장소 →" /></a>
    </td>
    <td width="50%" valign="top">
      <h3>🏢 <a href="https://github.com/ync-capstone-desgin/hkagri-supplier">hkagri-supplier</a></h3>
      <img src="https://img.shields.io/badge/%EC%BA%A1%EC%8A%A4%ED%86%A4%203%EB%AA%85%20%C2%B7%20%EB%B0%B1%EC%97%94%EB%93%9C%C2%B7%ED%99%94%EB%A9%B4-c0a5f5?style=flat-square&labelColor=161b22" alt="캡스톤 3명 · 백엔드·화면" />
      <p><em>Built for a real company.</em></p>
      <p>한국농산 협력업체 계약·인증 관리 시스템. 담당자 미팅으로<br>요구사항을 정리한 산학협력 캡스톤. 승인 대기 회원가입,<br>관리자 권한 반영, 자료·파일 관리 담당.</p>
      <p><img src="https://img.shields.io/badge/Spring%20Boot-161b22?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot" /> <img src="https://img.shields.io/badge/PostgreSQL-161b22?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" /> <img src="https://img.shields.io/badge/Flyway-161b22?style=flat-square&logo=flyway&logoColor=white" alt="Flyway" /> <img src="https://img.shields.io/badge/React-161b22?style=flat-square&logo=react&logoColor=white" alt="React" /></p>
      <a href="https://github.com/ync-capstone-desgin/hkagri-supplier"><img src="https://img.shields.io/badge/%EC%A0%80%EC%9E%A5%EC%86%8C%20%E2%86%92-c0a5f5?style=flat-square&labelColor=161b22" alt="저장소 →" /></a>&nbsp;<a href="https://github.com/ync-capstone-desgin/hkagri-supplier/commits/develop?author=Rinhaze"><img src="https://img.shields.io/badge/%EB%82%B4%20%EC%BB%A4%EB%B0%8B%20%E2%86%92-c0a5f5?style=flat-square&labelColor=161b22" alt="내 커밋 →" /></a>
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
