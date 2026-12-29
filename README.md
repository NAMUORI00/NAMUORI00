## 김유석 (KIM YUSEOK)

석사과정에서 AI의 답을 믿고 쓸 수 있게 하는 방법을 연구했고, 그 방법을 시스템으로 구현했습니다. 산학과제에서 문서를 찾아 답하는 RAG와 설비 제어 MCP 서버를 만든 것이 시작이었고, 그 뒤로 영상을 보고 답하는 VLM과 센서 값이 바뀌면 답을 고치는 기법으로 연구를 넓혔습니다. 2025년 6월부터는 학과 공용 GPU 서버도 운영하고 있습니다.

## 성과

| 구분 | 건&#8288;수 | 내용 |
|---|---:|---|
| 제1저자 논문 | **4&#8288;편** | IEEE Access(SCIE) 1편, KCI 1편, 국내 학술대회 2편<br/><sub>영상 질의응답 VLM, 문서 검색 RAG, LLM 답변 갱신, 온디바이스 AI</sub> |
| 특허 출원 준비 | **1&#8288;건** | 스마트팜 RAG에 적용한 문서 검색 방법<br/><sub>발명신고와 선행기술조사 완료, 특허사무소 명세서 검토 중</sub> |
| 연구과제 | **5&#8288;건** | 기업 산학과제 1건, 국가 연구과제 4건<br/><sub>산학과제에서 기업 인터뷰, 설계, 개발, 배포, 품질 평가 수행</sub> |
| 연구실 공용 GPU 서버 운영 | **4&#8288;곳** | 약 7억 원 장비인 NVIDIA DGX H200(GPU 8장), 2025.06 ~ 현재<br/><sub>연구실마다 서버를 사는 대신 한 대를 나눠 쓰도록 구성, 계정과 사용량 관리 웹 자체 개발</sub> |
| 개발 인턴 | **3&#8288;회** | 카카오 AI 1회, 틸론소프트 풀스택 2회<br/><sub>악보 변환 AI 웹 서비스 배포, Spring Boot 게시판 개발, VDI 차세대 설계와 고도화 참여</sub> |
| 수상 | **5&#8288;회** | 캡스톤 최우수상과 우수상, 해커톤 우수상 등<br/><sub>캡스톤 두 번 모두 팀장, 앱 서버와 장치 펌웨어 개발</sub> |

<div align="center">

<img src="./img/hero.svg" width="100%" alt="사내 지식 질의응답, 영상 관제, 설비 운영, 온디바이스 네 가지 쓰임새에서 질문을 처리해 답을 내는 흐름과 평가, 개선 과정을 한 단계씩 보여 주는 움직이는 도식" />

<sub><a href="https://namuori.net">포트폴리오 namuori.net</a> &nbsp;|&nbsp; <a href="https://namuori00.github.io/smartfarm-adaptive-rag/">스마트팜 대시보드 데모</a> &nbsp;|&nbsp; <a href="mailto:namuori00@namuori.net">namuori00@namuori.net</a></sub>

</div>

## 프로젝트

| 프로젝트 | 결과 |
|---|---|
| [**CCTV 영상 질의응답 VLM**](https://github.com/NAMUORI00/multiview-selective-vqa)<br/>근거가 화면에 보일 때만 답하고, 가려져 있으면 답을 보류하는 영상 질의응답 모델<br/><sub>IEEE Access(SCIE) 게재, 제1저자</sub><br/><sub>PyTorch, Qwen3-VL, LoRA, vLLM, Docker</sub> | **오답 27&#8288;건&nbsp;→&nbsp;0건**<br/>**정답 140&#8288;건&nbsp;→&nbsp;247&#8288;건**<br/><sub><img src="./img/bar-result.svg" width="65" height="10" alt=""><img src="./img/bar-wrong.svg" width="12" height="10" alt=""><img src="./img/bar-base.svg" width="43" height="10" alt=""></sub><br/><sub>보류 프롬프트만: 정답 140, 오답 27, 보류 93</sub><br/><sub><img src="./img/bar-result.svg" width="114" height="10" alt=""><img src="./img/bar-base.svg" width="6" height="10" alt=""></sub><br/><sub><b>학습한 모델: 정답 247, 오답 0, 보류 13</b></sub><br/><sub>260문항, 보류 프롬프트만 넣은 같은 모델과 비교</sub> |
| [**스마트팜 AI 업무 지원 시스템**](https://github.com/NAMUORI00/smartfarm-adaptive-rag)<br/>재배 문서, 카메라, 센서를 근거로 답하고, 승인받은 설비 제어만 실행하는 온실 운영 시스템<br/><sub>석사학위논문, [데모](https://namuori00.github.io/smartfarm-adaptive-rag/)</sub><br/><sub>FastAPI, MCP, Qdrant, vLLM, Docker, React, Three.js</sub> | **검색 정확도(nDCG@10) 0.72&nbsp;→&nbsp;0.90**<br/><sub><img src="./img/bar-base.svg" width="86" height="10" alt=""> 0.72 같은 비율로 합침</sub><br/><sub><img src="./img/bar-base.svg" width="97" height="10" alt=""> 0.81 질문 유형별 비중</sub><br/><sub><img src="./img/bar-result.svg" width="108" height="10" alt=""> <b>0.90 질문마다 비중 조절</b></sub><br/><sub>세 검색을 같은 비율로 합친 방식과 비교</sub><br/>**시스템 요구사항 6가지 모두 충족**<br/><sub>스마트팜 모의 환경에서 기능 검증</sub> |
| [**스마트팜 문서 검색 RAG**](https://github.com/NAMUORI00/smartfarm-adaptive-rag)<br/>질문 유형에 맞춰 키워드, 벡터, 그래프 검색의 비중을 바꿔 근거 문서를 찾는 검색 시스템<br/><sub>산학과제, KCI 학술지 게재, 제1저자</sub><br/><sub>FastAPI, Qdrant, FalkorDB, MCP, RAGAS, Docker</sub> | **검색 정확도(nDCG@10) 0.72&nbsp;→&nbsp;0.81**<br/><sub><img src="./img/bar-base.svg" width="86" height="10" alt=""> 0.72 같은 비율로 합침</sub><br/><sub><img src="./img/bar-result.svg" width="97" height="10" alt=""> <b>0.81 질문 유형별 비중</b></sub><br/><sub>세 검색을 같은 비율로 합친 방식과 비교</sub><br/>**응답 시간 11.5&#8288;초&nbsp;→&nbsp;8.5&#8288;초**<br/><sub><img src="./img/bar-base.svg" width="115" height="10" alt=""> 11.5초 질문마다 LLM으로 결정</sub><br/><sub><img src="./img/bar-result.svg" width="85" height="10" alt=""> <b>8.5초 저장한 비중 사용</b></sub><br/><sub>Jetson AGX Orin, 질문마다 LLM으로 비중을 정하는 방식과 비교</sub> |
| [**LLM 답변 부분 갱신**](https://github.com/NAMUORI00/smartfarm-state-revalidation)<br/>센서 값이 바뀌면 영향받은 문장만 다시 쓰는 답변 갱신 기법<br/><sub>한국정보기술학회 추계학술대회 발표, 제1저자</sub><br/><sub>Python, Qwen3-VL, pytest</sub> | **생성한 문장 26.5% 감소**<br/><sub><img src="./img/bar-base.svg" width="106" height="10" alt=""> 6.18개 전체 다시 쓰기</sub><br/><sub><img src="./img/bar-result.svg" width="78" height="10" alt=""> <b>4.55개 바뀐 문장만 다시 쓰기</b></sub><br/><sub>시나리오 110개, 답변 전체를 다시 쓰는 방식과 비교</sub> |
| [**온디바이스 의료 질의응답 앱**](https://github.com/NAMUORI00/ondevice-medical-rag)<br/>인터넷 없이 스마트폰 안에서 근거를 찾아 답하는 안드로이드 앱<br/><sub>한국정보기술학회 하계학술대회 발표, 제1저자</sub><br/><sub>Kotlin, LiteRT-LM, Gemma&nbsp;4, RAGAS</sub> | **답변 관련성(RAGAS) 0.52&nbsp;→&nbsp;0.69**<br/><sub><img src="./img/bar-base.svg" width="62" height="10" alt=""> 0.52 모델만 사용</sub><br/><sub><img src="./img/bar-result.svg" width="83" height="10" alt=""> <b>0.69 근거 검색 결합</b></sub><br/><sub>같은 모델에서 근거 검색 전후 비교, PC에서 측정</sub> |
| [**GPU 서버 관리 시스템**](https://github.com/NAMUORI00/gpu-server-portal)<br/>DGX H200 한 대를 연구실별 컨테이너로 나누고 계정과 자원을 관리하는 웹 시스템<br/><sub>학과 공용 서버 운영, 연구실 4곳과 계정 19개, 2025.06 ~ 현재</sub><br/><sub>Flask, Docker, NVIDIA&nbsp;DGX, Linux</sub> | **약 7억 원 장비 한 대를 연구실 네 곳이 사용**<br/><sub>같은 GPU 8장의 AWS 대여료는 월 약 6천만 원</sub><br/>**업데이트 5회, 연구 작업 중단 0&#8288;건**<br/><sub>교체 전후의 컨테이너와 GPU 작업을 비교해 확인</sub> |

### 기타 프로젝트

- [항공우주 문서 RAG](https://github.com/NAMUORI00/aerospace-rag): 키워드, 벡터, 그래프 검색을 합쳐 항공우주 업무 문서에서 답을 찾는 RAG
- [AI 교차 검토 도구](https://github.com/NAMUORI00/cross-review-bridge): 비밀 정보를 가리고 사람이 승인한 내용만 외부 AI에 보내 검토받는 Codex 플러그인
- [AI 음원 분리 서비스](https://github.com/NAMUORI00/music-splitter-web): 올린 음원을 보컬과 악기별 소리로 나눠 내려받는 웹 서비스
- [음악 코딩 장갑](https://github.com/NAMUORI00/golden-glove): 손가락 움직임으로 연주하는 장갑형 키트, 2023 캡스톤 최우수상
- [음식 영양정보 앱](https://github.com/NAMUORI00/food-scan): 음식 사진을 인식해 영양정보를 보여 주는 앱, 2022 캡스톤 우수상

## 논문

- Yu-Seok Kim, Yong-Woon Kim, Yung-Cheol Byun, Role-Separated Selective Response for Question Answering in Multi-View Video Surveillance, *IEEE Access*, 2026 (SCIE, 제1저자) [DOI](https://doi.org/10.1109/ACCESS.2026.3752095)
- 김유석, 김용운, 변영철, 스마트팜 RAG를 위한 질의 적응형 검색 채널 제어, *한국정보기술학회논문지* 24(6), 2026 (KCI 등재, 제1저자) [DOI](https://doi.org/10.14801/jkiit.2026.24.6.99)
- 김유석, 김용운, 윤찬엽, 변영철, 센서 및 장치 상태 변화에 따른 LLM 답변의 부분 갱신 기법, 한국정보기술학회 추계종합학술대회, 2026.11 (제1저자 발표)
- 김유석, 변영철, 근거 추적형 로컬 RAG 기반 온디바이스 의료 질의응답 시스템, 한국정보기술학회 하계종합학술대회, 2026.06 (제1저자 발표)
- 김유석, AI 응답 신뢰성 향상을 위한 질의 적응형 RAG와 영상 및 센서 모니터링 기반 응답 처리 연구, 석사학위논문, 2027.02 (학위 취득 예정)

## 기술 스택

<table>
<tr><td><b>RAG, 문서 검색</b></td><td><code>Python</code> <code>FastAPI</code> <code>Qdrant</code> <code>FalkorDB</code> <code>LangChain</code> <code>RAGAS</code></td></tr>
<tr><td><b>AI 에이전트, MCP</b></td><td><code>MCP</code> <code>Claude Code</code> <code>Codex</code> <code>GitHub Copilot</code> <code>Antigravity</code> <code>OpenCode</code> <code>Pi</code> <code>Oh My Pi</code></td></tr>
<tr><td><b>모델 학습, 서빙</b></td><td><code>PyTorch</code> <code>Hugging Face</code> <code>Qwen3-VL</code> <code>LoRA</code> <code>vLLM</code> <code>Ollama</code> <code>LiteRT-LM</code></td></tr>
<tr><td><b>백엔드, 인프라</b></td><td><code>Flask</code> <code>Java</code> <code>Spring Boot</code> <code>MySQL</code> <code>Docker</code> <code>GitHub Actions</code> <code>Linux</code> <code>NVIDIA DGX</code></td></tr>
<tr><td><b>프론트엔드, 모바일</b></td><td><code>TypeScript</code> <code>React</code> <code>Three.js</code> <code>Vue.js</code> <code>Kotlin</code> <code>Android</code></td></tr>
</table>
