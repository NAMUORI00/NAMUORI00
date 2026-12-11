## 김유석 (KIM YUSEOK)

석사과정에서 AI의 답을 믿고 쓸 수 있게 하는 방법을 연구했고, 그 방법을 시스템으로 구현했습니다. 산학과제에서 질문에 맞는 근거를 찾아 답하도록 RAG 검색을 최적화하고, 설비 제어는 운영자가 승인한 것만 실행하는 MCP 서버를 만든 것이 시작이었습니다. 그 뒤로 근거가 부족하면 답을 보류하는 영상 질의응답과, 센서와 장치 상태가 바뀌면 영향받은 문장만 다시 쓰는 답변 갱신으로 연구를 넓혔습니다. 두 연구에서는 실험에 앞서 평가 문항과 비교 기준부터 정해 두었습니다. 이 연구들로 여러 편의 논문과 석사학위논문을 썼고, RAG 검색 최적화는 특허 작업으로도 이어졌습니다.

과제와 연구에서 만든 기능은 GitHub Actions로 자동 테스트하고 FastAPI와 Docker로 배포했습니다. 최근에는 Claude Code, Codex 같은 코딩 에이전트를 써서 개발했고, 설계안을 먼저 세운 뒤 여러 에이전트와 AI 모델에 반론을 내게 해 빈틈을 찾고 남은 지적은 실험으로 다시 확인했습니다. 논문의 실험과 평가 코드, 웹 데모와 Android 앱, GPU 서버 운영 도구와 코딩 에이전트 플러그인, Unity로 만든 VRChat 월드, 학부 때 만든 웹 서비스를 이곳에 올려 두었습니다.

<div align="center">

<table>
<tr>
<th align="center">4편</th>
<th align="center">5건</th>
<th align="center">5회</th>
<th align="center">27건에서 0건</th>
<th align="center">0.72에서 0.90</th>
</tr>
<tr>
<td align="center">제1저자 논문<br/><sub>SCIE 1, KCI 1, 국내 학술대회 2</sub></td>
<td align="center">연구과제 참여<br/><sub>국가 연구과제 4, 산학과제 1</sub></td>
<td align="center">수상<br/><sub>캡스톤 최우수상 등</sub></td>
<td align="center">영상 질의응답 오답<br/><sub>보류 지시만 준 같은 모델 대비</sub></td>
<td align="center">문서 검색 품질<br/><sub>nDCG@10, 같은 비율 결합 대비</sub></td>
</tr>
</table>

<img src="./img/hero.svg" width="100%" alt="사내 지식 질의응답, 영상 관제, 설비 운영, 온디바이스 네 가지 쓰임새에서 질문을 처리해 답을 내는 흐름과 평가, 개선 과정을 한 단계씩 보여 주는 움직이는 도식" />

<sub><a href="https://namuori.net">포트폴리오 namuori.net</a> &nbsp;|&nbsp; <a href="https://namuori00.github.io/smartfarm-adaptive-rag/">스마트팜 대시보드 데모</a> &nbsp;|&nbsp; <a href="mailto:namuori00@namuori.net">namuori00@namuori.net</a></sub>

</div>

<br/>

## 대표 프로젝트

| 프로젝트 | 무엇을 위한 기술인가 | 구조 | 결과 |
|---|---|---|---|
| [**smartfarm-adaptive-rag**](https://github.com/NAMUORI00/smartfarm-adaptive-rag) | 산학과제이자 연구의 테스트베드로 사용한 스마트팜 운영 지원 시스템. 장비와 예산이 제한된 현장에서 LLM 추가 호출 없이 질문에 맞는 문서를 찾고, 설비 제어는 운영자가 승인한 것만 실행 | 키워드, 벡터, 그래프 검색을 질문 유형별로 미리 정한 비중으로 결합. MCP 서버는 조회 도구와 제어 도구를 나누고 모든 요청을 기록 | 공개 농업 문답 데이터에서 세 검색을 같은 비율로 합친 방식보다 nDCG@10이 0.72에서 0.81로 향상(KCI 등재지 게재), 학위논문에서는 찾은 문서를 보고 질문마다 비중을 다듬어 0.90까지 향상. 운영 흐름은 스마트팜 모의 환경에서 검증. [라이브 데모](https://namuori00.github.io/smartfarm-adaptive-rag/) |
| [**multiview-selective-vqa**](https://github.com/NAMUORI00/multiview-selective-vqa) | 여러 CCTV가 같은 장면을 찍을 때, 영상에 근거가 보이는 질문에만 답하고 근거가 부족하면 답을 보류 | 화면 선택, 답변 가능 여부 판단, 답변 공개 결정의 3단계. VLM을 LoRA로 미세조정 | 보류 지시만 준 같은 모델보다 오답이 27건에서 0건으로 감소, 정답은 140건에서 247건으로 증가. IEEE Access(SCIE) 게재 |
| [**smartfarm-state-revalidation**](https://github.com/NAMUORI00/smartfarm-state-revalidation) | 센서와 장치 상태가 바뀌었을 때 AI 답변 전체를 새로 만들지 않고 영향받은 문장만 다시 생성 | 문장마다 의존하는 센서 값과 장치 상태를 연결. 답변을 실행에 쓰기 직전에 상태를 다시 확인 | 모의 시나리오 110개 모두에서 전체 재생성과 똑같이 답변이 상태와 일치, 다시 생성하는 답변 단위는 26.5% 감소. 국내 학술대회 발표 |
| [**ondevice-medical-rag**](https://github.com/NAMUORI00/ondevice-medical-rag) | 네트워크가 없는 곳에서도 의료 질문에 답하고 답의 근거를 확인 | Android 기기에 저장한 의료 문답에서 근거를 검색하고, LiteRT-LM으로 Gemma 4 E2B를 실행해 기기 안에서 답변을 생성한 뒤 근거와 함께 표시 | 인터넷 권한이 없는 빌드로 에뮬레이터에서 검색부터 답변까지 동작 확인. 국내 학술대회 발표 |

### 그 밖의 프로젝트

- [gpu-server-portal](https://github.com/NAMUORI00/gpu-server-portal): 네 연구실이 함께 쓰는 DGX H200 GPU 서버의 관리 대시보드
- [comfyui-docker-installer](https://github.com/NAMUORI00/comfyui-docker-installer): GPU 서버에 생성형 이미지 AI 도구 ComfyUI를 Docker로 설치해 인증을 거쳐서만 접속하게 하고, 설치 상태를 검증하는 패키지
- [cross-review-bridge](https://github.com/NAMUORI00/cross-review-bridge): 흔한 비밀 정보 형식을 가린 뒤 사람 승인을 거쳐 외부 AI의 검토를 받는 Codex 플러그인
- [JejuCozyLoft](https://github.com/NAMUORI00/JejuCozyLoft), [JejuTideHouse](https://github.com/NAMUORI00/JejuTideHouse): 코딩 에이전트에게 Blender와 Unity 절차 생성 스크립트를 짜게 해 만든 VRChat 월드 두 곳, 눈 내리는 제주 마을의 집과 제주 앞바다의 수상주택
- [music-splitter-web](https://github.com/NAMUORI00/music-splitter-web): 음원을 올리면 보컬과 악기 등 5개 음원으로 분리해 내려받는 웹 서비스

<br/>

## 기술 스택

<table>
<tr><td><b>모델 학습과 추론</b></td><td><code>PyTorch</code> <code>Hugging Face Transformers</code> <code>PEFT (LoRA)</code> <code>vLLM</code> <code>LiteRT-LM</code></td></tr>
<tr><td><b>RAG와 에이전트</b></td><td><code>Qdrant</code> <code>FalkorDB</code> <code>BM25</code> <code>RAGAS</code> <code>MCP</code></td></tr>
<tr><td><b>백엔드</b></td><td><code>Python</code> <code>FastAPI</code> <code>Flask</code> <code>Pydantic</code> <code>pytest</code> <code>Java</code> <code>Spring Boot</code> <code>MySQL</code></td></tr>
<tr><td><b>인프라</b></td><td><code>Docker</code> <code>GitHub Actions</code> <code>Linux</code></td></tr>
<tr><td><b>프론트엔드</b></td><td><code>React</code> <code>TypeScript</code> <code>Three.js</code></td></tr>
<tr><td><b>개발 도구</b></td><td><code>Claude Code</code> <code>Codex</code></td></tr>
</table>

<br/>

## 연구 실적

- Yu-Seok Kim, Yong-Woon Kim, Yung-Cheol Byun, Role-Separated Selective Response for Question Answering in Multi-View Video Surveillance, *IEEE Access*, 2026 (SCIE, 제1저자) [DOI](https://doi.org/10.1109/ACCESS.2026.3752095)
- 김유석, 김용운, 변영철, 스마트팜 RAG를 위한 질의 적응형 검색 채널 제어, *한국정보기술학회논문지* 24(6), 2026 (KCI 등재, 제1저자) [DOI](https://doi.org/10.14801/jkiit.2026.24.6.99)
- 김유석, 김용운, 윤찬엽, 변영철, 센서 및 장치 상태 변화에 따른 LLM 답변의 부분 갱신 기법, 한국정보기술학회 추계종합학술대회, 2026.11 (제1저자 발표)
- 김유석, 변영철, 근거 추적형 로컬 RAG 기반 온디바이스 의료 질의응답 시스템, 한국정보기술학회 하계종합학술대회, 2026.06 (제1저자 발표)
- 김유석, AI 응답 신뢰성 향상을 위한 질의 적응형 RAG와 영상 및 센서 모니터링 기반 응답 처리 연구, 석사학위논문, 2027.02 (학위 취득 예정)
