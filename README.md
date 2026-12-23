<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/park990/park990/main/profile-banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/park990/park990/main/profile-banner-light.svg">
  <img alt="박재윤 Jaeyoon Park, AI Engineer. 공공 자료와 문서를 데이터셋으로 만들고 모델과 LLM 리포트를 실험으로 검증합니다." src="https://raw.githubusercontent.com/park990/park990/main/profile-banner-light.svg" width="100%">
</picture>

<br>

공공 자료와 문서를 데이터셋으로 만들고, 그 위에 올린 모델과 LLM 리포트가 맞는지 실험으로 다시 확인해 왔습니다. 항공산업공학을 전공하고 Java 풀스택 과정 1,040시간과 자연어처리 과정 343시간을 거쳐 개발로 옮겨 왔습니다. 아래에는 고친 뒤에 내려간 숫자도 그대로 적었습니다.

<a href="mailto:rhkgkrwk2008@naver.com">rhkgkrwk2008@naver.com</a> &nbsp;|&nbsp; <a href="https://huggingface.co/park990">Hugging Face</a> &nbsp;|&nbsp; <a href="https://github.com/2026-StructVerify-Lab/structverify">StructVerify-Lab 저장소</a>

## 프로젝트

<table>
<tr>
<th width="27%" align="left">프로젝트</th>
<th align="left">한 일과 결과</th>
</tr>
<tr>
<td valign="top">
<b>재개발 스캐너</b><br>
<sub>서울 재개발 분석 서비스<br>2026.06 ~ 현재<br>1인 개발, 사이드 프로젝트<br>중소벤처기업부 창업 오디션<br>1라운드 선정(경쟁률 14:1)<br>저장소 비공개</sub>
</td>
<td valign="top">
<ul>
<li>서울 필지 약 <b>90만 개</b>의 공공 자료로 모델 두 개를 학습하고, LLM 리포트와 지도 화면, 웹 배포까지 이어 만들었습니다. 지금은 초대제 베타입니다.</li>
<li>고시문 3,409쪽에서 값이 적힌 쪽을 찾는 검색을 만들었습니다. 만들 때 쓰지 않은 구역의 90문항에서 첫 결과가 맞은 것이 낱말 검색 <b>18개</b>에서 <b>76개</b>로 늘었습니다. 서비스에는 아직 붙이지 않았습니다.</li>
<li>주변 어디까지 같이 묶일지 그리는 모델은 첫 판이 이웃 블록만 더한 단순한 방법보다 못했습니다(IoU 0.20, 단순 0.35). 학습 단위를 필지 쌍에서 블록으로 바꿔 <b>0.53</b>(단순 0.35)으로 올렸고, 잘못된 정답을 뺀 지금 판은 95곳에서 <b>0.58</b>(단순 0.38)입니다. 미리 정한 합격선 0.60에는 못 미쳐, 경계를 맞힌다고 하지 않고 가능성을 네 단계 색과 출발선으로 보여 줍니다.</li>
<li>법정 요건 계산은 행정청이 노후와 양호를 직접 판정한 건물 560동과 견줘 <b>549동</b>이 같았고, 노후인데 놓친 건물은 없었습니다. 어긋난 11동은 모두 기준 햇수를 막 넘긴 건물이었습니다.</li>
<li>건물 유무만 봐도 답이 보이던 라벨을 새로 만들고 다시 학습했습니다. 같은 평가셋 493,221필지의 PR-AUC가 <b>0.3426에서 0.1453</b>으로 내려갔고, 이 값을 새 기준으로 삼았습니다.</li>
<li>리포트의 숫자와 표는 코드가 정하고 LLM은 문장만 씁니다. 자동 검사를 통과한 리포트에서 빈 절 <b>23개</b>를 직접 찾아 검사를 고쳤습니다.</li>
<li>규칙을 더한 뒤 느려진 모델 API(p95 94ms에서 195ms)를 같은 요청 2,000건으로 재서 <b>95ms</b>로 되돌렸습니다. 한도를 넘긴 DB 전송량은 요청 기록에서 원인을 찾아, 화면이 한 번에 읽는 양을 19.5MB에서 <b>0.15MB</b>로 줄였습니다.</li>
<li>일을 나누는 오케스트레이터와 결과를 다시 재는 감사 에이전트를 따로 두고 개발합니다. 되풀이되는 실수는 훅으로 옮겨 도구를 부르기 전에 막습니다.</li>
</ul>
<code>Python</code> <code>XGBoost</code> <code>FastAPI</code> <code>PostgreSQL</code> <code>React</code> <code>Claude&nbsp;API</code> <code>Claude&nbsp;Code</code>
</td>
</tr>
<tr>
<td valign="top">
<b><a href="https://github.com/2026-StructVerify-Lab/structverify">StructVerify-Lab</a></b><br>
<sub>공공 통계 기반 수치 검증 플랫폼<br>Clabi, 2026.04 ~ 2026.08<br>4인 팀<br>멋쟁이사자처럼 NLP 과정<br>6팀 중 최우수상</sub>
</td>
<td valign="top">
<ul>
<li>기사 속 수치 주장을 KOSIS 공식 통계와 대조하는 플랫폼입니다. 통계표 적재와 검색, 통계표를 거르는 규칙, 판정 규칙 시험, LLM 호출 기록과 조회 API, 배포를 만들었습니다.</li>
<li>통계표 <b>262,783건</b>에 1024차원 임베딩을 붙여 적재하고, 키워드와 임베딩을 섞은 하이브리드 검색과 매칭 필터를 만들었습니다.</li>
<li>프레임워크 없이 짠 ReAct 에이전트에서 주장을 한 번에 세 개까지 함께 검증하게 했고, 429 응답은 간격을 늘려 다시 시도하게 했습니다.</li>
<li>수치를 단위와 연도, 허용 오차로 비교하는 판정 규칙을 만들었고, 이 규칙은 서비스의 코드 판정 엔진에 들어갔습니다.</li>
</ul>
<details>
<summary>나머지 한 일</summary>
<ul>
<li>초기 baseline 파이프라인 구현 (<code>tools/factcheck_test</code> v3부터 v7)</li>
<li>EAV와 parent_path 계층 구조로 도메인에 묶이지 않는 스키마 설계 (4테이블)</li>
<li>팀원마다 같은 DB 환경을 띄우도록 pgvector가 들어간 PostgreSQL 16을 Docker Compose로 구성하고, DB 연결과 테이블 생성 코드 작성</li>
<li>표 매칭 필터 네 가지: 국제기구, 장래추계, 해외 지역, 세부 대상</li>
<li>추출 프롬프트에 예보와 전망, 순위만 말한 표현, 외국 기관 수치는 뽑지 않는 기준을 넣고, 시험용 글 하나에서 판정으로 넘어가는 주장이 9개에서 5개가 된 것을 확인</li>
<li>GitHub Actions로 AWS EC2에 배포(nginx, pm2), 프런트가 밖에서 열리지 않던 문제를 nginx와 환경 변수 설정에서 수정</li>
</ul>
</details>
<code>NCP&nbsp;HyperCLOVA&nbsp;X</code> <code>Pydantic</code> <code>PostgreSQL</code> <code>pgvector</code> <code>FastAPI</code> <code>Docker</code> <code>AWS&nbsp;EC2</code> <code>GitHub&nbsp;Actions</code>
</td>
</tr>
<tr>
<td valign="top">
<b><a href="https://github.com/yeseul-kim01/2026-Text2Graph">Text2Graph</a></b><br>
<sub>문서 수준 관계 추출<br>2026.04, 4인 팀<br>Stage 2(ATLOP + DREEAM)<br>학습과 평가 담당<br><a href="https://huggingface.co/park990/text2graph-docred-atlop">모델 카드</a></sub>
</td>
<td valign="top">
<ul>
<li>DocRED 관계 추출에서 팀 코드를 ATLOP 논문의 정의와 대조해 두 곳을 고쳤습니다. BCE 손실을 임계값 클래스 기준의 순위 손실로 바꿨고, 0.5로 자르던 평가를 모델이 배운 임계값으로 고쳤습니다. 바꾼 손실은 정답 관계가 여러 개인 쌍에서 논문의 식과 값이 다르고, 그 차이는 모델 카드에 적어 두었습니다.</li>
<li>평가를 고친 뒤 같은 가중치의 Dev F1이 <b>56.64%에서 60.71%</b>가 됐습니다. 모델이 나아진 몫이 아니라 잘못 매기던 점수가 바로잡힌 몫입니다.</li>
<li>손실을 바꿔 처음부터 다시 학습한 V2는 59.25%로, 다시 잰 V1보다 1.46%p 낮습니다. 세 값 모두 모델 카드에 공개했습니다.</li>
<li>Dev 998개 문서에서 뽑은 관계 10,494개를 NetworkX 그래프로 확인했습니다. 관계별로 보면 글에 명시된 관계는 80%에서 90%, 상식으로 추론해야 하는 관계는 0%에서 12.5%였습니다.</li>
</ul>
<code>PyTorch</code> <code>Hugging&nbsp;Face</code> <code>BERT</code> <code>NetworkX</code>
</td>
</tr>
</table>

## 그 밖의 작업

<table>
<tr>
<th width="27%" align="left">프로젝트</th>
<th align="left">한 일</th>
</tr>
<tr>
<td valign="top">
<b><a href="https://github.com/ljhljh0703-cmd/Medical-Chatbot">의료 도메인 챗봇</a></b><br>
<sub>RAG 기반 의학 질의응답<br>2026.04, 4인 팀</sub>
</td>
<td valign="top">의학 텍스트 3,447개를 약 27,000개 조각으로 나눠 검색해 답하는 RAG를 구성했습니다. 객관식 995문항 자동 평가를 만들어 RAG를 붙인 뒤 정답률이 65.4%에서 63.1%로 내려간 것을 찾았습니다. 오답을 열어 보니 질문과 무관한 문서가 검색 상위에 섞여 있었습니다.</td>
</tr>
<tr>
<td valign="top">
<b><a href="https://github.com/park990/teamJ">Booming</a></b><br>
<sub>모임과 1:1 대화 커뮤니티(모바일)<br>2025.11 ~ 2026.01, 3인 팀</sub>
</td>
<td valign="top">카카오 로그인과 토큰 재발급, 게시판의 REST API를 Spring Boot로 만들고 Flutter 화면까지 이었습니다. 토큰을 새로 낼 때마다 리프레시 토큰도 함께 바꾸고, Redis에 둔 값과 다르면 거절합니다.</td>
</tr>
<tr>
<td valign="top">
<b><a href="https://github.com/wlsksekf/hire-picker/tree/jaeyoon">HirePicker</a></b><br>
<sub>채용 공고 검색 서비스(웹)<br>2025.10 ~ 2025.11, 5인 팀</sub>
</td>
<td valign="top">공고 검색과 즐겨찾기, 고객 문의와 답변 API, 실시간 채팅을 만들었습니다. 채팅은 메시지를 DB에 저장한 뒤 Redis로 발행하고, 구독한 서버가 WebSocket(STOMP)으로 방에 보냅니다.</td>
</tr>
<tr>
<td valign="top">
<b><a href="https://github.com/CodeGlove/-SIST-Project2-HighwayRestInfo/tree/jaeyoon">HighWay Guide</a></b><br>
<sub>고속도로 통합정보 플랫폼<br>2025.07 ~ 2025.08, 5인 팀</sub>
</td>
<td valign="top">첫 팀 프로젝트로, Spring 없이 JSP와 Servlet, MyBatis로 짰습니다. BCrypt를 쓴 회원가입과 이메일 인증, 네이버와 카카오 로그인, 회원 정보 수정과 탈퇴, 휴게소 즐겨찾기를 만들었습니다.</td>
</tr>
</table>

## 기술

<table>
<tr><th width="27%" align="left">분야</th><th align="left">쓴 것</th></tr>
<tr><td>AI, NLP</td><td>PyTorch, Hugging Face, XGBoost, RAG, ChromaDB, FAISS, pgvector, NCP HyperCLOVA X, Claude API</td></tr>
<tr><td>언어</td><td>Python, Java, JavaScript, TypeScript, Dart</td></tr>
<tr><td>백엔드</td><td>FastAPI, Pydantic, Spring Boot, Spring Security, JPA, WebSocket(STOMP), JWT</td></tr>
<tr><td>프런트</td><td>React, Next.js, Flutter, Riverpod</td></tr>
<tr><td>데이터베이스</td><td>PostgreSQL, pgvector, MySQL, Redis</td></tr>
<tr><td>배포</td><td>Docker, GitHub Actions, AWS EC2, Nginx, PM2</td></tr>
<tr><td>개발 방식</td><td>Claude Code로 개발하고 Codex로 검수</td></tr>
</table>
